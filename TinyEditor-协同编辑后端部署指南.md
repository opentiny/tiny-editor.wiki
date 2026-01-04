目标：手把手带你把 TinyEditor 协同编辑后端部署到自己的云服务器，并能通过 TinyEditor 前端访问，打通 TinyEditor 协同编辑的使用流程。

参考：[collaborative-editing-backend](https://github.com/opentiny/tiny-editor/tree/main/packages/collaborative-editing-backend)

## 命令方式部署

安装 MongoDB（Ubuntu 24）：

```bash
sudo apt install -y mongodb-enterprise \
mongodb-enterprise-server=8.0.* \
mongodb-mongosh \
mongodb-enterprise-tools=8.0.*
```

启动 MongoDB：

```
# 让 systemd 认识新 unit
sudo systemctl daemon-reload

# 启动
sudo systemctl start mongod

# 开机自启
sudo systemctl enable mongod

# 确认状态
sudo systemctl status mongod
```

执行 `sudo systemctl status mongod` 提示报错：
```
Active: failed (Result: core-dump)
(code=dumped, signal=TLL)
mongod.service: Failed with result 'core-dump'
```

原因是 CPU 不支持 AVX/AVX2 指令集——MongoDB 5.0 之后强制依赖它，虚拟化环境（PVE、VirtualBox、KVM、云主机）默认把 CPU 型号设成“通用 64 位”就会触发 Illegal Instruction，进程一启动就 core-dump，所以在云服务器这种虚拟机中无法启动 MongoDB，此路不通。

## Docker 容器方式部署

### 安装和启动 Docker

安装 Docker（Ubuntu 24）：

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

安装完会自动启动。

验证是否启动成功：

```bash
sudo systemctl status docker
```

通过 Hello World 验证：
```bash
sudo docker run hello-world
```

如果拉不下来 hello-world，需要配置 Docker 国内镜像源：
```bash
vi /etc/docker/daemon.json
```

写入以下内容：

```json
{
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://doublezonline.cloud",
    "https://dockerhub.icu"
  ]
}
```

配置完重启下：

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```

### 通过 docker 启动 TinyEditor 协同编辑后端服务

```bash
docker compose up
```

报错：
```
Error response from daemon: unknown: failed to resolve reference "docker.io/yinlin124/collaborative-editor-backend:latest": unexpected status from HEAD request to https://docker.m.daocloud.io/v2/yinlin124/collaborative-editor-backend/manifests/latest?ns=docker.io: 403 Forbidden
```






