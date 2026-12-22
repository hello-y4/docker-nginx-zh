# nginx 中文默认页版

基于 nginx/docker-nginx 官方仓库。nginx 没有后台管理界面，本仓库把默认欢迎页和 50x 错误页改成简体中文，并提供中文部署说明。

## Linux 服务器 / VPS 部署

SSH 登录服务器后依次执行。

1. 检查 Docker，没装先安装 Docker：

```bash
sudo docker --version && sudo docker compose version
```

2. 拉取仓库（公开仓库，不用登录 GitHub）：

```bash
git clone https://github.com/hello-y4/docker-nginx-zh.git && cd docker-nginx-zh
```

3. 构建并启动：

```bash
sudo docker compose -f compose.zh-cn.yaml up -d --build
```

4. 云服务器安全组放行 TCP 8080，浏览器打开：

```text
http://服务器IP:8080
```

看到中文欢迎页即部署成功。

## 本机部署

已下载项目时，在项目目录执行：

```bash
docker compose -f compose.zh-cn.yaml up -d --build
```

打开 `http://localhost:8080`。

## 只构建镜像

```bash
docker build -f Dockerfile.zh-cn -t nginx-zh-cn:stable .
docker run -d --name nginx-zh-cn -p 8080:80 nginx-zh-cn:stable
```

## 说明

- 基础镜像是官方 `nginx:stable`，只替换默认欢迎页和 50x 错误页。
- 放自己的网站时，把网页文件挂载或复制到 `/usr/share/nginx/html/`，或按官方 README 自定义配置。
