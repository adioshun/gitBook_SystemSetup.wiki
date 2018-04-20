# Velodyne

$ Veloview 







---

# PointGrey 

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

## PointGrey for Python 

pip install pyflycap2

> [PyFlyCap2](https://matham.github.io/pyflycap2/index.html)


> error : Failed to start with error: PointGreyCamera::start Failed to start capture | FlyCapture2::ErrorType 33 Error starting isochronous stream. --> 

7. Calibration 

> 참고 : ROS 로봇 프로그래밍, 표윤석, 217p