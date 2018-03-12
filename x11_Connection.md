

## 5. X11 Forwarding


|      |     | 서버                                                                                                             | 클라이언트                                   | 클라이언트                                                                                                       |
|------|-----|------------------------------------------------------------------------------------------------------------------|----------------------------------------------|------------------------------------------------------------------------------------------------------------------|
|      |     | 리눅스                                                                                                           | 윈도우                                       | 리눅스                                                                                                           |
| 설치 | 1.1 | apt-get,install xauth                                                                                            | xmanager                                     | apt-get install auth                                                                                             |
|      | 1.2 | apt-get   install x11-xserver-utils #xhost                                                                       |                                              |                                                                                                                  |
| 설정 | 2.1 | tourch   ~/.Xauthority      <br>(권한 문제로 새로 만드는것이 속편함)                                                 |                                              |                                                                                                                  |
|      | 2.2 | /etc/ssh/sshd_config        <br>. x11forwarding = yes                                                                | 연결-SSH-터널링-X11포워딩     . Xmanager선택 | /etc/ssh/sshd_config        <br>. x11forwarding = yes                                                                |
|      | 2.3 | /etc/ssh/ssh_config   또는 ~/.ssh/config     <br>. ForwardAgent yes     <br>. ForwardX11 yes     <br>. ForwardX11Trusted yes |                                              | /etc/ssh/ssh_config   또는 ~/.ssh/config     <br>. ForwardAgent yes     <br>. ForwardX11 yes     <br>. ForwardX11Trusted yes |
|      | 2.4 | export   DISPLAY=localhost:0.0                                                                                   |                                              |                                                                                                                  |
|      | 2.5 | xhost   +        <br>(모든 호스트에 대해 그래픽 요청을 허용)                                                         |                                              |                                                                                                                  |
|      | 3.1 | rm   ~/.Xauthority-{c}                                                                                           |                                              |                                                                                                                  |
|      | 3.2 | echo   $DISPLAY    <br> . 예상 결과 : localhost:0.0                                                                  |                                              |                                                                                                                  |
|      | 3.3 | xhost <br>. 예상 결과 : Access control disabled                                                                      |                                              |                                                                                                                  |
| 접속 | 4   |                                                                                                                  |                                              | ssh -X   [IP주소]                                                                                                |
| 에러 | 5.1 | Can't   open display      <br>. /etc/profile 에 export Display하지 않기, 동적으로 할당되기 떄문에 강제 설정          |                                              | The   remote SSH server rejected X11 forwarding request.                                                         |
|      | 5.2 | "X11   connection rejected because of wrong authentication"     <br>. tourch ~/.Xauthority                           |                                              |                                                                                                                  |
|      |     |                                                                                                                  |                                              |                                                                                                                  |



> [중요] **xmanager**사용시 하기 설정 상관 없이 GUI실행 가능 

> Docker에서 x11접속은 [여기](https://github.com/adioshun/System_Setup/wiki/3_Docker-Setup#docker%EC%97%90%EC%84%9C-guix11-%EC%8B%A4%ED%96%89%ED%95%98%EA%B8%B0)랑 [여기ROS Wiki: Dokcer Tutorial/GUI](http://wiki.ros.org/docker/Tutorials/GUI)참고

## 도커 실행 
```bash
- docker run -it --rm \
   --net host \ 
   --env="DISPLAY" \
   --volume "$HOME/.Xauthority:/root/.Xauthority:rw" \
   {Docker Image ID} /bin/bash
```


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
