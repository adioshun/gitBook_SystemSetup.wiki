## 5. X11 Forwarding

> [중요] **xmanager**사용시 하기 설정 상관 없이 GUI실행 가능 

> Docker에서 x11접속은 [여기](https://github.com/adioshun/System_Setup/wiki/3_Docker-Setup#docker%EC%97%90%EC%84%9C-guix11-%EC%8B%A4%ED%96%89%ED%95%98%EA%B8%B0)랑 [여기ROS Wiki: Dokcer Tutorial/GUI](http://wiki.ros.org/docker/Tutorials/GUI)참고

```bash
apt-get update
apt install x11-xserver-utils
apt-get -y install mesa-utils
apt-get -y install x11-apps
xclock
```
> 출처: [https://medium.com/@hengcherkeng](https://medium.com/@hengcherkeng/part-4-didi-udacity-challenge-2017-car-and-pedestrian-detection-using-lidar-and-rgb-6f6a964b94b5), [참고](http://blog.naver.com/fwangg/220291767040)




Clinet Side (linux)
```
# ~/.ssh/config file have these lines:
Host *
  ForwardAgent yes
  ForwardX11 yes

xhost +

echo "$DISPLAY"
localhost:11.0
# xauth list | grep 11


ssh -AY user@host xterm
#ssh -AX user@host xterm
```

client Side (windows)
```
1. Xmanager 설치 
2. Xssh접속시 - 설정 - Connection - SSH - Tunneling - X11 Forwarding - Xmanager로 설정 
```

Server Side 
```
sudo apt-get install xauth
vi /etc/ssh/sshd_config  # X11 관련 3줄 Uncomment
service sshd restart

$ echo $DISPLAY  # export DISPLAY=localhost:10.0
ls -l ~/.Xauthority # Check user ID
xclock # it will show clock
```

make connection
```
ssh -v -X -C xxx@xxx
```


Launch the SW(Subline)
```
wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | sudo apt-key add -
echo "deb https://download.sublimetext.com/ apt/stable/" | sudo tee /etc/apt/sources.list.d/sublime-text.list
sudo apt-get update
sudo apt-get install sublime-text
subl
sudo ln -s /opt/sublime_text/sublime_text /usr/bin/sublime
```

> 추천 툴 :[Xming](https://github.com/moby/moby/issues/8710)
