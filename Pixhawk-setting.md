# 1. Qgroundcontrol 
This program is used for calibration of pixhawk
to use this program, sudo chmod 666 /dev/ttyACM0



# 2. in ground Control Station (labtop: Master)

## dependencies
we have to use catkin build system not catkin_make workspace 
for that, follow the procedure 
```
sudo apt-get install python-catkin-tools
mkdir mavros_ws
cd mavros_ws
catkin init
```

## **install package mavros + px4_gcs (modified version for kinetic)**

https://drive.google.com/open?id=1m_dq0wMZcBkkOA7ngVwTCJVCyssHr199

## RUN 
after connecting jetson and laptop via IP 

`roslaunch px4_gcs hss.launch`


# 3. in on board Computer (Jetson)
## everything
https://drive.google.com/open?id=1JzViybUmDANLfB1sj5XBEadbklpyMaBN

## **install mavros + rate controller**
https://drive.google.com/open?id=1m_dq0wMZcBkkOA7ngVwTCJVCyssHr199

`git clone http://icsl_Jeon@bitbucket.org/icsl_multirotor/rate_controller.git`



## RUN 
after connecting jetson and laptop via IP 
```
roslaunch mavros px4.launch
roslaunch rate_controller vicon_dob.launch
```


