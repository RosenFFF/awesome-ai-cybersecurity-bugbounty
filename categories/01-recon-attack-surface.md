# 01. 外部攻击面管理 (EASM) 与自动化资产侦察工具链

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/#cat=recon-attack-surface) · [📥 待补充留空区](../BACKLOG.md)

> 面向合法授权白帽测试与企业持续威胁暴露面管理（CTEM）的外部攻击面管理（EASM）开源技术栈全景，涵盖子域名与 ASN 测绘、高速异步端口扫描、HTTP/TLS 协议指纹识别、现代无头 Web 爬虫、网络空间搜索引擎 CLI/MCP 以及自托管自动化侦察编排平台。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **179,437** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 演进趋势与架构分层

外部攻击面管理（EASM）已从单次渗透前的信息收集，演进为企业**持续威胁暴露面管理（CTEM）**的核心底座。面对多云架构、微服务 API 与边缘节点的频繁变更，影子资产、悬挂域名与未授权端口暴露成为高危风险源。现代开源侦察生态已形成**“管道化原子工具 + 递归事件编排 + 自托管持续监控平台”**的三层协同架构。

### 核心工具链能力矩阵

1. **边界拓荒与域名测绘**：依托 `OWASP Amass` 与 `subfinder`、`asnmap`、`dnsx`、`tlsx`，聚合证书透明度（CT）、被动 DNS、ASN 路由及 TLS SAN 字段，实现低噪点边界枚举与泛解析清洗。
2. **高速端口扫描与服务探针**：利用异步并发的 `Masscan`、`RustScan` 与 `naabu` 快速定位开放端口，再交由 `httpx` 提取状态码、技术栈指纹与响应哈希。
3. **动态爬虫与空间引擎联动**：`Katana` 结合无头浏览器解析 SPA 动态路由与 API 端点，配合 `gowitness` 视觉截图归档；同时借助 `Shodan`、`cencli` 及 `uncover` 秒级检索全球网络空间测绘索引。
4. **编排平台与 AI 协同**：`BBOT` 以事件驱动模型实现递归资产发现，`reNgine`、`SpiderFoot` 与 `Open-ASM` 构建可视化资产台账与差分告警，并通过 `MCP Server` 支持 AI 智能体交互式暴露面研判。

### 合规与工程化基线

所有工具链仅限用于企业自有资产盘点、书面授权白帽测试及公开漏洞赏金项目。工程落地须配置发包速率限制（Rate Limit）、扫描窗口与审计日志，确保业务稳定与合规。

## ⚡ 实操落地路线

1. 步骤 1：授权边界确认与种子资产锚定 —— 严格核验书面授权范围（Scope），利用 asnmap、OWASP Amass 及 BGP/WHOIS 数据梳理目标组织的主域名、ASN 自治系统号与公网 CIDR 网段。
2. 步骤 2：多源被动测绘与 DNS 泛解析净化 —— 并行调用 subfinder、uncover（联动 Shodan 与 Censys API）汇集历史与被动子域名，通过 dnsx 与 tlsx 执行高并发存活解析、证书 SAN 反查及泛解析去重。
3. 步骤 3：分层端口发现与存活服务指纹识别 —— 使用 naabu、RustScan 或 Masscan 在受控速率与排除 CDN 策略下扫描开放端口，并将结果通过管道输入 httpx 提取 HTTP 状态码、标题与组件技术栈指纹。
4. 步骤 4：动态端点深度爬取与视觉快照分拣 —— 针对存活 Web 与多云资产运行 Katana 无头爬虫及 cloud_enum 挖掘隐藏 API 路由与公开存储桶，同步利用 gowitness 生成可视化截图画廊快速分拣高价值目标。
5. 步骤 5：持续监控编排与暴露面差分告警 —— 将原子工具流水线沉淀至 reNgine、BBOT 或 Open-ASM 平台，建立周期巡检基线，对新增影子资产、异常开放高危端口及证书配置漂移触发自动化告警闭环。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    A["授权范围与种子资产 (Root Domain / ASN / Org)"] --> B["被动情报与空间测绘 (Shodan / cencli / uncover)"]
    A --> C["ASN 与子域名枚举 (Amass / subfinder / asnmap)"]
    B --> D["DNS 泛解析清洗与证书反查 (dnsx / tlsx)"]
    C --> D
    D --> E["高速异步端口扫描 (naabu / RustScan / Masscan)"]
    E --> F["HTTP 探针与技术栈指纹 (httpx)"]
    F --> G["深度动态爬虫与视觉归档 (Katana / gowitness / cloud_enum)"]
    G --> H["持续 EASM 台账与差分告警 (reNgine / BBOT / SpiderFoot / Open-ASM)"]
    H --> I["AI 安全智能体联动研判 (Shodan MCP Server / CTEM 闭环)"]
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Katana**](https://github.com/projectdiscovery/katana) | Web 深度爬虫与视觉测绘 | `Security Tool` | 必看核心 | ⭐ 18.1k<br><sub>2026-12-28</sub> | 新一代命令行与库双模 Web 爬虫框架，专为现代重度 JavaScript 渲染应用（SPA）设计，能够高效测绘深层 URL 路径、前端路由与隐藏 API 接口。<br><sub>💡 兼具高速标准 HTTP 解析模式与无头浏览器（Headless Chrome）混合模式，支持自动表单填充、作用域控制、JS 文件静态/动态端点提取及自定义字段过滤。</sub> | `go install github.com/projectdiscovery/katana/cmd/katana@latest && ka…` |
| 2 | [**OWASP Amass**](https://github.com/owasp-amass/amass) | 子域名与基础设施测绘 | `Framework` | 必看核心 | ⭐ 15.7k<br><sub>2026-12-29</sub> | OWASP 旗舰级外部攻击面映射与网络基础设施发现框架，利用多源情报抓取、递归 DNS 分析与图谱关联技术深度还原组织外部数字足迹。<br><sub>💡 结合开放资产模型（Open Asset Model）与图数据库存储，深度关联 ASN、BGP 路由、WHOIS、证书透明度及主动 DNS 变异爆破，适合大型集团复杂边界测绘。</sub> | `go install -v github.com/owasp-amass/amass/v4/...@master && amass enu…` |
| 3 | [**Subfinder**](https://github.com/projectdiscovery/subfinder) | 子域名与基础设施测绘 | `Security Tool` | 必看核心 | ⭐ 15.1k<br><sub>2026-12-28</sub> | 基于 Go 语言开发的高性能被动子域名发现工具，通过模块化并发查询海量公开数据源与 API，快速构建授权目标域名的子域资产清单。<br><sub>💡 纯被动多源聚合架构（支持数十种被动 DNS、CT 日志与威胁情报 API），零目标网络接触即可完成高速子域名枚举；原生支持 stdin/stdout 管道与 JSONL 输出。</sub> | `go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@…` |
| 4 | [**httpx**](https://github.com/projectdiscovery/httpx) | 端口扫描与服务指纹 | `Security Tool` | 必看核心 | ⭐ 10.8k<br><sub>2026-12-28</sub> | 现代自动化侦察流水线中不可或缺的多用途 HTTP 探针工具，基于 retryablehttp 构建，用于高速验证 Web 服务存活性并提取多维应用指纹。<br><sub>💡 集成了状态码、页面标题、Content-Length、Wappalyzer 技术栈指纹、Favicon MMH3 哈希、JARM 指纹及响应体正则匹配等数十种探针能力。</sub> | `go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest && h…` |
| 5 | [**reNgine**](https://github.com/yogeshojha/rengine) | 综合 EASM 平台与编排框架 | `Platform` | 必看核心 | ⭐ 9.04k<br><sub>2026-12-29</sub> | 业界高人气的自托管开源 Web 应用自动化侦察与外部攻击面管理平台，通过可视化流水线将子域发现、端口扫描、视觉截图与端点搜集整合为持久化资产数据库。<br><sub>💡 提供直观的 Web 控制台、YAML 自定义扫描引擎配置、多目标项目分组、子域名变更持续监控（Continuous Monitoring）、资产关系图谱以及与 Nuclei 的无缝衔接。</sub> | `git clone https://github.com/yogeshojha/rengine && cd rengine && ./in…` |
| 6 | [**Naabu**](https://github.com/projectdiscovery/naabu) | 端口扫描与服务指纹 | `Security Tool` | 必看核心 | ⭐ 6.48k<br><sub>2026-12-28</sub> | 以可靠性与简洁管道集成为核心设计目标的高速端口扫描工具，能够快速枚举目标主机或 CIDR 网段的开放端口并输出结构化 JSON。<br><sub>💡 支持 SYN 半开扫描与 CONNECT 扫描，内置 CDN/WAF IP 自动识别跳过策略（避免误扫云厂商边缘节点），并可无缝联动 Nmap 进行深度服务识别。</sub> | `go install -v github.com/projectdiscovery/naabu/v2/cmd/naabu@latest &…` |
| 7 | [**Shodan Python & CLI**](https://github.com/achillean/shodan-python) | 网络空间测绘引擎与 MCP | `Data/API` | 必看核心 | ⭐ 3.61k<br><sub>2024-08-05</sub> | 全球知名网络空间测绘搜索引擎 Shodan 的官方 Python 库与 CLI 工具，无需主动向目标发包即可秒级检索公网设备、工业控制端口、TLS 证书与历史开放服务。<br><sub>💡 提供完整的 `shodan` 命令行工具与 Python SDK，支持历史快照检索、组织/ASN 暴露面统计、SSL 证书指纹搜索、蜜罐评分及实时网络暴露监控告警（Alert）。</sub> | `pip install shodan && shodan init YOUR_API_KEY && shodan search --fie…` |
| 8 | [**dnsx**](https://github.com/projectdiscovery/dnsx) | 子域名与基础设施测绘 | `Security Tool` | 必看核心 | ⭐ 2.96k<br><sub>2026-12-28</sub> | 轻量高速的多功能 DNS 解析与验证工具包，专用于大规模子域名存活校验、DNS 记录提取、PTR 反向查询及泛解析清洗。<br><sub>💡 支持 A/AAAA/CNAME/PTR/TXT/MX 等全记录高并发解析，内置高精度泛解析（Wildcard DNS）自动识别与过滤机制，有效消除大规模域名爆破后的脏数据。</sub> | `go install -v github.com/projectdiscovery/dnsx/cmd/dnsx@latest && sub…` |
| 9 | [**Masscan**](https://github.com/robertdavidgraham/masscan) | 端口扫描与服务指纹 | `Security Tool` | 强烈推荐 | ⭐ 26.2k<br><sub>2026-10-05</sub> | 面向大规模网段与互联网级资产普查的异步无状态 TCP 端口扫描器，是大型企业盘点超大规模公网 IP 地址池暴露端口的经典底层引擎。<br><sub>💡 采用自研异步 TCP/IP 用户态协议栈与无状态 SYN Cookie 技术，单机在万兆网卡环境下发包速率可达千万 PPS 级别，兼容类 Nmap 命令行参数。</sub> | `masscan -p80,443,8080 192.0.2.0/24 --rate=1000 -oJ results.json` |
| 10 | [**SpiderFoot**](https://github.com/smicallef/spiderfoot) | 综合 EASM 平台与编排框架 | `Platform` | 强烈推荐 | ⭐ 25.9k<br><sub>2026-04-13</sub> | 经典的开源情报（OSINT）自动化收集与外部威胁暴露面关联分析平台，适合企业安全运营团队进行多维实体数字足迹溯源与风险暴露评估。<br><sub>💡 内置 200+ 情报采集与关联分析模块，涵盖域名、IP、ASN、邮箱泄露、威胁情报黑名单及暗网公开索引，兼具 Web 可视化分析界面与命令行模式。</sub> | `git clone https://github.com/smicallef/spiderfoot.git && cd spiderfoo…` |
| 11 | [**RustScan**](https://github.com/bee-san/RustScan) | 端口扫描与服务指纹 | `Security Tool` | 强烈推荐 | ⭐ 21.0k<br><sub>2026-12-28</sub> | 基于 Rust 编写的现代超高速端口扫描器，主打“先快速锁定全端口开放列表，再精准移交 Nmap 做深度协议与脚本探测”的两阶段协同模式。<br><sub>💡 充分发挥 Rust 异步 I/O 极速并发优势，内置自适应学习机制动态调整批次大小以避免系统文件描述符耗尽，并自动将发现的开放端口转发至 Nmap。</sub> | `docker run -it --rm --name rustscan rustscan/rustscan:latest -a 192.0…` |
| 12 | [**BBOT**](https://github.com/blacklanternsecurity/bbot) | 综合 EASM 平台与编排框架 | `Framework` | 强烈推荐 | ⭐ 11.7k<br><sub>2026-12-29</sub> | 受 SpiderFoot 启发构建的新一代模块化递归互联网资产扫描与 EASM 框架，擅长通过多跳线索循环放大资产发现深度。<br><sub>💡 采用独特的事件驱动递归架构（子域名→IP→反查新域名→提取云存储→爬取 JS 新子域），内置近百个异步 Python 模块，支持 Neo4j 图谱导出与团队级 EASM 编排。</sub> | `pipx install bbot && bbot -t example.com -p subdomain-enum web-basic` |
| 13 | [**gowitness**](https://github.com/sensepost/gowitness) | Web 深度爬虫与视觉测绘 | `Security Tool` | 强烈推荐 | ⭐ 4.61k<br><sub>2026-12-23</sub> | 基于 Go 与无头 Chromium 的 Web 视觉侦察与截图归档工具，帮助安全分析师在成千上万个存活 Web 资产中直观定位管理后台、测试环境与异常暴露面。<br><sub>💡 利用 Chrome Headless 批量抓取目标网站高清截图、DOM 结构、响应头与证书信息，自带现代 Web 画廊控制台支持按技术栈与视觉相似度快速分拣高价值资产。</sub> | `go install github.com/sensepost/gowitness@latest && gowitness scan fi…` |
| 14 | [**uncover**](https://github.com/projectdiscovery/uncover) | 网络空间测绘引擎与 MCP | `Security Tool` | 强烈推荐 | ⭐ 3.15k<br><sub>2026-12-28</sub> | 多网络空间搜索引擎统一聚合查询封装器，消除不同测绘平台 API 差异，实现跨平台公网暴露主机交叉核验与自动化管道编排。<br><sub>💡 统一封装 Shodan、Censys、FOFA、Hunter、Quake、ZoomEye、Netlas、CriminalIP 等主流空间测绘引擎 API，一条命令即可并发交叉查询并直接通过…</sub> | `go install -v github.com/projectdiscovery/uncover/cmd/uncover@latest…` |
| 15 | [**tlsx**](https://github.com/projectdiscovery/tlsx) | 子域名与基础设施测绘 | `Security Tool` | 强烈推荐 | ⭐ 1.18k<br><sub>2026-12-28</sub> | 专注于 TLS/SSL 握手探测与证书数据采集的命令行工具与库，广泛用于通过 IP/端口证书 SAN 字段发现绕过 CDN 的真实后端关联域名。<br><sub>💡 支持多种 TLS 握手模式（crypto/tls、ztls、openssl），可批量提取证书使用者备用名称（SAN）与通用名（CN）以反查隐藏域名，并识别过期证书与弱加密套件。</sub> | `go install github.com/projectdiscovery/tlsx/cmd/tlsx@latest && tlsx -…` |
| 16 | [**Censys CLI (cencli)**](https://github.com/censys/cencli) | 网络空间测绘引擎与 MCP | `Data/API` | 强烈推荐 | ⭐ 35<br><sub>2026-12-29</sub> | 互联网资产与证书搜索引擎 Censys 的官方新一代命令行客户端，专注于高精度全端口协议识别、全球 X.509 证书库检索与企业云外部暴露面盘点。<br><sub>💡 由 Censys 官方推出的新一代 Go 语言独立 CLI（替代旧版 Python CLI），原生适配 Censys Platform API，支持高速主机资产查询、证书链透明度检索与批量…</sub> | `brew install censys/tap/cencli && cencli view 8.8.8.8` |
| 17 | [**Open-ASM**](https://github.com/oasm-platform/open-asm) | 综合 EASM 平台与编排框架 | `Platform` | 前沿追踪 | ⭐ 360<br><sub>2026-12-29</sub> | 新一代云原生自托管开源攻击面管理（OASM）平台，提供分布式资产清点、持续暴露面跟踪、统一工作区管理与 AI 驱动的风险上下文研判能力。<br><sub>💡 采用 NestJS 核心服务 + Go 分布式扫描 Worker + PostgreSQL (pgvector) 现代云原生架构，支持容器化插件连接器扩展与内置 AI Studio 安全辅…</sub> | `docker compose up -d (详见仓库官方快速启动配置)` |
| 18 | [**Shodan MCP Server**](https://github.com/Cyreslab-AI/shodan-mcp-server) | 网络空间测绘引擎与 MCP | `MCP Server` | 前沿追踪 | ⭐ 56<br><sub>2026-09-20</sub> | 将 Shodan 网络空间测绘与漏洞情报 API 标准化封装为 MCP 协议服务的开源实现，支持 Claude、Cursor 及企业安全 Agent 通过自然语言开展外部资产暴露面研判。<br><sub>💡 基于 Model Context Protocol 暴露主机情报、DNS 正反向解析、SSL 证书分析、CVE/CPE 检索与 InternetDB 免密钥速查等 30+ 工具接口，赋能…</sub> | `npx -y @cyreslab-ai/shodan-mcp-server (需配置环境变量 SHODAN_API_KEY)` |
| 19 | [**cloud_enum**](https://github.com/initstring/cloud_enum) | Web 深度爬虫与视觉测绘 | `Security Tool` | 进阶扩展 | ⭐ 2.19k<br><sub>2026-10-04</sub> | 多云环境公开资产枚举 OSINT 工具，用于辅助企业蓝军与授权测试人员发现配置不当的公有云对象存储桶、云数据库及无服务器应用端点。<br><sub>💡 覆盖 AWS（S3/Apps）、Microsoft Azure（Blob/Databases/VM）与 GCP（GCS/AppEngine/Firebase）三大公有云，支持基于企业关键字…</sub> | `pip install -r requirements.txt && python3 cloud_enum.py -k exampleco…` |
| 20 | [**asnmap**](https://github.com/projectdiscovery/asnmap) | 子域名与基础设施测绘 | `Security Tool` | 进阶扩展 | ⭐ 1.17k<br><sub>2026-12-26</sub> | 快速将组织名称、域名或 ASN 自治系统号映射为公网 IP 网段（CIDR）的基础设施测绘工具，助力安全团队厘清企业自有网络边界。<br><sub>💡 支持按组织名称、ASN 编号、IP 或域名双向查询对应的公网 CIDR 地址段，可直接通过管道衔接端口扫描器完成集团级 IP 资产盘点。</sub> | `go install github.com/projectdiscovery/asnmap/cmd/asnmap@latest && as…` |
| 21 | [**Awesome Attack Surface Management**](https://github.com/Escape-Technologies/awesome-attack-surface-management) | 综合 EASM 平台与编排框架 | `Awesome List` | 进阶扩展 | ⭐ 49<br><sub>2026-01-13</sub> | 专注于攻击面管理（ASM）领域的权威精选知识库与开源工具索引，涵盖外部资产发现、API 测绘、持续监控框架及方法论文献。<br><sub>💡 系统梳理了开源 EASM 工具、DNS/SSL 发现技术、云资产盘点、API 暴露面发现方法论以及主流行业技术报告，分类严谨且紧跟现代云与 API 安全趋势。</sub> | `在线查阅 GitHub Markdown 知识库索引并按企业技术栈选型组合` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] AI Agent 与 MCP 原生侦察编排：基于 Model Context Protocol (MCP) 将 Shodan、Censys 与 ProjectDiscovery 工具链无缝接入大模型安全智能体，实现自然语言驱动的暴露面假设验证与资产关联推理。
- [ ] 从 EASM 向持续威胁暴露面管理 (CTEM) 演进：新一代开源平台（如 Open-ASM）正将外部资产发现与漏洞可达性验证、攻击路径图谱及业务风险优先级评分深度融合。
- [ ] 云原生与临时性影子资产实时捕获：针对 Serverless 函数、多云存储桶、CI/CD 临时预览环境（Preview URLs）及 CDN 悬挂记录的准实时证书透明度流（CT Log Streaming）监听技术。
- [ ] 现代 API 与 GraphQL/gRPC 隐式攻击面测绘：结合前端 JS Bundle 静态分析与动态无头渲染，自动化还原未文档化的微服务 API 端点与 Schema 结构。
- [ ] IPv6 双栈空间测绘与目标地址预测算法：基于前缀熵分析与生成式种子扩展模型的 IPv6 活跃资产探测技术，突破传统遍历扫描在 128 位地址空间下的性能瓶颈。
- [ ] 加密资产清单（CBOM）与后量子迁移审计：利用 TLS 深度探针自动化盘点公网证书链、密钥算法与密码套件，支撑企业零信任网关演进与后量子密码（PQC）合规改造。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
