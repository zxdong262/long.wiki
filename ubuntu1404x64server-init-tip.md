### 先来个vim，换源之后装vim有问题，先绕过
```bash
sudo apt-get install vim
```

这样可以用xshell连
```bash
sudo apt-get install openssh-server
```

以下保存为set-source.sh
来自http://wen.dingyuan.blog.163.com/blog/static/40452473201332661717935/
```bash
#!/usr/bin/env bash
## 制定脚本执行的是bash shell，强烈建议明确shell，否则脚本执行可能出现意外

## 处理命令之后回显，以便调试脚本
#set -o xtrace

## 强制切换到root权限执行脚本
if [ `whoami` != "root" ]; then
	sudo passwd root
	exec su -c 'sh ./shiftSource.sh'
fi

## 如果最近一次的apt-get install强制中断，修复apt-get install锁定导致不能进行新的安装
if [ -e /var/cache/apt/archives/lock ]; then
rm -rf /var/cache/apt/archives/lock
fi
if [ -e /var/lib/dpkg/lock ]; then
rm -rf /var/lib/dpkg/lock
fi
if [ -e /var/lib/apt/lists/lock ]; then
rm -rf /var/lib/apt/lists/lock
fi

## 切换软件包源，并更新本地的软件包列表
SOURCE_FILE=${SOURCE_FILE:-"/etc/apt/sources.list"}
cp $SOURCE_FILE $SOURCE_FILE.bak

if [ ! -e SOURCE_FILE ]; then
touch $SOURCE_FILE
fi

cat <<EOF >&1
###########################################################
请访问下面网址获取Official Archive Mirrors for Ubuntu。
https://launchpad.net/ubuntu/+archivemirrors

		  切换软件包源:
		  1：中国科学技术大学镜像源
		  2：网易镜像源
		  3：兰州大学镜像源
		  4：本地镜像源
###########################################################
EOF
read step
case $step in
1)
cat <<APT >$SOURCE_FILE
## 中国科学技术大学镜像源，请访问http://home.ustc.edu.cn/~halgu/repogen
  deb http://mirrors.ustc.edu.cn/ubuntu/ precise main restricted universe multiverse
  deb http://mirrors.ustc.edu.cn/ubuntu/ precise-security main restricted universe multiverse
  deb http://mirrors.ustc.edu.cn/ubuntu/ precise-updates main restricted universe multiverse
  deb http://mirrors.ustc.edu.cn/ubuntu/ precise-proposed main restricted universe multiverse
  deb http://mirrors.ustc.edu.cn/ubuntu/ precise-backports main restricted universe multiverse
  deb-src http://mirrors.ustc.edu.cn/ubuntu/ precise main restricted universe multiverse
  deb-src http://mirrors.ustc.edu.cn/ubuntu/ precise-security main restricted universe multiverse
  deb-src http://mirrors.ustc.edu.cn/ubuntu/ precise-updates main restricted universe multiverse
  deb-src http://mirrors.ustc.edu.cn/ubuntu/ precise-proposed main restricted universe multiverse
  deb-src http://mirrors.ustc.edu.cn/ubuntu/ precise-backports main restricted universe multiverse
APT
;;
2)
cat <<APT >$SOURCE_FILE
## 网易镜像源，请访问http://tel.mirrors.163.com/.help/ubuntu.html
  deb http://mirrors.163.com/ubuntu/ precise main restricted universe multiverse              
  deb http://mirrors.163.com/ubuntu/ precise-security main restricted universe multiverse     
  deb http://mirrors.163.com/ubuntu/ precise-updates main restricted universe multiverse      
  deb http://mirrors.163.com/ubuntu/ precise-proposed main restricted universe multiverse     
  deb http://mirrors.163.com/ubuntu/ precise-backports main restricted universe multiverse    
  deb-src http://mirrors.163.com/ubuntu/ precise main restricted universe multiverse          
  deb-src http://mirrors.163.com/ubuntu/ precise-security main restricted universe multiverse 
  deb-src http://mirrors.163.com/ubuntu/ precise-updates main restricted universe multiverse  
  deb-src http://mirrors.163.com/ubuntu/ precise-proposed main restricted universe multiverse 
  deb-src http://mirrors.163.com/ubuntu/ precise-backports main restricted universe multiverse
APT
;;
3)
cat <<APT >$SOURCE_FILE
## 兰州大学镜像源，请访问http://mirror.lzu.edu.cn/
  deb http://mirror.lzu.edu.cn/ubuntu/ precise main restricted universe multiverse
  deb http://mirror.lzu.edu.cn/ubuntu/ precise-security main restricted universe multiverse
  deb http://mirror.lzu.edu.cn/ubuntu/ precise-updates main restricted universe multiverse
  deb http://mirror.lzu.edu.cn/ubuntu/ precise-proposed main restricted universe multiverse
  deb http://mirror.lzu.edu.cn/ubuntu/ precise-backports main restricted universe multiverse
  deb-src http://mirror.lzu.edu.cn/ubuntu/ precise main restricted universe multiverse
  deb-src http://mirror.lzu.edu.cn/ubuntu/ precise-security main restricted universe multiverse
  deb-src http://mirror.lzu.edu.cn/ubuntu/ precise-updates main restricted universe multiverse
  deb-src http://mirror.lzu.edu.cn/ubuntu/ precise-proposed main restricted universe multiverse
  deb-src http://mirror.lzu.edu.cn/ubuntu/ precise-backports main restricted universe multiverse
APT
;;
4)
cat <<APT >$SOURCE_FILE
  deb file:/// debs/
  deb-src file:/// debs/
APT
;;
*)
cat <<EOF >&1
		  输入错误
EOF
esac

apt-get update
```

### 执行更换源
```bash
sudo bash set-source.sh
```

输入`2`选163源



### 更改ip设定
sudo vim /etc/network/interfaces

#按下 “i” 进入编辑模式
#按下 “ESC” 退出编辑模式
#按下 “:wq" 保存退出

改为以下内容
```text
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

# The loopback network interface

auto lo
iface lo inet loopback

# The primary network interface

#自动载入主网卡
auto eth0

#静态地址
iface eth0 inet static

#ip地址
address 10.10.0.241

#网关
gateway 10.10.10.254

#子网掩码
netmask 255.255.0.0

#不知道，似乎也许可以省略
network 10.10.0.0

#广播地址，似乎也许可以省略
broadcast 10.10.255.255

```


### 重启
```bash
sudo reboot
```

### 加入nameserver
```bash
sudo vim /etc/resolv.conf
```

加入以下内容
```text
nameserver 10.10.89.185
nameserver 202.196.134.133
nameserver 202.96.128.86
nameserver 114.114.114.114
```

然后就可以访问网络，更新软件了


