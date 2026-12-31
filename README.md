# Misakay Agent

Misakay Agent 是 [Misakay Lite](https://github.com/ShiraiKuroko2026/Misakay-Lite) 的转发节点程序。它从控制端同步规则、上报心跳，并按配置提供 TCP/UDP 入口、节点间中继或出口转发。

## 安装

支持 Linux `amd64` / `arm64`（systemd 240+）。建议通过 Lite 管理台安装：

1. 在 **节点组** 中创建或选择一个组，点击 **生成安装脚本**。
2. 在目标机器安装 `curl` 和 `ca-certificates`，将脚本保存为权限 `0600` 的本地文件，再运行 `sudo sh ./install-misakay-agent.sh`。脚本包含入组密钥，不要公开。
3. 回到管理台确认节点已入组、在线且已应用配置。不需要手填节点 IP。

新版安装脚本从 [GitHub Releases](https://github.com/ShiraiKuroko2026/Misakay-Agent/releases) 下载当前架构的二进制并校验 SHA-256，再通过控制端的 **Agent HTTPS 入口**注册。脚本不会修改防火墙；入口节点需放行规则所用的 TCP 或 UDP 端口，中继或出口节点应允许上一跳访问 `9443/tcp`。

## 常用命令

```bash
sudo systemctl status misakay-agent --no-pager
sudo journalctl -u misakay-agent -n 100 --no-pager
```

更新时保留 `/var/lib/misakay-agent/identity.json`。若旧服务只监听回环，使用新版安装脚本更新，或调整 systemd 的 `-bind` 参数后重启。完整配置和排障见 [Misakay Lite 部署教程](https://github.com/ShiraiKuroko2026/Misakay-Lite#ubuntu-部署systemd)。
