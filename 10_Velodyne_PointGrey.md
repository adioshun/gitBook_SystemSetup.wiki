# Velodyne_PointGrey

## 1. Velodyne

[velodyne](http://wiki.ros.org/velodyne)


$ Veloview 

### 1.2 Velodyne for ROS  

#### A. ROS dependencies 설치 

`$ sudo apt-get install ros-kinetic-velodyne`  # kinetic버젼 용


#### B. 드라이버 설치 

```
cd 
git clone https://github.com/ros-drivers/velodyne.git
cd velodyne
mkdir src
cp -r velodyne* ./src
catkin_make -j8
source ./devel/setup.bash
```
OR 

```
# INDIGO VERSION
cd ~/catkin_ws/src/ && git clone https://github.com/ros-drivers/velodyne.git
cd velodyne/
rosdep install --from-paths ./ --ignore-src --rosdistro indigo -y
cd ~/catkin_ws/ && catkin_make
```

> ref : [velodyne-ROS wiki](http://wiki.ros.org/velodyne/Tutorials/Getting%20Started%20with%20the%20Velodyne%20VLP16)

#### C. 확인 
```
# Velodyne 노드 실행 & 데이터 수집 
$ roslaunch velodyne_pointcloud VLP16_points.launch
# Now, the necessary nodes are running. You can check this with the following command

# 실행 노드 확인 
$ rosnode list
# You'll can see the messages being published and subscribed in the following topic:

# 메시지 출력 
$ rostopic echo /velodyne_points
# After That, launch rviz, with the "velodyne" as a fixed frame:

# rviz이용 시각화 
$ rosrun rviz rviz -f velodyne
# In the "displays" panel, click "Add", then select "Point Cloud2", then press "OK".
# In the "Topic" field of the new "Point Cloud2" tab, enter "/velodyne_points"
# Congratulations. Now, your Velodyne is ready to builds the "real" world inside your system. Enjoy it.
```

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

```
# INDIGO VERSION
sudo apt-get install ros-indigo-pointgrey-camera-driver
cd ~/catkin_ws/src/ && git clone https://github.com/ros-drivers/pointgrey_camera_driver.git
cd pointgrey_camera_driver
rosdep install --from-paths ./ --ignore-src --rosdistro indigo -y
cd ~/catkin_ws/ && catkin_make
```

List detected cameras:`rosrun pointgrey_camera_driver list_cameras`

Launch camera: `roslaunch pointgrey_camera_driver camera.launch`





### 2.3 Calibration 

#### A. 패키지 설치 및 최초 설정값 확인

```
$ sudo apt-get install ros-indigo-camera-calibration
  # rosdep install camera_calibration
  # rosmake camera_calibration
$ rosrun uvc_camera uvc_camera_node
$ rostopic echo /camera_info  #칼리브레이션 정보가 없으므로 0으로 표기 
```

#### B. 칼리브레이션 수행 

1m 크기 [체스 보드](http://library.isr.ist.utl.pt/docs/roswiki/attachments/camera_calibration(2f)Tutorials(2f)MonocularCalibration/check-108.pdf) 준비 : 8x6의 체스 보드(가로 9개 네모, 교차점 8개, 세로로 7개 세모, 교차점 6개)

```
$ rosrun camera_calibration cameracalibrator.py \
--size 8x6 \ #체스보드 가로,세로 크기
--square 0.108 \ #체스보드 네모의 실체 크기 
image:=/my_camera/image \ # 
camera:=/my_camera
```

![](http://library.isr.ist.utl.pt/docs/roswiki/attachments/camera_calibration(2f)Tutorials(2f)MonocularCalibration/mono_0.png)
위 GUI 상에서 다은 [Youtube](https://www.youtube.com/watch?v=yAYqt3RpT6c)처럼 칼리브레이션 작업 수행하여 `CALIBRATE`버튼 활성화 시 `SAVE`버튼 클릭 
- /tmp/calibarationdata.tar.gz`에 보통 저장 


#### C. ROS용 카메라 파라미터 파일(*.yaml)로 변환

```
cd /tmp; tar zvfx calibarationdata.tar.gz
mv ost.txt ost.ini (??)
rosrun camera_calibration_parsers convert ost.ini camera.yaml
mv camera.yaml ~/.ros/camera_info/camera.yaml
```

#### D. 실행 

```
rosrun uvc_camera uvc_camera_node
rostopic echo /camera_info  #칼리브레이션 정보 D,K,R,P 확인
```

> 참고 : [ROS 로봇 프로그래밍, 표윤석, 217p], [[How to Calibrate a Monocular Camera]](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration), [[ROS_camera_calibration]](http://wiki.ros.org/camera_calibration)


http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration

--- 

## 3. Lidar + Camear Calibration 

### 3.1 Ankitdhall의 방법

> 출처 : [LiDAR-Camera Calibration using 3D-3D Point correspondences, 2017](https://arxiv.org/abs/1705.09785):  [깃허브](https://github.com/ankitdhall/lidar_camera_calibration), [ROS(Kinetic)_lidar_camera_calibration](http://wiki.ros.org/lidar_camera_calibration)

장비 : 카메라(Point Gray Blackfly or ZED camera) + Lidar (VLP-16 +)

목적 : The package finds a rotation and translation that transform all the points in the LiDAR frame to the (monocular) camera frame.

설치 요구 사항 (Git의 `dependencies `폴더 참고)
- [aruco_ros](http://wiki.ros.org/aruco_ros) :  It provides real-time marker based 3D pose estimation using AR markers
- Slightly modified aruco_mapping 


### 3.2. Hector 방식 (2017)

[ROS packages related to calibration of robots and subsystems (cameras, LIDAR, kinematics)](https://github.com/tu-darmstadt-ros-pkg/hector_calibration)

### 3.2 swyphcosmo의 방법 

> 출처 : Camera and LIDAR Calibration and Visualization in ROS: [깃허브](https://github.com/swyphcosmo/ros-camera-lidar-calibration), [youtube](https://www.youtube.com/watch?v=Zc4Ev_ggHIA)

Vagrant제공 

### 3.3 but의 방법

> 출처 : Calibration of RGB Camera with Velodyne LiDAR, 2014: [깃허브](https://github.com/robofit/but_velodyne), [ROS(Hydro)_but_calibration_camera_velodyne](http://wiki.ros.org/but_calibration_camera_velodyne)

요구사항
- ROS Hydro
- PCl 1.7 and
- OpenCV 2.x library