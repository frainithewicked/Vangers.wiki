## ``` Overview ```

Surmap was one of the main programs used for making the worlds and their intricacies in Vangers. This fork has edited surmap to avoid some crashes and make it more usable. An overview of current changes from the source are included here:

```
1. FPS cap limited to 30 
2. Null returns to avoid crashing when a null value is given
3. Edits in how 'VALOC's are saved to avoid save failure
4. English translation for the 'Mobile Locations Menu'
5. Additions in how animations are read to allow for compressed animation editing
```
This page acts as an explanation for how to use Surmap and how its functions work. It will continue to be updated as more is cleared up.

## ``` Basic Function ```
Surmap is largely controlled through menus, but there are several necessary things to note for navigation.

 First, moving your mouse to the corners of the screen will dictate where the camera will move. Your coordinates and some other details about the programs current status, i.e., tools or brush size, will be located in the top left of your program. 

In the top right, several buttons will be available. The first button, "2D" on launch, dictates your physical rendering mode. If you click on it, the program will change to a 3D rendering and back. The camera will not pan if you are hovering over these buttons.

The second button, "COL" on launch, dictates the color of your map render. If you click on it, the program will change to the "ALT" color mode, a monochrome view of the map.

Finally, the Track button, "Track OFF" on launch. This tool was likely used to create roads, however at the moment it is largely non-functioning. Out of bounds memory causes crashes when attempting to understand how track generation functions. This is being looked into!

#####  ``` Misc keybinds ``` 

Pressing 'Tab' will enable visual measurements along the map.

Pressing '9' will show a visual representation of your location on the map. 

Pressing 'Space' will insert a sphere in your mouse's location

Pressing '+/=' and '-' will zoom in and out of the map. Holding 'ctrl' while pressing these keys will increase the amount zoomed in or out, as well as speeding up camera panning.

Pressing '[' and ']' will increase and decrease the size of the rendered inside of Surmap.

## ``` ↳ Main Menu ```
**The main menu of Surmap can be opened by pressing the "enter" key, and includes most of Surmaps functions. The following functions will be listed and explained below.**


####  ``` Goto... ```
Opening this menu will allow you to set exact  coordinates for where you want to position your camera. After inserting, press enter to go to the desired location.

#### ``` ↳ Mode Menu ```

The mode menu is arguably the largest in the game, so it will have some subcategories to describe its usage.

###### ``` Terrain settings ```

1) Current Terrain

The current terrain dictates what type of terrain you are using. It is essentially your color picker. While highlighted, press your left and right arrow keys to cycle through the types of terrain. You might be able to use the color palette on the bottom left of your screen for guidance.

2) Terrain Filters

These filters decide what terrain you are allowed to paint on. 0 is off, 1 is on. For example, if you are using terrain type one and only terrain type 2 is enabled, you will only be able to paint on terrain type 2. If the terrain type filter is disabled for the terrain you are currently using, you will be able to color terrain without increasing or decreasing depth.

3) Level Filters

Currently unwritten, as use is unsure.

######  ``` Flood ```
 Lets you flood large areas depending on height. 'Flood by Terrain Type' allows you to choose what type of terrain you want to use when you flood, and 'Flood Level' chooses what level of the map to flood.

//+ Drift
Seems similar to flood? Exact details unknown.

###### ``` Toolzer ```

This is a 'brush' of sorts. The settings are largely self explanatory, and to switch between either Toolzer or GeoNet you will need to hover over one of the settings and press enter, changes unneeded. Radius will change the size of your brush, the 'smooth zone' when your brush starts to cut off and plateau and the 'smooth mode' how the program decides to smooth your brush. The delta setting seems to determine how much pressure your brush holds.

###### ``` GeoNet ```

Currently unwritten, as use is unsure.

#### ``` ↳ WIP ```