# 运动世界校园 · GKD 规则

> 本仓库**只发布一份规则**：针对 `com.zjwh.android_wh_physicalfitness`
> **7.3.93（versionCode 407）** 的 GKD 本地订阅「应用规则」。
> 不含 APK、不含修改版客户端、不含启动守卫工具、不含分析数据集。

## 文件

| 文件 | 用途 |
|---|---|
| `com.zjwh.android_wh_physicalfitness.json5` | 本地「应用规则」本体，JSON5，整段复制粘贴 |
| `subscription.json5` | 远程订阅文件，内容同上，供 GKD 通过 URL 直接导入 |
| `README.md` / `LICENSE` / `NOTICE.md` / `.gitignore` | 仓库必要文件 |

> **两个文件二选一**：要么加远程订阅，要么本地粘贴应用规则，**不要同时启用**，
> 否则同一个广告会被两组相同规则重复点击。

## 导入

### 方式 A（推荐）：远程订阅，不用复制文本

```
GKD → 订阅 → + → 粘贴 URL → 确认导入
```

```
https://raw.githubusercontent.com/Hancard/SportsCampus-GKD-Rules/main/subscription.json5
```

GitHub 网页入口（**不是独立备用**）：

```
https://github.com/Hancard/SportsCampus-GKD-Rules/raw/main/subscription.json5
```

> 这个路径最终会 **302 到 `raw.githubusercontent.com`**，只是入口域名不同，
> 并不能绕开 raw 域名不通的问题。2026-11-12 本机实测：该 `github.com` 链接
> 连续 3 次代理返回 `CONNECT tunnel failed, response 502`（`http=000`），
> 而 `raw.githubusercontent.com` 稳定 `200`。当时 `version 8/9` 能同步只是
> 因为两者本来就是同一份文件。**若 raw 确实打不开，请改用方式 B 本地粘贴**，
> 或使用下方实测可用的 xget 备用链接；**不要用 jsDelivr 节点救急**——
> 它在每次发版后会重新滞后数小时到一天（证据见下方「不推荐」段落）。

> ⚠️ **不要把 GitHub 网页地址复制到订阅框**：仓库主页
> `github.com/Hancard/SportsCampus-GKD-Rules` 与文件页
> `github.com/Hancard/SportsCampus-GKD-Rules/blob/main/subscription.json5`
> 返回的都是网页 HTML（2026-11-18 本机实测 `200 / text/html / 312137 B`，
> 首字符 `<!DOCTYPE html>`），GKD 拿去解析必然报
> **`Expected a JSON5 value at index 0`**，与规则文件本身无关。
> **不要复制**浏览器地址栏里带 `/blob/` 的地址；导入前先把链接贴到手机浏览器
> 地址栏自检：正确结果是一整页纯文本、开头 `// ===` 注释、紧接着 `{`，
> 看到 GitHub 页面、登录页或 404 就是链接填错了。
> 填写位置是「订阅 → + → **远程订阅链接**」；若在「本地订阅 → 应用规则」框里
> 粘一条 URL，同样会报 `index 0`。链接要一口气复制到 `.json5` 结尾，
> 前后别带空格、换行或中文（从聊天窗口复制最容易多带字符）。

> **用哪个链接导入，后续就一直用哪个链接自动更新**（`version 6` 起）。此前订阅文件里
> 硬编码了 `updateUrl` 指向 raw，导致用备用链接导入的用户在 GKD 自动检查更新时被
> 强制覆盖成 raw（在国内部分网络下可能不通），表现是「仓库明明更新了，广告照旧」。官方
> [RawSubscription](https://gkd.li/api/interfaces/RawSubscription) 明确：`updateUrl`
> 缺失时「使用添加订阅时填写的链接」，故已移除该字段。**若你此前是用
> `*.jsdelivr.net` 任何节点导入的，建议删掉该订阅、改用上面的
> `raw.githubusercontent.com` 链接重新导入**：
> 缓存节点每次发版后都会重新滞后数小时到一天（见「第四轮之三」三时点实测），
> 滞后期间 GKD 一直拿到旧规则。

> ⚠️ **不推荐用任何 `*.jsdelivr.net` 节点导入订阅**（`cdn.jsdelivr.net` /
> `fastly.jsdelivr.net` / `gcore.jsdelivr.net` 都一样）：它们对 `@main` 有不可控的
> 长缓存，`cdn.jsdelivr.net` 曾长期停在 **`version 1`**；`version 8` 发布后
> `fastly` / `gcore` 滞后约 18 小时才追上，而 `version 9` 一推上去又立刻停在
> `version 8`（三时点实测见「第四轮之三」）。滞后期间拿到的旧规则缺第四轮时序
> 修复与京东 smile 关闭按钮，表现正是「仓库明明更新了、几秒后的弹窗广告照旧」。
> `raw.gitmirror.com` 则 TLS 握手失败，同样不可用。
> 2026-11-13 第九轮再次实测：`version 11` 推送后 `raw` 已返回 12722 字节的 v11，
> 而 `cdn` / `fastly` / `gcore` **三个节点仍全部停在 `version 10`**（10356 字节）。
> **导入后请在 GKD 订阅页核对版本号是否为 `version: 13`**；不是就换上面的
> `raw.githubusercontent.com` 链接重新导入（`github.com` 入口只是同一文件的 302 跳板，
> 不能作为另一条独立线路）。

国内直连备用（2026-11-19 实测）：

```
https://xget.xi-xu.me/gh/Hancard/SportsCampus-GKD-Rules/raw/main/subscription.json5
```

> 当 `raw.githubusercontent.com` 在当前网络下超时或 TLS 握手失败时，可用上面这条
> 备用链接导入。本机实测 `200 / text/plain / 12457 B`，内容里的 `version: 13`，
> 与仓库 `subscription.json5` 逐字节一致；同轮 `cdn` / `fastly` / `gcore` 三个
> jsDelivr 节点也返回 12457 B / `version 13`，但**每次发版后仍会重新滞后**，
> 因此依旧不作为导入源。`raw.gitmirror.com` 实测 TLS 握手失败，不可用。
> 注意订阅没有 `updateUrl`，**用哪条链接导入，GKD 以后就一直用哪条检查更新**；
> 等 raw 恢复通畅后，建议删掉订阅、换回主链接重新导入。

导入后 GKD 会显示订阅名「运动世界校园 7.3.93 补充规则」与 **4 个规则组（100/101/102/103）**。
后续更新规则无需重新粘贴，GKD 会按 `version` 自动拉取（当前 `version: 13`）。
若之前已导入过本订阅，在订阅页手动刷新一次即可拿到最新规则。

### 方式 B：本地粘贴应用规则

```
GKD → 订阅 → 本地订阅 → 应用规则 → + → 粘贴整段 JSON5 → 保存
```

建议从 <https://raw.githubusercontent.com/Hancard/SportsCampus-GKD-Rules/main/com.zjwh.android_wh_physicalfitness.json5>
全选复制，不要用聊天窗口或历史消息里的旧文本。**粘贴前必须能看到文件最后的
`// === END OF FILE ===` 哨兵行**；看不到就说明复制被截断，GKD 会报
`Unclosed array` / `Unclosed object`。

**只给 GKD 无障碍权限**，绝不要给运动世界校园（该 App 自带无障碍服务、设备管理器与
针对 vivo 的权限引导页）。vivo / OriginOS 上把 GKD 加入电池白名单、允许后台高耗电、
允许自启动与关联启动、锁住多任务卡片，否则无障碍会被系统反复回收。

## 与上游订阅的关系

本规则是**补充**：组 100 按文本匹配开屏「跳过」，组 101 按 78 个已核实的 `vid`
在**任意 Activity**（业务页黑名单除外）匹配关闭按钮，组 103 按 contentDescription
与短文案在**同一业务黑名单范围内**兜底，组 102 在都读不到节点时按返回键。
四个组都不再使用 `activityIds` 白名单。组 100 与组 101 是
**职责互补而非节点互斥**：若某个跳过按钮同时带 `text*="跳过"` 与组 101 的 skip 类
`vid`，两组可能各点一次（见「真机排障」）。主规则仍建议用持续维护的
[`Lin-arm/GKD_subscription`](https://github.com/Lin-arm/GKD_subscription)。
2026-12-06 实测可用的订阅地址（三条**逐条单独请求**，不是只测第一条）：

```
https://raw.githubusercontent.com/Lin-arm/GKD_subscription/main/dist/gkd.json5
https://xget.xi-xu.me/gh/Lin-arm/GKD_subscription/raw/main/dist/gkd.json5
https://gkd-subscription-667.pages.dev/gkd.json5
```

> 实测（2027-01-02 10:1x）：`gkd-subscription-667.pages.dev` / `raw.githubusercontent.com` 均 `200`、同为 **1457772 B**（当前 **`v674`**），
> sha256 一致（`53e13ac8…`）；`cdn.jsdelivr.net` 本轮已追平，同为 **1457772 B**，与官方 **差 0 B（已追平）**。
> `xget.xi-xu.me` 本轮采样为 `000`（超时），属线路噪声，只记 `WARN`，下轮复测。
> 追平 / 滞后都只是「这一刻缓存的状态」，不代表以后一直一样（见下方时点记录）。
> **「当日快照」会过期，缓存状态也会在一天内翻转**，下面的数字只代表标注的那个时刻。
> 旧短链 `gkd667.vv.ax` 已返回 **`403 / 17 B`**，不能再用于导入。
> `raw.githubusercontent.com` 与 `pages.dev` 在本机代理下间歇 **TLS 握手失败（`000`）**，
> 属线路抖动不是链接失效，换网络或隔几分钟重试即可；每日审计对这种瞬时不可用
> 只记 `WARN`、不计缺陷。
> `xget.xi-xu.me` 是公共反代，短时间内连续请求会返回 **`429`**（限流，不是链接失效），
> 隔几分钟重试即可；每日审计遇到 `429` 只记 `WARN`、不计缺陷。
> `cdn.jsdelivr.net/gh/Lin-arm/GKD_subscription@main/dist/gkd.json5` 的滞后**不可预测、
> 也不是一次到位**：11-26 与官方同长 → 11-28 少 1987 B → 11-30 上午追平、同日上游
> 再升版后又落后 471 B → 12-01 / 12-02 / 12-03 追平 → 12-04 官方再升一版后又落后
> 2366 B → 12-05 再次追平（同一版本上一天内两个方向都出现过）→ 12-06 官方又升版后
> 落后 913 B → 12-07 又追平（差 0 B）→ 12-08 仍是差 0 B → 12-09 上游升版后
> 缓存立刻跟上、还是差 0 B → 12-11 上游再升一版，缓存同步跟上、仍差 0 B
> → 12-12 上游升版，缓存没跟上、落后 1267 B → 12-13 上游再升一版，
> 缓存只到上一版、落后 67 B → 12-14 缓存追平（同版、差 0 B）
> → 12-15 上游连升两版，缓存只到上一版、落后 3009 B → 12-16 上游再升一版，
> 缓存追平（同版、差 0 B）→ 12-17 上游再连升两版、缓存只到上一版，落后 376 B
> → 12-18 上游再升一版、缓存仍只到上一版，落后 1451 B
> → 01-01 上游升到 v674，缓存当日仍只到上一版、落后 12358 B → 01-02 缓存追平（同版、差 0 B；12-10、12-19~12-29、12-31 未实测）。
> **同一版本上「滞后 / 追平」反复翻转**，
> 所以始终不要拿它核对版本（历史记录见下文「备用订阅链接的
> 三时点实测」）。
> 上游禁止在国内平台再分发，本仓库只给链接、不复制其内容。
>
> ⚠️ **上面的版本号与字节数只是标注日期的当日快照**：上游订阅持续更新，本仓库
> 不会实时跟进，数字随时会变（实测上游曾在 24 小时内连升版本、官方文件同时增大
> 近千字节）。GKD 订阅页显示的版本与本文不同属正常，
> **以订阅页显示的为准**；想自己核实，用手机浏览器打开上面任一链接，看纯文本
> 开头的 `version` 字段即可。每日自动审计会实测上游版本与字节数，发现漂移才更新
> 本文，因此「本文写的版本、订阅页已是更新版本」并不代表导入失败。

> 不要使用已归档停更的 `gkd-kit/subscription`：其中的 Activity 名属于重构前的旧结构
> （`activity.SplashActivity` / `ui.AdActivity`），在 7.3.93 上会全部失配。

导入订阅后，**必须关闭以下 3 组「便利类」规则**（它们会动到定位与运动模式，
关闭后不影响任何广告跳过）。按名称识别，`组号 + 组名` 这一对对应 2027-01-02 实测的
**v674** 版订阅（上游持续更新，**版本号会变**、组号也会变，
**以 GKD 订阅页显示的为准**，
不要只记数字）。每日审计会核对这两列：**组名对、组号错也会报警**——上游重排 key 后，
照旧组号去订阅里找，找到的是另一组：

| 规则组 | 必须关闭的原因 |
|---|---|
| `13 权限提示-不开启可选权限` | 会点「暂不开启，继续跑步」；若缺的是定位权限，轨迹失效 |
| `14 权限提示-定位权限` | 会在「定位服务未开启」弹窗上点「取消」 |
| `15 功能类-运动页面自动切换至校园跑` | 自动切换运动模式，成绩按模式校验 |

如果上游订阅已经能跳掉全部广告，**不要导入本仓库规则**，避免两个规则源重复点击。

## 其它 App 的广告（支付宝等）

本订阅的 `subscription.json5` 里 `apps` **只有**
`com.zjwh.android_wh_physicalfitness` 一个应用。GKD 的应用规则按包名隔离，
所以它对支付宝（`com.eg.android.AlipayGphone`）或其它任何 App 的广告
**完全不会生效 —— 这是设计使然，不是规则失效，也不是 bug**。

静态复核（7.3.93 APK，2026-11-13）：dex 中 `alipay` 命中 532 处，全部属于
支付宝支付 / 授权 SDK 与实名核验链路；manifest 里 6 个
`com.alipay.sdk.app.*` 是 `H5PayActivity` / `H5AuthActivity` /
`PayResultActivity` 等付款授权页；中文文案是「跑步开始前支付宝认证查询超时」
「支付宝人脸比对」「跳转支付宝信用分核验」「是否完成了支付宝人脸校验？」。
**没有支付宝广告 SDK，「支付宝红包」dex 命中 0 次**。因此往本订阅里加
支付宝广告规则既没有静态依据，还可能误伤防作弊实名核验（成绩上传前置条件）——
本仓库不会这么做。

**要拦支付宝 App 自己的广告，导入上面「与上游订阅的关系」里的上游订阅即可。**

> ⚠️ **导入后必须手动开启分类**：2027-01-02 实测 `v674` 的 **11 个分类**里
> 只有「开屏广告」默认 `enable:true`，其余 10 类（全屏广告 / 局部广告 /
> 分段广告 / 权限提示 / 功能类等）**默认关闭**。不开的话弹窗、卡片、
> 横幅广告照常出现——这是「订阅装好了却没效果」最常见的原因。
> 按需手动开启即可，别一口气全开：规则量大时会拖慢触发并增加耗电。

2027-01-02 实测其 `v674` 版含支付宝 **27 个规则组**（组数**会变**：上游会删掉失效
组，不要把这个数字当常量；每日审计会与当日实测对账）。同一版本下
本包（运动世界校园）共 **7 个组**，上表 3 个必关组都在其中；**组名若被上游改掉**，
每日审计会先报警，不需要等有人照着表格点空。支付宝那 27 组例如：

| 组 | 作用 |
|---|---|
| `13 全屏广告-弹窗广告` | 支付宝弹窗广告主力组（推荐广告标准层） |
| `24 开屏广告-小程序开屏广告` | 小程序开屏 |
| `14 全屏广告-支付后的推荐弹窗` | 支付完成后的推荐弹窗 |
| `21 局部广告-卡片广告` / `19 分段广告-服务消息页面卡片广告` | 信息流卡片 |
| `26 局部广告-直播悬浮窗` / `33 局部广告-底部横幅广告` | 悬浮与横幅 |

这些组带 `snapshotUrls` / `exampleUrls` 真机快照，且**都没有 `enable:false`、
也不引用订阅分类**，导入后默认启用（订阅里另几处
`{id:'com.eg.android.AlipayGphone',enable:false}` 只是把它排除出
「更新提示 / 青少年模式」等*全局组*，不影响应用自身的广告规则）。

> ⚠️ 但**支付宝 App 的启动开屏没有全局兜底**：2026-11-23 实测支付宝被写进
> 3 个全局组（含「**开屏广告-全局**」）的**排除**名单；支付宝自己 27 组里
> 唯一带「开屏」的是 `24 开屏广告-小程序开屏广告`，管的是小程序而不是 App 冷启动。
> 因此启动开屏仍可能漏拦，这不是本仓库规则能解决的——需要把弹窗仍在屏幕上时的
> GKD 快照与触发记录里的 `activityId` 反馈给**上游作者**。

> ⚠️ **别关错 `key 13`**：本 README 要求关闭的 `13 权限提示-不开启可选权限`
> 是**运动世界校园**这个 app 下的组；支付宝 app 下的 `13 全屏广告-弹窗广告`
> 恰恰是拦支付宝弹窗广告的主力组。GKD 里规则组按应用分开显示，
> **按组名称识别，不要只按数字关**。

若已导入上游订阅仍拦不住：先确认 GKD 里「支付宝」应用没有被整体关闭、
`13 全屏广告-弹窗广告` 处于开启状态；再看「触发记录」有无命中，
没有就按下方「真机排障 → 抓快照」提供 `activityId` 与脱敏快照。

## 规则组

| key | 行为 | 约束 |
|---|---|---|
| 100 | 开屏 / 首页弹窗「跳过」文本兜底 | `matchTime 60000`、`actionMaximum 4`、`resetMatch: match`、`actionCd 1500`；`excludeActivityIds` 41 项覆盖本包 136/140 个业务 Activity，只留 4 个广告宿主；`fastQuery`、`matchRoot`、`forcedTime 30000`；**第十一轮**把 `resetMatch` 由 `activity` 改为 `match`，浮层轮播休眠后可在同一宿主 Activity 内被唤醒 |
| 101 | 全屏 / 插屏广告关闭按钮（`vid` 精确） | **无 `activityIds` 白名单**：改用与组 100 相同的 41 项业务黑名单，任意宿主上的广告浮层都生效；`fastQuery: true`、`matchRoot: true`、`forcedTime 30000`、`actionCd 1500`；**单条 rule** 用 `\|\|` 连接 78 个已核实的 `vid`，不设 `matchTime` 窗口 |
| 102 | 广告标签 / 京东互动引导语返回键兜底 | **默认启用**；同样改为黑名单（41 项业务页 + 启动入口 `SplashActivity`），不再受白名单限制；第十轮删掉 `text*="立即领取"` / `text*="滑动查看详情"`（业务活动文案，会误按返回键）并给 `text*="广告"` 加 `text.length<=12`；**第十一轮**给 `desc*="广告"` 补 `desc.length<=12`（挡住激励视频 / 会员页长文案）、`resetMatch` 改 `match`；`matchTime 60000`、`actionMaximum 6`、`actionCd 2500` 限流；`matchRoot`、`forcedTime 30000` |
| 103 | 关闭文案兜底（全 Activity，业务黑名单） | 从组 101 拆出 `desc*="关闭"&&desc.length<=12`（第十一轮补长度上限）、`text*="关闭"&&text.length<=8` 与 5 种叉号变体；**第十轮删掉 34 项容器白名单**，改用与组 100 相同的 41 项业务黑名单（可达 194/330 个组件，原白名单只有 124/330、自有页仅 4/140）；误点风险由业务黑名单 + `actionCd 1500` + `[visibleToUser=true]` 约束；`matchRoot`、`forcedTime 30000`，不设窗口 |

组 100 与组 101 是**按文本 / 按资源 ID 互补**，不是同一条规则写两遍；
但二者没有做节点级互斥，详见「已知限制」。四个组统一改用业务黑名单后仍在
`excludeActivityIds` 内挡住激励视频 / 奖励页与 `mvi.run` / `mvi.sport` /
`RunPlanActivity`，**不会作用于跑步页**；无硬编码屏幕坐标、无跨应用全局规则。
组 102 额外排除启动入口 `SplashActivity`（在那里按返回键会直接退出 App），且其动作是
`back` 而非点击，命中广告素材文案也不会打开落地页。组 101 与组 103
可能对同一节点各命中一次；若实测出现连点，在 GKD 界面单独关掉组 103。若发现首页被
误退出，单独关掉组 102 即可。

### 京东 JAD 互动插屏（2026-11-09 两轮真机截图反馈修复）

截图里的广告由多层组成：白色「京东 JD / 电脑 11.11 高潮期来袭」Dialog、60 元 PLUS 专享券
卡片与「领券购买」、一个大的黑色圆形白 X、右下角「广告」标签与小 X、底部「上滑或点击按钮
查看详情」手势引导。对应 APK 内的 `assets/jad_slideup.json`。

**第一轮**（`version 2`）修了两处：关闭按钮 `vid` 没覆盖（`jad_interstitial_close` /
`jd_lijin_close`），以及京东 / 天目 / AdGain 的透明与插屏容器不在 `activityIds` 白名单。
**当时的** 9 个 `vid` 全部用脚本核实为本包 `resources.arsc` 中 **type=id 的真实资源名**
（4865 个 id 里逐个查得）；`jad_interstitial_close_view` / `jad_back_close` 只是 layout
名而非 id，写进 `vid` 会永不触发，故未采用。9 个的规模本身在第三轮之二被证明远远不够，
当时增到 39 个，第八轮再增至 78 个（当前值，见「规则组」表）。

**第二轮**（`version 3`）复核了模板与官方 schema，又发现两个确凿缺陷：

1. **`[clickable=true]` 是错误约束（本轮主因）**。GKD 官方 `RawRuleProps` 写明：
   `action` 默认值 `"click"` 会**自动判断** —— 节点 clickable 用 `clickNode`，否则降级
   `clickCenter`；`clickNode` 未被应用接收时也会回落 `clickCenter`。京东这类自定义关闭
   View 常把点击交给父容器或 `onTouch`，`isClickable()` 返回 false，加上这个条件会把它们
   整批筛掉。已改为 `[visibleToUser=true]`，只排除不可见节点。同时补一条
   `[desc*="关闭"]` 兜底，覆盖没有 `vid`、只有 contentDescription 的关闭按钮。
2. **返回键兜底被默认禁用，等于没有兜底**。组 102 原本 `enable: false`，当关闭按钮
   读不到节点时三层规则全部落空。当时改为默认启用，并一度用 `matchTime 8000` /
   `actionMaximum 2` / `resetMatch: app` 限流（`actionCd` 当时误设为 `8000`，
   见第三轮修复）；这些时序参数已在第四轮全部替换，当前值见「规则组」表。

另外核实：`assets/jad_slideup.json` 是 **Lottie 动画**（`v: 5.6.10`、`nm: 向上划动`），
只负责画手势引导，内部**没有任何 close 字段**——说明关闭按钮是 SDK 的原生 View，
用 `vid` 匹配的方向本身没错，问题出在 `clickable` 条件。

> 仍是**静态推断**：截图看不到节点树，无法确认 X 按钮的 `vid` / `desc` 及承载
> `activityId`。若升级到当前版本后该广告仍未跳过，请抓 GKD 快照
> （`i.gkd.li/i/...`，先脱敏）并附上触发记录里的 `activityId`，按真实节点收窄选择器。

### 第三轮之一：官方 API 语义复核与参数自相矛盾（2026-11-10，`version 4`）

逐条对照 [GKD 官方 API](https://gkd.li/api/interfaces/RawCommonProps) 与
[查询优化](https://gkd.li/guide/optimize) 后，修掉三个脚本此前查不出的缺陷：

1. **组 102 的 `actionMaximum: 2` 是死配置**。此前 `actionCd` 与 `matchTime` 都取
   `8000`，且 `resetMatch: 'app'`。官方定义 `matchTime` 是「规则参与查询屏幕节点时，
   等待一段时间后休眠此规则」，`actionCd` 是「执行 action 最小间隔」——第一次返回键
   后规则进入 8 秒冷却，而 8 秒匹配窗口同时耗尽，第二次永远不可能执行。注释与文档
   声称「每次进入 App 最多按 2 次」与实现不符。当时把 `actionCd` 降为 `2500`，
   让两次返回键在 8 秒窗口内真正可达；第四轮又把窗口放宽到 20000。
2. **组 101 两条 rule 会重复点击同一个关闭按钮**。原来按 `vid` 与按
   `desc*="关闭"` 拆成 key 0 / key 1，一个按钮若同时有 `vid` 和 `desc`，两条 rule
   各点一次，第二下可能落在广告素材上打开落地页。现合并为一条 rule 用 `||` 连接。
3. **当时组 101 的 `fastQuery: true` 是无效配置**（第二轮状态，已过时）。官方规定
   快速查询只接受 `id` / `vid` / `text` 系列作为 `||` 分支，`desc*="关闭"` 不符合；
   「只要有一个分支不符合，整个 `||` 表达式就必须停用全局快速查询」。所以当时合并
   后的选择器不写 `fastQuery`，走全树遍历，正确性优先。**注意**：第九轮
   （`version 11`）已把 `desc` 分支拆到组 103，组 101 只剩 78 个纯 `vid` 并启用了
   `fastQuery: true`；当前配置**不是**全树遍历，见「规则组」表。

同时核实：`RawAppGroup` 确实继承 `RawAppRuleProps`，所以 `activityIds` /
`excludeActivityIds` 写在**组级**是合法的；`desc`、`visibleToUser`、`text.length`
都是官方 [节点属性](https://gkd.li/guide/node) 中的真实字段，选择器语法无误。

### 第三轮之二：反查发现真正的漏拦主因（2026-11-10，`version 5`）

把 `resources.arsc` 的 **4865 个 `type=id` 资源名**和 manifest 的 **330 个
activity** 全量反查一遍后，发现之前的规则有两个覆盖型缺陷——这才是「规则看着对、
广告照样弹」的主要原因，前面几轮只修了语法和参数：

1. **关闭按钮 `vid` 只写了 9 个，但本包实际打包了 7 套广告 SDK**。反查到 207 个
   含 `close` / `skip` / `dismiss` 的资源名，其中大量是各 SDK 的**主**关闭按钮：
   天目 `tianmu_iv_close` / `tianmu_tv_close`、快手 `ksad_close_btn` /
   `ksad_interstitial_auto_close`、京东 `jad_banner_close` / `jad_feed_close`、
   AdGain `adgain_interstitial_close_text`、MIMO `mimo_interstitial_close_img`、
   HiAd `hiad_banner_close_button` 等。原白名单里只有 `tianmu_suspend_iv_close`
   （悬浮广告专用）和 `ksad_interstitial_close_outer`，主插屏的关闭按钮全部落空。
   当时补齐到 **34 个 `vid`**（第四轮之二再扩到 39 个），逐个用脚本核对为真实
   `type=id` 资源名。
2. **广告容器白名单漏了整条链路**。manifest 里明确存在百度
   `com.baidu.mobads.sdk.api.AppActivity` / `BdShellActivity`、穿山甲
   `com.bytedance.msdk.api.activity.TTTransparentActivity` /
   `TTDelegateActivity`、快手 `KsFullScreenVideoActivity`，这些都不在原 19 项里。
   组 101 白名单补到 **24 项**，组 102 补 3 个纯广告容器。

补的时候刻意守三条边界：只收广告 SDK 专属前缀（不收 `btn_close` / `img_close` /
`tv_close` 这类业务首页常见通用名，否则 `.mvi.home.HomeActivity` 在白名单内会误点
首页控件）；不收任何 `*_reward_*` 激励视频资源（用户可能想领奖励）；不把广告落地页
WebView 或任何 `mvi/run`、`mvi/sport` 业务页面放进白名单。所有新增容器名都对照
完整 manifest 逐项核实存在，红线检查（不含 `reward`、不含跑步/成绩页）仍然通过。

> 当时 `desc*="关闭"` 兜底保留在组 101 内：没有 `vid` 的自定义关闭 View 靠它
> 兜住，代价是全树遍历、无快速查询优化；若首页正常按钮被点，当时的排障动作是
> 关组 101。**第九轮已拆分**：泛化文案移到组 103，组 101 只剩纯 `vid` 并启用
> `fastQuery: true`，组 101 走快速查询而非全树遍历；当前排障应
> 「先单独关组 103，再关组 101」，见「已知限制」。

### 第三轮之三：红线反查与自动更新源（2026-11-10，`version 6`）

1. **组 100 的 `excludeActivityIds` 严重不足**。该组没有 `activityIds` 白名单
   （否则会漏掉开屏宿主），而是靠黑名单挡住业务页面；但原来只有 10 个前缀，
   按完整 manifest 逐路径核对，本包 **140 个自有 Activity 里只盖住 36 个**。
   `.mvi.me`（39 个）、`.mvi.tice`、`.mvi.teachplan`、`.mvi.setting`、`.mvi.extra`
   等成绩 / 体测 / 教学 / 设置页面全部暴露在 `[text*="跳过"]` 下，与 README 承诺的
   「绝不能被自动点击」不符。现补到 **41 个前缀，覆盖 136/140**；剩下未排除的
   4 个恰好是必须保留的广告链路：`SplashActivity`、`AdActivity`、`HomeActivity`、
   `KwadHandlerActivity`（快手桥接，刻意不排除以免漏掉开屏跳过）。另外单独排除了
   `SystemUpgradeActivity`（版本升级弹窗，非广告）。每个前缀都用脚本确认在
   manifest 中至少命中一个真实 Activity。
2. **订阅里硬编码的 `updateUrl` 会让备用链接导入失效**，详见上方「方式 A」的说明。
   已移除该字段，改为沿用导入时填写的链接。

### 第四轮：为什么「开屏能拦、几秒后的弹窗拦不住」（2026-11-10，`version 7`）

真机反馈：开屏广告与固定式 banner 都能正常跳过，唯独**进入 App 几秒后弹出、必须
手动关掉才能继续使用**的模态弹窗（大多是京东）拦不住。这轮没有再补 `vid` —— 前两类
广告能拦已经证明按 `vid` 点击是通的，问题出在**时序与容器白名单**。

静态侧先确认「开屏」与「首页弹窗」确实是两个独立广告位：dex 里 `indexScreen` /
`index_screen`、`returnIndexScreen` / `return_index_screen`、`expiredOpenScreen` /
`expired_open_screen`、`runScreen`、`minePageAd` 各自独立，与早期从 `XYZAdConfigBean`
读到的服务端配置字段一致。首页弹窗挂在 `.mvi.home.HomeActivity`，开屏在
`.mvi.splash.SplashActivity`。

1. **组 100 开屏点过一次就整次会话休眠（主因）**。官方
   [RawCommonProps](https://gkd.li/api/interfaces/rawcommonprops) 原文：
   `actionMaximum` 是「规则的 action 被执行的最大次数，达到最大次数时，休眠此规则」；
   `resetMatch: 'app'` 是「重新进入 app 时，重置规则」。原配置 `actionMaximum: 1` +
   `resetMatch: "app"`，开屏「跳过」点完即休眠，而首页弹窗是同一次进入 App 里几秒后
   才出现的第二个广告位 —— 它的「跳过」按钮永远等不到规则醒来。改为官方默认的
   `resetMatch: "activity"`（Activity 刷新时重置）、`actionMaximum: 2`、
   `matchTime: 20000`，补 `actionCd: 1500` 防同一广告内连点。
2. **组 102 的返回键兜底窗口已经过期**。`matchTime: 8000` 从进入 App 起算，
   `resetMatch: "app"` 同会话不重置；弹窗几秒后才弹、关闭按钮还可能再延迟，
   8 秒窗口耗尽后规则休眠。改 `matchTime: 20000`、`resetMatch: "activity"`、
   `actionMaximum: 3`（`actionCd 2500` 保持，仍满足 `actionCd < matchTime`）。
3. **组 102 白名单缺的 14 项恰好都是弹窗类容器**。组 101 有 24 项，组 102 只有
   10 项；缺的包括 `DialogProxyActivity`、`TransparentActivity`、
   `com.qq.e.ads.DialogActivity`、`AdActivity`、`JADWebViewActivity` 等 —— 正是
   「几秒后弹出的模态弹窗」的宿主。关闭按钮读不到节点时，兜底在这些页面上根本不
   参与匹配。当时与组 101 对齐补齐到 24 项，并单独用 `excludeActivityIds` 排除
   `SplashActivity`（启动入口按返回键会退出 App）；第五轮删掉被排除项遮蔽的
   同名冗余条目，当时为 23 项；第九轮起四组白名单已全部删除，改用业务黑名单。
4. **触发条件是精确匹配，把京东弹窗文案全漏了**。原来是
   `[text="广告" || desc="广告"]`，而京东互动插屏的屏幕文案是「摇一摇查看广告」
   「上滑查看更多内容」「滑动查看详情」「立即领取」（dex 中「广告」x533、
   「摇一摇」x7、「上滑」x7、「查看详情」x11，均为实证），精确匹配全部漏掉。
   改为包含匹配并补入这些引导语。因为本组 action 是 `back` 而非 `click`，命中
   素材文案不会点开广告落地页 —— 这是刻意选返回键做兜底的原因。

> 边界：`indexScreen` 等字段只说明广告位存在，**不能证明弹窗的真实 `activityId`
> 与关闭按钮的节点属性**。`assets/jad_slideup.json` 是 Lottie 动画，内部没有任何
> close 字段，关闭按钮是 SDK 原生 View；它究竟带 `vid`、`text` 还是什么都没有，
> 只有真机快照能确定。若升到 `version 10` 后仍漏，请按下方「真机排障 → 抓快照」
> 提供 `activityId` 与节点树，据此收窄选择器。

### 第四轮之二：京东「笑脸 / 礼金」弹窗的关闭按钮漏项（2026-11-10，`version 8`）

批次 1 修完时序后，把 `resources.arsc` 的 **4865 个 `type=id` 资源名**按
`close` / `skip` / `dismiss` 全量反查，得到 60 个候选、其中 38 个此前未收录。
逐个按「广告 SDK 专属前缀 / 非 reward / 非关闭区域 / 非业务通用名」筛完，
发现一组**确凿漏项**：

| 新增 `vid` | 归属 |
|---|---|
| `iv_jd_home_smile_close` | 京东首页「笑脸」弹窗 |
| `iv_jd_smill_close` | 京东笑脸弹窗（SDK 内拼写为 smill） |
| `iv_jdwm_smile_close` | 京东万盟笑脸弹窗 |
| `jad_video_skip_btn` | 京东视频广告跳过 |
| `mimo_interstitial_endpage_close_img` | MIMO 插屏结束页 |

前三个与已收录的 `jd_lijin_close` / `jdwm_close` 同属
`jd_home_smile_background` / `jd_home_small_layout` / `jd_lijin_big` 资源族
（dex 字符串上下文实证），正是「进入 App 几秒后、必须手动关掉的京东弹窗」
那一族。此前 34 个 `vid` 里只有 `jd_close` / `jd_lijin_close` / `jdwm_close`，
恰好漏掉了 smile 系列的主关闭按钮。

同时补 3 个**纯文本关闭信号** `text="关闭"` / `text="×"` / `text="✕"`：
组 100 只匹配 `text*="跳过"`，组 101 原本只匹配 `vid` 与 `desc*="关闭"`，
一个只暴露 text、既无 `vid` 也无 `desc` 的自定义关闭 View 会三层全落空。
这三个信号仍合并在组 101 的**同一条 rule** 里，同一节点只会被点一次。

顺带复核了此前的判定：`jad_interstitial_close_view`、`jad_back_close`、
`jad_skip_btn` 确实**不在** 4865 个 `type=id` 名字里（只是 layout / string 名），
写进 `vid` 会永不触发，继续保持排除。也刻意没收 `ad_close_area` /
`ad_close_delay_area` 这类「关闭区域」——它们往往是整块遮罩，点击等于点广告
素材会打开落地页；以及所有 `ksad_*_reward_*` 激励视频资源。

> 仍然要强调：`vid` 是资源名，不等于运行时节点一定带这个 id。京东互动广告用
> `Resources.getIdentifier` 动态取 id，关闭 View 也可能完全无 id。若升到
> `version 10` 后弹窗还在，请按下面「真机排障 → 抓快照」把 `activityId` 与
> 节点树发来 —— 这是唯一能终结静态推断的办法。

### 第四轮之三 / 第五轮复核：备用订阅链接的三时点实测

`version 8` 推上去后逐个实测导入链接，发现一个会直接让前面两批修复落空的
交付问题；`version 9` 推送前后又各测一次，确认这是**周期性滞后**而非一次性故障：

| 链接 | 11-10 16:xx（v8 刚发布） | 11-11 10:xx（v9 推送前） | 11-11 10:xx（v9 推送后） |
|---|---|---|---|
| `raw.githubusercontent.com/.../main/subscription.json5` | `version 8` | `version 8` | **`version 9`** |
| `github.com/.../raw/main/subscription.json5` | `version 8` | `version 8` | **`version 9`** |
| `fastly.jsdelivr.net/gh/...@main/...` | `version 6` | `version 8` | `version 8` |
| `gcore.jsdelivr.net/gh/...@main/...` | `version 6` | `version 8` | `version 8` |
| `cdn.jsdelivr.net/gh/...@main/...` | 未测（曾长期停在 `version 1`） | `version 8` | `version 8` |
| `raw.gitmirror.com/...` | TLS 握手失败 | 未复测 | 未复测 |

结论：jsDelivr 全系节点**会**追上 `main`，但每次发版后重新滞后数小时到一天
（v8 滞后约 18 小时，v9 推送后一刻钟内仍停在 v8）；`purge.jsdelivr.net`
主动刷新返回 `finished` 后也不会立刻同步。所以准确的说法是**延迟不可控**，
而不是「永远不会追上」——但仍不能作为首选导入链接。用 jsdelivr 导入过的用户
请**删掉订阅重新导入**。`37dff21`（换链接）规则本体未变，`version` 保持 8；
`version 9` 来自第五轮批次 1 的规则清理。

> 2026-11-24 补充实测（上游 `v642` 本身没变）：`cdn.jsdelivr.net` 上一日还是
> `1393113 B`（比官方少 947 B），今天已追平到 `1394060 B`（与官方逐字节同长、
> 差 0 B）。**同一个版本号、同一条链接，两天内两种状态都出现过**——这才是
> 「延迟不可控」的直接证据：既不能因为「今天追平了」就改用它导入，也不能因为
> 它追上过就认为下次还会追上。每日审计只在实测到差值时记录差值，追平时记 0，
> 两者都不算异常。

> 2026-11-25 再测（上游当天升到 `v643`）：08:23 时 `cdn.jsdelivr.net` 仍返回上一版
> （`1394060 B`，比官方少 1198 B），08:40 复测已追平到 `1395258 B`。**半小时内
> 两种状态都出现过**——连「同一天之内」都不可依赖，更不能用它当版本校验源。

> 2026-11-28 三测（上游已到 `v647`）：11-26 刚与官方同长的 `cdn.jsdelivr.net` 又落后了
> ——`1404195 B`，比官方 `1406182 B` 少 1987 B，内容停在 `v646`。三天里走完
> 「滞后 → 追平 → 又滞后」一个完整循环：它既不保证同步，也不保证一直滞后，
> 任何「今天一样所以以后也一样」的推断都不成立。

> 2026-11-30 四测（上游一天内连升两版）：08:2x `cdn.jsdelivr.net` 与官方同为
> `1406887 B`（差 0），08:3x 复测上游已升到 `v649` / `1407358 B`，缓存仍停在
> `1406887 B`（少 471 B）。**连「当日快照」都会在同一天内过期**，这也是快照段
> 必须带时刻的原因。

> 2026-12-01 五测：`cdn.jsdelivr.net` 追平到 `1407358 B`（差 0），与 11-30 上午
> 的状态正好互换。至此同一个 `v649` 上已实测到「同长 / 少 471 B」两种状态，
> 加上此前各版本的「少 947 / 1198 / 1987 B」，五种状态都出现过，且都能在一天内
> 翻转 —— 任何「今天一样所以以后也一样」的推断都不成立。

> 2026-11-12 第六轮更正：上表里 `github.com/.../raw/main/` 之所以「三时点
> 始终同步」，是因为它 **302 到 `raw.githubusercontent.com`**，本来就是同一份
> 文件，不是独立线路。本机代理实测该域名连续 3 次 `502`（`http=000`），
> 同期 raw 稳定 `200`。因此它**不能当作 raw 不通时的兜底**；真正的兜底是
> 方式 B 本地粘贴。README 与订阅头里原先「国内备用」的措辞已一并纠正。

### 第五轮：官方语义复核与文档自洽（2026-11-11，`version 9`）

这一轮没有新的真机反馈，改为把前几轮「凭印象写下的官方语义」逐条回查，
并对全量静态数据做交叉验证（`_probe/91_audit_round5.py`：330 个 manifest
Activity、4865 个 `type=id` 名、订阅与规则 groups 深度比对、每个 rule 的选择器
分支合规性）：

| 复核项 | 官方依据 | 结论 / 处置 |
|---|---|---|
| `resetMatch` 合法值 | `RawCommonProps`：`"activity" \| "match" \| "app"`，默认 `activity`；且「刷新 activity 并不代表 activityId 变化」 | 第四轮改用 `activity` 成立 |
| `action: "back"` | `RawRuleProps` 的 action 枚举明确含 `back` | 组 102 兜底动作合法 |
| `excludeActivityIds` 优先级 | `RawAppRuleProps`：「优先级高于 activityIds」 | 组 102 声明 24 项却只有 23 项生效，删掉被遮蔽的同名冗余项 |
| `fastQuery` 格式 | `optimize#rule-format` 允许 `[id=]` / `[vid=]` / `[text=]` / `[text^=]` / `[text*=]` / `[text$=]` 及其 `\|\|` 组合；「只要有一个分支不符合，整个 `\|\|` 表达式就必须停用全局快速查询」。**第十二轮补**：判据是「所有**末尾属性选择器**的**第一个属性选择表达式**」，官方示例 `C[id='x'][childCount=2]` ✅、`C[id='x' \|\| text*='ikun'][childCount=2]` ✅、`C[childCount=2][id='x']` ❎ —— 连续 `[]` 时后续属性不影响资格 | 第五轮时组 100 的 `[text*="跳过"]` 合规、`fastQuery:true` 有效，组 101 因 `desc*="关闭"` 必须全树遍历而刻意不开；**第九轮拆分后组 101 已启用 `fastQuery:true`**（当前状态见「规则组」表）。第十二轮实测复核：组 100 / 101 的连续 `[]` 均合规，不需要合并成单个 `[]` |
| 组间节点互斥 | GKD 无跨组互斥机制 | README 原先两处「不会命中同一节点」的断言不成立，已改为职责互补说明并补排障归因 |

另修正一批把历史参数写成现在时的注释与段落（组 102 注释里 16 处
`matchTime 8000` / `actionMaximum 2` / `resetMatch app`），以及「版本核对」
章节把只在 arsc 出现、并未写进规则的 `fl_native` / `ksad_ad_dislike`
误列为规则 `vid` 的表述。规则行为只变了一处（删冗余项），故 `version` 升到 9。

### 第六轮：变异测试与官方 schema 复核（2026-11-12，`version 9`）

这一轮没有新的真机反馈，改为**反过来检验校验脚本本身**：不再继续堆断言，
而是注入已知会破坏行为的改动，看既有 251 项检查能不能真的拦住。

| 轮次 | 做法 | 结果 |
|---|---|---|
| 第一轮（`_probe/95_mutation_test.py`） | 14 个变异只改主规则文件 | 全部「被捕获」，但**多数是假阳性** —— 唯一失败的几乎都是「订阅 groups 与本地规则完全一致」。正常发布一定会重新生成订阅，那条断言届时必然通过 |
| 第二轮（`_probe/96_mutation_resync.py`） | 16 个变异按真实流程「改规则 → 重生成订阅 → 全量校验」 | **3 个真实漏洞**：以下破坏性改动全部以 `rc=0` 通过 |

3 个漏洞都落在组 101（它常驻首页、没有窗口限流，改坏的后果最隐蔽）：

| 变异 | 若被误改的后果 | 修复 |
|---|---|---|
| 给组 101 加 `matchTime: 8000` | 重现第四轮「进入 App 几秒后的弹窗拦不住」——规则在弹窗出现前就休眠 | 断言：组 101 不得出现 `matchTime` / `actionMaximum` / `resetMatch` |
| 删掉组 101 的 `actionCd: 1500` | 同一广告可能被连点，第二下容易落在素材上打开落地页（官方默认仅 1000ms） | 断言：`actionCd` 必须为 1500 |
| 删掉选择器末尾 `[visibleToUser=true]` | 连不可见节点一起点，误伤范围扩大到整棵节点树 | 断言：选择器必须以 `[visibleToUser=true]` 结尾 |

其余 13 个变异（删 `desc*="关闭"`、删组 100 的 `fastQuery`、两组同步删掉
`HomeActivity` / 京东 JAD 容器、删组 102 的 `excludeActivityIds`、把
`matchTime` 改回 8000、`action` 改成 `click`、`resetMatch` 改回 `app`、
混入跑步页 / 通用 `btn_close`、拆成两条 rule、删 EOF 哨兵、把广告宿主
加进排除列表等）都被既有断言捕获。修复后重跑第二轮得到
`UNCAUGHT_AFTER_RESYNC=0`，校验项从 251 增至 258。

> 校验脚本在 `_probe/`、**不在本仓库**（仓库按约定只发布规则），所以这三条
> 不变量同时写进了规则文件组 101 的注释和下面「修改规则」章节 —— 那是仓库内
> 唯一的防线。

官方 schema 同步复核（把前几轮凭印象写下的部分逐条回查）：

| 复核项 | 官方依据 | 结论 |
|---|---|---|
| 组级 `actionCd` / `matchTime` 是否合法 | `RawGroupProps` 继承 `RawCommonProps`；`fastQuery` 文档写「**此规则下**的所有选择器」 | 合法，组级参数无需下放到 rule |
| `actionCd` 默认值 | `RawCommonProps`：默认 `1000` ms | 显式写 `1500` 有意义，删掉会退回更短的冷却 |
| 订阅 `id` | `RawSubscription`：「新旧订阅文件 id 不一致则更新失败」「负数 id 被 GKD 内部使用」 | 固定正数 `248879535`，不得改动 |
| `categories` / `globalGroups` / `apps[].name` | `RawSubscription` 三者均可选；`RawApp.name` 可选（未安装时的显示名） | 现有字段写法合法 |
| `updateUrl` 缺失 | `RawSubscription`：「使用添加订阅时填写的链接」 | 第三轮之三的移除成立 |

另外纠正了备用链接的不实陈述：`github.com/.../raw/main/` 最终 302 到
`raw.githubusercontent.com`，不是独立线路；2026-11-12 本机实测该域名连续
3 次代理 502（`http=000`），同期 raw 稳定 200。详见「导入」与「第四轮之三」。

### 第八轮：轮播广告与电商「笑脸」弹窗（2026-11-13，`version 10`）

两张真机截图：一张是京东互动开屏（左上角胶囊 `1S | 跳过`、底部「扭动或点击了解
更多内容 / 跳转详情或第三方应用」、`京ICP备11014582号-6A`）；另一张是首页模态插屏
（左上角圆形 `×`、右下角「广告」标签、中部「摇动手机或点击 / 跳转详情或第三方
应用」），顶部还有 App 自己的 toast「**即将播放下一条广告**」。两者都留在屏幕上。

静态反查（`_probe/104_round7_probe.py`，7.3.93 样本）：

| 证据 | 结果 | 说明 |
|---|---|---|
| `resources.arsc` 字符串池 | `%1$dS \| 跳过`、`跳过%1$dS`、`跳过｜5`、`%1$d秒 \| 关闭` | 倒计时按钮有「跳过」「关闭」两套文案；`text="关闭"` 精确匹配漏掉后者 |
| 同上 | `扭动或点击了解更多内容`、`摇动手机或点击`、`跳转详情或第三方应用` | 与截图逐字对应，属本包自带互动广告模板（`assets/jad_shake.json` / `jad_slideup.json` / `jad_click.json`） |
| `classes.dex` | `即将播放下一条广告` ×1、`showMaxCacheAds` ×10、`adCache` ×27、`NextAd` ×8、`adQueue` ×3 | 预加载的多条广告排成队列，在**同一个 Activity 内连续播放** |
| `resources.arsc` `type=id` | 4865 个 id 中含 close/skip/dismiss/cancel/exit/abort 的共 **202 个**，规则原先只收 39 个 | 漏项集中在各电商「笑脸弹窗」主关闭按钮 |

三处确凿漏项及修复：

1. **「笑脸 / 品牌弹窗」关闭按钮只补了京东 3 个，其余 16 个全漏。**
   `iv_meituan_smile_close`、`iv_eleme_smile_close`、`iv_tb_home_smile_close`、
   `iv_idlefish_smile_close`、`iv_wph_smile_close`、`iv_ks_smile_close`、
   `iv_no_show_smill_close`、`iv_smill_close`、`kfc_wp_close` 等，与第四轮之二补的
   `iv_jd_home_smile_close` / `iv_jd_smill_close` 属同一资源族。素材来自不同电商时
   `vid` 就落在这些名字上 —— 这正是「同样是弹窗，有的能拦有的不能拦」的原因。
   本轮按家族补 17 个，另补 22 个 AdGain / HiAd / KSAD / 天目 / MIMO 专属
   skip/close，`vid` 从 39 增至 **78 个**，仍逐个核对为真实 `type=id` 资源名。
2. **倒计时文案还有「关闭」一套，被精确匹配漏掉。**
   组 101 原写 `text="关闭"`，而 arsc 里有 `%1$d秒 | 关闭`；这类胶囊既不含「跳过」
   也不等于「关闭」。改成 `text*="关闭"&&text.length<=8`（只命中短文案，排除首页
   业务长句），并补 `text="✖"` / `✗` / `╳` 三个叉号变体，覆盖纯文本圆形叉。
3. **广告是「队列轮播」，两个限流窗口会先一步休眠。**
   第四轮把组 100 / 102 定为 `matchTime 20000` + `actionMaximum 2 / 3` +
   `resetMatch: activity`，只够覆盖「开屏 + 首页弹窗」两个广告位。队列轮播不切换
   Activity，`resetMatch: activity` 不重置；第 3 / 4 条起两组已休眠、20 秒后窗口
   也过期，而常驻的组 101 又读不到新素材的关闭按钮 → 三条规则同时落空。放宽为
   `matchTime 60000`、`actionMaximum 4 / 6`，`actionCd 1500 / 2500` 与
   `resetMatch: activity` 不变；点击 / 返回次数仍有硬上限，`actionCd < matchTime`
   仍成立。组 101 继续**不设窗口**（第六轮不变量）。

   > **第十一轮更正**：`resetMatch: activity` 在浮层轮播下确实不会重置，第八轮
   > 只放宽窗口并未解决。第十一轮改为 `resetMatch: match`，见下面「第十一轮」章节。

> 边界：截图看不到节点树。圆形 `×` 若是纯绘制、无 `vid` / `text` / `desc` 的
> ImageView，仍只能靠组 102 的 `back` 兜底；本轮**没有**加入按位置 / 尺寸猜节点的
> 规则 —— 无快照时那样做会误点首页控件，也违背「不用硬编码屏幕坐标」红线。
> 第九轮（`version 11`）重修了组 101 / 102 的白名单与 `matchRoot`，
> 第十轮（`version 12`）把组 103 残留的白名单也删掉并收紧了组 102，
> 第十一轮（`version 13`）改了 `resetMatch` 并补上 `desc` 长度上限；若仍漏，请按
> 「真机排障 → 抓快照」提供 `activityId` 与节点树，尤其注意 toast
> 「即将播放下一条广告」出现**之后**的那条广告。

### 第九轮：结构性重修（`version 11`，2026-11-13）

真机连续反馈「还是不行」后，回到静态证据与官方文档复核，确认前八轮一直在
「补 `vid` / 放宽窗口」，却漏了三个结构性根因。本轮**没有新增任何 `vid`**。

| # | 证据 | 结论 |
|---|---|---|
| 1 | 完整 manifest 共 330 个组件，旧 `activityIds` 白名单只覆盖 **30 个**；136 个第三方广告 / 桥接容器在白名单外（华为 `openalliance.ad.activity` 8 个、快手 47 个、穿山甲 `byted.live.lite.Activity_` 24 个、`acse.ottn` 7 个…） | 用白名单限定「广告宿主」从设计上就挡不住浮层广告 |
| 2 | dex：`PopupWindow` ×181、`DialogFragment` ×173、`WindowManager` ×43、`addView` ×38、`showAtLocation` ×4；京东插屏 `JADInterstitial` / `JdInterstitialAdapter` 在 manifest 里**没有对应的独立 Activity** | 插屏是叠在宿主 Activity 上的浮层，`activityId` 是宿主而非广告页 |
| 3 | 官方 `RawCommonProps#matchRoot`：默认从无障碍**事件节点**向下匹配，若事件节点是每秒变化的倒计时 TextView，关闭按钮不在其子树里，「即使你能在网页审查工具查询到这个节点」也匹配失败 | 所有组必须 `matchRoot: true` |
| 4 | 官方 `RawCommonProps#forcedTime`：flutter / webview 页面变化不发 `onAccessibilityEvent` 时只能主动轮询；本 APK 有 `libflutter.so`、`flutterEmbedding=2`，广告又大量走 WebView | 所有组加 `forcedTime: 10000` |
| 5 | 官方 `optimize#rule-format`：`fastQuery` 只接受 `id` / `vid` / `text`，混入 `desc` 分支会让整条 `\|\|` 停用快速查询 | 拆分组 101 / 103，组 101 启用 `fastQuery: true` |

**改法**：组 101 / 102 删掉 `activityIds` 白名单，改用与组 100 相同的
`excludeActivityIds` 业务黑名单（41 项覆盖 136/140 个自有业务页），于是任意宿主上的
广告浮层都能命中；组 100 / 101 / 102 全部加 `matchRoot: true` 与 `forcedTime: 10000`；
组 101 只留 78 个 `vid` 并启用 `fastQuery: true`；新增**组 103** 承接
`desc*="关闭"`、`text*="关闭"&&text.length<=8` 与 5 种叉号变体，当时仍保留广告容器白名单
（补到 **34 项**，含第九轮反查漏掉的整族前缀），避免业务页误点「关闭」。

> **第十轮更正**：给组 103 留白名单与本轮第 1 条根因自相矛盾 —— 插屏既然是宿主
> Activity 上的浮层，白名单就同样会挡住它。量化反查见下面「第十轮」章节。

> 现象解释：组 100 没有白名单，所以开屏一直能拦；组 101 / 102 被白名单挡住，
> 所以「进入 App 几秒后的京东弹窗」一直拦不住。这与 `vid` 数量、窗口时长都无关。

> 仍可能漏的情况：圆形 `×` 若是纯绘制、无 `vid` / `text` / `desc` 的自定义 View，
> 静态分析无法定规则。升到 `version 11` 后若仍漏，请按「真机排障 → 抓快照」提供
> `activityId` 与节点树。本轮**没有**加入按坐标 / 尺寸猜节点的规则 —— 官方 `node`
> 文档确实提供 `left/top/width/height`，但无快照时那样做会误点首页控件，
> 也违背「不用硬编码屏幕坐标」红线。

> 验证：全量校验 0 失败；变异测试新增 9 个针对本轮结构的回归变异（重新引入
> `activityIds` 白名单、删 `matchRoot` / `forcedTime`、组 101 混入 `desc` 分支、
> 组 103 误开 `fastQuery` 等），`UNCAUGHT_AFTER_RESYNC=0`，三份文件逐字节恢复。

### 第十轮：复核第九轮残留缺陷（`version 12`，2026-11-14）

本轮没有新增 `vid`，也没有再放宽窗口；量化反查 `_probe/112_round10.txt` 发现
第九轮改对了方向，却留下三处自相矛盾或回归。

| # | 证据 | 结论 |
|---|---|---|
| 1 | 组 103 的 34 项 `activityIds` 白名单只覆盖 **124/330** 个组件，自有 Activity 仅 **4/140**；136 个自有页与 41 个第三方广告容器（天目 13、快手 6、穿山甲 4…）全部在名单外。改用业务黑名单后可达 **194/330**（多 70 个） | 第九轮一边证明「插屏是宿主上的浮层、`activityId` 是宿主」，一边唯独给组 103 留了白名单。而组 103 承接的 `desc*="关闭"`、「N秒 \| 关闭」与圆形 × 恰是两张真机截图最可能命中的信号 |
| 2 | 组 102 删白名单后作用面扩到 194 个组件；`text*="立即领取"` 在 `resources.arsc` 命中 1 处、dex 命中 2 处，`「广告」` 在 arsc 命中 28 处，均属业务活动 / 设置文案 | 命中即按 `back`，会误退首页或业务页。这是第九轮删白名单引入的回归 |
| 3 | 官方 `RawCommonProps#forcedTime`：「在**开始匹配后的一段时间内**」主动查询。组 101 / 103 无 `matchTime` / `actionMaximum` / `resetMatch`，从进 App 起常驻、不休眠也不被唤醒 | 计时起点不随队列轮播刷新；第八轮已由 dex 证实 `showMaxCacheAds` / `NextAd` / `adQueue` 轮播，第 2 / 3 条广告落在 10 秒之后，主动轮询已过期 |

**改法**：组 103 删掉白名单，改用与组 100 相同的 41 项业务黑名单（136/140 个
自有业务页仍被排除，误点风险由黑名单 + `actionCd 1500` + `[visibleToUser=true]`
共同约束）；组 102 移除 `text*="立即领取"` 与 `text*="滑动查看详情"`，给
`text*="广告"` 加 `text.length<=12`，只保留 SDK 专属互动引导语；四组
`forcedTime` 10000 → 30000。

> 本轮同时复核了两处**无需改动**的官方语义，避免过度修复：
> `selector#attr` 明确「并列的 `[]` 视为 `&&`」，即 `[a][b] == [a&&b]` 是同一节点
> 的 AND，不是后代关系；`optimize#rule-format` 的 ✅ 示例
> `C[id='x'][childCount=2]` 说明组 100 / 101 的
> `[text*=...][visibleToUser=true]`、`[78 个 vid || ...][visibleToUser=true]`
> 符合 `fastQuery` 规定格式。

> 验证：全量校验 **464 项 0 失败**；变异测试扩到 **37 个**（新增 R32–R37：
> 重新引入组 103 白名单 / 业务文案 / `forcedTime 10000`、删 `matchRoot` 或
> `visibleToUser`、破坏黑名单一致性），`UNCAUGHT_AFTER_RESYNC=0`，
> 三个文件逐字节恢复。

### 第十一轮：复核 `resetMatch` 与 `desc` 长度（`version 13`，2026-11-15）

本轮同样没有新增 `vid`、没有再放宽窗口。量化反查 `_probe/116_round11.txt` 发现
三处缺陷，其中前两处会影响真机行为。

| # | 证据 | 结论 |
|---|---|---|
| 1 | 官方 `RawCommonProps#resetMatch` 合法值为 `activity` / `match` / `app`；`match` 是「在应用内由不匹配界面切换为匹配界面时重置」，`actionMaximum` 达到上限会休眠规则、「规则准备匹配/或被唤醒时重新计算次数」；`forcedTime` 只保证「开始匹配后的一段时间内」主动查询 | 组 100 / 102 用 `resetMatch: activity`，但第九轮已证实插屏是叠在宿主 Activity 上的 `PopupWindow` / `DialogFragment` 浮层、第八轮证实 `showMaxCacheAds` / `NextAd` / `adQueue` 同屏轮播不切换 Activity。规则一旦因 `matchTime 60000` 或次数用尽而休眠，在同一宿主内就再也不会被唤醒；第十轮把 `forcedTime` 10000 → 30000 只是延长轮询，没有解决重置 |
| 2 | `resources.arsc` 全局字符串池 29309 条、含中文 2228 条：含「关闭」14 条其中 **8 条 `length>12`**（如「考勤期间请勿关闭程序，并保持蓝牙开启…」），含「广告」22 条其中 **4 条 `length>12`**（如激励视频「仅需再浏览 N 秒广告，即可领取奖励」、会员页「专享主题皮肤 专享头像挂件 无广告纯净体验」） | 第十轮只给 `text*` 加了长度上限，`desc*` 两支都没加。组 102 命中即 `back`、组 103 命中即 `click`，长 `contentDescription` 会误触，且激励视频长文案踩到「不收激励视频 / 奖励页」红线 |
| 3 | 同一份 README 里第二轮章节断言「组 101 的 `fastQuery: true` 是无效配置」「合并后的选择器刻意不写 `fastQuery`」，第五轮表格写「组 101 … 刻意不开」，而当前规则组 101 是 `fastQuery: true` 且不含 `desc` 分支；另有「85 分支」应为 78 | 历史结论用现在时，会误导读者去关掉组 101 的快速查询。已改为明确的「当时」叙述并标注第九轮后的当前状态 |

**改法**：组 100 / 102 的 `resetMatch` `activity` → `match`（以「广告关闭后下一条
出现」为重置条件，不依赖 Activity 切换；第四轮踩过的 `app` 漏拦不会重现，因为
`match` 重置更频繁）；组 102 `desc*="广告"` 与组 103 `desc*="关闭"` 各补
`desc.length<=12`，与 `text*` 分支对齐。`actionCd 1500` / `2500` 保留，作为唤醒
重新计算次数后的限流兜底。`matchTime 60000`、`actionMaximum 4` / `6`、
`matchRoot: true`、`forcedTime 30000`、78 个 `vid`、41 项业务黑名单等既有不变量
全部不动。

> 官方语义复核：`selector#attr` 明确 `&&` 优先级高于 `||`，`[a||b&&c||d]` 等价于
> `[a||(b&&c)||d]`，混用合法；`node#string` 确认 `desc` 是 `string`、
> `desc.length` 是合法属性。两处均无需额外规避。

> 验证：全量校验 **474 项 0 失败**；变异测试扩到 **44 个**（新增 R38–R44：
> 退回 `resetMatch: activity`、删任一 `desc.length`、删本轮量化证据、恢复
> README 过时断言 / 旧版本号），`UNCAUGHT_AFTER_RESYNC=0`，三个文件逐字节恢复。

## 版本核对

规则中的 `activityIds` / `excludeActivityIds` 与 78 个 `vid` 已逐项对照 7.3.93 的
完整 `AndroidManifest.xml`（330 个 activity / activity-alias）与 `resources.arsc`
（4865 个 `type=id` 名）：`iv_close`、`ad_close`、`dialog_close`、
`jad_interstitial_close`、`tianmu_iv_close` 等均在规则内且确实存在；四个组的
41 / 41 / 42 / 41 项业务黑名单也逐项反查过 startWith 命中（组 102 多一个启动入口）。
`fl_native`、`ksad_ad_dislike` 只是早期探针在 arsc 里查到过的名字，**并未写进
规则**；旧订阅用的 `layoutContainer`、`ad_flag_source_layout` 已消失。

本包的穿山甲壳是 `com.byazt.cef.Stub_*`（7 个），**不是**常见的
`com.bytedance.sdk.openadsdk.stub.activity.Stub_Standard_Portrait_Activity`——后者在本包
manifest 里不存在，写成它会导致规则永不触发。

**其他版本必须重新核对组件名与资源 ID 后再使用。**
本项目基于静态分析，规则**未经真机效果验证**；欢迎提交脱敏后的 GKD 快照
（`i.gkd.li/i/...`）或误伤报告。

## 验证与回退

1. **先核对规则版本**：远程订阅在 GKD 订阅页应显示 `version: 13`；本地粘贴的确认末尾有
   `// === END OF FILE ===`，且能看到 4 个组（100/101/102/103）、组 101 的
   `fastQuery: true` 与 `matchRoot: true`。版本不对，后面测了也白测。
2. 四个组保持默认启用，冷启动 3 次查看 GKD 触发记录；若发现首页被自动退出，
   先单独关掉组 102（其余组继续生效）。
3. 完整走一遍「开屏 → 首页 → 开始跑步 → 结束 → 成绩上传」，确认计时、轨迹、上传正常。
4. 无误后再导入上游订阅（记得关闭上面 3 组），重复第 2、3 步。
5. **关闭 GKD 的无障碍开关即完全回退**，不改包、不 root、无残留。

## 修改规则

改 `com.zjwh.android_wh_physicalfitness.json5` 后：

- **方式 A**：同步更新 `subscription.json5` 里的 `apps[0].groups`（两处内容必须一致），
  并把顶层 `version` **+1**，否则 GKD 不会拉取更新；
- **方式 B**：重新整段粘贴到 GKD 本地订阅（GKD 不会读取本仓库）。

**必须保持的不变量**（第六轮变异测试证明，违反后既有校验可能全部放过）：

| 组 | 不变量 | 违反后果 |
|---|---|---|
| 101 | 不得加 `matchTime` / `actionMaximum` / `resetMatch` | 首页延迟弹窗在规则休眠后才出现，重新漏拦 |
| 101 | 保留 `actionCd: 1500` | 同一广告连点，可能点开落地页 |
| 101 | 选择器末尾保留 `[visibleToUser=true]`、保持**单条 rule**、只含 `vid` 分支 | 误点不可见节点 / `fastQuery` 失效 |
| 全部 | **不得重新引入 `activityIds` 白名单** | 重现第九 / 十轮根因：浮层宿主不在白名单时漏拦 |
| 100 / 102 | 保留 `resetMatch: "match"`（第十一轮）；组 100 另保留 `fastQuery: true`、`actionMaximum: 4` | 退回 `activity` 会让浮层轮播休眠后无法唤醒；退回 `app` 重现第四轮第二个广告位漏拦；关 `fastQuery` 则开屏退回全树遍历 |
| 102 | 保留 `action: "back"`、`excludeActivityIds` 排除启动入口 | 命中素材跳落地页 / 按返回键直接退出 App |
| 103 | 保留 41 项业务黑名单、不含 `text*="跳过"`、不设窗口 | 误删黑名单前缀会进入业务页 / 与组 100 连点开屏 |
| 全部 | 保留 `matchRoot: true`（以及 `forcedTime: 30000`） | 倒计时节点持续作为事件节点时关闭按钮匹配不到 / 轮播第 2、3 条广告漏拦 |
| 102 | 不得重新引入 `text*="立即领取"` / `text*="滑动查看详情"` | 业务活动按钮触发 `back`，误退首页 |
| 102 / 103 | `desc*` 分支保留 `desc.length<=12` | arsc 中「考勤期间请勿关闭程序…」「仅需再浏览 N 秒广告，即可领取奖励」等长业务 / 激励文案会触发 `click` / `back` |
| 全部 | `excludeActivityIds` 保留 41 项业务前缀，不收激励视频 / 跑步 / 成绩页 | 触碰红线 |
| 全部 | 两份 JSON5 必须可被严格解析、**无重复键**，且订阅 `groups` 与主规则逐字段相等 | 重复字段被 GKD 静默覆盖，474 项旧校验却全部放过；订阅与本地规则分叉会让两种导入方式行为不一致 |
| 100 / 101 | `fastQuery` 的**首个** `[]` 保持 `[id=]` / `[vid=]` / `[text*=]` 格式，连续 `[]` 的后续属性可保留 | 把 `text.length` / `visibleToUser` 挪到第一个 `[]`，整个快速查询会失效 |

改完请重新生成订阅（规则注释不会进订阅，但 `groups` 必须与主规则逐字段一致）
并让 `version` 递增；本地粘贴方式不受 `version` 影响。**只改注释 / 文档时
不升 `version`**：GKD 按 `version` 判定更新，规则内容未变就无需让用户重拉。

每次改动后先走一遍完整跑步流程，确认计时 / 轨迹 / 成绩正常，再叠加上游订阅。

## 真机排障

| 现象 | 优先检查 | 处理 |
|---|---|---|
| 支付宝 App 的开屏 / 弹窗广告拦不住 | 本订阅按包名隔离，`apps` 只含运动世界校园 | 不是 bug；导入上游订阅（含支付宝 27 组），并**手动开启**需要的分类（11 类里只有开屏广告默认开启），见「其它 App 的广告」；注意别误关支付宝 `13 全屏广告-弹窗广告` |
| 已导入上游订阅，支付宝弹窗 / 卡片广告仍拦不住 | 全屏广告 / 局部广告等 10 个**分类默认关闭**；或 GKD 里「支付宝」应用被整体关闭 | 在订阅里手动开启对应分类，确认 `13 全屏广告-弹窗广告` 处于开启；别一口气全开（会拖慢触发、增加耗电）。App 启动开屏无全局兜底，需快照反馈给上游 |
| 导入报 `Unclosed array at index ...` / `Unclosed object` / `Expecting ',' delimiter` | **粘贴内容被截断**，末尾缺 `}` `]` `}` | 改用方式 A 订阅链接；或重新全选复制，确认末尾有 `// === END OF FILE ===`。不要用聊天记录里的旧版文本 |
| 导入报 **`Expected a JSON5 value at index 0`** | GKD 拿到的第一个字符就不是 JSON5：填成了 GitHub 网页地址（仓库主页或 `/blob/` 文件页，返回 `text/html`，首字符 `<!DOCTYPE html>`）；或把 URL 粘进了「本地订阅 → 应用规则」框；或链接前后带了空格、换行、中文 | 先把链接贴到手机浏览器地址栏自检，必须是纯文本且开头 `// ===` 注释紧接着 `{`；确认填在「远程订阅链接」；用上面的 raw 链接重新完整复制到 `.json5` 结尾。文件本身无 BOM、前置 `//` 注释合法、末尾闭合，**不需要改规则或升版本** |
| 导入成功但只有 2 个规则组 | 复制的是修复前的旧版本（没有组 102） | 从 `main` 分支重新取文件；旧版还含本包不存在的 `openadsdk.stub`，规则不会触发 |
| 仓库已更新但广告照旧、规则内容没变 | 用 `*.jsdelivr.net` 任一节点导入，每次发版后缓存滞后数小时到一天 | 在 GKD 订阅页核对版本号；**删掉订阅**，改用 `raw.githubusercontent.com` 重新导入，`?v=` 参数不能绕过缓存 |
| **上游订阅版本 / 字节数与本文写的对不上** | 本文里的上游版本号、字节数与缓存滞后差值只是标注日期的**当日快照**；上游一天内可能连升版本，jsDelivr 还会滞后一整个版本 | **不是导入失败**：以 GKD 订阅页显示的 `version` 为准；用手机浏览器打开订阅链接，看纯文本开头的 `version` 字段自行核实；不要用 jsDelivr 核对 |
| 主链接打不开，换 `github.com/.../raw/main/` 也打不开 | 该路径最终仍 302 到 `raw.githubusercontent.com`，不是独立线路（2026-11-12 本机实测 `github.com` 3/3 次代理 502；2026-11-19 实测 raw 本机超时 / TLS 握手失败） | 改用「导入」章节实测可用的 **xget 备用链接**，或改用**方式 B 本地粘贴**；不要用 jsDelivr 节点救急（每次发版后会重新滞后） |
| 订阅页停在旧 `version`、几秒后弹窗仍拦不住 | 缓存节点还没追上 `main`（v9 发布后仍停在 `version 8`） | 同上，删掉重新导入；`version 6` 及更早不含第四轮的时序修复 |
| 京东 60 元券 /「上滑查看详情」弹窗没跳掉 | 仍是 `version 1/2`：缺京东 `vid`，或末尾 `[clickable=true]` 把非 clickable 的关闭按钮整批筛掉 | 确认订阅已刷新到 `version 13`；仍无效就抓快照看真实 `vid` / `activityId` |
| **同一屏连出第 2 / 3 条广告就拦不住**（toast「即将播放下一条广告」） | `version 9` 及更早：组 100 / 102 的 20 秒窗口与 2 / 3 次上限在轮播时先休眠，且组 101 缺该电商素材的 smile 关闭 `vid` | 升到 `version 13`；仍漏就在 toast 出现后立刻抓快照，看新广告的 `activityId` 与圆形 `×` 的 `vid` / `text` / `desc` |
| **开屏 / 固定式能拦，进入 App 几秒后的弹窗拦不住** | `version 10` 及更早：组 101 / 102 的 `activityIds` 白名单只覆盖 30/330 个组件，插屏浮层宿主不在名单内；且缺 `matchRoot` / `forcedTime` | **升到 `version 13`**（第九 / 十 / 十一轮结构性重修，组 103 白名单也已删除）；核对订阅页版本号，仍漏就抓快照确认弹窗的 `activityId` 与关闭节点 |
| 升到 `version 13` 仍完全拦不住任何弹窗 | 订阅没真正刷新，或 GKD 无障碍被 vivo 回收 | 订阅页必须是 `version: 13` 且显示 4 个规则组；检查触发记录有无命中、电池白名单 |
| 首页「关闭」「×」被误点 | 组 103 的泛化文案命中了首页控件（业务黑名单只挡业务 Activity，首页 `HomeActivity` 是广告浮层宿主，刻意不排除） | 单独关掉组 103（组 101 的 `vid` 精确匹配不受影响） |
| 关闭按钮被连点两下、反而打开了广告落地页 | 旧版组 101 把 `vid` 与 `desc*="关闭"` 拆成两条 rule，同一按钮被命中两次 | 确认已升到 `version 4` 或更新；两条已合并为单条 rule。仍复现就关掉上游订阅排查双规则源 |
| 返回键兜底只按了一次就没动静 | 旧版 `actionCd` 与 `matchTime` 同为 8000，第二次永远排不进窗口 | 确认已升到 `version 4` 或更新，`actionCd` 应为 2500 |
| 首页被自动退出 | 组 102 的返回键没被广告浮层消费 | 在 GKD 界面单独关掉组 102，组 100 / 101 继续生效；附快照提 issue |
| 首页被误退出（升级到 `version 12` 前） | 组 102 的 `text*="立即领取"` 命中业务活动按钮并触发 `back` | 确认订阅页是 `version: 13`；仍复现就单独关掉组 102 |
| 冷启动完全没有触发记录 | 无障碍被 vivo 回收、规则未保存成功 | 查 GKD 服务状态、电池白名单、多任务锁定；重新粘贴一次 |
| 有触发记录但广告还在 | 命中的是旧节点，或关闭按钮是无 `vid` / `text` / `desc` 的纯绘制 View | 看触发记录里的 `activityId`，把脱敏快照发 issue |
| 首页正常按钮被点 | 组 101 的某个 `vid` 与业务控件重名，或组 103 的泛化文案 / 叉号变体命中；四组早已无 `activityIds` 白名单，靠 41 项业务黑名单挡业务页，首页 `HomeActivity` 是广告浮层宿主、刻意不排除 | 先单独关掉组 103（泛化文案），仍复现再关组 101（`vid` 精确匹配）确认；记录 `activityId` 并附脱敏快照发 issue |
| 一次开屏连点两下 | 两个规则源同时生效；或同一跳过按钮同时命中组 100 的 `text*="跳过"` 与组 101 的 skip 类 `vid` | 先二选一（只留上游订阅或只留本规则）；仍复现就临时关组 101 确认是否跨组重叠 |
| 跑步途中出现自动点击 | **立刻关闭 GKD 无障碍开关** | 附触发记录提 issue，核对 `excludeActivityIds` 是否覆盖该页面 |

抓快照（判断漏拦时最关键的一步）：

1. 等弹窗出现时，先看 GKD →「触发记录」：这一刻有没有规则命中、命中的
   `activityId` 是什么。**没有任何记录**通常是该页面命中了 `excludeActivityIds`
   业务黑名单而被排除（官方语义：`excludeActivityIds` 优先级高于 `activityIds`，
   按 startWith 排除匹配），或组 100/102 已因 `matchTime` / `actionMaximum` 休眠。
   四组已不设 `activityIds` 白名单（第九 / 十轮全部删除），若仍无记录，更可能是
   无障碍服务被回收或订阅仍是旧版。
2. GKD →「快照」（或触发记录里的「查看快照」）→ 分享，得到 `i.gkd.li/i/...`
   链接。务必在**弹窗还在屏幕上**时抓，抓早了节点树里没有广告层。
3. 在快照里找右上角的 X / 关闭按钮，看它的 `vid`、`text`、`desc`、
   `visibleToUser` 与 `clickable`。若三者全空，说明是纯绘制的 View，
   只能靠 `back` 或按快照里的相对层级收窄，不能靠 `vid` 继续猜。
4. **先脱敏**（账号、学校、位置、成绩），不要贴原始截图或完整 logcat。
   把链接 + 触发记录里的 `activityId` 一起发 issue，就能按真实节点定规则。

## 已知限制

- 规则来自对一份 7.3.93 样本的静态分析，**未经真机验证**；不同渠道包、加固版本或
  App 更新都会改变组件名与资源 ID，需重新核对。
- `activityIds` / `excludeActivityIds` 是 **startWith** 匹配，前缀过短会扩大命中范围。
  本规则刻意使用全名，只有 `com.byazt.cef.Stub_` 用前缀（覆盖 7 个穿山甲壳 Activity）。
- 上游订阅持续更新，`key 13 / 14 / 15` 可能变动，**按规则组名称识别**，不要只记数字。
- 广告由服务端开关控制，样式随时变化；本规则只处理「能读到节点的跳过 / 关闭」，
  不处理预加载缓存素材本身，也不修改任何网络请求。
- 需要 GKD 本体与无障碍权限（撰写时为 v1.13.0）。Android 13+ 侧载安装时，
  无障碍开关可能被「受限设置」置灰，需要在系统应用信息里手动允许。
- 组 100 的 `[text*="跳过"]` 与组 101 的 skip 类 `vid`
  （`jad_splash_skip_btn`、`hiad_btn_skip`、`mimo_interstitial_skip` 等）**没有做
  节点级互斥**：同一个开屏跳过按钮若同时带文本与资源 ID，可能被两组各点一次。
  真机出现「一次开屏连点两下」时，除排查双规则源外也要考虑此项。目前刻意保留
  这些 `vid` —— 部分 SDK 的跳过按钮只暴露 `vid` 而没有文本，删掉会漏拦。
- 组 101 刻意**不加 `matchTime` / `actionMaximum` 限流**：第九轮后它常驻于
  **任意 Activity**（业务黑名单除外），首页弹窗可能在进入 App 后任意时刻出现，
  加窗口会重现第四轮的「几秒后弹窗拦不住」。第九轮把它拆成纯 `vid` 分支并启用
  `fastQuery: true`，78 个 `vid` 走快速查询而非全树遍历；误点风险由 `actionCd 1500`、
  `[visibleToUser=true]`、只收 SDK 专属 `vid` 名与 41 项业务黑名单共同约束。
  泛化文案已移到组 103，第十轮起同样改用业务黑名单。若真机发现首页正常控件被点，
  先单独关组 103，再关组 101。
- 四个组都不再有 `activityIds` 白名单，作用面比前八轮更宽；红线依赖
  `excludeActivityIds` 的 41 项前缀完整覆盖自有业务页。**改动黑名单前先跑全量校验**，
  误删前缀会让规则进入跑步 / 成绩 / 定位页面。第十轮量化：黑名单之外可达 194/330
  个组件（190 个第三方广告 / 桥接容器 + 4 个自有广告宿主）。
- `matchRoot: true` 会让每次匹配从根节点开始，`forcedTime: 30000` 会在唤醒后
  主动轮询 30 秒（第八轮证实广告队列轮播，第 2 / 3 条出现在 10 秒之后）。二者对
  Flutter / WebView 广告是必要的，但比默认配置的耗电略高；若待机耗电明显增加，
  可把 `forcedTime` 调小或只保留组 101 的轮询。官方
  `RawCommonProps#forcedTime` 只保证「开始匹配后的一段时间内」主动查询，常驻规则
  的计时起点不会因轮播刷新而重置，所以宁可取稍大的窗口。

## 第十二轮：独立元审计（2026-11-16，规则内容未改）

前十轮每轮都在改拦截能力，这轮换了个方向：不再推演官方语义，而是用**独立于
既有校验脚本的机器验证**（`_probe/121_round12_meta_audit.py`，137 项）回头查
「我们凭什么相信 v13 是对的」。结论：**规则本体没有找到可证明的缺陷**，
因此本次不升 `version`、不改任何 `matches` / 组参数。

| 检查 | 方法 | 结果 |
|---|---|---|
| 语法 | 剥离注释后用严格 `json.loads` 解析两份 JSON5，而非自写正则 | 主规则 20420 B / 订阅 12152 B 均可解析 |
| 重复键 | `object_pairs_hook` 逐层收集（重复键会被 GKD 静默覆盖） | 两份均无重复键 |
| 订阅等价 | 对 `groups` 做 `sort_keys` 序列化后比 SHA-256 | 完全一致（`4dfb488cf1aa`） |
| 字段 | 对照官方 `RawCommonProps` / `RawGroupProps` / `RawRuleProps` 字段集，查未知字段、类型、值域 | 无未知字段；`resetMatch` 值 `match` 在官方枚举内 |
| 选择器 | 还原 JSON 转义后查 `[]` / `()` / 引号配平、空 `\|\|` / `&&` 分支 | 4 条全部通过 |
| 资源 ID | 78 个 `vid` 逐个对照 `62_arsc_id_names.txt`（arsc `type=id` 池 4865 项） | 全部命中，无重复 |
| 下发 | 实测 raw / cdn / fastly / gcore 四个节点 | 均返回 v13、12152 B、78 个 `vid` |

同时复核两处**被怀疑但不是缺陷**的官方语义：

- `RawCommonProps#resetMatch` 的类型字面量确为 activity / match / app 三者之一，
  第十一轮改用 `match` 合法。
- `optimize#rule-format` 的判据是「所有**末尾属性选择器**的**第一个属性选择
  表达式**」，并给出 `C[id='x'][childCount=2]` ✅ 与
  `C[id='x' \|\| text*='ikun'][childCount=2]` ✅。所以组 100 的
  `[text*="跳过"][text.length<20][visibleToUser=true]` 与组 101 的
  `[78 个 vid \|\| ...][visibleToUser=true]` 这类**连续 `[]`** 都保留快速查询资格，
  不需要合并成单个 `[]`。第二轮曾把组 101 误判为「fastQuery 无效配置」，
  此条依据写进上表，避免再次误关。

真正修掉的是**校验工具链自己**的三个缺口：

1. 解析段用 `chk(True, "JSON5 语法解析")` 作成功哨兵，且后续 20 多条断言同处
   `try` 块 —— 任意一条抛异常都会被同一个 `except` 吞掉并误报成「语法解析失败」。
   现改为 `try` 只包 `json.loads`，后续断言在 `if sub:` 内独立执行。
2. `json.loads` 未启用 `object_pairs_hook`，**重复键会被静默覆盖**且旧的 474 项
   校验全部放过。现对主规则与订阅各加一条重复键断言。
3. 补「fastQuery 首表达式格式」与「README 官方依据」两条回归断言，把本轮
   核查结论钉死；订阅头注释补上 v12 / v13 四节点即时同步的实测，避免只列
   滞后案例造成「jsdelivr 总是滞后」的偏差。

> 本轮**没有**新增 `vid`、放宽窗口、改 `resetMatch` 或调整黑名单。若 v13 在真机上
> 仍漏拦，静态推导已经穷尽：请在弹窗还在屏幕上时抓 GKD 快照
> （`i.gkd.li/i/...`，先脱敏）连同触发记录的 `activityId` 发来。

## 第十三轮：类型值域与文档时态复核（2026-11-17，规则内容未改）

这轮先问「有没有能证明的规则缺陷」，答案是没有 —— 于是**不改任何 `matches` /
组参数、不升 `version`、订阅 `groups` 的 SHA-256 不变**。独立审计脚本
`_probe/125_round13_audit.py`（143 项）改用官方类型声明与机器对照，而不是继续
推演语义：

| 检查 | 依据 | 结果 |
|---|---|---|
| 字段值域 | `Integer` = `number & object`，示例 `114514 ✅ / 2.5 ❌`，**只要求是整数、无上界** | `matchTime 60000`、`forcedTime 30000`、`actionCd 1500/2500` 全部合法 |
| 枚举 | `RawCommonProps#resetMatch` = `activity \| match \| app`；`RawRuleProps#action` 含 `back` | 组 100 / 102 的 `match`、组 102 的 `back` 合法 |
| 订阅 schema | `RawSubscription` 顶层 10 个字段，`id` 为负数时被 GKD 内部保留 | 无未知字段；`id 248879535`、`version 13`、刻意不写 `updateUrl` 均合法 |
| 参数对照 | 逐组抽取「规则组」表里的 `matchTime` / `actionMaximum` / `actionCd` / `forcedTime` 与 JSON5 实际值比对 | 4 组全部一致 |
| 已知限制 | 组 101 / 103 无 `matchTime`，`resetMatch` 对它们不适用；`forcedTime` 计时起点不随轮播刷新 | 「已知限制」章节已有正确表述，本轮不改规则 |

修掉的是**文档里三处用现在时描述历史状态**的地方（第十一轮修过同类问题，这三处漏网）：

1. 第一轮章节「现为 39 个」—— 当前是 **78 个** `vid`，改为「当时增到 39 个，
   第八轮再增至 78 个」。
2. 第三轮章节「现为 23 项」—— 白名单在第九 / 十轮已全部删除，改为「当时为 23 项」。
3. 第三轮之二仍写「`desc*="关闭"` 兜底仍然保留」「但它是全树遍历、无快速查询
   优化」「先关组 101 排查」。第九轮已把泛化文案拆到**组 103**、组 101 改为纯
   `vid` + `fastQuery: true`，所以这条不仅过时，**排障指引还是反的**：按它关掉
   组 101 会关掉最精确的 `vid` 规则。现改为历史叙述，并指向「先单独关组 103，
   再关组 101」。

> 本轮**没有**新增 `vid`、改窗口、动黑名单或升级订阅版本。审计脚本新增的断言
> 会拦住这三处时态回退；若 `version 13` 真机仍漏拦，仍需弹窗在屏幕上时的 GKD
> 快照（`i.gkd.li/i/...`，先脱敏）与 `activityId`，静态分析到此为止。

## 第二十六轮：把本机线路当契约的第三例 + 上游 profile 机器对账（2026-11-30，规则内容未改）

前两例是第二十二轮的「jsDelivr 必然滞后」和第二十三轮的「三个节点至少两条可用」。
这轮的缺陷在**审计脚本自己**：它要求 `raw.githubusercontent.com` 必须可达且与实测
一致，可同一份报告下面又对它的 `000` 打印「WARN 本轮临时不可用（限流 / 超时 /
TLS 抖动，不计缺陷，下轮复测）」。同一条事实一处判 `FAIL`、一处判 `WARN`，于是
2026-11-30 08:2x 本机代理 TLS 握手失败时，文档与规则都没问题，门禁却报 `SUITE_FAILED=3`。

修法：判据抽成 `node_consistent(row, official, version)` —— **只有返回 `200` 才要求
内容与实测一致**，`000` / `5xx` / `429` 归 `WARN`。行为测试覆盖 200 一致、200 版本
不符、200 字节不符、`000`、`503`、`429` 六种输入，并复现旧判据在 `000` 上必然 `FAIL`，
证明改动只落在「不可用」这一支，没有放宽对「200 但内容错」的判断。

同一轮新增 `144_round26_upstream_profile.py`，把 README 里长期靠人肉维护的五件事
变成每日门禁：

| 检查 | 失败意味着 |
|---|---|
| 默认开启的分类是否仍只有「开屏广告」 | 「必须手动开启其余分类」的前提变了 |
| 「必须关闭」的 3 个组名是否仍在上游本包组列表 | 表格里的组名被上游改掉，读者照着点会点空 |
| 支付宝是否仍没有 App 冷启动开屏组 | 「启动开屏漏拦、只能反馈上游」的结论过期 |
| README 写的分类数 / 支付宝组数是否等于实测 | 这些数字只是装饰，不是事实 |
| 支付宝被几个全局组排除是否等于 README 写的数字 | 「启动开屏没有全局兜底」的依据之一变了 |

本轮实测（`v649`）：分类 11 个（仅「开屏广告」默认 `enable:true`）、支付宝 44 组、
本包 8 组且 3 个必关组都在、支付宝被 3 个全局组排除、支付宝里带「开屏」的只有
「开屏广告-小程序开屏广告」——全部未变，所以上文只升版本数字、结论不动。

同一天还实测到一件值得记下来的事：08:2x 刷新文档时（上游还是 `v649` 的前一版、
jsDelivr 刚好追平），08:3x 再跑审计，上游**又升了一版**、变成 `1407358 B`，
jsDelivr 重新落后 **471 B**。也就是说「当日快照」这个说法本身也不严谨——它只能
代表**那个时刻**，于是上文的表述改成带时刻，并重申「以订阅页显示的为准」。

同一轮修掉同一类的第二处：`_probe/127` 在三个节点全部瞬时不可用（连接超时 /
TLS 握手失败 / `429`）时判了 2 项 `FAIL`，而同轮 `139` 对同一现象只记 `WARN`。
现改为 `download_verdict()` 分级：只有 `CONTENT`（`200` 但内容是 17 B 限流页或
截断文件）与 `DENIED`（4xx）算缺陷，`000` / `5xx` / `429` 记 `WARN` 并跳过后续分析。
它里面写死的「11 分类 / 44 组 / 被 3 个全局组排除」也一并换成结构判据，具体数字
交给 `144` 与 README 对账——否则上游加减一个组就会误报。

> 本轮**没有**改任何 `matches` / 组参数，`version` 仍 13，订阅 `groups` 的 SHA-256
> 不变。v13 真机漏拦仍需弹窗在屏时的 GKD 快照（`i.gkd.li/i/...`，先脱敏）与
> 触发记录里的 `activityId`。

## 第二十八轮：豁免规则停在「一个标题」上（2026-12-01，规则内容未改）

第二十三轮为了「不逼着每轮篡改史实」，给版本标记判据开了历史章节豁免。但豁免
被写成**一个具体标题**（「备用订阅链接的三时点实测」），而不是**一类结构**。

于是它漏掉了后来长出来的东西：本文每轮都会追加「第 N 轮：…（YYYY-MM-DD，
规则内容未改）」这种带日期的记录，里面写着当天实测的版本号。上游这次从 v649
升到 v650，这些史实行就被判「残留旧版本」，门禁等于要求把「2026-11-30 实测
v649」改成 v650 —— 和当初要防的错一模一样，只是换了个章节。

同一处的第二个问题更隐蔽：判据失败时，诊断信息打的是**全文**标记集合。本轮
实测报出「标记=642, 643, 646, 647, 649」，可前四个全在已豁免的历史区里，真正
的违规只有快照段那一个。读者按着这份清单去改，改的全是史实。**误导性的诊断
比不诊断更糟**。

第三个问题是同一判据在 `_probe/140` 里被抄了一份。副本与原件各自演进，
`139` 修好后副本仍停在旧逻辑，同一份文档会被两个门禁判出相反结论。

修法统一到「按结构判定」：

| 修法 | 说明 |
|---|---|
| 历史区 = 标题含「三时点实测」的节 ∪ 所有标题含 `YYYY-MM-DD` 的节 | 有日期的记录就是某一时刻的读数，与它写在哪一节无关 |
| 区间取「标题行」到「下一个级别 ≤ 它的标题行」 | 不跨章吞掉后面的现状章节（旧实现按 `\n## ` 找结尾，会横跨多节） |
| 诊断只报剔除历史区后的标记，并显示豁免了几节 | 本轮输出「违规标记=[650]，已豁免 16 节历史」，一眼能分清哪些是史实 |
| `_probe/140` 改为 exec `139` 的同一段实现 | 与 `142` 载入 `126/129/130` 真实函数的做法一致，杜绝双份语义 |

「导入」「与上游订阅的关系」（含当日快照段）等**没有日期**的章节不受影响，
仍严禁残留旧版本——豁免只认「有日期」这一个客观特征。

本轮实测：上游 `v650` / **1409566 B**，`xget` / `pages.dev` / `cdn.jsdelivr.net`
三条均 `200` 且 sha256 一致、缓存**差 0 B**（已追平），`raw.githubusercontent.com`
本轮本机 TLS 握手失败（`000`，线路抖动，只记 `WARN`）。分类 11 个（仅「开屏广告」
默认开启）、支付宝 44 组、本包 8 组、3 个必关组名都在——全部由 `144` 对账通过。

> 本轮**没有**改任何 `matches` / 组参数，`version` 仍 13。

## 第二十九轮：抽不到就跳过、抽到多个就取最大（2026-12-02，规则内容未改）

本轮三个缺陷都在「文档时效」的判据里，同一个根因：**用文本近似代替读数时间戳**。

| 现象 | 证据 | 根因 | 修法 |
|---|---|---|---|
| 结束锚点被改写成同义句后，一份写着上月日期的过期交付文档**静默通过** | 同一份过期文档：锚点在时判 `FAIL`，把「不要使用已归档」改写成「不要再用已停更的」后判据返回空（通过） | 日期校验写成 `if SNAP_DATE and …`，而 `SNAP_DATE` 由锚点切片得来；切片失败得到空串，条件直接短路，**校验被关掉而不是报错** | 抽不到就返回 `None` 并判红，绝不用空串表示「未知」 |
| 快照段里出现一个更晚的日期，就把读数日期顶错：正确的文档判错、写错的文档通过 | 段内加一行「计划 2026-12-09 复查」，`max(dates)` 给出 12-09，而真实读数是 12-01 | 用「段内最大的日期」猜快照日期 | 只认 `实测（YYYY-MM-DD` 这个读数时间戳 |
| 快照行还是昨天的读数，只要正文某处印着今天的日期就算「今天测过」 | 构造「实测（昨天 08:3x）… 计划（今天）复查」的段落，旧判据判 `PASS` | `TODAY in para` 是子串近似，不区分「日期的用途」 | 比对读数时间戳是否等于运行当天 |

修法收敛到一处：`139` 提供 `snapshot_date(para)`（只认 `实测（YYYY-MM-DD`，取不到
返回 `None`），`141` 与 `145` 都载入这一份实现，本文件不再各写一套锚点正则。
第二十八轮刚把 `140` 的副本收敛掉，这次是同一类问题在第三个脚本上复发。

本轮实测：上游 `v650` / **1409566 B**，`raw` / `xget` / `pages.dev` /
`cdn.jsdelivr.net` 四条均 `200`、sha256 完全一致，缓存**差 0 B**（已追平）——
与昨日不同，昨天 `raw` 在本机 TLS 握手失败，今天通了，属线路抖动。分类 11 个
（仅「开屏广告」默认开启）、支付宝 44 组、本包 8 组、3 个必关组名都在，
全部由 `144` 对账通过。

> 本轮**没有**改任何 `matches` / 组参数，`version` 仍 13。

## 第三十轮：一次网络抖动变成六个红脚本（2026-12-03，规则内容未改）

本轮**没有新规则缺陷**，修的是审计工具自身：同一个环境事实被四份脚本各自
当成缺陷，还互相连锁。

2026-12-03 08:1x 跑门禁套件时，本机代理 TLS 抖动，四个上游主机同时不可达。
两分钟后单独重跑同一个脚本，四节点全 `200`、`v652` / `1413452 B`、差 `0 B` ——
**文档与规则都没问题，红的是线路**。但当时套件给出：

| 脚本 | 结果 | 它说了什么 |
|---|---|---|
| `136` | `FAIL=20` | 「实测=0 README=11」「实测=0 README=44」「旧=0 新=0」—— 把「没下载到」当成「上游少了 11 个分类」 |
| `139` | `FAIL=1` | 「上游官方订阅可下载且解析出 version」—— 把「本机连不上」当成「上游没了」 |
| `140` `141` `145` | `rc=2` 崩溃 | 「无法从 139 结果解析上游实测值」—— 139 一红，下游全部 FATAL |
| `147` | `FAIL=1` | 「从 139 结论行取到本轮实测值」，且后续注入样本被算成 `v-1` |

合计 6 个脚本、22 条断言 + 3 个崩溃脚本，全部由**一次网络抖动**引起。

| 根因 | 为什么以前没发现 | 修法 |
|---|---|---|
| `139` 把「三个节点都取不到」判成 FAIL | 前几轮只修了「部分节点失败」（`node_consistent` 改 WARN）与 jsDelivr 一侧（`jsd_verdict` 两态），**官方站全挂这一半漏了** | 三节点全失败改记 `WARN`：判据是「≥2 个不同主机同时不可达 ⇒ 本机线路」；上游真下线会返回 4xx，由既有 `denied` 断言负责 |
| 结论行只有两种状态（全齐 / jsDelivr 不可测） | 第二十七轮按「jsDelivr 会抖」设计，没考虑「官方也会抖」 | 增加第三态 `状态=上游不可测` |
| `136` 的 19 条上游对账断言在取不到内容时全部判红 | 它自带三节点回退与重试，但「回退也失败」这条路径没人走过 | 新增 `chk_up()`：不可用时逐条记 `SKIP`（不计缺陷、留痕），并加两条防恒真断言 |
| `140`/`141`/`145`/`147` 拿不到数就 `rc=2` | 同上，只覆盖了 jsDelivr 抖动 | 读到 `状态=上游不可测` → 明确 `SKIP` 退出 0；`rc=2` 只留给「139 根本没跑过」（txt 里连 `实测结论:` 都没有）—— 那是真正的顺序错误 |

防恒真靠**伪造结论行**做端到端测试：把 139 的结果文件临时换成「上游不可测」，
四个下游脚本必须 `rc=0` 且输出 `SKIP`；换成「没有结论行」，它们必须仍 `rc=2`；
跑完恢复原文件并逐字节比对。这三面都成立，才说明新分支没把校验整体关掉。

本轮实测（网络恢复后）：上游 `v652` / **1413452 B**，`raw` / `xget` / `pages.dev` /
`cdn.jsdelivr.net` 四条均 `200`、sha256 一致、差 `0 B`；分类 **11 个**（仅
「开屏广告」默认开启）、支付宝 **44 组**、本包 8 组、3 个必关组名都在。

> 本轮**没有**改任何 `matches` / 组参数，`version` 仍 13。

## 第三十一轮：脚本跑完不写报告，套件把上一轮的成绩当本轮（2026-12-04，规则内容未改）

本轮同样**没有新规则缺陷**，两个可证明缺陷都在「校验」这一层：一个让套件假绿，
一个让交付给朋友的文档自相矛盾。

### 缺陷一：结果文件没有「新鲜度」判据

门禁套件靠子脚本写出的 `.txt` 统计 `PASS` / `FAIL`，但从不检查这份报告是不是
**本轮**写的。于是一个「跑完就退、一个字节不写」的脚本会被判成通过 ——
它旁边躺着上一轮的报告，数字照样被采信。2026-12-04 实测：给 `128` 顶部插一行
`sys.exit(0)`（不进任何写文件的分支），套件仍打

```
128_round15_readme_audit.py   rc=0   PASS=15   FAIL=0   汇总=15/0
```

那 15 项是十几分钟前那次运行留下的。这类脚本通常出现在「早退分支写漏了」
（新增 `if` 直接 `return`、异常被 `except` 吞掉、`sys.exit(0)` 放在写报告之前），
表现是**永久假绿**：套件每天报同一组通过项，实际什么都没测。

修法：`main()` 记录启动时间 `START`，每份结果文件的 `mtime` 早于 `START - 2s`
即判 `STALE`，计数记 `-1` 并进失败列表。同一次注入在修复后变为

```
128_round15_readme_audit.py   rc=0   PASS=-1   FAIL=-1   STALE 结果文件 mtime=10:24:08 早于本轮启动 10:24:27
SUITE_FAILED=6
```

对照第二十五轮修的 `ORPHAN`：那次是「脚本存在但没被登记，等于没跑」，这次是
「登记了、跑了、但没留下本轮痕迹」—— 同一类静默假绿的两种机制。

### 缺陷二：交付文档在给 jsDelivr 背书，而同一份文档禁止用它

`给朋友的转发文案.md` 第 5 条写着「改用国内可直连的备用链接（2026-12-03 复测：
**jsDelivr 三个节点均 200** / 纯文本 / 12457 字节 / version 13）」，紧接着给出的
链接却是 `xget.xi-xu.me`；而同一份文档第 2 步写着「**不要用任何 `*.jsdelivr.net`
的链接**，它缓存会停在旧版本」。HTML 版早已把这句话改成 xget，只有转发文案留着
旧句子 —— 一份文档同时在「推荐」和「禁止」同一个缓存节点。

后果是可复现的：2026-12-04 实测官方 `v653` / **1415818 B**，`cdn.jsdelivr.net`
仍是 **1413452 B**（差 **2366 B**），照这句话去用 jsDelivr 的朋友拿到的正是
文档自己警告的「仓库更新了、广告照旧」。

同时发现交付文档只有**数字门禁**（字节 / 版本 / 差值 / 日期 / HEAD），
**链接与按钮零校验**：把主链接改成已 `403` 的 `gkd667.vv.ax`、或把
`copySub(this,'sub2')` 的目标 `id` 改掉（按钮点了复制不到东西），
原门禁依旧全绿。

修法：交付文档门禁增加链路判据 —— 每条 URL 的域名必须在白名单内、
订阅链接必须以 `.json5` 结尾且不得含 `/blob/`、不得出现已归档短链；
凡提到 `jsdelivr` 的句子必须带否定或「滞后/缓存」限定（它只能是"别用"的对象）；
HTML 里每个 `copySub(this,'x')` 必须有对应 `id="x"`，`<div>` 开闭数量必须相等。

### 本轮实测

上游 `v653` / **1415818 B**，`raw` / `xget` / `pages.dev` 三条均 `200`、sha256 一致；
`cdn.jsdelivr.net` 滞后 **2366 B**（12-01 至 12-03 追平，今日又落后，属第五次翻转）。
分类 **11 个**（仅「开屏广告」默认开启）、支付宝 **44 组**、本包 8 组、3 个必关组名都在。

> 本轮**没有**改任何 `matches` / 组参数，`version` 仍 13。

## 第三十二轮：判据只认一种排版、一种状态（2026-12-05，规则内容未改）

### 缺陷一：交付文档只和上游对账，从不和本仓库对账

前几轮把交付文档的数字（上游版本 / 字节 / 缓存差值 / 实测日期 / 仓库 HEAD）和
链接都纳入了门禁，但**没有一项**检查文档对「本仓库自己」的描述：
订阅 `version`、规则组数、四个组 key、包名。这几个数字恰恰是朋友在订阅页
手核的依据 —— 卡片自己写着「版本不是 13 → 手动刷新」「4 个规则组（100/101/102/103）」。

2026-12-05 实测（文档数字全部正确的版本上，直接改这两个数字）：

```
原文档:       doc_verdict -> 通过
改版本+组数:  doc_verdict -> 通过   ← 门禁完全看不见
```

也就是说：把 `version: 13` 写成 14、把「4 个规则组」写成 5，交付物照样发布。
后果不是「数字不好看」，而是**把一次正确的导入判成失败**（朋友按 14 去核对，
订阅页显示 13），或让他去关一个不存在的组。

修法：`145` 增加 `repo_facts()`（从 `subscription.json5` 读 `version` 与 key≥100
的组 key）与 `doc_repo_verdict()`，要求两份文档都写对 version、组数、每个组 key、
包名；读不到订阅文件时判红而不是跳过（前提缺失不算通过）。防恒真用「按事实
生成错值再注入」：版本 +1、组数 +1、删掉 key 103，三种都必须被抓，且当前文档
必须通过。该判据的回归 11 项挂在 `149` 的 C 段。

### 缺陷二：一句被换行劈开的警示，连累三份脚本

当天的快照段改写把一句警示折了行：

```
> 2366 B → 12-05 再次追平（同一版本上一天内两个方向都出现过），所以始终不要拿它
> 核对版本（历史记录见下文「备用订阅链接的三时点实测」）。
```

`134` 的 `a_jsdelivr_lag` 与 `136` 的 `jsd_lag_ok` 都用整串子串
`"不要拿它核对版本" in 段落` 判断「警示还在不在」。换行之后原串不再出现，
于是 134 判「警示没了」，136 的同款判据跟着红，`138` 又把它当成「134 会误报
合法更新」再报一条 —— **一次纯排版改动，三份脚本变红**，而文档内容一个字没少：

```
FAIL 警示上游 jsdelivr 缓存滞后实测字节数 · 修复后 PASS        (134)
FAIL R18 新断言在当前 PASS: jsdelivr 滞后字节(结构)            (136)
FAIL 134 对合法版本+字节推进不误报                              (138)
```

同一轮还暴露第二个同源问题：这两个判据要求全文有 **≥2 个** 6~8 位字节数。
那个条件只在 jsDelivr 滞后时成立（官方值 + 缓存值各一个）；当天缓存追平
（差 `0 B`），快照段只剩官方一个数，**正确更新的 README 又被判红** ——
与第二十二轮修掉的「要求必须处于滞后态」是同一件事，只是当时漏了这一条。

修法都在判据侧，不在文案侧（靠「以后别折行」维持的判据迟早还会坏）：

| 位置 | 原行为 | 现行为 |
|---|---|---|
| `134` `a_jsdelivr_lag` / `136` `jsd_lag_ok` | 整串子串匹配，对硬换行敏感 | 先 `flat()` 压掉空白与 `>` 引用前缀再匹配 |
| 同上 | `len(nums) >= 2`（等于要求滞后态） | `len(nums) >= 1`；滞后实证仍由「少」这条守住 |

防恒真：删掉警示句后两个判据都必须 FAIL（压平不能变成恒真）；合成的「追平态
文档」（全文只有 1 个字节数）必须 PASS，而「一个字节数都不写」必须 FAIL。
这 27 项回归在 `150_round32_audit.py` 的 A/B 两段。

### 本轮实测

上游仍是 `v653` / **1415818 B**，`raw` / `xget` / `pages.dev` 三条均 `200`、sha256 一致；
`cdn.jsdelivr.net` 本轮**已追平**（同为 1415818 B，差 `0 B`）—— 12-04 它还落后
2366 B，同一个版本上一天内两个方向都出现过，这是第一次观测到这种翻转。

分类 **11 个**（仅「开屏广告」默认开启）、支付宝 **44 组**、本包 8 组、3 个必关组名都在。

> 本轮**没有**改任何 `matches` / 组参数，`version` 仍 13。

## 第三十三轮：写了报告却没写结论、同一批事实三份副本各自漂移（2026-12-06，规则内容未改）

### 缺陷一：报告是本轮写的，但一条断言都没跑（`135`）

| 项 | 内容 |
|---|---|
| 现象 | 子脚本正常退出、写出一份**本轮的**报告，里面却一条判定都没有，套件打 `PASS=0 FAIL=0` 并算它通过 |
| 证据 | 给 `128` 顶部插一段「只写表头 + `汇总: 0 项检查, 失败 0 项` + `exit(0)`」，修复前套件仍打 `128 rc=0 PASS=0 FAIL=0 汇总=0/0`，`SUITE_FAILED=5`（全是快照过期那几项，128 不在其中）；修复后同一注入变成 `state=EMPTY`、`SUITE_FAILED=6` |
| 根因 | 第三十一轮的 `STALE` 只解决「读到上一轮的报告」。`parse_result()` 只数 `^PASS` / `^FAIL`，于是「本轮写过、但零条判定」正好落在「没有任何失败」这一侧 —— 这正是断言被整体包进恒假分支、或遍历了一个空列表时的样子，门禁会永久显示绿 |
| 修复 | 新增 `has_verdicts()`：报告里必须至少有一条 `PASS/FAIL/SKIP/WARN` 判定行；`131` 用「N 个镜像副本」汇总而不是逐条 PASS 行，按 `N > 0` 单独放行。不满足则判 `EMPTY`（计数不算数、进失败列表） |
| 验证 | `151` A 段：8 种输入的函数行为测试（表头 / 空文件 / PASS / FAIL / SKIP / WARN / 131 汇总 8 / 131 汇总 0）+ 临时套件副本端到端两条路径（零判定行必红、写一条 PASS 必绿，证明不是恒红） |

同一批还顺手确认：`131` 的镜像核对不受影响（它本轮 `PASS=8`，靠「8 个镜像副本」汇总放行）。

### 缺陷二：交付文档里的上游事实，只有 README 那一份被机器对账（`145`）

| 项 | 内容 |
|---|---|
| 现象 | 把转发文案里的「44 组」改成「43 组」、「11 个分类」改成「12 个分类」，`145` 仍然 `rc=0` |
| 证据 | 文档所有数字（字节 / 版本 / 差值 / 日期 / HEAD / 本仓库 version 与组 key）都正确的前提下注入上面两处改动，`ROUND27_FAILED=0`，与未改动文档完全同分 |
| 根因 | 同一批上游事实存在**三份副本**：README、上手卡片、转发文案。`144` 只把 README 与实时上游对账，`145` 只把文档与「上游实测数字」「本仓库事实」对账 —— 文档里的**上游事实**（分类数 / 支付宝组数 / 全局组数 / 支付宝里唯一带开屏字样的组号）从来没人比过。第三十一轮那个缺陷（HTML 已改、MD 留着旧句介绍 jsDelivr）就是同一个机制 |
| 影响 | 这两句正是让朋友去数分类、按组号找组的依据：分类数写错会让他开错分类，支付宝组号写错会让他去关一个不存在的组；而他不会怀疑文档，只会认为规则没用 |
| 修复 | `145` 新增 `shared_facts()` / `doc_facts_verdict()`：**以 README 的现状区为唯一基准**，四类事实必须一致；**README 里抽不到基准也算失败**（不能因为改个句子就把门禁静默关掉）。匹配前先 `flat()` 压掉空白与 `>` 引用前缀，引用块折行不会打穿判据；基准取自 `139` 的 `strip_history()` 之后的文本，带日期的历史章节不参与对账 |
| 验证 | `145` 自身 6 条注入断言（分类数 12 / 支付宝 43 组 / 全局 4 组 / 开屏组号 25 / 文档漏写 / README 无基准），`151` B 段再用合成文本做 11 项行为测试，含「折行后仍能抽出 44」与「历史章节里的 43 不污染基准」 |

### 缺陷三：上一轮的回归把「当前排版」当成了不变量（`150`）

| 项 | 内容 |
|---|---|
| 现象 | 本轮刷新快照时把同一句警示重排成一行（**内容一字未改**），`150` 立刻判红，报的原因是「文档里这句话确实被换行劈开了」 |
| 证据 | 改动只涉及换行位置（`151` D 段核对：重排前后正文非空白字符数完全相同，45974 = 45974），`134` / `136` 的判据全程绿；只有 `150` 自己红 |
| 根因 | 第三十二轮修 `flat()` 时，`150` 里留了一条前提断言：要求「原串**不**匹配、压平后才匹配」，本意是证明 `flat()` 必需。但它把**某一期的排版**写成了不变量 —— 与「把某一期观测值当不变量」是同一类错误，只是对象换成了折行位置 |
| 修复 | 对真实文档只要求「平铺后能匹配到警示」（判据在真实内容上有效）；「`flat()` 必需」改用**合成的折行文本**证明，与真实排版解耦 |
| 验证 | `150` 27 → 28 项；`151` D 段再把整篇 README 的引用块重排成一行（只动空白与 `>`，正文等价），要求 `134` / `136` 仍通过，并保留「删掉警示必红」的反向测试，证明重排测试没有把判据变成恒真 |

### 缺陷四：仓库卫生把 README 的体积上限写成死值，文档长到 100 KB 就整体变红（`39`）

| 项 | 内容 |
|---|---|
| 现象 | 本轮最终回归时主门禁 `39` 报 `文件 README.md 卫生` 失败，连带 `132` / `133` / `136` 一起红（它们都以「39 的 493 项 0 失败」为前提） |
| 证据 | 失败项的 detail 是 `103625 bytes, 敏感串=无` —— 敏感串一个都没有，纯粹是体积越线；判据原文是 `len(b) < 100000`，对所有文件统一适用 |
| 根因 | 这条判据的本意是「拦住二进制 / 大文件被误提交」，却把 100 KB 写成了对所有文件的统一死限。README 是**逐轮追加的审计日志**（每轮 +1 章），增长是设计行为，撞线只是时间问题 |
| 修复 | `39` 引入 `size_ok()` + `SIZE_CAP = {"README.md": 200000}`：README 单独放宽到 200 KB，其余文件仍守 100 KB；并补两条防恒真断言（120 KB 放过 / 250 KB 拒绝、其它文件 150 KB 仍拒绝），证明上限只是放宽、没有失效 |
| 验证 | `39` 493 → 495 项全绿，`133` / `136` 随之恢复；`151` C 段对 `size_ok()` 做行为测试 |

修完 `39` 之后 `132` 又红了 —— 它里面**还抄了一份**同样的 `len(b) < 100000`。
同一份判据两处各留一份，`39` 已经放宽、`132` 还是死值，于是同一个 104789 B 的
README 在 `39` 里通过、在 `132` 里判红。这次不修数字，改成**只留一处**：`132`
直接载入 `39` 的 `SIZE_CAP` / `DEFAULT_CAP` / `size_ok()`（找不到就 `FATAL`，
不静默跳过），并保留一条「250 KB / 150 KB 仍被拒绝」的反向断言。`132` 31 → 32 项。

### 本轮实测

上游 `v655` / **1419454 B**：`xget` / `pages.dev` 两条均 `200`、sha256 一致，
`raw.githubusercontent.com` 本轮 `000`（本机线路抖动，记 `WARN` 不计缺陷）；
`cdn.jsdelivr.net` 给 1418541 B，**落后 913 B** —— 12-05 它刚追平，一天后又落后，
同一个版本上 24 小时内两个方向都出现过（第 6 次翻转）。

分类 **11 个**（仅「开屏广告」默认开启）、支付宝 **44 组**、本仓库自带 4 个规则组
（key 100–103）、3 个必关组名都在。

> 本轮**没有**改任何 `matches` / 组参数，`version` 仍 13。

## 第三十四轮：数「有几个规则组」时把 rule 当成组，文档与门禁互相背书（2026-12-07，规则内容未改）

### 缺陷：组数统计口径错误 ⇒ 三份文档写错、门禁还判绿（`127` / `144`）

| 项 | 内容 |
|---|---|
| 现象 | README 与两份交付文档都写「支付宝 44 个规则组」「本包共 8 个组」，而 144 的「README 组数 == 本轮实测」一路 `PASS` |
| 证据 | 用官方 JSON5 语义解析本轮下载的 `v655`：支付宝 `apps[].groups` 只有 **26** 个，本包只有 **7** 个；两种独立实现（JSON5→JSON 解析、按方括号深度扫描）结果一致 |
| 根因 | `127` / `144` 用 `re.findall(r"\{key:\d+,name:'…'", block)` 数「组」。GKD 的 **rule 也允许带 `name`**（上游用它标注子场景，例如 `{key:0,name:'全屏',activityIds:[…]}`）。实测：支付宝 26 组里有 18 条带 name 的 rule → 报 **44**；本包 7 组里有 1 条 → 报 **8**。文档抄的正是这个数字，而 144 的「对账」用的是同一口径 —— 于是「文档 == 实测」恒真，怎么错都是绿的 |
| 修复 | `144` 出 `top_group_names(seg)`：以 `[` 为界跟踪方括号深度，**只有 depth==1 的 `{` 才是组**（rule 在 `rules:[` 里，depth≥2，被排除）；`127` 用 `exec` 载入同一份实现，不再自己写第二份正则 |
| 文献 | README 与两份交付文档同步改为 26 组 / 7 组，并注明「组数会变，别当常量」；`144` 新增「README 写的本包组数 == 本轮实测」（原先只校验 `>= 3`，写错没人发现） |
| 验证 | `152` 27 项：合成夹具证明旧口径把 1 组 + 3 条带 name 的 rule 数成 4、新口径数成 1；127 的载入路径真跑一次并比对结果；把 README 改回「44 个规则组」后判据必须 FAIL |

这条缺陷的形状和前几轮不同：不是「判据太松」，而是**判据和被测文档共用同一个错误实现**。
只要两边一起错，对账就永远是绿的 —— 所以修完必须留一条「用另一种方法重算一遍」的测试，
`152` 的合成夹具就是这个用途（真相肉眼可判，不依赖上游当天长什么样）。

### 本轮实测

上游 `v655` / **1419454 B**：`raw` / `xget` / `pages.dev` 三条均 `200`、sha256 一致；
`cdn.jsdelivr.net` 本轮也给 1419454 B，**差 0 B（追平）** —— 12-06 还落后 913 B，
一天后同版本上又翻回来（第 7 次翻转）。

分类 **11 个**（仅「开屏广告」默认开启）、支付宝 **26 组**、本包 **7 组**、
本仓库自带 4 个规则组（key 100–103）、3 个必关组名都在。

> 本轮**没有**改任何 `matches` / 组参数，`version` 仍 13。

## 第三十五轮：表格里的「组号」和正文的「3 组」都没人校验（2026-12-08，规则内容未改）

### 缺陷：组名对、组号错 → 照表操作会关错组，而审计全绿（`144`）

| 项 | 内容 |
|---|---|
| 现象 | 「必须关闭」表写的是 `13 权限提示-不开启可选权限`，读的人会拿 **13** 去订阅里找这一组；上游一旦重排 key，13 指向的就是**另一组**（可能是「全屏广告-弹窗广告」），照表关掉会连带停掉广告跳过。把表里的 13 改成**根本不存在的 99**，`144` 仍然全绿 |
| 证据 | `144` 解析表格的正则只有**一个**捕获组，抓的是组名；组号（`\d+`）被整个丢弃。用合成表格实测：`13 权限提示-不开启可选权限` 与 `99 权限提示-不开启可选权限` 解析结果完全相同（都得到 `['权限提示-不开启可选权限', …]`），而 99 在上游并不存在（本包组 key 实为 1/10/11/12/13/14/15） |
| 根因 | 同一张表有两处纯文案数字：**组号列**与正文「必须关闭以下 **3** 组」。前者被正则丢弃，后者没有任何门禁 —— 加一行表格或改一个数字都不会红。这与第三十三轮「文档写 44 组、门禁只和上游对账」是同一类：**文档里的事实只要没人算，就一定会漂** |
| 修复 | `144` 的 `profile()` 保留 `(key, name)` 配对（原先在入口处就 `[n for _k, n in …]` 把组号丢了）；表解析改为同时捕获组号与组名，并比对 **`(key, name)` 整体**；另加「正文 N == 表格行数」 |
| 验证 | 新增 `154`（28 项）：A 段用合成表格证明旧正则对 13/99 输出相同（缺陷本体，不依赖上游当天长什么样）；B 段把 README 换成**改坏的临时副本**跑真 `144` —— 对照组未改必须 `rc=0`，`13→99`（组号错）、`13 权限提示-不开启权限`（组名错）、`必须关闭以下 5 组`（正文 N 错）三种变异必须 `rc!=0` 且报的是对应那条判据；C 段检查 `127`/`136` 没有第二份表解析；D 段核对真实 README 逐字节未变 |

组号与组名的绑定是「**上游会重排 key**」这类变化的下游：组名不变、key 变了，
读者按数字找不到组或找错组，而组名判据看不出来。所以判据要比对整对，不能只看一半。

### 本轮实测

上游 `v655` / **1419454 B**：`raw` / `xget` / `pages.dev` 三条均 `200`、sha256 一致；
`cdn.jsdelivr.net` 本轮也给 1419454 B，**差 0 B（追平）** —— 12-07 追平后保持，
连续两天同版本同字节（第 7 次翻转后的稳定期）。

分类 **11 个**（仅「开屏广告」默认开启）、支付宝 **26 组**、本包 **7 组**（key 1/10/11/12/13/14/15）、
本仓库自带 4 个规则组（key 100–103），表里 3 行的「组号 + 组名」与实测逐对相同。

> 本轮**没有**改任何 `matches` / 组参数，`version` 仍 13。

## 第三十六轮：不带日期的「实测」是日期门禁的永久盲区（2026-12-09，规则内容未改）

### 缺陷：交付文案两处「实测主链接 200」，一处连日期都没有，而当天主链接六次全 `000`（`145`）

| 项 | 内容 |
|---|---|
| 现象 | 转发文案里写着「（我这边**实测主链接 200** / 纯文本 / 12457 字节 / version 13…）」和「raw 在国内常需代理（**本轮本机实测 200**，但线路抖动时会返回 000）」。2026-12-09 当天 `raw.githubusercontent.com` 连试 **6 次全部 `000 / 0 B`**（同一天 xget / pages.dev / jsdelivr 三条均 200、1420094 B、sha256 相同）。朋友照着「主链接 200」去导，只会撞上打不开 |
| 证据 | `145` 的日期判据是 `stamp_dates(t) != {SNAP_DATE}`，而 `stamp_dates()` 只认「日期在前」的写法：`re.findall(r"(20\d\d-\d\d-\d\d)\s*(?:实测\|复测)", t)`。上面两句**都不带日期**，取到的是空集 —— 空集永远等于空集，日期判据对它们**从不生效**；`145` 当日返回 `rc=0` |
| 根因 | 「**无日期的实测断言 = 永久豁免**」。带日期的断言每天会被拿去和快照日期比一次，逼着人重新核对；不带日期的断言只在写下的那天正确，之后静默变假，而门禁看不见它。更深一层：这两句把 **raw 的当日可用性**写成了结论，而 raw 能不能连取决于本机线路（本仓库文档自己就写着「间歇 `000`」），它本来就**不该被写成任何一期实测** |
| 修复 | `145` 新增 `undated_claims(t)`：按**行**检查，行内出现「实测 / 复测」时它前面必须有日期，否则判红。按行而不按句切分是实测出来的 —— 按句切会把「- 2026-11-18 追加：…。实测 `blob` 页返回 312 KB HTML」这类历史条目误判成无日期（日期在同一行、但在上一个句号之前），实测误报 2 条。同时把两份文档对 raw 的「当日可用性」删掉，改成持久描述（「国内常需代理、经常返回 `000`」），「实测 200 / 版本 / 字节」只留给当天**真正取到内容**的备用链接 |
| 验证 | 新增 `156`（35 项）：A 段 10 条合成输入测 `undated_claims()` 的边界（跨行不继承日期、同一行第二处「实测」由行首日期覆盖、HTML 行内日期在前不报）；B 段用**12-08 版原文两句**证明 `stamp_dates()` 对它们返回空集、新判据报 2 处（缺陷本体，不依赖上游当天长什么样）；C 段核对两份文档现状；D 段把转发文案抹掉一处日期后跑**真 `145`**（重定向 `PROBE`/`MD`/`OUT`），必须 `rc!=0` 且红的正是这条判据 |

这条和第三十一轮「结果文件不新鲜」、第三十三轮「零判定行假绿」是同一族：
**门禁只验证它看得见的东西，而「看不见」本身不会被报出来**。旧报告是看得见但过期，
空报告是看得见但没内容，无日期的实测断言是**压根不在判据的输入集合里**。

### 本轮实测

上游 `v656` / **1420094 B**：`xget` / `pages.dev` / `cdn.jsdelivr.net` 三条均 `200`、
sha256 相同（`9fde181a…`），`cdn.jsdelivr.net` 与官方 **差 0 B（追平）**；
`raw.githubusercontent.com` 本轮 6 次全 `000`（本机线路抖动，按既有分级记 `WARN`）。
12-09 上游从 v655 升到 v656，缓存立刻跟上。

分类 **11 个**（仅「开屏广告」默认开启）、支付宝 **26 组**、本包 **7 组**（key 1/10/11/12/13/14/15）、
本仓库自带 4 个规则组（key 100–103），「必须关闭」表 3 行的「组号 + 组名」与实测逐对相同。

> 本轮**没有**改任何 `matches` / 组参数，`version` 仍 13。

## 第三十七轮：「没检查」被当成「检查通过」（2026-12-11，规则内容未改）

### 缺陷：`144` 取不到上游时退 0，与「全绿」不可区分（`144` / `135` / `154`）

| 项 | 内容 |
|---|---|
| 现象 | 2026-12-11 上午跑套件，`154` 报 6 条 FAIL：「改坏 README 后 144 必须 rc!=0」三个变异全红。手动连跑四次 `144`（对照组 + 三个变异）却 1/1 对照组绿、3/3 变异都被抓住 —— 说明红的是**环境**，不是判据 |
| 证据 | `154` 的 B 段按顺序跑四次真 `144`；后三次三个节点同时握手失败 → `ver < 0` → `144` 打印 `WARN … SKIP 不计缺陷` 后照常跑完 A/D/E 段，`fails` 为空，最后 `sys.exit(1 if fails else 0)` → **`rc=0`**。`154` 只看 `rc != 0`，于是把「没验」判成「没抓住」，一次网络抖动变成 6 条假缺陷 |
| 根因 | 「**没检查 = 通过**」的第四例（前三是第十九轮 `EMPTY`、第三十一轮 `STALE`、第三十三轮零判定行）。这次的形态更隐蔽：报告不是空的（A/D/E 段有十几条 `PASS`），`rc` 也是 0，第三十三轮的 `EMPTY` 判据抓不到；真正消失的是**价值最高的那一段**（README ↔ 上游对账）。也就是说 `144` 的退出码只有两态，没有「我没验」的位置 |
| 修复 | 三态退出码：`144` 在 `ver < 0` 时以 `SKIP_EXIT`(3) 退出并打印 `ROUND26_SKIPPED=1`（报告照写，A/D/E 段仍然有效）；`135` 认 `rc==3` 为 SKIP —— 不进 `SUITE_FAIL_ITEM`（网络抖动不是产品缺陷），但必须单独打印 `SUITE_SKIP_ITEM` 与 `SUITE_SKIPPED=n`；`154` 新增 `b_verdict()`，把 SKIP 与 FAIL 分开，SKIP 只记 `WARN` 并跳过该项 |
| 验证 | 新增 `157`（46 项）：A 段用合成报告 + 真 `parse_result`/`evaluate`/`has_verdicts` 证明「SKIP 报告」在旧契约下被判通过、且不触发 `EMPTY`（缺陷本体，不依赖上游当天长什么样）；B 段把 `144` 的 `URLS` 换成 `127.0.0.1:9`（本机必然 `connection refused`，不碰外网）真跑一次，必须 `rc=3` + 标记行 + 报告仍有 24 条 `PASS`；C/D 段 exec 真 `evaluate`/`failures`/`skipped`/`b_verdict` 做行为测试（`rc` 0/1/3 三态，外加「`rc=0` 但 stdout 带标记」的旧副本兼容）；E 段核对接线与注册 |

这条与前面三例的差别只在「看不见」的层次：旧报告是看得见但过期，空报告是看得见但没内容，
零判定行是看得见但没结论，而这一次是**结论都在、只有那一段没跑** —— 只能靠退出码把它说出来。

### 本轮实测

上游 `v658` / **1420551 B**：`xget` / `cdn.jsdelivr.net` / `raw.githubusercontent.com`
三条均 `200`、sha256 相同（`d8fd509c…`），`cdn.jsdelivr.net` 与官方 **差 0 B（追平，第 9 次翻转）**；
`gkd-subscription-667.pages.dev` 本轮两次都是 `000`，原因是本机 `schannel` 报
`CRYPT_E_REVOCATION_OFFLINE`（吊销服务器不可达），属本机 TLS 环境问题，按既有分级记 `WARN`。
12-11 上游从 v656 升到 v658（+457 B），缓存同步跟上。

分类 **11 个**（仅「开屏广告」默认开启）、支付宝 **26 组**、本包 **7 组**（key 1/10/11/12/13/14/15）、
本仓库自带 4 个规则组（key 100–103），「必须关闭」表 3 行的「组号 + 组名」与实测逐对相同。

> 本轮**没有**改任何 `matches` / 组参数，`version` 仍 13。

## 第三十八轮：三态契约只落一半 + 门禁钉着已被证伪的数字（2026-12-12，规则内容未改）

### 缺陷一：`139` 与它的四个下游仍把「没验」退成 0

| 项 | 内容 |
|---|---|
| 现象 | 上游四个节点全部取不到订阅时，`139` / `140` / `141` / `145` / `147` 五个脚本都会在报告里打一行 `SKIP`（下游还额外打了 `ROUNDxx_SKIPPED=1`），然后 `exit 0`。`135` 只读退出码，于是那一天汇总里 `SUITE_FAILED=0`、`SUITE_SKIPPED=0`，五个脚本全绿，而「README ↔ 上游」这条对账一条都没执行 |
| 证据 | `148` 的假态 1 在修复前断言的就是 `rc == 0 and "SKIP" in t` —— 回归套件自己把这个行为写成了契约，谁改对谁红。`139` 离线复跑（三个上游节点与 jsDelivr 都改指 `127.0.0.1:9`，本机必然 `connection refused`；2026-12-12 实测）：修复前 `fails` 为空 → `sys.exit(1 if fails else 0)` → `rc=0`，报告里 16 条结构性 `PASS`、`FAIL=0` |
| 根因 | 第三十七轮的三态契约只落在 `144` 与 `135`，源头 `139` 和四个下游没跟。它们的 SKIP 分支从来只写标记行、不写退出码 —— 标记行是给人看的，`135` 看的是 `rc`。同一族病的第五例，仍是「门禁只验证它看得见的东西」 |
| 修复 | 五个脚本统一 `SKIP_EXIT = 3`（与 `135` 的 `SKIP_RC` 同值）：`139` 在 `not up_ok` 时打印 `ROUND20_SKIPPED=1` 并以 3 退出，报告照写；`140` / `141` / `145` / `147` 的「状态=上游不可测」分支把 `sys.exit(0)` 改成 `sys.exit(SKIP_EXIT)`；`148` 的假态断言改为要求 `rc == 3`，并加一条源码级防回归（「打标记行 + exit 0」的旧写法必须不存在） |
| 验证 | 新增 `158`（57 项）：A 段用真 `evaluate` / `failures` / `skipped` 证明「rc=0 + SKIP 行」在套件眼里就是绿、连 `SUITE_SKIP_ITEM` 都进不去；B 段把 `139` 的三个节点与 jsDelivr 改指本机不可达端口真跑一次，必须 `rc=3` + 标记行 + 报告里仍有 ≥10 条结构性 PASS；C 段伪造「状态=上游不可测」的 139 报告，四个下游必须各自 `rc=3` + 标记行（跑完恢复原报告）；D 段核对五处 `SKIP_EXIT`、`148` 的断言与注册 |

边界：只有「脚本的主题轴整段没验」才退 3。局部跳过仍退 0 —— `136` 的 19 条上游对账
嵌在 153 条里、`145` 在 jsDelivr 不可测时只跳过差值断言，这些脚本的主体验过了，
逐条 `SKIP` 已经留痕。

### 缺陷二：`39` / `134` / `139` 把「44 组」当不变量，而 44 是数错值

| 项 | 内容 |
|---|---|
| 现象 | 同一次套件运行里，`144` 印「支付宝 26 组」，`39` / `134` / `139` 印「支付宝 44 组实测未变 PASS」。两句话互相矛盾，人读到不知道该信哪个 |
| 证据 | README 现状区（第一个带日期的章节之前）里「44 组」出现 **0** 次，全文出现 12 次，全在带日期的历史章节里 —— 这条断言成立，靠的是「历史里还留着错误数字的原文」。把历史里的 44 全换成 26、其余一字不改（2026-12-12 实测，`159` 的 A 段）：旧判据立刻 `FAIL`，而文档其实一个字都没错 |
| 根因 | 44 不是观测值：第三十四轮查出 `127` / `144` 数「组」时把 rule 自带的 `name` 也数成组，支付宝 26 组被数成 44。那一轮改了文档与 `144`，「本仓库不变量」这三处共用的表达式没动 —— 于是门禁把**一个已被证伪的数字**钉成了不变量 |
| 修复 | 三处都改成与组数无关的结构判据：只查「支付宝必关组的排障证据」（`全屏广告-弹窗广告` / `组数`）在不在，具体组数交给 `144` 对账（它测的是活的上游） |
| 验证 | 新增 `159`（28 项）：A 段在真 README 与「历史清理后」副本上分别跑新旧表达式（旧：真绿、副本红；新：两份都绿），并断言现状区写的组数是 26；B 段核对三处源码已无旧字面量；C 段删掉排障证据，新判据必须判红（非恒真） |

### 缺陷三：`145` 的「防恒真注入」自己空转了，而没人检查它改没改文本

| 项 | 内容 |
|---|---|
| 现象 | `145` 用「把旧值塞回同一份文档，判据必须 FAIL」证明自己不是恒真。本轮刷文档后这条断言报「未抓到」——看着像判据漏了，实际是**注入压根没发生** |
| 证据 | 旧注入是两条字面替换：`replace(str(OFFICIAL), "1406887")` + `replace("差 N B", "少 471 B")`。交付文档现在写的是「这次是 1420551 B、比上游少 1267 B（滞后）」，官方字节数与「差 N B」两个锚点都不在 → 两次 `replace` 都静默 no-op，`injected == old_html`。2026-12-12 实测（`160` 的 A 段）：同一段文本上旧注入文本不变、新注入同时改掉字节数与差值；而在「锚点齐全」的老写法上旧注入是有效的 —— 它只是**看措辞**，换个说法就悄悄失效 |
| 根因 | 这条断言与它要保护的判据一样，只在「文本真的变了」的时候才有意义，而它从来没检查过这件事。同一族病的第六例：这次的「看不见」是「变异没生效」——比空报告、跳过、无日期更隐蔽，因为报告里那行字看起来完全正常 |
| 修复 | 注入改成按 token 走（`(?<!\d)\d{7}(?!\d)` → `1406887`，差值 token → `471`），并显式断言 `injected != old_html`；HEAD 注入同样加了自检 |
| 验证 | 新增 `160`（18 项）：A 段用合成文本证明「锚点不在 → 旧注入空转 / 新注入生效」，并用「锚点齐全」的旧写法证明它不是恒空转（只随措辞失效）；B 段在真上手卡片与真转发文案上验证新注入都改得动；C 段核对 `145` 代码里自检在、旧字面量已移除（注释中的对照原文不算残留）；D 段真跑 `145` 必须 `rc=0` 且报告里没有「未抓到」 |

### 本轮实测

上游 `v658` → **`v659` / 1421818 B**（+1267 B）。`xget` / `gkd-subscription-667.pages.dev` /
`raw.githubusercontent.com` 三条均 `200`、sha256 同为 `43831d26…`；
`cdn.jsdelivr.net` 仍停在 1420551 B，与官方 **差 1267 B（滞后，第 10 次翻转）**。

分类 **11 个**（仅「开屏广告」默认开启）、支付宝 **26 组**、本包 **7 组**
（key 1 / 10 / 11 / 12 / 13 / 14 / 15）、本仓库自带 4 个规则组（key 100–103），
「必须关闭」表 3 行的「组号 + 组名」与 2026-12-12 实测逐对相同。

> 本轮**没有**改任何 `matches` / 组参数，`version` 仍 13。

## 第三十九轮：上游升一版，四条回归一起假红（2026-12-13，规则内容未改）

这一轮没有一条缺陷影响去广告效果 —— 四条全在「门禁自己」身上。触发点是一次普通的
上游升版（`v659` → `v661`、支付宝 26 → 27 组）：当天先跑一遍**原有的 33 个脚本**
（加 `39` 共 34 条命令），跑出 **10 红**，其中 3 红是**假红**（文档没跟进 ≠ 判据坏了）、
1 红是**门禁自己钉了数字**，剩下 6 红才是真信号：该刷快照了。这个比例本身就是缺陷 ——
一个需要人逐条甄别的告警面板，等于没有告警。

修完之后套件扩到 **37 个脚本 / 1766 项全绿**（`SUITE_FAILED=0`、`SUITE_SKIPPED=0`）。

### 缺陷一：回归用整脚本的退出码当判据，上游一升版就集体假红

| 项 | 内容 |
|---|---|
| 现象 | `146` / `154` / `160` 都在**当前仓库**上跑一遍真脚本，然后要求它全绿：`146` 要求「当前 README 上新实现判 PASS」、`154` 要求「对照组的 `144` 仍然 `rc=0`」、`160` 要求「`145` 在今天的文档上 `rc=0`」。上游每次升版，这三条就一起红，而报告里写的是「豁免规则坏了 / 变异测试坏了 / 自检把正常文档判红」——全是**门禁自己**的罪名 |
| 证据 | 2026-12-13 上游 `v659` → `v661`、支付宝 26 → 27 组，全套 33 个脚本出现 **10 红**，其中 3 红就是这三条：`154` 报 `对照组：未改动的 README 跑 144 仍然 rc=0（不是恒红） | rc=1`，而 `144` 的表格判据一条都没坏，失败项只有「README 写的支付宝组数等于本轮实测」。`161` 的 A 段把当前 README 的四处措辞回退成 26 组（就是上一版的真实内容），在同一份文档上复现：`rc=1`、失败项仅两条、旧判据判红、新判据判 `STALE` |
| 反向更糟 | 基线红着时 `rc` 恒为非 0，「改坏文档后 `rc≠0`」于是**恒成立**——变异压根没被抓到也照样显示「抓住了」。`161` 的 B 段在过期基线上做一次**判据看不见的**变异（给组名尾巴加一个空格，`144` 的解析会 `strip()` 掉）：`rc=1`、失败项一条不多，旧判据照样报「抓住」，新判据报「没新增失败项」 |
| 根因 | 「当前文档是否等于今天的上游」是 `139` / `144` / `145` 的职责，却被复制成了三条回归的**前提**；而 `rc` 是脚本级聚合，天生分不出「哪一条坏了」。同一族病的第七例：前六例是「看不见的假绿」，这一例是它的镜像——**看得见的假红**，而且比假绿更费人：它把「该刷快照」这一个真信号淹没在三张假的病危通知里 |
| 修复 | `154` 新增 `baseline_verdict()`，按**失败项身份**分 `PASS` / `STALE` / `FAIL` / `SKIP`，并要求每次变异必须**新增基线没有的失败项**才算抓住；`160` 同样按失败项分类；`146` 改成结构判据——新实现剔掉历史区后的版本标记集必须是旧实现的**真子集**（这正是「豁免生效」的判别力，与文档是否已跟进无关） |
| 验证 | 新增 `161`（26 项）：A 段用 26 组夹具跑真 `144`，同一份文档上新旧判据结论相反；B 段用不可见变异证明旧判据此时已无判别力；C 段核对 `146` / `154` / `160` 三处旧写法已移除、新写法已接线；D 段注册与卫生 |

边界：容忍面只到「README 里写的数字与今日实测不符」这一类（组数 / 分类数 / 全局组
排除次数）——**表格结构**（组号 + 组名、正文 N）与任何其它失败项一律照红。
`STALE` 会在报告里留一行 `WARN`，把「为什么这次没红」写出来，不静默。

### 缺陷二：脚本报红，套件却报不出「哪条红」

| 项 | 内容 |
|---|---|
| 现象 | 第三十八轮那次运行的汇总表里，`154` 那一行是 `154_round35_audit.py \| RAN \| 1 \| 27 \| 1 \| `——最后那列本该写「哪条失败」，实际整列为空。同一张表其它行都带着「失败项: …」，只有它没有 |
| 证据 | `135` 的 `parse_result()` 把失败项**只**从被检查脚本自报的 `失败项:` 行取；`154` 的报告结尾写的是 `总结: PASS=27 FAIL=1`，既没有那一行，写法也不在 `parse_result` 认得的两三种汇总格式里（`汇总: N 项检查, 失败 M 项` / `N 个镜像副本, 不一致 M 个`）。于是套件照样数出 `FAIL=1`、照样判 `rc=1`、`SUITE_FAILED` 也照样加一，就是**说不出红在哪**。`162` 的 A 段用这一格的原文复现：旧实现返回的汇总列是空串 |
| 根因 | 诊断信息的完整性被绑在「被检查脚本愿不愿意自报」上。同一族病：又一次「门禁只验证它看得见的东西」——这次看不见的是「失败项」本身，而它恰恰是人唯一会去读的那一列 |
| 修复 | `135` 补两条：认 `总结: PASS=n FAIL=m`（连计数也以自报为准，不再只靠数 `^FAIL ` 行）；没有 `失败项:` 行时从 `<FAIL 标号>` 行反推（最多列 5 条并注明总数），两条都拿不到时明写「无法定位」而不是留空。`154` 同时补上 `失败项:` 行，与其它脚本一致 |
| 验证 | 新增 `162`（18 项）：A 段用三种报告格式跑新旧实现，旧实现在 `154` 的真实格式上汇总列为空、在它认得的老格式上有效（不是恒空，只对另一种写法失明）；B 段新实现三种格式都能定位、老格式一字不改、无失败时不硬凑、自报有失败却无 FAIL 行时明说「无法定位」、9 条失败只列前 5 条并注明总数；C/D 段源码与注册 |

### 缺陷三：同一个数字有四种写法，门禁只锁了加粗那一种

| 项 | 内容 |
|---|---|
| 现象 | 2026-12-13 上游把支付宝组数从 26 改成 27。只把「`支付宝 **27 个规则组**`」那一处改对、其余三处写回 26，**全套 33 个脚本仍然全绿** |
| 证据 | `144` 的判据是 `re.search(r"支付宝 \*\*(\d+) 个规则组\*\*", readme)` —— 只认加粗写法。同一个事实在现状区还写着三次：正文「支付宝那 **N** 组例如：」、引用块「支付宝自己 **N** 组里唯一带「开屏」的是…」、排障表「导入上游订阅（含支付宝 **N** 组）」。`163` 的 A 段造出「加粗处 27、其余三处 26」的夹具：旧判据放行（`rc=0` 时代的那条断言仍是绿的），新判据判红 |
| 根因 | 判据跟着**锚点**走，而不是跟着**含义**走；锚点换个措辞就漏。这是同一族病的第五次复发：34 轮是同一种事实两种口径各算一遍、35 轮是表格组号列整列没校验、36 轮是无日期断言永久豁免、38 轮是注入空转，这一轮是同一数字的其它写法 |
| 修复 | `144` 把四种写法枚举成 `PHRASINGS`（加粗 / 正文 / 引用块 / 排障表），每处都必须等于本轮实测；**缺一处也判红**并写「未找到」——措辞被改掉时需要人来确认没顺手把断言一起删掉。报错逐处点名，不只报「组数不对」 |
| 验证 | 新增 `163`（18 项）：A 段在「加粗对、其余三处错」的夹具上跑真 `144`，必须红且三处全部点名；B 段在真 README 上必须绿（不误伤）；C 段把排障表那句的组数整段删掉，必须报「未找到」；D 段源码与注册 |

### 缺陷四：治「钉数字」的那条回归，自己也钉了一个数字

| 项 | 内容 |
|---|---|
| 现象 | 第三十八轮刚把「44 组」这个被证伪的数字从 `39` / `134` / `139` 里拿掉，另加 `159` 守「现状区不许再出现 44」。可 `159` 里那一行是 `chk(m26.group(1) == "26", …)`——**26 是当天的实测值，不是常量**。2026-12-13 上游 26 → 27，这条断言立刻红，报的是「现状区组数不对」，而文档一个字都没错 |
| 证据 | 本次套件里 `159` 的失败行原文：`FAIL 现状区写的支付宝组数是 26（与第四轮修好的实测口径一致，不是 44） | 27`。`164` 的 A 段把同一份文档和新旧两套判据放在一起：旧判据在「27」上判红、在「26」上判绿（所以它顺风时从来没被质疑）；新判据在「27」上判绿、在「26」上判红 |
| 根因 | 治病的药自己带病：为了守住「不是 44」这条红线，顺手把「等于实测」也写成了字面量。判据一旦钉住某一天的读数，它就只在写下的那一天正确 —— 与第 22 轮「可变量当不变量」是同一个病，第 6 次复发 |
| 修复 | 与**当日实测**对账：从 `144` 的报告里取 `实测=N`（它测的是活的上游），另保留「不是 44」这条与实测无关的红线；取不到实测时走 SKIP（记 WARN，不硬判绿） |
| 验证 | 新增 `164`（16 项）：A 段用真 README 与「上一版 26」两份夹具跑新旧判据，结论正好相反；B 段写回 44 两套判据都必须红（改完仍有牙齿）；C/D 段 SKIP 分支与源码（不再有 `== "26"`） |

### 本轮实测

上游 `v659` → **`v661` / 1422769 B**（+951 B）。`xget` / `gkd-subscription-667.pages.dev` /
`raw.githubusercontent.com` 三条均 `200`、sha256 同为 `a4e860bb…`；
`cdn.jsdelivr.net` 停在 1422702 B（`v660`），与官方 **差 67 B（滞后，第 11 次翻转）**。

分类 **11 个**（仅「开屏广告」默认开启）、支付宝 **27 组**（26 → 27，上游新增一组）、
本包 **7 组**（key 1 / 10 / 11 / 12 / 13 / 14 / 15）、本仓库自带 4 个规则组（key 100–103），
「必须关闭」表 3 行的「组号 + 组名」与 2026-12-13 实测逐对相同。

> 本轮**没有**改任何 `matches` / 组参数，`version` 仍 13。

## 第四十轮：缓存差值被历史记录撑住、同一个数字只校验第一处（2026-12-14，规则内容未改）

这一轮的触发点比上一轮更小：上游版本根本没动（还是 `v661` / 1422769 B），
变的只有 `cdn.jsdelivr.net` 从「落后 67 B」追平到「差 0 B」，外加日期跨了一天。
四条命令报红全是文档过期 —— 也就是说，这一轮没有一条「上游变化」带来的缺陷。
按惯例去翻门禁：在「刷新当日快照」这个动作周围，找到了三处让门禁变哑的地方 ——
同段的历史记录可以顶替当日读数；同一措辞出现第二处时没人管；局部跳过连退出码
都不变（套件总数因此在 1800 / 1801 之间跳动）。

### 缺陷一：当日读数不写差值也判绿 —— 同段的历史时点记录把断言撑住了

| 项 | 内容 |
|---|---|
| 现象 | `139` 的 `snapshot_ok()` 用 `has_num(para, abs(official-jsd))` 在**整段**里找差值；`141` 用「整段含 差 / 少 / 多 + 独立 token」找。可这一段里还印着 jsDelivr 的时点记录：`12-07 又追平（差 0 B）`、`12-13 缓存只到上一版、落后 67 B` |
| 证据 | 2026-12-14 把当日那句「与官方 **差 0 B（已同步）**」整句删掉（历史记录一字不动），跑真 `139` / `141`：`PASS 修复后上游实测段落四项数字全部对齐 \| 当前=True`、`PASS 快照段写明了偏差方向`、`PASS 偏差数字是独立 token`，两者 `rc=0`。当天 67 B 的情形更露骨 —— 历史里就写着「落后 67 B」，删掉当日那句照样绿 |
| 危害 | 当日那行只剩「同为 1422769 B」，读者无法判断缓存是否滞后、差多少；门禁却全绿。这与第二十九轮（日期用子串近似）、第三十九轮（四种措辞只锁一种）同族，这次的漏洞在**作用域**：事实对了、句子错了 |
| 修复 | 新增 `delta_near_cache(para, cache_bytes, delta)`：要求「缓存字节数」与「本轮差值」出现在**同一句**里（按 `。！？\n` 切句，容忍跨行的引用前缀、`**` 加粗、`B` / `字节` 两种单位、差 / 少 / 多三个方向）。`139` 的 `snapshot_ok` 与 `141` 都改调它；`141` 从 `139` 源码 `exec`，不再写第二份实现 |
| 验证 | 新增 `165`（17 项）：A 段对 `delta_near_cache` 做行为测试（同句通过；差值只在另一句不通过；只写「已追平」不通过；加粗 / 空格 / 字节 / 反方向都认；`14227690` 不能顶替 `1422769`）；B 段在真文档上删掉当日差值，跑打补丁的 `139` / `141` 必须判红并点名「本轮差值」；C 段防回退（`139` 不再残留整段差值断言、`141` 不再残留整段找 差 / 少 / 多、`135` 已注册 `165`） |

这条收紧**不改文档写法**：当日读数本来就该写「与官方差 0 B」。它只禁止「靠段内的
历史记录凑数」。

### 缺陷二：同一个数字写了两处，只校验第一处

| 项 | 内容 |
|---|---|
| 现象 | `144` 的 B 段全部用 `re.search(...)` 取**第一个**匹配：`m_cat`（N 个分类）、`m_grp`（支付宝 **N 个规则组**）、`m_zj`（本包共 N 个组）、`m_n`（必须关闭以下 N 组）、`m_gg`（写进 N 个全局组） |
| 证据 | 2026-12-14 在排障表之后再加一处「含支付宝 26 组」和「26 个分类」（第一处仍是 27 / 11），真 `144` 直接 `rc=0`，报告写着 `3 处全部=27`、`分类数 11` |
| 危害 | README 同时告诉读者 27 和 26 —— 照着 26 去订阅里找，找到的是另一组。第三十九轮修的是「一个数字四种写法只锁一种」，这一轮是它的下一层：**一种写法出现多处，只锁第一处** |
| 修复 | ① 用 `139` 的 `history_spans()` / `strip_history()` 划出**现状区**（带日期的轮次章节里合法引用旧值，如第三十四轮复盘写「本包共 8 个组」）；② 每种措辞改成 `all_nums()`，现状区里**所有**出现处都必须等于当日实测，报错时把出现过的值全部列出（`11/26`） |
| 验证 | 新增 `166`（19 项）：A 段核对 `144` 已改用 `all_nums` + `strip_history`，五处旧写法（`m_cat` / `m_grp` / `m_zj` / `m_gg` / `m_n = re.search(`）已移除；B 段在真 README 上 exec `139` 的两个函数，确认现状区保留当前事实（含「含支付宝」）且剔掉带日期章节（不含「第三十九轮」）；C 段端到端：插入重复错误值后 `144` 必须判红，且失败项里列出 `26` |

### 缺陷三：局部跳过只让报告少几条 PASS，退出码仍是 0

| 项 | 内容 |
|---|---|
| 现象 | `139` 的「当日读数 ↔ README 四项数字」整段包在 `if official > 0 and jv == "CONTENT":` 里；jsDelivr 抖动（官方仍可测）时这四条断言**直接不生成**。`141` 同病：`JSD_OK` 为假时只打一行 SKIP，退出码仍是 0 |
| 证据 | 2026-12-14 把 `JSD` 指到 `http://127.0.0.1:9/` 再跑：`139` 得 `rc=0`、PASS 22 → 17、`四项数字全部对齐` 一行不见，套件 `SUITE_SKIPPED=0`。同一天连跑套件，总数在 **1816 / 1817 / 1818** 之间跳动 —— `141` 的差值断言随 jsDelivr ±1，`129` 的节点断言随线路 ±2（不可达节点干脆不生成 PASS/FAIL） |
| 危害 | 价值最高的一段（README 是否仍与当日实测一致）可以整天不执行，面板照样全绿。与第三十七轮 `144`、第三十八轮 `145` 同族：**没检查 = 通过**；这次漏在「条件分支」上 —— 分支不进，断言连生成都不会 |
| 修复 | `139` 打 `SKIP 上游实测段落四项数字对账（…）`、stdout 输出 `ROUND20_SNAPSHOT_SKIPPED=1` 并以 3 退出；`141` 打原有 SKIP 行、输出 `ROUND22_PARTIAL_SKIPPED=1` 并以 3 退出（`135` 本来就把 `rc=3` 记成 SKIP）。`129` 的「节点不可达」仍按既定策略不计缺陷，但补一行 `SKIP 节点 … 本轮不可达（…），该节点的「版本 + 逐字节一致」未验`，让项数变化可解释 |
| 验证 | 新增 `167`（17 项）：A 段把 `JSD` 指向本地死端口，要求 `rc=3` + 标记行 + 显式 SKIP 行 + 该段确实没跑；B 段守不变量 **`rc==0` ⟺ 该段跑过**（正常 PASS 22 > 跳过 17）；C 段用「差 不可测」的伪报告跑 `141`，要求 `rc=3` + `ROUND22_PARTIAL_SKIPPED=1`；D 段防恒真（正常路径不打标记）+ `129` 的 SKIP 行 + 接线 |

修完之后套件扩到 **40 个脚本全绿**（当日 1816 项；`SUITE_FAILED=0`、`SUITE_SKIPPED=0`，
无 `ORPHAN` / `STALE`。项数不钉死：`129` 随线路 ±2、`141` 随 jsDelivr ±1，
两处都会在报告里留 SKIP 行）。三处修复都不改文档写法 —— 它们只是把「已经写在
文档里的事实」和「校验的位置」对齐。

## 第四十一轮：夹具与判据各自写死了「某个时刻的快照」（2026-12-15，规则内容未改）

上游从 `v661` 升到 **`v663` / 1426327 B**（+3558 B，官方三节点 sha256 一致
`fba15b23…`），`cdn.jsdelivr.net` 只停在上一版 **1423318 B**、滞后 **3009 B**。
开跑时 6 红，其中 5 条（`139` / `140` / `141` / `145` / `146`）是快照过期；刷新后
唯一剩下的红是 `167` —— 昨天刚加的回归。顺着它查下去，发现四处「夹具 / 判据
耦合了某一时刻快照（或某个 token 形态）」的缺陷，全在门禁身上，不影响去广告效果。

### 缺陷一：`167` 的伪报告写死了昨天的版本与字节数

| 项 | 内容 |
|---|---|
| 现象 | `167` 的 C 段造了一份伪 139 报告去跑 `141`：`实测结论: 上游 v661 / 官方 1422769 B / jsDelivr 不可测 …`。版本与官方字节数是字面量，不是当轮实测 |
| 证据 | 2026-12-15 上游升到 `v663 / 1426327 B` 后，真 `167` 报 `FAIL 差值不可测 → 141 退 3（修复前是 0） \| rc=1`、`FAIL 141 stdout 带局部 SKIP 标记 \| ROUND22_FAILED=2`。`141` 拿旧数字对账真 README，多报两条：`快照段 7 位字节数只含本轮实测的官方值 \| nums7=['1423318', '1426327'] 本轮 official=1422769`、`快照段标注本轮上游版本 \| v663` |
| 危害 | 回归自己在上游升版当天假红，和第三十九轮那三条「把文档已跟进上游当前提」同族 —— 这次写死快照的是**夹具**，不是判据 |
| 修复 | 新增 `fake_drift_line(skip_report)`：C 段直接从 A 段用真 `139` 代码生成的「jsDelivr 不可测」报告里取 `实测结论:` 行作为伪报告（版本 / 官方字节都是当轮实测）；A 段走的不是该分支（上游整体不可达）时 C 段显式 SKIP。`167` 内加源码断言：不再出现把 `实测结论: 上游 v…` 当字面量写进伪报告的写法 |
| 验证 | `167` 的 C 段现要求 `rc=3` + `ROUND22_PARTIAL_SKIPPED=1` + 显式 SKIP 行；新增 `168` 的 A 段：从 `167` 源码取出 `fake_drift_line()` 做行为测试（`v999 / 8888888` 原样透传、缺结论行返回空串）+ 端到端 `167` rc=0 |

### 缺陷二：jsDelivr 一抖，`141` 把带着当日缓存读数的正确文档判红

| 项 | 内容 |
|---|---|
| 现象 | `141` 的「`JSD_OK` 为假」分支注释写着「只能核对官方值，缓存值不参与核对，显式 SKIP」，实现却是 `chk(nums7 <= {str(OFFICIAL)})` —— 无条件断言段内不得出现第二个 7 位字节数 |
| 证据 | 2026-12-15 把 `139` 的 `JSD` 指到 `http://127.0.0.1:9/` 取到当轮跳过报告（`v663 / 官方 1426327 B / jsDelivr 不可测`），用它跑真 `141`：`rc=1`、`FAIL 快照段 7 位字节数只含本轮实测的官方值（jsDelivr 不可测，缓存值不参与核对） \| nums7=['1423318', '1426327'] 本轮 official=1426327` —— 而 README 里 1423318 是当天稍早缓存可测时合法写入的读数。此前一直没暴露，只因 12-14 追平日两个字节数相等 |
| 危害 | 缓存节点偶发超时（每天都会遇到）时，门禁把一份完全正确的文档判红，并把 `139` 已正确标成 SKIP 的部分跳过重新拖成失败（`SUITE_FAILED` 上升）|
| 修复 | 该分支只 `chk(str(OFFICIAL) in nums7)`（可核对的那一项）；其余 7 位数字 `extra7` 非空时打显式 `SKIP 快照段其余 7 位字节数无法核对（…）` 并置 `PARTIAL[0] = True`（rc=3）；`extra7` 为空时仍断言只含官方值 |
| 验证 | `168` 的 B 段：真 139 跳过报告 + 正确文档 → `141` rc=3、`ROUND22_PARTIAL_SKIPPED=1`、无 FAIL、显式 SKIP 行、官方值那条仍 PASS；防恒真：把 README 官方字节数改错 1 B → rc=1 且该条 FAIL 点名 |

### 缺陷三：`165` 的夹具正则只认「追平」句式，滞后日直接崩成 STALE

| 项 | 内容 |
|---|---|
| 现象 | `165` 的 B 段用 `> 同为 \*\*\d+ B\*\*)，与官方 \*\*差 …` 定位要删的差值子句 —— 只匹配 jsDelivr 与官方同长的「同为 **X B**」写法 |
| 证据 | 2026-12-15 快照句是滞后写法 `> 为 **1423318 B**，与官方 **差 3009 B（滞后）**。`，正则不匹配 → `FIX_README` 没写出 → 打补丁的 `139` 一开场 `FileNotFoundError: r40_165_*` 崩溃、不写报告；套件对这一行只能报 `SUITE_FAIL_ITEM: 165 … 结果文件早于本轮启动时间… STALE 结果文件 mtime=08:01:42 早于本轮启动 08:16:09`，真正的失败原因被吞掉 |
| 危害 | 回归在滞后日（一半以上的日子）自行崩溃，旧报告被套件当成 STALE 假红；即使人去看报告也停在上一轮的 `PASS=17 FAIL=0`，完全误导 |
| 修复 | 先按锚点切出当日读数段，用与句式无关的正则 `，与官方 \*\*差 \d+ B（[^）]*）\*\*` 定位唯一差值子句，只删该子句（历史时点记录留在段内）；`len(matches) != 1` 或夹具文件缺失时显式 FAIL/SKIP 并跳过后端；读 patched `139` / `141` 报告前先 `os.path.exists`，缺失时直接 FAIL 写出 stderr 摘要，不再抛异常 |
| 验证 | `165` 重跑：滞后日 17 项全绿（删掉差值后 `139` 判红、`141` 点名「本轮差值」）；`168` 的 C 段核对该正则同时对滞后句与追平句各命中 1 次、报告存在性前置判断与短路条件 |

### 缺陷四：纯数字的 7 位短 SHA 被 `145` 当成「字节数残留」

| 项 | 内容 |
|---|---|
| 现象 | 本轮第二个文档提交后 HEAD 是 **`8829883`** —— 7 位且**纯数字**。`145` 的 `all_bytes()` 用 `(?<!\d)(\d{7})(?!\d)` 从两份交付文档里抽「字节数」，短 SHA 也被抽出来 |
| 证据 | `145` 判红：`FAIL 上手卡片 的字节数 / 版本 / 差值 / 日期 / HEAD 与实测一致 \| 残留非本轮字节数 [8829883]（本轮允许 [1423318, 1426327]）`，转发文案同一条；两份文档的字节数、版本、日期、HEAD 全都正确。此前所有短 SHA 都含字母，所以该碰撞从未暴露 |
| 危害 | 交付文档完全正确却判红，且失败原因「残留非本轮的字节数」会把维护者引去检查数字。这是「判据按 token 形态抽数」的漏洞：把 7 位数字都当字节数，却没排除同样是 7 位数字的 HEAD |
| 修复 | `all_bytes(t)` 先 `t.replace(HEAD, "")` 剔除当前 HEAD 再抽数字；`if HEAD and HEAD not in t` 的「必须标注当前 HEAD」检查与注入旧 HEAD `03dbb8b` 的防恒真用例都保留不动 |
| 验证 | 新增 `169`（14 项）：A 段复现旧实现把 8829883 抽成字节数、新实现只剩真实字节数；含字母短 SHA `39d5882` 不受影响；别的 7 位数字（9999999）仍会被抓（没放宽判据）；B 段两份真文档 HEAD 不在字节数集合里且确实标注了 HEAD；C 段源码核对 + 端到端 `145` rc=0、无失败项 |

修完之后套件扩到 **42 个脚本**（`SUITE_FAILED=0`、`SUITE_SKIPPED=0`、无 `ORPHAN` /
`STALE` 时全绿；总项数不钉死：`129` 随线路 ±2、`141` 随 jsDelivr ±1，jsDelivr 抖动时
`165` / `167` / `168` 会按三态记 SKIP 而不是假红）。四处修复都不改规则本体、
不改文档事实的写法 —— 只让夹具和判据跟着当轮实测走。

## 第四十二轮：残缺的 200 被当内容缺陷、两处「没验」仍报绿（2026-12-16，规则内容未改）

上游从 `v663` 升到 **`v664` / 1427777 B**（+1450 B，官方三节点 sha256 一致
`159ab09e…`），`cdn.jsdelivr.net` 本轮追平（同为 1427777 B，差 0 B）。
开跑时 11 红，大多数是「上游已经 v664 而快照还是昨天」与线路抖动下的三态连锁；
刷新快照后，查出一处真缺陷和几处门禁漏洞，全在审计脚本身上，不影响去广告效果。

### 缺陷一：`139`/`136` 丢掉 curl 退出码，残缺的 200 被当成「内容不一致」

| 项 | 内容 |
|---|---|
| 现象 | `139` 的 `curl_probe()` 只看 `-w` 打出的 `http_code size_download`，不看 curl 的退出码；curl 因超时 / 传输中断非 0 退出时 `-w` 仍可能打出 `200` 和已收到的残缺字节数。`136` 的 `curl_fetch()` 同源代码：`code == "200" and body` 就返回 |
| 证据 | 2026-12-16 08:0x 实测：官方 1427777 B / v664，raw 节点一次只下到 **1027072 B**（72%，头部 `version: 664` 仍可解析）而 curl 已非 0 退出。`139` 判 `FAIL 官方 raw 节点可用时内容与实测一致 \| raw=200/1027072/v664; xget=000/0/vNone; pages.dev=000/0/vNone`、`FAIL 所有返回 200 的上游节点内容均与官方一致 \| raw=1027072/v664` 两条，同轮 xget / pages.dev 都是 000（本机线路抖动）。1027072 B 还能通过 `136` 的 >1 MB 内容验收，被当成上游实测喂给对账 |
| 危害 | 一次没下完的传输被写成「上游节点内容不一致」的缺陷，把维护者引去查根本不存在的上游篡改；更糟的是截断内容在 `136` 里能过验收，之后的数字对账全是错的 |
| 修复 | `139` 的 `curl_probe()` 与 `136` 的 `curl_fetch()` 检查 `p.returncode`：非 0 时删掉残缺文件、按 `("000", 0)` / `("000", b"")`（没取到）处理；`139` 的 curl 超时从 60 s 收到 25 s、connect-timeout 8 s、重试间隔 1.5 s、`curl_measure` 默认 2 次（单跑 139 从 2m24s 降到 1 分钟内）。`node_consistent()` 判据不变：完整 200 但字节 / 版本不符仍判红 |
| 验证 | 新增 `170`（22 项）：伪 curl rc=28 + `200 1027072` → `("000", 0)` 且残片被删；rc=18 / 35 / 56 同样；rc=0 + `200 1427777` 原样放行；429/17 保留真实状态码；`136` 的 `curl_fetch` 同法；`node_consistent` 的 000 不判红、200 不符仍红；`139` 仍保留 `return code, size`（141 的源码判据依赖） |

### 缺陷二：`136` / `127` 在「上游本轮没测到」时仍以 0 退出 —— 三态契约漏网

| 项 | 内容 |
|---|---|
| 现象 | 第三十七/三十八轮给 `139` / `140` / `141` / `145` / `147` 落了「rc=3 = 本轮没验」的三态，但 `136` 与 `127` 没跟上：`136` 上游整轮取不到时对账断言逐条 SKIP、其余本地断言照常 PASS，最后 `sys.exit(1 if fails else 0)` → rc=0；`127` 三节点全瞬时不可用（或退回本地过期缓存）时打一行 WARN 后照样 rc=0 |
| 证据 | 2026-12-16 早间三节点同时 000：`136` 报告 `skip=19` 却 rc=0；`127` 报告 `WARN 三个节点本轮全部瞬时不可用` 但仍 rc=0。`135` 套件把它们当全绿，`SUITE_SKIP_ITEM` 里没有它们 —— 和第三十七轮修掉的「没检查 = 通过」是同一个洞 |
| 危害 | 上游整轮不可达（或只用过期缓存）的那一轮，面板显示「全部通过」，实际「文档 ↔ 当日实测」一条都没验；与 `139`/`141` 同型，属于「没验」伪装成「验过且绿」 |
| 修复 | `136`：`SKIPPED` 非空且无失败 → 打印 `ROUND19_PARTIAL_SKIPPED=1` 并 `sys.exit(3)`；`127`：退回过期缓存或三节点瞬时不可用且无失败 → 打印 `UPSTREAM_PROBE_PARTIAL_SKIPPED=1` 并 `sys.exit(3)`。两者都是真失败仍先退 1 |
| 验证 | 新增 `171`（18 项）：把两脚本的端点全改指本地死端口 `http://127.0.0.1:9/` 跑副本 —— `136` rc=3 + `ROUND19_PARTIAL_SKIPPED=1` + `skip=19` 无 FAIL；`127` rc=3 + `UPSTREAM_PROBE_PARTIAL_SKIPPED=1` 无 FAIL；源码断言真失败先退 1、不再用 `sys.exit(1 if fails else 0)` |

### 缺陷三：追平日夹具只改了一处数字、`169` 把 `145` 的三态撤退当成失败

| 项 | 内容 |
|---|---|
| 现象 | (a) 追平日 README 快照段里「同为 **1427777 B**」出现两处（三条节点均 + 与官方差 0）；`168` 的防恒真夹具 `cur.replace("同为 **OFF B**", …, 1)` 只改第一处，第二处仍是官方值 → `141` 照判「官方值在段内」通过（rc=0），而 `168` 断言它必须判红 → 假红。同段还断言 `141` 报告必有「SKIP 快照段其余 7 位字节数无法核对」，可追平日段内没有额外字节数（`extra7` 为空），`141` 走的是严格子集断言，本来就不打 SKIP 行 → 第二条假红。(b) `169` 用 `"上游 不可测" in t[:2000]` 猜 `145` 是否因上游不可用跳过，而 `145` 的报告写的是「上游整体不可测」（多个「整体」），永远匹配不上 |
| 证据 | 2026-12-16（追平日）跑 `168`：`rc=1`、`FAIL 显式 SKIP 行说明是哪几个字节数无法核对`、`FAIL 防恒真：官方字节数写错时该判据判红（不是永远 SKIP） \| rc=3 []`；同日上午 `145` 因上游不可测按三态退 3，`169` 报 `FAIL 145 在当前纯数字 HEAD 下 rc=0、无失败项 \| rc=3 []` |
| 危害 | 夹具在「追平日」（约一半的日子）自身失效，把正确的文档 / `141` 判成假红；`169` 在 `145` 三态跳过的日子假红，标题还写着「纯数字 HEAD」。与第三十八轮 `159` 同型：回归的判据被当天的缓存状态绑住 |
| 修复 | `168` 的 `mut` 去掉 `count=1`：改掉段内所有「同为 OFF B」并断言旧值清零；「显式 SKIP 行」断言条件化：有 SKIP 行、或 `141` 走了「只含本轮实测的官方值」严格子集断言均可。`169` 改为 `p.returncode == 3` 直接 SKIP 那条断言（三态撤退不是失败），保留原「上游 不可测」分支 |
| 验证 | 新增 `172`（11 项）：追平日复现旧 `replace(..., 1)` 后段内仍留 OFF；源码接线；真跑 `168` rc=0、27 项；真跑 `169` rc=0、无失败项 |

修完之后套件扩到 **45 个脚本**（`SUITE_FAILED=0`、`SUITE_SKIPPED=0`、无 `ORPHAN` /
`STALE` 时全绿；总项数仍不钉死：`129` 随线路 ±2、`141` 随 jsDelivr ±1，jsDelivr 抖动时
`165` / `167` / `168` 会按三态记 SKIP 而不是假红）。三处修复都不改规则本体、
不改文档事实的写法 —— 只让夹具和判据跟着当轮实测走。

## 第四十三轮：残缺下载又被当成完整内容、限流页被当成「不是 HTML」（2026-12-17，规则内容未改）

上游从 `v664` 升到 **`v666` / 1431101 B**（+3324 B，官方三节点 sha256 一致
`c99bac93…`），`cdn.jsdelivr.net` 只到 `v665` / **1430725 B**、滞后 **376 B**。
开跑时 9 红，全部是「上游已升版而快照还是昨天」与镜像未同步的连锁；刷新快照后
套件 0 红，另查出三处门禁缺陷（都在审计脚本 / 回归夹具里，规则本体未动）。

### 缺陷一：`144` 的 `curl_get()` 丢掉 curl 退出码，截断的 200 被当完整下载

| 项 | 内容 |
|---|---|
| 现象 | `144` 的 `curl_get()` 只看 `-w` 的 `200 <size_download>`，不检查 `p.returncode`。传输中断时 curl 退 28 / 18 / 56，但 `-w` 仍可能打出 `200` 和已收到的字节数；只要残缺体 > 1 MB（`int(parts[1]) > 1000000`）就当成完整下载返回 |
| 危害 | `profile()` 在截断的 JSON5 上解析出偏少的分类 / 组数，拿它去和 README 对账 → 把「没下完」报成「README 写错组数」的一串 FAIL；截断点靠后时还会静默拿不完整内容对账 |
| 证据 | 2026-12-17 夹具复现：伪 curl `rc=28` + stdout `200 1431101` + 1.1 MB 残缺文件，旧实现返回 `("200", 1431101)` 并接受；与第四十二轮 `139` / `136` 同源（同轮线路确实多次出现 `rc=35` / 超时） |
| 修复 | `curl_get()` 检查 `p.returncode != 0`：删掉残缺文件、继续重试（间隔 1.5 s），全部失败返回 `("000", 0)`；`rc=0` + `200` + >1 MB 的原有接受条件不变 |
| 验证 | 新增 `173`（12 项）：rc=28 残缺 200 → `("000", 0)` 且残片被清；rc=18 / 35 / 56 同样；rc=0 + `200 1431101` 照常放行；429 / 小文件仍不接受；防恒真复现旧实现确实返回 `200/1431101`；源码检查 `p.returncode != 0` 与清残片接线 |

### 缺陷二：`130` 的 blob 分支把 429 / 5xx 噪声页判成「文件页不是 HTML」

| 项 | 内容 |
|---|---|
| 现象 | `130` 的 blob 分支只有 `rc != 0 / 空体 / http=000` 走「不可达」，其它一律断言页面以 `<!DOCTYPE html>` 开头。公共节点对 github.com 网页返回 `429 / 17 B` 限流页或 5xx 错误页时，会落进「不是 HTML」分支判 FAIL |
| 危害 | 与同一脚本 `classify()` 明写的「429 / 5xx 不计内容缺陷」口径直接冲突：一次限流就报「GitHub 网页不是 HTML」假缺陷，把读者引去查根因证据（blob 页 HTML）是否失效 |
| 证据 | 2026-12-17 夹具：旧分支对 `(rc=0, http=429, b"Too Many Requests")` 返回 False（判 FAIL），而同文件 `classify(0, "429", ...)` 返回 `THROTTLED` |
| 修复 | 抽出 `blob_page_verdict()`：`rc!=0 / 空体 / 000 / 429 / 5xx` → `UNREACHABLE`（不计缺陷）；其它 4xx → `HTTP_ERROR`（真缺陷，不放过死链）；200 且 `<!DOCTYPE html>` → `HTML_OK`；200 非 HTML → `NOT_HTML` |
| 验证 | 新增 `174`（16 项）：六类输入行为测试；旧分支在 429 上判 FAIL 的防恒真复现；复制 `130` 换可控 `fetch()` 端到端：blob 429 时 rc=0 无 FAIL，blob 200 非 HTML 仍 rc=1（没放宽真判据） |

### 缺陷三：`161` / `163` / `166` 的夹具把支付宝组数写死成 27 / 26

| 项 | 内容 |
|---|---|
| 现象 | 三条「治钉死数字」的回归自己又把当前组数写死：`161` 的 `STALE_MAP` 写死 `27→26`；`163` 的 `MUT` 写死 `27→26`、断言写死 `"26≠27"`、夹具 C 写死 `含支付宝 27 组`；`166` 注入写死 `含支付宝 26 组` / `26 个分类`，计数断言写死 `cur.count("含支付宝 27 组")` |
| 危害 | 上游组数一变（README 合法跟进到 28 的第二天），`27→26` 的 replace 全部落空：`161` 的 `stale == readme` → 第一条「夹具：当前 README 能整体回退成上一版快照」直接 FAIL；`163` 夹具 A / C 建不出来；`166` 注入计数断言 FAIL。把「该刷文档」误报成「判据坏了」——与第四十一/四十二轮修掉的 `167`/`168`/`169` 同族 |
| 证据 | 2026-12-17 合成「下一版 README」（现状区四处组数整体推进到 28）跑副本：新代码的夹具标签 PASS（161 组数 `28→27`、163 夹具 A「三处回退成 27、加粗仍是 28」、166 注入上一版组数 27 且计数通过）；旧代码在 28 上 replace 无一处命中 |
| 修复 | 三条都改为从当前 README 读出当前组数 `N_CUR`（`166` 另读分类数），夹具目标 / 注入值 / 失败项点名取 `N_CUR - 1`（分类取另一档），断言文案由实际数字生成；不再出现写死的 27 / 26 |
| 验证 | 新增 `175`（16 项）：源码无 27/26 字面量（去掉 docstring / 注释后）；合成 28 组 README 下跑 161/163/166 副本，各自的夹具标签 PASS（161 旧代码必 FAIL「整体回退成上一版快照」）；163 夹具 C 在 144 因上游不可达走三态时显式 SKIP；接线检查 |

修完之后套件扩到 **48 个脚本**（`SUITE_FAILED=0`、`SUITE_SKIPPED=0`、无 `ORPHAN` /
`STALE` 时全绿；总项数仍不钉死：`129` 随线路 ±2、`141` 随 jsDelivr ±1，jsDelivr 抖动时
`165` / `167` / `168` 会按三态记 SKIP 而不是假红）。三处修复都不改规则本体、
不改文档事实的写法 —— 只让下载判定、限流分类与夹具跟着当轮实测走。

## 第四十四轮：404 被当限流、跳过被当判据坏了、夹具被脏工作区带红、版本号被钉死（2026-12-18，规则内容未改）

上游从 `v666` 升到 **`v667` / 1432552 B**（+1451 B，官方节点 sha256 一致
`dcd0390d…`），`cdn.jsdelivr.net` 只到 `v666` / **1431101 B**、滞后 **1451 B**。
本轮开跑时 9 红全是「上游已升版而快照还是昨天」与镜像未同步；刷新快照后套件
0 红，另查出四处门禁缺陷（都在审计脚本 / 回归夹具里，规则本体未动）。

### 缺陷一：`129` 把 404 失效链接记成「限流」、429 不计入节点失败、全不可达仍 rc=0

| 项 | 内容 |
|---|---|
| 现象 | `129` 只认「HTTP 200 且解析出版本」为有效，其余一律归入「THROTTLED 限流」不计缺陷；一条返回 `404 / 14 B` 的失效链接会被当成线路限流放过。同时 429 没计入节点失败，五个主节点全被限流、`xget` 也取不到时门禁归因为 `xget` 单独故障；全节点不可达时脚本仍以 `0` 退出 |
| 危害 | 上游删链 / 改路径（404）这一最需要报的红被伪装成「今天网络不好」；限流日整段发布校验以 rc=0 静默通过，与 `136`/`144` 的三态撤退契约不一致 |
| 证据 | 2026-12-18 夹具：旧四参门禁对 404 节点判 THROTTLE；六条链接全 404 时旧逻辑 rc=0 且零 FAIL；全节点不可达旧逻辑同样 rc=0 且报告为空绿 |
| 修复 | 抽出 `node_verdict()` / `xget_gate_verdict()`：`403 / 404 / 410` → `DENIED`（链接失效，计缺陷）；`429 / 5xx / 超时 / 空体` → `TRANSIENT`（不计缺陷）；`curl rc!=0 / 000` → `UNREACHABLE`。全不可达判 `SKIP` 并 `sys.exit(3)` + `RELEASE_PARTIAL_SKIPPED=1`；同轮多主机瞬时不可用判 `LOCAL_OUTAGE`（不赖 `xget`） |
| 验证 | 新增 `176`（33 项）：节点七种输入行为、`xget` 门禁五种输入、六条链接全 404 → rc=1 且点名「链接失效，不是限流」、全不可达 rc=3、限流日 rc=3、升到 v14 的订阅副本仍 rc=0（修前被 `lv == 13` 钉死判红）、防恒真复现旧逻辑 404 落入限流分支 |

### 缺陷二：`156` 把 `145` 的「本轮跳过」（rc=3）当成了「判据坏了」

| 项 | 内容 |
|---|---|
| 现象 | `156` 跑完 `145` 后只看输出里有没有「无日期实测断言未命中」，`145` 因上游不可达以 rc=3 跳过（没有产出任何判断）时，`156` 打出一条 FAIL「红的正是无日期判据 | 未命中」并以 1 退出 |
| 危害 | `145` 的跳过是设计好的三态撤退，`156` 把它读成「`145` 坏了」→ 线路不通的日子套件凭空多一条假红，把读者引去查本来就正确的时间戳判据 |
| 证据 | 2026-12-18 夹具：假 `145` 以 rc=3 退出且带 SKIP 行时，旧 `156` rc=1、FAIL 1 项 |
| 修复 | `145` rc=3 时置 `D_SKIPPED`、打印显式 `SKIP` 行与 `ROUND36_PARTIAL_SKIPPED=1`、以 3 退出；真失败仍先退 1；rc=3 但没有 SKIP 行（异常退出）仍判红 |
| 验证 | 新增 `177`（11 项）：rc=3 + SKIP 行 → 156 rc=3、无 FAIL 行；rc=1 且命中判据 → 仍通过；rc=1 但红的是别的判据 → 仍判红；rc=3 无 SKIP 行 → 仍判红；源码顺序检查（先真失败后退 3） |

### 缺陷三：`171` 的 `136` 夹具被工作区里无关的脏文件带红

| 项 | 内容 |
|---|---|
| 现象 | `171` 复制 `136` 做「上游不可达 rc=3」夹具时，`136` 内部有一条「`git status --short` 必须为空」的卫生断言；工作区里只要有一个未跟踪临时文件（本轮是 `r44_178_dirty.tmp`），夹具就跑出 FAIL、rc=1，`171` 的主题（rc=3）整个没验到 |
| 危害 | 脏工作区（例如正在刷新 README 快照、或上一轮遗留的 tmp）会把 `171` 带红，看起来像三态回归失效；同类问题在第四十二轮修过 `136` 的落盘路径，这次是工作区状态泄漏进夹具 |
| 证据 | 2026-12-18 夹具：放置 `r44_178_dirty.tmp` 后，原样 `136` 副本唯一 FAIL 就是 `git status --short 为空`，rc=1 而非 3 |
| 修复 | `171` 在副本里把 `136` 的干净断言中和掉，并断言替换真的生效（防止夹具静默失效）；同时 `171` 带自清理，只删自己前缀的临时脏文件 |
| 验证 | 新增 `178`（10 项）：源码接线检查、脏树下修好的 `171` rc=0 无 FAIL、原样 `136` 副本复现脏树 FAIL、清理复查 |

### 缺陷四：本地订阅 `version: 13` 被钉死在多处断言里

| 项 | 内容 |
|---|---|
| 现象 | `39` / `128` / `132` / `134` / `136` / `139` / `129` 都把「订阅必须是 version 13」「README 必须写 `version: 13`」写成字面量断言 |
| 危害 | 下次本地规则升到 `version: 14`（哪怕只是因为上游升版跟着升）时，七条审计同时误红，把「该同步文档」报成「门禁废了」——与第四十一到四十三轮修的钉死数字同族 |
| 证据 | 2026-12-18 夹具：把仓库副本的订阅与 README 同步升到 v14 并提交，旧断言在六条审计上全部判红（`129` 的 `lv == 13` 也把合法升版判 STALE） |
| 修复 | 七条改为从当前订阅 / README 动态解析出版本号做比较；`129` 的版本断言改为结构判据「可解析为正整数、不钉死当前版本号」 |
| 验证 | 新增 `179`（20 项）：源码不再含 `version: 13` / `lv == 13` 断言；v14 副本仓库上 `39`/`128`/`132`/`136` 均 rc=0 无 FAIL，`134`/`139` 无 FAIL（网络类允许 rc=3） |

修完之后套件扩到 **52 个脚本**（`SUITE_FAILED=0`、`SUITE_SKIPPED=0`、无 `ORPHAN` /
`STALE` 时全绿；总项数仍不钉死：`129` 随线路 ±2、`141` 随 jsDelivr ±1，jsDelivr 抖动时
`165` / `167` / `168` 会按三态记 SKIP 而不是假红）。四处修复都不改规则本体、
不改文档事实的写法 —— 只让节点判定、跳过语义、夹具与版本断言跟着当轮实测走。

## 第四十五轮：残留的上游副本被当成本轮实测、全节点噪声仍报绿（2026-12-30，规则内容未改）

上游从 `v667` 升到 **`v673` / 1445414 B**（+12862 B，sha256 一致
`bb0b0583…`）。`cdn.jsdelivr.net` 本轮在滞后（**1441111 B**、差 **4303 B**）与
追平（差 0 B）之间来回翻转 —— 同一天内「追平 ↔ 滞后」多次翻转。
本轮刷新快照后另查出两处门禁缺陷（都在审计脚本里，规则本体未动）。

### 缺陷一：`136` 的 `ensure_upstream()` 复用盘上残留副本，零次下载却照报「实测」

| 项 | 内容 |
|---|---|
| 现象 | `ensure_upstream()` 开头有一条捷径：盘上已有 `_upstream_r19_raw.json5`（>1 MB 且像订阅）就直接 `decode` 返回，不再下载。本轮基线跑套件时该文件真的以 1.4 MB 残留留在 `_probe`（上一次运行被中断所致） |
| 危害 | 残留副本被当成本轮「实测」结果：上游升版后仍拿旧版本号 / 旧字节数去对账 README，结论静默过期、一次下载都不做。与第二十二轮修掉的 `127`「旧缓存直接复用」同族（缓存静默过期）；另失败分支的 `os.remove(UP_RAW)` 没有 try，删除失败会把脚本直接崩掉 |
| 证据 | 2026-12-30 夹具：残留 `version:600` 的 >1 MB 文件 → 旧实现返回旧内容、下载 0 次 |
| 修复 | `ensure_upstream()` 先清掉任何残留、每次都实时下载；三处 `os.remove(UP_RAW)` 全部包进 try/except |
| 验证 | 新增 `180`（13 项）：旧实现 0 次下载返回旧内容的防恒真复现；修后残留存在时仍触发下载、返回新内容、成功后清副本；全节点失败返回空串且残留被清；源码检查三处 remove 均有 try |

### 缺陷二：`126` / `130` 在全节点网络噪声（000 / 429 / 5xx）时仍 rc=0、无任何 SKIP

| 项 | 内容 |
|---|---|
| 现象 | `126`（第十四轮）与 `130`（第十六轮）在所有下发节点都连不上 / 被限流时，每条节点断言仍是 `chk(True, "网络噪声，不计缺陷")` → 失败 0、退出码 0、报告里没有一行 SKIP |
| 危害 | 交付内容一条都没核对过，套件却记成「验过且绿」、`SUITE_SKIPPED=0`。与第四十二轮修掉的 `136`/`127`、第四十四轮修掉的 `129` 同族（没验 ≠ 通过） |
| 证据 | 2026-12-30 夹具：全节点 `rc=28 / 000 / 0 B` 时旧 `126` / `130` 均 rc=0、零 SKIP 行 |
| 修复 | `130` 新增 `no_content_seen()`；两条脚本在全节点 + blob 页 + 采样均为噪声/限流时打印显式 SKIP 行与 `ROUND14_PARTIAL_SKIPPED=1` / `ROUND16_PARTIAL_SKIPPED=1` 并以 3 退出；拿到任意可判定内容仍 rc=0；真缺陷仍先 rc=1 |
| 验证 | 新增 `181`（18 项）：126 / 130 的噪声夹具 rc=3 + SKIP 行；正常内容 rc=0 无 FAIL；130 blob 非 HTML 仍 rc=1（真缺陷优先于三态）；防夹具未清理 |

修完之后套件扩到 **54 个脚本**（`SUITE_FAILED=0`、`SUITE_SKIPPED=0`、无 `ORPHAN` /
`STALE` 时全绿；总项数仍不钉死：`129` 随线路 ±2、`141` 随 jsDelivr ±1，jsDelivr 抖动时
`165` / `167` / `168` 会按三态记 SKIP 而不是假红）。两处修复都不改规则本体、
不改文档事实的写法 —— 只让上游副本取用与三态撤退跟着当轮实测走。

## 第四十六轮：快照的 sha256 指纹没人核对、退回缓存仍打印「下载成功」（2027-01-01，规则内容未改）

上游从 `v673` 升到 **`v674` / 1457772 B**（+12358 B，sha256 一致
`53e13ac8…`）。`cdn.jsdelivr.net` 本轮仍停在上一版（**1445414 B**、滞后 **12358 B**）。
刷新快照后另查出两处门禁缺陷（都在审计脚本里，规则本体未动）。

### 缺陷一：快照段落的 `sha256 一致（`xxxxxxxx…`）` 前缀从没被任何门禁核对

| 项 | 内容 |
|---|---|
| 现象 | 快照段落印着 `sha256 一致（`53e13ac8…`）`，但 `139` / `140` / `141` / `145` / `146` 都不读这个指纹 |
| 危害 | 升版时改了版本号与字节数却漏改哈希，文档会长期挂着错指纹而全套仍绿；读者拿它去校验会对不上。把 README 快照里的 `53e13ac8…` 改成 `deadbeef…`，四个脚本全部 rc=0 |
| 修复 | `139` 下载官方内容后算 sha256 前 8 位（`official_sha8`），新增 `snapshot_sha_ok()`：快照段落里每一处「sha256 [完全]一致（`8 位十六进制`）」都必须等于实测前缀；无指纹 / 不符 / 多个指纹不一致一律 FAIL（不绑具体哈希值，不钉死快照） |
| 验证 | 新增 `182`（22 项）：单测（一致 / 不符 / 为空 / 旧措辞 / 第二个不同指纹 / 缺指纹 / 缺段落 / 大小写）；端到端——错指纹 README 副本下修后 139 退 1 并点名该条 FAIL，修前同一夹具退 0 全绿（缺陷可复现） |

### 缺陷二：`127` 退回本地缓存时仍打印「PASS 上游订阅下载成功且通过内容验收 | node=cache」

| 项 | 内容 |
|---|---|
| 现象 | 三节点全失败 → `chosen = ("cache", "本地缓存")`，仍走到 `if chosen is not None: chk(True, "上游订阅下载成功且通过内容验收", "node=cache")` |
| 危害 | 本轮一次下载都没成功，报告里却有一条 PASS 声称「下载成功且通过内容验收」（整份脚本虽退 3 记 SKIP，但看报告的人只会看到这条 PASS）。缓存不是下载 |
| 修复 | 「下载成功」PASS 只在真节点（`chosen[0] != "cache"`）时打印；退回缓存时打 `SKIP 下载验收（三个节点本轮全部失败，用的是本地缓存，未实测下载…）` |
| 验证 | 新增 `183`（15 项）：三节点死端口 + 有效缓存夹具 → 修后 rc=3、有 SKIP 行、无「PASS 上游订阅下载成功」；修前同一夹具确实打印该 PASS（缺陷可复现） |

两处修复都不改规则本体、不改文档事实的写法 —— 只让快照指纹与缓存回退的读数跟着当轮实测走。

## 第四十七轮：交付文档的链路判据只查「有的」，不查「该有的」（2027-01-02，规则内容未改）

上游仍是 **`v674` / 1457772 B**（sha256 一致 `53e13ac8…`）；`cdn.jsdelivr.net` 本轮已追平，
同为 **1457772 B**、与官方 **差 0 B**（12-18 滞后 1451 B → 01-01 滞后 12358 B → 01-02 追平）
—— 同一条 `v674` 上缓存滞后与追平再次来回翻转，说明「不能拿缓存核对版本」仍然成立。
快照按追平态刷新后，另查出 `145` 的交付文档链路判据有一组盲区（都在审计脚本里，规则本体未动）。

### 缺陷：`doc_links_verdict()` 只查「出现过的链接是否合规 / 复制按钮指向的 id 是否存在」，不查主链接还在不在、`copySub` 有没有函数定义、复制目标是不是空的

| 项 | 内容 |
|---|---|
| 现象 | 145 的链路判据只做三件事：对文档里**已出现**的链接查域名白名单 / 禁 `/blob/` / 要求 `.json5` 结尾；提到 jsDelivr 的句子必须带否定词；HTML 里 `copySub(` 调用点指向的 `id` 存在且 `<div>` 配平。它从不要求「本仓库的主导入链接必须还在」、不检查被调用的 `copySub` 函数是否仍有定义、也不检查复制目标元素是不是空元素 |
| 危害 | ① 把转发文案第 20 行（主导入链接那一行）整行删掉：`145` / `132` / `152` / `156` / `160` / `169` 六个脚本全部 rc=0，`145` 还打印 `PASS 转发文案 的链接 / 复制按钮 / 标签配平都可用 \| ok` —— 朋友照着文案导入时根本找不到链接。② 把卡片里唯一一段 `<script>…function copySub…</script>` 删掉：`145` 仍 rc=0，三个「复制」按钮点下去只抛 `ReferenceError`，一条链接也复制不出来。③ 把 `<span id="sub">` 的 URL 清空：判据对该输入返回 `[]`（145 只因防恒真注入「没抓到替换目标」才红，不是链路判据抓到的） |
| 修复 | `doc_links_verdict()` 增加三条结构判据（不绑措辞、不钉死文案）：① 两份文档都必须包含本仓库主导入链接 `MAIN_SUB`；② HTML 有 `copySub(` 调用点时必须有 `copySub` 的函数定义（`function copySub(` / `var\|let\|const copySub =` / `window.copySub =` 均认）；③ 每个复制按钮的目标 `id` 元素文本必须非空。`149` 的「正常文档」夹具同步补上函数定义与主链接（真实文档本来就有），`jsDelivr` 否定句用例前置主链接 |
| 验证 | 新增 `184`（26 项）：单测（正常 HTML/文案通过；缺主链接、缺函数定义、`var`/`window` 两种定义写法、空 `id=sub`/`sub2` 目标、`copySub` 调用整体消失、主链接+jsDelivr 否定句）；端到端——修前夹具（文案删主链接 / 卡片删 `<script>`）跑真 145 代码 rc=0 全绿（缺陷可复现），修后同一夹具 rc=1 并点名对应 FAIL 项；真实文档跑修后代码 rc=0（判据不是恒红） |

修复只改审计脚本对交付物的核对方式，不动订阅规则、不改文档不实数据。

## 红线

- 不要用 `pm disable` 禁用 `mvi.splash.SplashActivity`（启动入口）或任何 `mvi/run`、
  `mvi/sport` 组件。**规则在 `activityIds` 里匹配某个页面 ≠ 禁用该组件**：前者只是读取
  该页面上的广告节点，后者会让应用起不来。
- 不要屏蔽业务 / 定位域名，不要改包、不要改写 `api/v70360/ad/config` 响应：
  该 App 有加固、设备指纹与成绩上报完整性校验，风险是成绩作废或账号异常。
- 服务端存在 `WhiteTeacher` 免广告白名单；学校统一账号可走管理员正规渠道，零风险。
- 不要上传任何 APK 或反编译产物到本仓库；贡献规则前请先阅读 `NOTICE.md`。

## 许可与免责

规则文件采用 [MIT](LICENSE)。本项目与运动世界校园及其开发者、GKD、
上游订阅作者均无关联、无授权、无背书；详见 [`NOTICE.md`](NOTICE.md)。
使用规则可能影响账号或跑步成绩，风险自负；不构成法律意见，也不保证去广告效果。
