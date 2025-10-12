# Prepare the work environment
1. Turn on the laptop and the robot platform. Make sure to connect the robot platform to WiFi Internet. 
2. Prepare a terminal with 4 windows, 2 for connecting to the robot platform via ssh, 2 that work locally. 

# Turn on the robot platform's equipment
```
source /opt/ros/jazzy/setup.bash
source ros2_ws/install/setup.bash
```
```
ros2 launch turn_on_wheeltec_robot turn_on_wheeltec_robot.launch.py
```
# Examine ROS 2 nodes and topics connected to sensing
```
ros2 node list
ros2 topic list
```
```
ros2 topic info /scan
ros2 topic info /image_raw
ros2 topic info /imu
```
```
ros2 topic hz /scan
ros2 topic hz /image_raw
ros2 topic hz /imu
```
```
ros2 topic echo /scan --once
ros2 topic echo /scan
```
```
ros2 topic echo /image_raw --once
ros2 topic echo /image_raw
```

# Visualize the camera and 2D laser scanner sensors
```
ros2 run rviz2 rviz2
```


# A munkakörnyezet előkészítése
1. Kapcsold be a laptopot és a robotplatformot. Győződj meg róla, hogy a robotplatform WiFi-n keresztül csatlakozik az internethez.  
2. Készíts elő egy terminált 4 ablakra osztva: 2 ablakot a robotplatformhoz való ssh kapcsolathoz, 2 ablakot a helyi munkához.  

# A robotplatform eszközeinek bekapcsolása
``` 
source /opt/ros/jazzy/setup.bash
source ros2_ws/install/setup.bash
``` 
``` 
ros2 launch turn_on_wheeltec_robot turn_on_wheeltec_robot.launch.py
``` 

# ROS 2 csomópontok és érzékelőkhöz kapcsolódó topikok vizsgálata
``` 
ros2 node list
ros2 topic list
``` 
``` 
ros2 topic info /scan
ros2 topic info /image_raw
ros2 topic info /imu
``` 
``` 
ros2 topic hz /scan
ros2 topic hz /image_raw
ros2 topic hz /imu
``` 
``` 
ros2 topic echo /scan --once
ros2 topic echo /scan
``` 
``` 
ros2 topic echo /image_raw --once
ros2 topic echo /image_raw
``` 

# A kamera és a 2D lézerszkenner adatainak megjelenítése
``` 
ros2 run rviz2 rviz2
``` 


