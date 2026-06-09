## 配置国内 Docker 镜像源

```
sudo vi /etc/docker/daemon.json
```

```
{
  "registry-mirrors": [
    "https://docker.xuanyuan.me",
    "https://docker.1ms.run",
    "https://docker.m.daocloud.io"
  ],
  "dns": ["223.5.5.5", "8.8.8.8"]
}
```

## 重启 Docker

```
sudo systemctl daemon-reload
sudo systemctl restart docker
```

## 构建并推动 Docker 镜像

```
docker run --privileged --rm tonistiigi/binfmt --install all

docker buildx create --use --name multiarch

docker buildx build --platform linux/amd64,linux/arm64 -t 你的dockerhub名字/collaborative-editor-backend:latest . --push
```

## 如果拉取 `node:22-alpine` 失败

手动执行以下命令：

```
docker pull node:22-alpine
```