# 09. 全球漏洞赏金平台 (HackerOne/Bugcrowd)、公开报告库与实战手册

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/#cat=bug-bounty-platforms-guides) · [📥 待补充留空区](../BACKLOG.md)

> 全面收录全球主流合法白帽漏洞赏金与众测平台（HackerOne、Bugcrowd、Intigriti、YesWeHack、Immunefi）、科技巨头官方独立漏洞奖励计划（Google、Apple、Microsoft、Meta VRP）、公开漏洞披露报告索引与授权资产范围数据库，以及 OWASP WSTG、PortSwigger Web Security Academy、HackTricks、NahamSec 等权威实战学习手册与漏洞评级标准。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **65,422** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、全球漏洞赏金生态格局：众测聚合平台与巨头独立 VRP 双轨并行
全球合法白帽漏洞赏金（Bug Bounty）与协调漏洞披露（VDP）已发展为现代企业纵深防御体系的核心环节，形成清晰的双轨互补架构：
- **第三方众测与赏金聚合平台**：**HackerOne** 与 **Bugcrowd** 稳居全球综合平台双龙头，提供从企业测试范围（Scope）管理、专业安全分诊（Triage）、声誉积分体系到全球税务合规结算的全链路基础设施；**Intigriti** 与 **YesWeHack** 凭借欧盟 GDPR 隐私合规优势与高质量人工分诊深耕欧洲及亚太市场；**Immunefi** 则专注 Web3 与智能合约防线，基于链上锁仓资金风险（Funds at Risk）确立了百万美元级单笔赏金天花板。
- **科技巨头官方直营 VRP**：**Google（Bug Hunters）**、**Apple Security Bounty**、**Microsoft（MSRC）** 与 **Meta** 均独立运营官方漏洞奖励门户，针对操作系统内核、浏览器引擎、云底座虚拟化隔离及前沿大模型（AI VRP）设立高额专项悬赏与长期研究资助。

### 二、合规生命线：安全港协议、授权资产校验与定级标准
严格恪守授权边界是合法白帽研究的绝对前提。开源社区驱动的 **disclose.io (`diodb`)** 推动了全球企业法律安全港（Safe Harbor）免责条款的透明化与标准化；**arkadiyt/bounty-targets-data** 通过每小时自动同步各大主流平台的公开项目资产范围，帮助研究员精准校验 In-Scope 域名并杜绝越权测试风险。在风险量化与奖金核定层面，开源的 **Bugcrowd VRT（漏洞评级分类法）** 与 CVSS 评分体系共同构成了行业通用的 P1–P5 严重度判定基准。

### 三、从标准方法论到公开报告复盘的实战进阶闭环
高水平白帽研究者的培养依托于“标准框架 + 交互靶场 + 真实战例”的三维学习闭环：**OWASP WSTG** 确立了覆盖 Web 与 API 全生命周期的 12 大阶段标准化审计规范；**PortSwigger Web Security Academy** 免费提供近 300 个紧跟前沿攻击面（含 HTTP 请求走私、OAuth 缺陷与 LLM 安全）的实时在线靶场；**HackTricks** 与 **NahamSec 入门路线图** 构建了模块化实战核查字典；而 **HackerOne Hacktivity** 及 GitHub 高赞公开报告分类库，则让安全人员得以深度拆解真实生产环境下的复杂业务逻辑漏洞与高质量 PoC 报告撰写范式。

## ⚡ 实操落地路线

1. 体系化筑基与靶场实训：基于 NahamSec 入门指南与 OWASP WSTG 建立结构化审计思维，并在 PortSwigger Web Security Academy 完成核心漏洞与组合攻击链的沙箱通关验证。
2. 公开披露报告精读复盘：按单一漏洞专题检索 HackerOne Hacktivity 与 GitHub 公开报告归档库，拆解真实企业架构中的边界绕过技巧、业务逻辑盲区及高采纳率报告叙事结构。
3. 安全港与授权范围严格核验：在启动任何测试前，仔细核对平台项目 Brief、disclose.io 安全港免责条款与 bounty-targets-data 同步的最新 In-Scope / Out-of-Scope 资产边界及速率限制要求。
4. 最小化无害验证与逻辑深挖：使用平台规定请求头标识与自身注册的隔离测试账号，结合 HackTricks 检查清单聚焦认证授权、多租户隔离与业务状态机审计，一旦证实风险立即停止进一步探测，严禁触碰真实用户数据。
5. 标准化定级对齐与报告闭环：对照 Bugcrowd VRT 与 CVSS 客观评估实际业务影响，编写包含环境前提、清晰重现步骤、最小化 PoC 及修复建议的专业报告，配合 Triage 团队完成补丁回归验证与合规赏金结算。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph S1["1. 方法论与交互靶场筑基"]
        A1["OWASP WSTG 测试标准"] --> A2["PortSwigger Academy 在线靶场"]
        A3["NahamSec 路线图 / HackTricks 知识库"] --> A2
    end
    subgraph S2["2. 公开报告复盘与定级对齐"]
        B1["HackerOne Hacktivity 公开披露流"] --> B2["GitHub 分类报告库精读"]
        B3["Bugcrowd VRT 严重度分类基线"] --> B2
    end
    subgraph S3["3. 合规范围确认与平台选型"]
        C1["disclose.io 安全港政策核查"] --> C2["bounty-targets-data 授权资产校验"]
        C2 --> C3["众测聚合平台 (HackerOne / Bugcrowd / Intigriti)"]
        C2 --> C4["巨头官方 VRP (Google / Apple / Microsoft)"]
    end
    subgraph S4["4. 授权验证与专业报告交付"]
        D1["严格在 Scope 内执行无害化最小验证"] --> D2["撰写高复现度 PoC 与业务影响分析"]
        D2 --> D3["Triage 分诊确认、补丁复测与合规赏金结算"]
    end
    S1 --> S2 --> S3 --> S4
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**HackTricks**](https://github.com/HackTricks-wiki/hacktricks) | 权威测试标准、靶场与实战知识库 | `Guide` | 必看核心 | ⭐ 13.1k<br><sub>2026-12-29</sub> | 安全社区公认最全面、更新最活跃的开源白帽实战百科全书，系统化沉淀了 Web 安全、云基础设施审计与授权渗透测试的全栈检查清单。<br><sub>💡 构建了极其庞大的模块化实战知识树，涵盖现代 Web/API 漏洞审计方法论、云原生（AWS/GCP/Azure）配置审计、容器安全、移动应用逆向审计及各端口协议检查思路，配套在线文档站 `…</sub> | `访问在线知识库或克隆 `HackTricks-wiki/hacktricks` 仓库进行本地全文检索，在授权审计遇到特定技术栈（如特定中间…` |
| 2 | [**Resources for Beginner Bug Bounty Hunters (NahamSec)**](https://github.com/nahamsec/Resources-for-Beginner-Bug-Bounty-Hunters) | 权威测试标准、靶场与实战知识库 | `Guide` | 必看核心 | ⭐ 12.4k<br><sub>2024-07-23</sub> | 知名白帽研究者 NahamSec 专门为漏洞赏金初学者打造的开源入门路线图与资源体系，被全球众多赏金平台列为新晋研究员首推入门读物。<br><sub>💡 针对零基础转型合法白帽的学习痛点，清晰规划了网络协议与编程基础、推荐书籍、在线靶场、会议演讲视频、必备合规工具及常见漏洞学习顺序，避免新手陷入盲目跑扫描器的误区。</sub> | `阅读仓库中的 `assets/` 分类指南（含 Basics、Setup、Tools、Vulns、Writeups），按部就班搭建个人合规…` |
| 3 | [**OWASP Web Security Testing Guide (WSTG)**](https://github.com/OWASP/wstg) | 权威测试标准、靶场与实战知识库 | `Framework` | 必看核心 | ⭐ 10.8k<br><sub>2026-12-28</sub> | 全球公认的 Web 应用程序与 Web 服务安全测试开源黄金标准指南，由 OWASP 基金会汇聚全球一线应用安全专家共同编写与持续迭代。<br><sub>💡 将 Web 与 API 安全审计拆解为信息收集、配置管理、身份认证、授权控制、会话管理、输入验证、业务逻辑与客户端安全等 12 大阶段标准化测试编号（如 WSTG-ATHZ-02），兼顾白…</sub> | `在线阅读最新稳定版文档或克隆 `OWASP/wstg` 仓库获取检查清单（Checklist），将其作为企业应用上线前安全验收或白帽全量资…` |
| 4 | [**Apple Security Bounty**](https://security.apple.com/) | 科技巨头官方 VRP 赏金计划 | `Platform` | 必看核心 | —<br><sub>持续活跃 (官方直营 VRP)</sub> | Apple 官方安全研究与漏洞赏金计划，重点激励针对 iOS、macOS、iPadOS、iCloud 与 Apple 芯片硬件安全架构的高价值深度漏洞研究。<br><sub>💡 针对 iOS/macOS 零点击内核防线、Secure Enclave、Lockdown Mode（锁定模式）绕过及私有云计算（Private Cloud Compute）提供高达百万美元…</sub> | `在 Apple Security Research 门户查阅各攻击类别的最高奖金列表与高质量报告要求，附带完整系统诊断日志、可复现工程代码…` |
| 5 | [**Bugcrowd**](https://www.bugcrowd.com) | 全球主流漏洞赏金平台 | `Platform` | 必看核心 | —<br><sub>持续活跃 (行业领军平台)</sub> | 全球头部众包安全与漏洞赏金平台之一，以精细化技能匹配引擎（CrowdMatch）、标准化 VRT 定级体系以及高密度私密赏金项目著称。<br><sub>💡 首创并开源行业广泛采用的漏洞评级分类标准（Bugcrowd VRT），拥有极其丰富的金融、SaaS 与物联网私密项目（Private Programs）邀请池以及企业级 PTaaS 众测矩…</sub> | `在平台注册 Researcher 账号，研读每个项目页面的 Brief、In-Scope / Out-of-Scope 列表及 VRT 奖…` |
| 6 | [**Google Vulnerability Reward Program (Google Bug Hunters)**](https://bughunters.google.com/) | 科技巨头官方 VRP 赏金计划 | `Platform` | 必看核心 | —<br><sub>持续活跃 (官方直营 VRP)</sub> | Google 官方统一漏洞奖励计划门户，覆盖 Google 云与 Web 服务、Chrome、Android、AI 系统及核心开源生态的顶级白帽奖励体系。<br><sub>💡 统一整合 Google Web/Cloud VRP、Android & Google Devices、Chrome Browser、Google AI VRP、开源软件（OSS VRP）及…</sub> | `访问 Google Bug Hunters 门户查阅各产品线详细规则与《非触碰资产与测试限制说明》，使用专属测试账号在合规范围内复现问题并…` |
| 7 | [**HackerOne**](https://www.hackerone.com) | 全球主流漏洞赏金平台 | `Platform` | 必看核心 | —<br><sub>持续活跃 (行业领军平台)</sub> | 全球最具影响力的白帽黑客众测与漏洞赏金聚合平台，连接数千家跨国企业、政府机构（如美国国防部 DoD）与全球超过百万名注册安全研究员。<br><sub>💡 全球体量最大的漏洞协调披露（VDP）与漏洞赏金平台；内置高价值 Hacktivity 公开披露信息流、完善的平台分诊（Triage）服务、研究者声誉积分（Signal/Impact）体系及…</sub> | `访问官网注册研究员账号并完成身份与税务合规认证（KYC/W-8BEN），优先从公开 VDP 或具有 Safe Harbor 标识的公开赏金…` |
| 8 | [**HackerOne Hacktivity**](https://hackerone.com/hacktivity) | 公开漏洞报告库与资产范围数据 | `Data/API` | 必看核心 | —<br><sub>实时更新</sub> | 全球最具实战参考价值的官方公开漏洞赏金报告流，真实呈现顶级企业已修复漏洞的技术细节、业务影响评估、官方分诊对话与实际奖金数额。<br><sub>💡 支持按漏洞类型（CWE）、目标厂商、最高赏金金额、严重等级与披露时间多维检索成千上万份经企业与白帽双方同意公开的真实漏洞原始报告与完整沟通时间线。</sub> | `直接在浏览器访问 Hacktivity 页面，通过筛选器设置 `Disclosed: true` 并按 `Severity` 或特定关键词…` |
| 9 | [**Microsoft Bug Bounty Program (MSRC)**](https://www.microsoft.com/en-us/msrc/bounty) | 科技巨头官方 VRP 赏金计划 | `Platform` | 必看核心 | —<br><sub>持续活跃 (官方直营 VRP)</sub> | 微软安全响应中心（MSRC）官方运营的全球漏洞赏金矩阵，深度覆盖企业云原生架构、操作系统虚拟化、企业身份认证与生成式 AI 服务。<br><sub>💡 围绕 Microsoft Azure 云底座、Windows Hyper-V 虚拟化隔离、Microsoft 365、Copilot AI 服务及 Identity（Entra ID）设立…</sub> | `通过 MSRC Researcher Portal 登录并阅读具体专项计划（如 Azure、AI、M365）的合格漏洞定义与测试租户隔离规…` |
| 10 | [**PortSwigger Web Security Academy**](https://portswigger.net/web-security) | 权威测试标准、靶场与实战知识库 | `Guide` | 必看核心 | —<br><sub>持续更新前沿靶场</sub> | 全球最权威的免费交互式 Web 安全在线学院与实战靶场平台，将前沿学术级 Web 安全研究成果直接转化为理论教程与可动手验证的沙箱实验。<br><sub>💡 由 Burp Suite 研发团队打造，完全免费开放近 300 个实时按需启动的在线漏洞实验环境，深度覆盖 HTTP 请求走私、Web 缓存欺骗、OAuth 2.0 缺陷、GraphQL、…</sub> | `在官网免费注册账号，遵循 Apprentice（初级）、Practitioner（进阶）至 Expert（专家）阶梯式学习路径逐一通关在线…` |
| 11 | [**Top Disclosed HackerOne Reports**](https://github.com/reddelexc/hackerone-reports) | 公开漏洞报告库与资产范围数据 | `GitHub Repo` | 强烈推荐 | ⭐ 6.85k<br><sub>2026-12-06</sub> | GitHub 高星开源仓库，将 HackerOne 历年经典高赞公开漏洞报告按漏洞类别与目标项目进行结构化聚类，极大降低白帽专题研习检索成本。<br><sub>💡 按具体漏洞成因（XSS、CSRF、SQLi、SSRF、RCE、IDOR、Subdomain Takeover、OAuth 缺陷等）与热度赞数对 HackerOne 经典高价值公开报告进行了…</sub> | `克隆或在线浏览仓库 `tops_by_bug_type/` 目录下的分类 Markdown 清单，按正在攻克的单一漏洞专题集中精读 20~…` |
| 12 | [**Awesome Bugbounty Writeups**](https://github.com/devanshbatham/Awesome-Bugbounty-Writeups) | 公开漏洞报告库与资产范围数据 | `Awesome List` | 强烈推荐 | ⭐ 6.22k<br><sub>2023-08-06</sub> | 社区高度认可的实战漏洞赏金深度复盘文章精选集，按现代 Web、API、移动端与云安全细分场景汇集全球一线白帽的独立研究博客。<br><sub>💡 超越单一平台限制，广泛收录全球顶级白帽独立技术博客关于逻辑漏洞、缓存投毒、请求走私、云元数据利用、认证绕过及组合攻击链的深度长文复盘。</sub> | `在线查阅 README 分类目录，结合 PortSwigger 靶场对应的漏洞章节交叉阅读真实企业架构下的复杂攻击链（Bug Chain）…` |
| 13 | [**Bounty Targets Data**](https://github.com/arkadiyt/bounty-targets-data) | 公开漏洞报告库与资产范围数据 | `Data/API` | 强烈推荐 | ⭐ 4.07k<br><sub>2026-12-29</sub> | 自动化定时同步各大主流赏金平台公开项目 In-Scope / Out-of-Scope 资产数据的开源仓库，为合法白帽资产范围校验与变更追踪提供标准化数据源。<br><sub>💡 每小时自动抓取并结构化导出 HackerOne、Bugcrowd、Intigriti、YesWeHack 等主流平台的公开项目授权范围（JSON 与纯文本域名列表），支持通过 Git Co…</sub> | `克隆仓库或订阅 `data/` 目录下的 `domains.txt`、`wildcards.txt` 及各平台 JSON 文件，用于合规核…` |
| 14 | [**Bugcrowd Vulnerability Rating Taxonomy (VRT)**](https://github.com/bugcrowd/vulnerability-rating-taxonomy) | 权威测试标准、靶场与实战知识库 | `Framework` | 强烈推荐 | ⭐ 586<br><sub>2026-08-26</sub> | Bugcrowd 开源的行业标准漏洞风险定级分类框架，为企业安全团队与白帽研究员建立了统一、可量化的 P1–P5 严重度评估基准。<br><sub>💡 以机器可读的 JSON 格式与清晰分类树定义了数百种细分漏洞子类的默认优先级（P1 Critical 至 P5 Informational），帮助白帽在提交报告前准确预判风险等级并减少与企…</sub> | `查阅仓库中的 `vulnerability-rating-taxonomy.json` 或官方文档视图，在撰写漏洞影响分析（Impact…` |
| 15 | [**Immunefi**](https://immunefi.com) | 全球主流漏洞赏金平台 | `Platform` | 强烈推荐 | —<br><sub>持续活跃 (Web3 头部平台)</sub> | 全球规模最大的 Web3、公链底层与 DeFi 智能合约白帽漏洞赏金平台，守护超千亿美元链上资产并累计发放逾亿美元合法白帽奖金。<br><sub>💡 Web3 领域单笔赏金天花板最高（常达数十万至千万美元级）的合规漏洞赏金平台，依据受影响资金规模（Funds at Risk）透明分级定价，并设立链上仲裁与安全港保护框架。</sub> | `在 Immunefi Explore 页面查阅各公链与 DeFi 协议的智能合约地址与 GitHub 提交哈希范围；严禁在主网直接开展破坏…` |
| 16 | [**Intigriti**](https://www.intigriti.com) | 全球主流漏洞赏金平台 | `Platform` | 强烈推荐 | —<br><sub>持续活跃</sub> | 欧洲领先的敏捷众测与漏洞赏金平台，凭借高水准人工分诊团队、透明沟通体验与符合欧盟严苛隐私合规标准的客户群深受全球白帽青睐。<br><sub>💡 在欧盟数据合规（GDPR）框架下深耕欧洲大型金融机构、航空与科技企业项目；以极高响应效率的内部专业分诊团队、高质量月度 XSS 实战挑战赛及活跃的社区研究博客闻名。</sub> | `注册 Intigriti 研究员账户并签署研究人员行为准则，可通过参与官方每月举办的线上 Web 安全挑战赛提升实战技巧，并申请欧洲本土企…` |
| 17 | [**YesWeHack**](https://www.yeswehack.com) | 全球主流漏洞赏金平台 | `Platform` | 强烈推荐 | —<br><sub>持续活跃</sub> | 总部位于欧洲并广泛拓展亚太市场的全球漏洞赏金与 VDP 管理平台，提供严格的合规托管、快速赏金结算及配套开源教育工具链。<br><sub>💡 覆盖欧洲与亚太众多政务、电信与工业巨头客户；同时维护并运营 Dojo 交互式漏洞靶场、ZeroDisclo 与 YesWeHack VDP Finder 等多项白帽社区基础设施。</sub> | `通过官网创建研究员账户并开启双因素认证与身份核验，可在 Programs 列表中筛选公开赏金项目，亦可同步使用其旗下 Dojo 平台练习新…` |
| 18 | [**disclose.io Database (diodb)**](https://github.com/disclose/diodb) | 公开漏洞报告库与资产范围数据 | `Data/API` | 前沿追踪 | ⭐ 1.09k<br><sub>2026-11-09</sub> | 开源社区驱动的全球漏洞披露计划（VDP）与安全港（Safe Harbor）政策数据库，致力于推动白帽善意安全研究法律免责保护条款的全球标准化。<br><sub>💡 提供开放的 JSON/CSV 全球企业漏洞披露与赏金计划清单，明确标注各机构是否提供双边或单边法律安全港（Safe Harbor）保护、官方安全联系通道及 PGP 公钥信息。</sub> | `检索 `program-list.json` 或访问配套平台核查目标机构是否已采纳标准安全港免责政策，辅助独立安全研究员在发现野生高危漏洞…` |
| 19 | [**Awesome Bug Bounty**](https://github.com/djadmin/awesome-bug-bounty) | 权威测试标准、靶场与实战知识库 | `Awesome List` | 进阶扩展 | ⭐ 6.04k<br><sub>2026-03-07</sub> | GitHub 早期创立且影响力广泛的漏洞赏金全生态 Awesome List 导航仓库，系统整合独立企业赏金目录、方法论资料与白帽工具链链接。<br><sub>💡 一站式汇集各大主流众测平台、数百个企业独立漏洞赏金/VDP 官方链接、经典白帽书籍、开源侦察辅助脚本及高质量演讲幻灯片，适合作为全局生态导航索引。</sub> | `通过仓库目录快速检索尚未接入综合平台但独立运营官方赏金页面的科技、金融与电商企业 VDP 入口，提交前务必二次核实目标企业官网当前生效政策。` |
| 20 | [**Bug Bounty Reference**](https://github.com/ngalongc/bug-bounty-reference) | 公开漏洞报告库与资产范围数据 | `Awesome List` | 进阶扩展 | ⭐ 4.33k<br><sub>2024-07-31</sub> | 按 OWASP 漏洞分类体系组织的经典漏洞赏金报告与白帽实战案例参考目录，是理解各类 Web 业务逻辑漏洞演进脉络的重要文献索引。<br><sub>💡 受 OWASP Top 10 启发按漏洞类别精心编排数千篇早期至中期的里程碑式漏洞赏金披露报告，涵盖大量业务逻辑缺陷、竞争条件（Race Condition）与权限绕过经典案例。</sub> | `通过 GitHub 页面按漏洞分类标签快速检索历史经典案例，适合安全工程师在设计企业自身业务安全测试用例与威胁建模时作为反面教材参考。` |
| 21 | [**Meta Bug Bounty**](https://bugbounty.meta.com/) | 科技巨头官方 VRP 赏金计划 | `Platform` | 进阶扩展 | —<br><sub>持续活跃 (官方直营 VRP)</sub> | Meta 官方漏洞奖励计划门户，聚焦超大规模社交网络业务逻辑安全、端到端加密通信（WhatsApp）、混合现实终端及开源 AI 组件防护。<br><sub>💡 覆盖 Facebook、Instagram、WhatsApp、Quest VR/AR 硬件与 Meta AI 生态，支持为研究员分配隔离的合规测试沙箱账号并提供白帽专属客户端分析通道与 R…</sub> | `在 Meta Bug Bounty 门户阅读合规政策并生成专用测试账户（Test Accounts），确保一切逻辑越权或隐私泄漏测试仅在自…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] AI 与大模型专项赏金赛道（如 Google AI VRP、Microsoft AI Bug Bounty）：围绕提示词注入跨租户越权、智能体工具调用劫持与模型沙箱逃逸的新型奖励规则演进
- [ ] 安全港（Safe Harbor）与 RFC 9116 (security.txt) 自动化普及：企业机器可读漏洞披露策略与白帽法律免责保护条款的全球标准化进程
- [ ] 智能化漏洞分诊（AI-Assisted Triage）与防滥用治理：各大赏金平台利用大模型辅助 PoC 复现核验、重复报告去重及低质生成式垃圾报告拦截机制
- [ ] 持续渗透测试即服务（PTaaS）与众测赏金融合：HackerOne、Bugcrowd、Intigriti 将合规审计（ISO 27001/SOC2）与按效付费赏金池深度打通的商业模式演进
- [ ] 跨链基础设施与零知识证明（ZK）高额赏金：Immunefi 等平台针对 L2 Rollup、跨链桥形式化验证盲区与密码学原语漏洞的超百万美元级悬赏机制
- [ ] 协同漏洞挖掘（Collaboration & Split Bounty）与实时结对猎洞生态：跨地域领域专家（如云原生架构 + 业务逻辑审计）联合提交复杂攻击链（Exploit Chain）的分账机制

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
