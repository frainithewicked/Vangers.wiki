<div align="center">

## Building under Linux 

</div>


 ##### _Debian/Ubuntu_

###### Install the required dependencies

```
sudo apt-get install cmake libsdl2-dev libsdl2-net-dev libogg-dev libvorbis-dev libavcodec-dev libavformat-dev libavutil-dev git
```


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

***
##### _Arch distributions_
###### Install the required dependencies

```
sudo pacman -S --needed base-devel cmake sdl2 sdl2_net libogg libvorbis ffmpeg git
```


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