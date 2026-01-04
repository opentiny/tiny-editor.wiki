目标：手把手带你把 TinyEditor 协同编辑后端部署到自己的云服务器，并能通过 TinyEditor 前端访问，打通 TinyEditor 协同编辑的使用流程。

参考：[collaborative-editing-backend](https://github.com/opentiny/tiny-editor/tree/main/packages/collaborative-editing-backend)

## 命令方式部署

安装 MongoDB（Ubuntu）：
```
# wget https://fastdl.mongodb.org/linux/mongodb-linux-x86_64-ubuntu2404-8.2.3.tgz

sudo apt install -y mongodb-enterprise \
mongodb-enterprise-server=8.0.* \
mongodb-mongosh \
mongodb-enterprise-tools=8.0.*
```

## Docker 容器方式部署

