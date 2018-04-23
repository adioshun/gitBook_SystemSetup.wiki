# Velodyne_PointGrey

## 1. Velodyne

[velodyne](http://wiki.ros.org/velodyne)


$ Veloview 

### 1.2 Velodyne for ROS 

드라이버 설치 
- In Jade: `$ sudo apt-get install ros-jade-velodyne`
- In Indigo: `$ sudo apt-get install ros-indigo-velodyne`



### 1.3 Calibration in ROS



we need to calibrate generate calibration data in YAML file. 

벨로다인에서 제공하는 XML포맷을 YAML포맷으로 변경 `$ rosrun velodyne_pointcloud gen_calibration.py 32db.xml`
- The following command will generate the calibration data in a YAML file from the standard Velodyne XML file: 
- 파일 위치(??) : `catkin_ws/src/velodyne/velodyne_pointcloud/params/VLP16db.yaml`

`my_calibration.yaml`이름으로 저장 ` $ rosrun velodyne_pointcloud gen_calibration.py 32db.xml my_calibration.yaml`
- Save generated 32E calibration data in my_calibration.yaml.

런쳐 실행시 칼리브레이션 파일 지정  `$ roslaunch velodyne_pointcloud 32e_points.launch calibration:=/home/robot/32db.yaml`
- We have to mention the generated calibration YAML file along with the launch file:

rviz 실행 : `$ rosrun rviz rviz -f velodyne`




---

## 2. PointGrey 

BFLY-PGE-31S4C-C

### 2.1 Installation 
> consistency error : Packet size 중간, Packet delay 높게, Jumbo packet(MTU) 최대

1. Download : flycapture2-2.9.3.43-amd64-pkg.tgz [[Link]](https://www.ptgrey.com/support/downloads)

2. Dependent Package 
 - Ubuntu 14.04: `sudo apt-get install libraw1394-11 libgtkmm-2.4-1c2a libglademm-2.4-1c2a libgtkglextmm-x11-1.2-dev libgtkglextmm-x11-1.2 libusb-1.0-0 libglademm-2.4-dev`
 - Ubuntu 12.04: `sudo apt-get install libraw1394-11 libgtk2.0-0 libgtkmm-2.4-dev libglademm-2.4-dev libgtkglextmm-x11-1.2-dev libusb-1.0-0 libglademm-2.4-dev`

3. raw1394
After installing raw1394 you may need to add the raw1394 module to be loaded on start.
To do this just add "raw1394" to the `/etc/modules` file.

4. `sudo sh install_flycapture.sh`

5. Validation 
```
cp -R /usr/src/flycapture ~
cd ~/flycapture/src/FlyCapture2Test
make
FlyCapture2Test
```


6. Run 
 - Applications -> Point Grey Research -> FlyCapture
 - `$ FlyCap2`

> [Getting Started with FlyCapture 2.x and Linux](https://www.ptgrey.com/tan/10548)

### 2.2 PointGrey for Python 

pip install pyflycap2

> [PyFlyCap2](https://matham.github.io/pyflycap2/index.html)


> error : Failed to start with error: PointGreyCamera::start Failed to start capture | FlyCapture2::ErrorType 33 Error starting isochronous stream. --> 

### 2.4 PointGrey for ROS

[pointgrey_camera_driver](http://wiki.ros.org/pointgrey_camera_driver)

### 2.3 Calibration 

```
$ sudo apt-get install ros-indigo-camera-calibration
$ rosrun uvc_camera uvc_camera_node
$ rostopic echo /camera_info
```

> 참고 : ROS 로봇 프로그래밍, 표윤석, 217p


## 3. Lidar + Camear Calibration 

> 출처 : [LiDAR-Camera Calibration using 3D-3D Point correspondences](https://arxiv.org/abs/1705.09785): 2017, [깃허브](https://github.com/ankitdhall/lidar_camera_calibration)

장비 : 카메라(Point Gray Blackfly or ZED camera) + Lidar (VLP-16 +)

목적 : The package finds a rotation and translation that transform all the points in the LiDAR frame to the (monocular) camera frame.

설치 요구 사항 (Git의 `dependencies `폴더 참고)
- [aruco_ros](http://wiki.ros.org/aruco_ros) :  It provides real-time marker based 3D pose estimation using AR markers
- Slightly modified aruco_mapping 

### 3.2 설치 

### A. 
