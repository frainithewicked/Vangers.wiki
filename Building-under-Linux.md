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