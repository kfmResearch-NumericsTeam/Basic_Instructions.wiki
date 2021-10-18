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