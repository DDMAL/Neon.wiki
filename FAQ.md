# Commonly Asked Questions
### Why are my development changes not showing?
If verovio or Neon changes are not reflecting when testing locally, most likely the browser cache is using old versions of scripts/files. Try running again with a cleared cache and hard reload for your browser.

### Why is emscripten/emsdk/emcc not working?

As of August 9th, 2022, this may have to do with [an error in emsdk 3.1.18](https://github.com/emscripten-core/emscripten/issues/17594).

To get emscripten up and running, run the following commands:

```
./emsdk install 3.1.17
./emsdk activate 3.1.17
source ./emsdk_env.sh
```
instead of the normal `./emsdk install latest`.

### Why is "external 'd3'" causing issues?
In Neon, we use d3 for various actions. The d3 dependency is listed as 'external' in the webpack build process, and also imported as a script in the html files. [WIP]