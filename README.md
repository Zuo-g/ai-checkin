# ai-checkin

基于 GitHub Actions 的多平台 AI 每日自动签到。零服务器、零依赖本机常驻，公开仓库完全免费。

覆盖 **Trae · WorkBuddy · Qoder（国内版 / 国际版）· ZCode（国内版 / 国际版）· MiniMax · AutoClaw（国内版）**，支持多账号，每轮跑完汇总成一条日报推送到微信。

---

## 功能特性

| 能力 | 说明 |
|---|---|
| 多平台、多账号 | 8 个签到任务并行跑，单平台可配多个账号，每个账号独立一行结果 |
| 定时 + 手动 | 每天 4 轮定时（00:08 / 08:13 / 13:08 / 21:08 北京时间），随时可在 Actions 页手动触发 |
| 一条汇总日报 | PushPlus 收 HTML 卡片（圆形状态图标 + 平台 + 账号 + 结果 + 成功/失败统计），企业微信群机器人收 markdown 版；Actions Summary 另附完整表格（含未配置的平台） |
| 失败原因可见 | 退出码 + 日志关键词双判定，识别不到结果时明确提示「详见 Actions 日志」，不再把失败报成 ✅ |
| token 自愈 | 续期轮换后的新 token 经 `actions/cache` 跨次保留，并回写 GitHub Secrets（需配 `SECRET_UPDATER_TOKEN`），缓存丢失也不会越刷越失效 |
| 风控适配 | Qoder 国际版自动维护设备身份（`qoder_machine_id` / runtime-info 组件 / UMID）；第二个国际版账号走独立 workflow，独立主机名与缓存前缀，避免触发「同一设备已领取」 |
| 超时保护 | 每个平台限时 300 秒，单个平台卡死不会拖垮整轮任务 |
| 时间统一 | 日报一律按北京时间（UTC+8）显示 |

---

## 工作流

| 文件 | 显示名 | 覆盖平台 | 定时（北京时间） |
|---|---|---|---|
| `.github/workflows/checkin.yml` | AI 五平台每日签到 | Trae、WorkBuddy、Qoder、Qoder Intl、ZCode、ZCode Intl、MiniMax、AutoClaw | 00:08 / 08:13 / 13:08 / 21:08 |
| `.github/workflows/qoder-account2.yml` | Qoder 国际版 | Qoder 国际版第 2 个账号（独立 Secret / 主机名 / 缓存） | 10:13 / 13:08 |

> 主 workflow 名称沿用历史叫法，实际已接入 6 个平台 8 个任务。未配置 Secret 的平台自动跳过，日报里标 ⏭️ 或不显示。

---

## 快速开始

完整部署步骤、每个 Secret 的取值方式和踩坑排查都在 **[SETUP.md](SETUP.md)**。最短路径：

1. Fork / 新建公开仓库，放入 `.github/workflows/` 下两个文件
2. Settings → Secrets and variables → Actions，按 `SETUP.md` 填各平台 token 和至少一个推送渠道（`PUSHPLUS_TOKEN` 或 `WECOM_WEBHOOK`）
3. Actions → `AI 五平台每日签到` → Run workflow 验证
4. （可选）按 `SETUP.md` 配置 `SECRET_UPDATER_TOKEN` 开启 token 自愈

常用 Secret 一览：

| Secret | 平台 | 格式 |
|---|---|---|
| `TRAE_REFRESH_TOKEN` / `TRAE_ACCOUNTS` | Trae | refreshToken（多账号用 accounts JSON） |
| `TRAE_DEVICE_ID` | Trae | 客户端真实注册设备号，**不配签不上** |
| `WORKBUDDY_REFRESH_TOKEN` | WorkBuddy | 每行一个 `手机号:AT:RT` |
| `QODER_TOKENS` | Qoder 国内版 | `access\|refresh`，多账号换行或 `&` |
| `QODER_GLOBAL_TOKENS` | Qoder 国际版 | `备注\|access\|refresh[\|uid]` |
| `QODER_GLOBAL_TOKENS_2` | Qoder 国际版账号 2 | 同上，独立 workflow 使用 |
| `ZCODE_CN_TOKENS` / `ZCODE_INTL_TOKENS` | ZCode 国内版 / 国际版 | `jwt\|device_mid` |
| `MINIMAX_TOKEN` + `MINIMAX_USER_ID` | MiniMax | token + storage.json 的 `realUserID` |
| `AUTOCLAW_CN_TOKENS` | AutoClaw 国内版 | `备注\|access\|refresh\|device_id`，多账号换行 |
| `PUSHPLUS_TOKEN` / `WECOM_WEBHOOK` | 推送 | 至少填一个 |
| `SECRET_UPDATER_TOKEN` | 可选 | 回写轮换后的 token，需 `Secrets: write` |

---

## 目录结构

```
.
├── .github/workflows/
│   ├── checkin.yml          # 主签到：8 个任务 + 汇总日报 + Secret 回写
│   └── qoder-account2.yml   # Qoder 国际版账号 2（独立设备身份）
├── .gitattributes           # 强制 LF，防止 CRLF 破坏 run: 脚本
├── SETUP.md                 # 部署指南 / Token 获取 / 排错
└── README.md
```

签到脚本本身不在仓库里：workflow 运行时从各上游仓库的 `main` 分支拉取到 `scripts/`，详见下方「致谢」。

---

## 运行机制

**token 缓存（关键）**：各平台脚本续期都会轮换 token，旧值立即作废。Actions 工作目录跑完即丢，所以必须用 `actions/cache` 把新 token 带到下一轮（`scripts/` 下各脚本自己的缓存文件，清单见 SETUP.md）。删掉这段的表现是「第一次正常，第二次开始全部 401」。

**三层保险**：`Secret（种子）→ actions/cache（主存）→ Secret 回写（自愈）`。缓存 7 天不访问会被清理，配了 `SECRET_UPDATER_TOKEN` 后 Secret 始终持有最新值，缓存丢了也能重新起链。

**失败判定**：脚本失败时经常仍 `exit 0`，因此除了退出码还扫日志关键词。只有鉴权类错误（token 失效 / `10101` / `12153` / `invalid_grant` 等）才清缓存回落 Secret；限流、超时、领取被拒保留缓存，避免掐断轮换链。

**日报渲染**：按关键词优先级给每个账号挑出最有代表性的一行结果，去重后一账号一行；WorkBuddy 额外显示连签天数与积分；识别不到结果时提示看日志，绝不硬填「已签到」。

---

## 定时与外部触发

GitHub 自带的 schedule 在高峰期会延迟数小时甚至丢任务，因此仓库保留原生 cron 作兜底，另用 [cron-job.org](https://cron-job.org) 准点调用 `workflow_dispatch` API 触发（外部定时器配置见工作区 `cronjob-config.md`，不随仓库分发）。两条路并行无冲突，workflow 内的 `concurrency` 组会拦重复并发。

注意：仓库 60 天无提交会被 GitHub 禁用 schedule，需定期补一次提交保活。

---

## 安全与合规

- token 只存 GitHub Secrets，不进仓库、不进日志（回写时用 `::add-mask::` 脱敏）
- workflow 仅 `permissions: contents: read`；回写 Secret 用单独的最小权限 PAT
- 全部脚本为第三方逆向实现，与各平台官方无关。批量代签属于用户协议灰色地带，建议仅用于自己的账号

---

## 致谢

签到逻辑来自以下开源项目，本仓库只做编排、调度与汇总推送：

- [L0NE-6/Trae-AutoCheckin](https://github.com/L0NE-6/Trae-AutoCheckin)
- [L0NE-6/WorkBuddy-Daily](https://github.com/L0NE-6/WorkBuddy-Daily)
- [L0NE-6/Qoder-Daily](https://github.com/L0NE-6/Qoder-Daily)
- [L0NE-6/ZCode-Daily](https://github.com/L0NE-6/ZCode-Daily)
- [L0NE-6/AutoClaw-Daily](https://github.com/L0NE-6/AutoClaw-Daily)
- [mgmg22/QinglongMy](https://github.com/mgmg22/QinglongMy)（MiniMax）
