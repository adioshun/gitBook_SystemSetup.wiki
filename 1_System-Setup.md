

## Monitoring

- CPU 
	- htop : `sudo apt-get install htop`
	- nmon : `sudo apt-get install nmon`

- GPU Monitoring : 
	- `nvidia-smi -l 2` : `Failed to initialize NVML: Driver/library version mismatch` 에러시 `Reboot`
	- 한줄로보기, gpustat : `sudo pip install gpustat`, `watch --color -n1.0 gpustat`[[참고]](https://github.com/wookayin/gpustat)
	- htop처럼 보기, glances : `sudo pip install glances[gpu]`, `sudo glances` (n, z, d)
		- `wget -O- https://bit.ly/glances | /bin/bash` [[홈페이지]](https://pypi.python.org/pypi/Glances)
	- intel-gpu-tools : `sudo apt-get install intel-gpu-tools`, `intel_gpu_top`



![](http://i.imgur.com/XjyHkIF.png)

## 학습 모니터링 
- 앱기반 : [Hyperdash](https://hyperdash.io/), `pip install hyperdash && hyperdash login`
- 웹기반 : [LabNotebook](https://github.com/henripal/labnotebook)

|![](http://i.imgur.com/QCEGtYx.png)|![](https://github.com/henripal/labnotebook/raw/master/nbs/img/labnotebook.gif)|
|-|-|
|Hyperdash|LabNotebook|

---

## Editor 

- [TOast UI](https://nhnent.github.io/tui.editor/)

## zsh변경

```
sudo apt-get install zsh curl
chsh -s `which zsh`
sudo curl -L https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh | sh
```
> zsh가 느리게 시작 할때 `sudo rm -rf /private/var/log/asl*.as`

> [oh-my-zsh](https://nolboo.kim/blog/2015/08/21/oh-my-zsh/)

[삭제 스크립트](https://github.com/robbyrussell/oh-my-zsh/blob/master/tools/uninstall.sh)

---

## TMUX

> [홈페이지](https://github.com/tmux/tmux/wiki), [설치](http://code4rain.tistory.com/1169527180), [자동설치 스크립트](https://gist.github.com/bbelgodere/f77ee5e37ca661ad10ebe1f00020a8fd)

버젼확인 : tmux -V

```
apt-get install tmux
tmux new -s <원하는 이름>
```
- 창 나누기 Ctrl + b, " (새로) Ctrl + b, % (가로) 
- Ctrl + b, 방향키 : 화면 이동
- 창 이동 Ctrl + b, o(알파벳)
- zoom ctrl+ b, z

출처: http://kaos119.tistory.com/113 [기다리면 먹는거다]
	- 미리 창 분활 해놓기 : [Tmuxinator](https://github.com/tmuxinator/tmuxinator)

출처: http://code4rain.tistory.com/1169527180 [codeRain's Life Blog]


## Mouse Support 

touch /root/.tmux.conf

```
## set mouse for tmux 2.1 as shipped with Ubuntu 14.04
set-option -g mouse on 

bind -n WheelUpPane   select-pane -t= \; copy-mode -e \; send-keys -M
bind -n WheelDownPane select-pane -t= \;                 send-keys -M

# Set the default terminal mode to 256color mode
set -g default-terminal "screen-256color"

# enable activity alerts
setw -g monitor-activity on
set -g visual-activity on

# Center the window list
set -g status-justify centre


```
```
# Use mouse for 2.6+
set -g mouse on

setw -g mode-keys vi

# Use Alt-arrow keys without prefix key to switch panes
bind -n M-Left select-pane -L
bind -n M-Right select-pane -R
bind -n M-Up select-pane -U
bind -n M-Down select-pane -D

# Shift arrow to switch windows
bind -n S-Left  previous-window
bind -n S-Right next-window

# scrollback buffer size increase
set -g history-limit 100000

# change window order
bind-key -n C-S-Left swap-window -t -1
bind-key -n C-S-Right swap-window -t +1

# disable window name auto change
set-option -g allow-rename off

# bar color
set -g status-bg black
set -g status-fg white
```



```
# Use mouse for 1.8
setw -g mode-mouse on
set -g mouse-select-window on
set -g mouse-select-pane on
set -g mouse-resize-pane on
set -g mouse-utf on
```

## 4-windows Startup

script `start_tmux.sh`

```
echo 'start tmux'
#set session name
export SESSION=tmux
tmux -2 new-session -d -s $SESSION 
tmux split-window -v -t $SESSION  
tmux split-window -v -t $SESSION    
tmux split-window -h -t $SESSION  
  
tmux attach -t $SESSION
```

> [tmux shortcuts & cheatsheet](https://gist.github.com/MohamedAlaa/2961058)

> tmux 세션을 관리하는 경로가 /tmp,  /usr/lib/tmpfiles.d/tmp.conf 이쪽 경로일텐데, 조금 검색해보시고 /tmp/tmux-* 경로를 삭제하지 않도록 예외처리

> Lost session : `killall -10 tmux`

- tmux확장 : [xpanes](https://github.com/greymd/tmux-xpanes), 여러 명령어 동시 수행, xpanes -c "ping {}" 192.168.0.{1..9}


## github 키 등록 

```
    1  ssh-keygen -t rsa -b 4096 -C "hunjung.lim@samsung.com"
    2  eval $(ssh-agent -s)
    3  ssh-add ~/.ssh/id_rsa
    4  clip < ~/.ssh/id_rsa.pub  ## 복사된 내용을 킷허브 설정 페이지에서 키 추가 

```

## git 폴더 연동 
```
#로컬 폴더로 이동 
$ git init
$ git remote add origin {https://github....}

# 소스 가져 오기 
$ git pull origin master #remote의 소스 가져 오기 

# 소스 업로드 하기 
$ git add *
$ git commit -m ""
$ git push --set-upstream origin master

```
> [git 자동 완성 트릭](https://github.com/progit/progit/blob/master/ko/02-git-basics/01-chapter2.markdown#%EC%9E%90%EB%8F%99%EC%99%84%EC%84%B1) 
---
# 추천 유틸 



## 1. 디스크공간 
```
apt-get install ncdu
```



# Tip

## 공간 환보
```
apt-get clean

pip clean?
```
