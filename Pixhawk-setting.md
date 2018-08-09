# 1. Qgroundcontrol 
This program is used for calibration of pixhawk
to use this program, sudo chmod 666 /dev/ACM0



# 2. in ground Control Station (labtop)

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

# 3. in on board Computer (jetson)
## **install mavros**
https://drive.google.com/open?id=1m_dq0wMZcBkkOA7ngVwTCJVCyssHr199

`git clone http://icsl_Jeon@bitbucket.org/icsl_multirotor/rate_controller.git`



