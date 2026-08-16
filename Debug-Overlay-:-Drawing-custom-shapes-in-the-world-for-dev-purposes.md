## What is this?
This is a set of tools for visualizing arena shapes overlaid on the world using the debug overlay. It can generate code snippets for shapes as well. Be aware that generated code should be verified and cleaned up as necessary. It is meant as a starting point. Please do review existing arenaBoundsCustom shapes in the code base to understand where this code would be used.


### Getting started
With BossmodsReborn loaded in your game enter the debug menu with `/bmr d`. Expand the "In-game overlay" tab.

Choosing a shape template from the drop down menu in the debug overlay.

<img width="1249" height="636" alt="newShapeTemplateToys" src="https://github.com/user-attachments/assets/fd2ddb49-1757-4534-9a95-43c45a943403" />

The shape template populates sliders and buttons for the parameters for the shape. It shows a preview of the code snippet for shapes and there is a code snippet to clipboard button for each.

<img width="1611" height="660" alt="rectShapeButtons" src="https://github.com/user-attachments/assets/6f65193b-624f-45f1-afd1-b406c62e6adc" />

If you add the shape to the Union, Difference, or Additional shapes list for a custom shape then you get new boxes for managing the lists with buttons for moving shapes between lists, removing shapes, and clearing lists entirely.

There are checks in place to make sure that a shape is not added multiple times or to multiple lists. If you push the add shapes button and nothing happens you should check it isn't already in one of the list boxes. If you select a list item in a list box it will flash briefly on screen. This can be helpful to find invisible shapes in Difference Shapes list box for example. Click the list item multiple times if you want it to flash more than once.

<img width="1221" height="864" alt="listManagementTools" src="https://github.com/user-attachments/assets/65272718-20cc-4306-bac7-f2fbd5ff3724" />

There is a checkbox that will show the customArenaBounds drawn on screen like the screen shots I have been showing lately. It is called "Draw Shapes on Arena"

When the list widgets are available there will be buttons for generating the List code. 

When the lists are all empty the list widgets will disappear. You can choose 'No shape template selected' to dismiss the angle visualizer arm and the shape parameter widgets entirely.

### Adding new shape templates

Support can be added for more shapes but it isn't super clean just now. There are 4 places to add to : a list of shape template names, and three switches in various parts of the code. The names for each in order to use a find function to identify where it happens are below. It is possible (probable) that these can be combined in order to somewhat to reduce repetitive pattern matching. The first step is really just getting code merged in favor of incremental improvements rather than this feature growing into a monstrosity that is harder to track everything that is changed.

The shape name has to be added case sensitive to :
private readonly string[] _shapeTemplates =

Then there are three switches that need entries for each Shape

In public void InsertShapesIntoOverlay(string shape) we add a switch branch for Shape name case sensitive and then call the UI widgets to populate what buttons and sliders will appear to set the params as defined in the constructor from Shapes.cs. Then create the shape and pass that shape to the Camera to draw the template on screen.

To start with the shape overlay drawing select a Shape from the drop down in debug graphics overlay.

Shape parameter buttons and sliders adjust per shape. When a shape is saved to one of the Union, Difference, or Additional Lists then a list box widget will appear to show contents.

There is code generation buttons for the various drawn shapes and lists. Then add the buttons for showing code snippets and exporting code or adding shapes to Lists, etc. Look at other switch branches in the method for examples.

The second switch is in public StringBuilder ShapeString(Shape shape). This is the code generation method. Construct the StringBuilder so that it outputs a new() shape for the shape. Do not add a semicolon or comma at the end of the string as that will break the List code generation. For example pushing the 'Copy Circle To Clipboard' button generates something like : new Circle(new WPos(0.19f, 3.02f), 0.50f)
Use the same format in existing branches of this method that interpolate fields directly from the shape object.

The third switch is in public void HighlightSelection(Shape shape) this is a quick camera draw that happens if the List Box widgets are up because a shape has been added to one of the Union, Difference, or Additional Lists. When you highlight a shape listed in one of the list box the shape will flash for a frame so you can tell which shape it is on the overlay. Click multiple times to make it flash.