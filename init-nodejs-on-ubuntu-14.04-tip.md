### 先安装nvm
```bash
sudo apt-get install curl
sudo apt-get install git
curl https://raw.githubusercontent.com/creationix/nvm/v0.23.2/install.sh | bash
```

### 路径加入
```bash
vim ~/.bashrc
```

加入
```bash
#nvm init
source ~/.nvm/nvm.sh
```

重新开一个ssh窗口，`nvm`就生效了

### 安装nodejs 0.11.x
```bash
nvm install 0.11
```

### 设为默认
```bash
nvm alias default 0.11
```

### 其他的重要组件
```bash
npm install pm2 -g
npm install node-inspector -g
npm install grunt-cli -g
```

### 80权限赋予
```bash
sudo apt-get install libcap2-bin
sudo setcap cap_net_bind_service=+ep /home/your-user-name/.nvm/v0.11.15/bin/node
```