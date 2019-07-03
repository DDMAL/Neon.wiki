# Single- and Multi-Page Modes

Neon supports loading a single page of a manuscript or multiple pages, with different requirements for each.
Single page mode associates an image file, typically a PNG, with a single MEI file corresponding to the page.
Multi page mode instead associates multiple MEI files with multiple canvases present in a [IIIF](https://iiif.io) manifest.

These modes load automatically depending on what is provided to Neon. After Neon starts, there are minimal differences
between these two modes.
Neon gets the information it needs using a [[Neon Manifest|Neon Manifest]]. Typically this does not need to be manually generated.

# Using Neon

## Viewer Mode

Upon successfully loading, Neon is in viewer mode. Viewer mode displays the source image or images with rendered MEI above. The MEI cannot be modified in
this mode, but various visualization tools are available.

To the left is a *view panel*, which will contain the source image(s) and any
rendered MEI. In multi-page mode, the view panel is the [diva.js](https://ddmal.github.io/diva.js/) viewer.
To the right is a display panel.

### View Panel

The view panel has interactive features in viewer mode.

* **Info Box** - Mousing over a neume, custos, or clef will open an info box
below the display panel. This will provide the pitch of the element, if applicable, or the staff line it appears on.
    * For neumes, Neon will attempt to determine the shape of the neume via its contour.
    * For clefs, Neon will report whether it is a C or F clef.
* **Panning** - The user can move the image and rendered MEI in all four directions.
    * In single-page mode, holding the Shift key, clicking, and dragging will result in panning.
    * In multi-page mode, scrolling will result in panning. Note that holding shift and scrolling vertically will cause horizontal scrolling.
* **Zooming** - The user can zoom in or out on the contents of the view panel.
    * In single-page mode, this can be done by holding the Shift key and scrolling. There is also a zoom slider in the display panel.
    * In multi-page mode, this can be done by double clicking on the contents to zoom in. Zooming out can be done by holding the Ctrl key and double clicking. There are also zoom in and zoom out buttons near the top left of the diva.js viewer.

### Display Panel

The display panel consists of various tools and options to aid in visualization, as well as a report on the status of the MEI file of the *active* page. The active page is whatever page occupies most of the view panel in multi-page mode. In single-page mode, it is always the one page.

* **Zoom Slider** - The zoom slider allows the user to scale the image between 25% and 400% its original size. There is also a zoom button that resets the zoom to 100% and snaps the image to center.
    * *The zoom slider is only present in single-page mode.*
* **Opacity Sliders** - Two opacity sliders are present to control to opacity of the background image(s) and the rendered MEI file(s). Opacity ranges from 0% to 100% and the buttons reset opacity to 100% for their respective slider.
    * The "Glyph Opacity" button and slider control the opacity of the rendered MEI.
    * The "Image Opacity" button and slider control the opacity of the background image(s).
* **Display Text** - When checked, lyrics from the MEI file are rendered (if available). For more information, see [information on lyrics](#text-viewing-and-editing).
* **Display Text BBoxes** - When checked, bounding boxes for text will be
rendered in the view panel. For more information, see [information on lyrics](#text-viewing-and-editing).
* **Display Info** - When checked, the Info Box is visible below any panels on the right side of the screen. Otherwise no mouseover info is displayed.
* **Highlight** - A dropdown menu allowing the user to highlight different musical elements in different colors.
This is based on how elements are grouped in the MEI file. While looking pretty and helping distinguish the MEI from the background, it is also extremely useful for verifying that each element is logically part of the correct system, grouping, etc.
* **MEI Validation** - If the active page has an associated MEI file, [xml.js](https://github.com/kripken/xml.js) is used to validate the loaded MEI file against the MEI 4.0.0 schema. If validation fails, clicking on "INVALID" will download a log of the errors found in the file.

## Edit and Insert Modes

Edit mode can be entered from viewer mode by clicking the "Edit Mode" button in the upper left corner of the screen. This will result in a few immediate changes:

* Two new panels &mdash; the insert panel and the edit panel &mdash; appear below the display panel.
* The "Edit Mode" button is replaced by a "File" dropdown menu with various options.

These layout changes will remain the same in both edit mode and insert mode.
After leaving viewer mode, it cannot be re-entered without reloading Neon. All the features of viewer mode remain present.

### Differentiating Edit and Insert Modes

The edit and insert panels let the user know what mode Neon is in after leaving viewer mode. In edit mode, the heading of the edit panel is tinted red and the text is bolded. In insert mode, the heading of the insert panel is tinted red and the text is bolded.

### Insert Panel

The insert panel provides access to the various kinds of musical elements that can be inserted into the active page. Clicking on the image of one of these elements will cause Neon to enter insert mode. In insert mode, the selected insert element is inserted where the user clicks on the view panel. The musical elements that can be inserted are grouped into tabs:

* Neume
    * Allows insertion of a punctum, virga, inclinatum, or custos.
    * The element is inserted *centered around where the user clicks*, but snapped to the nearest pitch position of the system.
* Groupings
    * Allows insertion of common grouped neumes.
* Clef
    * Allows insertion of a C or F clef.
    * The clef is inserted on the line of a system the user clicks on.
* System
    * Allows the insertion of a new system.
    * The system is inserted in-order (by left-to-right and top-to-bottom ordering).
    * This insert action requires two clicks: the first click selects the upper left corner of the new system, and the second click selects the lower right corner of the system.

Every type of insert action *except system* will not cause Neon to exit insert mode. In all cases, a user can leave insert mode and enter edit mode by:

* Pressing the Escape key on the keyboard;
* Clicking outside of the view panel and the insert panel; or
* Clicking on the "Return to Edit Mode" button below the edit panel.

### Edit Panel

The edit panel contains buttons to control what to select by, along with various buttons for different generic editor actions. Selection can be done by clicking directly on a glyph or by drag-selecting.

* Select By Buttons
    * Syllable selection will automatically select all the neumes in a syllable if one is clicked or contained in a drag-select. Clefs and custos can also be selected as if they were syllables.
    * Neume selection will automatically select all the components of a neume if one is selected. Clefs and custos can also be selected as if they were neumes.
    * Neume component selection will allow selection by the component of a neume. Clefs and custos can also be selected as if they were neume components.
    * Staff selection will automatically select the *entire staff* and every element attached to it. This allows for dragging a staff. Individual elements cannot be selected.
    * Selection can be ended by clicking on a blank area of the page or pressing the escape button.
* Undo will undo the last editor action. This means dragging, inserting, deleting, and other actions. Changes in the display are not handled by this.
* Redo undoes the undo. The redo stack is cleared when a new action is performed.
* Save changes manually writes the file.
* Delete will remove any selected elements from the rendering of the MEI and the MEI itself.

### Context Options

A new bar appears on the edit panel when certain elements are selected:
* Syllables
    * When selecting two or more syllables, the option to merge them into a single syllable is given.
    * When selecting a single syllable, the option to ungroup each neume within the syllable into their own syllable is given.
* Neumes
    * When selecting two or more neumes, the option to group them into a single syllable is given.
    * When selecting a single neume, the option to ungroup each neume component within the neume into their own neume is given as well as the option to change the neume grouping.
* Neume Components
    * When selecting two or more neume components, the option to group them into a single neume is given.
    * When selecting exactly two descending neumes within the same neume, the option to toggle them into a ligature is given.
    * When selecting a single ligature, the option to toggle the ligature is given.
    * When selecting a single neume component, the option to change the head shape of the neume is given.
* Staves
    * When selecting two staves on the same line, the option to merge them into a single staff is given.
    * When selecting one staff, the option to split is given. The user can click where the staff should be split into two, or on another staff which will be split instead.
    * When selecting one staff, a box will appear around the staff allowing the user to resize by dragging on the edges of the box.

### Grouping

Selecting multiple neume components or neumes will give an option to group them into a single neume or syllable respectively. Note that grouping will only be presented as an option if the second level up of the selected elements is the same (e.g. the selected neume components are in the same syllable). Selecting a neume or syllable will give the option to ungroup them into separate neumes within the same syllable, or separate syllables respectively.

## Notifications

Notifications may sometimes appear in the upper left corner of the screen. They will give the user information on if the user is in insert mode or regular edit mode. It will also notify the user about the results of actions performed (see below). Notifications will disappear after 5 seconds or immediately if clicked by the user.

## Text Viewing and Editing

## Actions

* **Save** Save the file stored on the server.
* **Revert** Revert to the originally uploaded file, discarding any changes *even if these changes have been saved on the server*. The page will automatically refresh.
* **Autosave** There is no button for this, but on every editor action (excluding undo and redo) an autosave file will be generated. In the standalone version of Neon, reloading when there is an autosave newer than the regular save creates an option to restore the autosave in case something happened and work may be lost. In the Rodan version, autosave is reloaded automatically since there is no difference between the regular save and autosave.
