# Neon2: A Brief Introduction

## Setup

Get the latest version of **Neon2** by cloning the repository.
```
git clone https://github.com/DDMAL/Neon2
```
The `master` branch has all stable updates while `develop` is the latest and (hopefully) greatest!

### Requirements

[Yarn](https://yarnpkg.com) is used to handle dependencies for **Neon2**. Follow the [installation instructions](https://yarnpkg.com/en/docs/install) for your system and then simply run
```
yarn install
```
to automatically install all the dependencies of **Neon2**.

### Updating the Verovio Toolkit

**Unless you're developing Neon2 you shouldn't have to do this.**

But we do include a handy `update-verovio` bash script that will either checkout the latest development commit
from [our Verovio repository](https://github.com/DDMAL/verovio), build a new `verovio-toolkit.js`, and copy it
to the right folder for **Neon2**. It also supports using a local download of Verovio's source.

By default it will checkout the latest commit into a folder called `verovio-build` and install the toolkit.
More information is available by running `./update-verovio -h` or `./update-verovio --help`.

Make sure you have a recent version of [Emscripten](https://github.com/kripken/emscripten) and of [Git](https://git-scm.com).
Clone from [our Verovio repository](https://github.com/DDMAL/verovio) by running
```
git clone https://github.com/DDMAL/verovio
```
then build using the following commands:
```
cd verovio/emscripten
./buildToolkit -x "Gootville,Leipzig,Petaluma" -DHPX
```

### Building Neon2

**Neon2** uses webpack, so it's necessary to build before starting the server. To do this, run
```
yarn build
```
and if it finishes successfully you're ready to run **Neon2**!

### Running Neon2

By default **Neon2** runs on port `8080`. To change this simply edit `server.js`. Then run
```
yarn start
```
and access **Neon2** at [`http://localhost:8080`](http://localhost:8080) or the port number set in `server.js`.

## Basic Usage

Here is a brief overview of how to get started using **Neon2**.

### Score Upload and Selection

* The index page allows you to either choose an uploaded MEI and source image or to upload your own.
* Score selection is by the name of the MEI file, so a descriptive name is best.
* To delete an uploaded score, click on the blue X next to the name.
* To upload a score, locate the *score upload* section at the bottom of the page. Then select an MEI file and a source image, and click *Upload*.
    * As of now, only PNG files are supported for the source image.
    * **Neon2** is tested using MEI 4, and may not work for previous standards or non-standard MEI files.

#### A note on facsimiles

**Neon2** supports MEI files with facsimiles. When using facsimiles, make sure the following requirements are met:

* All staves, clefs, neumes, custos, etc. should have an associated `zone`. This `zone` should be referenced using the `facs` attribute on these elements.
* The `surface` should contain a bounding box for the source image, in pixels. This should correspond to the image uploaded with the MEI.

It's fine to upload MEI files without a facsimile, but then it will likely not line up with the source image. An MEI uploaded with a facsimile that
doesn't meet these requirements may not appear correctly or at all.

### The Score Viewer

* Once an uploaded MEI score is selected, the viewer will open.
* The left of the screen is the view box for the rendered MEI and the source image.
    * Clicking on some rendered elements (like neumes!) will open an extra information box to the right.
    * To pan across the view, hold `Shift` and then drag using the left mouse button.
* The right side of the screen is the control panel.
    * Sliders to control the zoom and opacities of the MEI and its source are present.
    * To reset the zoom or opacities, click the labelled buttons to the left of the sliders.
    * Note that the zoom button will also reset any panning done in the view box.

### Edit Mode

* Clicking on the "Edit Mode" button in the upper left corner of the screen adds extra panes to the control panel.
* This also enables editor actions like dragging and insertion, which update the state of the MEI within verovio.
    * To learn more about how Neon sends these actions to verovio, see [[our guide.|Toolkit Actions]].
* Edit Mode is under active development. Features that are not present in the `master` branch or latest release
*should not be considered stable*.
