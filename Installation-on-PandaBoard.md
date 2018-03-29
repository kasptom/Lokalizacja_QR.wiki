Notes:
* Installation process was made on Ubuntu 12.04 for ARM
* Packages used in cross compilation are for armhf (armv7l - the result of `uname -m command`)

### 1. On your PC
#### 1.1 Download OpenCV, version 3.1.0:
```
wget -O opencv.zip https://github.com/Itseez/opencv/archive/3.1.0.zip
unzip opencv.zip`

wget -O opencv_contrib.zip https://github.com/Itseez/opencv_contrib/archive/3.1.0.zip
unzip opencv_contrib.zip
```
Rename opencv-3.1.0 to opencv and opencv_contrib-3.1.0 to opencv_contrib, place them in the same directory.

```
mv opencv-3.1.0 opencv
mv opencv_contrib-3.1.0 opencv_contrib

mkdir OpenCV-3.1.0; mv opencv OpenCV-3.1.0; mv opencv_contrib OpenCV-3.1.0
```

#### 1.2 Make sure you have proper compilers for cross compilation 
NOTES: 
* do not download later versions as it may cause problem to run *.so files on PandaBoard
* make sure that package ends with "gnueabihf"

```
sudo apt-get install gcc-4.7-arm-linux-gnueabihf
sudo apt-get install g++-4.7-arm-linux-gnueabihf
```

Some components of cross compilers need to be manually installed (at least on Linux Mint 18 PC):
Make sure that in your `/usr/lib` after installation of the cross compilers you've got arm-linux-gnueabihf directory, then download and place on proper directory packages from:

https://packages.debian.org/jessie/armhf/libpython2.7-dev/download

https://packages.debian.org/jessie/armhf/libpython2.7/download

You can use below commands:
```
cd
wget http://ftp.pl.debian.org/debian/pool/main/p/python2.7/libpython2.7-dev_2.7.9-2+deb8u1_armhf.deb
dpkg -x libpython2.7-dev_2.7.9-2+deb8u1_armhf.deb libpython2.7-dev_2.7.9-2_armhf_extracted

sudo cp -r libpython2.7-dev_2.7.9-2_armhf_extracted/usr/include/* /usr/include/
sudo cp -r libpython2.7-dev_2.7.9-2_armhf_extracted/usr/lib/* /usr/lib/

rm -r libpython2.7-dev_2.7.9-2_armhf*


wget http://ftp.pl.debian.org/debian/pool/main/p/python2.7/libpython2.7_2.7.9-2+deb8u1_armhf.deb
dpkg -x libpython2.7_2.7.9-2+deb8u1_armhf.deb libpython2.7_2.7.9-2_armhf_extracted

sudo cp -r libpython2.7_2.7.9-2_armhf_extracted/usr/include/* /usr/include/
sudo cp -r libpython2.7_2.7.9-2_armhf_extracted/usr/lib/* /usr/lib/

rm -r libpython2.7_2.7.9-2_armhf*
```

#### 1.3 Cross compile files for PandaBoard:
1) Go to your OpenCV-3.1.0/opencv directory
2) `mkdir armhf_build`
3) `cd armhf_build`
4) Run cmake with the proper settings:
```
cmake -D CMAKE_BUILD_TYPE=RELEASE \
    -D CMAKE_INSTALL_PREFIX=./armhf_install \
    -D INSTALL_PYTHON_EXAMPLES=OFF \
    -D INSTALL_C_EXAMPLES=OFF \
    -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules \
    -D PYTHON_EXECUTABLE=~/.virtualenvs/cv/bin/python \
    -D ENABLE_PRECOMPILED_HEADERS=OFF \
    -D BUILD_EXAMPLES=OFF \
    -D BUILD_TESTS=OFF \
    -D BUILD_PERF_TESTS=OFF \
    -D CMAKE_TOOLCHAIN_FILE=../platforms/linux/arm-gnueabi.toolchain.cmake \
    -D CMAKE_C_COMPILER=/usr/bin/arm-linux-gnueabihf-gcc-4.7 \
    -D CMAKE_CXX_COMPILER=/usr/bin/arm-linux-gnueabihf-g++-4.7 \
    -D SOFTFP=OFF \
    -D PYTHON2_EXECUTABLE=/usr/bin/python2.7 \
    -D PYTHON_INCLUDE_DIR=/usr/include/python2.7 \
    -D PYTHON_INCLUDE_DIR2=/usr/include/arm-linux-gnueabihf/python2.7 \
    -D PYTHON_LIBRARY=/usr/lib/arm-linux-gnueabihf/libpython2.7.so \
  -D PYTHON2_NUMPY_INCLUDE_DIRS=/usr/lib/python2.7/dist-packages/numpy/core/include/ \
..
```
5) Then (from armhf_build directory) build with `make`. To run with many jobs at once you can use 
```
make -j<number_of_your_cpu_cores>
```
for example:
```
make -j4
```
It may take several minutes.

6) From the same directory run 
```
make install
```

7) Modify `armhf_build/armhf_install/lib/pkgconfig/opencv.pc` file (correct paths so that `lib/`, `include/` and `share/` directories have the correct paths.

8) Copy `armhf_install` directory to your PandaBoard, e.g. by using scp command:
```
scp -r armhf_install <username>@<ip_address_of_your_panda_board>:
```
(remember about the colon (`:`) at the end of the command)
After this command you should find armhf_install directory in <username> home directory of your PandaBoard.

### 2. On your PandaBoard
#### 2.1 Copy cross-compiled files
`lib/` and `include/` to `/usr/` directory, `share/OpenCV/` to `/usr/share/` (requires `sudo`)

#### 2.2 Install basic packages
```
sudo apt-get install build-essential cmake pkg-config
```
#### 2.3 Install libraries used by OpenCV for image and video processing
```
sudo apt-get install libjpeg8-dev libtiff5-dev libjasper-dev libpng++-dev
```
```
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
sudo apt-get install libxvidcore-dev libx264-dev
```
#### 2.4 Install libraries used for better calculation performace
```
sudo apt-get install libatlas-base-dev gfortran
```
#### 2.5 Install python dev headers and pip installation tool
```
sudo apt-get install python2.7-dev python3.5-dev
sudo apt-get install pip
```
#### 2.6 Install and configure virtualenvwrapper 
```
sudo pip install virtualenv virtualenvwrapper
sudo rm -rf ~/get-pip.py ~/.cache/pip
```
Append to your ~/.bashrc file the following lines:
>\#virtualenv and virtualenvwrapper <br/>
export WORKON_HOME=$HOME/.virtualenvs <br/>
source /usr/local/bin/virtualenvwrapper.sh <br/>

You can do it with the following commands:
```
echo -e "\n# virtualenv and virtualenvwrapper" >> ~/.bashrc
echo "export WORKON_HOME=$HOME/.virtualenvs" >> ~/.bashrc
echo "source /usr/local/bin/virtualenvwrapper.sh" >> ~/.bashrc
```
Refresh your configuration
```
source ~\.bashrc
```

Create `cv` virtual environment for python use the second command if the first fails:
```
mkvirtualenv cv
```
```
mkvirtualenv cv -p python2
```

Make a link to `cv2.so` in your `cv` virtual environment:
```
ln -s /usr/lib/python2.7/site-packages/cv2.so ~/.virtualenvs/cv/lib/python2.7/site-packages/cv2.so
```

#### 2.7 Install `libzbar-dev` and `libc6`
Try to use
```
sudo apt-get install libzbar-dev
```
Otherwise you can install packages manually from:
https://packages.debian.org/jessie/armhf/libzbar0/download 
https://packages.debian.org/jessie/armhf/libc6/download

Install `zbar` and `image` packages for python:
```
pip install zbar
pip install image
```
Install a patch connected with [the issue](http://stackoverflow.com/questions/21612908/zbar-python-crashes-on-import-osx-10-9-1) with `Zbar` on `armhf` architecture:
```
pip install git+https://github.com/npinchot/zbar.git
```
#### 2.8 Setup your camera:
For this project we use `logitech c930e` camera

Hints:
* Make sure that you (the user) is in `video` group, see [this link](https://ubuntuforums.org/showthread.php?t=1058495).
* You can check if camera works but you have no permission by [taking the picture](https://askubuntu.com/questions/106770/take-a-picture-from-terminal) with super user (`sudo`) privileges.