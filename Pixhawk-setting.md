# 0. See Ubuntu init in ROS_tutorial wiki

# 0. mavros install 
follow the instruction here
https://dev.px4.io/kr/ros/mavros_installation.html

for geograpic error 
```
cd /home/donghee/catkin_ws/src/mavros/mavros/scripts
sudo ./install_geographiclib_dataset.sh
```

# 1. Qgroundcontrol 
This program is used for calibration of pixhawk
to use this program, sudo chmod 666 /dev/ttyACM0

## Some settings

CBRK_USB_CHK -> disable
CBRK_IO_SAFETY -> disable

## Flight Modes settings 
1. Mode channel setting -> Flight mode1 : manual(RC remocon) / Flight mode6: position (sp in ros)
2. Kill switch channel 
3. Sadly, pixhawk can receive only 6 channels 
# 2. in ground Control Station (labtop: Master)



## dependencies
we have to use catkin build system not catkin_make workspace 
for that, follow the procedure 
```
sudo apt-get install python-catkin-tools
sudo apt-get install ros-kinetic-qt-build
mkdir mavros_ws
cd mavros_ws
catkin init

```

### Also BOOST_JOIN error ;






## **install package mavros + px4_gcs (modified version for kinetic)**

https://drive.google.com/open?id=1m_dq0wMZcBkkOA7ngVwTCJVCyssHr199
## optional: px4 firmware
https://icsl_Jeon@bitbucket.org/icsl_multirotor/px4.git
## RUN 
after connecting jetson and laptop via IP 

`roslaunch px4_gcs hss.launch`


# 3. in on board Computer (Jetson)
## to be downloaded 
https://drive.google.com/open?id=1JzViybUmDANLfB1sj5XBEadbklpyMaBN

## **install mavros + rate controller**
https://drive.google.com/open?id=1m_dq0wMZcBkkOA7ngVwTCJVCyssHr199

`git clone http://icsl_Jeon@bitbucket.org/icsl_multirotor/rate_controller.git`

## before install
```
sudo pip install future
sudo apt-get install ros-kinetic-control-toolbox 
```




## RUN 
after connecting jetson and laptop via IP 
```
roslaunch mavros px4.launch
roslaunch rate_controller vicon_dob.launch
```

## Futaba(t10j) -> rc/in of mavros node 

### additional switch setting : 
1. press and hold + key
2. AUX CHAN 
3. assign Sw + button to 5~ 8 channels 

### axes 
1. throttle (thrust)
2. pitch 
3. roll 
4. yaw
5. F switch -> kill switch (-1,1 binary)  
6. D switch -> Mode change btw rc and setpoint mode (will be implemented) 
7. B switch -> freeze there   

## RC out 
channels[0:7] => motors PWM - 900 off / 1200 normal
