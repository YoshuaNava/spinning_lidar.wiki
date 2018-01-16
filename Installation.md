# External dependencies
This are necessary dependencies if you want to perform loop closure with icpslam.


## g2o

To build g2o, you'll first need to install some dependencies via apt-get:

```
sudo apt-get install cmake \
                     libeigen3-dev \
                     libqglviewer-dev-qt4 \
                     libqt4-dev \
                     libsuitesparse-dev \
                     qt4-qmake
```


Then, to build g2o out-of-source, run the following commands:
```
cd workspace
git clone https://github.com/RainerKuemmerle/g2o.git
cd g2o
mkdir build
cd build
cmake ..
make -j4
sudo make install
```

## GTSAM
This is a necessary dependency if you want to perform loop closure with icpslam.

To build GTSAM out-of-source, run the following commands:
```
cd workspace
git clone https://bitbucket.org/gtborg/gtsam.git
cd gtsam
mkdir build
cd build
cmake ..
make -j4
sudo make install
```


# ROS workspace setup

## Install dependencies
```
sudo apt-get install libgazebo7-dev \
                     ros-kinetic-hector-xacro-tools \
                     ros-kinetic-laser-pipeline \
                     ros-kinetic-rosserial-arduino \
                     ros-kinetic-rosserial-python \
                     ros-kinetic-pcl-conversions \
                     ros-kinetic-pcl-ros \
                     ros-kinetic-urg-node
                     
```

## Create ROS workspace
```
mkdir -p DD2465_ws/src
cd DD2465_ws/src
catkin_init_workspace
cd ..
echo "export DD2465_WS='$(pwd)'" >> ~/.bashrc
echo "source $(pwd)/devel/setup.bash" >> ~/.bashrc
catkin_make
```


## Clone ROS packages
```
bash
cd $DD2465_WS/src
git clone https://github.com/YoshuaNava/spinning_lidar.git

```

## Build
```
bash
cd $DD2465_WS
catkin_make -DCMAKE_BUILD_TYPE=Release
```

