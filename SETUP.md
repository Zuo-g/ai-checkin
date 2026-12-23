# AI 五平台自动签到 · GitHub Actions 部署指南

**平台**：Trae · WorkBuddy · Qoder · ZCode · MiniMax
**推送**：企业微信群机器人 + PushPlus
**成本**：公开仓库完全免费

---

## 为什么不建议用青龙？

这台轻量服务器的容器出网 TCP 被拦（`Errno 113 Host is unreachable`），而所有签到脚本都靠 HTTPS 调平台 API，**在青格里一个都跑不起来**。GitHub 的 runner 网络完好，不存在这个问题。

---

## 部署步骤（10 分钟）

### 1. 新建仓库

GitHub → **New repository**
- 名称随意，比如 `ai-checkin`
- **选 Public**（私有仓库每月有 2000 分钟免费额度，这个任务约 60 分钟/月，也够用；但 Public 最省心）
- 不要勾选 README

### 2. 上传 workflow

仓库里新建目录结构：

```
.github/workflows/checkin.yml
```

把本包里的 `checkin.yml` 内容粘进去保存。

GitHub 网页新建文件时，如果不给 `.yml` 后缀会自动加 `.txt`，**注意确认文件名是 `checkin.yml`**。

### 3. 配置 Secrets

**Settings → Secrets and variables → Actions → New repository secret**

逐条添加：

| Secret | 值 | 必填 |
|---|---|:-:|
| `TRAE_REFRESH_TOKEN` | Trae refreshToken（单账号） | ⭕ |
| `TRAE_ACCOUNTS` | accounts 数组整行 JSON（多账号，优先于上一条） | ⭕ |
| `TRAE_DEVICE_ID` | 客户端真实注册设备号，见下方「Trae 设备号」 | ⭕ |
| `WORKBUDDY_REFRESH_TOKEN` | 每行一个 `手机号:AT:RT` | ⭕ |
| `QODER_TOKENS` | 国内版，多账号换行或 `&` | ⭕ |
| `QODER_GLOBAL_TOKENS` | 国际版（每天 100 Credits），格式 `备注\|access\|refresh\|uid`，uid 可省略 | ⭕ |
| `QODER_GLOBAL_TOKENS_2` | 国际版第二个账号，走独立 workflow，见下方「Qoder 国际版第二个账号」 | ➖ |
| `ZCODE_CN_TOKENS` | 国内版 | ⭕ |
| `ZCODE_INTL_TOKENS` | 国际版 | ⭕ |
| `MINIMAX_TOKEN` | MiniMax Code token | ⭕ |
| `MINIMAX_USER_ID` | storage.json 里的 `realUserID` | ⭕ |
| `MINIMAX_UUID` | 可选 | ➖ |
| `MINIMAX_DEVICE_ID` | 可选 | ➖ |
| `AUTOCLAW_CN_TOKENS` | AutoClaw 国内版，格式 `备注\|access\|refresh\|device_id`，见下方「开启 AutoClaw 国内版签到」 | ➖ |

### 可选：账号显示名

上游脚本只认序号（「账号1」），拿不到昵称，所以默认显示真实 ID 的短形式。
想显示人话，去仓库 Secrets 加下面任意几个（**全部可选**，不填也能跑，多账号用逗号分隔）：

| Secret | 对应平台 |
|---|---|
| `TRAE_LABEL` | Trae |
| `WORKBUDDY_LABEL` | WorkBuddy |
| `QODER_CN_LABEL` / `QODER_INTL_LABEL` | Qoder 中国版 / 国际版 |
| `ZCODE_CN_LABEL` / `ZCODE_INTL_LABEL` | ZCode 国内版 / 国际版 |
| `MINIMAX_LABEL` | MiniMax |

例如填 `星野`、`156*******83`、`星野·主号`。
| `WECOM_WEBHOOK` | `https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=xxx` | ⭕ |
| `QYWX_TOKEN` | 企业微信 key（备用，与 WECOM_WEBHOOK 二选一即可） | ⭕ |
| `PUSHPLUS_TOKEN` | PushPlus token（个人微信） | ⭕ |
| `PLUSPLUS_TOKEN` | PushPlus token（备用命名） | ⭕ |

> **推送至少填一个**，否则手机收不到任何通知。
> 不用的平台留空即可，脚本会自动跳过并在结果表里标注「⏭️ 跳过」。

### 4. 启用 workflow

**Actions** 标签页 → 左侧找到 `AI 五平台每日签到` → 点 **Enable workflow**

### 5. 手动跑一次验证

Actions → 选中该 workflow → 右上角 **Run workflow** → 等 1~2 分钟

看两处：
- **Summary 区域**：完整表格，**含未配置（⏭️）的平台**，方便排查漏配的 Secret
- **手机**：只收到 **一条** 汇总消息，只含成功/失败的平台；未配置的平台不占位，也不重复标题

> 账号列展示的是**真实账号标识**（Trae UID / 脱敏手机号 / Qoder uid / ZCode user_id / MiniMax user_id），
> 由脚本自动解析，不需要你手填。

---

## 怎么拿各平台的 Token

| 平台 | 命令 | 说明 |
|---|---|---|
| Trae | `python trae_get_token.py --accounts` | 在装有 Trae 客户端的 Windows 上，自动解密 |
| WorkBuddy | `python workbuddy_daily.py --export-env --save` | 桌面端 v5.3.8+ 登录后运行 |
| Qoder | `python qoder_login.py [--region global]` | 浏览器授权一次，输出 `access\|refresh` |
| ZCode | `python zcode_login.py [--region intl]` | 输出 `jwt\|device_mid` |
| MiniMax | `python minimax_checkin.py --export-env --save` | 客户端重新登录后运行 |

登录辅助脚本都在对应仓库里，先 `git clone` 到本地跑。

### 开启 Qoder 国际版签到

1. 本机跑 `python qoder_login.py --region global`，浏览器授权后输出 `access\|refresh`。
2. 把输出填进 Secret `QODER_GLOBAL_TOKENS`；想显示昵称就写成 `星野\|access\|refresh`，
   末尾还可以再补一段 `\|uid`（省略时脚本自己从活动列表读）。多账号一行一个。
3. Actions 页手动 `Run workflow` 跑一次。日报会单独出现「Qoder Intl」一行，
   和中国版「Qoder」互不干扰；不填这个 Secret 时该行自动隐藏。

国际版活动只下发给带官方设备身份的请求。runner 上会自动从官方 npm 包提取
runtime-info 组件，组件、设备号和续期后的 token 都已加入 `actions/cache`。
**不要手动配 `QODER_MACHINE_TOKEN` / `MACHINE_CODE` / `MACHINE_TYPE`**：
多账号会被判成同一设备，反而领不到。活动窗口每天 10:00（北京时间）开启，
现有 10:13 那轮 cron 已覆盖。

### 开启 AutoClaw 国内版签到

上游脚本 `L0NE-6/AutoClaw-Daily` 的 `autoclaw_cn_daily.py`，主 workflow 已接入（未配 Secret 自动跳过）。

1. 本机跑登录工具（工作区里的 `autoclaw_login.py`）：
   ```cmd
   python autoclaw_login.py --note 主号 --verify
   ```
   输入手机号 → 短信验证码 → 终端横线之间打印一行 `主号|access|refresh|device_id`，整行复制。
2. 新建 Secret `AUTOCLAW_CN_TOKENS`，粘贴那一行。多账号**一行一个（换行分隔）**，不要用 `&`。
3. Actions → `AI 五平台每日签到` → `Run workflow`，日报里多一行「AutoClaw」。

坑：
- 必须写备注（`--note 主号`），否则显示名会退回手机号；备注不能含 `|`。
- `device_id` 不要手改：登录时生成，续期也用它。
- 旧 token 到期后脚本用 `refresh_token` 自动续期，新凭据写进缓存并经 SECRET_UPDATER_TOKEN 回写 Secret；
  `登录态已过期` / `续期失败` 才按失败处理并清缓存，需重跑第 1 步重新登录。
- 每日奖励含两份：任务中心签到 + 桌面端 2.6 签到卡（+300，与任务叠加），报告行会把两者与活动福利一并列出。

### Qoder 国际版第二个账号（独立 workflow）

服务端按设备身份限额：共用 `qoder_machine_id` / `machineCode` / 主机名的账号，
第一个领完后其余的 claim 会返回 `200 + status=BLOCKED`、
`failureCode=SAME_PERSON_ALREADY_CLAIMED`。**所以第二个账号不能塞进主 workflow**，
必须走独立的 `.github/workflows/qoder-account2.yml`（独立主机名 `qoder-account2-actions`、
独立缓存前缀 `ai-checkin-qoder2-token-`、不注入设备三件套）。

1. 本机跑 `python qoder_login.py --region global --note 账号2名字`，浏览器用新账号授权，
   输出 `账号2名字|access|refresh`。
2. 新建 Secret `QODER_GLOBAL_TOKENS_2`，填那一行。
3. Actions → `Qoder 国际版` → `Run workflow`（每天 10:13 也会自动跑）。

---

## 三个必须知道的点

### 1. 缓存机制不能删

`refreshToken` 每次续期都会轮换，旧值立刻作废。而 Actions 的工作目录跑完就丢，**必须靠 `actions/cache` 把新 token 带到下一次运行**。

workflow 里那段 `actions/cache` 一行都不能删。删了的表现是：第一次正常，第二次开始全部 401。

### 2. 缓存 7 天会被清

如果 workflow 连续超过一周没成功运行，恢复不到缓存，就会退回用 Secret 里的旧 token，需要重新跑一次 `*_login.py` 或 `--export-env --save` 更新 Secret。

正常每天定时跑就不会触发这个。

### 3. 定时不是准点的

GitHub 的 schedule 在高峰期可能延迟几分钟到十几分钟。另外 GitHub 免费账户的定时任务有排队延迟，繁忙时可能更久。

workflow 里的 cron 已经错开了整点（13 分），避免和全网其他定时任务撞在一起。

---

## 常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| 全部 401 | Secret 值带了引号 | 去掉引号，Secret 是纯文本 |
| 第一次正常，第二次开始全 401 | **token 缓存路径写错**（脚本把缓存写在 `scripts/` 下，名字各不相同） | 已修正，见下方「token 缓存」 |
| 日报里失败却显示 ✅ | 只按退出码判定，而脚本失败时仍 exit 0 | 已修正：退出码 + 日志关键词双判定 |
| 日报时间比手机早/晚几小时 | runner 用 UTC | 已修正：强制按北京时间 UTC+8 |
| Trae 报 `10101 refresh token is not matched` | refreshToken 被上一轮轮换作废，缓存没存下来 | 重新提取 refreshToken 更新 Secret |
| Trae 报 `9074` | 设备号不对 / 触发限流 | 用客户端真实设备号；限流等下轮 cron 补签 |
| Trae 报 `9095` | 该**设备**今天已被签过（可能签的是别的账号），不代表本账号签到 | 检查 `TRAE_DEVICE_ID` 是否为本账号客户端真实注册号 |
| **Trae 显示成功但 App 里仍未签到** | **缺 `TRAE_DEVICE_ID`**，脚本用了生成的假设备号 | **必填**，见下方「Trae 设备号」 |
| Qoder 一直 pending | 缺 UMID 设备身份 | 在装有 Qoder 客户端的机器上跑一次取 token 流程 |
| 手机收不到推送 | Secret 没填或填错 | 检查 `WECOM_WEBHOOK` / `PUSHPLUS_TOKEN` |
| MiniMax 报 401 | `MINIMAX_USER_ID` 填错 | 必须是 storage.json 的 `realUserID`，不是 JWT 的 `user.id` |
| 脚本报 ModuleNotFoundError | 依赖没装全 | workflow 里已装 `requests` + `python-dotenv`，如还缺可在该 step 追加 |

### ⚠️ Trae 设备号（不配就永远签不上）

Trae 的签到接口**按 `x-device-id` 维度**判断「今天签没签」。这个号必须是 Trae 客户端
**真实注册过**的那串十进制数字，脚本自己生成的一律无效；而且**一个设备号一天只能签一个账号**。

在 Windows 上从客户端的 storage.json 取：

```
%APPDATA%\Trae CN\User\globalStorage\storage.json
```

里面形如 `iCubeAuthInfo://icube-dc:<设备号>` 的键，冒号后面那串就是：

```powershell
Select-String -Path "$env:APPDATA\Trae CN\User\globalStorage\storage.json" -Pattern 'icube-dc:(\d+)' |
  ForEach-Object { $_.Matches[0].Groups[1].Value }
```

把结果填进 Secret `TRAE_DEVICE_ID`。

⚠️ 没配的表现很隐蔽：脚本会**打印「今日已签到」并 exit 0**，日报显示 ✅，
但客户端里始终还是未签到——因为那个假设备号当天已被别的账号用掉了。
workflow 里已加检测：日志同时出现「今日已签: False」和 `9095` 时按失败上报。

### ⚠️ token 缓存（最容易踩的坑）

各脚本**每次续期都会轮换 token**，且都把新 token 写进「脚本所在目录」下的缓存文件。
如果 `actions/cache` 路径没对上，每次运行都会拿 Secret 里那个已被轮换作废的旧 token 去刷，
表现为**第一次正常、之后越刷越失效**。

| 脚本 | 缓存文件（相对 `scripts/`） |
|---|---|
| Trae | `.trae_token_cache.json`（也可用 `TRAE_TOKEN_CACHE` 指定） |
| MiniMax | `.minimax_token.json` |
| WorkBuddy | `wb_refresh_tokens.json` + `WORKBUDDY_ACCESS_TOKEN.txt` |
| Qoder | `qoder_tokens.json` + `qoder_machine_id` + `qoder_umid/`（后两项是国际版风控身份） |
| AutoClaw | `autoclaw_cn_tokens.json`（续期后轮换的新 token） |

所以**不要在本地重复运行这些脚本去"验证一下"**——每跑一次就会把 Secret 里的 token 轮换掉。

---

## 关于安全性

- token 只存在 GitHub Secrets 里，不进仓库、不进日志
- workflow 用 `permissions: contents: read`，只读权限
- 脚本从各项目 `main` 分支拉取。如果你介意供应链风险，可以改成下载后本地审计，或把文件 fork 到自己仓库固定版本

---

## 合规

全部为第三方逆向实现，与各平台官方无关。批量代签在用户协议里属灰色地带，建议只用自己的账号、单账号规模使用。
