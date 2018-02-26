# PCL 설치 

## apt 설치 (접속에러)
- [공식 설치 가이드](http://pointclouds.org/downloads/linux.html) : 동작 안함
```
add-apt-repository ppa:v-launchpad-jochen-sprickerhof-de/pcl
apt-get update
apt-get install libpcl-all
```
> [에러] add-apt-repository command not found
> - `apt-get install software-properties-common python-software-properties`

## 패키지 설치 
```
wget https://www.dropbox.com/s/9llzm20pc4opdn9/PCL-1.8.0-Linux.deb?dl=0 #파일명 에서 `?dl=0`제거 
dpkg -i PCL-1.8.0-Linux.deb
```

> 출처 : [POINT CLOUD LIBRARY ON UBUNTU 16.04 LTS](https://larrylisky.com/2016/11/03/point-cloud-library-on-ubuntu-16-04-lts/)

# Python PCL 설치 
- [Python bindings for the Point Cloud Library](http://pointclouds.org/news/tags/python)
- 요구 사항 : `Python 2.7.6, 3.4.0, 3.5.2`, `pcl 1.7.0`, `Cython`

## apt 설치 #1 (실패)
```
apt-get install libpcl-dev
apt-get install python-pcl
```

## apt 설치 #2
```
sudo add-apt-repository ppa:v-launchpad-jochen-sprickerhof-de/pcl
sudo apt-get update
sudo apt-get install libpcl-all
```

## conda 설치 (성공, ROS충돌 위험)

```
conda install -c https://conda.anaconda.org/ccordoba12 python-pcl
```
## python-pcl 설치 #1 (성공)

```
apt-get install build-essential
pip install cython==0.25.2
pip install numpy
git clone https://github.com/strawlab/python-pcl.git
cd python-pcl
python setup.py build_ext -i
python setup.py install

# python3 setup.py build
# python3 setup.py install
```
> 참고 : [python-pcl, python 3, ubuntu 14.04](http://adamsteer.blogspot.kr/2016/01/python-pcl-python-3-ubuntu-1404.html)

## python-pcl 설치 #2

```
git clone https://github.com/strawlab/python-pcl.git
cd python-pcl
sudo python setup.py clean
sudo make clean
sudo make all
sudo python setup.py install
```

## 2. 활용

예제

```python
import pcl
import numpy as np
p = pcl.PointCloud(np.array([[1, 2, 3], [3, 4, 5]], dtype=np.float32))
seg = p.make_segmenter()
seg.set_model_type(pcl.SACMODEL_PLANE)
seg.set_method_type(pcl.SAC_RANSAC)
indices, model = seg.segment()
```


# 시각화 툴 

## PCD 시각화 (Jupyter + Potree)
- [point cloud visualization with jupyter/pcl-python/and potree](https://www.youtube.com/watch?v=s2IvpYvB7Ew) : Youtube
- 참고 : [The PCD (Point Cloud Data) file format](http://pointclouds.org/documentation/tutorials/pcd_file_format.php)

## pcap 시각화 (veloview)
- [GUI 툴 다운로드](https://www.paraview.org/veloview/#vvusers): Windows, Mac, Linux

## Rosbag 시각화 (Rviz)

- [Didi challenge 코드 활용](https://github.com/jokla/didi_challenge_ros)
