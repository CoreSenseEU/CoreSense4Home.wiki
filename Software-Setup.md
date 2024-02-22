## CoreSense4Home install

1. Create a dedicated workspace and clone this repo in it
```
$ mkdir -p robocup24/src
$ cd robocup24/src
$ git clone https://github.com/CoreSenseEU/CoreSense4Home.git
```

2. Install external dependencies
```
rosdep install --from-paths src --ignore-src -r -y
```

3. Install Whisper

    1. [Install CUDA](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#ubuntu)
    2. Follow instructions on [whisper_ros repo](https://github.com/mgonzs13/whisper_ros)

4. Build
```
colcon build --symlink-install
```

