# 12. 网络安全、AppSec、LLM 安全与 Bug Bounty 顶级合集

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/#cat=cybersec-awesome-lists) · [📥 待补充留空区](../BACKLOG.md)

> 系统汇编 GitHub 最高星网络安全导航合集（awesome-security、蓝队与应急响应）、应用安全权威标准（awesome-appsec、OWASP 核心工程体系）、合法授权 Bug Bounty 生态与防御规则校验库，以及 MITRE ATT&CK / ATLAS 与 LLM 安全前沿治理框架。

**本专题统计**：收录 **13** 条精选资源 ｜ GitHub 累计 **180,744** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、开源安全知识体系的四维演进脉络
现代企业网络安全架构已从传统的单点边界防护，演进为涵盖**基础设施蓝队纵深防御、应用安全左移（AppSec / DevSecOps）、合规白帽众测协同（Bug Bounty）与原生人工智能安全（LLMSecOps）**的四维一体工程体系。在 GitHub 开源生态中，以 `sbilly/awesome-security`、`fabacab/awesome-cybersecurity-blueteam` 与 `paragonie/awesome-appsec` 为代表的顶级高星导航合集，系统沉淀了经跨行业实战检验的开源防御工具链；配合 OWASP 旗舰工程矩阵（ASVS 验证标准、WSTG 测试指南、Cheat Sheet 防御手册与 API Security 规范），为研发与安全团队提供了从架构设计到上线验收的可量化安全基线。

### 二、结构化威胁矩阵与合规白帽生态
面对高频演化的复杂威胁，安全运营（SOC）正全面转向基于结构化威胁模型的量化检测工程。**MITRE ATT&CK** 通过标准化的 STIX 数据模型统一了企业、云原生与移动环境的战术、技术与过程（TTPs）描述语言，成为评估 SIEM/EDR 告警覆盖率的行业标尺。在外部安全协同层面，开源社区通过 `disclose/diodb`（漏洞披露安全港数据库）与 `arkadiyt/bounty-targets-data`（自动化授权范围数据集）确立了严格的法律免责与资产测试边界；而诸如 `PayloadsAllTheThings` 等漏洞特征用例集，在严格限定于合法授权评估与防守方自查的前提下，已成为企业开展 WAF/RASP 防护规则回归验证与输入过滤健壮性核查的关键基准库。

### 三、LLM 与智能体安全的新型纵深防线
随着大语言模型（LLM）、检索增强生成（RAG）与自主智能体（Agent）深度接入企业核心业务流，提示词注入（Prompt Injection）、过度代理权限（Excessive Agency）、训练数据投毒及外部工具调用越权构成了全新的高危攻击面。**MITRE ATLAS** 率先构建了针对 AI/ML 系统的对抗威胁全景矩阵，与 **OWASP Top 10 for LLM Applications**、**OWASP AI 安全与隐私指南**及 `corca-ai/awesome-llm-security` 开源生态深度互补，引领企业将传统 DevSecOps 升级为融合运行时输入输出护栏（Guardrails）、自动化模型合规评测与最小权限沙箱隔离的下一代 AI 安全治理体系。

## ⚡ 实操落地路线

1. 威胁矩阵建模与暴露面识别：对照 MITRE ATT&CK（传统与云原生架构）及 MITRE ATLAS（AI 与大模型系统）梳理业务核心资产潜在的 TTPs 威胁路径。
2. 安全左移与工程基线固化：基于 OWASP ASVS、API Security 与 Cheat Sheet Series 建立安全编码规范，并通过 DevSecOps 工具链将 SAST/SCA/密钥审计嵌入 CI/CD 流水线。
3. 授权边界锁定与防御规则回归校验：依托 Disclose.io 安全港条款与 Bounty Targets Data 严格核验合法授权范围，采用 OWASP WSTG 标准及防御校验特征集对 WAF/RASP 与输入校验器执行回归测试。
4. LLM 与智能体运行时安全加固：依据 OWASP LLM Top 10 与 AI 安全隐私指南，在模型推理层、RAG 检索层与 Agent 工具调用层部署提示词注入护栏与最小权限沙箱。
5. 蓝队监控狩猎与闭环应急响应：接入开源威胁情报源（CTI）与蓝队防御组件持续监测失陷指标，结合标准化 DFIR 应急响应剧本实现快速隔离处置与基线迭代。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["威胁矩阵建模 (MITRE ATT&CK / ATLAS)"] --> B["应用安全左移基线 (OWASP ASVS / CheatSheets)"]
    A --> C["LLM 与 AI 安全治理 (OWASP LLM Top 10 / Guardrails)"]
    B --> D["合规授权验证与防御回归 (WSTG / 规则校验库)"]
    C --> D
    E["公开赏金与安全港边界 (Disclose.io / Bounty Scopes)"] --> D
    D --> F["蓝队监控与应急响应闭环 (BlueTeam / CTI / DFIR)"]
    F --> A
```

## 📚 精选索引表（共 13 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**PayloadsAllTheThings**](https://github.com/swisskyrepo/PayloadsAllTheThings) | 合规 Bug Bounty 与防御校验参考 | `GitHub Repo` | 必看核心 | ⭐ 84.0k<br><sub>2026-12-28</sub> | （仅作防御校验参考）Web 应用安全漏洞特征用例与防御核查知识库，广泛用于安全网关规则回归验证与输入过滤健壮性测试。<br><sub>💡 系统梳理各类 Web 与云架构常见安全缺陷的触发向量、畸形输入特征与对应的修复核查清单（Checklists），特征覆盖极为全面。</sub> | `仅限作为防御侧校验与合法授权评估参考：用于企业 WAF/RASP 防护规则回归测试、输入验证器边界单元测试及安全编码防御复核。` |
| 2 | [**OWASP Cheat Sheet Series**](https://github.com/OWASP/CheatSheetSeries) | AppSec 与 DevSecOps 权威体系 | `Guide` | 必看核心 | ⭐ 34.7k<br><sub>2026-12-28</sub> | 面向一线研发与安全架构师的应用安全防御速查手册合集，将复杂安全规范浓缩为可直接落地的工程检查项。<br><sub>💡 提供百余篇高密度、强实操性的专题安全备忘录，覆盖身份认证、JWT、密码存储、SSRF 防御、微服务安全与密钥生命周期管理。</sub> | `在系统架构评审与代码审查（Code Review）阶段直接查阅对应技术专题的防御清单与代码示例。` |
| 3 | [**Awesome Security**](https://github.com/sbilly/awesome-security) | 全景安全与蓝队防御导航 | `Awesome List` | 必看核心 | ⭐ 15.3k<br><sub>2026-01-11</sub> | GitHub 极具影响力的综合性信息安全开源软件、基础库、防御工具与技术文档精选合集。<br><sub>💡 按网络、Web、容器、端点、密码学、日志审计与系统加固等维度系统分层，是开源安全架构选型最经典的全景式入口之一。</sub> | `在线查阅仓库分类目录，作为企业构建纵深防御基础设施与选型开源安全组件的技术索引表。` |
| 4 | [**Awesome AppSec**](https://github.com/paragonie/awesome-appsec) | AppSec 与 DevSecOps 权威体系 | `Awesome List` | 必看核心 | ⭐ 7.18k<br><sub>2026-11-25</sub> | 由知名密码学与应用安全团队维护的 AppSec 学习与工程资源精选库，重点赋能开发者构建内生安全的软件系统。<br><sub>💡 按通用安全工程与具体编程语言（PHP、Python、Java、JavaScript、Go、Rust 等）精细分类，强调密码学正确性与根源性安全编码。</sub> | `按技术栈检索安全编码规范、图书、合规演练靶场与架构设计指南，用于研发团队 AppSec 体系化培训。` |
| 5 | [**Awesome Cybersecurity Blue Team**](https://github.com/fabacab/awesome-cybersecurity-blueteam) | 全景安全与蓝队防御导航 | `Awesome List` | 必看核心 | ⭐ 5.76k<br><sub>2024-07-15</sub> | 专为企业蓝队与安全防御工程师打造的权威资源目录，系统汇总防御体系建设所需的工具、实战指南与架构规范。<br><sub>💡 深度覆盖 SIEM/EDR 安全监控、零信任网络、DevSecOps、欺骗防御（蜜罐）、云原生加固与合规审计，完全聚焦防守方实战工程需求。</sub> | `通过 README 专题锚点按防御域检索对应开源工具链与蓝队架构建设指南。` |
| 6 | [**OWASP Top 10 for Large Language Model Applications**](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications) | 威胁矩阵与 LLM / AI 安全治理 | `Framework` | 必看核心 | ⭐ 1.57k<br><sub>2026-08-05</sub> | 生成式 AI 与大语言模型应用安全的国际权威风险基线框架，系统界定 LLM 应用十大高危风险场景与工程化缓解策略。<br><sub>💡 深度剖析提示注入（LLM01）、敏感信息泄露、供应链脆弱性、数据与模型投毒、不当输出处理及过度代理权限（Excessive Agency）等关键风险与防御架构。</sub> | `作为企业上线大模型对话系统、RAG 知识检索及自主智能体工作流前的强制性安全架构评审清单。` |
| 7 | [**MITRE ATT&CK STIX Data**](https://github.com/mitre-attack/attack-stix-data) | 威胁矩阵与 LLM / AI 安全治理 | `Framework` | 必看核心 | ⭐ 774<br><sub>2026-12-23</sub> | 全球网络安全攻防建模基石 MITRE ATT&CK 框架的官方结构化威胁知识库，统一了威胁情报、红蓝紫队演练与检测工程的度量语言。<br><sub>💡 以标准 STIX 2.0/2.1 JSON 格式完整输出 Enterprise、Mobile 与 ICS 矩阵的战术、技术、子技术、缓解措施（Mitigations）及检测数据源映射。</sub> | `通过 Python SDK（mitreattack-python）或 ATT&CK Navigator 加载 STIX 数据，量化评估企业…` |
| 8 | [**Awesome Threat Intelligence**](https://github.com/hslatman/awesome-threat-intelligence) | 全景安全与蓝队防御导航 | `Awesome List` | 强烈推荐 | ⭐ 11.0k<br><sub>2026-10-30</sub> | 网络威胁情报（CTI）全景资源合集，汇集高质量开源情报源、指标聚合框架与失陷指标（IoC）分析工具。<br><sub>💡 系统整合免费与开源威胁情报源（Feeds）、STIX/TAXII 交换标准、MISP/OpenCTI 等情报管理平台及威胁狩猎方法论。</sub> | `按情报源类型、数据格式与分析平台查阅并接入企业威胁情报聚合与告警富化流水线。` |
| 9 | [**Awesome Bug Bounty Tools**](https://github.com/vavkamil/awesome-bugbounty-tools) | 合规 Bug Bounty 与防御校验参考 | `Awesome List` | 强烈推荐 | ⭐ 6.56k<br><sub>2026-12-19</sub> | 按安全评估阶段精细分类的白帽审计与外部攻击面测绘开源工具索引库。<br><sub>💡 围绕外部攻击面管理（EASM）与合法安全评估流程分类，重点覆盖子域名测绘、DNS 解析审计、配置错误识别与自动化巡检工具。</sub> | `仅限在明确获得目标资产授权的前提下，从中挑选资产测绘与安全基线巡检工具构建企业自查流水线。` |
| 10 | [**OWASP Application Security Verification Standard (ASVS)**](https://github.com/OWASP/ASVS) | AppSec 与 DevSecOps 权威体系 | `Framework` | 强烈推荐 | ⭐ 3.94k<br><sub>2026-12-08</sub> | OWASP 旗舰级应用安全验证标准框架，为安全架构设计、安全开发与安全评估提供分级可量化的验证基线。<br><sub>💡 定义 L1（全应用基线）、L2（敏感数据标准防护）与 L3（高价值核心关键系统）三级递进式安全控制要求，支持导出 JSON/CSV 对接研发管理流。</sub> | `导入企业安全需求管理平台，作为软件开发生命周期（SDLC）架构安全验收与合规审计的量化基准。` |
| 11 | [**OWASP AI Security and Privacy Guide**](https://github.com/OWASP/www-project-ai-security-and-privacy-guide) | 威胁矩阵与 LLM / AI 安全治理 | `Guide` | 前沿追踪 | ⭐ 450<br><sub>2026-12-27</sub> | 覆盖人工智能系统全生命周期安全架构与数据隐私合规的官方指南，系统阐述模型抗干扰鲁棒性与隐私保护工程实践。<br><sub>💡 将传统信息安全控制与机器学习数据隐私保护（差分隐私、联邦学习、训练数据最小化与模型遗忘权）深度融合，对齐国际 AI 合规法案。</sub> | `作为跨职能团队（安全、算法、法务合规）制定企业级 AI 研发治理规范与隐私影响评估（PIA）的指导文档。` |
| 12 | [**Ultimate DevSecOps Library**](https://github.com/sottlmarek/DevSecOps) | AppSec 与 DevSecOps 权威体系 | `Awesome List` | 进阶扩展 | ⭐ 7.00k<br><sub>2026-12-14</sub> | 系统化的 DevSecOps 工程工具链与实践指南大全，助力研发运维团队将自动化安全控制无缝嵌入交付流水线。<br><sub>💡 按 CI/CD 安全左移环节完整归类 SAST、DAST、SCA 依赖审计、硬编码密钥扫描、SBOM 生成与容器镜像签名验证工具。</sub> | `在搭建自动化安全流水线时按阶段检索开源扫描引擎与策略即代码（Policy-as-Code）组件。` |
| 13 | [**Awesome Cloud Security**](https://github.com/4ndersonLin/awesome-cloud-security) | 全景安全与蓝队防御导航 | `Awesome List` | 进阶扩展 | ⭐ 2.54k<br><sub>2026-03-17</sub> | 聚焦公有云与云原生基础设施的安全审计、态势管理、合规配置核查与架构最佳实践合集。<br><sub>💡 跨 AWS、Azure、GCP 与 Kubernetes 梳理云安全态势管理（CSPM）、基础设施即代码（IaC）静态扫描及 IAM 权限审计工具。</sub> | `在多云架构设计与云原生安全基线核查时按云厂商与防护层级检索适配的开源审计工具。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 多智能体（Multi-Agent）与 MCP 协议安全治理：跨 Agent 信任边界隔离、工具投毒（Tool Poisoning）检测与运行时动态权限最小化机制。
- [ ] 自动化 AI 红蓝对抗与连续护栏评测（LLMSecOps）：结合 MITRE ATLAS 对抗矩阵在 CI/CD 流水线中实现提示词注入与敏感数据防泄漏的自动化回归压测。
- [ ] 威胁检测工程代码化（Detection-as-Code）：基于 MITRE ATT&CK STIX 结构化数据实现威胁覆盖率量化映射与跨平台 SIEM/EDR 规则自动编排。
- [ ] 标准化漏洞披露与白帽安全港普及：依托 RFC 9116（security.txt）与 Disclose.io 结构化协议库推动企业建立清晰免责边界与自动化授权资产同步机制。
- [ ] 从 SBOM 向 AI-BOM 演进的供应链安全审计：覆盖开源代码依赖、预训练模型权重、RAG 知识库数据源及微调管线的全生命周期完整性校验。
- [ ] 非人类身份（NHI）与多云悬空资产治理：针对微服务令牌、Agent API 凭证及失效云 DNS 解析记录的持续攻击面收敛技术。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
