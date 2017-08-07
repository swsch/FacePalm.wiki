## How to Measure 2d Images

### One-time Preparations

FacePalm comes as a single executable, that should work on a modern Windows computer with .net 4.5 installed. It does not require administrative rights, in fact you can put the executable file where you want. It should work as "portable app", i.e. directly from a USB-drive (in which case you should cultivate the habit of backing up your data somewhere else).

The easiest way to work with FacePalm is to create a dedicated directory containing the program and the definitions file used for the current project, as starting the program will load `Definitions.csv` from the current directory. It will also load the default image `splash.jpg` (currently a 100x100 grid), on which you can place a few points as target practice and to check that the exported data matches your expectations.

![Contents of FacePalm working directory](https://github.com/swsch/FacePalm/blob/master/wiki/FacePalm%20working%20directory.png)

### Usual Workflow

#### Load Picture

Use the _File_ menu to load a picture into the workspace. FacePalm supports the standard formats JPEG and PNG. Loading a picture will erase any points that are currently set, so make sure to save your work before loading the next image.

#### Locate Points

The list on the left hand side shows points, segments and lines. To place a point, select it in the point list, then click the left mouse button on the correct location in the picture. If you "just missed it", don't move the mouse pointer yet. Instead, hit the space bar on the keyboard to select the same point again and wiggle the mouse pointer a bit and click the left mouse button again to improve the placement.

![FacePalm workspace with points, lines and segments](https://github.com/swsch/FacePalm/blob/master/wiki/FacePalm%20workspace.png)

To select the next point, you can either left-click in the list or move the selection with the up/down arrow keys on your keyboard.

#### Save your Work

The _File_ menu lets you save the current session in a zip-Archive. This is highly recommended as it will contain both the picture, the current set of definitions and the currently defined point coordinates. This allows you to continue working on the same picture at a later time, maybe even at a different computer, as long as you have access to the session file.

#### Export Coordinates and Measurements

Once all points are placed, you can export their coordinates and the lengths of the defined line segments to a csv-file. If you choose to save in a "new" file, a leading line with column headings will be created before the data is written. If you choose a file that already exists, only single line with the data of the current picture is appended to the file.