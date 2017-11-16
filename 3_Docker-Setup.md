> 참고: [Docker Official Hub](https://hub.docker.com/), [Docker Material Links](http://documents.docker.co.kr/ ), [eBook](http://www.pyrasis.com/private/2014/11/30/publish-docker-for-the-really-impatient-book), 

> [Tips](http://newsight.tistory.com/228): 명령어, 팁들 


# Install


## 1. docker 설치 (CPU지원 도커) 

```
# 이전 docker 삭제 
sudo apt-get purge docker.io 

# 최신 docker 설치
sudo wget -qO- https://get.docker.com/ | sh 
# sudo apt-get update; sudo apt-get install docker-engine 

docker 버전 확인
# docker version
```

## 2. nvidia-docker 설치 (GPU지원 도커) 

1. Docker(CPU) 설치 

2. [GPU Driver,CUDA install](https://github.com/adioshun/System_Setup/wiki/4_CUDA_CuDNN-Setup)

3. nvidia Docker설치

```bash
# nvidia-docker 다운로드
wget -P /tmp https://github.com/NVIDIA/nvidia-docker/releases/download/v1.0.1/nvidia-docker_1.0.1-1_amd64.deb

# 패키지 설치
sudo dpkg -i /tmp/nvidia-docker*.deb && rm /tmp/nvidia-docker*.deb

# nvidia docker 테스트
nvidia-docker run --rm nvidia/cuda nvidia-smi 

```
> Ndivia-docker binary : [Download](https://github.com/NVIDIA/nvidia-docker/releases), [Manual](https://github.com/NVIDIA/nvidia-docker)



# How to use 


## Image search on the server
```
docker search ubuntu
```

## Image Download
```
docker pull ubuntu:latest
```
Remove the Image `docker rmi ubuntu:latest`


## Image make by Dockerfile
```
docker build --tag gingertea/centos-nginx:0.1 .
```
> docker build <옵션><Dockerfile 경로> : `docker build -t kunfengchen/u14-indigo-autoware`


## List the DL images  
```
docker images
```

## Create Container 
```
docker run -i -t --name Ubuntu ubuntu /bin/bash
sudo docker run -i -t -p 2222:2222 -p 8585:8585 --volume /home/adioshun/docker:/root --name 'Ubuntu' ubuntu /bin/bash 
sudo nvidia-docker run -i -t -p 2222:2222 -p 8585:8585 --volume /home/adioshun/docker:/root --name 'Ubuntu' ubuntu /bin/bash 
```

```
docker run -it --rm \
   --net host \
   -p 2222:2222 \
   -p 8585:8585 \
   --env="DISPLAY" \
   --name 'Ubuntu' \
   --volume "$HOME/.Xauthority:/root/.Xauthority:rw" \
   --volume "$HOME/docker_autoware:/sharefolder" \
   {image_name} /bin/bash
```

> Host PC에서 `export DISPLAY=localhost:10.0`후  `echo $DISPLAY`확인 [[참고]](http://blog.naver.com/fwangg/220291767040)

Remove the Container `docker rm Ubuntu`

> -p 호스트포트:컨테이너포트
> VM에서실행시firewall ingress/egress 설정필요 

[ssh접속](https://github.com/adioshun/Blog_Jekyll/blob/master/2017-08-09-VM-Setup.md#3ssh접속)

x11?? (docker_run.sh)
```
docker run -it --rm \
   --net host \
   --env="DISPLAY" \
   --volume "$HOME/.Xauthority:/root/.Xauthority:rw" \
   --volume "$HOME/sharefolder:/sharefolder" \
   kunfengchen/u14-indigo-autoware /bin/bash
```

## Check the running status 
```
docker ps -a
```

## Start the Container
```
docker start Ubuntu
```

## Connect/Use the Container 
```
docker attach Ubuntu
```



## Exit the container
```
Ctrl + C
```

>  컨테이너 서비스를 중지하지 않고 빠져나오기 : `Holding Ctrl+p,q`


## Stop the Container 
```
docker stop Ubuntu
```

## Copy file from Docker image
```
sudo docker cp hello-nginx:/etc/nginx/nginx.conf ./
#docker cp <컨테이너 이름>:<경로> <호스트 경로> 형식입니다.
```

# commit
```
docker commit -m "opencv3+tensorflow" 0c98bd5a193e adioshun/deeplearning:opencv3
# docker commit <exiting-container> <hub-user>/<repo-name>[:<tag>] 
```

> commit전에 불필요한 파일 삭제하여 용량줄이기 : 

# push 
```
sudo docker login
docker push adioshun/deeplearning:opencv3
# docker push <hub-user>/<repo-name>:<tag>

```



# Docker Manager 
- [홈페이지](https://github.com/kevana/ui-for-docker)
```
docker run -d -p 9000:9000 --privileged -v /var/run/docker.sock:/var/run/docker.sock uifd/ui-for-docker
http://<dockerd host ip>:9000

```

![](https://github.com/kevana/ui-for-docker/raw/master/containers.png)


> Kubernetes 

---
https://github.com/remotty/documents.docker.co.kr

https://gist.github.com/nacyot/8366310




### [docker_cli_dashboard](https://github.com/goody80/docker_cli_dashboard)

![](https://raw.githubusercontent.com/goody80/docker_cli_dashboard/master/sample01.png)

```
curl -sL bit.ly/ralf_dcs -o ./dcs
sudo chmod 755 ./dcs
sudo mv ./dcs /usr/bin/dcs
dcs
```

---

# Docker에서 GUI(x11) 실행하기 

[Using GUI's with Docker](http://wiki.ros.org/docker/Tutorials/GUI)

## Script로 실행 

```bash
## to start this script: ./run_ros.sh
export IMAGE=nvidia/cuda:8.0-devel-ubuntu14.04
xhost +
nvidia-docker run -it \
    -e http_proxy="http://xx.xx.xx.xx:xx<if you are using proxy>" \
    -e https_proxy="https://xx.xx.xx.xx:xx" \
    -e ftp_proxy="ftp://xx.xx.xx.xx:xx" \
    \
    -e NO_AT_BRIDGE=1 \
    -e QT_X11_NO_MITSHM=1\
    \
    -e DISPLAY=:0 \
    -v /tmp/.X11-unix:/tmp/.X11-unix \
    -v /tmp/.docker.xauth:/tmp/.docker.xauth \
    -e XAUTHORITY=/tmp/.docker.xauth \
    \
    -v /root/share:/root/share <if you are using share drive> \ 
    \
    $IMAGE  \
    /bin/bash
printf '\nclosing script now !!!\n'
exit

```
한줄 스크립트 
`nvidia-docker run -it -e NO_AT_BRIDGE=1 -e QT_X11_NO_MITSHM=1 -e DISPLAY=:0 -v /tmp/.X11-unix:/tmp/.X11-unix -v /tmp/.docker.xauth:/tmp/.docker.xauth -e XAUTHORITY=/tmp/.docker.xauth 4621d4fe2959 /bin/bash`



> `Error: Can't open display: :0` 에러시 : `xhost +` 실행
> - `apt install x11-xserver-utils`


```bash
apt-get update
apt-get -y install mesa-utils
apt-get -y install x11-apps
xclock
```
> 출처: [https://medium.com/@hengcherkeng](https://medium.com/@hengcherkeng/part-4-didi-udacity-challenge-2017-car-and-pedestrian-detection-using-lidar-and-rgb-6f6a964b94b5)


---

# Docker와 유사한 singularity 

##  install
```bash
VERSION=2.2.1
wget https://github.com/singularityware/singularity/releases/download/$VERSION/singularity-$VERSION.tar.gz
tar xvf singularity-$VERSION.tar.gz
cd singularity-$VERSION
./configure --prefix=/usr/local
make
sudo make install
```
Check release : [github](https://github.com/singularityware/singularity/releases)

## create img from Docker(docker hub)
```bash
sudo singularity create --size 1000 analysis.img
sudo singularity import analysis.img docker://ubuntu:latest
singularity shell analysis.img
```
## Run 
```bash
singularity exec analysis.img cat /etc/lsb-release #/bin/bash
```

## convert Docker img to singularity img 
```
docker run -v /var/run/docker.sock:/var/run/docker.sock -v \root:/output --privileged -t --rm filo/docker2singularity adioshun/deeplearning:Full
```
- \root : 저장위치
- adioshun/deeplearning:Full : 변환할이미지

---
[좋은도커이미지만들기](https://dayone.me/1740z5r)

### 1. Clean the APT Cache (And Do It Regularly)

```
sudo apt-get autoremove
#sudo apt-get autoclean
#sudo apt-get clean
#du -sh /var/cache/apt/archives
```

## 2. Remove Old Kernels (If No Longer Required)
```
sudo apt-get autoremove --purge
```

