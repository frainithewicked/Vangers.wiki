<div align="center">

## Building under Linux 

</div>



###### Install the required dependencies



##### _Debian/Ubuntu_

```
sudo apt-get install cmake libsdl2-dev libsdl2-net-dev libogg-dev libvorbis-dev libavcodec-dev libavformat-dev libavutil-dev git
```
##### _Arch_

```
sudo pacman -S --needed base-devel cmake sdl2 sdl2_net libogg libvorbis ffmpeg git
```

***

###### Download and install Clunk
```
git clone https://github.com/stalkerg/clunk
cmake -DCMAKE_INSTALL_PREFIX=/usr . && make && sudo make install
```


###### Build Vangers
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

Install '[MSYS2](https://www.msys2.org/)' to grant your windows machine accessibility to the pacman command. You do not need to launch the MSYS2 terminal. Rather, inside your MSYS2 directory (You will likely find this in  `C:\msys64\`) there should be a 'mingw64.exe' file. Run this executable, and install the following dependencies:
```
pacman -S --needed --noconfirm git unzip mingw-w64-x86_64-ninja mingw-w64-x86_64-gcc mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL2_net mingw-w64-x86_64-cmake mingw-w64-x86_64-libogg mingw-w64-x86_64-libvorbis mingw-w64-x86_64-nasm mingw-w64-x86_64-yasm mingw-w64-x86_64-make mingw-w64-x86_64-diffutils mingw-w64-x86_64-ffmpeg
```
Once the dependencies are installed, build Vangers and enter its file hierarchy:
```
git clone https://github.com/KranX/Vangers/
cd Vangers
```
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
Finally, we can build Vangers from source!
```
mkdir -p build && cd build
cmake -DCMAKE_BUILD_TYPE=Debug -G Ninja ..
ninja
cd ..
```

***

#### 32 bit

If you wish to build Vangers in 32 bit form, you must first open 'mingw32.exe' inside of your msys folder and install the following dependencies:
```
pacman -S --needed --noconfirm git unzip mingw-w64-i686-ninja mingw-w64-i686-gcc mingw-w64-i686-SDL2 mingw-w64-i686-SDL2_net mingw-w64-i686-cmake mingw-w64-i686-libogg mingw-w64-i686-libvorbis mingw-w64-i686-nasm mingw-w64-i686-yasm mingw-w64-i686-make mingw-w64-i686-diffutils mingw-w64-i686-ffmpeg
```
Once the dependencies are installed, build Vangers and enter its file hierarchy:
```
git clone https://github.com/KranX/Vangers/
cd Vangers
```
We will now build and install Clunk inside of this directory...
```
git clone --depth 1 https://github.com/stalkerg/clunk.git clunk
mkdir -p clunk/build && cd clunk/build
cmake -DCMAKE_INSTALL_PREFIX=/mingw32 -G Ninja ..
ninja
ninja install
cd ../..
```
...And continue to do the same with FFMPEG:

```
git clone --depth 1 --branch release/6.0 https://git.ffmpeg.org/ffmpeg.git ffmpeg
cd ffmpeg
./configure --enable-shared --prefix=/mingw32 --disable-everything --enable-swscale --enable-zlib --enable-demuxer=avi,rawvideo --enable-decoder=png,rawvideo,h264 --enable-parser=png --enable-protocol=file --disable-d3d11va --disable-dxva2 --disable-doc --disable-ffplay --disable-ffprobe --disable-ffmpeg --disable-static --disable-bzlib --disable-libopenjpeg --disable-iconv
mingw32-make -j4
mingw32-make install
cd ..
```
Finally, we can build Vangers from source!
```
mkdir -p build && cd build
cmake -DCMAKE_BUILD_TYPE=Debug -G Ninja ..
ninja
cd ..
```
