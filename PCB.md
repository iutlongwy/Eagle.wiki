## Import components from Schematics

Now you have finish your schematic, you can switch to the board, to do that just click on the fourth button at the top (you can go back to sch with the same button in brd):


All your components are below the board dimension (if components are missing, check if you have a footprint for them).

## Grid

This is the first important step : change your Grid !

Click on the Grid logo at top left:



Usually I use 0.254mm for standard and 0.127mm for precision tasks (don't forget to change unit to millimeter), display it and change the style to Dots.

**In the command line, copy-paste this command and hit enter :  set Interface.PreferredUnit 2, it's used to change all unit to mm.**

## Design rules

Changing design rules is really important before placing components and routing.

You can change them in "Edit/Design rules..."

* Clearance: keep 0.154mm for everything
* Distance: change Copper/Dimension to 0.5mm and keep drill/hole to 0.154mm
* size: don't change
* Annular Ring: don't change
* Shape: don't change
* Supply: change thermal isolation to 0.154mm
* Masks: don't change
* Misc: check -> check angle

## Dimensions of the board

Change the dimensions before placing components, to do that just move yellow line around the black square (use X,Y coordinate on top left of the board window).

**Don't forget to place dimensions of your board in "20 Dimension" layer (in yellow)**

## Place components

Now you can place your components on the board, don't forget to respect the schematic for the placement of capacitor, resistor, inductor, etc.

* Don't place two components linked away from each other, keep close as possible
* Respect the Drawing file
* don't place two components one over the other !
* Keep place for VIA and tracks
* Use virtual wire (in yellow) to help you during placement (yellow "track" are not real track !!!)

## Routing

After placement, you can route all nets,and place VIA for GND or Power supply

* Use Polygon to connect all GND together and click on "Ratsnest" button to build it.
* Don't make right angle with tracks !
* use 0.254mm track if possible
* don't cross tracks on the same layer, change the layer (you have top and bottom by using VIA)

## Check

Now it's time to check everything:

* Short Circuit between two components are two tracks are track and component
* components placement
* polygon construction
* Power supply and Capacitor placement
* Current in tracks

## Final Step

it's time to place Serigraphy ! All components name or Value on the PCB need to be placed close to their components.
To unlock their position just click on "Reposition Attrib" logo and click on the component, now you can move the name or the value.

check twice your board and you're done !

**Don't forget to save your work on your Drive !**




