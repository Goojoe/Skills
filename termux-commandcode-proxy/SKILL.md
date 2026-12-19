---
name: termux-commandcode-proxy
description: 在 Termux 环境中部署、启动、后台运行、配置自启动、管理进程与日志、排查故障以及卸载 Command Code Proxy。
---
Termux Command Code Proxy Skill

1. 环境与部署

```bash
pkg update && pkg upgrade -y
# 更新 Termux 软件包

pkg install git nodejs-lts -y
# 安装 Git 和 Node.js

git clone https://github.com/MAXeaglet/commandcode-proxy.git
# 克隆项目仓库

cd ~/commandcode-proxy
# 进入项目目录

npm install
# 安装项目依赖

ls -la
# 查看项目文件，确认下载完整
```

2. 启动与配置

```bash
npm start
# 启动代理服务

curl http://127.0.0.1:3050
# 测试本地服务是否能够访问
```

默认使用项目配置，无需手动修改。按 "Ctrl + C" 停止服务。

3. 后台运行与自启动

```bash
cd ~/commandcode-proxy
# 进入项目目录

nohup npm start > proxy.log 2>&1 &
# 后台启动代理，日志写入 proxy.log

echo $! > proxy.pid
# 保存进程 PID

grep -qxF 'cd ~/commandcode-proxy && if [ -f proxy.pid ] && ! kill -0 "$(cat proxy.pid)" 2>/dev/null; then nohup npm start >> proxy.log 2>&1 & echo $! > proxy.pid; fi' ~/.bashrc || echo 'cd ~/commandcode-proxy && if [ -f proxy.pid ] && ! kill -0 "$(cat proxy.pid)" 2>/dev/null; then nohup npm start >> proxy.log 2>&1 & echo $! > proxy.pid; fi' >> ~/.bashrc
# 写入 Bashrc，实现打开 Termux 时自动检查并启动代理

source ~/.bashrc
# 立即加载 Bashrc 配置
```

说明：

· "nohup"：让服务在终端关闭后继续运行。
· "proxy.log"：统一记录运行日志。
· "proxy.pid"：记录进程 PID。
· ".bashrc"：每次打开 Termux 时检查服务状态，未运行则自动启动。

4. 进程与日志管理

```bash
kill "$(cat ~/commandcode-proxy/proxy.pid)"
# 停止代理服务

cd ~/commandcode-proxy && nohup npm start >> proxy.log 2>&1 & echo $! > ~/commandcode-proxy/proxy.pid
# 重启代理服务

ps -ef | grep '[n]ode'
# 查看 Node.js 进程

tail -f ~/commandcode-proxy/proxy.log
# 实时查看运行日志

cat ~/commandcode-proxy/proxy.log
# 查看完整日志

rm -f ~/commandcode-proxy/proxy.log
# 删除日志文件
```

5. 测试与故障排查

```bash
curl http://127.0.0.1:3050
# 测试代理服务是否可以访问

ps -p "$(cat ~/commandcode-proxy/proxy.pid)"
# 检查代理进程是否运行

tail -n 50 ~/commandcode-proxy/proxy.log
# 查看最近 50 行日志

npm install
# 重新安装项目依赖

npm start
# 前台启动服务，查看报错信息
```

6. 卸载与清理

```bash
kill "$(cat ~/commandcode-proxy/proxy.pid)" 2>/dev/null
# 停止代理服务

sed -i '\|commandcode-proxy|d' ~/.bashrc
# 删除 Bashrc 中的自动启动配置

rm -rf ~/commandcode-proxy
# 删除项目目录及日志、配置文件
```