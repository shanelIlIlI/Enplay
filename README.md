# Enplay

Enplay（原 RexEmby）是轻量、低内存的私人影音聚合服务（Go 单二进制），把音乐、听书、播客与猫源影视统一输出给 **Rex / Emby / Navidrome（Subsonic） / Audiobookshelf** 客户端。

> 本仓库为 **二进制发布与部署说明仓**，不含源码。安装包在 [Releases](https://github.com/shanelIlIlI/Enplay/releases) 下载，不要把二进制包提交进仓库主分支。

## 主要特性

- **多协议直出**：Emby 兼容服务（影视）、Subsonic / OpenSubsonic（音乐）、Audiobookshelf（听书与播客）
- **猫源兼容层**：支持主 / 附加双猫源订阅、异常站点健康检查、**一键重试 / 一键屏蔽**、15 秒短超时与退避（启用猫源时会额外拉起一个 Node 子进程，内存占用会相应增加）
- **音乐与账号登录**：3 列官方图标平台网格、内置扫码（B站 / 网易云 / QQ）、10 平台粘贴 CK、短信登录（部分平台可能被上游风控拦截，失败时可用粘贴 CK 兜底）、深色 / 浅色外观切换、海外源代理（仅代理海外域名，密码打码不写日志）
- **稳健运行**：按入口实时落盘（失败 / 空返回保留旧缓存）、后台异步刷新与每模块实时进度徽标、内置 watchdog 健康守护、备份脱敏导出与一键恢复
- **低资源占用**：Go 单文件无 CGO 静态编译，适合飞牛 fnOS / 绿联 / 群晖 / 树莓派 / 软路由长期常驻

## 最新版本

- 当前版本：**`0.5.0-go.14`**（`linux/arm64` · `linux/amd64`）
- 下载地址：[Releases](https://github.com/shanelIlIlI/Enplay/releases/latest)
- 校验：每个 Release 附带 `update.json`，里面有对应安装包的 SHA256 与大小，下载后可自行核对

> **从 `0.5.0-go.11` 及更早版本升级请注意**：旧版在线更新器无法解析双架构 `assets`，点「在线更新」升不上来，需要按下面步骤手动下载 `0.5.0-go.12` 替换一次；`0.5.0-go.12` 起在线更新恢复正常。

## 快速部署（systemd 用户级）

先确认架构：`uname -m` 输出 `aarch64` / `arm64` 用 arm64 包，输出 `x86_64` 用 amd64 包。

```bash
mkdir -p ~/enplay/data && cd ~/enplay

# 1. 下载并解压最新二进制（按架构二选一）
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
# 关键：允许用户服务在未登录时随开机启动，否则 NAS 重启后服务不会自己起来
loginctl enable-linger "$USER"

# 3. 检查运行状态
curl -s http://127.0.0.1:28097/healthz
```

启动后浏览器打开 `http://<NAS-IP>:28097/panel` 即可进入管理面板（默认密码：**`admin`**，**首次登录后请立即修改面板密码**，不要把默认密码的面板暴露到公网）。

## Docker 部署

仓库 `deploy/` 下有 `Dockerfile` 与 `docker-compose.yml`，构建时自动按架构下载最新 Release 二进制：

```bash
git clone https://github.com/shanelIlIlI/Enplay.git
cd Enplay/deploy
docker compose up -d --build
curl -s http://127.0.0.1:28097/healthz
```

数据保存在 `deploy/data/`（已挂载为容器 `/data`），删容器不丢数据。注意：Docker 方式下不要用面板「在线更新」换二进制（容器重建后会还原），升级时重新 `docker compose up -d --build` 即可。面板地址同上：`http://<NAS-IP>:28097/panel`，默认密码 `admin`，首次登录后立即修改。

## 在线更新源

管理面板「更多 → 在线更新」默认可指向：

```text
https://github.com/shanelIlIlI/Enplay/releases/latest/download
```

更新器会自动按本机架构（`linux-arm64` / `linux-amd64`）匹配安装包，下载后先校验 SHA256 与大小，再解压原子替换。测试通道暂无 `update-beta.json` 时面板会提示「当前暂无测试版更新」，切回「正式」通道即可。

## 更新日志

### `0.5.0-go.14`
- 后台模块刷新新增**安全循环拉页合并**（兼容旧模块整单返回、按 `id/link` 去重、页间 40ms 节流、单入口 90s 超时、失败保留旧缓存不写半截），配合 `xn·Music v4.3.5` 等分页模块时完整不丢歌

### `0.5.0-go.13`
- 主 / 附加猫源图标更换为棕 / 白小狗 WebP 图标

### `0.5.0-go.12`
- 修复在线更新器无法解析双架构 `assets` 的问题（自动按 `linux-arm64` / `linux-amd64` 匹配对应安装包）
- 支持下载 `.gz` 安装包：先校验原始包 SHA256 与大小，再安全解压（防炸弹上限）后原子替换可执行文件
- 测试通道无 `update-beta.json` 时友好提示「当前暂无测试版更新，请切换回「正式」通道」
- 模块刷新改为按入口实时落盘（失败或返回空数据保留旧缓存，不再清空整库），刷新改为后台异步启动并实时显示进度徽标，消除 iOS / Alook 长连接 `Load failed`
- 异常站点弹窗新增「一键重试」，修复长 SSL 错误文本重叠按钮问题

更早版本的更新说明见 [Releases](https://github.com/shanelIlIlI/Enplay/releases)。

## 许可证

[MIT](LICENSE)
