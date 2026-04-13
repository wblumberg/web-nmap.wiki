Wanting to create Sandwich plots with IR and Visible data.  Google has indicated that SatPy can do this with GOES ABI L1 images, like those that comes off of the LDM:

```python
# Conceptual Example using Satpy
from satpy import Scene
import glob

# Load VIS (0.64um) and IR (10.3um) channels
files = glob.glob('OR_ABI-L1b-RadC-M3C02_G16*.nc') + \
        glob.glob('OR_ABI-L1b-RadC-M3C13_G16*.nc')

scn = Scene(reader='abi_l1b', filenames=files)
scn.load(['sandwich']) # Load pre-defined sandwich composite
scn.show('sandwich')
```

See the SatPy Documentation for the composite satellite plots: https://satpy.readthedocs.io/en/stable/composites.html

Some discussion with AI trying to understand the limits of AutumnPlot-GL and why it is having trouble plotting Visible GOES Imagery:

Now I have a thorough picture of the codebase. Let me put together a comprehensive explanation.

---

## The GPU Texture Size Problem with GOES Visible Data

This is a genuinely interesting and well-understood GPU limitation. Let me break it down carefully.

---

### What Is the GPU Actually Doing?

When autumnplot-gl renders a `Raster` (like your GOES satellite image), it follows this pipeline:

1. **CPU side**: Your raw data array (e.g., `Float16Array` or `Float32Array`) is loaded in JavaScript.
2. **Texture upload**: The entire 2D data array is uploaded to the GPU as a single **WebGL texture** via `new WGLTexture(gl, ...)`. This is like handing the GPU a big flat image of your data.
3. **Vertex/domain buffers**: The grid's geographic extent is converted to a mesh of triangles that maps onto the Mercator map.
4. **Fragment shader**: For each pixel drawn on screen, the GPU looks up the data value from the texture and maps it through the colormap to get an RGBA color.

The key bottleneck is **step 2**: the whole field is uploaded as a single texture in one shot.

---

### Why Does GOES 500m Visible Data Cause Problems?

#### GPU Texture Size Limits

Every GPU has a hardware limit called `MAX_TEXTURE_SIZE`. You can query it in WebGL:

```javascript
gl.getParameter(gl.MAX_TEXTURE_SIZE); // e.g., 4096, 8192, 16384
```

Common limits by device:
| Device | Typical `MAX_TEXTURE_SIZE` |
|---|---|
| Older mobile / integrated GPUs | 4096 |
| Modern desktop discrete GPUs | 16384 |
| Modern mid-range laptops | 8192 |

**Here's the problem with GOES:**

| GOES Band | Resolution | CONUS Scan Grid Size |
|---|---|---|
| Band 9 (WV, used in demo) | 2 km | ~2500 × 1500 → fits in 4096 |
| Band 2 (0.5 km visible) | 0.5 km | ~10000 × 6000 → does NOT fit |

A GOES-16/18 full-CONUS visible scan at 0.5 km is approximately **10848 × 6136 pixels**. That's larger than 8192 in one dimension — it exceeds the GPU texture limit on many machines. **The texture upload silently fails or produces garbage,** which is why you see nothing or incorrect output.

#### The Current Code Has No Guard

Looking at how the texture is created in `RawScalarField.updateTexImageData()` on the `develop` branch:

```typescript
return new Map([['_0', {
    'format': format, 'type': type,
    'width': this.grid.ni, 'height': this.grid.nj,  // <-- uses full ni × nj with NO size check
    'image': tex_data,
    'mag_filter': image_mag_filter,
}]]);
```

`this.grid.ni` and `this.grid.nj` are used directly — if ni = 10848, and your GPU only supports up to 8192, the texture creation fails silently (WebGL returns an empty texture rather than throwing an error).

---

### What Has the Developer Already Done?

Looking at the `develop` branch diff, there are **significant architectural improvements** already in place, but **no chunked tiling yet**:

1. **New `GeostationaryImage` grid type** (`src/grids/Geostationary.ts`) — added specifically to support GOES-style satellite data with a vertical perspective projection. The demo now loads GOES Band 9 (2 km, 2500×1500), which fits under the texture limit.

2. **`ExpressionScalarField` abstraction** — the field pipeline now supports computed/derived fields (math on the GPU). This is the groundwork needed before tiling, because tiling needs to split a single field into multiple sub-fields.

3. **Texture maps** — `fill_texture` is now a `Map<string, WGLTexture>` instead of a single `WGLTexture`, which is a preparatory step that would allow multiple texture tiles to be bound simultaneously.

4. **No tiling yet** — the `StructuredGrid.makeDomainBuffers()` method still uses a single domain buffer and there's no tile-splitting logic yet.

---

### The Three Main Potential Solutions

#### Solution 1: Chunked Tiling (What the Developer Is Planning)

This is the right long-term fix. The idea: if your data is 10848 × 6136, split it into a grid of tiles that each fit within `MAX_TEXTURE_SIZE`, say 4096 × 4096. Each tile becomes its own texture + its own set of domain mesh vertices.

**How it would work conceptually:**

```
Full 10848×6136 field
        ��
Tile [0,0]   Tile [1,0]   Tile [2,0]
4096×4096    4096×4096    2656×4096

Tile [0,1]   Tile [1,1]   Tile [2,1]
4096×2040    4096×2040    2656×2040
```

Each tile would need:
- A sub-array of the data
- A sub-`GeostationaryImage` grid (same projection, but smaller `ll_x/ur_x`)
- Its own `WGLTexture`
- Its own domain vertex + texcoord buffers

The current `Map<string, WGLTexture>` architecture in the `develop` branch is a step in this direction.

**What needs to be added (roughly):**
- A `tileField()` function that splits a `RawScalarField` into N sub-fields
- A `DomainBufferGrid.getTiles(maxSize)` method that splits the grid
- The `render()` loop iterates over tiles instead of a single texture

#### Solution 2: Downsampling / Lower Resolution Display

A simpler but lossy workaround: before uploading to the GPU, downsample the data on the CPU to fit within the texture limit.

```typescript
// Conceptual example - not in current code
function downsampleToFit(field: RawScalarField, maxTexSize: number): RawScalarField {
    const factor = Math.ceil(Math.max(field.grid.ni / maxTexSize, field.grid.nj / maxTexSize));
    return field.getThinnedField(factor, 99); // borrow the existing thinning logic
}
```

The existing `getThinnedField()` method on every grid already does this for wind barb thinning. It could be repurposed here.

**Pros:** Works today with no architecture changes.  
**Cons:** You lose detail — at 500m resolution, downsampling 2× gives you 1 km resolution, which defeats the purpose of the visible band.

#### Solution 3: Query and Respect `MAX_TEXTURE_SIZE`

A defensive guard that should be added regardless of which tiling approach is taken:

```typescript
// In RawScalarField.getWGLTextureSpec()
const maxSize = gl.getParameter(gl.MAX_TEXTURE_SIZE);
if (this.grid.ni > maxSize || this.grid.nj > maxSize) {
    console.error(
        `Grid size ${this.grid.ni}×${this.grid.nj} exceeds GPU MAX_TEXTURE_SIZE of ${maxSize}. ` +
        `The texture will likely not render. Consider downsampling or enabling tiled rendering.`
    );
}
```

This at minimum gives you a useful error message instead of silent failure.

---

### Summary Table

| Approach | Complexity | Data Quality | Works Today? |
|---|---|---|---|
| **Chunked tiling** | High (developer's planned work) | Full resolution ✅ | Not yet |
| **Downsample to fit** | Low (use existing `getThinnedField`) | Reduced resolution ⚠️ | Yes |
| **Add `MAX_TEXTURE_SIZE` guard** | Very low | N/A (just a warning) | Yes |

---

### What You Can Do Right Now

For the 0.5 km GOES visible band, your most practical option today is to **downsample before creating the field**:

```javascript
// GOES 0.5 km CONUS is roughly 10848 × 6136
// Downsample 3× → ~3616 × 2045, fits on all GPUs
const ni_orig = 10848, nj_orig = 6136;
const factor = 3;
const ni_new = Math.floor(ni_orig / factor);
const nj_new = Math.floor(nj_orig / factor);

// Thin the raw data array on the CPU before passing to autumnplot-gl
function downsample2D(data, ni_orig, nj_orig, factor) {
    const ni_new = Math.floor(ni_orig / factor);
    const nj_new = Math.floor(nj_orig / factor);
    const out = new Float32Array(ni_new * nj_new);
    for (let j = 0; j < nj_new; j++) {
        for (let i = 0; i < ni_new; i++) {
            out[i + j * ni_new] = data[(i * factor) + (j * factor) * ni_orig];
        }
    }
    return out;
}

const thinned_data = downsample2D(raw_data, ni_orig, nj_orig, factor);
const grid = new apgl.GeostationaryImage(ni_new, nj_new, ll_x, ll_y, ur_x, ur_y, -75.0);
const field = new apgl.RawScalarField(grid, thinned_data);
```

The tiling solution — which is the right fix for full resolution — is what the developer is building toward with the `develop` branch's architectural changes (particularly the `Map<string, WGLTexture>` texture system). It just isn't implemented yet.