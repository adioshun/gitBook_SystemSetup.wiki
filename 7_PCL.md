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

## apt 설치 (실패)
```
apt-get install libpcl-dev
apt-get install python-pcl
```

## conda 설치 (성공, ROS충돌 위험)

```
conda install -c https://conda.anaconda.org/ccordoba12 python-pcl
```
## python-pcl 설치 (성공)

### 방법 1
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


### 방법 2 
- PCL 1.7.2 and Ubuntu16.04 (use Debian package)
- 컴파일 시간 오래 걸림 

```
sudo apt-get update -y
sudo apt-get install build-essential devscripts
dget -u https://launchpad.net/ubuntu/+archive/primary/+files/pcl_1.7.2-14ubuntu1.16.04.1.dsc
cd pcl-1.7.2
sudo dpkg-buildpackage -r -uc -b
sudo dpkg -i pcl_*.deb
```

* current add ppa
  (sudo add-apt-repository -remove ppa:v-launchpad-jochen-sprickerhof-de/pcl -y)

Reference `here <https://launchpad.net/ubuntu/xenial/+package/pcl-tools>`_.


> 출처 : [Python bindings to the pointcloud library (pcl)](https://github.com/strawlab/python-pcl)

# 시각화 툴 

https://www.youtube.com/watch?v=s2IvpYvB7Ew
