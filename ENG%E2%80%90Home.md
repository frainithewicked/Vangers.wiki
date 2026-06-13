<div align="center">

## Building under Linux 

</div>



###### 1. Install the required dependencies



 _Debian/Ubuntu_

```
sudo apt-get install cmake libsdl2-dev libsdl2-net-dev libogg-dev libvorbis-dev libavcodec-dev libavformat-dev libavutil-dev git

```
 _Arch_

```
sudo pacman -S --needed base-devel cmake sdl2 sdl2_net libogg libvorbis ffmpeg git
```

***

###### 2. Download and install Clunk
```
git clone https://github.com/stalkerg/clunk
cmake -DCMAKE_INSTALL_PREFIX=/usr . && make && sudo make install
```


###### 3. Build Vangers
```
git clone https://github.com/KranX/Vangers.git
cd Vangers 
mkdir build && cd build && cmake  ..
make
```
<div align="center">

## Building under Windows (64/32)

</div>

#### 64 bit

###### 1. Setup
Install '[MSYS2](https://www.msys2.org/)' to grant your windows machine accessibility to the pacman command. You do not need to launch the MSYS2 terminal. Rather, inside your MSYS2 directory (You will likely find this in  `C:\msys64\`) there should be a 'mingw64.exe' file. Run this executable, and install the following dependencies:
```
pacman -S --needed --noconfirm git unzip mingw-w64-x86_64-ninja mingw-w64-x86_64-gcc mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL2_net mingw-w64-x86_64-cmake mingw-w64-x86_64-libogg mingw-w64-x86_64-libvorbis mingw-w64-x86_64-nasm mingw-w64-x86_64-yasm mingw-w64-x86_64-make mingw-w64-x86_64-ffmpeg
```
Once the dependencies are installed, build Vangers and enter its file hierarchy:
```
git clone https://github.com/KranX/Vangers/
cd Vangers
```

###### 2. Dependencies (x2) Electric Boogaloo
We will now build and install Clunk inside of this directory...
```
git clone --depth 1 https://github.com/stalkerg/clunk.git clunk
mkdir -p clunk/build && cd clunk/build
cmake -DCMAKE_INSTALL_PREFIX=/mingw64 -G Ninja ..
ninja
ninja install
cd ../..
```
...And continue to do the same with FFMPEG:

```
git clone --depth 1 --branch release/6.0 https://git.ffmpeg.org/ffmpeg.git ffmpeg
cd ffmpeg
./configure --enable-shared --prefix=/mingw64 --disable-everything --enable-swscale --enable-zlib --enable-demuxer=avi,rawvideo --enable-decoder=png,rawvideo,h264 --enable-parser=png --enable-protocol=file --disable-d3d11va --disable-dxva2 --disable-doc --disable-ffplay --disable-ffprobe --disable-ffmpeg --disable-static --disable-bzlib --disable-libopenjpeg --disable-iconv
mingw32-make -j4
mingw32-make install
cd ..
```
###### 3. Final build and setting up
Finally, we can build Vangers from source!

```
mkdir -p build && cd build
cmake -DCMAKE_BUILD_TYPE=Debug -G Ninja ..
ninja
cd ..
```
Following this, Vangers will be successfully built, but it will need some more dependencies given to it. Perform the following command to give it these dependencies. Your new executable will be stored in 'vangers/bin' under your initial clone folder.

```
mkdir -p vangers/bin
cp /mingw64/bin/SDL2.dll vangers/bin/
cp /mingw64/bin/SDL2_net.dll vangers/bin/
cp /mingw64/bin/avcodec-60.dll vangers/bin/
cp /mingw64/bin/avformat-60.dll vangers/bin/
cp /mingw64/bin/avutil-58.dll vangers/bin/
cp /mingw64/bin/libogg-0.dll vangers/bin/
cp /mingw64/bin/libvorbis-0.dll vangers/bin/
cp /mingw64/bin/libvorbisfile-3.dll vangers/bin/
cp /mingw64/bin/zlib1.dll vangers/bin/
cp /mingw64/bin/libgcc_s_seh-1.dll vangers/bin/
cp /mingw64/bin/libstdc++-6.dll vangers/bin/
cp /mingw64/bin/libwinpthread-1.dll vangers/bin/
cp /mingw64/bin/libva.dll vangers/bin/
cp clunk/build/libclunk.dll vangers/bin/
cp build/src/vangers.exe vangers/bin/
cp build/server/vangers_server.exe vangers/bin/
cp -r data/* vangers/bin/
```
This will provide you with all the DLLs you need.
***

#### 32 bit
###### 1. Setup
If you wish to build Vangers in 32 bit form, you must first open 'mingw32.exe' inside of your msys folder and install the following dependencies:
```
pacman -S --needed --noconfirm git unzip pkconf mingw-w64-i686-ninja mingw-w64-i686-gcc mingw-w64-i686-SDL2 mingw-w64-i686-SDL2_net mingw-w64-i686-cmake mingw-w64-i686-libogg mingw-w64-i686-libvorbis mingw-w64-i686-nasm mingw-w64-i686-yasm mingw-w64-i686-make mingw-w64-i686-diffutils mingw-w64-i686-ffmpeg mingw-w64-i686-pkgconf
```
Once the dependencies are installed, build Vangers and enter its file hierarchy:
```
git clone https://github.com/KranX/Vangers/
cd Vangers
```
###### 2. Dependencies (x2) Electric Boogaloo
We will now build and install Clunk inside of this directory...
```
git clone --depth 1 https://github.com/stalkerg/clunk.git clunk
mkdir clunk/build
cd clunk/build
cmake -DCMAKE_INSTALL_PREFIX=/mingw32 -G Ninja ..
ninja
ninja install
cd ../..
```
...And continue to do the same with FFMPEG:

```
git clone --depth 1 --branch release/6.0 https://git.ffmpeg.org/ffmpeg.git ffmpeg
cd ffmpeg
./configure --enable-shared --prefix=/mingw32 --disable-everything --enable-swscale --enable-zlib --enable-demuxer=avi,rawvideo --enable-decoder=png,rawvideo,h264 --enable-parser=png --enable-protocol=file --disable-d3d11va --disable-dxva2 --disable-doc --disable-ffplay --disable-ffprobe --disable-ffmpeg --disable-static --disable-bzlib --disable-libopenjpeg --disable-iconv --disable-lto --disable-avx --disable-avx2 --disable-avx512 --disable-fma4 --disable-fma3 --disable-inline-asm
mingw32-make -j4
mingw32-make install
cd ..

```
###### 3. Final build and setting up
Finally, we can build Vangers from source!
```
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Debug -G Ninja ..
ninja
cd ..

```
Following this, Vangers will be successfully built, but it will need some more dependencies given to it. Perform the following command to give it these dependencies. Your new executable will be stored in 'vangers/bin' under your initial clone folder.

```
mkdir -p vangers-release/bin
cp /mingw32/bin/SDL2.dll vangers/bin/
cp /mingw32/bin/SDL2_net.dll vangers/bin/
cp /mingw32/bin/avcodec-60.dll vangers/bin/
cp /mingw32/bin/avformat-60.dll vangers/bin/
cp /mingw32/bin/avutil-58.dll vangers/bin/
cp /mingw32/bin/libogg-0.dll vangers/bin/
cp /mingw32/bin/libvorbis-0.dll vangers/bin/
cp /mingw32/bin/libvorbisfile-3.dll vangers/bin/
cp /mingw32/bin/zlib1.dll vangers/bin/
cp /mingw32/bin/libgcc_s_dw2-1.dll vangers/bin/ 2>nul || cp /mingw32/bin/libgcc_s_seh-1.dll vangers/bin/
cp /mingw32/bin/libstdc++-6.dll vangers/bin/
cp /mingw32/bin/libwinpthread-1.dll vangers/bin/
cp /mingw32/bin/libva.dll vangers/bin/
cp clunk/build/libclunk.dll vangers/bin/
cp build/src/vangers.exe vangers/bin/
cp build/src/vangers.pdb vangers/bin/
cp build/src/vangers.exe vangers/bin/vangers_debug.exe
strip vangers/bin/vangers.exe
cp build/server/vangers_server.exe vangers/bin/
cp build/server/vangers_server.exe vangers/bin/vangers_server_debug.exe
strip vangers/bin/vangers_server.exe
cp build/surmap/surmap.exe vangers/bin/
cp build/surmap/surmap.pdb vangers/bin/

```
This will provide you with all the DLLs you need.

<div align="center">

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