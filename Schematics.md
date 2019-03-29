# Create your file

The first step is to create a project to store your files.

In the control panel, go to File/new/project.

Then name it with the name of your project, here it's "level Sensor".

After that you can go to Projects/LEVEL SENSOR and right click on it to add your schematics -> New/Schematic
And save it immediately with the same name "level Sensor".

# Add components

the components are necessary in order to be able to structure your schematic.

To access to the library, click on the "add part" logo then you have access to all standard components.

You can find basic components (Resistor, Capacitor, Inductor) under RCI in the library.

You can choose 0805 for the footprint.

## External Library

You can add other library by two ways

### Available

- open Library/open Library manager

![open library](https://github.com/iutlongwy/Eagle/blob/master/docs/images/open%20library.png)

- go to tab "Available"
- click on the library (ex: Adafruit)
- click on Use , lower right
- repeat for all libraries needed

Now the new libraries are available in "Add part".

### Manual installation

- download your library
- open Library/open Library manager
- go to tab "In use"
- click on "Browse..."
- search your library downloaded
- open it
- repeat for all libraries needed

Now the new libraries are available in "Add part".

## Placement and connections

- Keep you schematic as clear as possible.
- Don't make long wire connection between components, use name on net for that.
- use symbol for GND or Power (go to library and search "SUPPLY")
- make group of components for function ( connectors, microcontroller, power supply...)
- Always double check connection from datasheet

## Verification

Add the end of the Schematic, you need to check the **ERC**.

Click on the logo ERC at bottom left and you have a new window with all the errors on the schematic, check everything to have **zero error** at the end !

![](https://github.com/iutlongwy/Eagle/blob/master/docs/images/ERC%20LOGO.jpg)

![](https://github.com/iutlongwy/Eagle/blob/master/docs/images/ERC.jpg)

