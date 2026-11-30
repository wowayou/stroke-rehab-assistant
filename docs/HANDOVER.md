# 交接文档（HANDOVER）

> 写给接手本项目的下一位开发者/AI。目的：让你在**不了解任何历史对话**的情况下安全接手。
> 首次交接：2026-08-01。当前状态和下一步以下文为准。

## 换机续作：v0.2.41 待发布（2026-11-30）

**代码与交接都在 `origin/fix/full-review-2026-11-30`**。功能提交是 `14351e5`，其后一条提交只更新交接文档，不影响发布内容。`origin/main` 交接时仍为 `ac915d5`，正式站仍是下节的 v0.2.40。本次改动及本地验证见 [变更记录](CHANGELOG.md)；v0.2.41 的生产验收与真机复测未做。

在另一台机器的仓库根目录（笔记本 WSL 为 `~/Dev/my-projects/stroke-rehab-assistant`），先 `git fetch origin`，再用 `git show origin/fix/full-review-2026-11-30:docs/HANDOVER.md` 读取本交接，无需切分支。Git 只同步代码和文档，不同步患者记录或 Wrangler 凭证。

**准备发布时**：先按 §1.2、§3 确认生产账号和线上基线，再从仓库根目录执行下面的命令。工作区有改动、本地 `main` 超前或不能快进时停下核对，不做强制覆盖，也不用 `ALLOW_DIRTY=1`。

```bash
(
  set -e
  git fetch origin
  status=$(git status --porcelain)
  if [ -n "$status" ]; then
    git status --short
    exit 1
  fi
  git switch main
  git merge --ff-only origin/main
  test "$(git rev-parse HEAD)" = "$(git rev-parse origin/main)"
  release=origin/fix/full-review-2026-11-30
  git merge-base --is-ancestor 14351e5 "$release"
  git diff --exit-code 14351e5 "$release" -- . ':(exclude)docs/'
  git merge --ff-only "$release"
  test "$(git rev-parse HEAD)" = "$(git rev-parse "$release")"
  git log -2 --oneline
  git push origin main
  unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY all_proxy ALL_PROXY ALLOW_DIRTY
  ./deploy.sh
)
```

**部署之后**：把 `main` 提交号及 Pages 部署 ID 或该次部署的专属网址交给验收方。若 Wrangler 超时或只显示正式站网址，先用 `wrangler pages deployment list --project-name stroke-rehab-assistant` 核对，别直接重跑。核对正式站 23 个运行文件（首页仅部署戳不同）、首页安全头和 `/sw.js` 的 `no-cache`、无 CSP（见 §3）；在隔离浏览器用合成记录检查新版离线缓存和断网重开。验收通过后再更新本文「当前生产版本」和 [变更记录](CHANGELOG.md)，记为 v0.2.41。

本次没有数据格式变更。患者不用清除站点数据；部署后关闭所有旧页面，联网重新打开才能使用新版。

## 当前生产版本（2026-11-20，v0.2.40）

正式网址 <https://stroke-rehab-assistant.pages.dev/>。部署源提交 `c5475b1`，部署 `4b0f56eb`，`ver=20261120225122`。14 项本地测试通过，包括 40 轮浮层压力回归和离线测试。发布前后各核对 23 个运行文件、首页安全头与离线脚本缓存头。正式站直连浏览器在 320px 特大字号下用合成数据复测目标值单位、血压录入与历史、两个服药时刻的登记，缓存 22 项，含本次版本的 19 个脚本和样式。发布命令返回部署地址后退出超时，上述结果由正式站独立核实。模拟断网重开正式站的首页和 index.html，两个入口均可读回刚保存的合成记录。真人真机操作与读屏待验。

## 前一生产版本（2026-11-20，v0.2.39）

正式网址 <https://stroke-rehab-assistant.pages.dev/>。部署源提交 `29104ce`，部署 `07f85b6c`，`ver=20261120212041`。本地 14 项测试通过，含 40 轮浮层压力回归。生产 23 个运行文件与提交一致（首页已核对部署戳），安全响应头及离线脚本缓存头通过。正式网址用合成记录验证交接操作。隔离浏览器确认新版缓存 22 项，切断浏览器代理网络后两个入口均能重开，离线保存的交接记录能在重开后读回。发布工具返回部署地址后等待退出超时，以上线文件及行为核实结果为准。

五页已采用本轮任务状态、操作入口和分享范围规则。组件说明及样张入口见 [设计系统](DESIGN-SYSTEM.md)，患者辨认完成状态、家属选择分享范围待真机任务验证。

本地加固覆盖导出范围、过期恢复预览、清空失败后的恢复点、缓存隔离与联网回退。验收排期见 [DEVELOPMENT §9](DEVELOPMENT.md#9-已知限制与后续路线)。

病情交接已接入记录页及备份，字段见 [DEVELOPMENT §5](DEVELOPMENT.md#5-数据模型localstorage)。v0.2.38 及更早页面保存时会丢弃新增的 `handover` 字段。发布前应先备份，升级时关闭全部旧页面，再联网打开新版；有新交接记录时，回滚须保留该字段。真机复制、家属实际交接和医生复核待验。

## v0.2.38 验收与发布记录（2026-11-10）

**范围**：三项优化（今日用药四态、三类记录历史直达、其他阶段训练折叠），以及同轮走查修复（跨页旧编辑覆盖/误删、报告补记数偏大、服药历史折叠标题键盘顺序、药物末项回车保存）。数据格式、医学内容、脚本组成与加载顺序不变。实现入口见 [DEVELOPMENT §6/§9](DEVELOPMENT.md)，行为标准见 [DESIGN-SYSTEM §9](DESIGN-SYSTEM.md#9-2026-11-10-优化验收标准)。

**本轮独立验收**：已审查全部运行代码、测试与文档差异；重跑 storage/contracts/records/medical-content/settings/lifecycle/compat、overlay --stress --screenshots（40轮）、smoke 均通过，包含三项优化、跨天/跨页、草稿/位置/焦点、四阶段完整性与六宽度×三字号。已复看390px标准和320px特大字号截图；18个运行脚本通过 Node8.17/24语法检查，sw.js 通过 Node24检查；diff检查通过。初次数据层子进程/浏览器运行受沙箱限制，授权环境重跑通过。证据位于 `/tmp/rehab-accept-20261110/` 与 `/tmp/rehab-accept-*.log`，仅临时留存；专项可用 `lifecycle --edit-conflicts`、`lifecycle --optimizations`、`overlay --optimizations --screenshots` 重跑。

**发布状态**：代码提交 `930b74f` 与交接提交 `6753509` 已推送；从干净的 `6753509` 运行 `deploy.sh` 上线。生产账号登录阻塞已解决，当前生产及上线验证见下节；发布前已实际 fetch 核对基线 `25d70f2`，并确认旧生产23文件一致。

**未验与边界**：本轮未做真机原生键盘/返回/读屏或真人任务验证；医学复核仍待下节所列专业人员确认。编辑快照与保存前检查不是跨进程事务锁，不能承诺两进程完全同时写入时无竞争。无新增外部付费服务或持续运行任务；部署沿用现有静态 Pages 直传，不新增 Functions、构建或自动化。

## 前一生产版本（2026-11-10 发布）

**生产：v0.2.38**（部署源提交 `6753509`，功能提交 `930b74f`），地址 <https://stroke-rehab-assistant.pages.dev/>，Cloudflare 生产部署 `b3053647-fe12-4ec1-89d3-996992c6ce36`，`ver=20261110120004`。

已核对：23个运行文件与部署源逐字节一致（首页仅部署戳不同），安全响应头在位，`/sw.js` 无 CSP 且 no-cache；生产 settings、lifecycle、overlay --stress --screenshots 全部通过（含40轮压力与六宽度×三字号）。已复看生产小屏截图。隔离浏览器确认22项缓存及四个改动脚本内容；切断该浏览器和离线缓存线程的全部联网连接后，两个入口、五页、三项新行为及示例数据读写/重载均通过，无缓存地址同时确认无法联网。证据在 `/tmp/rehab-accept-20261110/`，不作为跨机器验收前提。

**使用与边界**：数据格式与医学内容不变；要使用新界面，请关闭全部旧页面后联网重新打开。真机/真人任务见 [MANUAL-TEST v0.2.38](MANUAL-TEST.md#v0238-修复与优化复测)；医学复核待办与旧数据字段的回滚边界继续适用，自动化不替代专业复核。

## 前一版 v0.2.37（2026-10-21 发布）

**生产：v0.2.37**（部署源提交 `d31b869`），地址 <https://stroke-rehab-assistant.pages.dev/>，Cloudflare 部署 `c049c8e2-5e45-4171-a591-7a907d4b7a7a`（2026-10-21，`ver=20261021115716`）。发布后文档提交为 `25d70f2`；部署从干净工作区执行 `deploy.sh`。

已核对：23 个运行文件与部署源提交逐字节一致（首页仅部署戳不同）；安全响应头在位，`/sw.js` 无 CSP 且有 `cache-control: no-cache`。生产 `settings`、`lifecycle`、`overlay --stress` 全部通过（含 40 轮压力及新增图表/文章回归）。隔离浏览器确认 22 项离线缓存含新版 `records.js`/`data-articles.js`，断网后页面可打开、本地数据可读写、新版文章可见。本轮运行时只改趋势小结与文章文案，未改数据结构、存储字段、脚本组成或全局名。

**未验**：医生对双抗适用范围与急诊文案的专业复核；真机朗读、读屏、系统返回及小屏观感（步骤见 [MANUAL-TEST v0.2.37](MANUAL-TEST.md#v0237-真机复测安全修正)）。自动化与 Chromium 不替代这两项。

**旧页面**：本次无 schema 变更，旧页面不会丢数据；但要看到新文案需关闭全部旧页面、联网重新打开（离线缓存更新不重载已开页面）。

## v0.2.36 验收记录（2026-10-09）

本节记录服药实际时间功能及布局补验，**`git diff 1f98884..5971bdb` 即本次发布的完整交付**；当前发布状态见上方「当前版本」。交互标准见 [DESIGN-SYSTEM §5](DESIGN-SYSTEM.md#5-数据任务与反馈)，数据格式/API 见 [DEVELOPMENT §5–§6](DEVELOPMENT.md#5-数据模型localstorage)。仅处理服药时间，不扩展训练、血糖或跨零点归属。

### 验收结论（异机复核）

**验收通过（据用户提供的复核报告）**：复核时 `main` 为 `aa59190`，生产文件一致性与响应头核对、本地全部回归及生产 `settings`、`lifecycle`、`overlay --stress` 均通过，代码审查无返工项。该版本已合并上线，后续维护从 `main` 接手；复现本次发布用下方部署源提交，不再依赖 review 分支。

**复核边界**：此次异机复核未重测生产断网，也未查看下方原执行机器的临时证据；「前一版 v0.2.36」中的生产断网通过是部署时记录，不是此次异机复核结论。

**分支清理（已完成）**：经用户确认，远程 `review/med-time-v0.2.36` 已删除；原分支提交 `5971bdb` 已包含于 `main`，仍可按提交号复核。

### 开发与发布验证（历史记录）

- 已跑：`storage`、`contracts`、`speech`、`figures`、`encryption`、`backup-stress`、`overlay --stress --screenshots`、`lifecycle`、`settings`、`compat`、`sw`，以及 `smoke.sh`、运行脚本语法与 `git diff --check`，均通过。
- 本轮重点回归：补记/一键不自动记时间；取消/删除/备份恢复与失败回滚；含停用药的近7天报告；跨零点同一时刻取日期与时分；旧日多层浮窗退出、跨页过期表单拒绝覆盖；四种关闭/焦点/防连点；动作提示换成普通提示后不挡点击。
- 目视：已看 320/381/390/401/412px 重点截图，含两种时间按钮、日核对弹窗与小屏时间编辑。可用 `overlay --screenshots` 重出 `/tmp/rehab-medat-*.png`，文件名区分已记/未记时间和主清单/日弹窗。原生时间控件跟随设备语言与时间制式。
- **发布补验（2026-10-09）**：上轮只测“改时间”，漏掉较长的“记下时间”。新增回归在旧 CSS 下失败；修复后主页面/日弹窗的两状态 × 三字号 × 28 宽（含断点两侧）共 336 组通过，独立逐像素复核 320–500px 的 1086 组也通过；两种按钮在真实 Chromium 无障碍树中的名称正确。修复范围见 [CHANGELOG](CHANGELOG.md) 同日条目。
- **未验**：真机原生时间输入、读屏、系统返回。真机步骤仅维护于 [MANUAL-TEST v0.2.36](MANUAL-TEST.md#v0236-真机复测服药实际时间)。
- **临时证据（非持久归档）**：原执行机器的 `/tmp/sra-v0236-layout-fix-OTDQTQh6/`（修复日志、独立复核脚本与截图）、`/tmp/sra-v0236-release-upwSNVOW/`（上一轮失败证据）、`/tmp/sra-v0236-deploy-otTtYRnz/`（发布与生产验收证据）。这些目录不随 Git 同步，重启或清理后可能消失，仅供临时查找，不作为后续验收前提；后续复核应按固定提交重跑仓库内测试，截图生成见上文。

## 前一版 v0.2.36（2026-10-09）

**当时生产：v0.2.36**（部署源提交 `5971bdb`），地址 <https://stroke-rehab-assistant.pages.dev/>，Cloudflare 部署 `997063d4-562a-4af2-9f46-e6b7e56cfc79`（2026-10-09，`ver=20261009132442`）。`main` 仅快进合入受测提交后普通推送，从干净工作区执行 `deploy.sh`。

已核对：23 个运行文件与部署源提交逐字节一致（首页仅部署戳不同）；安全响应头在位，`/sw.js` 无 CSP 且有 `cache-control: no-cache`。生产 `settings`、`lifecycle`、`overlay --stress --screenshots` 全部通过，包含 336 组双状态布局与无障碍名称；重点小屏截图已复看。另在隔离浏览器中确认整套 22 项离线缓存安装，切断该浏览器与 Service Worker 的全部代理连接后，`/`、`/index.html` 入口及五页仍用新版缓存打开，核对/实际时间保留且可写入；无缓存地址确实无法联网。自动化不替代真机待验项。

**发布安排**：用户已确认患者导出备份及部署后关闭全部旧页面、联网重开的安排；部署后已提醒执行，但本轮工具无法核实患者实际操作。

前一版：v0.2.35（提交 `dca0e7a`、部署 `4268e015`，2026-10-02），两条开发线的合并背景见 [CHANGELOG](CHANGELOG.md) v0.2.35。

**数据兼容（务必）**：线上数据须保留 `trackFrom`/`timesHistory`/`medLate`/`medAt`。**不要部署不认识其中任一字段的版本**——`normalizeState()` 会在下次保存时丢掉未知字段，可能丢失补记标记、改时间前的服药安排、登记日或实际时间；缺登记日还可能把登记前的日子重新算成漏服。**v0.2.37 未改数据结构**，上方 v0.2.36 的字段与回滚边界继续适用。

**v0.2.36 的回滚边界**：新增可选字段 `medAt`，旧记录保持时间未知。v0.2.35 及更早的程序读取新数据后，下一次保存会丢掉实际时间，但 `medLog` 核对保留。升级前需备份并避免新旧页面混用：新版发布不会让已开着的旧页面自动刷新（离线缓存更新不重载页面），后台留着的旧页面下次保存就会抹掉实际时间，所以部署后必须关闭全部旧页面，再联网重新打开。需要回滚时不能直接部署不认识 `medAt` 的旧程序。

**5 张示意图仍全部是 `pending`**（未经医生复核），用 `node test/preview-figures.js --review` 出复核单找医生。

更早：v0.2.31 已提交（`f6a1907`），曾部署 `03608e86`（动作示意图临床角度护栏等）。

v0.2.30.1 在 v0.2.30 基础上继续打磨精致度/统一性（设置弹窗卡片标题层级对齐、展开折叠箭头改 CSS V 形），提交 `714c435`、部署 `03a2a862`；范围与验证见 [CHANGELOG](CHANGELOG.md)，组件及分阶段加固标准见 [DESIGN-SYSTEM.md](DESIGN-SYSTEM.md)。仍需真机核对读屏、原生键盘和返回手势。

设计组件与交互标准见 [DESIGN-SYSTEM.md](DESIGN-SYSTEM.md)，子域名迁移方法见 [DOMAIN-MIGRATION.md](DOMAIN-MIGRATION.md)。最终子域名尚未确定，未改 DNS 或旧站跳转；手机实际拨号、原生返回、读屏、备份文件落地与真实设备迁移仍需核对。下文早期交接状态为历史记录。

## 0. 一分钟了解本项目

「脑梗康复助手」：面向脑梗（缺血性脑卒中）恢复期患者及家属的家庭康复辅助工具。纯静态 Web 应用（HTML/CSS/JS，零依赖、零构建），数据只存浏览器 localStorage，不上传。五个页面：今日打卡 / 康复训练（28 个训练动作 + 4 个认知游戏）/ 健康记录（血压血糖体重+图表+导出）/ 用药核对 / 康复知识（9 篇科普 + BE-FAST 急救）。适老化设计（三档字号、大触控目标、高对比度）。

**先读文档的顺序**：本文 → `CLAUDE.md`（或 `AGENTS.md`，硬约定速查）→ `docs/DEVELOPMENT.md`（架构与扩展方法）→ 改医学内容前必读 `docs/RESEARCH.md` §八。

## 1. 交接时的准确状态

### 1.1 已完成并验证 ✅

2026-08 首次交接时的逐项验证记录已移到 [CHANGELOG.md](CHANGELOG.md) 末尾附录（历史记录，接手不必通读）；之后每一版的验证写在 CHANGELOG 对应条目里。

### 1.2 未做/未验证 ⚠️（接手后建议最先补的）

1. **真机手测仅部分完成**（2026-08-02 用户录屏实测）：首次指引、设置（含备份/恢复按钮）、保存血压、知识页、导出报告已验证正常。**仍未验证**：`tel:120` 拨号唤起、震动反馈、剪贴板复制、微信内置浏览器行为、360px 小屏布局、训练与用药的完整操作流程，以及 **v0.2.9 历史视图、v0.2.11 图表交互、v0.2.12 少算数/认同患者改造、v0.2.13 语音朗读与动作简笔画、v0.2.15 停药记录、v0.2.16 交互打磨（安卓返回键是重点）**（后三项尤其需要真人判断：措辞是否被患者接受、"还差 N 次"与拆解提示在三档字号下是否好读、**语音朗读在真机与微信内置浏览器能否出声**、简笔画在小屏是否看得清）。完整手工回归清单见 `docs/MANUAL-TEST.md`（唯一真源）。
2. **版本管理——已解决（2026-08-01，经用户确认）**：本项目内已 `git init`（main 分支），首次提交即 v0.2.2 全量状态，远程为私有仓库 <https://github.com/wowayou/stroke-rehab-assistant>。上级目录遗留的空 `my-projects/.git` 未动（不影响本项目，相关坑见 §3）。
3. **部署——已完成（2026-08-01）**：公开部署到 Cloudflare Pages <https://stroke-rehab-assistant.pages.dev/>。直传 12 个运行时文件（index/manifest/icon + css + 8 个 js）及 1 个 Pages `_headers` 规则文件（不含 docs/、test/、源码 md、.git）。线上验证通过：五页无头渲染冒烟全过、无 JS 报错。国内可达性已由用户真机确认可打开（速度/稳定性仍建议家人实测）。重新部署用仓库根目录的 `deploy.sh`。**2026-08-10 v0.2.12～v0.2.16 一并上线，线上 12 个运行时文件与本地逐字节一致（12/12 OK）；同日 v0.2.17～v0.2.19 部署完成（部署 `26600867`），生产首页/重定向/JS 均实测带 CSP、HSTS、防嵌入、`nosniff`、Referrer Policy 与 Permissions Policy，生产无头浏览器在新 CSP 下正常渲染。2026-08-11 v0.2.22 备份闪退修复部署 `1aa929c3`，生产四路径真实 Chromium 回归通过。**
   - **部署账号**：Cloudflare 账号邮箱 **demoqqxu@gmail.com**（账号名 "Demoqqxu@gmail.com's Account"，ID 0e2703e9...），与 GitHub 账号（wowayou）**不是同一个账号**，已由用户确认归其本人所有（2026-08-02）。管理入口：dash.cloudflare.com → Workers & Pages → Pages → stroke-rehab-assistant。wrangler 登录凭证在 `~/.config/.wrangler/config/default.toml`。**v0.2.9 曾因该凭证缺失/未登录而未上线（2026-08-03）**，当晚上线已解决：用户在本机终端确认已登录正确账号（demoqqxu@gmail.com）后跑 `./deploy.sh` 部署成功，线上已核对 JS 文件与本地逐字节一致（6/6 全部一致）。`deploy.sh` 现带 `chmod +x` 可直接 `./` 运行，并自带登录检查与 npx 回落；注意**带代理的 shell 里 `wrangler whoami` 会卡死**，需无代理终端或先 `unset http_proxy https_proxy`。
4. **等着你接手的一件事**：动作示意简笔画目前 5 个（`js/figures.js`：踝泵、Bobath握手、桥式、坐站转移、原地踏步）。**画法体系已经建好**——按 7.5 头身骨架 + 两连杆逆解生成姿势，几何正确性由 `node test/figures.test.js` 断言（肢段等长、两帧同一人、不穿地、动作要点），v0.2.31 起还有临床角度护栏（活动度包络 + 按要领原文推出的断言），补齐其余动作是机械工作。但**每张新图都要做三件事**：跑断言（并给它写按要领原文推出的那一层）、**放大人眼看图**（AI 写坐标是盲画，几何对了也可能难认——已踩过的坑列在 DEVELOPMENT.md §6 figures.js）、进复核单请医生确认。复核状态只看 `POSES[id].review`；复核单用 `node test/preview-figures.js --review` 生成。姿势正确性仍需康复医生/治疗师复核，尤其患侧摆位与关节角度。
5. 路线图见 DEVELOPMENT.md §9（唯一真源；离线缓存 v0.2.32 已做，双抗到期提醒、PHQ-9 情绪自评仍是规划）。

### 1.3 没有已知 bug

交接时无任何已知未修复缺陷。测试中曾发现并已修复的问题都在测试脚本自身（端口探测、孤儿进程、裸 `wait` 死等），应用代码自首次通过测试后未发现过 bug。

## 2. 快速接手三步

```bash
cd stroke-rehab-assistant   # 仓库根目录

# ① 确认现状是好的（预期：三个 ✅，退出码 0；smoke 约需 2~3 分钟）
node test/storage.test.js
node test/contracts.test.js
bash test/smoke.sh

# ② 自己打开看看（或直接双击 index.html）
python3 -m http.server 8080   # 浏览器访问 http://localhost:8080

# ③ 改任何东西之前，读 AGENTS.md 的硬约定，再按 DEVELOPMENT.md §0 找到要改的文件
```

注意：`test/storage.test.js` 运行时会打印 `QuotaExceededError` 和 `SyntaxError ... JSON` 两段告警——**这是预期输出**（测试故意模拟写盘失败和损坏 JSON，验证回滚/兜底逻辑），只要最后一行是"✅ storage.js 全部断言通过"就是成功。

## 3. 环境备忘（本机实测）

- **Pages 登录排障（2026-11 实测）**：控制台能看到项目、Wrangler 授权页失败时，可在无代理终端执行 `wrangler login --browser=false --scopes user:read account:read pages:write`，用已登录生产账号的浏览器打开本次新链接，保持终端直到出现 `Successfully logged in`；旧进程超时后不要反复点旧页 Retry。随后用 `wrangler whoami` 和 `wrangler pages project list` 确认账号和原项目。仅授予这些权限足够本项目静态部署；whoami 提示缺少其他产品默认权限时无需扩大授权。浏览器显示成功可能早于终端完成，不能据此直接认定凭证已落盘。

- **部署只从已提交的干净工作区做**：`deploy.sh` 拷的是工作区文件。2026-09 笔记本上直接从没提交的工作区部署了 v0.2.32，线上与仓库分叉 4 天，另一台机器差点用一次正常部署把它整体覆盖（会抹掉用户数据里的 `trackFrom`/`timesHistory`/`medLate`）。现在 `deploy.sh` 遇到未提交改动会拒绝（确需临时部署设 `ALLOW_DIRTY=1`），并把提交号记到 Cloudflare 的部署上；部署后照旧提交、推送。**接手时先核对线上文件与 `main` 是否一致**（`curl` 线上 js 求 md5 对照 `git show main:<文件>`），不一致先查清楚再动。

- WSL2（Linux 6.6.114.1-microsoft-standard-WSL2），Node v24.18.0，Python 3.12.3。
- 无头浏览器：`~/.cache/ms-playwright/chromium_headless_shell-*/chrome-headless-shell-linux64/chrome-headless-shell`（smoke.sh 会自动找最新版本；不存在时 `npx playwright install chromium`）。
- WSL2 下无头浏览器启动很慢，smoke.sh 已并行化，整体仍需 2~3 分钟，属正常。
- smoke.sh 默认用 8799 端口并在结束时清理自己起的服务器；它探测的是**目标 URL** 而非端口（因为端口可能被根目录不对的服务器占用）。
- AI 编码工具的会话环境快照可能因上级空 `.git` 误报"本目录是 git 仓库"（实际任何 git 命令都会 `fatal: not a git repository`）。以实际命令输出为准，别信快照。
- 写运维脚本时的两个已踩过的坑：`pkill -f`/`pgrep -f` 的模式会匹配到包含该字符串的调用方自身命令行（自伤）；`( cd x && cmd ) &` 记录的是子 shell PID，`kill` 它不会杀死 cmd，要用 `exec cmd`。
- **Windows 侧 Git Bash 跑 WSL 命令的两个坑**：① 会把 WSL 路径改写成 `D:/Dev/Git/...`，须加 `MSYS_NO_PATHCONV=1`；② `wsl` 默认发行版解析可能失败，显式 `-d Ubuntu-24.04`。CDP 类测试还须用 nvm 的 node 24（系统 node18 没有全局 `WebSocket`）。
- **部署后验证 `_headers` 不能比对文件内容**：Cloudflare Pages 把 `_headers` 当配置消费掉、不作为静态文件对外提供，`GET /_headers` 返回的是站点回退页（即 index.html），md5 必然对不上。判定它有没有上去要看**生产响应头里的规则是否逐条生效**（CSP/HSTS/防嵌入/nosniff/Referrer/Permissions）。另：`pages deploy` 刚结束时生产别名可能因边缘缓存仍取到上一版，加随机 query 穿透确认即可，别据此重复部署。

## 4. 用户（项目所有者）的工作约定

1. **用中文交流。**
2. **执行类工作省着用最强模型**：用户原话"执行可以让 opus5 来"——跑测试、批量验证、机械性执行等委派给低成本模型/子代理完成（Claude Code 环境用 Agent 工具 `model: "opus"`；其他工具按其等价机制），设计决策、医学内容、架构取舍用主模型。
3. **文档和记录必须随做随写**：用户明确要求为后来的开发和维护者写好文档。本项目的文档结构（README + DEVELOPMENT + RESEARCH + CLAUDE/AGENTS + 可复跑测试 + 变更日志）就是为此建立的，**每次改动后更新 `docs/CHANGELOG.md`**，别让它腐烂。
4. 版本管理已启用（见 §1.2）。日常改动默认不自动提交/推送，做版本管理动作前先与用户确认。

## 5. 红线（违反会造成实际伤害，务必遵守）

以 [`AGENTS.md`](../AGENTS.md)「硬约定」为唯一真源，这里不再复述（此前这里是一份副本，2026-10 `file://` 降级时两边差点又分叉）。最常被问到的三条：医学内容必须有出处且带"遵医嘱"；不加任何上传/埋点/第三方脚本；适老化只能加强。

## 6. 建议的下一步

路线图只在 [DEVELOPMENT.md §9](DEVELOPMENT.md#9-已知限制与后续路线) 维护（这里原有一份副本，已过时：其中离线缓存、语音朗读都已做完）。眼下最值钱的两件都不是写代码：按 [`MANUAL-TEST.md`](MANUAL-TEST.md) 真机走一遍；用 `node test/preview-figures.js --review` 出复核单找康复医生。

## 7. 文档地图（哪个问题去哪找答案）

| 你想知道… | 去看 |
|---|---|
| 怎么跑起来、给谁用的 | `README.md` |
| 架构、数据 schema、怎么加动作/文章/游戏 | `docs/DEVELOPMENT.md` §3–§6 |
| 为什么做成这样（决策依据）、什么条件下可以推翻 | `docs/DEVELOPMENT.md` §2 |
| 医学数字的出处、哪些数字不能乱写 | `docs/RESEARCH.md` §三、§八 |
| 需求/竞品/适老化规范依据 | `docs/RESEARCH.md` §一、§五、§六 |
| 硬约定速查 | `CLAUDE.md` / `AGENTS.md` |
| 改完怎么验证 | 自动化：`AGENTS.md`「验证命令」；真机手测：`docs/MANUAL-TEST.md` |
| 之前每一版改了什么 | `docs/CHANGELOG.md` |
