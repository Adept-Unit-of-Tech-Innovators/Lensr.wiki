# Placing Objects
Objects can be placed in the scene by pressing specific keys on the keyboard while in edit mode. The keys are mapped to different types of objects as follows:
* Q - Ray Source
* W - Beam Source
* E - Full Point Source
* R - Partial Point Source
* A - Line Mirror
* S - Ellipse Mirror
* D - Arc Mirror
* F - Funny Mirror
* L - Lens
* P - Prims
* Z - Gaussian Rolloff Filter
* X - Brickwall Filter
* C - Light Sensor
* V - Light Eater

To enter the edit mode, press the **E** key. Once in edit mode, pressing any of the above keys will allow you to place the corresponding object at the current mouse position.  

# Editing Objects
## Basics
Once an object is placed, it can be edited by clicking on it. This will open the object's edit mode. In this mode, you can modify the object's properties, position and size. For instance, when a beam light source object is in edit mode, you can adjust its wavelength and brightness or move it around. Similarly, for every mirror you can adjust its reflectivity or its position and size.

To exit the edit mode of an object, press ENTER or ESC. Alternatively you can simply click anywhere outside the object.

## Scaling objects
You can scale object by dragging around the red edit points. The way you scale object varies between them as follows:

* Line objects: the two edit points control the position of the two vertices that make up the line. You can hold Shift to make the line snap to the nearest angle that is a multiple of 45°. You can hold Alt to make the line expand both ways from the center point.
* Arc: the two red edit points work the same as line except they control the start and end point of the arc. Additionally, there's a third edit point that controls that defines the curvature of the arc. The arc will always intersect all three edit point points.
* Prism: the three edit points control the position of the three vertices that make up the triangle.
* Lens: the four red edit points work similarly like in line objects. Apart from them, the other four green points control the rotation of the lens. By holding Shift the angle of rotation will snap to closest multiple of 45° and Alt, to the closest multiple of 90°. Lastly, there are two yellow edit points, one on each of the arc vertices. They adjust the curvature of corresponding arcs.
* Other: Idk

## Moving objects
In Lensr you have two options of moving your object: by dragging around the BLUE (?) edit point or pressing the arrow keys on your keyboard. Each arrow key corresponds to the direction the object you're editing will move in. Each key press will move the object by 10px in that direction. Holding SHIFT decreases that distance to 1px.

## Duplicating objects
You can duplicate the selected object by pressing Crtl + D. Duplicating an object spawns it's copy 10px towards the bottom left corner.

## Deleting objects
Deleting the selected object is as simple as pressing the red "Delete" button. Alternatively you can press the delete key.

## Undo/redo
If you'd like to revert a change you've made, you can do just that by hitting Crtl + Z. You can also redo with Crtl + Y or Ctrl + Shift + Z. Lensr will remember up to 1000 previous states of your project.

# Managing Lensr Projects
Ever wanted to share your Lensr project to your friend? Perhaps you're a teacher and you want to share your triplet lens design built in Lensr to your students as a part of a fun and interactive class? Well you're in luck! Exporting and importing your projects is very easy in our app. All that's needed is pressing Crtl + E. This brings up a a file explorer window. You can pick the location and the name of the save file. The save file is a .lensr file that stores position, size, rotation and parameters of all the objects in your project. You can share this file to others via your preferred file transportation method.

Loading your saved is equally simple. You need to press Crtl + O which also opens a file explorer window. You need to locate your .lensr save file and open it. CAREFUL! Loading your project will delete all object currently on the scene and replace them with the objects from the loaded file. Make sure to save your current project before loading another.

Once your project is loaded, you can overwrite the save file with the current state of the app by simply pressing Ctrl + S.

You can also delete all objects on the scene by clicking Ctrl + N
