# Using Verovio for Neon.js

Neon's rendering and editing backbone is [Verovio](https://github.com/DDMAL/verovio). Ultimately the fork used here tends to differ from the [upstream version](https://github.com/rism-ch/verovio). Here are some tips for using Verovio in the context of developing for Neon.js:

## Building for size

Verovio is big, especially when built in javascript. There are two things that can reliably minimize the Verovio package: change optimizations and remove features unused in Neon. This means cutting out unused fonts and not building extra loaders for non-MEI formats and replacing the `-O3` optimization in emscripten with `-Os`.
Or, instead of building with
```shell
./buildToolkit -H
```
you build with
```shell
sed -i '' "s/-O3/-Os/" buildToolkit
./buildToolkit -x "Gootville,Leipzig" -DHPX
```

This can get the size down to 3.9 MB from 6.0 MB.
