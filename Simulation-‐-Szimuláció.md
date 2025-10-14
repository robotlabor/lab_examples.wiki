# Ignition Gazebo Harmonic telepítése

Szükséges eszközök telepítése
```
sudo apt-get update
sudo apt-get install curl lsb-release gnupg
```

Gazebo Harmonic telepítése
```
sudo curl https://packages.osrfoundation.org/gazebo.gpg --output /usr/share/keyrings/pkgs-osrf-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/pkgs-osrf-archive-keyring.gpg] https://packages.osrfoundation.org/gazebo/ubuntu-stable $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/gazebo-stable.list > /dev/null
sudo apt-get update
sudo apt-get install gz-harmonic
```

# Szükséges csomagok telepítése

```
sudo apt install ros-jazzy-ros-gz-sim
sudo apt install ros-jazzy-ros-bridge ros-jazzy-ros-gz-image
```

# Wheeltec RosBot szimuláció telepítése

```
cd ~/ros2_ws/src
git clone https://github.com/robotverseny/robotverseny_gazebo24
git checkout jazzy
```

Build
```
cd ~/ros2_ws
colcon build --symlink-install --packages-select robotverseny_application robotverseny_description robotverseny_bringup robotverseny_gazebo 
```

Elérési útvonal beállítása
```
export GZ_SIM_RESOURCE_PATH=$HOME/ros2_ws/install/robotverseny_description/share/robotverseny_description/models:$GZ_SIM_RESOURCE_PATH
```

# Szimuláció futtatása
```
ros2 launch robotverseny_bringup roboworks.launch.py
```


