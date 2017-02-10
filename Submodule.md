https://rogerkeays.com/how-to-build-an-ios-toolchain-for-linux-debian-7
sudo rm -r build_linux
sudo rm -r build_linux_full
```
remove any old llvm versions
# apt-get remove llvm-* libllvm-*
add the llvm-3.4 repos to apt
# echo 'deb http://llvm.org/apt/wheezy/ llvm-toolchain-wheezy-3.4-binaries main' >> /etc/apt/sources.list
# wget -O - http://llvm.org/apt/llvm-snapshot.gpg.key | sudo apt-key add -
# apt-get update
install clang and dependencies
# apt-get install clang-3.4 libclang-3.4-dev llvm-3 4 libtool bison flex automake
add llvm-3.4 libraries to the linker library path
# echo '/usr/lib/llvm-3.4/lib' > /etc/ld.so.conf.d/libllvm-3.4.conf
# ldconfig
create symlinks for llvm headers and config command
# ln -s /usr/lib/llvm-3.4/bin/llvm-config /usr/bin/llvm-config
# ln -s /usr/include/llvm-3.4/llvm /usr/include/llvm
# ln -s /usr/include/llvm-c-3.4/llvm-c /usr/include/llvm-c
```
```
# Submodule 'release/datafiles/locale' (https://git.blender.org/blender-translations.git) registered for path 'release/datafiles/locale'
# Submodule 'release/scripts/addons' (https://git.blender.org/blender-addons.git) registered for path 'release/scripts/addons'
# Submodule 'release/scripts/addons_contrib' (https://git.blender.org/blender-addons-contrib.git) registered for path 'release/scripts/addons_contrib'
Submodule 'source/tools' (https://git.blender.org/blender-dev-tools.git) registered for path 'source/tools'
# Scons
```

```
edit build configuration with: /home/desktop/blender-git/build_linux_lite/CMakeCache.txt run make again to rebuild.
blender installed, run from: /home/desktop/blender-git/build_linux_lite/bin/blender

~/blender-git/blender$ /home/desktop/blender-git/build_linux_lite/bin/blender
launches it
```
 python3.5-dev
not found
```
sudo apt-get update; sudo apt-get install git build-essential \
 libfreetype6-dev \
 libglew-dev \
 libglu1-mesa-dev \
 libjpeg-dev \
 libpng12-dev \
 libsndfile1-dev \
 libx11-dev \
 libxi-dev \
 python3.5-dev \
 libalut-dev \
 libavcodec-dev \
 libavdevice-dev \
 libavformat-dev \
 libavutil-dev \
 libfftw3-dev \
 libjack-dev \
 libmp3lame-dev \
 libopenal-dev \
 libopenexr-dev \
 libopenjpeg-dev \
 libsdl1.2-dev \
 libswscale-dev \
 libtheora-dev \
 libtiff5-dev \
 libvorbis-dev \
 libx264-dev \
 libspnav-dev
```