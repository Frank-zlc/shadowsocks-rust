# Shadowsocks 服务端部署

1. 将 `compose.yaml` 和 `config.json` 上传至 Linux 服务器的同一个目录。服务器需要 Docker 和 Docker Compose。
2. 在云安全组和服务器防火墙放行 `8388/TCP` 和 `8388/UDP`。
3. 在该目录执行以下命令。

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=50 ssserver
```

## Clash Verge 接入

在本地 `clash.yaml` 中将 `replace-with-server-host.example` 改为服务器公网 IP 或域名，然后导入 Clash Verge。这个独立配置将匹配到的流量交给该节点。若要保留已有分流规则，将其中的节点条目加入现有配置的 `proxies`，并在代理组中引用节点名。

Shadowsocks 这里使用共享密码。若修改密码，同时更新服务端 `config.json` 与本地 `clash.yaml`，然后在服务器运行 `docker compose restart ssserver`，并在 Clash Verge 重新加载配置。两个含密码的文件已加入 Git 忽略规则。

## 首次配置

首次部署时，将 `config.example.json` 复制为 `config.json`，将 `clash.example.yaml` 复制为 `clash.yaml`。使用同一个随机密码替换两份配置中的 `REPLACE_WITH_RANDOM_PASSWORD`。
