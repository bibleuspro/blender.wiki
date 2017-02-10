```
mkdir ~/blender-git
cd ~/blender-git
git clone https://github.com/bibleuspro/blender.git
cd blender
git config --file .gitmodules --name-only --get-regexp path
git config --file .gitmodules --get-regexp path | awk '{print $2}'
git submodule update --init --recursive
cd release
git submodule foreach git checkout master
git submodule foreach git pull --rebase origin master
git pull --rebase
```
sudo apt-get update; sudo apt-get install git build-essential

```
./blender/build_files/build_environment/install_deps.sh

sudo apt-get install cmake cmake-curses-gui
```
make -j4 BUILD_CMAKE_ARGS=" -D OPENCOLORIO_ROOT_DIR=/opt/lib/ocio -D OPENEXR_ROOT_DIR=/opt/lib/openexr -D OPENIMAGEIO_ROOT_DIR=/opt/lib/oiio -D WITH_CYCLES_OSL=ON -D WITH_LLVM=ON -D LLVM_VERSION=3.4 -D CYCLES_OSL=/opt/lib/osl -D WITH_CODEC_FFMPEG=ON -D FFMPEG_LIBRARIES='avformat;avcodec;avutil;avdevice;swscale;rt;theoradec;theoraenc;theora;vorbis;vorbisenc;vorbisfile;ogg;x264;openjpeg;openjpeg_JPWL' -D FFMPEG=/opt/lib/ffmpeg"

