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