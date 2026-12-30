# Enplay

Enplay（原 RexEmby）是轻量、低内存的私人影音聚合服务（Go 单二进制），把音乐、听书、播客与猫源影视统一输出给 **Rex / Emby / Navidrome（Subsonic） / Audiobookshelf** 客户端。

> 本仓库为 **二进制发布与部署说明仓**，不含源码。

## 主要特性

- **多协议直出**：Emby 兼容服务（影视）、Subsonic / OpenSubsonic（音乐）、Audiobookshelf（听书与播客）
- **猫源兼容层**：支持主 / 附加双猫源订阅、异常站点健康检查、**一键重试 / 一键屏蔽**、15 秒短超时与退避
- **音乐与账号登录**：3 列官方图标平台网格、内置扫码（B站 / 网易云 / QQ）、10 平台粘贴 CK、短信登录、深色 / 浅色外观切换、海外源代理（仅代理海外域名，密码打码不写日志）
- **稳健运行**：按入口实时落盘（失败 / 空返回保留旧缓存）、后台异步刷新与每模块实时进度徽标、内置 watchdog 健康守护、备份脱敏导出与一键恢复
- **低资源占用**：Go 单文件无 CGO 静态编译，适合飞牛 fnOS / 绿联 / 群晖 / 树莓派 / 软路由长期常驻

## 最新版本

- 当前版本：**`0.5.0-go.12`**（`linux/arm64` · `linux/amd64`）
- 下载地址：[Releases](https://github.com/shanelIlIlI/Enplay/releases/latest)

## 快速部署（飞牛 fnOS / Linux ARM64 · systemd 用户级）

```bash
mkdir -p ~/enplay/data && cd ~/enplay

# 1. 下载并解压最新二进制
# ARM64（树莓派 / ARM 盒子 / 部分飞牛）
curl -L -o enplay.gz https://github.com/shanelIlIlI/Enplay/releases/latest/download/enplay-linux-arm64.gz
# AMD64 / x86_64（PC / 群晖 / 大多数飞牛 / 绿联）
# curl -L -o enplay.gz https://github.com/shanelIlIlI/Enplay/releases/latest/download/enplay-linux-amd64.gz
gunzip -c enplay.gz > enplay && chmod +x enplay && rm -f enplay.gz

# 2. 安装开机自启服务
mkdir -p ~/.config/systemd/user
curl -L -o ~/.config/systemd/user/enplay.service https://raw.githubusercontent.com/shanelIlIlI/Enplay/main/deploy/enplay.service
systemctl --user daemon-reload
systemctl --user enable --now enplay.service

# 3. 检查运行状态
curl -s http://127.0.0.1:28097/healthz
```

启动后浏览器打开 `http://<NAS-IP>:28097/panel` 即可进入管理面板（默认密码：**`admin`**，**首次登录后请立即修改面板密码**）。

## 在线更新源

管理面板「更多 → 在线更新」默认可指向：

```text
https://github.com/shanelIlIlI/Enplay/releases/latest/download
```

## 更新日志

### `0.5.0-go.12`
- 修复：模块刷新改为 **按入口实时落盘**（失败或返回空数据保留旧缓存，不再清空整库）
- 修复：`POST /api/panel/modules/refresh` 改为后台异步启动，消除 iOS / Alook 长连接 `Load failed`
- 新增：模块行旁实时显示刷新进度徽标（`刷新中 done/total` / `已刷完 N 条` / `完成 · 失败 n`）
- 优化：异常站点弹窗新增 **「一键重试」**，并修复长 SSL 错误文本重叠按钮问题
