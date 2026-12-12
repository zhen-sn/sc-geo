<p align="center">
  <img src="./assets/banner.svg" alt="SC-GEO 生成式引擎优化平台" width="100%">
</p>

<p align="center">
  <a href="https://geo.scvr.cn"><img src="https://img.shields.io/badge/官网-geo.scvr.cn-3b82f6?style=flat-square" alt="官网"></a>
  <img src="https://img.shields.io/badge/PHP-8.3-777bb4?style=flat-square&logo=php&logoColor=white" alt="PHP 8.3">
  <img src="https://img.shields.io/badge/Database-SQLite%20WAL-003b57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/Desktop-Tauri%202-ffc131?style=flat-square&logo=tauri&logoColor=black" alt="Tauri 2">
  <img src="https://img.shields.io/badge/引擎-16%20个-8b5cf6?style=flat-square" alt="16 引擎">
  <img src="https://img.shields.io/badge/源码-¥5000%2F套-10b981?style=flat-square" alt="价格">
</p>

<p align="center"><b>让品牌成为 AI 的答案。</b><br>
监测 16 个 AI 引擎的品牌可见度，量化声量份额，自动产出被引用概率更高的内容。</p>

<p align="center">
  <b>官网</b> <a href="https://geo.scvr.cn">https://geo.scvr.cn</a> ｜
  <b>购买 / 咨询</b> 微信 <code>sn5dial</code> ｜
  <b>源码</b> ¥5,000 / 套（含私有化部署包）
</p>

---

## 目录

- [这是什么](#这是什么)
- [为什么现在要做 GEO](#为什么现在要做-geo)
- [核心能力](#核心能力)
- [支持的 AI 引擎](#支持的-ai-引擎)
- [界面截图](#界面截图)
- [技术架构](#技术架构)
- [性能实测](#性能实测)
- [部署方式](#部署方式)
- [价格与授权](#价格与授权)
- [常见问题](#常见问题)
- [联系我们](#联系我们)

---

## 这是什么

**SC-GEO 是一套可私有化部署的「生成式引擎优化（GEO）」平台。**

传统 SEO 争的是搜索结果第几位；GEO 争的是一件更前置的事——**AI 在回答用户问题时，提没提到你、引没引用你、把你排在几个竞品之后**。

这个动作过去只能靠人去各个 AI 里手动问、手动截图、手动统计。SC-GEO 把它变成了**可量化、可追踪、可优化**的闭环：

> 建问题库 → 定时批量问 16 个引擎 → 解析回答里的品牌提及与引用来源 → 算出可见度评分和声量份额 → 对着差距生产内容 → 追踪内容有没有被收录 → 再测一轮

一句话：**把"AI 提没提我"变成一个可以天天看的数字。**

---

## 为什么现在要做 GEO

| 变化 | 后果 |
|---|---|
| 用户先问 AI，再点链接 | 品牌在 AI 回答里缺席，等于在入口处消失 |
| AI 只引用 3～5 个来源 | 引用席位极少，且被少数高权威站点长期占据 |
| 传统排名工具测不到 AI 回答 | 关键词排名第一，AI 里一次没被提到，你完全不知道 |
| 竞品在偷偷铺内容 | 等你发现时，某个问题的"标准答案"已经被写成别人的版本 |

GEO 的窗口期就在现在：**大部分行业还没人系统性地做这件事**，谁先把问题库铺满、把结构化内容做对，谁就先占住 AI 的引用位。

---

## 核心能力

平台由 6 个互相咬合的模块组成，不是一堆孤立的小工具。

### 1. 多引擎品牌可见度监测

- 一次扫描 = 一个 Prompt × 16 个引擎，全部落库
- 四项核心指标：**综合可见度评分 / 声量份额 SOV / 品牌提及率 / 引用来源总数**
- 每个引擎独立评分，直接看出「DeepSeek 里 77 分、豆包里 70.1 分」这种差距
- 情感倾向自动分类：正面 / 中性 / 负面，避免"被提到但是被骂"

### 2. Prompt 管理（问题库）

- 按意图（信息型 / 商业型 / 导航型 / 对比型）和品类分组
- 一个品牌 12 条 Prompt 就是 12 个真实用户问题，可批量增删、可定时轮扫
- Prompt 是整套系统的最小单位，选题、Gap 分析、内容生成都挂在它上面

### 3. 竞品分析与声量份额

- 声量份额（SOV）：你的提及次数 ÷ 全部品牌提及次数
- 竞品域名级拆解：AI 在这个问题上引用了 `g2.com` 345 次、`zhihu.com` 301 次……你的自有域名占多少次
- **Gap 选题**：识别「竞品被大量引用、你几乎为零」的问题，直接生成候选选题和标题

### 4. 引用来源追踪

- 每条引用都记录来源 URL 与域名，按域名聚合排行
- 看清 AI 的"信源偏好"：它更信评测站、论坛，还是你的官网
- 反向指导内容分发：该投哪个平台，一目了然

### 5. 内容工厂

- 按 Prompt 生成 GEO 友好的文章，结构天生适配 AI 抽取：
  - **TL;DR 摘要块**（3 条要点，含数字/百分比优先）
  - **Q&A 问答块**（5 组，H2 自动转问句）
  - 清晰的 H2/H3 层级、可被引用的定义句、段落粒度短
- **自动内链**：锚文本取标题或核心关键词，孤儿页优先，跳过代码块/表格/引用
- **Topic Cluster 归簇**：按品类聚成专题，自动生成 `/c/{slug}` hub 页
- **内容新鲜度评分**：`100 × 0.5^(天数/半衰期)`，交易/对比类 90 天、教程 240 天、其余 180 天，过期自动提醒重写

### 6. 发布与收录闭环

- 定时任务：扫描、生成、重写、清理日志，全部可配
- 对外喂养层：`sitemap.xml`、`llms.txt`、`llms-full.txt`、RSS、每篇 Markdown 镜像
- 主动推送：IndexNow（Bing/Yandex）+ 百度普通收录 API
- **收录状态机**：`never → pushed → indexed / stale / failed`，看板一屏看完谁没进、谁掉了

---

## 支持的 AI 引擎

**国际 6 个**

| 引擎 | 提供方 |
|---|---|
| ChatGPT | OpenAI |
| Google AI Overviews | Google |
| Gemini | Google |
| Claude | Anthropic |
| Copilot | Microsoft |
| Perplexity | Perplexity AI |

**国内 10 个**

| 引擎 | 提供方 |
|---|---|
| DeepSeek 深度求索 | 深度求索 |
| 通义千问 Qwen | 阿里云百炼 DashScope |
| Kimi 智能助手 | 月之暗面 Moonshot |
| 智谱清言 GLM | 智谱 AI |
| 豆包 Doubao | 字节跳动 火山方舟 |
| 腾讯混元 Hunyuan | 腾讯云 |
| 文心一言 ERNIE | 百度智能云 千帆 |
| MiniMax 海螺 | MiniMax |
| 百川智能 Baichuan | 百川智能 |
| 零一万物 Yi | 01.AI |

> 引擎采用 OpenAI 兼容协议接入，新增一个引擎只需在后台填 Base URL + Key + 模型名，不用改代码。

---

## 界面截图

### 数据仪表盘

一眼看完：综合可见度评分、声量份额、品牌提及率、引用来源总数，以及各引擎横向对比与情感分布。

<p align="center"><img src="./screenshots/dashboard.png" alt="数据仪表盘" width="100%"></p>

### 算力商城（按次计费）

监测、生成、报告全部按算力扣费，用多少扣多少；提供多档套餐，单价随档位递减。

<p align="center"><img src="./screenshots/shop.png" alt="算力商城" width="100%"></p>

| 消耗项 | 算力 |
|---|---|
| 引擎检测（每 Prompt × 每引擎） | 1 |
| AI 文案生成（每 1000 字） | 5 |
| 优化报告生成 | 3 |

### 账户中心

算力余额、收支流水、订单记录、资料与安全设置。

<p align="center"><img src="./screenshots/account.png" alt="账户中心" width="100%"></p>

### 登录 / 注册

<p align="center"><img src="./screenshots/login.png" alt="登录页" width="60%"></p>

### 管理后台 · 数据总览

用户、算力、订单、收入四条曲线，运营侧的核心看板。

<p align="center"><img src="./screenshots/admin.png" alt="管理后台" width="100%"></p>

### 管理后台 · 支付配置

内置三种收款通道，未接入真实商户号时可开沙箱模式跑完整下单流程。

<p align="center"><img src="./screenshots/adminpay.png" alt="支付配置" width="100%"></p>

| 通道 | 说明 |
|---|---|
| 微信支付 · Native 扫码 | APIv3，需商户号、证书序列号、商户私钥、APIv3 密钥 |
| 支付宝 · 当面付 | alipay.trade.precreate，RSA2 签名，扫码到账 |
| 易支付 | 彩虹易支付协议，页面跳转收银台，MD5 签名 |

<p align="center"><img src="./screenshots/adminpay2.png" alt="支付通道参数" width="100%"></p>

---

## 技术架构

```
┌──────────────────────────────────────────────────────┐
│  Tauri 2 桌面壳（Windows / NSIS 安装包 1.5 MB）        │
│  远程加载站点，或打包成本地 app-php 独立运行            │
└───────────────────────┬──────────────────────────────┘
                        │ HTTP
┌───────────────────────▼──────────────────────────────┐
│  PHP 8.3 · 无框架 · 原生 PDO · 自研路由                │
│  ├─ 前台：首页 / 文章 / 专题 hub / 作者 / About        │
│  ├─ 用户端：仪表盘 / Prompt / 竞品 / 引擎 / 内容工厂    │
│  ├─ 管理端：用户 / 套餐 / 订单 / 支付 / 引擎密钥 / 诊断 │
│  └─ 对外层：sitemap / llms.txt / llms-full / RSS / md  │
├──────────────────────────────────────────────────────┤
│  SQLite（WAL）· 21 个索引 · 输出文件缓存               │
├──────────────────────────────────────────────────────┤
│  AI 网关（OpenAI 兼容）· 微信支付 / 支付宝 / 易支付     │
└──────────────────────────────────────────────────────┘
```

**为什么用 SQLite 而不是 MySQL**

内容站读远大于写，WAL 下读不阻塞写；单机部署省掉数据库进程和连接池，PHP-FPM 每请求一个连接反而更快。当前架构在日 PV 50 万以内完全够用，数据就是一个 `.db` 文件，备份 = 拷一个文件。

**关键工程点**

- 无框架、无 Composer 依赖：扔到任何支持 PHP 8.3 的空间就能跑
- 14 个幂等迁移脚本：从零建库和增量升级都不会重复执行出错
- OPcache + JIT + `realpath_cache` 全开，命中率实测 94.8%
- 静态资源 ETag + 304 + gzip + immutable，`?v=mtime` 一年强缓存
- 对外喂养层走文件缓存 + stale-while-revalidate，抓取洪峰不穿透数据库
- 全部 SQL 走预处理；入参统一 `str_of()` / `int_of()` 收敛类型

**环境要求**

```
PHP >= 8.3，扩展：pdo_sqlite / mbstring / curl / gd / json / opcache
MySQL 不需要，Redis 不需要，Composer 不需要
```

---

## 性能实测

本机 PHP 内置服务器，7 次取样中位数：

| 页面 | 优化前 | 优化后 | 降幅 |
|---|---|---|---|
| 首页 `/` | 37.4 ms | **12.2 ms** | -67% |
| 文章页 `/a/{slug}` | 21.3 ms | **10.4 ms** | -51% |
| 文章索引 `/a/` | 16.9 ms | **10.1 ms** | -40% |
| 专题 hub `/c/{slug}` | 16.2 ms | **9.5 ms** | -41% |
| `/about` | 21.0 ms | **10.7 ms** | -49% |
| `/llms.txt` | 16.5 ms | **2.5 ms** | -85% |
| `/sitemap.xml` | 15.2 ms | **2.3 ms** | -85% |
| `/llms-full.txt` | 14.7 ms | **9.9 ms** | -33% |

传输体积：首页 -76%（58.2 KB → 13.7 KB）、`admin.js` -76%（161 KB → 38.7 KB）、`style.css` -80%，304 响应 0 B。

换生产环境 Nginx + PHP-FPM 后只会更快（并发能力从"单线程"变成"进程池"）。

---

## 部署方式

**步骤 1 · 上传**

把程序目录上传到站点根目录（或子目录），确保 `data/` 可写。

**步骤 2 · 初始化**

浏览器访问 `https://你的域名/scripts/install.php`，按提示填写：
- 站点名称、域名
- 管理员账号密码
- 数据库路径（默认 `data/geo.db`，没有就自动建）

完成后**立即删除或改名 `scripts/install.php`**。

**步骤 3 · 配置**

进 `/admin/` 后台，三件事：

1. `AI 引擎密钥`：填各家 Base URL + Key + 模型名，逐个「测试连通」
2. `站点设置`：站点名、域名、ICP、联系方式（用于 JSON-LD 与 About 页）
3. `支付配置`：先留沙箱模式跑通下单，再填真实商户号

**Nginx**

仓库内附 `deploy/nginx.conf.example`：gzip、静态资源 immutable、feed 段 `fastcgi_cache`、`open_file_cache`、upstream keepalive 都已配好，改域名即可用。

**定时任务**

```
* * * * * php /path/to/scripts/scheduler.php >> /path/to/data/scheduler.log 2>&1
0 3 * * * php /path/to/scripts/backup_db.php
```

---

## 价格与授权

| 项目 | 内容 | 价格 |
|---|---|---|
| **源码版** | 完整 PHP + 前端 + 桌面端源码，可自由二次开发 | **¥5,000 / 套** |
| **私有化部署包** | 部署脚本、Nginx 配置、迁移脚本，随版本持续更新 | 含在源码内 |
| **版本更新** | 后续功能迭代与升级包 | 随源码持续更新 |
| **多品牌 / 多站点** | 一套程序跑多项目，后台按项目隔离数据 | 无额外费用 |

**授权说明**

- **一次买断**，无 SaaS 抽成、无按调用量分成、无年费
- 算力计费、会员套餐、在线支付模块**已内置**，你想自己做生意也能直接用
- 源码**无加密、无授权校验、无远程回调**，可自由改品牌名、改界面、改业务逻辑
- 不限制部署台数、不限制商业用途

**交付内容**

```
geo-platform/     后端 + 前台 + 管理端全量源码
desktop/          Tauri 2 桌面客户端工程（含 NSIS 打包配置）
deploy/           Nginx 示例配置
scripts/          14 个幂等迁移脚本 + 安装器 + 定时任务 + 备份
README.md         完整技术文档（含 SEO 提效层与性能层实现细节）
```

---

## 常见问题

**Q：需要什么配置的服务器？**
2 核 2G 起，PHP 8.3 + SQLite。日 PV 50 万以内单机足够，实测首页 12 ms。

**Q：能改吗？能贴自己的品牌吗？**
能。源码零加密，改名字、改 Logo、改文案、改页面结构、加功能都可以。无授权校验、无远程回调，断网也能跑。

**Q：我的数据存在哪？会不会被传走？**
全部存本地 `data/geo.db`，一个文件。除了你自己配置的 AI 接口和支付接口，程序不向任何第三方发送数据。

**Q：支持多个品牌 / 多个客户吗？**
支持多项目管理，数据按 `project_id` 完全隔离，代运营团队可以一套系统跑 N 个客户。

**Q：AI 接口怎么接？**
OpenAI 兼容协议。DeepSeek、通义、智谱、月之暗面、火山方舟、百度千帆、腾讯混元都直接填 Base URL + Key 即可，后台有「测试连通」按钮。

**Q：收录推送要 Key 吗？**
IndexNow 需要生成一个 key 文件（程序会自动放到根目录），百度需要去搜索资源平台拿 token。两者都有就自动推，没有就走自检模式。

**Q：升级会不会覆盖我的改动？**
迁移脚本全部幂等，只增表增字段不动业务代码；升级时覆盖程序文件即可，`data/` 目录不受影响。

**Q：能只要前端 / 只要后端吗？**
可以拆，但建议整套拿——内容工厂和收录闭环是前后端联动才有效果的部分。

---

## 联系我们

<p align="center">
  <b>官网</b>：<a href="https://geo.scvr.cn">https://geo.scvr.cn</a><br>
  <b>微信</b>：<code>sn5dial</code>（加好友请备注「GEO」）<br>
  <b>源码购买</b>：¥5,000 / 套，含私有化部署包与后续更新<br>
  <b>私有化部署</b>：提供部署协助与服务器环境检查
</p>

---

<p align="center">
  <sub>SC-GEO · 生成式引擎优化平台 · 让品牌成为 AI 的答案</sub>
</p>
