# How to set up a figure in Rhino

e.g. for papers.

## Initialize with presets (WIP)

### Units

Go into `File` > `Properties`  
In the Options for the `Units`: Choose `Millimeters` and a `Display precision` of 1. (not mandatory)  
In the Options for the `Grid`: Chose a `Grid line count` of 1000 and `Minor grid lines` ever 10 mm. (not mandatory)  

### Other things that can be changed here (provide presets, WIP)

* Annotation styles
* Default Linetypes and Hatches
* Automatically load Rhino Scripts when starting

## Create bounding box on invisible layer

In the right panel, switch to the tab `Layer`.  
Select `Layer 05` and rename it to `Box/Drafting` (alternatively create a new layer).  
Click into the column `Print width`, scroll down completely and select `No print` instead of `Default`.  
Make the new layer the current layer by clicking in the second column (a tick mark should appear and the layer name will be bold).  

In the left panel, choose `Rectangle: Corner to Corner` or type `Rectangle` in the Command line.  
Type `0,0` then press Enter to select the origin as the first point of the rectangle.  
Type the width of the figure in mm, then press Enter  
Type the height of the figure in mm, then press Enter  

## Hatches

Type `Hatch`in the command line and choose bounding curves. Place the command in a new Layer with transparency (if required).

## Formulas

wip

## Create a layout

At the bottom, choose the tab `+`, the choose `New Layout...`  
Give it the name of the figure, choose Adobe PDF of similar as Printer.  
Enter the Width and Height of the figure in mm.

Create a new layer `Layout` and activate it (tick mark).  
Click the symbol `Add Detail View`.  
Click the two corners of the page (snapping turned on), or add the correct values in the command line.  
Double click into the detail view. In the right panel, go into the tab `Properties`. Under the Heading `Scale`, click `Edit...`, then type 1, press Enter, type 1 and press Enter again (this sets the scale to 1:1).  
If necessary, drag the figure into the right position using the right mouse button. Be careful not to drag with the left button, you might accidentally change the drawing.  
Double click outside the detail view, so that the drawing cannot be edited any more.  

## Print

Use Rhino batch print UserObject.





# Tipps and tricks

## Change view to only one 2-D window (for pure 2-D drawing)

Click on the viewport `Top` to make it active  
Select the tab `Viewport Layout` and click on the third icon `Maximize/Restire viewport`

## Show real linewidths

Recommend to do in the layout view

Type `PrintDisplay s on`, then Enter.

## Set up custom keyboard shortcuts

Go into `Options`. Under `Rhino Options` > `Keyboard` you find the list of keyboard shortcuts.

Some useful ones to add:

| Key           | Command macro         |
| ------------- | --------------------- |
| Ctrl+D        | `'_ChangeLayer`       |
| Ctrl+M        | `'_Move`              |
| Ctrl+Shift+D  | `'_ortho`             |
| Ctrl+Shift+C  | `'_copy`              |
| Ctrl+Shift+F  | `'_Gumball _Toggle`   |

The `ChangeLayer` command is very handy to quickly move objects to the current layer (Ctrl+D Enter).

## Activate Gumball

At the bottom of the Rhino Window, click on `Gumball`. If active, the button will turn a darker shade of grey.  

Click on any object to see the Gumball. It looks like a coordinate system at the center of the object.  
* Drag an arrow/arc to move/rotate in that direction.  
* Alt + drag an arrow/arc to duplicate and move/rotate.  
* Click on an arrow/arc an type a value to move/rotate that many units in the global coordinate system (useful for exact postitioning).
* Alt + Click on an arrow/arc an type a value to duplicate and move/rotate that many units in the global coordinate system.
* Click and drag on a box (next to the dotted line) to stretch in that direction.
* Click and type a value to stretch by a factor.
* Ctrl + Click and arrow/arc to relocate the Gumball
* Click an arrow/arc + Ctrl to extrude

To relocate the Gumball to a specific position, type `GumballRelocate`in the Command line, then specifiy the origin, x- and y-directions.

## Sketch-up style editing

https://www.youtube.com/watch?v=EKon3CdKbCs

Press Ctrl+Shift and click on a line segment / face to edit it.  
It is now possible to move it with the Gumball.  
The Gumball also has a dot now, that makes it possible to create new geometry by dragging (line segment > surface / face > box)


## Press Alt to snap

Go into `Options`. Under `Rhino Options` > `Modeling Aids`, put a tick next to `Disable object snaps`. Now Rhino will not snap to objects (Points, Center, etc.) by default, but only if you keep the Alt button pressed.  
To choose which objects to snap to, tick the boxes at the bottom of the Rhino Window.  
You can manually turn Object snap on or off by clicking on `Osnap` at the bottom of the Window.

## User Cluster for batch printing

Code: see `01 Python Grasshopper Scripts`  

Copy the file `Batch_print_vXXX.ghuser`into the folder `C:\Users\USERNAME\AppData\Roaming\Grasshopper\UserObjects`.  
If you open Grasshopper you should now see a new tab `User Objects` and in it the new Component. Click the Compenent to place it. It will immediately run. Click `Cancel` if you don't want that.

How to create a user Object:
Select a Component or Cluster and click `File` > `Create User Object`.

## Fixed scale in Layout view

Select the detail view, then click the tab properties (on the right) and enter the scale. There is also the possibility to lock the scale.

## ortho

Type `ortho` in the command line to constrain any lines to horizontal and vertical directions.


## Curved arrow

Create a header (as you normally would)  
Select the header. In the Tab `Properties` on the right, under `More properties`, choose `Spline` as Curve type. 
If necessary, the spline can be edited, by moving the defining points with the Gumball.

# Usefule Commands / Tools

## The Basics

`Move`  
`Rotate`  
`Copy`  
`ArrayLinear`: multiple copies along a line, all at the same distance  
`ExtrudeCrv` e.g. for 3 D bars  
`ortho`: toggles between contraining to the x/y axis and free placement  


## Other useful commands

`PrintDisplay`  

`GumballRelocate`
