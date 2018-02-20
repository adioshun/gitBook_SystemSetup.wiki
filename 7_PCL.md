# 설치 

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
- ?? import pcl 안됨
```
wget https://www.dropbox.com/s/9llzm20pc4opdn9/PCL-1.8.0-Linux.deb?dl=0
dpkg -i PCL-1.8.0-Linux.deb
```

> 출처 : [POINT CLOUD LIBRARY ON UBUNTU 16.04 LTS](https://larrylisky.com/2016/11/03/point-cloud-library-on-ubuntu-16-04-lts/)

## conda 설치 

```
conda install -c https://conda.anaconda.org/ccordoba12 python-pcl
```