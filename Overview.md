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

### Running Neon2

By default **Neon2** runs on port `9000`. To change this simply edit `server.js`. Then run
```
yarn start
```
and access **Neon2** at [`http://localhost:9000`](http://localhost:9000) or the port number set in `server.js`.

## Basic Usage

Here is a brief overview of how to get started using **Neon2**.

### Score Upload and Selection

* The index page allows you to either choose an uploaded MEI and source image or to upload your own.
* Score selection is by the name of the MEI file, so a descriptive name is best.
* To delete an uploaded score, click on the blue X next to the name.
* To upload a score, locate the *score upload* section at the bottom of the page. Then select an MEI file and a source image, and click *Upload*.
    * As of now, only PNG files are supported for the source image.
    * **Neon2** is tested using MEI 4, and may not work for previous standards or non-standard MEI files.

### The Score Viewer

* Once an uploaded MEI score is selected, the viewer will open.
* The left of the screen is the view box for the rendered MEI and the source image.
    * Clicking on some rendered elements (like neumes!) will open an extra information box to the right.
    * To pan across the view, hold `Shift` and then drag using the left mouse button.
* The right side of the screen is the control panel.
    * Sliders to control the zoom and opacities of the MEI and its source are present.
    * To reset the zoom or opacities, click the labelled buttons to the left of the sliders.
    * Note that the zoom button will also reset any panning done in the view box.
