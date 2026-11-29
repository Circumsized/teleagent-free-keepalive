# 电信云电脑保活（TeleAgent Free Keepalive）

![Node](https://img.shields.io/badge/Node.js-%E2%89%A518-339933) ![Deps](https://img.shields.io/badge/%E8%BF%90%E8%A1%8C%E6%97%B6%E4%BE%9D%E8%B5%96-1-007ec6) ![Port](https://img.shields.io/badge/%E9%BB%98%E8%AE%A4%E7%AB%AF%E5%8F%A3-8590-007ec6) ![Platform](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-VPS%20%2F%20NAS%20%2F%20Docker-lightgrey)

面向天翼星辰（TeleAgent）云电脑的**远程保活与运维面板**：实例保活、一键打开云电脑、每日积分、电源管理、企微通知。适配 VPS / NAS / Docker 等任意能访问平台 API 的部署环境，部署机无需安装任何官方客户端。

## 🧭 目录

- [功能总览](#-功能总览)
- [工作原理](#-工作原理)
- [快速开始](#-快速开始)
- [配置参考](#-配置参考)
- [面板使用](#-面板使用)
- [安全模型](#-安全模型)
- [常见问题](#-常见问题)
- [项目结构](#-项目结构)

## ✨ 功能总览

| 模块 | 能力 | 实现要点 |
|---|---|---|
| 🛡️ 实例保活 | 每 N 秒换票 + 官方心跳，保持实例活跃 | `instance/connect` 换票（默认 300s，最小 60s），同时发 `instance/refresh` / `heartbeat` 活跃信号，面板可见轮数统计 |
| 🛡️ 故障自愈 | 实例关机/排队自动处理 | `instance/list` 巡检：`status=3`（关机）自动 `instance/start` 远程拉起；`status=5`（排队）可一键 `instance/cancel`；平台重启窗口内不误判 |
| 🌐 打开云电脑 | 页面按钮直达官方网页端 | `/api/desktop/open` 生成临时票据 URL，点击即用 |
| 🎯 每日积分 | 自动/手动领取积分福利社 | 平台 API（`checkTask`）每日 100 积分；定时领取（默认 08:05）+ 启动补领；支持面板改时间 |
| ⚙️ 电源管理 | 重启 / 重置服务 / 定时计划 | 均走平台接口：`instance/restart`（约 1 分钟，不动数据）、`instance/rebuild`（二次确认+输入 RESET，约 2 分钟）、`service/status` 10 分钟轮询、每日/每周定时重启计划 |
| 🔐 账号登录 | 账号密码登录，凭据自动续期 | 自动识别通过滑块验证码；登录态落盘，重启服务免重登；剩余有效期不足时自动重登（默认剩 7 天触发） |
| 📊 机器状态 | 部署机自身监控 | CPU / 内存 / 运行时长，与云电脑状态分区展示 |
| 📣 企微通知 | 事件推送到企业微信 | 掉线 / 自愈拉起 / 积分到账等，webhook 推送带冷却去重 |
| 📝 活动日志 | 全量操作留痕 | JSONL 落盘 + 面板实时查看，14 天自动轮转 |

## 🧠 工作原理

**登录链路**（纯接口实现，无需浏览器）：

```
取 RSA 公钥 → 滑块验证码（本地图像识别，自动通过）
→ 密码 AES-128-GCM 加密（RSA-OAEP 封装密钥）提交登录
→ 携 loginFlow 会话按域兑换回跳 code → 获得 operationToken（agent JWT）
```

> 平台采用 loginFlow 授权：code 必须在同一 `uc_login_flow` 会话内兑换，跳转链跨 3 个域名、需按域匹配携带 Cookie，本仓库已内置该实现。

**保活循环**：登录获得 JWT（约 30 天有效）后，按 `refreshSec` 间隔执行「换票 + 心跳」双信号；并行巡检实例状态，异常时进入自愈流程。凭据按 `reloginDays` 阈值自动重登，全程无需人工维护。

## 📦 快速开始

### 环境要求

- Node.js ≥ 18（用到内置 `fetch`）；生产建议 20 LTS
- 1 个运行时依赖（`ws`），安装即用
- 出网可达 `www.teleai.com.cn` / `agent.teleai.com.cn`（443）

### 方式一：systemd（Linux VPS，推荐）

```bash
git clone https://github.com/Circumsized/teleagent-free-keepalive.git /opt/teleagent-free-keepalive
cd /opt/teleagent-free-keepalive
npm install --registry=https://registry.npmmirror.com

# 面板登录保护（公网暴露前必设）
cat > .env <<'EOF'
TA_PANEL_USER=admin
TA_PANEL_PASSWORD=改成强密码
EOF
chmod 600 .env
```

`/etc/systemd/system/teleagent-keepalive.service`：

```ini
[Unit]
Description=teleagent-free-keepalive
After=network-online.target

[Service]
WorkingDirectory=/opt/teleagent-free-keepalive
Environment=TA_HOST=0.0.0.0
EnvironmentFile=/opt/teleagent-free-keepalive/.env
ExecStart=/usr/bin/node server.js
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
```

```bash
systemctl enable --now teleagent-keepalive
```

### 方式二：Docker

```bash
git clone https://github.com/Circumsized/teleagent-free-keepalive.git
cd teleagent-free-keepalive
cp .env.example .env    # 首次部署必改：TA_PANEL_USER / TA_PANEL_PASSWORD
docker compose up -d --build
```

- 凭据一律由 `.env` 或部署平台环境变量注入，**勿改 `docker-compose.yml`**（`git pull` 会冲突）；改完 `docker compose up -d` 生效
- 基础镜像默认走 DaoCloud 加速（`docker.m.daocloud.io/library/node:20-alpine`），npm 源固定 npmmirror，国内可直接构建；可直连时加 `--build-arg NODE_IMAGE=node:20-alpine` 覆盖
- JWT 写入容器 `data/jwt.txt`（挂载卷持久化）

### 方式三：本机裸跑

```bash
npm install        # 仅 ws 一个依赖
TA_HOST=0.0.0.0 node server.js
```

部署完成后打开 `http://<IP>:8590`，经面板登录页进入，在「账号与通知」页输入账号密码（格式与官网一致，如 `h1XXXXXXXXXX`）完成登录。

## 🔧 配置参考

### 环境变量（.env）

| 变量 | 说明 | 默认 |
|---|---|---|
| `TA_PANEL_USER` | 面板登录用户名（Basic Auth / 登录页共用） | 未设置即不启用 |
| `TA_PANEL_PASSWORD` | 面板登录密码（明文） | — |
| `TA_PANEL_PASSWORD_HASH` | 密码哈希 `sha256("user:密码")` hex，不想落明文时用 | — |
| `TA_PANEL_HINT` | `1` 时登录页显示用户名提示 | 不显示 |
| `PORT` | 监听端口 | `8590` |
| `TA_HOST` | 绑定地址；公网访问设 `0.0.0.0` | `127.0.0.1` |
| `TA_DATA_DIR` | 数据目录（JWT、密码密文、日志） | `data/` |
| `TA_TOKEN_FILE` | JWT 落盘路径 | `<data>/jwt.txt` |
| `TA_OFFLINE` | `1` 进入离线自检模式（跳过平台连接） | 关闭 |

面板密码优先级：`TA_PANEL_PASSWORD_HASH` > `TA_PANEL_PASSWORD` > `data/config.json` 的 `panel.pass_hash`。

### data/config.json（面板在线修改，一般无需手改）

| 键 | 说明 | 默认 |
|---|---|---|
| `auth.account / auth.passwordEnc` | 登录账号与密码密文（仅页面登录写入） | 空 |
| `auth.autoRelogin / auth.reloginDays` | 登录态剩余不足 N 天时自动重登 | true / 7 |
| `keepalive.enabled` | 保活开关 | true |
| `keepalive.refreshSec` | 换票间隔秒数（最小 60） | 300 |
| `points.claim_time` | 每日领取时间 | 08:05 |
| `points.catchup_on_start` | 启动时补领 | true |
| `power.restart_plan` | 定时重启：enabled / mode（daily,weekly）/ time / weekday（0=周日） | false / daily / 04:30 / 0 |
| `notify.enabled / notify.wecomWebhook` | 企微推送 | false / 空 |
| `panel.pass_hash` | 面板密码哈希（见上优先级） | 空 |

> ⚠️ **电源操作说明**：重启走 `instance/restart`，与官方「恢复与重置 > 重启云电脑」完全一致——不重装、不影响数据、服务随系统自启，约 1 分钟恢复。重置服务走 `instance/rebuild`，会清空系统盘安装的软件与数据（历史任务/工作空间/个人设置保留），面板需二次确认并输入 RESET，约 2 分钟完成。定时重启在积分领取进行中会自动跳过。

## 🖥️ 面板使用

浅色单页控制台（宝塔式布局），左侧导航分五个页面：

| 页面 | 内容 |
|---|---|
| 🏠 概览 | 实例/凭据/换票/CPU/内存五项瓷片总览 + 实例保活卡片（打开云电脑、暂停恢复、立即保活、保活间隔）+ 部署机状态 |
| 🎯 积分福利 | 当前积分/套餐/下次自动领取时间，手动领取与领取时间设置 |
| ⚙️ 电源管理 | 平台服务状态、重启/重置（高危二次确认）、取消排队、定时重启计划 |
| 🔐 账号与通知 | 账号密码登录（记住密码可自动续期）、立即续期、清除登录、企微 webhook 配置与测试推送 |
| 📝 活动日志 | 全量事件实时流（info/warn/error 分色） |

顶栏徽标实时显示保活状态；`/api/*` 亦支持 Basic Auth（`curl -u user:pass`）供脚本调用。

## 🔐 安全模型

- **凭据存储**：JWT 落盘 `data/jwt.txt`（0600）；密码仅以 AES-256-GCM 密文存于 `data/config.json`，密钥在 `data/.secret`（随机生成、不入库）；明文仅登录瞬间存在于内存，接口不回显
- **面板认证**：登录页签发 HttpOnly 会话 Cookie（7 天，改密码全部失效）；节流保护（10 分钟内连错 8 次锁定）；API 侧 Basic Auth 长期可用
- **默认收敛**：服务默认只监听 `127.0.0.1`，未认证访问一律 401，不重定向、不泄露入口
- **公开暴露三原则**：必须设置 `TA_PANEL_USER` + `TA_PANEL_PASSWORD`；8590 为明文 HTTP，建议套反代上 HTTPS；有条件时叠加边缘认证（如 Cloudflare Access）
- ⚠️ 未启用认证时，任何能访问面板的人可调用 `/api/desktop/open` 获取进入云电脑的临时票据——**等于交出云电脑控制权，切勿裸露公网**

## ❓ 常见问题

**Q：登录报「跳转链未拿到 operationToken」？**
平台 loginFlow 授权要求 code 在同一会话内兑换、跨域携带 Cookie。旧版抓包实现的通病，本仓库已内置修复；若仍出现请附上活动日志中的完整报错。

**Q：服务器重启后要重新登录吗？**
不用。JWT 与密码密文落盘 `data/`，服务启动自动恢复会话；快过期时自动重登。

**Q：面板密码忘了？**
编辑 `.env` 中 `TA_PANEL_PASSWORD` 后重启服务即可，无需其他操作。

**Q：部署机 IP 被平台风控 / 滑块总不过？**
登录链路已内置滑块本地识别（最多 6 轮重试、2s 间隔防风控）。若数据中心 IP 被平台拦截导致验证码图异常，可换部署机或在页面多试几次；保活阶段为纯接口调用，不受影响。

**Q：能改保活频率吗？**
可以，面板「保活间隔」或 `keepalive.refreshSec`（最小 60s）。官方客户端节奏为 5 分钟，更激进只增加风控风险，不建议。

## 🗂️ 项目结构

```
teleagent-free-keepalive/
├── server.js            # HTTP 服务与全部 API 路由
├── lib/
│   ├── login.js         # 平台登录链路（RSA/滑块/加密/换票）
│   ├── auth.js          # 凭据管理与自动续期
│   ├── keepalive.js     # 保活循环 + 心跳 + 自愈
│   ├── power.js         # 重启/重置/定时计划
│   ├── scheduler.js     # 积分定时领取
│   ├── notify.js        # 企微 webhook
│   ├── panelauth.js     # 面板会话/Basic Auth/节流
│   ├── api.js           # 平台接口封装
│   ├── sysmon.js        # 部署机监控
│   └── log.js           # JSONL 日志（14 天轮转）
├── public/              # 前端（原生 HTML/CSS/JS，无框架）
├── data/                # 运行时数据（jwt/密文/日志，gitignore）
├── Dockerfile / docker-compose.yml
└── .env.example
```

---

仅供个人学习与自动化运维研究使用，请遵守平台服务条款，风险自担。
