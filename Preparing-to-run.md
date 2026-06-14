
## Running the game (all platforms)

</div>

To run Vangers now that it is compiled, the user will need access to all the assets packaged with purchased versions of Vangers (Steam or GOG releases).

###### 1. Resource locations

 _Steam_

To locate the data folder on steam, first navigate to the Vangers launch page inside of your library. Press the 'gear' icon to the right of the page and open the properties section. Next, navigate to the 'Installed files' tab, and press 'Browse...'
![...](https://codeberg.org/FRAINI/Vanger-Tweaks/raw/branch/master/WikiSRC/SteamConfENG.png)

Your file explorer will open. Proceed to open the `Data`  folder.

_GOG_

Your GOG Vangers files were installed in a location of your choosing, however the typical install point is `C:\GOG Games\Vangers`. Open this directory and proceed to open the `Data` folder. 

###### 1. Build setup

Now that you have located the Data folder, copy all of its contents and transfer them to a new folder of your choosing. This folder where be where you will run your new Vangers build. After pasting the contents, navigate to your build location and copy all of your build files. For example, Linux build files will be located in `/Vangers/build/src/` while your Windows build files will likely be located in  `/Vangers/vangers/bin/` (We might change the install script to make that a bit less awkward...). 

Copy the contents of these build folders and paste them into the same directory as you did with your Data files. As an example of the hierarchy, your Vangers executable should be in the same folder as files such as 'road.fnt' and 'controls.dat'. After doing all of this, your built executable should run perfectly!