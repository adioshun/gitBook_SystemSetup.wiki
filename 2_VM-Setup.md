# VMware Setup

## 1. time 및 zone 변경
```bash
date 
sudo rm /etc/localtime
sudo ln -s /usr/share/zoneinfo/US/East-Indiana /etc/localtime 
```
## 2. Automatic shutdown 
```bahs
sudo vi /etc/crontab 
30 17   * * *   root    echo "I'm about to restart" |wall
00 18   * * *   root    shutdown -h now 
/etc/init.d/cron restart
```
## 3.SSH접속

- apt-get update;apt-get install net-tools openssh-server vim
- vi /etc/ssh/sshd_config변경: 
    - port number 22 -> 2222
    - PermitRootLogin yes 
    - PasswordAuthentication yes
- service ssh start
- port check : `netstat -anp | grep "LISTEN "`

접속법:`ssh -p 2222 root@localhost`


> 출처: http://chanhy63.tistory.com/11 [Notepad]

## 4. Mount

### 4.1 gcsfuse (Google Cloud)

installation
```bash

export GCSFUSE_REPO=gcsfuse-`lsb_release -c -s`
echo "deb http://packages.cloud.google.com/apt $GCSFUSE_REPO main" | sudo tee /etc/apt/sources.list.d/gcsfuse.list
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
sudo apt-get update
sudo apt-get install gcsfuse
sudo usermod -a -G fuse $USER
```

> 중요 : Permission문제가 발생 할수 있으므로 sudo로 실행 하지 않기 

mount 
``` bash 
#curl https://sdk.cloud.google.com | bash  #gcloud: command not found

gcloud auth login

gcsfuse peta-fastness-4371 /home/hjlim99/mount/
#gcsfuse --foreground --debug_gcs --debug_http --debug_fuse --debug_invariants peta-fastness-4371 /home/hjlim99/mount/
``

Unmount
```bash
fusermount -u /home/hjlim99/mount
```

File transfer with status bar : `rsync --info=progress2 source dest`

> [ref](https://github.com/GoogleCloudPlatform/gcsfuse/blob/master/docs/mounting.md#basic-usage)
> [Automation](https://github.com/GoogleCloudPlatform/gcsfuse/blob/master/docs/mounting.md#mount8-and-fstab-compatibility)

### 4.2 sshfs

```
!echo ellene | sshfs -o nonempty adioshun@128.46.80.28:/home/adioshun/docker_share /home/hjlim99/share -o workaround=rename -o password_stdin
```

### 4.3 [Mountain Duck](https://mountainduck.io)
```
```

### 4.4 AWS Mount 

```
lsblk
file -s /dev/xvdb #최초 1회
mkfs -t ext4 /dev/xvdb #최초 1회
mkdir /mnt/aws
mount /dev/xvdb /mnt/aws
df -h
```



## 5. X11 Forwarding


> [참고](http://blog.naver.com/fwangg/220291767040)
> - `apt install x11-xserver-utils`


```bash
apt-get update
apt-get -y install mesa-utils
apt-get -y install x11-apps
xclock
```
> 출처: [https://medium.com/@hengcherkeng](https://medium.com/@hengcherkeng/part-4-didi-udacity-challenge-2017-car-and-pedestrian-detection-using-lidar-and-rgb-6f6a964b94b5), 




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

## 9. 작업종료시알림
```
python train.py; echo "Done" | mail -s "fishished" xxxx@gmail.com
python train.py;sudo shoutdown now
```

