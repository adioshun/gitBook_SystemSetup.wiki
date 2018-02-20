# 설치 

## apt 설치 
```
add-apt-repository ppa:v-launchpad-jochen-sprickerhof-de/pcl
apt-get update
apt-get install libpcl-all
```

> [에러] add-apt-repository command not found
> - `apt-get install software-properties-common python-software-properties`

## 소스 설치 

```
wget https://github.com/PointCloudLibrary/pcl/archive/pcl-1.8.1.tar.gz
# wget https://aur.archlinux.org/packages/pc/pcl/pcl.tar.gz
tar -xzf pcl.tar.gz
cd pcl
makepkg
sudo pacman -U pcl*.xz
```