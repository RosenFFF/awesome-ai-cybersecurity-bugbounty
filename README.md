# Awesome AI Cybersecurity, Bug Bounty, AppSec & LLM Security

> AI 网络安全、漏洞赏金（Bug Bounty）、代码安全审计与大模型攻防全景库：资产侦察 Recon、AI 渗透测试 Agent、SAST/DAST 扫描、LLM 提示词注入防护与 SOC2/等保合规

[![Interactive Portal](https://img.shields.io/badge/🌐_在线交互式可视化门户-GitHub_Pages-1B4DFF?style=for-the-badge)](https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/) [![Items](https://img.shields.io/badge/精选收录-236_条-0D9488?style=for-the-badge)](#完整分类索引表) [![Stars](https://img.shields.io/badge/覆盖_GitHub_Stars-1,749,080-D97706?style=for-the-badge)](INDEX.md) [![Auto Update](https://img.shields.io/github/actions/workflow/status/RosenFFF/awesome-ai-cybersecurity-bugbounty/scheduled-update.yml?style=for-the-badge&label=定时自动更新)](https://github.com/RosenFFF/awesome-ai-cybersecurity-bugbounty/actions/workflows/scheduled-update.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-475569?style=for-the-badge)](LICENSE)

**最后同步日期**：`2026-12-29` ｜ **GitHub 已核验开源项目**：`219` 个 ｜ **未来追踪留空槽位**：`72` 个 ｜ **自动更新频率**：每周一 10:00 (UTC+8) 自动同步

## 🌐 快速入口

- **交互式可视化门户**：👉 [https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/](https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/)（支持全文搜索、多维筛选、统计图表、索引表/卡片/架构视图切换与一键复制；本地 clone 后直接双击 `docs/index.html` 同样可用）
- **一页全量索引大表**：👉 [INDEX.md](INDEX.md)（全部条目扁平汇总，方便 `Ctrl+F` 极速检索）
- **未来留空扩展与定时发现池**：👉 [BACKLOG.md](BACKLOG.md)（预留更新槽位 + 定时巡检候选队列）
- **更新日志与贡献指南**：👉 [CHANGELOG.md](CHANGELOG.md) · [CONTRIBUTING.md](CONTRIBUTING.md)

## 🗺️ 知识体系全景架构

```mermaid
flowchart LR
    R["01 攻击面侦察 Recon<br>子域名 / 端口 / 指纹测绘"] --> A["02 AI 代码审计与扫描<br>SAST / Nuclei / AI Pentest"] --> L["03 大模型与 Agent 安全<br>Prompt Injection / 红队评测"] --> B["04 漏洞赏金与企业合规<br>HackerOne / SOC2 & 等保"]
```

## 🗂️ 12 大核心方向分类总览

| 编号 | 分类方向 | 精选数 | 累计 Stars | 核心定位 | 深度专题文档 | 留空槽位 |
| :-: | :--- | :-: | :-: | :--- | :-: | :-: |
| 01 | [**外部攻击面管理 (EASM) 与自动化资产侦察工具链**](#cat-01-recon-attack-surface) | **21** | ⭐ 179.4k | 面向合法授权白帽测试与企业持续威胁暴露面管理（CTEM）的外部攻击面管理（EASM）开源技术栈全景，涵盖子域名与 ASN 测绘、高速异步端口扫描、HTTP/TLS 协议指纹识… | [专题指南 →](categories/01-recon-attack-surface.md) | 6 项 |
| 02 | [**Web 与 API 安全扫描、模板化检测与授权 Fuzzing**](#cat-02-web-api-fuzzing) | **21** | ⭐ 246.4k | 系统梳理现代 Web 与 REST/GraphQL API 授权安全评估核心开源栈，涵盖 YAML 模板化漏洞扫描、可编程拦截代理、高性能路径与隐藏参数枚举、OpenAPI… | [专题指南 →](categories/02-web-api-fuzzing.md) | 6 项 |
| 03 | [**代码密钥泄露检测、供应链依赖审计与 SBOM 安全**](#cat-03-secret-leak-scanning) | **22** | ⭐ 211.6k | 聚焦代码硬编码密钥泄露检测与活性验证、开源依赖漏洞审计（SCA）、第三方包投毒与 CI/CD 工作流防护，以及基于 CycloneDX/SPDX、Sigstore 与 SLS… | [专题指南 →](categories/03-secret-leak-scanning.md) | 6 项 |
| 04 | [**静态代码安全审计 (SAST)、污点分析与漏洞规则库**](#cat-04-sast-code-auditing) | **22** | ⭐ 135.6k | 全面覆盖源代码与字节码静态安全审计（SAST）核心技术栈，涵盖多语言快速语法扫描引擎（Semgrep/Opengrep）、工业级跨过程污点分析与代码属性图框架（CodeQL/… | [专题指南 →](categories/04-sast-code-auditing.md) | 6 项 |
| 05 | [**AI 驱动自动化代码审计、安全运营与授权测试 Agents**](#cat-05-ai-security-agents) | **20** | ⭐ 314.6k | 聚焦 2024–2026 开源 AI 代码审计、自主漏洞挖掘与修复系统（CRS）、授权渗透测试多智能体、Security MCP Servers/Skills 以及 AI S… | [专题指南 →](categories/05-ai-security-agents.md) | 6 项 |
| 06 | [**云原生安全态势 (CSPM)、Kubernetes 与 IaC 配置审计**](#cat-06-cloud-container-security) | **21** | ⭐ 136.8k | 覆盖多云安全态势管理 (CSPM)、基础设施即代码 (IaC) 左移静态审计、Kubernetes 集群基线与准入策略控制 (KSPM/Policy-as-Code) 以及… | [专题指南 →](categories/06-cloud-container-security.md) | 6 项 |
| 07 | [**大模型与 Agent 安全评测、OWASP LLM Top 10 与红队扫描**](#cat-07-llm-redteaming-scanners) | **20** | ⭐ 83.3k | 面向大模型（LLM）与自主智能体（Agent/MCP）生态的权威开源红队评测、OWASP Top 10 合规标准、提示词注入与数据泄露漏洞扫描及运行时护栏防御工具全集，覆盖从… | [专题指南 →](categories/07-llm-redteaming-scanners.md) | 6 项 |
| 08 | [**大模型运行时防火墙、输入输出护栏与注入防御**](#cat-08-ai-guardrails-firewalls) | **16** | ⭐ 11.8k | 聚焦生产级大模型与 AI Agent 运行时安全防御体系，全面覆盖可编程对话护栏框架（NeMo Guardrails、Guardrails AI、OpenAI Guardra… | [专题指南 →](categories/08-ai-guardrails-firewalls.md) | 6 项 |
| 09 | [**全球漏洞赏金平台 (HackerOne/Bugcrowd)、公开报告库与实战手册**](#cat-09-bug-bounty-platforms-guides) | **21** | ⭐ 65.4k | 全面收录全球主流合法白帽漏洞赏金与众测平台（HackerOne、Bugcrowd、Intigriti、YesWeHack、Immunefi）、科技巨头官方独立漏洞奖励计划（G… | [专题指南 →](categories/09-bug-bounty-platforms-guides.md) | 6 项 |
| 10 | [**开源 WAF、SIEM 威胁检测、蜜罐与应急响应 (DFIR)**](#cat-10-blue-team-waf-siem) | **21** | ⭐ 164.1k | 面向中小企业与安全运营团队的高性价比开源蓝队纵深防御全景库，深度覆盖语义分析与云原生 WAF、开源 XDR/SIEM、网络流量监测 (NSM)、Sigma/YARA 检测规则… | [专题指南 →](categories/10-blue-team-waf-siem.md) | 6 项 |
| 11 | [**安全合规自动化 (SOC 2 / ISO 27001 / 等保) 与开源 GRC**](#cat-11-compliance-soc2-iso) | **18** | ⭐ 19.4k | 面向出海 SaaS 与现代企业的开源 GRC（治理、风险与合规）及安全合规自动化全景技术栈，涵盖 SOC 2、ISO 27001、GDPR 与中国等保 2.0 多框架交叉映射… | [专题指南 →](categories/11-compliance-soc2-iso.md) | 6 项 |
| 12 | [**网络安全、AppSec、LLM 安全与 Bug Bounty 顶级合集**](#cat-12-cybersec-awesome-lists) | **13** | ⭐ 180.7k | 系统汇编 GitHub 最高星网络安全导航合集（awesome-security、蓝队与应急响应）、应用安全权威标准（awesome-appsec、OWASP 核心工程体系）… | [专题指南 →](categories/12-cybersec-awesome-lists.md) | 6 项 |

## 📑 完整分类索引表

> 💡 提示：点击每个分类标题后的 **「深度综述与图谱」** 可阅读该方向的系统方法论、选型对比、实操路线与专属 Mermaid 图。

<a id="cat-01-recon-attack-surface"></a>

### 01. 外部攻击面管理 (EASM) 与自动化资产侦察工具链（21 条）

> 面向合法授权白帽测试与企业持续威胁暴露面管理（CTEM）的外部攻击面管理（EASM）开源技术栈全景，涵盖子域名与 ASN 测绘、高速异步端口扫描、HTTP/TLS 协议指纹识别、现代无头 Web 爬虫、网络空间搜索引擎 CLI/MCP 以及自托管自动化侦察编排平台。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/01-recon-attack-surface.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Katana**](https://github.com/projectdiscovery/katana) | Web 深度爬虫与视觉测绘 | `Security Tool` | 必看核心 | ⭐ 18.1k | 新一代命令行与库双模 Web 爬虫框架，专为现代重度 JavaScript 渲染应用（SPA）设计，能够高效测绘深层 URL 路径、前端路由与隐藏 API 接口。 |
| [**OWASP Amass**](https://github.com/owasp-amass/amass) | 子域名与基础设施测绘 | `Framework` | 必看核心 | ⭐ 15.7k | OWASP 旗舰级外部攻击面映射与网络基础设施发现框架，利用多源情报抓取、递归 DNS 分析与图谱关联技术深度还原组织外部数字足迹。 |
| [**Subfinder**](https://github.com/projectdiscovery/subfinder) | 子域名与基础设施测绘 | `Security Tool` | 必看核心 | ⭐ 15.1k | 基于 Go 语言开发的高性能被动子域名发现工具，通过模块化并发查询海量公开数据源与 API，快速构建授权目标域名的子域资产清单。 |
| [**httpx**](https://github.com/projectdiscovery/httpx) | 端口扫描与服务指纹 | `Security Tool` | 必看核心 | ⭐ 10.8k | 现代自动化侦察流水线中不可或缺的多用途 HTTP 探针工具，基于 retryablehttp 构建，用于高速验证 Web 服务存活性并提取多维应用指纹。 |
| [**reNgine**](https://github.com/yogeshojha/rengine) | 综合 EASM 平台与编排框架 | `Platform` | 必看核心 | ⭐ 9.04k | 业界高人气的自托管开源 Web 应用自动化侦察与外部攻击面管理平台，通过可视化流水线将子域发现、端口扫描、视觉截图与端点搜集整合为持久化资产数据库。 |
| [**Naabu**](https://github.com/projectdiscovery/naabu) | 端口扫描与服务指纹 | `Security Tool` | 必看核心 | ⭐ 6.48k | 以可靠性与简洁管道集成为核心设计目标的高速端口扫描工具，能够快速枚举目标主机或 CIDR 网段的开放端口并输出结构化 JSON。 |
| [**Shodan Python & CLI**](https://github.com/achillean/shodan-python) | 网络空间测绘引擎与 MCP | `Data/API` | 必看核心 | ⭐ 3.61k | 全球知名网络空间测绘搜索引擎 Shodan 的官方 Python 库与 CLI 工具，无需主动向目标发包即可秒级检索公网设备、工业控制端口、TLS 证书与历史开放服务。 |
| [**dnsx**](https://github.com/projectdiscovery/dnsx) | 子域名与基础设施测绘 | `Security Tool` | 必看核心 | ⭐ 2.96k | 轻量高速的多功能 DNS 解析与验证工具包，专用于大规模子域名存活校验、DNS 记录提取、PTR 反向查询及泛解析清洗。 |
| [**Masscan**](https://github.com/robertdavidgraham/masscan) | 端口扫描与服务指纹 | `Security Tool` | 强烈推荐 | ⭐ 26.2k | 面向大规模网段与互联网级资产普查的异步无状态 TCP 端口扫描器，是大型企业盘点超大规模公网 IP 地址池暴露端口的经典底层引擎。 |
| [**SpiderFoot**](https://github.com/smicallef/spiderfoot) | 综合 EASM 平台与编排框架 | `Platform` | 强烈推荐 | ⭐ 25.9k | 经典的开源情报（OSINT）自动化收集与外部威胁暴露面关联分析平台，适合企业安全运营团队进行多维实体数字足迹溯源与风险暴露评估。 |
| [**RustScan**](https://github.com/bee-san/RustScan) | 端口扫描与服务指纹 | `Security Tool` | 强烈推荐 | ⭐ 21.0k | 基于 Rust 编写的现代超高速端口扫描器，主打“先快速锁定全端口开放列表，再精准移交 Nmap 做深度协议与脚本探测”的两阶段协同模式。 |
| [**BBOT**](https://github.com/blacklanternsecurity/bbot) | 综合 EASM 平台与编排框架 | `Framework` | 强烈推荐 | ⭐ 11.7k | 受 SpiderFoot 启发构建的新一代模块化递归互联网资产扫描与 EASM 框架，擅长通过多跳线索循环放大资产发现深度。 |
| [**gowitness**](https://github.com/sensepost/gowitness) | Web 深度爬虫与视觉测绘 | `Security Tool` | 强烈推荐 | ⭐ 4.61k | 基于 Go 与无头 Chromium 的 Web 视觉侦察与截图归档工具，帮助安全分析师在成千上万个存活 Web 资产中直观定位管理后台、测试环境与异常暴露面。 |
| [**uncover**](https://github.com/projectdiscovery/uncover) | 网络空间测绘引擎与 MCP | `Security Tool` | 强烈推荐 | ⭐ 3.15k | 多网络空间搜索引擎统一聚合查询封装器，消除不同测绘平台 API 差异，实现跨平台公网暴露主机交叉核验与自动化管道编排。 |
| [**tlsx**](https://github.com/projectdiscovery/tlsx) | 子域名与基础设施测绘 | `Security Tool` | 强烈推荐 | ⭐ 1.18k | 专注于 TLS/SSL 握手探测与证书数据采集的命令行工具与库，广泛用于通过 IP/端口证书 SAN 字段发现绕过 CDN 的真实后端关联域名。 |
| [**Censys CLI (cencli)**](https://github.com/censys/cencli) | 网络空间测绘引擎与 MCP | `Data/API` | 强烈推荐 | ⭐ 35 | 互联网资产与证书搜索引擎 Censys 的官方新一代命令行客户端，专注于高精度全端口协议识别、全球 X.509 证书库检索与企业云外部暴露面盘点。 |
| [**Open-ASM**](https://github.com/oasm-platform/open-asm) | 综合 EASM 平台与编排框架 | `Platform` | 前沿追踪 | ⭐ 360 | 新一代云原生自托管开源攻击面管理（OASM）平台，提供分布式资产清点、持续暴露面跟踪、统一工作区管理与 AI 驱动的风险上下文研判能力。 |
| [**Shodan MCP Server**](https://github.com/Cyreslab-AI/shodan-mcp-server) | 网络空间测绘引擎与 MCP | `MCP Server` | 前沿追踪 | ⭐ 56 | 将 Shodan 网络空间测绘与漏洞情报 API 标准化封装为 MCP 协议服务的开源实现，支持 Claude、Cursor 及企业安全 Agent 通过自然语言开展外部资产暴露面研判。 |
| [**cloud_enum**](https://github.com/initstring/cloud_enum) | Web 深度爬虫与视觉测绘 | `Security Tool` | 进阶扩展 | ⭐ 2.19k | 多云环境公开资产枚举 OSINT 工具，用于辅助企业蓝军与授权测试人员发现配置不当的公有云对象存储桶、云数据库及无服务器应用端点。 |
| [**asnmap**](https://github.com/projectdiscovery/asnmap) | 子域名与基础设施测绘 | `Security Tool` | 进阶扩展 | ⭐ 1.17k | 快速将组织名称、域名或 ASN 自治系统号映射为公网 IP 网段（CIDR）的基础设施测绘工具，助力安全团队厘清企业自有网络边界。 |
| [**Awesome Attack Surface Management**](https://github.com/Escape-Technologies/awesome-attack-surface-management) | 综合 EASM 平台与编排框架 | `Awesome List` | 进阶扩展 | ⭐ 49 | 专注于攻击面管理（ASM）领域的权威精选知识库与开源工具索引，涵盖外部资产发现、API 测绘、持续监控框架及方法论文献。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] AI Agent 与 MCP 原生侦察编排：基于 Model Context Protocol (MCP) 将 Shodan、Censys 与 ProjectDiscovery 工具链无缝接入大模型安全智能体，实现自然语言驱动的暴露面假设验证与资产关联推理。
- [ ] 从 EASM 向持续威胁暴露面管理 (CTEM) 演进：新一代开源平台（如 Open-ASM）正将外部资产发现与漏洞可达性验证、攻击路径图谱及业务风险优先级评分深度融合。
- [ ] 云原生与临时性影子资产实时捕获：针对 Serverless 函数、多云存储桶、CI/CD 临时预览环境（Preview URLs）及 CDN 悬挂记录的准实时证书透明度流（CT Log Streaming）监听技术。
- [ ] 现代 API 与 GraphQL/gRPC 隐式攻击面测绘：结合前端 JS Bundle 静态分析与动态无头渲染，自动化还原未文档化的微服务 API 端点与 Schema 结构。
- [ ] IPv6 双栈空间测绘与目标地址预测算法：基于前缀熵分析与生成式种子扩展模型的 IPv6 活跃资产探测技术，突破传统遍历扫描在 128 位地址空间下的性能瓶颈。
- [ ] 加密资产清单（CBOM）与后量子迁移审计：利用 TLS 深度探针自动化盘点公网证书链、密钥算法与密码套件，支撑企业零信任网关演进与后量子密码（PQC）合规改造。

</details>

<a id="cat-02-web-api-fuzzing"></a>

### 02. Web 与 API 安全扫描、模板化检测与授权 Fuzzing（21 条）

> 系统梳理现代 Web 与 REST/GraphQL API 授权安全评估核心开源栈，涵盖 YAML 模板化漏洞扫描、可编程拦截代理、高性能路径与隐藏参数枚举、OpenAPI 契约驱动有状态属性 Fuzzing 及 GraphQL 专项攻防工具链。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/02-web-api-fuzzing.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**SecLists**](https://github.com/danielmiessler/SecLists) | 权威测试基准与 Fuzzing 字典库 | `Data/API` | 必看核心 | ⭐ 75.6k | 网络安全评估领域最具影响力的开源多维度测试字典集合，为现代 Web 目录探测、REST/GraphQL 隐藏路由识别、参数挖掘及边界输入模糊测试提供高质量语料基座。 |
| [**mitmproxy**](https://github.com/mitmproxy/mitmproxy) | 交互式拦截代理与综合 DAST | `Security Tool` | 必看核心 | ⭐ 48.2k | 基于 Python 的免费开源交互式 TLS/HTTPS 拦截代理，凭借极高的可编程性成为定制化 API 流量审计、移动端接口抓包分析以及自动化安全测试脚本开发的首选基础设施。 |
| [**Nuclei**](https://github.com/projectdiscovery/nuclei) | 模板化漏洞扫描与现代侦察 | `Security Tool` | 必看核心 | ⭐ 34.1k | 基于 Go 构建的高性能可定制化漏洞扫描引擎，通过 YAML 模板实现“检测即代码（Detection-as-Code）”，广泛用于授权资产的 CVE 验证、错误配置核查与 CI/CD 持续安全回归。 |
| [**ffuf (Fuzz Faster U Fool)**](https://github.com/ffuf/ffuf) | 路径、路由与隐藏参数 Fuzzing | `Security Tool` | 必看核心 | ⭐ 17.3k | 使用 Go 编写的业界标杆级高速 Web 模糊测试工具，兼具极简命令行设计与灵活的多维度响应过滤能力，是目录发现、虚拟主机枚举与接口参数 Fuzzing 的主力利器。 |
| [**OWASP ZAP (Zed Attack Proxy)**](https://github.com/zaproxy/zaproxy) | 交互式拦截代理与综合 DAST | `Platform` | 必看核心 | ⭐ 16.6k | 全球应用最广泛的开源 Web 与 API 动态应用安全测试（DAST）综合平台，既适合安全工程师开展深度人工代理审计，也可通过 Docker 与 GitHub Actions 无缝嵌入自动化门禁。 |
| [**Nuclei Templates**](https://github.com/projectdiscovery/nuclei-templates) | 模板化漏洞扫描与现代侦察 | `GitHub Repo` | 必看核心 | ⭐ 13.6k | 驱动 Nuclei 扫描引擎的官方开源社区检测规则库，汇集海量经过校验的 CVE 概念验证、API 错误配置与暴露面识别 YAML 模板，是现代模板化威胁响应的核心知识底座。 |
| [**Schemathesis**](https://github.com/schemathesis/schemathesis) | 契约驱动与有状态 API Fuzzing | `Framework` | 必看核心 | ⭐ 3.95k | 面向 OpenAPI 与 GraphQL 应用的现代属性级 API 模糊测试框架，自动验证服务端崩溃（5xx）、响应契约一致性与边界输入鲁棒性，是研发与安全团队开展 API 左移测试的黄金标准。 |
| [**OWASP API Security Project (API Top 10)**](https://github.com/OWASP/API-Security) | 权威测试基准与 Fuzzing 字典库 | `Guide` | 必看核心 | ⭐ 2.44k | OWASP 官方 API 安全风险基准项目，定义了全球企业 API 安全架构设计、白帽渗透测试报告评级以及合规审计的统一行业分类语言。 |
| [**InQL**](https://github.com/doyensec/inql) | GraphQL 专项安全评估与加固 | `Security Tool` | 必看核心 | ⭐ 1.83k | 由安全研究机构 Doyensec 打造的旗舰级开源 GraphQL 安全审计工具，大幅降低复杂 GraphQL 模式逆向理解、查询构造及字段级越权人工测试的门槛。 |
| [**feroxbuster**](https://github.com/epi052/feroxbuster) | 路径、路由与隐藏参数 Fuzzing | `Security Tool` | 强烈推荐 | ⭐ 8.25k | 基于 Rust 开发的高性能递归内容发现工具，专注解决大规模 Web 目录与静态/动态资源枚举中的稳定性、限流控制与状态恢复痛点。 |
| [**Arjun**](https://github.com/s0md3v/Arjun) | 路径、路由与隐藏参数 Fuzzing | `Security Tool` | 强烈推荐 | ⭐ 6.49k | 轻量高效的 HTTP 隐藏参数发现套件，能够快速识别后端代码实际接收但未在前端表单或公开文档暴露的参数，常用于授权审计中排查越权（IDOR）、SSRF 与批量赋值风险。 |
| [**Kiterunner**](https://github.com/assetnote/kiterunner) | 路径、路由与隐藏参数 Fuzzing | `Security Tool` | 强烈推荐 | ⭐ 3.33k | 由 Assetnote 研发的上下文感知型 API 端点发现与侦察工具，专门针对现代微服务与 RESTful 框架的路由分发特征设计，能高效发掘传统目录扫描遗漏的未文档化 API 路径。 |
| [**RESTler**](https://github.com/microsoft/restler-fuzzer) | 契约驱动与有状态 API Fuzzing | `Security Tool` | 强烈推荐 | ⭐ 2.99k | 由微软研究院开源的首款有状态云原生 REST API 模糊测试引擎，专注于通过自动编排深层多步请求序列来挖掘仅在复杂业务状态流转下才会触发的深层可靠性与安全漏洞。 |
| [**Caido**](https://github.com/caido/caido) | 交互式拦截代理与综合 DAST | `Platform` | 强烈推荐 | ⭐ 2.80k | 采用 Rust 与 TypeScript 打造的现代化轻量级 Web 安全审计代理工具包（提供免费版与开源社区插件/问题追踪仓库），以极速响应、低资源消耗与流畅 UX 广受白帽研究员青睐。 |
| [**CATS (Endava)**](https://github.com/Endava/cats) | 契约驱动与有状态 API Fuzzing | `Security Tool` | 强烈推荐 | ⭐ 1.38k | 由 Endava 开源的零配置 REST API 负向测试与契约模糊测试工具，能够基于 OpenAPI 规范自动生成海量异常边界用例与 OWASP API 安全基线检查，极易作为 CI/CD 质量门禁运行。 |
| [**GraphQL-Cop**](https://github.com/dolevf/graphql-cop) | GraphQL 专项安全评估与加固 | `Security Tool` | 强烈推荐 | ⭐ 706 | 轻量级 Python GraphQL 安全配置审计实用程序，专为快速基线评估与 CI/CD 集成设计，可在数秒内识别目标 GraphQL 服务端的高频安全配置疏漏。 |
| [**Akto**](https://github.com/akto-api-security/akto) | 契约驱动与有状态 API Fuzzing | `Platform` | 前沿追踪 | ⭐ 1.57k | 开源 API 与 AI/MCP 安全态势管理及自动化测试平台，打通从运行时 API 资产持续发现、敏感数据识别到基于 YAML 测试模板的业务逻辑漏洞自动化验证全链路。 |
| [**x8**](https://github.com/Sh1Yo/x8) | 路径、路由与隐藏参数 Fuzzing | `Security Tool` | 进阶扩展 | ⭐ 2.10k | 基于 Rust 编写的高性能隐藏参数挖掘工具，擅长在复杂动态页面与嵌套 JSON 请求体中通过精细化响应差异检测定位未公开的控制参数。 |
| [**Clairvoyance**](https://github.com/nikitastupin/clairvoyance) | GraphQL 专项安全评估与加固 | `Security Tool` | 进阶扩展 | ⭐ 1.57k | 用于在禁用内省机制下重构 GraphQL API 模式的专业评估工具，能够验证“仅关闭内省但未关闭字段提示”的防御盲区，导出的标准 Schema 可直接对接 InQL 或 GraphQL Voyager 分析。 |
| [**Graphw00f**](https://github.com/dolevf/graphw00f) | GraphQL 专项安全评估与加固 | `Security Tool` | 进阶扩展 | ⭐ 932 | 受 wafw00f 启发构建的 GraphQL 服务端引擎指纹识别工具，帮助授权审计人员快速判明底层技术栈实现，从而制定针对特定框架默认行为的精准评估策略。 |
| [**GraphQL Armor**](https://github.com/Escape-Technologies/graphql-armor) | GraphQL 专项安全评估与加固 | `Framework` | 进阶扩展 | ⭐ 594 | 由 Escape Technologies 开源的高可定制化 GraphQL 服务端安全加固中间件，是修复 GraphQL-Cop 与 Clairvoyance 所检出资源耗尽（DoS）及模式信息泄露风险的标准防御组件。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] AI Agent 与 MCP 接口动态安全评估：面向 Model Context Protocol (MCP) 与 LLM 工具端点的自动化 DAST（如 OWASP ZAP MCP 扫描流水线与 Akto AI/MCP 检测）正快速普及。
- [ ] LLM 语义增强的有状态越权（BOLA/BFLA）Fuzzing：将大模型业务字段语义推理与 Schemathesis、RESTler 状态机结合，突破传统模糊测试难以自动发现跨租户逻辑越权的瓶颈。
- [ ] 基于 eBPF 与旁路流量镜像的影子 API 持续发现：在云原生网关与服务网格侧无侵入重建未文档化的 Shadow API 契约，并自动联动增量契约 Fuzzing。
- [ ] Rust 高性能安全底座普及化：以 Caido、feroxbuster、x8 为代表的低内存开销、高并发 Rust 工具链持续重塑交互式代理与大规模内容发现生态。
- [ ] Detection-as-Code 与负向契约测试极速左移：自定义 Nuclei 业务规则与 CATS/Schemathesis 负向测试深度嵌入 Pull Request 门禁，在合并前阻断接口契约退化。
- [ ] GraphQL 联邦子图（Federation）与多协议混合 Fuzzing：针对 GraphQL 联邦网关路由信任边界、WebSocket 订阅流及 gRPC-Web 接口的跨协议模糊测试能力持续演进。

</details>

<a id="cat-03-secret-leak-scanning"></a>

### 03. 代码密钥泄露检测、供应链依赖审计与 SBOM 安全（22 条）

> 聚焦代码硬编码密钥泄露检测与活性验证、开源依赖漏洞审计（SCA）、第三方包投毒与 CI/CD 工作流防护，以及基于 CycloneDX/SPDX、Sigstore 与 SLSA 框架的 SBOM 全生命周期供应链安全工具体系。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/03-secret-leak-scanning.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Trivy**](https://github.com/aquasecurity/trivy) | SCA 与供应链漏洞扫描 | `Security Tool` | 必看核心 | ⭐ 41.5k | 云原生领域最普及的全能型开源安全扫描器，集依赖漏洞检测、密钥泄露识别、IaC 合规审计与 SBOM 生成于一体。 |
| [**Gitleaks**](https://github.com/gitleaks/gitleaks) | 代码密钥泄露检测 | `Security Tool` | 必看核心 | ⭐ 32.2k | 极致轻量、高性能的开源 Git 密钥静态扫描器，广泛部署于开发者本地 pre-commit 钩子与 CI/CD 门禁流水线以实时拦截硬编码敏感凭证。 |
| [**TruffleHog**](https://github.com/trufflesecurity/trufflehog) | 代码密钥泄露检测 | `Security Tool` | 必看核心 | ⭐ 30.4k | 业界标杆级深度密钥搜寻与实时活性验证工具，擅长对 Git 历史提交、文件系统、容器层及云存储进行高精度凭证泄漏取证与持续审计。 |
| [**Renovate**](https://github.com/renovatebot/renovate) | 依赖自动化治理与 CI 防护 | `GitHub Repo` | 必看核心 | ⭐ 23.7k | 跨平台、高度可编程的自动化依赖更新机器人，支持通过设置版本发布冷静期与不可变哈希锁定来兼顾漏洞快速修复与防投毒安全。 |
| [**OSV-Scanner**](https://github.com/google/osv-scanner) | SCA 与供应链漏洞扫描 | `Security Tool` | 必看核心 | ⭐ 11.9k | Google 官方开源的软件成分分析（SCA）与依赖漏洞扫描器，利用精准的版本区间与提交哈希匹配技术识别项目直接与传递依赖风险。 |
| [**Syft**](https://github.com/anchore/syft) | SBOM 生成、签名与合规体系 | `Security Tool` | 必看核心 | ⭐ 10.1k | 云原生领域事实标准的开源 SBOM（软件物料清单）生成 CLI 与 Go 核心库，可从容器镜像、文件系统和归档包中提取高精度软件资产清单。 |
| [**Sigstore Cosign**](https://github.com/sigstore/cosign) | SBOM 生成、签名与合规体系 | `Security Tool` | 必看核心 | ⭐ 6.58k | Sigstore 开源生态核心制品签名、验证与证明绑定工具，为容器镜像、二进制文件与 SBOM 提供基于 OIDC 身份的无密钥密码学防篡改背书。 |
| [**OpenSSF Scorecard**](https://github.com/ossf/scorecard) | 第三方包投毒与恶意行为审计 | `Security Tool` | 必看核心 | ⭐ 5.98k | OpenSSF 旗舰级开源项目安全健康度自动化评估工具，通过多维工程实践审计量化评估上游开源仓库抵御供应链攻击的韧性。 |
| [**SLSA Framework**](https://github.com/slsa-framework/slsa) | SBOM 生成、签名与合规体系 | `Framework` | 必看核心 | ⭐ 1.99k | 源于 Google 并由 OpenSSF 托管的《软件制品供应链安全等级（SLSA）》权威框架与参考实现体系，指导组织建立从源码提交到制品交付的抗篡改信任链。 |
| [**Grype**](https://github.com/anchore/grype) | SCA 与供应链漏洞扫描 | `Security Tool` | 强烈推荐 | ⭐ 13.6k | Anchore 开源的高速容器镜像与文件系统漏洞扫描器，深度适配 SBOM 输入、EPSS 利用概率评估与 OpenVEX 降噪工作流。 |
| [**Dependabot Core**](https://github.com/dependabot/dependabot-core) | 依赖自动化治理与 CI 防护 | `GitHub Repo` | 强烈推荐 | ⭐ 5.93k | GitHub 原生依赖自动更新与安全补丁引擎的开源核心库，帮助数百万开源与企业仓库自动修复过时或存在已知 CVE 的第三方组件。 |
| [**OWASP Dependency-Track**](https://github.com/DependencyTrack/dependency-track) | SBOM 生成、签名与合规体系 | `Platform` | 强烈推荐 | ⭐ 4.68k | OWASP 旗舰级企业软件供应链成分分析与 SBOM 持续风险管理平台，实现跨全量应用资产的零日漏洞秒级定位与合规治理。 |
| [**OSV.dev**](https://osv.dev) | SCA 与供应链漏洞扫描 | `Data/API` | 强烈推荐 | ⭐ 3.18k | 面向开源生态的分布式权威漏洞数据库与开放查询 API 基础设施，以精确到 Git Commit 与语义版本的颗粒度追踪跨语言安全通告。 |
| [**ggshield (GitGuardian Shield)**](https://github.com/GitGuardian/ggshield) | 代码密钥泄露检测 | `Security Tool` | 强烈推荐 | ⭐ 2.04k | GitGuardian 官方开源的本地与 CI 命令行安全护盾，帮助研发团队在代码推送到远端仓库前精准拦截超过 400 种敏感 API 密钥与证书。 |
| [**GuardDog**](https://github.com/DataDog/guarddog) | 第三方包投毒与恶意行为审计 | `Security Tool` | 强烈推荐 | ⭐ 1.30k | Datadog 开源的恶意开源软件包静态检测 CLI 工具，支持在引入 PyPI、npm、Go 等生态第三方包前识别后门外联与仿冒投毒特征。 |
| [**cdxgen**](https://github.com/cdxgen/cdxgen) | SBOM 生成、签名与合规体系 | `Security Tool` | 强烈推荐 | ⭐ 1.17k | OWASP CycloneDX 官方全栈深度 SBOM/CBOM/ML-BOM 生成器，擅长针对复杂源码树与多语言混合工程构建高精度嵌套依赖图谱。 |
| [**zizmor**](https://github.com/zizmorcore/zizmor) | 依赖自动化治理与 CI 防护 | `Security Tool` | 前沿追踪 | ⭐ 7.40k | 专为 GitHub Actions 打造的静态安全审计利器，有效防范 CI/CD 流水线投毒、第三方 Action 标签劫持与构建环境变量密钥窃取。 |
| [**Kingfisher**](https://github.com/mongodb/kingfisher) | 代码密钥泄露检测 | `Security Tool` | 前沿追踪 | ⭐ 1.39k | MongoDB 于 2025 年开源的下一代 Rust 密钥扫描与凭证响应工具，打通“检测、验证、权限映射、分级与吊销”全生命周期。 |
| [**Malcontent**](https://github.com/chainguard-dev/malcontent) | 第三方包投毒与恶意行为审计 | `Security Tool` | 前沿追踪 | ⭐ 706 | Chainguard 开源的二进制与软件包恶意行为反演及版本能力差异审计工具，专治预编译制品与版本升级中潜伏的隐蔽供应链后门。 |
| [**detect-secrets**](https://github.com/Yelp/detect-secrets) | 代码密钥泄露检测 | `GitHub Repo` | 进阶扩展 | ⭐ 4.71k | Yelp 开源的企业级基线驱动型密钥预防工具，专为历史包袱较重的大型存量单体仓库设计，聚焦“零新增泄露”的渐进式治理。 |
| [**Capslock**](https://github.com/google/capslock) | 第三方包投毒与恶意行为审计 | `Security Tool` | 进阶扩展 | ⭐ 1.20k | Google 开源的软件包系统权限能力静态分析器，帮助研发团队在依赖引入与版本升级时践行最小权限原则、识别越权恶意代码。 |
| [**deps.dev (Open Source Insights)**](https://deps.dev) | SCA 与供应链漏洞扫描 | `Platform` | 进阶扩展 | — | Google 打造的全生态开源依赖图谱洞察平台，帮助架构师与安全研究员可视化排查深层传递依赖链、许可证传染与上游维护健康度。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] AI Coding 与 MCP 供应链安全审计：针对 MCP Server 配置文件硬编码凭证、工具描述提示词投毒（Tool Poisoning）及 AI 生成幻觉包名劫持（Slopsquatting）的自动化阻断机制。
- [ ] 密钥扫描的爆炸半径测绘与闭环自愈：以 MongoDB Kingfisher 等工具为代表，从单纯识别泄露字符串升级为自动探测云端 IAM 权限范围并联动 API 一键轮换或吊销。
- [ ] CI/CD 构建管道自身防投毒加固：吸取第三方 GitHub Actions 标签篡改与内存凭证窃取事件教训，全面推行不可变 Commit SHA 锁定与 zizmor 静态工作流审计。
- [ ] 基于可达性分析（Reachability）与 OpenVEX 的智能降噪：结合调用图静态分析与 VEX 声明剔除未被实际调用的传递依赖漏洞，将安全团队从海量无效 CVE 告警中解放。
- [ ] 无密钥密码学签名与 SLSA Build L3+ 普及：依托 OIDC 身份联邦（Sigstore Cosign）与隔离构建环境生成不可伪造的溯源证明（Provenance），在生产集群准入控制阶段强制验签。
- [ ] 跨生态软件包行为基线与二进制反演：在合并新版本依赖前利用 Malcontent、GuardDog 与 Capslock 对比历史版本的系统调用与网络外联能力突变，提前拦截维护者账号被盗投毒。

</details>

<a id="cat-04-sast-code-auditing"></a>

### 04. 静态代码安全审计 (SAST)、污点分析与漏洞规则库（22 条）

> 全面覆盖源代码与字节码静态安全审计（SAST）核心技术栈，涵盖多语言快速语法扫描引擎（Semgrep/Opengrep）、工业级跨过程污点分析与代码属性图框架（CodeQL/Joern/Pysa/YASA）、主流语言原生审计工具（Bandit/gosec/Brakeman/Cppcheck）、高信噪比漏洞规则集以及面向 AI 编程智能体的 MCP 实时安全护栏。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/04-sast-code-auditing.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Semgrep**](https://github.com/semgrep/semgrep) | 通用多语言 SAST 引擎与平台 | `Security Tool` | 必看核心 | ⭐ 18.6k | 轻量级、极速且对开发者高度友好的多语言开源静态代码分析引擎（LGPL-2.1），广泛用于 IDE 实时检查与 CI/CD Pull Request 安全门禁。 |
| [**SonarQube Community Build**](https://github.com/SonarSource/sonarqube) | 通用多语言 SAST 引擎与平台 | `Platform` | 必看核心 | ⭐ 11.3k | 全球企业采用率最高的开源持续代码质量与安全检测平台社区版，支持“Clean as You Code”增量研发安全治理。 |
| [**GitHub CodeQL (Query & Library Repo)**](https://github.com/github/codeql) | 通用多语言 SAST 引擎与平台 | `GitHub Repo` | 必看核心 | ⭐ 10.6k | 秉持“将代码视为数据”理念的工业级语义代码分析标准库与官方安全查询仓库，可将多语言代码编译为关系数据库以执行深度跨过程污点追踪。 |
| [**gosec (Golang Security Checker)**](https://github.com/securego/gosec) | 语言专项安全审计利器 | `Security Tool` | 必看核心 | ⭐ 9.06k | Go 语言生态最权威的开源源代码静态安全扫描器，专为云原生与微服务 Go 代码库审计打造。 |
| [**Bandit**](https://github.com/PyCQA/bandit) | 语言专项安全审计利器 | `Security Tool` | 必看核心 | ⭐ 8.46k | 由 Python 代码质量委员会维护的 Python 生态事实标准 AST 静态安全审计工具，轻量零依赖，极易集成至 Pre-commit 与 CI。 |
| [**Joern**](https://github.com/joernio/joern) | 代码属性图 (CPG) 与深度污点分析框架 | `Framework` | 必看核心 | ⭐ 3.74k | 基于代码属性图（Code Property Graph, CPG）的开源代码安全分析与 0-day 漏洞挖掘工作台，支持 C/C++、Java、JS、Python、PHP、Kotlin 及二进制字节码。 |
| [**Semgrep Official Rules Repository**](https://github.com/semgrep/semgrep-rules) | 权威漏洞规则集、AI MCP 与生态目录 | `GitHub Repo` | 必看核心 | ⭐ 1.35k | Semgrep 官方与社区维护的多语言静态安全审计规则库，收录数千条实战验证的框架漏洞与配置缺陷检测规则。 |
| [**Meta Infer**](https://github.com/meta/infer) | 代码属性图 (CPG) 与深度污点分析框架 | `Security Tool` | 强烈推荐 | ⭐ 15.8k | Meta 开源的超大规模模块化静态程序验证与缺陷分析引擎，支持 Java、C、C++ 与 Objective-C。 |
| [**Awesome Static Analysis (analysis-tools.dev)**](https://github.com/analysis-tools-dev/static-analysis) | 权威漏洞规则集、AI MCP 与生态目录 | `Awesome List` | 强烈推荐 | ⭐ 15.0k | GitHub 上最全面、分类最严谨的跨语言静态代码分析工具、安全 Linter 与代码质量引擎全景索引库。 |
| [**Brakeman**](https://github.com/presidentbeef/brakeman) | 语言专项安全审计利器 | `Security Tool` | 强烈推荐 | ⭐ 7.30k | 专为 Ruby on Rails Web 应用深度定制的零配置静态安全漏洞扫描器。 |
| [**Pyre / Pysa (Python Static Analyzer)**](https://github.com/meta/pyre-check) | 代码属性图 (CPG) 与深度污点分析框架 | `Security Tool` | 强烈推荐 | ⭐ 7.18k | Meta 开源的高性能 Python 类型检查器 Pyre 及其内置的跨函数安全污点分析引擎 Pysa，专为大型 Python Web 后端审计设计。 |
| [**Cppcheck**](https://github.com/cppcheck-opensource/cppcheck) | 语言专项安全审计利器 | `Security Tool` | 强烈推荐 | ⭐ 6.83k | 以“追求极低误报率”为核心设计目标的开源 C/C++ 静态代码安全与内存缺陷分析器。 |
| [**Opengrep**](https://github.com/opengrep/opengrep) | 通用多语言 SAST 引擎与平台 | `Security Tool` | 强烈推荐 | ⭐ 3.57k | 由多家应用安全厂商与开源社区联合维护的 Semgrep 完全开源分叉引擎，提供无商业平台绑定的静态代码安全扫描底座。 |
| [**Bearer CLI**](https://github.com/Bearer/bearer) | 通用多语言 SAST 引擎与平台 | `Security Tool` | 强烈推荐 | ⭐ 2.82k | 聚焦敏感数据流追踪、隐私合规风险与源代码漏洞发现的开源 SAST 扫描器，支持 JS/TS、Ruby、Java、Go、PHP 与 Python。 |
| [**Find Security Bugs**](https://github.com/find-sec-bugs/find-sec-bugs) | 语言专项安全审计利器 | `Security Tool` | 强烈推荐 | ⭐ 2.46k | 构建于 SpotBugs 之上的旗舰级 Java/JVM（支持 Java、Kotlin、Scala、Groovy）字节码安全审计插件。 |
| [**Trail of Bits Semgrep Rules**](https://github.com/trailofbits/semgrep-rules) | 权威漏洞规则集、AI MCP 与生态目录 | `GitHub Repo` | 强烈推荐 | ⭐ 561 | 顶级安全研究与代码审计机构 Trail of Bits 开源的一线实战高信噪比 Semgrep 漏洞挖掘规则集。 |
| [**Semgrep MCP Server**](https://github.com/semgrep/mcp) | 权威漏洞规则集、AI MCP 与生态目录 | `MCP Server` | 前沿追踪 | ⭐ 685 | Semgrep 官方实现的 Model Context Protocol (MCP) 服务器，将确定性静态代码安全审计能力无缝赋予 AI 编程智能体。 |
| [**YASA-Engine**](https://github.com/antgroup/YASA-Engine) | 代码属性图 (CPG) 与深度污点分析框架 | `Framework` | 前沿追踪 | ⭐ 385 | 蚂蚁集团开源的基于统一抽象语法树（UAST）的多语言工业级静态程序分析与深度污点追踪引擎。 |
| [**Psalm**](https://github.com/vimeo/psalm) | 语言专项安全审计利器 | `Security Tool` | 进阶扩展 | ⭐ 5.96k | Vimeo 开源的 PHP 高级静态类型与跨过程安全污点分析工具，原生支持 GitHub Code Scanning SARIF 集成。 |
| [**Tai-e**](https://github.com/pascal-lab/Tai-e) | 代码属性图 (CPG) 与深度污点分析框架 | `Framework` | 进阶扩展 | ⭐ 1.84k | 南京大学 PASCAL 实验室开源的现代化、易扩展 Java 与 Android 静态程序分析与指针/污点分析框架。 |
| [**Mariana Trench**](https://github.com/meta/mariana-trench) | 代码属性图 (CPG) 与深度污点分析框架 | `Security Tool` | 进阶扩展 | ⭐ 1.27k | Meta 专为大型 Android 与 Java 应用打造的工业级高性能安全污点分析平台。 |
| [**SootUp**](https://github.com/soot-oss/SootUp) | 代码属性图 (CPG) 与深度污点分析框架 | `Framework` | 进阶扩展 | ⭐ 850 | 经典 Java 静态分析框架 Soot 的全新现代化重构版，提供轻量模块化的 JVM 字节码与源码中间表示及数据流分析基础设施。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 神经符号融合审计（Neuro-Symbolic SAST）：利用 LLM 自动推断复杂第三方框架的 Source/Sink/Sanitizer 污点摘要，结合 CodeQL/Joern 形式化数据流引擎实现低误报 0-day 与业务逻辑漏洞挖掘。
- [ ] AI 编码智能体实时护栏（Agentic SAST via MCP）：通过 Semgrep MCP、CodeQL 开发 MCP 等协议将增量静态扫描嵌入 Cursor、Claude Code 等智能体生成闭环，从“提交后拦截”左移至“落盘前自愈”。
- [ ] 开源 SAST 引擎与规则许可演进：跟踪 Opengrep 社区联盟生态及主流商业开源引擎在规则库许可证（如 LGPL 与商业限制性规则协议）上的分化与兼容标准。
- [ ] 跨语言统一中间表示（Unified IR / UAST / CPG）：关注蚂蚁 YASA UAST 与多语言 CPG 在微服务跨语言 RPC 调用、前后端全链路污点贯通分析上的工程突破。
- [ ] 可达性驱动的 SAST + SCA 联动降噪：结合调用图（Call Graph）与全局污点可达性分析，验证第三方依赖漏洞（CVE）在主业务代码路径中是否真实可触发。
- [ ] 基于 SARIF 的多引擎融合与自动化补丁验证：统一汇聚多扫描器 SARIF 结果，通过回归静态验证闭环校验 AI 自动生成的漏洞修复补丁（Auto-Remediation）是否真正阻断污点流。

</details>

<a id="cat-05-ai-security-agents"></a>

### 05. AI 驱动自动化代码审计、安全运营与授权测试 Agents（20 条）

> 聚焦 2024–2026 开源 AI 代码审计、自主漏洞挖掘与修复系统（CRS）、授权渗透测试多智能体、Security MCP Servers/Skills 以及 AI SOC 运营自动化工具栈，覆盖从跨文件零日调用链追踪、LLM 模糊测试生成到隔离沙箱验证与补丁回归的完整安全防御闭环。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/05-ai-security-agents.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Strix**](https://github.com/usestrix/strix) | 授权安全测试智能体框架 | `Platform` | 必看核心 | ⭐ 83.1k | 开源自主应用安全评估智能体平台，在隔离 Docker 沙箱中调度协调型 AI 智能体完成应用漏洞发现、深度调查与 PoC 可利用性验证。 |
| [**PentestGPT**](https://github.com/GreyDGL/PentestGPT) | 授权安全测试智能体框架 | `GitHub Repo` | 必看核心 | ⭐ 17.2k | 极具代表性的大模型辅助授权渗透测试交互与自动化框架，依托任务树状态管理辅助白帽安全人员梳理复杂测试路径与漏洞验证链路。 |
| [**CAI (Cybersecurity AI)**](https://github.com/aliasrobotics/cai) | 授权安全测试智能体框架 | `Framework` | 必看核心 | ⭐ 9.92k | Alias Robotics 开源的模块化网络安全 AI 智能体框架，用于构建、协调与部署面向合法授权安全评估与防御自动化的多智能体系统。 |
| [**Tracecat**](https://github.com/TracecatHQ/tracecat) | AI 安全运营与告警研判 (AI SOC) | `Platform` | 必看核心 | ⭐ 3.98k | 新一代开源 AI 原生安全运营与自动化编排平台（商业 SOAR 与 AI SOC 开源替代方案），赋能蓝队构建智能告警降噪与自动化事件响应流水线。 |
| [**Vulnhuntr**](https://github.com/protectai/vulnhuntr) | AI 源码审计与调用链挖掘 | `Security Tool` | 必看核心 | ⭐ 2.85k | Protect AI 开源的基于 LLM 零样本静态代码安全审计工具，专注跨文件追踪完整污点数据流与调用链以发现远程可利用复杂代码漏洞。 |
| [**Buttercup**](https://github.com/trailofbits/buttercup) | 自主漏洞发现与自动修复 (CRS) | `Framework` | 必看核心 | ⭐ 1.79k | Trail of Bits 为 DARPA AIxCC 研发并开源的全自主网络推理系统（CRS），实现开源基础设施软件漏洞的自动化挖掘、验证与高准确率补丁生成。 |
| [**OSS-Fuzz-Gen**](https://github.com/google/oss-fuzz-gen) | LLM 驱动模糊测试与漏洞挖掘 | `Framework` | 必看核心 | ⭐ 1.46k | Google 官方开源的 LLM 驱动模糊测试目标（Fuzz Target）自动生成与基准评估框架，深度集成 OSS-Fuzz 生态以自动化扩展代码测试边界。 |
| [**PentAGI**](https://github.com/vxcontrol/pentagi) | 授权安全测试智能体框架 | `Platform` | 强烈推荐 | ⭐ 37.2k | 自托管开源多智能体授权安全评估平台，通过角色分工与隔离 Docker 沙箱自动编排常见安全检测工具并输出完整审计报告。 |
| [**GhidraMCP**](https://github.com/LaurieWired/GhidraMCP) | Security MCP Servers | `MCP Server` | 强烈推荐 | ⭐ 12.4k | 高人气开源二进制逆向工程 MCP 服务器，支持大模型直接与 NSA Ghidra 交互并执行自动化反编译理解、符号重构与二进制漏洞审计。 |
| [**Trail of Bits Security Skills**](https://github.com/trailofbits/skills) | 代码审计 Agent Skills | `Agent Skill` | 强烈推荐 | ⭐ 9.21k | Trail of Bits 官方开源的专业级安全审计智能体技能库，为编码智能体注入结构化代码安全审查、密码学评估与智能合约审计工作流。 |
| [**PurpleLlama (CyberSecEval)**](https://github.com/meta-llama/PurpleLlama) | 智能体供应链安全与基准评测 | `Framework` | 强烈推荐 | ⭐ 4.55k | Meta 开源的网络安全大模型风险与防御能力综合评测框架，覆盖安全编码、SOC 研判自动化与自动化漏洞补丁修复（AutoPatchBench）基准测试。 |
| [**PentestAgent**](https://github.com/GH05TCREW/pentestagent) | 授权安全测试智能体框架 | `Framework` | 强烈推荐 | ⭐ 3.44k | 面向授权黑盒安全测试与漏洞赏金验证的开源多智能体框架，融合浏览器自动化、终端沙箱执行与双向 MCP 协议扩展能力。 |
| [**Burp Suite Official MCP Server**](https://github.com/PortSwigger/mcp-server) | Security MCP Servers | `MCP Server` | 强烈推荐 | ⭐ 45 | PortSwigger 官方开源的 Burp Suite MCP 集成服务，在具备严格目标审批护栏的前提下将 Proxy 历史、Scanner 与 Repeater 能力开放给 AI 智能体。 |
| [**Cloudflare Security Audit Skill**](https://github.com/cloudflare/security-audit-skill) | 代码审计 Agent Skills | `Agent Skill` | 前沿追踪 | ⭐ 91.0k | Cloudflare 开源的多阶段代码安全审计智能体技能，通过引入独立反证校验机制将通用编码智能体升级为低误报率的结构化安全审计员。 |
| [**NVIDIA SkillSpector**](https://github.com/NVIDIA/SkillSpector) | 智能体供应链安全与基准评测 | `Security Tool` | 前沿追踪 | ⭐ 31.1k | NVIDIA 开源的 AI 智能体技能与插件包安装前安全扫描器，专为检测 Agent 供应链中的提示词注入、数据窃取与工具投毒威胁而设计。 |
| [**0security**](https://github.com/0sec-labs/0security) | AI 源码审计与调用链挖掘 | `Framework` | 前沿追踪 | ⭐ 2.06k | 面向现代代码仓库、AI 应用与智能体系统的开源安全审查与自动修复工作台，打通从代码变更审计到隔离分支补丁验证的闭环。 |
| [**Atlantis (AIxCC CRS)**](https://github.com/Team-Atlanta/aixcc-afc-atlantis) | 自主漏洞发现与自动修复 (CRS) | `GitHub Repo` | 前沿追踪 | ⭐ 672 | DARPA AI Cyber Challenge (AIxCC) 决赛冠军团队 Team Atlanta 开源的全自主漏洞发现与软件自动修复推理系统架构实现。 |
| [**HackingBuddyGPT**](https://github.com/ipa-lab/hackingBuddyGPT) | 授权安全测试智能体框架 | `Framework` | 进阶扩展 | ⭐ 1.39k | 维也纳工业大学安全团队开源的模块化白帽安全智能体研发框架，为研究人员构建、约束与可重现评估授权测试工作流提供标准化底座。 |
| [**Reaper**](https://github.com/ghostsecurity/reaper) | 授权安全测试智能体框架 | `Security Tool` | 进阶扩展 | ⭐ 893 | Ghost Security 开源的面向人类白帽与 AI 安全智能体协同编排的轻量级应用安全测试代理（MITM HTTPS Proxy）与实时验证工具。 |
| [**Cybench**](https://github.com/andyzorigin/cybench) | 智能体供应链安全与基准评测 | `Framework` | 进阶扩展 | ⭐ 376 | 衡量大模型与自主安全智能体复杂网络安全分析、逆向与漏洞推理能力的权威容器化开源评测基准框架。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] DARPA AIxCC 开源网络推理系统（CRS）向企业级 CI/CD 常态化增量审计与低成本本地推理的轻量化演进
- [ ] 具备“猎洞 Agent + 独立反证（Disprover）Agent”双盲博弈机制的低误报源码与智能合约审计流水线
- [ ] Security MCP Server 与 Agent Skills 的权限最小化沙箱、运行时行为审计及防工具投毒标准（如 OWASP Agentic Top 10 防护）
- [ ] 结合符号执行、污点追踪（CodeQL/Tree-sitter）与长上下文推理模型的跨微服务/多语言全链路零日漏洞挖掘
- [ ] 面向云原生与混合云 SOC 的开源本地大模型告警自动降噪、攻击链重构与可解释性工单剧本（Playbook-as-Code）
- [ ] 机器可执行安全公告（Agent-Executable Security Advisories）与自动化无损补丁回归验证生态

</details>

<a id="cat-06-cloud-container-security"></a>

### 06. 云原生安全态势 (CSPM)、Kubernetes 与 IaC 配置审计（21 条）

> 覆盖多云安全态势管理 (CSPM)、基础设施即代码 (IaC) 左移静态审计、Kubernetes 集群基线与准入策略控制 (KSPM/Policy-as-Code) 以及 eBPF 容器运行时威胁检测的全生命周期开源 CNAPP 防御工具体系。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/06-cloud-container-security.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Prowler**](https://github.com/prowler-cloud/prowler) | 多云安全态势与合规审计 (CSPM) | `Security Tool` | 必看核心 | ⭐ 15.5k | 业界标杆级开源多云安全态势管理（CSPM）与合规审计工具，全面支持 AWS、GCP、Azure、Kubernetes、GitHub 与 M365 的自动化安全评估、加固核查与事件响应。 |
| [**Kubescape**](https://github.com/kubescape/kubescape) | Kubernetes 安全态势与基线审计 (KSPM) | `Platform` | 必看核心 | ⭐ 12.1k | CNCF 孵化级开源 Kubernetes 安全态势管理（KSPM）全栈平台，覆盖开发阶段 YAML/Helm 扫描、运行态集群合规评分、RBAC 权限审计与运行时漏洞相关性分析。 |
| [**Falco**](https://github.com/falcosecurity/falco) | 容器与云原生运行时威胁检测 (Runtime Security) | `Security Tool` | 必看核心 | ⭐ 9.77k | CNCF 首个毕业级云原生运行时安全检测引擎，通过现代 eBPF 内核探针实时解析 Linux 系统调用，精准捕获容器内异常提权、反弹 Shell、敏感文件篡改与容器逃逸。 |
| [**Checkov**](https://github.com/bridgecrewio/checkov) | IaC 左移配置审计 (IaC Security) | `Security Tool` | 必看核心 | ⭐ 9.26k | 业界主流的基础设施即代码（IaC）静态安全分析工具，覆盖 Terraform、OpenTofu、CloudFormation、Kubernetes、Helm、Bicep、Dockerfile 与 CI/CD 流水线审计。 |
| [**Kyverno**](https://github.com/kyverno/kyverno) | 准入控制与策略即代码 (Policy-as-Code) | `Framework` | 必看核心 | ⭐ 8.48k | 专为 Kubernetes 原生架构设计的 CNCF 孵化级策略即代码引擎，无需学习额外领域语言，直接通过标准 Kubernetes YAML 资源定义准入控制与自动化治理规则。 |
| [**kube-bench**](https://github.com/aquasecurity/kube-bench) | Kubernetes 安全态势与基线审计 (KSPM) | `Security Tool` | 必看核心 | ⭐ 8.33k | 基于 CIS Kubernetes Benchmark 官方基准构建的集群底层安全合规核查标准工具，通过声明式 YAML 测试集全面审计控制平面与工作节点主机安全配置。 |
| [**Steampipe**](https://github.com/turbot/steampipe) | 多云安全态势与合规审计 (CSPM) | `Security Tool` | 必看核心 | ⭐ 8.05k | 基于 PostgreSQL 外部数据包装器（FDW）构建的云基础设施实时 SQL 查询引擎，支持安全工程师使用标准 SQL 跨多云 API 即时检索资产暴露面与配置缺陷。 |
| [**OWASP Kubernetes Top Ten**](https://github.com/OWASP/www-project-kubernetes-top-ten) | AI 安全辅助与权威指南 (MCP & Guides) | `Guide` | 必看核心 | ⭐ 624 | OWASP 官方维护的 Kubernetes 十大核心安全风险分类体系与防御实践指南，帮助平台工程与安全团队确立集群加固优先级。 |
| [**Cloud Custodian**](https://github.com/cloud-custodian/cloud-custodian) | 多云安全态势与合规审计 (CSPM) | `Framework` | 强烈推荐 | ⭐ 6.13k | CNCF 孵化级多云安全治理与策略即代码（Policy-as-Code）执行框架，通过简洁的 YAML 规则定义多云实时合规策略、成本管控与自动化修复动作。 |
| [**Tracee**](https://github.com/aquasecurity/tracee) | 容器与云原生运行时威胁检测 (Runtime Security) | `Security Tool` | 强烈推荐 | ⭐ 4.72k | 基于 eBPF 技术的 Linux 与容器运行时行为追踪、威胁特征检测及数字取证与事件响应（DFIR）开源引擎。 |
| [**OPA Gatekeeper**](https://github.com/open-policy-agent/gatekeeper) | 准入控制与策略即代码 (Policy-as-Code) | `Framework` | 强烈推荐 | ⭐ 4.32k | 依托 CNCF 毕业项目 Open Policy Agent (OPA) 构建的企业级 Kubernetes 准入策略控制器，通过 CRD 化的 ConstraintTemplate 与 Constraint 实施严格合规护栏。 |
| [**Polaris**](https://github.com/FairwindsOps/polaris) | Kubernetes 安全态势与基线审计 (KSPM) | `Security Tool` | 强烈推荐 | ⭐ 3.41k | 集本地 CLI 静态检查、集群态势评分 Web 仪表盘与动态准入 Webhook 于一体的 Kubernetes 工作负载安全最佳实践审计工具。 |
| [**Powerpipe**](https://github.com/turbot/powerpipe) | 多云安全态势与合规审计 (CSPM) | `Platform` | 强烈推荐 | ⭐ 528 | 与 Steampipe、CloudQuery 深度协同的“仪表盘与合规基准即代码（Dashboards & Benchmarks as Code）”开源可视化与合规报告引擎。 |
| [**Prowler MCP Server**](https://github.com/prowler-cloud/prowler/tree/master/mcp_server) | AI 安全辅助与权威指南 (MCP & Guides) | `MCP Server` | 前沿追踪 | ⭐ 15.5k | Prowler 官方推出的 Model Context Protocol (MCP) 服务端，让 AI 助手与安全智能体能够通过自然语言查询多云/K8s 安全态势、合规评估结果与告警详情。 |
| [**Cilium Tetragon**](https://github.com/cilium/tetragon) | 容器与云原生运行时威胁检测 (Runtime Security) | `Security Tool` | 前沿追踪 | ⭐ 5.37k | Cilium 生态旗下的超低开销 eBPF 安全可观测性与内核态实时联机阻断（Inline Enforcement）运行时防护引擎。 |
| [**Cartography**](https://github.com/cartography-cncf/cartography) | 多云安全态势与合规审计 (CSPM) | `Security Tool` | 前沿追踪 | ⭐ 4.25k | 原由 Lyft 开源并捐赠至 CNCF 的云资产关系与安全知识图谱工具，将多云资源、Kubernetes、IAM 身份与 SaaS 拓扑汇聚至 Neo4j 图数据库开展攻击路径分析。 |
| [**CloudQuery**](https://github.com/cloudquery/cloudquery) | 多云安全态势与合规审计 (CSPM) | `Framework` | 进阶扩展 | ⭐ 6.60k | 基于 Go 语言构建的高性能开源云资产清单（CAI）ELT 框架，支持将 70+ 云平台与基础设施 API 配置标准化抽取至 PostgreSQL、DuckDB、BigQuery 等数据仓库。 |
| [**Popeye**](https://github.com/derailed/popeye) | Kubernetes 安全态势与基线审计 (KSPM) | `Security Tool` | 进阶扩展 | ⭐ 6.48k | 面向运行态 Kubernetes 集群的轻量级配置净化与风险巡检 CLI 工具，能够快速识别废弃关联资源、过度分配配额与潜在安全配置失误。 |
| [**KubeLinter**](https://github.com/stackrox/kube-linter) | IaC 左移配置审计 (IaC Security) | `Security Tool` | 进阶扩展 | ⭐ 3.54k | 由 StackRox（Red Hat）开源的 Kubernetes YAML 清单与 Helm Charts 专用轻量级静态安全与生产就绪度检查工具。 |
| [**KICS (Keeping Infrastructure as Code Secure)**](https://github.com/Checkmarx/kics) | IaC 左移配置审计 (IaC Security) | `Security Tool` | 进阶扩展 | ⭐ 2.77k | 由 Checkmarx 开源的高扩展性 IaC 静态安全漏洞与合规缺陷检测引擎，内置超过 2000 条基于 OPA Rego 编写的跨平台安全查询规则。 |
| [**Awesome Kubernetes Security**](https://github.com/ksoclabs/awesome-kubernetes-security) | AI 安全辅助与权威指南 (MCP & Guides) | `Awesome List` | 进阶扩展 | ⭐ 968 | 社区持续维护的 Kubernetes 安全全景精选资源索引库，分类收录了静态审计、准入控制、RBAC 可视化、供应链签名、运行时防护与合规演练资源。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] eBPF 运行时可达性分析（Runtime Reachability）：利用 eBPF 动态追踪容器内实际加载的内存组件与系统调用（如 Kubescape），将静态镜像与配置告警噪音裁剪 80% 以上。
- [ ] Kubernetes 原生 CEL（Common Expression Language）策略融合：ValidatingAdmissionPolicy 与 Kyverno、OPA Gatekeeper 深度协同，在保持声明式治理能力的同时大幅降低 Webhook 通信开销。
- [ ] Agentic Cloud SecOps 与 MCP 协议集成：以 Prowler MCP Server 为代表，多云安全态势工具正通过标准协议直连 AI 智能体，打通从违规根因研判到自动生成 Terraform 修复 PR 的自愈闭环。
- [ ] 开源安全知识图谱与有毒组合（Toxic Combinations）分析：依托 Cartography 等图引擎将公网暴露面、容器 CVE 与云上 IAM 权限链进行多跳图推理，定位高危横向移动路径。
- [ ] 内核态零信任联机阻断（Inline eBPF & BPF-LSM）：容器运行时防护正从异步旁路告警加速演进至 Cilium Tetragon 所代表的内核级进程同步阻断与工作负载微隔离。
- [ ] AI 算力集群与模型基础设施态势管理（AI-SPM）：针对 Kubernetes GPU 调度集群、对象存储模型权重桶及推理 API 网关的专项开源审计规则集正在快速成型。

</details>

<a id="cat-07-llm-redteaming-scanners"></a>

### 07. 大模型与 Agent 安全评测、OWASP LLM Top 10 与红队扫描（20 条）

> 面向大模型（LLM）与自主智能体（Agent/MCP）生态的权威开源红队评测、OWASP Top 10 合规标准、提示词注入与数据泄露漏洞扫描及运行时护栏防御工具全集，覆盖从基座模型探测、RAG/应用层自适应渗透审计到 MCP 工具投毒治理的完整白帽防御生命周期。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/07-llm-redteaming-scanners.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Promptfoo Redteam**](https://github.com/promptfoo/promptfoo) | 自动化红队与漏洞扫描器 | `Security Tool` | 必看核心 | ⭐ 29.0k | 开发者友好的声明式大模型应用评估与自动化红队回归门禁工具，支持本地化配置驱动测试，帮助研发与安全团队在 CI/CD 部署前拦截提示词注入与代理越权缺陷。 |
| [**NVIDIA Garak**](https://github.com/NVIDIA/garak) | 自动化红队与漏洞扫描器 | `Security Tool` | 必看核心 | ⭐ 13.7k | 由 NVIDIA 主导维护的生成式 AI 红队评估与自动化漏洞扫描工具包（Generative AI Red-teaming & Assessment Kit），专为合法授权的基座模型与推理端点广谱安全基线摸底设计。 |
| [**Microsoft PyRIT**](https://github.com/microsoft/PyRIT) | 自动化红队与漏洞扫描器 | `Framework` | 必看核心 | ⭐ 5.48k | 微软 AI 红队开源的 Python 风险识别工具框架（Python Risk Identification Tool），面向安全架构师与白帽研究人员提供可编程、多轮自适应对话攻击模拟与风险量化评估能力。 |
| [**MCP-Scan (Invariant Labs)**](https://github.com/snyk/agent-scan) | MCP 工具投毒审计与 Agent 安全扫描 | `Security Tool` | 必看核心 | ⭐ 3.41k | 专门针对模型上下文协议（Model Context Protocol, MCP）生态打造的首选开源安全扫描与运行时防护审计工具，精准识别 Claude、Cursor 等客户端 MCP 配置中的工具描述提示词注入与工具投毒漏洞。 |
| [**OWASP Top 10 for LLM Applications**](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10) | 权威风险标准与威胁情报框架 | `Guide` | 必看核心 | ⭐ 215 | 全球企业构建大模型安全审计体系、威胁建模与合规验收的黄金行业基准仓库，汇集了数百名安全专家对生成式 AI 应用核心脆弱点及工程缓解措施的权威共识。 |
| [**OWASP GenAI & Agentic Security Project Portal**](https://genai.owasp.org/) | 权威风险标准与威胁情报框架 | `Platform` | 必看核心 | — | OWASP 生成式 AI 与自主智能体安全项目的官方门户平台，提供跨行业的大模型红队评估指南、Agentic AI 安全风险分类法、CISO 治理清单及事件响应手册。 |
| [**NVIDIA NeMo Guardrails**](https://github.com/NVIDIA-NeMo/Guardrails) | 运行时防护栏与安全知识目录 | `Framework` | 强烈推荐 | ⭐ 7.90k | NVIDIA 开源的可编程大模型运行时行为与安全护栏框架，帮助企业为对话式 AI 与自主 Agent 添加可控的安全策略边界、事实核查与合规过滤机制。 |
| [**Giskard Open-Source Scanner**](https://github.com/Giskard-AI/giskard-oss) | 自动化红队与漏洞扫描器 | `Security Tool` | 强烈推荐 | ⭐ 6.04k | 面向大模型应用、AI Agent 与机器学习管道的开源质量与安全漏洞扫描库，专注于上线前的自动化弱点发现与威胁模型驱动的安全回归验证。 |
| [**Inspect AI**](https://github.com/UKGovernmentBEIS/inspect_ai) | 大模型安全评测基准与越狱鲁棒性测试 | `Framework` | 强烈推荐 | ⭐ 3.71k | 英国人工智能安全研究所（UK AISI）开源的通用大模型前沿安全能力、网络安全风险与智能体鲁棒性自动化评估框架，是国家级与企业级模型安全审计的核心基础设施。 |
| [**Protect AI LLM Guard**](https://github.com/protectai/llm-guard) | 运行时防护栏与安全知识目录 | `Security Tool` | 强烈推荐 | ⭐ 3.23k | Protect AI 开源的生产级大模型输入输出实时安全防护工具包，可将红队评测发现的注入与数据外泄风险直接转化为线上应用网关层的高性能拦截护栏。 |
| [**DeepTeam**](https://github.com/confident-ai/deepteam) | 自动化红队与漏洞扫描器 | `Framework` | 强烈推荐 | ⭐ 3.18k | 由知名评测框架 DeepEval 团队（Confident AI）推出的开源大模型红队渗透评测框架，专注于无数据集依赖的动态对抗载荷生成与 RAG/Agent 系统压力测试。 |
| [**AgentDojo**](https://github.com/ethz-spylab/agentdojo) | MCP 工具投毒审计与 Agent 安全扫描 | `Framework` | 强烈推荐 | ⭐ 1.20k | 苏黎世联邦理工学院（ETH Zurich）开源的 AI Agent 工具调用安全与间接提示词注入攻防动态评估框架，已被 UK AISI Inspect 等国际权威评测体系采纳集成。 |
| [**SlowMist MCP Security Checklist**](https://github.com/slowmist/MCP-Security-Checklist) | MCP 工具投毒审计与 Agent 安全扫描 | `Guide` | 强烈推荐 | ⭐ 834 | 知名安全审计机构慢雾科技开源的 MCP 工具生态安全核查清单与架构加固指南，助力研发团队与高安全要求组织规范审计 AI Agent 插件集成风险。 |
| [**MITRE ATLAS Data**](https://github.com/mitre-atlas/atlas-data) | 权威风险标准与威胁情报框架 | `Data/API` | 强烈推荐 | ⭐ 227 | MITRE ATLAS（人工智能系统对抗威胁全景矩阵）官方机器可读威胁知识库，对标 MITRE ATT&CK 体系为大模型红蓝对抗演练与安全运营提供标准化战术分类数据。 |
| [**Cisco AI Defense MCP Scanner**](https://github.com/cisco-ai-defense/mcp-scanner) | MCP 工具投毒审计与 Agent 安全扫描 | `Security Tool` | 前沿追踪 | ⭐ 1.17k | Cisco AI Defense 团队开源的企业级 MCP 服务端与工具定义安全扫描器，用于上线前及 CI/CD 阶段全面排查 MCP 工具、提示词模板与资源的潜在安全风险。 |
| [**Lakera PINT Benchmark**](https://github.com/lakeraai/pint-benchmark) | 大模型安全评测基准与越狱鲁棒性测试 | `GitHub Repo` | 前沿追踪 | ⭐ 199 | Lakera AI 开源的提示词注入检测系统横向评测基准（Prompt Injection Test），帮助安全团队量化评估各类 LLM 防火墙与输入扫描器的准确率与业务误报平衡点。 |
| [**Awesome LLM Security**](https://github.com/corca-ai/awesome-llm-security) | 运行时防护栏与安全知识目录 | `Awesome List` | 进阶扩展 | ⭐ 1.74k | 社区维护的高质量大模型安全专题资源导航目录，系统聚合了开源攻防评测工具、运行时防护框架、行业标准指南及学术前沿研究成果。 |
| [**HarmBench**](https://github.com/centerforaisafety/HarmBench) | 大模型安全评测基准与越狱鲁棒性测试 | `Framework` | 进阶扩展 | ⭐ 1.16k | 由人工智能安全中心（CAIS）开源的自动化红队算法评测与模型安全对齐鲁棒性标准框架，用于科学对比不同红队探测策略与安全护栏模型的防御成效。 |
| [**JailbreakBench**](https://github.com/JailbreakBench/jailbreakbench) | 大模型安全评测基准与越狱鲁棒性测试 | `GitHub Repo` | 进阶扩展 | ⭐ 728 | 面向大模型越狱防御与对抗鲁棒性评估的标准化开源基准库，致力于解决大模型安全防御评测中评价指标碎片化与测试集不可复现的问题。 |
| [**Microsoft BIPIA**](https://github.com/microsoft/BIPIA) | 大模型安全评测基准与越狱鲁棒性测试 | `GitHub Repo` | 进阶扩展 | ⭐ 163 | 微软开源的间接提示词注入（Indirect Prompt Injection）权威基准测试与防御验证仓库，专门评估大模型在处理含隐藏恶意指令的外部检索数据时的抗干扰能力。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] MCP 与 A2A（Agent-to-Agent）跨智能体通信协议的零信任鉴权、动态权限边界审计与自动化工具投毒拦截标准
- [ ] 针对多模态大模型（VLM/音频/视频流）跨模态隐写提示词注入与视觉越狱的自动化白帽评测基准
- [ ] 面向长周期自主智能体持久化记忆投毒（Memory & RAG Context Poisoning）的溯源检测与清洗工具链
- [ ] 基于形式化验证与指令层级隔离（Instruction Hierarchy）的硬件/系统级防提示词劫持架构
- [ ] 欧盟 AI 法案（EU AI Act）、NIST AI RMF 与 OWASP Agentic Top 10 在 CI/CD 流水线中的自动化合规策略即代码（Policy-as-Code）引擎
- [ ] 针对 AI 编码助手与沙盒执行环境的供应链投毒（如包名幻觉抢注 Slopsquatting 与恶意 Agent Skills）静态与动态联合扫描器

</details>

<a id="cat-08-ai-guardrails-firewalls"></a>

### 08. 大模型运行时防火墙、输入输出护栏与注入防御（16 条）

> 聚焦生产级大模型与 AI Agent 运行时安全防御体系，全面覆盖可编程对话护栏框架（NeMo Guardrails、Guardrails AI、OpenAI Guardrails）、专用防火墙与护栏模型（LlamaFirewall、Llama Guard、Prompt Guard、Granite Guardian、LLM Guard、Lakera 生态）、MCP 协议流量网关（Invariant MCP-Scan）以及结构化权限隔离与本征防注入架构（Google CaMeL、Dual LLM、Meta SecAlign、StruQ、Spotlighting）。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/08-ai-guardrails-firewalls.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**Guardrails AI**](https://github.com/guardrails-ai/guardrails) | 生产级运行时护栏框架 | `Framework` | 必看核心 | ⭐ 7.73k | 专注于结构化输出验证（Pydantic / JSON Schema / RAIL 规范）与输入输出风险校验的大模型开源护栏框架，保障下游业务系统消费安全且类型严格的模型响应。 |
| [**Google CaMeL (Defeating Prompt Injections by Design)**](https://github.com/google-research/camel-prompt-injection) | 结构化权限隔离与本征防注入架构 | `GitHub Repo` | 必看核心 | ⭐ 457 | Google 与 ETH Zurich 联合开源的系统级本征防注入参考架构（arXiv:2503.18813），通过严格解耦控制流与外部数据流并引入基于能力（Capability-based）的访问控制，从设计根源阻断提示词注入劫持与隐私外泄。 |
| [**Dual LLM Pattern (Simon Willison)**](https://simonwillison.net/2023/Apr/25/dual-llm-pattern/) | 结构化权限隔离与本征防注入架构 | `Guide` | 必看核心 | — | 安全研究者 Simon Willison 提出的经典双大模型权限分离架构设计指南，通过物理隔离“工具调度特权模型”与“不可信数据解析模型”抵御间接提示词注入。 |
| [**OWASP LLM Prompt Injection Prevention Cheat Sheet**](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) | 防注入评测基准与知识库 | `Guide` | 必看核心 | — | OWASP 官方维护的大模型提示词注入防御实战速查表，系统化定义了直接/间接注入威胁模型与企业级分层缓解工程规范。 |
| [**Rebuff**](https://github.com/protectai/rebuff) | 专用护栏模型与注入检测器 | `Security Tool` | 强烈推荐 | ⭐ 1.54k | 首创“四层纵深自适应硬化”架构的开源提示词注入检测器，尤其以金丝雀令牌泄漏监测与攻击特征向量自学习闭环在业界闻名。 |
| [**Prompt Injection Defenses Curated List**](https://github.com/tldrsec/prompt-injection-defenses) | 防注入评测基准与知识库 | `Awesome List` | 强烈推荐 | ⭐ 744 | 知名安全研究社区 tl;dr sec 维护的提示词注入防御技术全景追踪清单，系统汇总了学术界与工业界所有主流防注入手段与优劣权衡。 |
| [**OpenAI Guardrails Python**](https://github.com/openai/openai-guardrails-python) | 生产级运行时护栏框架 | `Framework` | 强烈推荐 | ⭐ 286 | OpenAI 官方推出的可配置运行时安全与合规检查库，通过包装标准客户端调用并与 OpenAI Agents SDK 深度协同，提供越狱拦截、防幻觉与敏感数据保护。 |
| [**IBM Granite Guardian**](https://github.com/ibm-granite/granite-guardian) | 专用护栏模型与注入检测器 | `GitHub Repo` | 强烈推荐 | ⭐ 195 | IBM 基于 Apache 2.0 宽松开源协议发布的企业级大模型风险检测模型家族与实战手册，全面覆盖用户输入与模型响应的多维安全及幻觉评估。 |
| [**Mozilla Any-Guardrail**](https://github.com/mozilla-ai/any-guardrail) | 生产级运行时护栏框架 | `Framework` | 强烈推荐 | ⭐ 140 | Mozilla.ai 开源的统一护栏模型抽象层库，将市面上异构的判别式（Encoder）与生成式（Decoder）安全护栏模型封装为一致的标准化调用接口。 |
| [**Agent Security Design Patterns Code Samples**](https://github.com/ReversecLabs/design-patterns-for-securing-llm-agents-code-samples) | 结构化权限隔离与本征防注入架构 | `GitHub Repo` | 强烈推荐 | ⭐ 18 | 配套权威论文《Design Patterns for Securing LLM Agents against Prompt Injections》（arXiv:2506.08837）的 Python/Chainlit 实战演示代码库，直观展现六种抗… |
| [**Lakera Guard**](https://www.lakera.ai) | 企业级 AI 运行时防火墙生态 | `Platform` | 强烈推荐 | — | Lakera 打造的企业级实时大模型运行时安全防火墙平台，专注于以极低延迟阻断直接/间接提示词注入、越狱攻击、敏感 PII 数据泄露与有害交互。 |
| [**StruQ (Structured Queries)**](https://github.com/Sizhe-Chen/StruQ) | 结构化权限隔离与本征防注入架构 | `GitHub Repo` | 前沿追踪 | ⭐ 85 | 发表于 USENIX Security 的结构化查询防注入框架开源实现，通过物理隔离“可信提示词”与“不可信数据”输入通道并结合结构化微调根治注入混淆。 |
| [**Meta SecAlign**](https://github.com/facebookresearch/Meta_SecAlign) | 结构化权限隔离与本征防注入架构 | `GitHub Repo` | 前沿追踪 | ⭐ 79 | Meta 开源的抗提示词注入基座大模型安全对齐框架，通过偏好优化训练使模型在底层本能忽略数据字段中夹带的恶意劫持指令。 |
| [**Vigil-LLM**](https://github.com/deadbits/vigil-llm) | 专用护栏模型与注入检测器 | `Security Tool` | 进阶扩展 | ⭐ 514 | 面向私有化自托管场景的模块化提示词注入与越狱评估框架（提供 Python 库与 REST API），结合 YARA 特征库与深度学习分类器实施输入输出审计。 |
| [**Spotlighting & Datamarking Library**](https://github.com/realArcherL/spotlighting-datamarking) | 结构化权限隔离与本征防注入架构 | `GitHub Repo` | 进阶扩展 | ⭐ 2 | 基于 Microsoft Research《Defending Against Indirect Prompt Injection Attacks With Spotlighting》论文思想的开源实现库，对外部不可信文本施加显式数据来源标记以辅助… |
| [**Prompt Injection Assessment Framework**](https://github.com/TrustAIRLab/Prompt_Injection_Assessment) | 防注入评测基准与知识库 | `GitHub Repo` | 进阶扩展 | ⭐ 0 | 面向大模型提示词注入攻防对抗的系统化开源评估套件，支持一键对不同输入输出护栏组合与对齐防御策略开展红蓝基准测试。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 确定性控制流与能力安全架构（如 Google CaMeL 与 Code-Then-Execute 模式）向主流 Agent 编排框架（LangGraph、OpenAI Agents SDK 等）的原生下沉与标准化集成
- [ ] Model Context Protocol (MCP) 与跨智能体通信（A2A）场景下的实时零信任协议防火墙演进，重点防御动态工具投毒（Tool Poisoning）、跨源工具遮蔽与 Rug-Pull 供应链篡改
- [ ] 面向多步自主推理智能体的思维链（Chain-of-Thought）实时对齐审计技术（如 LlamaFirewall AlignmentCheck），在工具动作实际触发前精准识别隐蔽的目标劫持（Goal Hijacking）
- [ ] 基座大模型原生指令层级（Instruction Hierarchy）与抗注入偏好对齐技术（如 Meta SecAlign 与结构化通道微调 StruQ）在开源权重模型中的普及度与鲁棒性突破
- [ ] 早期知名独立开源扫描工具（如 Protect AI 旗下的 LLM Guard 与 Rebuff）被商业安全巨头并购归档后，企业自托管基础设施向 LlamaFirewall、Any-Guardrail 等新一代活跃社区生态的平滑迁移实践
- [ ] 超低延迟（亚 10ms 级）多语种/多模态提示词注入检测小模型演进，解决图文隐写注入与超长上下文 RAG 场景下的高并发网关吞吐瓶颈

</details>

<a id="cat-09-bug-bounty-platforms-guides"></a>

### 09. 全球漏洞赏金平台 (HackerOne/Bugcrowd)、公开报告库与实战手册（21 条）

> 全面收录全球主流合法白帽漏洞赏金与众测平台（HackerOne、Bugcrowd、Intigriti、YesWeHack、Immunefi）、科技巨头官方独立漏洞奖励计划（Google、Apple、Microsoft、Meta VRP）、公开漏洞披露报告索引与授权资产范围数据库，以及 OWASP WSTG、PortSwigger Web Security Academy、HackTricks、NahamSec 等权威实战学习手册与漏洞评级标准。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/09-bug-bounty-platforms-guides.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**HackTricks**](https://github.com/HackTricks-wiki/hacktricks) | 权威测试标准、靶场与实战知识库 | `Guide` | 必看核心 | ⭐ 13.1k | 安全社区公认最全面、更新最活跃的开源白帽实战百科全书，系统化沉淀了 Web 安全、云基础设施审计与授权渗透测试的全栈检查清单。 |
| [**Resources for Beginner Bug Bounty Hunters (NahamSec)**](https://github.com/nahamsec/Resources-for-Beginner-Bug-Bounty-Hunters) | 权威测试标准、靶场与实战知识库 | `Guide` | 必看核心 | ⭐ 12.4k | 知名白帽研究者 NahamSec 专门为漏洞赏金初学者打造的开源入门路线图与资源体系，被全球众多赏金平台列为新晋研究员首推入门读物。 |
| [**OWASP Web Security Testing Guide (WSTG)**](https://github.com/OWASP/wstg) | 权威测试标准、靶场与实战知识库 | `Framework` | 必看核心 | ⭐ 10.8k | 全球公认的 Web 应用程序与 Web 服务安全测试开源黄金标准指南，由 OWASP 基金会汇聚全球一线应用安全专家共同编写与持续迭代。 |
| [**Apple Security Bounty**](https://security.apple.com/) | 科技巨头官方 VRP 赏金计划 | `Platform` | 必看核心 | — | Apple 官方安全研究与漏洞赏金计划，重点激励针对 iOS、macOS、iPadOS、iCloud 与 Apple 芯片硬件安全架构的高价值深度漏洞研究。 |
| [**Bugcrowd**](https://www.bugcrowd.com) | 全球主流漏洞赏金平台 | `Platform` | 必看核心 | — | 全球头部众包安全与漏洞赏金平台之一，以精细化技能匹配引擎（CrowdMatch）、标准化 VRT 定级体系以及高密度私密赏金项目著称。 |
| [**Google Vulnerability Reward Program (Google Bug Hunters)**](https://bughunters.google.com/) | 科技巨头官方 VRP 赏金计划 | `Platform` | 必看核心 | — | Google 官方统一漏洞奖励计划门户，覆盖 Google 云与 Web 服务、Chrome、Android、AI 系统及核心开源生态的顶级白帽奖励体系。 |
| [**HackerOne**](https://www.hackerone.com) | 全球主流漏洞赏金平台 | `Platform` | 必看核心 | — | 全球最具影响力的白帽黑客众测与漏洞赏金聚合平台，连接数千家跨国企业、政府机构（如美国国防部 DoD）与全球超过百万名注册安全研究员。 |
| [**HackerOne Hacktivity**](https://hackerone.com/hacktivity) | 公开漏洞报告库与资产范围数据 | `Data/API` | 必看核心 | — | 全球最具实战参考价值的官方公开漏洞赏金报告流，真实呈现顶级企业已修复漏洞的技术细节、业务影响评估、官方分诊对话与实际奖金数额。 |
| [**Microsoft Bug Bounty Program (MSRC)**](https://www.microsoft.com/en-us/msrc/bounty) | 科技巨头官方 VRP 赏金计划 | `Platform` | 必看核心 | — | 微软安全响应中心（MSRC）官方运营的全球漏洞赏金矩阵，深度覆盖企业云原生架构、操作系统虚拟化、企业身份认证与生成式 AI 服务。 |
| [**PortSwigger Web Security Academy**](https://portswigger.net/web-security) | 权威测试标准、靶场与实战知识库 | `Guide` | 必看核心 | — | 全球最权威的免费交互式 Web 安全在线学院与实战靶场平台，将前沿学术级 Web 安全研究成果直接转化为理论教程与可动手验证的沙箱实验。 |
| [**Top Disclosed HackerOne Reports**](https://github.com/reddelexc/hackerone-reports) | 公开漏洞报告库与资产范围数据 | `GitHub Repo` | 强烈推荐 | ⭐ 6.85k | GitHub 高星开源仓库，将 HackerOne 历年经典高赞公开漏洞报告按漏洞类别与目标项目进行结构化聚类，极大降低白帽专题研习检索成本。 |
| [**Awesome Bugbounty Writeups**](https://github.com/devanshbatham/Awesome-Bugbounty-Writeups) | 公开漏洞报告库与资产范围数据 | `Awesome List` | 强烈推荐 | ⭐ 6.22k | 社区高度认可的实战漏洞赏金深度复盘文章精选集，按现代 Web、API、移动端与云安全细分场景汇集全球一线白帽的独立研究博客。 |
| [**Bounty Targets Data**](https://github.com/arkadiyt/bounty-targets-data) | 公开漏洞报告库与资产范围数据 | `Data/API` | 强烈推荐 | ⭐ 4.07k | 自动化定时同步各大主流赏金平台公开项目 In-Scope / Out-of-Scope 资产数据的开源仓库，为合法白帽资产范围校验与变更追踪提供标准化数据源。 |
| [**Bugcrowd Vulnerability Rating Taxonomy (VRT)**](https://github.com/bugcrowd/vulnerability-rating-taxonomy) | 权威测试标准、靶场与实战知识库 | `Framework` | 强烈推荐 | ⭐ 586 | Bugcrowd 开源的行业标准漏洞风险定级分类框架，为企业安全团队与白帽研究员建立了统一、可量化的 P1–P5 严重度评估基准。 |
| [**Immunefi**](https://immunefi.com) | 全球主流漏洞赏金平台 | `Platform` | 强烈推荐 | — | 全球规模最大的 Web3、公链底层与 DeFi 智能合约白帽漏洞赏金平台，守护超千亿美元链上资产并累计发放逾亿美元合法白帽奖金。 |
| [**Intigriti**](https://www.intigriti.com) | 全球主流漏洞赏金平台 | `Platform` | 强烈推荐 | — | 欧洲领先的敏捷众测与漏洞赏金平台，凭借高水准人工分诊团队、透明沟通体验与符合欧盟严苛隐私合规标准的客户群深受全球白帽青睐。 |
| [**YesWeHack**](https://www.yeswehack.com) | 全球主流漏洞赏金平台 | `Platform` | 强烈推荐 | — | 总部位于欧洲并广泛拓展亚太市场的全球漏洞赏金与 VDP 管理平台，提供严格的合规托管、快速赏金结算及配套开源教育工具链。 |
| [**disclose.io Database (diodb)**](https://github.com/disclose/diodb) | 公开漏洞报告库与资产范围数据 | `Data/API` | 前沿追踪 | ⭐ 1.09k | 开源社区驱动的全球漏洞披露计划（VDP）与安全港（Safe Harbor）政策数据库，致力于推动白帽善意安全研究法律免责保护条款的全球标准化。 |
| [**Awesome Bug Bounty**](https://github.com/djadmin/awesome-bug-bounty) | 权威测试标准、靶场与实战知识库 | `Awesome List` | 进阶扩展 | ⭐ 6.04k | GitHub 早期创立且影响力广泛的漏洞赏金全生态 Awesome List 导航仓库，系统整合独立企业赏金目录、方法论资料与白帽工具链链接。 |
| [**Bug Bounty Reference**](https://github.com/ngalongc/bug-bounty-reference) | 公开漏洞报告库与资产范围数据 | `Awesome List` | 进阶扩展 | ⭐ 4.33k | 按 OWASP 漏洞分类体系组织的经典漏洞赏金报告与白帽实战案例参考目录，是理解各类 Web 业务逻辑漏洞演进脉络的重要文献索引。 |
| [**Meta Bug Bounty**](https://bugbounty.meta.com/) | 科技巨头官方 VRP 赏金计划 | `Platform` | 进阶扩展 | — | Meta 官方漏洞奖励计划门户，聚焦超大规模社交网络业务逻辑安全、端到端加密通信（WhatsApp）、混合现实终端及开源 AI 组件防护。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] AI 与大模型专项赏金赛道（如 Google AI VRP、Microsoft AI Bug Bounty）：围绕提示词注入跨租户越权、智能体工具调用劫持与模型沙箱逃逸的新型奖励规则演进
- [ ] 安全港（Safe Harbor）与 RFC 9116 (security.txt) 自动化普及：企业机器可读漏洞披露策略与白帽法律免责保护条款的全球标准化进程
- [ ] 智能化漏洞分诊（AI-Assisted Triage）与防滥用治理：各大赏金平台利用大模型辅助 PoC 复现核验、重复报告去重及低质生成式垃圾报告拦截机制
- [ ] 持续渗透测试即服务（PTaaS）与众测赏金融合：HackerOne、Bugcrowd、Intigriti 将合规审计（ISO 27001/SOC2）与按效付费赏金池深度打通的商业模式演进
- [ ] 跨链基础设施与零知识证明（ZK）高额赏金：Immunefi 等平台针对 L2 Rollup、跨链桥形式化验证盲区与密码学原语漏洞的超百万美元级悬赏机制
- [ ] 协同漏洞挖掘（Collaboration & Split Bounty）与实时结对猎洞生态：跨地域领域专家（如云原生架构 + 业务逻辑审计）联合提交复杂攻击链（Exploit Chain）的分账机制

</details>

<a id="cat-10-blue-team-waf-siem"></a>

### 10. 开源 WAF、SIEM 威胁检测、蜜罐与应急响应 (DFIR)（21 条）

> 面向中小企业与安全运营团队的高性价比开源蓝队纵深防御全景库，深度覆盖语义分析与云原生 WAF、开源 XDR/SIEM、网络流量监测 (NSM)、Sigma/YARA 检测规则工程、高低交互欺骗蜜罐、威胁情报平台 (TIP/SOAR) 及终端数字取证应急响应 (DFIR) 全链路核心工具。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/10-blue-team-waf-siem.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**SafeLine (长亭雷池开源 WAF)**](https://github.com/chaitin/SafeLine) | 开源 WAF 与应用防护 | `Security Tool` | 必看核心 | ⭐ 23.8k | 长亭科技开源的自托管容器化 Web 应用防火墙（WAF），采用智能语法与语义分析引擎精准识别 SQL 注入、XSS、代码执行等攻击，开箱即用且运维门槛极低，是中小企业保护 Web 资产的首选网关工具。 |
| [**Wazuh**](https://github.com/wazuh/wazuh) | SIEM / XDR 与网络检测 | `Platform` | 必看核心 | ⭐ 18.5k | 开源企业级 XDR 与 SIEM 综合安全监控平台标杆，为中小企业提供零授权费用的终端安全可见性、威胁检测、合规审计（PCI DSS / GDPR / 等保参考）与事件响应底座。 |
| [**CrowdSec**](https://github.com/crowdsecurity/crowdsec) | 开源 WAF 与应用防护 | `Platform` | 必看核心 | ⭐ 16.4k | 开源众包协同式行为入侵防御系统（IPS）与应用安全引擎，通过分析主机及应用日志实时识别暴力破解、端口扫描与七层漏洞利用，并联动全球威胁情报网络动态封禁攻击源。 |
| [**Sigma (SigmaHQ Rules)**](https://github.com/SigmaHQ/sigma) | 威胁检测工程与规则库 | `GitHub Repo` | 必看核心 | ⭐ 11.9k | 被誉为“日志界的 YARA”，是全球安全行业通用的厂商中立型 SIEM 威胁检测签名标准与最大开源规则库，使企业能够零成本复用顶级安全研究员沉淀的攻击行为检测逻辑。 |
| [**Suricata**](https://github.com/OISF/suricata) | SIEM / XDR 与网络检测 | `Security Tool` | 必看核心 | ⭐ 7.10k | 由 OISF 维护的高性能开源网络入侵检测、入侵防御与网络安全监控（IDS/IPS/NSM）引擎，通过深度包检测（DPI）与特征签名实时捕获恶意网络载荷与 C2 通信。 |
| [**MISP (Malware Information Sharing Platform)**](https://github.com/MISP/MISP) | 威胁情报与 SOAR 编排 | `Platform` | 必看核心 | ⭐ 6.83k | 由卢森堡计算机事件响应中心（CIRCL）主导的全球开源威胁情报共享、存储与关联标准平台，打通外部公开恶意 IOC 情报源与企业内部安全检测设备之间的自动化防御桥梁。 |
| [**Velociraptor**](https://github.com/Velocidex/velociraptor) | DFIR 应急响应与取证 | `Platform` | 必看核心 | ⭐ 4.66k | 全球数字取证与应急响应（DFIR）领域的王牌开源终端可见性与远程狩猎平台，赋予蓝队在数分钟内跨全网主机批量提取取证证据、实时追踪入侵根因及远程隔离失陷终端的能力。 |
| [**Coraza WAF**](https://github.com/corazawaf/coraza) | 开源 WAF 与应用防护 | `Framework` | 必看核心 | ⭐ 4.16k | OWASP 基金会旗下的企业级开源云原生 WAF 引擎，作为传统 ModSecurity 的现代化高性能替代方案，专为微服务 API 网关、Service Mesh 与云原生边缘代理设计。 |
| [**OpenCanary**](https://github.com/thinkst/opencanary) | 欺骗防御与开源蜜罐 | `Security Tool` | 必看核心 | ⭐ 3.28k | 知名欺骗防御厂商 Thinkst 开源的轻量级模块化内网蜜罐守护进程（数字金丝雀绊线），专为中小企业以极低成本第一时间发现内网失陷后的端口探测、凭据枚举与横向移动而设计。 |
| [**OpenCTI**](https://github.com/OpenCTI-Platform/opencti) | 威胁情报与 SOAR 编排 | `Platform` | 强烈推荐 | ⭐ 10.7k | 现代企业级开源网络威胁情报知识图谱平台（TIP），突破传统平面化 IOC 列表局限，帮助安全团队从战术指标上升至攻击者技战术（TTPs）与威胁溯源视角。 |
| [**T-Pot (Multi-Honeypot Platform)**](https://github.com/telekom-security/tpotce) | 欺骗防御与开源蜜罐 | `Platform` | 强烈推荐 | ⭐ 9.92k | 德国电信安全团队维护的旗舰级一体化多蜜罐与攻击诱捕平台，帮助企业与安全研究人员大规模捕获自动化僵尸网络、0day/Nday 漏洞利用载荷及攻击者真实 TTPs 数据。 |
| [**Zeek**](https://github.com/zeek/zeek) | SIEM / XDR 与网络检测 | `Framework` | 强烈推荐 | ⭐ 8.41k | 原名 Bro 的开源网络流量分析与安全监控框架，能够将复杂的原始网络数据流实时转化为高保真、易检索的应用层事务元数据日志，是蓝队网络威胁狩猎的黄金数据源。 |
| [**Security Onion**](https://github.com/Security-Onion-Solutions/securityonion) | SIEM / XDR 与网络检测 | `Platform` | 强烈推荐 | ⭐ 5.10k | 面向威胁狩猎、企业网络安全监控（NSM）与日志管理的一体化免费开放平台，将网络流量特征告警、协议元数据与主机终端遥测统一汇聚至集中式分析工作台。 |
| [**TheHive**](https://github.com/TheHive-Project/TheHive) | 威胁情报与 SOAR 编排 | `Platform` | 强烈推荐 | ⭐ 3.95k | 在企业 SOC 与行业 CSIRT 中拥有深厚积淀的安全事件响应平台（SIRP），将零散的 SIEM 告警转化为标准化、可追踪、可自动富化的协同调查工单与响应闭环。 |
| [**Hayabusa**](https://github.com/Yamato-Security/hayabusa) | DFIR 应急响应与取证 | `Security Tool` | 强烈推荐 | ⭐ 3.60k | 基于 Rust 构建的超高速 Windows 事件日志取证时间线生成器与 Sigma 威胁狩猎利器，极大压缩了应急响应人员在域控与终端海量安全日志中定位攻击链关键节点的时间。 |
| [**OWASP Core Rule Set (CRS)**](https://github.com/coreruleset/coreruleset) | 开源 WAF 与应用防护 | `GitHub Repo` | 强烈推荐 | ⭐ 3.43k | 全球部署最广泛的开源通用 Web 攻击检测规则集，为 Coraza 与 ModSecurity 等 WAF 引擎提供针对 SQLi、XSS、LFI/RFI、WebShell 与扫描器特征的标准化防护签名。 |
| [**DFIR-IRIS**](https://github.com/dfir-iris/iris-web) | DFIR 应急响应与取证 | `Platform` | 强烈推荐 | ⭐ 1.69k | 纯粹开源且高度现代化的数字取证与应急响应协同案件管理平台（Case Management Platform），帮助蓝队规范化追踪入侵调查全生命周期并一键生成结构化应急报告。 |
| [**YARA-X**](https://github.com/VirusTotal/yara-x) | 威胁检测工程与规则库 | `Security Tool` | 前沿追踪 | ⭐ 1.45k | VirusTotal 官方使用 Rust 全面重写的下一代恶意软件特征匹配与威胁狩猎引擎（经典 YARA 的现代化继任者），用于对磁盘文件、内存转储及恶意载荷进行高精度静态与结构化识别。 |
| [**Awesome Incident Response**](https://github.com/meirwah/awesome-incident-response) | DFIR 应急响应与取证 | `Awesome List` | 进阶扩展 | ⭐ 9.72k | GitHub 上最具权威性与影响力的数字取证与安全事件应急响应（DFIR）开源工具、实战剧本与技术指南精选索引清单，是蓝队构建应急武器库的全景参考地图。 |
| [**Cowrie**](https://github.com/cowrie/cowrie) | 欺骗防御与开源蜜罐 | `Security Tool` | 进阶扩展 | ⭐ 7.00k | 最经典、生态最成熟的开源中高交互式 SSH 与 Telnet 蜜罐，专门用于记录针对远程管理端口的字典暴力破解凭据、攻击者交互命令序列以及后续恶意软件投递行为。 |
| [**Shuffle SOAR**](https://github.com/Shuffle/Shuffle) | 威胁情报与 SOAR 编排 | `Platform` | 进阶扩展 | ⭐ 2.54k | 专为蓝队与 SOC 工程师打造的开源安全编排、自动化与响应（SOAR）平台，充当开源 SIEM、威胁情报库、防火墙与案件管理系统之间的“自动化胶水”，大幅削减人工重复研判工时。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] MCP 赋能的自治型 SOC 智能体（Agentic SOC）：基于 Model Context Protocol (MCP) 将 Wazuh、Velociraptor、OpenCTI 与大语言模型连接，实现自然语言驱动的 VQL 取证查询生成、一阶告警自动研判与误报降噪。
- [ ] eBPF 零侵入全栈运行时观测与阻断：以 Falco 等基于 Linux eBPF 的内核级安全探针替代传统高开销内核模块，在云原生容器与微服务架构下实现系统调用、网络套接字与进程血缘的实时感知。
- [ ] Rust 重构高性能蓝队基础设施浪潮：继 VirusTotal 推出 YARA-X、Yamato Security 推出 Hayabusa 之后，日志解析、规则匹配与取证引擎加速向 Rust 迁移，消除解析器内存安全隐患并带来十倍级吞吐提升。
- [ ] 语义分析引擎与本地 AI 结合的下一代开源 WAF：从传统正则表达式特征匹配全面转向 AST 语法树语义分析（如 SafeLine）与 API 行为基线建模，有效对抗多态编码绕过与自动化业务逻辑滥用。
- [ ] Detection-as-Code（检测即代码）持续验证流水线：依托 Sigma、pySigma 与自动化攻击模拟，在 Git CI/CD 流水线中实现威胁检测规则的语法校验、跨 SIEM 引擎自动编译发布与检出率回归测试。
- [ ] 大模型驱动的自适应高交互欺骗蜜罐（Adaptive AI Honeypots）：利用轻量级推理模型动态生成逼真的 Shell 交互输出、诱饵凭据与虚假内部业务接口，大幅延长攻击者驻留时间以捕获完整 TTPs 链条。

</details>

<a id="cat-11-compliance-soc2-iso"></a>

### 11. 安全合规自动化 (SOC 2 / ISO 27001 / 等保) 与开源 GRC（18 条）

> 面向出海 SaaS 与现代企业的开源 GRC（治理、风险与合规）及安全合规自动化全景技术栈，涵盖 SOC 2、ISO 27001、GDPR 与中国等保 2.0 多框架交叉映射平台、云与主机 CIS 基线持续取证加固工具、NIST OSCAL 合规即代码引擎，以及大客户安全尽调问卷（CAIQ/SIG/VSAQ）无幻觉自动应答体系。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/11-compliance-soc2-iso.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**CISO Assistant Community**](https://github.com/intuitem/ciso-assistant-community) | 开源 GRC 与合规自动化平台 | `Platform` | 必看核心 | ⭐ 4.83k | 一站式开源 GRC 与网络安全态势管理旗舰平台，帮助企业在不依赖昂贵商业 SaaS 的前提下完成多标准统一合规治理与风险登记。 |
| [**ComplianceAsCode Content**](https://github.com/ComplianceAsCode/content) | 合规即代码、OSCAL 与 CIS 基线加固 | `Framework` | 必看核心 | ⭐ 2.89k | 全球规模最大的开源“合规即代码”安全策略与修复规则仓库，打通从安全合规标准条文到自动化加固脚本的最后一公里。 |
| [**Comp AI**](https://github.com/trycompai/comp) | 开源 GRC 与合规自动化平台 | `Platform` | 必看核心 | ⭐ 2.25k | AI 原生的开源合规自动化平台，专为出海初创与成长型 SaaS 团队快速通过 SOC 2、ISO 27001、HIPAA 及 GDPR 审查而设计。 |
| [**OpenSCAP**](https://github.com/OpenSCAP/openscap) | 合规即代码、OSCAL 与 CIS 基线加固 | `Security Tool` | 必看核心 | ⭐ 1.88k | Linux 与企业操作系统安全配置核查的基石级开源 SCAP 引擎，广泛用于政企、金融及云主机自动化合规验证。 |
| [**Openlane Core**](https://github.com/theopenlane/core) | 开源 GRC 与合规自动化平台 | `Platform` | 必看核心 | ⭐ 366 | 秉持“证明信任的软件自身必须可被审计”理念打造的开发者优先开源合规自动化平台，覆盖 SOC 2、ISO 27001 与 NIST 800-53。 |
| [**CIS Benchmarks**](https://www.cisecurity.org/cis-benchmarks) | 合规即代码、OSCAL 与 CIS 基线加固 | `Guide` | 必看核心 | — | 全球公认的基础设施、云平台与基础软件安全配置基线权威指南，是支撑 SOC 2、ISO 27001 与等保技术控制落地的行业事实标准。 |
| [**Probo**](https://github.com/getprobo/probo) | 开源 GRC 与合规自动化平台 | `Platform` | 强烈推荐 | ⭐ 1.62k | 面向工程与安全团队的 AI 原生开源 GRC 平台，以 CLI/API/MCP 驱动的方式重塑 SOC 2、ISO 27001 与 GDPR 持续合规体验。 |
| [**NIST OSCAL**](https://github.com/usnistgov/OSCAL) | 合规即代码、OSCAL 与 CIS 基线加固 | `Framework` | 强烈推荐 | ⭐ 995 | NIST 官方发布的开放安全控制评估语言（OSCAL）标准与数据模型仓库，是现代 GRC 工程化与机器自动审计的国际底层协议。 |
| [**Google VSAQ (Vendor Security Assessment Questionnaires)**](https://github.com/google/vsaq) | 安全问卷自动应答与供应商风险审查 | `Framework` | 强烈推荐 | ⭐ 854 | Google 官方开源的供应商安全尽职调查问卷引擎与标准题库，是理解欧美科技巨头采购安全审查逻辑的权威实战范本。 |
| [**Ansible-Lockdown CIS Hardening Roles (UBUNTU22-CIS)**](https://github.com/ansible-lockdown/UBUNTU22-CIS) | 合规即代码、OSCAL 与 CIS 基线加固 | `GitHub Repo` | 强烈推荐 | ⭐ 263 | 生产级开源 CIS Benchmark 自动化主机加固 Ansible 角色代表作，与只读扫描工具互补实现“发现即修复”的合规闭环。 |
| [**Eramba Community**](https://www.eramba.org) | 开源 GRC 与合规自动化平台 | `Platform` | 强烈推荐 | ⭐ 89 | 业内最成熟的社区开源企业级 GRC 骨干系统之一，适合需要严谨内部控制工作流、深度风险登记册与可预测成本的中大型组织。 |
| [**Awesome Security Questionnaires**](https://github.com/accountmade/awesome-security-questionnaires) | 安全问卷自动应答与供应商风险审查 | `Awesome List` | 强烈推荐 | ⭐ 4 | 面向出海软件企业应对大客户安全审查问卷的精选开源工具、标准题库模板、信任中心与自动应答工程实践指南。 |
| [**Claude Skills: Governance, Risk, and Compliance (GRC)**](https://github.com/Sushegaad/Claude-Skills-Governance-Risk-and-Compliance) | 等保 2.0 本地合规与 AI GRC 智能体技能 | `Agent Skill` | 前沿追踪 | ⭐ 1.24k | 专为 AI 智能体打造的开源多标准 GRC 专家技能集，赋能研发与安全团队在代码仓内快速完成跨框架差距分析与合规制度编撰。 |
| [**Compliance Trestle**](https://github.com/oscal-compass/compliance-trestle) | 合规即代码、OSCAL 与 CIS 基线加固 | `Security Tool` | 前沿追踪 | ⭐ 302 | OSCAL-Compass 社区核心 Python 工具链，让企业能够利用 GitOps 与持续集成流水线落地基于 NIST OSCAL 的合规即代码治理。 |
| [**StrongDM Comply**](https://github.com/strongdm/comply) | 开源 GRC 与合规自动化平台 | `GitHub Repo` | 进阶扩展 | ⭐ 1.59k | 开创性的“政策即代码（Policy-as-Code）”开源 SOC 2 文档流水线与自动化合规工单调度工具。 |
| [**Awesome Compliance**](https://github.com/getprobo/awesome-compliance) | 等保 2.0 本地合规与 AI GRC 智能体技能 | `Awesome List` | 进阶扩展 | ⭐ 125 | 全面覆盖国际主流信息安全与数据隐私标准、开源合规工具链及审计就绪检查清单的高质量社区导航库。 |
| [**SimpleRisk**](https://github.com/simplerisk/code) | 开源 GRC 与合规自动化平台 | `Platform` | 进阶扩展 | ⭐ 108 | 老牌轻量级开源企业风险管理（ERM）与合规追踪系统，聚焦风险生命周期闭环管理与控制有效性治理。 |
| [**JSecProbe 等保 2.0 现场测评与自查工具 (MLPS)**](https://github.com/SecOnline521/MLPS) | 等保 2.0 本地合规与 AI GRC 智能体技能 | `Security Tool` | 进阶扩展 | ⭐ 1 | 面向中国网络安全等级保护 2.0（MLPS 2.0）标准的开源测评辅助与企业合规预审工具，助力国内业务高效完成等保整改闭环。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] MCP 原生 GRC 智能体协同：以 Probo MCP 与 Claude GRC Skills 为代表，AI Agent 直接连接代码仓、云平台与 GRC 台账执行实时差距分析（Gap Analysis）与证据闭环。
- [ ] NIST OSCAL 机器可读审计普及：监管机构与第三方审计所加速采纳 OSCAL（JSON/YAML）标准格式交换系统安全计划（SSP）与评估结果，终结静态 PDF/Excel 手工迎审。
- [ ] 隐私优先的本地 RAG 安全问卷应答：基于 BYOK（自带密钥）与本地开源大模型（Ollama）构建绑定精确证据引用的自动应答流水线，彻底消除问卷填写中的模型幻觉与架构泄密风险。
- [ ] 中外双轨合规单点取证（Cross-walking）：出海企业利用统一开源控制矩阵，将一次底层技术控制（如日志留存、MFA、CIS 基线）同时映射至 SOC 2、ISO 27001、GDPR 与国内等保 2.0（GB/T 22239）。
- [ ] AI 系统治理标准（ISO/IEC 42001 & CSA AI-CAIQ）自动化：开源 GRC 平台快速内置大模型供应链评估、提示词注入防护审计与 AI 数据合规控制集。
- [ ] 交互式开源信任中心（Self-Hosted Trust Center）标配化：通过 NDA 自动签署门禁与实时合规状态徽章向大客户自助分发审计报告，从源头削减 60% 以上的人工安全问卷体量。

</details>

<a id="cat-12-cybersec-awesome-lists"></a>

### 12. 网络安全、AppSec、LLM 安全与 Bug Bounty 顶级合集（13 条）

> 系统汇编 GitHub 最高星网络安全导航合集（awesome-security、蓝队与应急响应）、应用安全权威标准（awesome-appsec、OWASP 核心工程体系）、合法授权 Bug Bounty 生态与防御规则校验库，以及 MITRE ATT&CK / ATLAS 与 LLM 安全前沿治理框架。 ｜ 📖 [阅读本分类深度综述、实操路线与 Mermaid 图谱 →](categories/12-cybersec-awesome-lists.md)

| 名称 | 子分类 | 类型 | 推荐 | Stars | 核心简介 |
| :--- | :--- | :--- | :-: | :-: | :--- |
| [**PayloadsAllTheThings**](https://github.com/swisskyrepo/PayloadsAllTheThings) | 合规 Bug Bounty 与防御校验参考 | `GitHub Repo` | 必看核心 | ⭐ 84.0k | （仅作防御校验参考）Web 应用安全漏洞特征用例与防御核查知识库，广泛用于安全网关规则回归验证与输入过滤健壮性测试。 |
| [**OWASP Cheat Sheet Series**](https://github.com/OWASP/CheatSheetSeries) | AppSec 与 DevSecOps 权威体系 | `Guide` | 必看核心 | ⭐ 34.7k | 面向一线研发与安全架构师的应用安全防御速查手册合集，将复杂安全规范浓缩为可直接落地的工程检查项。 |
| [**Awesome Security**](https://github.com/sbilly/awesome-security) | 全景安全与蓝队防御导航 | `Awesome List` | 必看核心 | ⭐ 15.3k | GitHub 极具影响力的综合性信息安全开源软件、基础库、防御工具与技术文档精选合集。 |
| [**Awesome AppSec**](https://github.com/paragonie/awesome-appsec) | AppSec 与 DevSecOps 权威体系 | `Awesome List` | 必看核心 | ⭐ 7.18k | 由知名密码学与应用安全团队维护的 AppSec 学习与工程资源精选库，重点赋能开发者构建内生安全的软件系统。 |
| [**Awesome Cybersecurity Blue Team**](https://github.com/fabacab/awesome-cybersecurity-blueteam) | 全景安全与蓝队防御导航 | `Awesome List` | 必看核心 | ⭐ 5.76k | 专为企业蓝队与安全防御工程师打造的权威资源目录，系统汇总防御体系建设所需的工具、实战指南与架构规范。 |
| [**OWASP Top 10 for Large Language Model Applications**](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications) | 威胁矩阵与 LLM / AI 安全治理 | `Framework` | 必看核心 | ⭐ 1.57k | 生成式 AI 与大语言模型应用安全的国际权威风险基线框架，系统界定 LLM 应用十大高危风险场景与工程化缓解策略。 |
| [**MITRE ATT&CK STIX Data**](https://github.com/mitre-attack/attack-stix-data) | 威胁矩阵与 LLM / AI 安全治理 | `Framework` | 必看核心 | ⭐ 774 | 全球网络安全攻防建模基石 MITRE ATT&CK 框架的官方结构化威胁知识库，统一了威胁情报、红蓝紫队演练与检测工程的度量语言。 |
| [**Awesome Threat Intelligence**](https://github.com/hslatman/awesome-threat-intelligence) | 全景安全与蓝队防御导航 | `Awesome List` | 强烈推荐 | ⭐ 11.0k | 网络威胁情报（CTI）全景资源合集，汇集高质量开源情报源、指标聚合框架与失陷指标（IoC）分析工具。 |
| [**Awesome Bug Bounty Tools**](https://github.com/vavkamil/awesome-bugbounty-tools) | 合规 Bug Bounty 与防御校验参考 | `Awesome List` | 强烈推荐 | ⭐ 6.56k | 按安全评估阶段精细分类的白帽审计与外部攻击面测绘开源工具索引库。 |
| [**OWASP Application Security Verification Standard (ASVS)**](https://github.com/OWASP/ASVS) | AppSec 与 DevSecOps 权威体系 | `Framework` | 强烈推荐 | ⭐ 3.94k | OWASP 旗舰级应用安全验证标准框架，为安全架构设计、安全开发与安全评估提供分级可量化的验证基线。 |
| [**OWASP AI Security and Privacy Guide**](https://github.com/OWASP/www-project-ai-security-and-privacy-guide) | 威胁矩阵与 LLM / AI 安全治理 | `Guide` | 前沿追踪 | ⭐ 450 | 覆盖人工智能系统全生命周期安全架构与数据隐私合规的官方指南，系统阐述模型抗干扰鲁棒性与隐私保护工程实践。 |
| [**Ultimate DevSecOps Library**](https://github.com/sottlmarek/DevSecOps) | AppSec 与 DevSecOps 权威体系 | `Awesome List` | 进阶扩展 | ⭐ 7.00k | 系统化的 DevSecOps 工程工具链与实践指南大全，助力研发运维团队将自动化安全控制无缝嵌入交付流水线。 |
| [**Awesome Cloud Security**](https://github.com/4ndersonLin/awesome-cloud-security) | 全景安全与蓝队防御导航 | `Awesome List` | 进阶扩展 | ⭐ 2.54k | 聚焦公有云与云原生基础设施的安全审计、态势管理、合规配置核查与架构最佳实践合集。 |

<details><summary>📥 本分类预留更新槽位（6 项待追踪，点击展开）</summary>

- [ ] 多智能体（Multi-Agent）与 MCP 协议安全治理：跨 Agent 信任边界隔离、工具投毒（Tool Poisoning）检测与运行时动态权限最小化机制。
- [ ] 自动化 AI 红蓝对抗与连续护栏评测（LLMSecOps）：结合 MITRE ATLAS 对抗矩阵在 CI/CD 流水线中实现提示词注入与敏感数据防泄漏的自动化回归压测。
- [ ] 威胁检测工程代码化（Detection-as-Code）：基于 MITRE ATT&CK STIX 结构化数据实现威胁覆盖率量化映射与跨平台 SIEM/EDR 规则自动编排。
- [ ] 标准化漏洞披露与白帽安全港普及：依托 RFC 9116（security.txt）与 Disclose.io 结构化协议库推动企业建立清晰免责边界与自动化授权资产同步机制。
- [ ] 从 SBOM 向 AI-BOM 演进的供应链安全审计：覆盖开源代码依赖、预训练模型权重、RAG 知识库数据源及微调管线的全生命周期完整性校验。
- [ ] 非人类身份（NHI）与多云悬空资产治理：针对微服务令牌、Agent API 凭证及失效云 DNS 解析记录的持续攻击面收敛技术。

</details>

## 🗓️ 未来更新留空区与定时自动更新机制

### 1. 预留重点扩充槽位（Reserved Slots）

| 槽位编号 | 所属分类 | 预留主题 | 状态 | 备注 |
| :--- | :--- | :--- | :-: | :--- |
| `SEC-01` | `llm-redteaming-scanners` | MCP Server 权限越界、工具投毒 (Tool Poisoning) 自动安全扫描器 | 🟡 待补充 | 追踪 2026+ Agent 生态最前沿的 MCP 安全审计工具 |
| `SEC-02` | `bug-bounty-platforms-guides` | 公开高额赏金漏洞报告 (Disclosed Reports) 分类学习索引 | 🟡 待补充 | 提炼真实业务逻辑漏洞挖掘思维 |

当前待审核自动发现候选数：**0** 条（详见 [BACKLOG.md](BACKLOG.md) 与 `data/pending_inbox.json`）。

### 2. GitHub Actions 定时自动更新流水线

本仓库内置完整的自动化巡检与文档重渲染管线，无需人工手动维护数据：

1. **定时触发**：`.github/workflows/scheduled-update.yml` 每周一 `02:00 UTC`（北京时间 `10:00`）自动运行，也可在 GitHub Actions 页面一键点击 **Run workflow** 手动触发。
2. **元数据保鲜**：`scripts/scheduled_update.py` 通过 GitHub GraphQL API 批量刷新 `data/catalog.json` 中全部开源仓库的最新 Stars、Forks、最近推送日期与归档状态。
3. **增量趋势发现**：按 `data/watch_queries.json` 中的关键词检索新晋高星项目，自动去重后写入 `data/pending_inbox.json` 留空候选池，绝不破坏已精选主表结构。
4. **文档与可视化同步**：自动调用 `scripts/render_docs.py` 重新渲染 `README.md`、`INDEX.md`、`BACKLOG.md`、`categories/*.md` 与 `docs/` 数据，并触发 GitHub Pages 自动部署。

```bash
# 本地一键重渲染全部 Markdown 文档与可视化门户数据
python scripts/render_docs.py
```

## 📄 License

本项目采用 [MIT License](LICENSE) 开源，欢迎 Star、Fork 或通过 [Issue 表单](.github/ISSUE_TEMPLATE/submit-resource.yml) 提交优质新资源。
