# Usage Instructions

* If you would like to try out the app there is an example image and NetCDF file in the support folder
    * Relative file paths:

        `support/example.jpg`\
        `support/example.nc `
    * There is an example project file for upload as well:

        `support/example_markers.json`



## Running app

1. To load app, refer to installation instructions for your OS

## Loading a file

1.  To load image file or NetCDF file type the relative file path into file entry text path and select "Go"
    * Any files you'd like to view must be in the same directory as `cutview.py`
    * If you are loading a NetCDF file a popup window will appear listing data variables in your file. Select the variable you wish to view

2. You can scroll to zoom in and out of the image and can click and drag the image to move it around.
3. The "Rotate" button will rotate the image clockwise 45 degrees. Any transects already on the image will rotate with it.

## Tools
* To clear widgets from the viewer at any point click any of the tool buttons
### Single Transect
* This tool will make a single cut between two points

1. Hit "Single Transect" to enter transect mode
2. Click two points you'd like to make a transect between
3. A popup will appear with a plot of the transect and downloading options
4. Click anywhere around popup to dismiss

### Multiple Transects
* This tool allows you to make multiple transects at once

1. Hit "Multiple Transect" button to enter transect mode
2. Make as many single transects as you'd like
3. When done select download button and a popup will appear with a plot of all transects and downloading options
4. Click anywhere around popup to dismiss

### Marker
* This tool allows you to click along a feature and have transects made perpendicular to the feature

1. Hit "Marker" button to enter transect mode
2. Click points along the feature you'd like transects of. Dots will appear on either side of the line drawn indicating the start and end of the transects that will be made
3. To change the width of the transects being made you may enter the number of pixels into the "Width" text box. Select "Go" to change the width for all future transects.
    * This will not change the width of transects already drawn
    * The default width is 40 pixels, you can enter any width within 0 and 400
4. When done select download button and a popup will appear with a plot of all transects and downloading options
5. Click anywhere around popup to dismiss

### Multiple Marker
* This tool allows you to do multiple markers at a time and save them all as a single "project"
* You can upload previous projects to edit or continue them

#### Working on a project
1. Hit "Multiple Marker" button to enter transect mode
2. Create as many markers as you wish
    * Select "New Line" to begin a new marker
    * Select "Delete" to delete current marker
    * If you change the width of a marker any new markers will continue to use that same width unless you change it again.
3. When done select the download button and a popup will appear asking for a filename to save the project as. 
4. Unlike the other tools, downloading will not clear the viewing area. You can clear it manually by selecting any of the tool buttons on the right.

#### Uploading a project
1. Load the file you worked on before and select "Multiple Marker"
2. Select the "Upload Project" button and enter the name of you project file
3. All markers from file will load and you can continue working on the project as you had before