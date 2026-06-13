<div align="center">

## Building under Linux 

</div>



###### 1. Установите необходимые зависимости


 _Debian/Ubuntu_

```
sudo apt-get install cmake libsdl2-dev libsdl2-net-dev libogg-dev libvorbis-dev libavcodec-dev libavformat-dev libavutil-dev git

```
 _Arch_

```
sudo pacman -S --needed base-devel cmake sdl2 sdl2_net libogg libvorbis ffmpeg git
```

***

###### 2. Скачайте и установите Clunk
```
git clone https://github.com/stalkerg/clunk
cmake -DCMAKE_INSTALL_PREFIX=/usr . && make && sudo make install
```


###### 3. Собрать Вангеров из исходников
```
git clone https://github.com/KranX/Vangers.git
cd Vangers 
mkdir build && cd build && cmake  ..
make
```
<div align="center">

## Сборка игры в Windows (64/32)

</div>

#### 64 bit

###### 1. Настройка
Установите [MSYS2](https://www.msys2.org/), чтобы получить доступ к команде `pacman` на компьютере с Windows. Запускать терминал MSYS2 не нужно. Вместо этого найдите файл `mingw64.exe` в директории MSYS2 (обычно она находится по пути `C:\msys64\`), запустите его и установите следующие зависимости:
```
pacman -S --needed --noconfirm git unzip mingw-w64-x86_64-ninja mingw-w64-x86_64-gcc mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL2_net mingw-w64-x86_64-cmake mingw-w64-x86_64-libogg mingw-w64-x86_64-libvorbis mingw-w64-x86_64-nasm mingw-w64-x86_64-yasm mingw-w64-x86_64-make mingw-w64-x86_64-ffmpeg
```
После установки зависимостей соберите Vangers и перейдите в иерархию файлов игры:
```
git clone https://github.com/KranX/Vangers/
cd Vangers
```

###### 2. Зависимости (x2):  Электрическое Бугало
Теперь мы соберем и установим Clunk в этом каталоге...
```
git clone --depth 1 https://github.com/stalkerg/clunk.git clunk
mkdir -p clunk/build && cd clunk/build
cmake -DCMAKE_INSTALL_PREFIX=/mingw64 -G Ninja ..
ninja
ninja install
cd ../..
```
...И продолжайте делать то же самое с FFmpeg:

```
git clone --depth 1 --branch release/6.0 https://git.ffmpeg.org/ffmpeg.git ffmpeg
cd ffmpeg
./configure --enable-shared --prefix=/mingw64 --disable-everything --enable-swscale --enable-zlib --enable-demuxer=avi,rawvideo --enable-decoder=png,rawvideo,h264 --enable-parser=png --enable-protocol=file --disable-d3d11va --disable-dxva2 --disable-doc --disable-ffplay --disable-ffprobe --disable-ffmpeg --disable-static --disable-bzlib --disable-libopenjpeg --disable-iconv
mingw32-make -j4
mingw32-make install
cd ..
```
###### 3.Финальная сборка и настройка игры
Наконец-то мы можем собрать Вангеров из исходного кода!

```
mkdir -p build && cd build
cmake -DCMAKE_BUILD_TYPE=Debug -G Ninja ..
ninja
cd ..
```
После этого сборка Вангеров пройдет успешно, но для работы программе потребуется добавить дополнительные зависимости. Выполните следующую команду, чтобы их добавить. Ваш новый исполняемый файл будет находиться в директории `vangers/bin` внутри папки, куда вы изначально клонировали репозиторий.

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
Это обеспечит вас всеми необходимыми DLL-файлами.
***

#### 32 bit
###### 1. Настройка
Установите [MSYS2](https://www.msys2.org/), чтобы получить доступ к команде `pacman` на компьютере с Windows. Запускать терминал MSYS2 не нужно. Вместо этого найдите файл `mingw32.exe` в директории MSYS2 (обычно она находится по пути `C:\msys64\`), запустите его и установите следующие зависимости:
```
pacman -S --needed --noconfirm git unzip pkconf mingw-w64-i686-ninja mingw-w64-i686-gcc mingw-w64-i686-SDL2 mingw-w64-i686-SDL2_net mingw-w64-i686-cmake mingw-w64-i686-libogg mingw-w64-i686-libvorbis mingw-w64-i686-nasm mingw-w64-i686-yasm mingw-w64-i686-make mingw-w64-i686-diffutils mingw-w64-i686-ffmpeg mingw-w64-i686-pkgconf
```
После установки зависимостей соберите Vangers и перейдите в иерархию файлов игры:
```
git clone https://github.com/KranX/Vangers/
cd Vangers
```
###### 2. Зависимости (x2):  Электрическое Бугало
Теперь мы соберем и установим Clunk в этом каталоге...
```
git clone --depth 1 https://github.com/stalkerg/clunk.git clunk
mkdir clunk/build
cd clunk/build
cmake -DCMAKE_INSTALL_PREFIX=/mingw32 -G Ninja ..
ninja
ninja install
cd ../..
```
...И продолжайте делать то же самое с FFmpeg:

```
git clone --depth 1 --branch release/6.0 https://git.ffmpeg.org/ffmpeg.git ffmpeg
cd ffmpeg
./configure --enable-shared --prefix=/mingw32 --disable-everything --enable-swscale --enable-zlib --enable-demuxer=avi,rawvideo --enable-decoder=png,rawvideo,h264 --enable-parser=png --enable-protocol=file --disable-d3d11va --disable-dxva2 --disable-doc --disable-ffplay --disable-ffprobe --disable-ffmpeg --disable-static --disable-bzlib --disable-libopenjpeg --disable-iconv --disable-lto --disable-avx --disable-avx2 --disable-avx512 --disable-fma4 --disable-fma3 --disable-inline-asm
mingw32-make -j4
mingw32-make install
cd ..

```
###### 3.Финальная сборка и настройка игры
Наконец-то мы можем собрать Вангеров из исходного кода!
```
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Debug -G Ninja ..
ninja
cd ..

```
После этого сборка Вангеров пройдет успешно, но для работы программе потребуется добавить дополнительные зависимости. Выполните следующую команду, чтобы их добавить. Ваш новый исполняемый файл будет находиться в директории `vangers/bin` внутри папки, куда вы изначально клонировали репозиторий.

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
Это обеспечит вас всеми необходимыми DLL-файлами.

<div align="center">

## Запуск игры (все платформы)

</div>

Чтобы запустить Вангеры после компиляции, вам понадобятся игровые ресурсы из купленной версии игры (в Steam или GOG).

###### 1. Расположение ресурсов

_Steam_

Чтобы найти папку с данными в Steam, перейдите на страницу игры Вангеры в своей библиотеке. Нажмите на значок шестеренки справа и выберите пункт Properties. Затем перейдите на вкладку Installed files и нажмите кнопку Browse...
![...](https://codeberg.org/FRAINI/Vanger-Tweaks/raw/branch/master/WikiSRC/SteamConfENG.png)

Откроется окно проводника. Перейдите в папку `Data`.

_GOG_

Файлы игры Вангеры из GOG были установлены в выбранную вами папку; обычно это `C:\GOG Games\Vangers`. Откройте эту директорию и перейдите в папку `Data`.

###### 1. Настройка сборки

Найдя папку `Data`, скопируйте всё её содержимое в новую папку по вашему выбору. Именно из этой папки вы будете запускать новую сборку игры Вангеры. Скопировав файлы данных, перейдите к месту нахождения скомпилированных файлов игры и скопируйте их. Например, файлы сборки для Linux находятся в `/Vangers/build/src/`, а файлы для Windows, скорее всего, будут в `/Vangers/vangers/bin/` (возможно, мы изменим скрипт установки, чтобы сделать этот процесс удобнее...). 

Скопируйте содержимое этих папок сборки и поместите его в ту же директорию, куда вы ранее скопировали файлы из папки `Data`. Для примера: исполняемый файл игры Вангеры должен находиться в одной папке с такими файлами, как `road.fnt` и `controls.dat`. После выполнения этих действий скомпилированный исполняемый файл должен успешно запускаться!