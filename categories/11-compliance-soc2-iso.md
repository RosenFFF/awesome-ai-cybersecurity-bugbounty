# 11. 安全合规自动化 (SOC 2 / ISO 27001 / 等保) 与开源 GRC

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/#cat=compliance-soc2-iso) · [📥 待补充留空区](../BACKLOG.md)

> 面向出海 SaaS 与现代企业的开源 GRC（治理、风险与合规）及安全合规自动化全景技术栈，涵盖 SOC 2、ISO 27001、GDPR 与中国等保 2.0 多框架交叉映射平台、云与主机 CIS 基线持续取证加固工具、NIST OSCAL 合规即代码引擎，以及大客户安全尽调问卷（CAIQ/SIG/VSAQ）无幻觉自动应答体系。

**本专题统计**：收录 **18** 条精选资源 ｜ GitHub 累计 **19,405** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、 出海安全准入壁垒与开源 GRC 范式演进

对于出海 SaaS 与全球化科技企业而言，通过 **SOC 2 Type II**、**ISO/IEC 27001**、**GDPR** 认证并高效回复欧美大客户采购前的安全尽调问卷（如 CSA CAIQ、SIG、Google VSAQ），已是拿下企业级订单的刚性门槛；而兼顾国内政企市场的团队还需同步满足**网络安全等级保护 2.0（GB/T 22239-2019）**。传统的“电子表格 + 截图拼凑”人工迎审模式不仅耗时数月、极易在审计观察期内发生控制失效，而商业合规 SaaS（如 Vanta、Drata）往往伴随每年数万美元的订阅成本及敏感云架构权限外授顾虑。由此，**自托管开源 GRC 平台 + 合规即代码（Compliance-as-Code）**已成为现代安全工程团队构建自主可控合规体系的主流架构。

### 二、 四层现代开源安全合规自动化技术栈

1. **多框架统一映射中枢（Open-Source GRC）**：以 **CISO Assistant**、**Openlane**、**Comp AI**、**Probo** 与 **Eramba** 为核心，建立风险登记册、资产供应商台账（TPRM）与统一控制矩阵，实现“一次底层取证，跨 SOC 2 / ISO 27001 / GDPR / 等保多标准自动复用（Cross-walking）”。
2. **云原生态势与持续证据采集（CSPM & SQL Audit）**：依托 **Prowler** 与 **Steampipe / Powerpipe** 对 AWS、GCP、Azure、Kubernetes 及 GitHub 执行定时 API 巡检，自动生成多因素认证（MFA）、静态加密、网络隔离与日志留存等不可篡改的技术证据。
3. **主机基线核查与声明式加固（CIS & SCAP/OSCAL）**：将 **CIS Benchmarks** 权威基线转化为 **OpenSCAP**、**ComplianceAsCode**、**kube-bench** 与 **Ansible-Lockdown** 的自动化扫描及修复剧本，并通过 **NIST OSCAL** 标准推进系统安全计划（SSP）与评估结果的机器可读化。
4. **信任中心与无幻觉问卷自动应答**：通过自托管 **Trust Center** 自助分发 NDA 门禁下的合规报告以削减问卷总量；针对定制化安全问卷，基于 **Google VSAQ / CAIQ** 结构化知识库与本地大模型（BYOK/Ollama）RAG 流水线生成附带精确策略条款引用的答复，将大客户安全审查周期从数周压缩至数小时。

## ⚡ 实操落地路线

1. 步骤 1：范围界定与跨框架控制对齐 —— 部署 CISO Assistant、Openlane 或 Probo 作为单一事实中枢，导入目标市场标准（SOC 2、ISO 27001、GDPR 或等保 2.0），通过统一控制映射表完成差距分析（Gap Analysis）与适用性声明（SoA）。
2. 步骤 2：政策即代码与组织治理落地 —— 利用 StrongDM Comply、Comp AI 或 Claude GRC Skills 结合企业真实技术栈编写版本化的安全制度（访问控制、事件响应、变更管理、供应商评估），并在 Git 与工单系统中固化定期审批留痕。
3. 步骤 3：主机与容器 CIS 基线自动收敛 —— 依据 CIS Benchmarks 与等保安全计算环境要求，使用 OpenSCAP + ComplianceAsCode 及 kube-bench 扫描服务器与 K8s 集群，借助 Ansible-Lockdown Playbooks 批量修复配置漂移。
4. 步骤 4：多云环境持续取证流水线 —— 在 CI/CD 或定时调度中运行 Prowler 与 Steampipe/Powerpipe，按日自动采集云账号 IAM MFA、存储加密、备份恢复与审计日志合规报表，回传至开源 GRC 平台或导出为 NIST OSCAL 证据包。
5. 步骤 5：信任中心发布与大客户问卷自动应答 —— 上线自托管 Trust Center 提供 NDA 保护下的合规报告自助下载，并基于已审制度库与 Google VSAQ / CAIQ 标准模板搭建本地 RAG 知识库，实现带证据溯源的大客户安全尽调问卷快速应答。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Frameworks["全球与本地合规标准"]
        F1["SOC 2 Type I / II"]
        F2["ISO 27001 / GDPR / NIS2"]
        F3["中国等保 2.0 (GB/T 22239)"]
    end
    subgraph CaC["基础设施取证与基线加固层"]
        C1["CIS Benchmarks / Ansible-Lockdown"]
        C2["OpenSCAP / ComplianceAsCode"]
        C3["Prowler / Steampipe / kube-bench"]
    end
    subgraph GRC["开源 GRC 与统一控制中枢"]
        G1["CISO Assistant / Eramba"]
        G2["Openlane / Comp AI / Probo"]
        G3["NIST OSCAL 机器可读模型"]
    end
    subgraph Delivery["大客户信任交付与自动应答"]
        D1["自托管 Trust Center 信任中心"]
        D2["VSAQ / CAIQ 问卷本地 RAG 自动应答"]
        D3["第三方审计所标准化证据包"]
    end
    Frameworks -->|"控制项拆解"| GRC
    CaC -->|"持续巡检证据流 & 自动修复记录"| GRC
    GRC -->|"单点取证跨框架复用"| Delivery
```

## 📚 精选索引表（共 18 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**CISO Assistant Community**](https://github.com/intuitem/ciso-assistant-community) | 开源 GRC 与合规自动化平台 | `Platform` | 必看核心 | ⭐ 4.83k<br><sub>2026-12-29</sub> | 一站式开源 GRC 与网络安全态势管理旗舰平台，帮助企业在不依赖昂贵商业 SaaS 的前提下完成多标准统一合规治理与风险登记。<br><sub>💡 内置 200+ 全球合规标准（ISO 27001、SOC 2、NIST CSF、NIS2、GDPR、PCI-DSS 等）自动控制映射，集成风险量化（CRQ）、第三方风险管理（TPRM）与审…</sub> | `通过官方 Docker Compose 脚本一键私有化部署本地 GRC 服务，导入目标合规框架即可开展差距评估与跨标准证据复用。` |
| 2 | [**ComplianceAsCode Content**](https://github.com/ComplianceAsCode/content) | 合规即代码、OSCAL 与 CIS 基线加固 | `Framework` | 必看核心 | ⭐ 2.89k<br><sub>2026-12-28</sub> | 全球规模最大的开源“合规即代码”安全策略与修复规则仓库，打通从安全合规标准条文到自动化加固脚本的最后一公里。<br><sub>💡 统一维护跨 RHEL、Ubuntu、Fedora、OpenShift 等平台的 CIS、NIST 800-53、PCI-DSS、STIG 合规规则，并可一次构建同时输出 SCAP 数据流、…</sub> | `可直接下载官方发布的 scap-security-guide 预编译包配合 OpenSCAP 扫描，或提取生成的 Ansible Play…` |
| 3 | [**Comp AI**](https://github.com/trycompai/comp) | 开源 GRC 与合规自动化平台 | `Platform` | 必看核心 | ⭐ 2.25k<br><sub>2026-12-28</sub> | AI 原生的开源合规自动化平台，专为出海初创与成长型 SaaS 团队快速通过 SOC 2、ISO 27001、HIPAA 及 GDPR 审查而设计。<br><sub>💡 直接对标 Vanta 与 Drata 的开源替代方案，提供结合企业技术栈上下文的 AI 合规策略生成、云端与终端持续控制监控以及自动化证据采集集成。</sub> | `使用 Docker 自托管部署 Community Edition（AGPL-3.0），连接 AWS/GCP/GitHub 连接器开启 S…` |
| 4 | [**OpenSCAP**](https://github.com/OpenSCAP/openscap) | 合规即代码、OSCAL 与 CIS 基线加固 | `Security Tool` | 必看核心 | ⭐ 1.88k<br><sub>2026-12-10</sub> | Linux 与企业操作系统安全配置核查的基石级开源 SCAP 引擎，广泛用于政企、金融及云主机自动化合规验证。<br><sub>💡 通过美国 NIST SCAP 1.2 官方认证，提供核心 C 库与 oscap 命令行工具，支持解析 XCCDF、OVAL、CPE 标准数据流完成主机基线扫描、打分与自动修复。</sub> | `在 Linux 发行版直接通过包管理器安装 openscap-scanner，运行 oscap xccdf eval 加载安全基线 Pro…` |
| 5 | [**Openlane Core**](https://github.com/theopenlane/core) | 开源 GRC 与合规自动化平台 | `Platform` | 必看核心 | ⭐ 366<br><sub>2026-12-29</sub> | 秉持“证明信任的软件自身必须可被审计”理念打造的开发者优先开源合规自动化平台，覆盖 SOC 2、ISO 27001 与 NIST 800-53。<br><sub>💡 采用 Go + Ent + OpenFGA 构建，原生内置细粒度权限（SSO/2FA 不设付费墙）、云与 GitHub 暴露面自动取证、人员供应商台账以及可定制的品牌化信任中心（Trust…</sub> | `支持 Docker 容器化自托管部署或通过 GraphQL API 与 CI/CD 流水线对接，自动化同步云基础设施合规证据。` |
| 6 | [**CIS Benchmarks**](https://www.cisecurity.org/cis-benchmarks) | 合规即代码、OSCAL 与 CIS 基线加固 | `Guide` | 必看核心 | —<br><sub>持续更新 (2026)</sub> | 全球公认的基础设施、云平台与基础软件安全配置基线权威指南，是支撑 SOC 2、ISO 27001 与等保技术控制落地的行业事实标准。<br><sub>💡 由全球安全专家共识制定，覆盖 100+ 产品族（Linux/Windows、AWS/GCP/Azure、Kubernetes、Docker、PostgreSQL 等），分为兼顾业务可用性的…</sub> | `从 CIS 官网免费注册下载对应技术栈的基准规范文档，结合 Prowler、kube-bench、OpenSCAP 或 Ansible-L…` |
| 7 | [**Probo**](https://github.com/getprobo/probo) | 开源 GRC 与合规自动化平台 | `Platform` | 强烈推荐 | ⭐ 1.62k<br><sub>2026-12-29</sub> | 面向工程与安全团队的 AI 原生开源 GRC 平台，以 CLI/API/MCP 驱动的方式重塑 SOC 2、ISO 27001 与 GDPR 持续合规体验。<br><sub>💡 采用宽松 MIT 开源协议，原生提供 MCP（Model Context Protocol）服务接口、GraphQL API 与 prb 命令行工具，支持 AI 智能体直接读写风险台账与维…</sub> | `通过 docker compose 启动本地实例，或配置 MCP 客户端与 prb CLI 在研发工作流中自动化管理制度文档与供应商评估。` |
| 8 | [**NIST OSCAL**](https://github.com/usnistgov/OSCAL) | 合规即代码、OSCAL 与 CIS 基线加固 | `Framework` | 强烈推荐 | ⭐ 995<br><sub>2026-12-25</sub> | NIST 官方发布的开放安全控制评估语言（OSCAL）标准与数据模型仓库，是现代 GRC 工程化与机器自动审计的国际底层协议。<br><sub>💡 定义覆盖控制目录（Catalog）、基线配置（Profile）、系统安全计划（SSP）、评估计划与评估结果的全栈 JSON/YAML/XML 标准数据模型，消除跨 GRC 工具的数据孤岛。</sub> | `引入仓库中的 JSON/YAML Schema 与 NIST SP 800-53 控制目录，在自动化合规流水线中校验并生成标准化的机器可读…` |
| 9 | [**Google VSAQ (Vendor Security Assessment Questionnaires)**](https://github.com/google/vsaq) | 安全问卷自动应答与供应商风险审查 | `Framework` | 强烈推荐 | ⭐ 854<br><sub>2021-01-11</sub> | Google 官方开源的供应商安全尽职调查问卷引擎与标准题库，是理解欧美科技巨头采购安全审查逻辑的权威实战范本。<br><sub>💡 内置经过大规模实战检验的动态问卷逻辑与四大标准题库模板（Web 应用安全、基础设施安全、物理与数据中心安全、安全与隐私管理体系），支持导出结构化 JSON 答卷。</sub> | `克隆仓库构建静态或本地 Web 评估端，既可用于出海 SaaS 上线前模拟欧美大客户安全尽调自测，也可作为自身采购第三方供应商的 TPRM…` |
| 10 | [**Ansible-Lockdown CIS Hardening Roles (UBUNTU22-CIS)**](https://github.com/ansible-lockdown/UBUNTU22-CIS) | 合规即代码、OSCAL 与 CIS 基线加固 | `GitHub Repo` | 强烈推荐 | ⭐ 263<br><sub>2026-12-29</sub> | 生产级开源 CIS Benchmark 自动化主机加固 Ansible 角色代表作，与只读扫描工具互补实现“发现即修复”的合规闭环。<br><sub>💡 模块化覆盖数百条 CIS 控制项修复逻辑，支持通过标签灵活开关 Level 1 / Level 2 规则与豁免项，并配套 Goss 审计验证测试，同组织还提供 RHEL8/9、Ubuntu…</sub> | `通过 ansible-galaxy 安装角色，在测试环境调整 defaults/main.yml 变量排除业务冲突项后，批量推送到生产服务…` |
| 11 | [**Eramba Community**](https://www.eramba.org) ([GitHub](https://github.com/eramba/docker)) | 开源 GRC 与合规自动化平台 | `Platform` | 强烈推荐 | ⭐ 89<br><sub>2026-12-22</sub> | 业内最成熟的社区开源企业级 GRC 骨干系统之一，适合需要严谨内部控制工作流、深度风险登记册与可预测成本的中大型组织。<br><sub>💡 深耕传统企业级 GRC 多年，提供高度结构化的风险矩阵、内部控制定期测试（Internal Controls）、资产与第三方合同审查、异常豁免审批与政策签收追踪。</sub> | `通过官方 eramba/docker 编排仓库拉取容器镜像一键部署社区版，导入 ISO 27001 或 SOC 2 控制包配置周期性内审任…` |
| 12 | [**Awesome Security Questionnaires**](https://github.com/accountmade/awesome-security-questionnaires) | 安全问卷自动应答与供应商风险审查 | `Awesome List` | 强烈推荐 | ⭐ 4<br><sub>2026-07-16</sub> | 面向出海软件企业应对大客户安全审查问卷的精选开源工具、标准题库模板、信任中心与自动应答工程实践指南。<br><sub>💡 专为“答卷方（B2B SaaS 供应商）”视角打造，系统梳理 CSA CAIQ、SIG、VSAQ、HECVAT 标准差异，汇总本地优先（Local-First/BYOK）RAG 自动填表工…</sub> | `查阅指南构建企业内部单一事实来源（如结构化 SECURITY.md 与已审答卷库），配合收录的开源 RAG 工具自动化批处理客户发来的 E…` |
| 13 | [**Claude Skills: Governance, Risk, and Compliance (GRC)**](https://github.com/Sushegaad/Claude-Skills-Governance-Risk-and-Compliance) | 等保 2.0 本地合规与 AI GRC 智能体技能 | `Agent Skill` | 前沿追踪 | ⭐ 1.24k<br><sub>2026-12-22</sub> | 专为 AI 智能体打造的开源多标准 GRC 专家技能集，赋能研发与安全团队在代码仓内快速完成跨框架差距分析与合规制度编撰。<br><sub>💡 将资深 GRC 顾问方法论封装为模块化 AI Agent 技能包，支持针对 ISO 27001:2022、SOC 2、GDPR、HIPAA、PCI-DSS、FedRAMP 自动生成差距评估…</sub> | `将仓库中的 GRC Skill 定义加载至支持 Agent Skills 的 AI 研发助手中，结合项目架构文档执行交互式合规审计就绪度评…` |
| 14 | [**Compliance Trestle**](https://github.com/oscal-compass/compliance-trestle) | 合规即代码、OSCAL 与 CIS 基线加固 | `Security Tool` | 前沿追踪 | ⭐ 302<br><sub>2026-12-22</sub> | OSCAL-Compass 社区核心 Python 工具链，让企业能够利用 GitOps 与持续集成流水线落地基于 NIST OSCAL 的合规即代码治理。<br><sub>💡 支持将数万行的复杂 OSCAL JSON/YAML 文档双向拆解为架构师与研发易于协作审阅的 Markdown 文件，并在 Git CI/CD 中强制执行 Schema 校验与证据拼装。</sub> | `通过 pip install compliance-trestle 安装 CLI，使用 trestle author 命令在 Git 仓库…` |
| 15 | [**StrongDM Comply**](https://github.com/strongdm/comply) | 开源 GRC 与合规自动化平台 | `GitHub Repo` | 进阶扩展 | ⭐ 1.59k<br><sub>2022-07-21</sub> | 开创性的“政策即代码（Policy-as-Code）”开源 SOC 2 文档流水线与自动化合规工单调度工具。<br><sub>💡 将安全合规制度（Policy）纳入 Git 版本管理，由 Markdown 模板自动渲染审美专业的审计级 PDF 文档，并对接 Jira/GitHub Issues 自动派发年度/季度合规…</sub> | `使用 Go 编译或下载 comply CLI，执行 comply init 初始化 SOC 2 策略仓库并通过 comply build…` |
| 16 | [**Awesome Compliance**](https://github.com/getprobo/awesome-compliance) | 等保 2.0 本地合规与 AI GRC 智能体技能 | `Awesome List` | 进阶扩展 | ⭐ 125<br><sub>2026-01-15</sub> | 全面覆盖国际主流信息安全与数据隐私标准、开源合规工具链及审计就绪检查清单的高质量社区导航库。<br><sub>💡 按全球法规与框架（SOC 2、ISO 27001、GDPR、HIPAA、NIS2、DORA）、开源 GRC 平台、策略模板库、云审计工具与审计机构选型指南进行体系化分类维护。</sub> | `作为企业 CISO 与合规架构师的案头导航字典，按企业出海目标市场快速检索对应的法定监管要求与开源落地工具链。` |
| 17 | [**SimpleRisk**](https://github.com/simplerisk/code) | 开源 GRC 与合规自动化平台 | `Platform` | 进阶扩展 | ⭐ 108<br><sub>2026-11-13</sub> | 老牌轻量级开源企业风险管理（ERM）与合规追踪系统，聚焦风险生命周期闭环管理与控制有效性治理。<br><sub>💡 基于 MPL 2.0 开源协议，内置定性与定量风险评估模型、缓解措施跟踪以及针对 NIST 800-53、ISO 27001、CIS 等框架的控制项对齐视图。</sub> | `支持通过 Docker 镜像或标准 LAMP 环境快速部署，适合安全负责人快速建立可审计的企业风险台账。` |
| 18 | [**JSecProbe 等保 2.0 现场测评与自查工具 (MLPS)**](https://github.com/SecOnline521/MLPS) | 等保 2.0 本地合规与 AI GRC 智能体技能 | `Security Tool` | 进阶扩展 | ⭐ 1<br><sub>2026-07-12</sub> | 面向中国网络安全等级保护 2.0（MLPS 2.0）标准的开源测评辅助与企业合规预审工具，助力国内业务高效完成等保整改闭环。<br><sub>💡 严格依据《GB/T 22239-2019 信息安全技术 网络安全等级保护基本要求》构建测评指标库，支持资产归档、现场自动化核查命令生成及接入大模型辅助输出合规差距分析记录。</sub> | `下载或基于 Electron + Vue 3 构建桌面客户端，建立等保二级/三级定级系统项目，逐项对照安全物理环境、通信网络、区域边界与计…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] MCP 原生 GRC 智能体协同：以 Probo MCP 与 Claude GRC Skills 为代表，AI Agent 直接连接代码仓、云平台与 GRC 台账执行实时差距分析（Gap Analysis）与证据闭环。
- [ ] NIST OSCAL 机器可读审计普及：监管机构与第三方审计所加速采纳 OSCAL（JSON/YAML）标准格式交换系统安全计划（SSP）与评估结果，终结静态 PDF/Excel 手工迎审。
- [ ] 隐私优先的本地 RAG 安全问卷应答：基于 BYOK（自带密钥）与本地开源大模型（Ollama）构建绑定精确证据引用的自动应答流水线，彻底消除问卷填写中的模型幻觉与架构泄密风险。
- [ ] 中外双轨合规单点取证（Cross-walking）：出海企业利用统一开源控制矩阵，将一次底层技术控制（如日志留存、MFA、CIS 基线）同时映射至 SOC 2、ISO 27001、GDPR 与国内等保 2.0（GB/T 22239）。
- [ ] AI 系统治理标准（ISO/IEC 42001 & CSA AI-CAIQ）自动化：开源 GRC 平台快速内置大模型供应链评估、提示词注入防护审计与 AI 数据合规控制集。
- [ ] 交互式开源信任中心（Self-Hosted Trust Center）标配化：通过 NDA 自动签署门禁与实时合规状态徽章向大客户自助分发审计报告，从源头削减 60% 以上的人工安全问卷体量。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
