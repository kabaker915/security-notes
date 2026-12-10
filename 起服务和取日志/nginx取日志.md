# journalctl 按日期取日志并下载

## 1. 服务器上导出

取某一天的日志：

```bash
sudo journalctl --since "2026-12-05" --until "2026-12-06" --no-pager > /tmp/log-2026-12-05.log
```

只取某个服务：

```bash
sudo journalctl -u nginx --since "2026-12-05" --until "2026-12-06" --no-pager > /tmp/nginx-2026-12-05.log
```

确认导出成功：

```bash
ls -lh /tmp/log-2026-12-05.log
head -2 /tmp/log-2026-12-05.log
```

## 2. 本地下载

```powershell
cd $env:USERPROFILE\Desktop
scp kabaker@10.90.129.125:/tmp/log-2026-12-05.log .
```

## 3. 参数说明

| 参数 | 作用 |
|---|---|
| `--since` | 起始时间（含） |
| `--until` | 结束时间（不含该时刻） |
| `-u nginx` | 只看指定服务 |
| `--no-pager` | 不分页，重定向时必须加 |
| `-n 50` | 只看最后 50 行 |
| `-p err` | 只看 err 及更严重的级别 |

## 4. 注意事项

- `--until "2026-12-06"` 是左闭右开，取一整天就是 12-05 到 12-06，不要写 `23:59:59`
- journal 里只有 nginx 的**启停和错误**，**没有访问日志**；access.log 要从 `/var/log/nginx/` 单独取
- 若 `/var/log/journal` 目录不存在，日志只存在内存，重启即丢失

## 5. 常见问题

| 现象 | 原因 | 解决 |
|---|---|---|
| 文件是 0 字节 | 那天确实没记录，或时间范围写错 | 先 `journalctl --since today \| tail -5` 确认有日志 |
| `scp: Permission denied` | 直接拷 `/var/log/nginx/` 下的文件，权限不够 | 先 `sudo` 复制到 `/tmp` 再传 |
| 重启后查不到昨天的日志 | journal 非持久化 | `sudo mkdir -p /var/log/journal && sudo systemctl restart systemd-journald` |

    
           
