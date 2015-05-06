### 先安装必要组件(使用root用户)
```bash
yum install curl
yum install git

### 安装nvm（使用普通用户）
curl https://raw.githubusercontent.com/creationix/nvm/v0.25.1/install.sh | bash
#如果无法访问https://raw.githubusercontent.com/creationix/nvm/v0.25.1/install.sh
#请访问https://github.com/creationix/nvm/blob/master/install.sh把代码复制下来执行即可
```

重新开一个ssh窗口，`nvm`就生效了

### 安装nodejs 0.12
```bash
nvm install stable
```

### 设为默认
```bash
nvm alias default 0.12
```

### 其他的重要组件
```bash
npm install pm2 -g
npm install node-gyp -g
npm install mocha -g
npm install gulp -g
npm install node-inspector -g
npm install grunt-cli -g
```

### 80权限赋予(root用户)
```bash
yum install libcap
setcap cap_net_bind_service=+ep /home/你的用户名/.nvm/versions/node/v0.12.2/bin/node
```