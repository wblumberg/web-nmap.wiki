From the `autumnplot-gl` repo:

1. `cd src/cpp; make js; cd -` will build the WASM module using the em++
2. `npm run build-npm` will build the lib/ directory.
3. `npx webpack --mode=production` will build the dist/ directory.

We can use:
1. `npm link` in the `autumnplot-gl` repo to generate a link.
2. `npm link autumnplot-gl` in the web-nmap repo to connect the autumn plot development branch to our development.

Some things I am not sure about:
- issues with contours not being generated or labels (might have been fixed).
- issues connecting to WASM and serving autumnplot stuff using vite instead of webpack.
