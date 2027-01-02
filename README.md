# 2026–2027 英国 giffgaff 实体 SIM / eSIM 激活、保号、防扣费与中国漫游全攻略（旗舰参考版）

[![Updated](https://img.shields.io/badge/版本更新-2026--12%20%7C%202027%20旗舰版-0f766e)](https://getgiffgaff.com/)
[![Zero-Login Tools](https://img.shields.io/badge/免登录工具-12%20款纯前端浏览器小工具-1d4ed8)](https://getgiffgaff.com/tools/?utm_source=dist_github)
[![Compare Matrix](https://img.shields.io/badge/选卡横评-英国%204%20款%20%2B%20港美%206%20款精选-4f46e5)](https://getgiffgaff.com/compare/?utm_source=dist_github)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

**语言切换**：**简体中文** · **[English Flagship Guide](README.en.md)**

**快捷导航**：[12 个免费免登录工具 (`/tools/`)](https://getgiffgaff.com/tools/?utm_source=dist_github) · [English Tools Hub (`/en/tools/`)](https://getgiffgaff.com/en/tools/?utm_source=dist_github) · [海外手机卡对比中心 (`/compare/`)](https://getgiffgaff.com/compare/?utm_source=dist_github) · [公开核验数据集 (`datasets/`)](https://github.com/siuserxiaowei/giffgaff-china-activation-guide/tree/main/datasets) · [姊妹仓库：国内激活与 Python `.ics` 脚本库](https://github.com/siuserxiaowei/giffgaff-china-activation-guide)

### 🧰 免费免登录在线工具（纯前端 · 零上传 · 零 PII）

以下工具全部在你的浏览器本地运行，不上传手机号、ICCID 或设备信息，断网保存后也可离线核对：

| 工具 | 解决什么问题 | 直接打开 |
| :--- | :--- | :--- |
| **国行手机兼容自查** | 30 秒判断国行/港版/美版手机能否用 giffgaff 实体卡或 eSIM（含国行 iPhone Air 纯 eSIM 边界） | [打开工具](https://getgiffgaff.com/tools/china-phone-sim-compatibility/?utm_source=dist_github) |
| **离线 ICCID / EID 解码器** | 纯前端解码 18–20 位 ICCID（Luhn）与校验 32 位 eSIM EID（GSMA SGP.22 Mod-97） | [打开工具](https://getgiffgaff.com/tools/iccid-eid-decoder/?utm_source=dist_github) |
| **第 5 个月保号日历生成器** | 输入上次计费动作日期，导出 `.ics` 系统日历提醒（Apple / Google / Outlook 通用），防 6 个自然月休眠停号 | [打开工具](https://getgiffgaff.com/tools/keep-number-reminder/?utm_source=dist_github) |

> 完整 12 款免费工具见 [getgiffgaff 工具中心](https://getgiffgaff.com/tools/?utm_source=dist_github)；命令行用户可用姊妹仓的 [Python 零依赖 `.ics` 脚本](https://github.com/siuserxiaowei/giffgaff-china-activation-guide)。

> **独立第三方非官方声明**：本仓库由独立第三方双语英国/香港/美国 SIM 实操教程、免费工具与实体卡零售支持站 [getgiffgaff.com](https://getgiffgaff.com/) 维护，**非英国 giffgaff Ltd.、Virgin Media O2、ENC Mobile 或任何电信运营商官方组织，不代表官方客服**。所有实时资费、漫游政策（含 Term 2.9）、30 天 PAC 携号转网与 90 天余额退款规则，请以 [giffgaff.com](https://www.giffgaff.com/) 及 [help.giffgaff.com](https://help.giffgaff.com/) 官方最新页面为准。

---

## 目录

- [一、5 个月保号速通与 `30p`/条计费清单（6 个自然月休眠 vs Term 2.9 双轨机制）](#一5-个月保号速通与-30p条计费清单6-个自然月休眠-vs-term-29-双轨机制)
- [二、中国大陆漫游资费（PAYG）与国行手机 30 秒防扣光设置](#二中国大陆漫游资费payg与国行手机-30-秒防扣光设置)
- [三、停机后救援：30 天 PAC 携号转网与 90 天余额退款窗口](#三停机后救援30-天-pac-携号转网与-90-天余额退款窗口)
- [四、日常高频操作：发短信/打电话格式、官方短码、查号查余额与改密换号](#四日常高频操作发短信打电话格式官方短码查号查余额与改密换号)
- [五、激活实体卡、国内银行卡 3DS 拒付急救与 G2 成品卡 4 步接管](#五激活实体卡国内银行卡-3ds-拒付急救与-g2-成品卡-4-步接管)
- [六、深度排障：无信号、收发短信失败、默认 PIN 5555 / PUK 锁卡与 SIM Swap](#六深度排障无信号收发短信失败默认-pin-5555--puk-锁卡与-sim-swap)
- [七、eSIM 激活边界、国行 iPhone Air 纯 eSIM 限制与欧盟漫游](#七esim-激活边界国行-iphone-air-纯-esim-限制与欧盟漫游)
- [八、防坑与合规边界（四条服务与隐私红线）](#八防坑与合规边界四条服务与隐私红线)
- [九、资源附录：12 款纯前端免登录工具、2026–2027 场景速查与透明参考目录指引](#九资源附录12-款纯前端免登录工具20262027-场景速查与透明参考目录指引)

---

## 一、5 个月保号速通与 `30p`/条计费清单（6 个自然月休眠 vs Term 2.9 双轨机制）

在英国境外长期持有 giffgaff，**首屏先记牢两套彼此独立的运营商规则**：

### A. 6 个自然月无计费休眠回收与 `30p`/条速通清单
根据 [官方停用规则](https://help.giffgaff.com/en/articles/242797-understanding-why-your-number-has-been-deactivated)，号码每 **6 个自然月** 必须至少产生 1 次合规计费动作或充值，否则逾期回收且无法在 giffgaff 原网恢复：

| 操作方式 | 是否重置 6 个月计时 | 实操核验建议 |
| :--- | :---: | :--- |
| 发送 1 条普通蜂窝短信（如发给国内 `+86` 或英国号） | ✅ **有效** | **首选最低成本（`30p`/条，如发 2 条约 `60p`，以官方实时资费为准）**；发完 24–48 小时去后台 Usage Statement 核对确实扣掉 `£0.30`（[核验教程](https://getgiffgaff.com/guides/giffgaff-usage-statement-balance-deduction-check/)） |
| 拨打 1 通短电话或产生计费动作 | ✅ **有效** | 通话按 `£1/分钟` 计费，操作全程保持数据漫游关闭 |
| 充值 Credit 余额（如兑换 `£10` 充值券）或买 Plan | ✅ **有效** | 适合余额低于 `£2` 时顺带补充话费并续期 |
| 仅开机待机 / 仅接收免费验证码短信 | ❌ **无效** | **最高频翻车原因**：国内收短信免费（`£0`），不产生计费流水，绝不重置计时 |
| Wi-Fi 环境下走流量发送的 iMessage / 安卓 RCS 消息 | ❌ **不可依赖** | 未走运营商蜂窝短信计费网关（未扣 `30p`）均不算保号，发保号短信前先关 RCS / iMessage（[RCS 误区](https://getgiffgaff.com/guides/giffgaff-rcs-messaging-china-keep-number/)） |

👉 **每次发完保号短信后必做**：立即打开 **[第 5 个月 `.ics` 保号日历提醒工具](https://getgiffgaff.com/tools/keep-number-reminder/?utm_source=dist_github)**（或使用姊妹仓 Python 脚本）导出提前 30 天缓冲提醒写入手机系统日历。

### B. Term 2.9 长期海外漫游合规风险（与 6 个月休眠不同！）
- 根据 [giffgaff 官方服务条款](https://www.giffgaff.com/boiler-plate/terms)（Term 2.9），其移动服务主要面向英国居民及阶段性出境漫游。如果号码长期在英国境外驻网且无英国本地使用记录，即便按时每 5 个月发短信，仍可能面临漫游合规审查或漫游受限风险。
- **稳健策略**：① 卡内 PAYG 余额维持在 `£10` 左右即可，勿囤大额话费；② 核心银行、券商与主力 AI 账号首日开启 TOTP 验证器 / Passkey；③ 跑一次 **[2026 停机风险与备选卡诊断](https://getgiffgaff.com/tools/disconnection-risk-check/?utm_source=dist_github)**，按需搭配香港 `+852` 或美国 `+1` 实体卡分散风险（[2026 长期漫游停机与备选方案](https://getgiffgaff.com/guides/giffgaff-2026-overseas-disconnection-alternatives/)）。

---

## 二、中国大陆漫游资费（PAYG）与国行手机 30 秒防扣光设置

> [!CAUTION]
> 插卡前或插卡第一时间请务必关闭英国卡槽的 **移动数据漫游（Data Roaming）** 及双卡自动流量切换！按 `£0.20/MB`（约 `£200/GB` 量级）计算，后台偷跑 50MB 流量就会把 `£10` 话费扣成 `£0`。

- **中国大陆 PAYG 标准费率**（以 [giffgaff 官方漫游资费页](https://www.giffgaff.com/roaming-charges) 实时公示为准）：
  - **接收短信**：**免费（`£0`）**（国内收海外验证码不扣钱，但**不计入** 6 个月保号动作）。
  - **发送普通短信**：**`£0.30` / 条**（标准低成本保号动作）。
  - **拨打 / 接听电话 / 收听语音信箱**：**`£1.00` / 分钟**。
  - **移动数据漫游**：**`£0.20` / MB**（可用 [中国漫游 PAYG 费用试算器](https://getgiffgaff.com/tools/china-roaming-cost/?utm_source=dist_github) 估算）。
- **国行手机 30 秒防偷跑三步检查**：
  1. 关闭英国卡 **数据漫游** + 关闭双卡 **允许切换蜂窝数据 / Wi-Fi 助理**；
  2. iPhone 进入 *设置 → App → 信息 / FaceTime*，**取消勾选 `+44` 号码**，杜绝每次 `30p` 的静默国际激活短信（[修复教程](https://getgiffgaff.com/guides/uk-number-imessage-activation-deduction-fix/)）；
  3. 陌生漫游来电不接听，联系官方 Agent 关闭境外 **Voicemail 语音信箱**，避免漏接来电自动转入语音信箱产生 `£1/分钟` 扣费（[语音信箱开关说明](https://getgiffgaff.com/qa/07-voicemail-switch/)）。

---

## 三、停机后救援：30 天 PAC 携号转网与 90 天余额退款窗口

如果收到官方停机通知或号码刚进入销户（Deactivated）状态，请第一时间核查两大官方救援窗口：

1. **30 天 PAC 携号转网窗口**：号码停用后 **30 天内**，符合条件的持卡人仍可在官方后台或通过 Agent 申请 9 位 **PAC 码（Porting Authorisation Code，有效期 30 天）**，把原 `+44` 号码迁入其他支持转入的英国运营商以保住绑定账号（详见 [PAC 申请与转网指南](https://getgiffgaff.com/guides/giffgaff-pac/) · [转入 Lebara / 3UK 实操](https://getgiffgaff.com/guides/giffgaff-pac-port-to-lebara-3uk/)）。
2. **90 天合规余额（Credit）退款窗口**：停用销户后 **90 天内**，可联系官方 giffgaff Agent 申请退还账户内符合条件的剩余 PAYG Airtime Credit（因违规/反欺诈被封禁的情形除外，详见 [停机与退款说明](https://getgiffgaff.com/guides/giffgaff-ban-refund/)）。
3. **区分风控禁用（`disabled`）与销户回收（`deactivated`）**：账号登录提示禁用可提交工单核验申诉（[账号禁用恢复边界](https://getgiffgaff.com/guides/giffgaff-disabled-account-recovery/)）；若逾期未保号且超过 30 天 PAC 窗口回收，则无法找回原号。

---

## 四、日常高频操作：发短信/打电话格式、官方短码、查号查余额与改密换号

- **国际拨号与发短信格式**（可直接用 [`+44` 号码格式化工具](https://getgiffgaff.com/tools/uk-number-formatter/?utm_source=dist_github) 校验）：
  - **发给中国大陆手机号**：`+86` + 11 位手机号（如 `+8613800138000`，中间不留横杠或多余前缀）。
  - **发给英国手机号 / 网站填英国号**：去掉英国本地 `07` 的首位 `0`，写作 `+447123456789`（详见 [给国内 +86 打电话发短信指南](https://getgiffgaff.com/guides/giffgaff-call-china/) · [英国号码格式避坑](https://getgiffgaff.com/guides/giffgaff-uk-number-format/)）。
- **giffgaff 官方常用短码速查**：
  - `*100#`：拨号盘查询 PAYG Credit 话费余额（境外部分漫游基站可能不支持 USSD，优先以 App / 网页 Dashboard 显示为准）。
  - 发短信 `NUMBER` 到 `43430`：免费回执查询本机 `+44` 号码与账号 Member Name。
  - `43430` / `43431`：官方自助语音充值 / 查询热线。
  - `65075`：发短信 `PAC` 到 `65075` 申请携号转网码（或直接在官网 Dashboard 申请）。
  - `1626` / `1616` / `443`：关闭 / 开启 / 收听语音信箱（境外漫游建议直接找官方 Agent 后台关闭）。
- **更改手机号、邮箱与密码**：
  - **自助换新号**：官网 *Account → Personal details → Get a new giffgaff number*（注意：换号后原号**立即作废不可撤回**，且账号换号次数有限，操作前务必先解绑所有银行与平台，详见 [自助换号须知](https://getgiffgaff.com/qa/01-change-number/)）。
  - **改邮箱 / 重置密码**：在 *Personal details* 验证修改邮箱；忘密码走 [官方密码重置页](https://www.giffgaff.com/auth/reset-password)（[登录排障指南](https://getgiffgaff.com/guides/giffgaff-login-help/)）。

---

## 五、激活实体卡、国内银行卡 3DS 拒付急救与 G2 成品卡 4 步接管

### 5.1 G0 空白卡激活与 3DS 拒付急救
1. **核验无锁状态**：确认手机无运营商网络锁（iPhone *设置 → 通用 → 关于本机 → 运营商锁* 显示 `无 SIM 卡限制`）。
2. **输入激活码**：打开 [giffgaff 官方激活页](https://www.giffgaff.com/activate) 输入卡板 6 位激活码（或卡背 13/19 位序列号）；若遇到 Cloudflare `Access Denied`，参照 [激活页 Access Denied 修复指南](https://getgiffgaff.com/guides/giffgaff-activate-access-denied/) 处理。
3. **绑定长期邮箱并校验邮编语法**：使用长期个人邮箱注册；如需校验英国邮编格式，先跑一次 [英国邮编格式校验器](https://getgiffgaff.com/tools/uk-postcode/?utm_source=dist_github)（切勿使用虚假地址生成器）。
4. **选择 0 月租 `Pay as you go`**：在选套餐页面**滑到最底部**点选 `Pay as you go`（`No monthly plan`，仅充 Credit 余额，最低首充 `£10`）。
5. **国内银行卡 3DS 验证失败 / 扣款被拒怎么办？**
   - 纯银联卡不支持直接扣款，国内双币 Visa / MasterCard 极易在英国电信 3DS2 验证环节被拒。**切勿反复连刷同一张卡**，以免触发银行冻结或账号结账限制。
   - **稳妥解法**：改用 **16 位官方 `£10` 充值券（Top-up Voucher）**，在激活页点击 `Redeem a voucher`（老号入口 `giffgaff.com/buy/redeem`）直接核销入账 `£10` Credit（详见 [国内银行卡 3DS 激活扣款失败与 Voucher 解决指南](https://getgiffgaff.com/guides/giffgaff-china-bank-3ds-activation-failed/) · [券码核销排障](https://getgiffgaff.com/guides/giffgaff-voucher-code-not-working/)）。

### 5.2 G2 预激活成品卡到手必做：4 步安全接管 SOP
若直接入手 G2 预激活成品卡（参考价 `¥218`），请在绑定重要账号前完成以下 4 步，完成账号独占接管、大幅降低卖家找回风险：
1. **换绑本人邮箱**：登录 `giffgaff.com/profile/details`，将账号邮箱更换为本人常用邮箱并验证。
2. **重置独立密码**：设置全新高强度密码，使历史登录凭据失效。
3. **确认两个自动扣款开关为 OFF**：在 *Payment details* 确认 `Auto top-up` 与 `Recurring plan` 均为关闭状态，无任何外部支付卡残留。
4. **关闭手机漫游流量并设好第 5 个月提醒**：完成上方 30 秒防扣费设置，并用 [第 5 个月 `.ics` 保号日历工具](https://getgiffgaff.com/tools/keep-number-reminder/?utm_source=dist_github) 建好提醒（详见 [G2 成品卡安全与 4 步移交指南](https://getgiffgaff.com/guides/giffgaff-pre-activated-sim-safety-handover/)）。

---

## 六、深度排障：无信号、收发短信失败、默认 PIN 5555 / PUK 锁卡与 SIM Swap

- **无信号 / 收不到短信**：
  1. 检查手机自带与第三方安全管家的“境外 / `+44` 垃圾短信拦截箱”。
  2. **手动选网（Manual Roam）**：关闭“自动选择网络”，手动切换 **中国移动** 或 **中国联通** 后开关飞行模式或重启；用 [官方 APN 生成器](https://getgiffgaff.com/tools/apn-config-generator/?utm_source=dist_github) 检查 APN 是否为 `giffgaff.com`（用户名 `gg`，密码 `p`）。
- **发不出短信 / 打电话提示“设置了限制”**：
  - 确认 Credit 余额不低于单条短信 `£0.30` 或最低通话门槛；检查官网 *Account → Service settings* 里的国际漫游开关与 `Credit spend cap` 消费上限（详见 [发不出短信排查](https://getgiffgaff.com/guides/giffgaff-sms-send-failed/) · [余额消费上限设置](https://getgiffgaff.com/guides/giffgaff-credit-spend-cap/)）。
- **默认 SIM PIN `5555` 与 PUK 芯片报废急救**：
  - giffgaff 实体卡默认 SIM PIN 为 **`5555`**。连续输错 3 次 PIN 会锁卡索要 PUK 码——此时请登录官网 `giffgaff.com/profile/details#puk` 获取专属 8 位 PUK 码，**绝对不要盲猜 PUK**（输错 10 次芯片硬件永久报废，只能用空白 G0 卡做 SIM Swap，详见 [PIN 与 PUK 解锁教程](https://getgiffgaff.com/guides/giffgaff-sim-pin-puk/)）。
- **SIM Swap 自助补换卡（英国时间每日 `04:30–21:30` 开放）**：
  - 老卡芯片损坏、PUK 输错报废或 eSIM 换机丢失时，准备一张全新未激活 **G0 空白实体卡（参考价 `¥89`）**，登录**原账号**走 `Replace my SIM` 即可 `£0` 免费把原 `+44` 号码和余额转移到新卡上。**切记不要误点挂失（Report Lost/Stolen）**，否则账号会被加安全限制导致普通白卡无法自助换卡（[SIM Swap 换卡全攻略](https://getgiffgaff.com/guides/giffgaff-sim-swap-lost-sim-replacement/)）。

---

## 七、eSIM 激活边界、国行 iPhone Air 纯 eSIM 限制与欧盟漫游

- **无静态二维码**：giffgaff **不提供静态 eSIM 二维码**，必须在支持原生 eSIM 且无锁的手机上通过官方 **giffgaff App** 内在线下发。换卡或下单前务必用 **[eSIM 机型兼容性检测工具](https://getgiffgaff.com/tools/esim-compatibility/?utm_source=dist_github)** 核对。
- **国行 iPhone Air 纯 eSIM 机型诚实边界**：国行版 iPhone Air 取消了实体 SIM 卡槽，既无法插入海外实体 SIM 卡，也无法插入 `ESTKme` / `Xesim` / `5ber` 等实体写卡器，且受限于中国大陆行货 eSIM 监管与运营商白名单规则——**切勿轻信任何违规“绕过地理围栏”偏方**，稳妥省心的方案是用一台无锁实体卡槽备用机插 G2（`¥218`）或 G0+`£10` 套装（`¥248`）收码（详见 [国行 iPhone Air 海外卡指南](https://getgiffgaff.com/guides/iphone-air-china-esim-overseas-sim-guide/) · [eSIM 写卡器边界](https://getgiffgaff.com/guides/esim-writer-choice/)）。
- **不建议国内长期保号用户盲目转 eSIM**：一旦手机重置、刷机或误删 eSIM 配置，在国内非原生兼容环境下补发门槛高；实体卡拔插换机更稳妥（[eSIM 换机与误删恢复](https://getgiffgaff.com/guides/giffgaff-esim-switch-phone-deleted-recovery-2026/)）。
- **欧盟漫游 5GB 公平使用上限**：持有效英国月度 Plan 在欧盟及指定地区漫游，单周期最高享 **5GB** 欧盟漫游流量上限，超出部分或瑞士等非欧盟边境地区按官方费率另行计费（[欧盟漫游资费说明](https://getgiffgaff.com/guides/giffgaff-eu-roaming-charges/) · [瑞士边境防爆表指南 (EN)](https://getgiffgaff.com/en/guides/giffgaff-eu-roaming-switzerland-border-charges/)）。

---

## 八、防坑与合规边界（四条服务与隐私红线）

1. **不承诺无条件接码或第三方平台必过**：任何实体手机卡均无法绕过目标平台对 IP 节点、设备环境、账单地址与账户行为的独立风控，绝不承诺收到所有平台验证码或必过审核。
2. **不提供虚拟接码平台与违规资料**：绝不运营共享接码平台、代接码池或黑灰产成品号，绝不教唆伪造美国 E911 地址、虚假账单证明或违规破解终端限制。
3. **绝不索要账号密码与验证码**：`getgiffgaff.com` 从不登录客户运营商后台，**绝不索要** giffgaff 密码、短信 OTP 验证码、PAC 码、未使用的完整 16 位充值券码、银行卡号或身份证件照片。
4. **独立第三方非官方声明**：本仓库及 [getgiffgaff.com](https://getgiffgaff.com/) 为独立第三方知识库、工具与实体卡零售支持站，与英国 giffgaff Ltd. 及任何电信运营商无官方关联。

---

## 九、资源附录：12 款纯前端免登录工具、2026–2027 场景速查与透明参考目录指引

### 9.1 12 个免费免登录浏览器工具（纯前端计算，零账号隐私上传）

所有工具均在浏览器本地运行，无需注册登录，不上传手机号、ICCID 或 EID：

👉 **汇总入口**：[中文工具中心 (`/tools/`)](https://getgiffgaff.com/tools/?utm_source=dist_github) · [English Tools Hub (`/en/tools/`)](https://getgiffgaff.com/en/tools/?utm_source=dist_github)

| # | 工具名称 | 核心用途 | Canonical 真实直达入口 |
| :---: | :--- | :--- | :--- |
| 1 | **国行手机与海外 SIM / eSIM 兼容性检测** | 覆盖 9 类手机版本（国行/港版/美版/全球版 iPhone 与安卓）× 6 类海外卡、原生 eSIM 与实体写卡器边界 | [打开兼容检测](https://getgiffgaff.com/tools/china-phone-sim-compatibility/?utm_source=dist_github) |
| 2 | **30 秒智能海外保号 SIM 选卡器** | 按目的地、接码/开户场景、手机卡槽硬件、激活偏好与预算筛选英国 4 款 + 港美 6 款精选方案 | [开始 30 秒选卡](https://getgiffgaff.com/tools/sim-selector/?utm_source=dist_github) |
| 3 | **giffgaff eSIM 与机型区域兼容性检测** | 精确核查主流手机型号与销售地区（含**国行 iPhone Air 纯 eSIM 无卡槽限制**与美版无卡槽 iPhone） | [检测设备兼容性](https://getgiffgaff.com/tools/esim-compatibility/?utm_source=dist_github) |
| 4 | **英国邮编 BS 7666 格式校验与激活辅助** | 本地校验激活填表所需的英国 Postcode 语法（如 `SW1A 1AA`）与合规地址填写说明 | [校验英国邮编](https://getgiffgaff.com/tools/uk-postcode/?utm_source=dist_github) |
| 5 | **giffgaff G0 / G2 现金总成本计算器** | 单路径对比 G2 成品卡（`¥218`）、G0+`£10` 套装（`¥248`）与 G0 白卡（`¥89`）的人民币总支出与英镑余额 | [对比总成本](https://getgiffgaff.com/tools/g0-g2-total-cost/?utm_source=dist_github) |
| 6 | **中国大陆漫游 PAYG 费用试算器** | 按官方费率（发短信 `30p`/条、流量 `20p`/MB、通话 `£1`/分钟、收短信免费）对比按量计费与旅行数据包 | [试算漫游费用](https://getgiffgaff.com/tools/china-roaming-cost/?utm_source=dist_github) |
| 7 | **英国 O2 网络覆盖与中国漫游信号排查** | 检查英国 O2 宿主网络覆盖路由，生成 iOS/安卓中国移动、中国联通手动选网与防偷跑清单 | [排查漫游信号](https://getgiffgaff.com/tools/network-coverage-checker/?utm_source=dist_github) |
| 8 | **giffgaff 2026 停机风险与备选卡诊断** | 区分 6 个自然月休眠与 Term 2.9 长期海外漫游停机风险，给出 30 天 PAC 转网、90 天退款与备用卡建议 | [打开诊断工具](https://getgiffgaff.com/tools/disconnection-risk-check/?utm_source=dist_github) |
| 9 | **第 5 个月 `.ics` 保号日历提醒生成器** | 核验有效计费动作并生成第 5 个自然月提前提醒 `.ics` 日历文件，兼容 Apple / Google / Outlook | [生成 `.ics` 日历](https://getgiffgaff.com/tools/keep-number-reminder/?utm_source=dist_github) |
| 10 | **giffgaff 官方 APN 配置生成与手动选网助手** | 本地生成官方 Internet APN 参数（`giffgaff.com` / `gg` / `p` / MCC `234` / MNC `10`）与分系统手动选网步骤 | [生成 APN 配置](https://getgiffgaff.com/tools/apn-config-generator/?utm_source=dist_github) |
| 11 | **英国 `+44` 号码格式化与官方短码速查** | 本地一键转换 `07xxx`、`+44 7xxx` 与 E.164 标准格式，汇总 `*100#`、`43430`、`43431`、`1626`、`65075` 官方短码 | [格式化 `+44` 号码](https://getgiffgaff.com/tools/uk-number-formatter/?utm_source=dist_github) |
| 12 | **离线 ICCID 与 32 位 EID 解码校验器** | 纯本地 Luhn 校验 18–20 位 ICCID 并识别英/港/美运营商号段，GSMA SGP.22 Mod-97 校验 32 位 eSIM EID | [离线校验 ICCID/EID](https://getgiffgaff.com/tools/iccid-eid-decoder/?utm_source=dist_github) |

### 9.2 2026–2027 真实实体卡应用场景速查表

| 应用场景 | 英国 `+44` 实体卡核心价值 | 关键设置与客观风控边界 | 实操专题指南 |
| :--- | :--- | :--- | :--- |
| **AI 与开发者工具验证**<br>*(Codex / ChatGPT、Claude / Claude Code、Gemini / AI Studio、Grok Bot / X、Meta Muse、Cursor、GitHub)* | 英国 Virgin Media O2 宿主网络下的真实移动号段（非 VoIP），有效规避 Google Voice、TextNow 及公开接码池在风控网关遭遇的虚拟号段拦截。 | **不承诺无条件过审**：目标平台会同时校验网络环境（IP）、设备指纹与账单区域；注册成功后**首日必须开启 TOTP 验证器或 Passkey**，降低后续重复收短信依赖。 | [2027 五大 AI 平台 2FA 矩阵](https://getgiffgaff.com/guides/ai-account-2fa-uk-sim-matrix-2027/) · [Codex 循环验证修复](https://getgiffgaff.com/guides/codex-add-phone-verification-loop-fix/) · [Claude 手机验证](https://getgiffgaff.com/guides/claude-phone-verification/) · [Grok / Muse 验证](https://getgiffgaff.com/guides/grok-bot-x-meta-muse-phone-verification-2027/) |
| **跨境金融、收款与数字银行**<br>*(Wise、Stripe、PayPal、Airwallex、iFast 奕丰环球银行、N26、AlipayHK / WeChat Pay HK)* | 独立控号、不与他人共享收信池；`£0` 月租 Pay As You Go 模式下国内免费收短信，每半年发 1 条 `30p` 短信即可低成本维持长期号码归属。 | 填写国际手机号时**去掉 `07` 开头的第一位 `0`**（写作 `+44 7xxxxxxxxx`）；金融与主资金账户务必绑定 App 动态口令并配置第二张备用海外卡，避免单卡漫游策略变动导致锁号。 | [Wise / PayPal / Stripe 指南](https://getgiffgaff.com/guides/giffgaff-wise-paypal-uk-stripe/) · [Airwallex / Mercury / Revolut](https://getgiffgaff.com/guides/cross-border-business-airwallex-mercury-revolut-sim/) · [香港钱包开通](https://getgiffgaff.com/blog/giffgaff-hong-kong-wallets/) |
| **英国留学行前准备**<br>*(院校系统登记、签证住宿联系、希思罗落地联网)* | 出发前在国内提前拿到真实 `+44` 号码完成学校、银行预约与接机登记；飞抵英国后原号无缝切换为英国本地月度流量套餐（Plan）。 | 在国内待发期间只选 `Pay As You Go`（0 月租保留 Credit），不要提前购买仅限英国/欧盟使用的月度 Plan；起飞当日或落地英国后再买套餐。 | [英国留学行前已激活卡指南](https://getgiffgaff.com/guides/uk-study-pre-departure-giffgaff-activated-sim/) · [希思罗落地激活上网](https://getgiffgaff.com/guides/uk-sim-at-heathrow/) · [伦敦/曼城学生选卡](https://getgiffgaff.com/guides/8-uk-sim-choice/) |
| **国行 iPhone / 安卓防扣费设置**<br>*(含国行 iPhone Air 纯 eSIM 边界)* | 国行无锁双卡手机插实体卡即可直连中国移动/联通漫游收免费验证码，无需复杂配网。 | 插卡立刻封堵 **3 大隐形扣费漏斗**：① 关闭该卡数据漫游及双卡“允许切换蜂窝数据”（防 `20p/MB`）；② iPhone 信息与 FaceTime 取消勾选 `+44`（防静默发 `30p` 英国激活短信）；③ 找官方 Agent 关境外语音信箱（防漏接来电扣 `£1/分钟`）。**国行 iPhone Air 无实体卡槽且受大陆 eSIM 政策约束，无法插海外实体卡或写卡器，严禁尝试违规绕过地理围栏，建议搭配一台无锁实体卡槽备用机。** | [激活后必做 4 件事](https://getgiffgaff.com/blog/giffgaff-after-activation/) · [iMessage 扣 30p 修复](https://getgiffgaff.com/guides/uk-number-imessage-activation-deduction-fix/) · [国行 iPhone Air 选卡方案](https://getgiffgaff.com/guides/iphone-air-china-esim-overseas-sim-guide/) |

### 9.3 透明成本拆解与英国 4 款 + 港美 6 款精选指引

为避免双仓重复维护宽幅价目表：本站统一维护 **英国 4 款 + 港美 6 款精选目录**，所有独立第三方人民币零售参考价（如 G2 预激活成品卡 `¥218`、G0 白卡+`£10` 官方券组合 `¥248`、G0 空白卡 `¥89`、`£10` 16 位电子充值券 `¥159` 零运费、美国 ENC 实体卡 `¥149`，实体卡国内快递费另计）均与运营商英镑/美元官方资费严格分离——完整逐项成本对比表请直接查阅姊妹仓库 **[`giffgaff-china-activation-guide` 中文手册附录](https://github.com/siuserxiaowei/giffgaff-china-activation-guide/blob/main/README.zh.md)**、**[中文商城参考目录 (`/shop/`)](https://getgiffgaff.com/shop/?utm_source=dist_github)** 或 **[G0 / G2 现金总成本计算器](https://getgiffgaff.com/tools/g0-g2-total-cost/?utm_source=dist_github)**。

### 9.4 公开核验数据集（姊妹仓 `datasets/`）

5 份独立调研数据集（42 地区 iPhone eSIM 规格、英国 7 大运营商套餐、giffgaff 五国漫游费率、英国银行短信/App 验证排障、4 张热门保号卡 360 天成本模型）统一托管在姊妹仓库：👉 **[`siuserxiaowei/giffgaff-china-activation-guide/tree/main/datasets`](https://github.com/siuserxiaowei/giffgaff-china-activation-guide/tree/main/datasets)**。

## 开源许可

本仓库文档采用 [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) 协议开源（[官方条款](https://creativecommons.org/licenses/by/4.0/legalcode)）。
