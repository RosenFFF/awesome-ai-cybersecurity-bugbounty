# 10. 开源 WAF、SIEM 威胁检测、蜜罐与应急响应 (DFIR)

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/#cat=blue-team-waf-siem) · [📥 待补充留空区](../BACKLOG.md)

> 面向中小企业与安全运营团队的高性价比开源蓝队纵深防御全景库，深度覆盖语义分析与云原生 WAF、开源 XDR/SIEM、网络流量监测 (NSM)、Sigma/YARA 检测规则工程、高低交互欺骗蜜罐、威胁情报平台 (TIP/SOAR) 及终端数字取证应急响应 (DFIR) 全链路核心工具。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **164,073** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 中小企业低成本构建企业级蓝队防线架构综述

面对高度自动化与隐蔽化的网络威胁，预算与专职安全人力受限的中小企业无需依赖昂贵的商业安全套件，完全可以依托模块化、高互操作性的开源蓝队生态，低成本构建覆盖“边界拦截—内网感知—情报关联—取证响应”的纵深安全运营中心（SOC）。

#### 1. 应用边界防护与众包协同阻断（WAF & IPS）
传统纯正则匹配 WAF 常面临高误报与编码绕过难题。现代开源应用防护呈现双轨演进：一是以 **SafeLine（长亭雷池）** 为代表的容器化自托管 WAF，内置智能语义分析引擎与反爬虫人机验证，开箱即用且误报率极低；二是以 OWASP **Coraza** 搭配 **OWASP CRS** 规则集的云原生 Go 语言引擎，可无缝嵌入 Caddy、Envoy、Traefik 等现代网关。结合 **CrowdSec** 的主机日志行为分析与全球众包恶意 IP 信誉网络，可在应用层与网络层实现秒级联动封禁及虚拟补丁防护。

#### 2. 全域威胁检测、规则工程与欺骗防御（SIEM / NSM / Honeypot）
在统一监控层，**Wazuh** 凭借跨平台轻量级 Agent 整合了安全日志聚合、文件完整性监控（FIM）、漏洞扫描、合规基线审计与主动响应，成为中小企业首选的开源 XDR/SIEM 底座。网络与云原生侧通过 **Suricata**、**Zeek**（或一体化平台 **Security Onion**）深度解析流量元数据，辅以 **Falco** 基于 eBPF 的容器运行时异常捕获，实现端网云立体可见。检测逻辑依托 **Sigma** 规则库与 **YARA-X** 引擎实现厂商中立的威胁建模。同时，在内网关键网段额外部署轻量级欺骗绊线 **OpenCanary** 与公网侧 **T-Pot** / **Cowrie** 蜜罐，可以近乎零误报的极高信噪比第一时间锁定内网横向移动。

#### 3. 情报驱动编排与数字取证应急响应（TIP / SOAR / DFIR）
当检测层触发高危告警后，可通过开源 SOAR 平台 **Shuffle** 自动调用 **MISP** 与 **OpenCTI** 威胁情报知识图谱完成 IOC 信誉富化，并将确认事件推送到 **TheHive** 或 **DFIR-IRIS** 建立协同调查案件。一旦发生终端失陷，应急团队即可利用 **Velociraptor** 的 VQL 查询引擎在全网秒级开展远程取证狩猎，配合 **Hayabusa** 高速解析 Windows 事件日志生成攻击时间线，迅速完成根因溯源、主机隔离与攻击面收敛闭环。

## ⚡ 实操落地路线

1. 第1步【应用边界收敛与协同封禁】：在公网 Web 入口部署 SafeLine（雷池）或内嵌 Coraza + OWASP CRS 的反向代理拦截七层漏洞利用，同时在宿主机运行 CrowdSec 分析访问日志，联动防火墙 Bouncer 自动封禁扫描器与暴力破解源 IP。
2. 第2步【全域遥测汇聚与内网欺骗布防】：在服务器与办公终端统一分发 Wazuh Agent 采集系统日志、文件完整性（FIM）与合规基线，网络侧利用 Suricata/Zeek 解析流量并在核心网段埋设 OpenCanary 欺骗节点，实现内网横向移动零误报感知。
3. 第3步【标准化威胁检测规则落地】：引入 SigmaHQ 社区规则库映射 MITRE ATT&CK 攻击技术，编译部署至 Wazuh/OpenSearch 检索平台，并利用 YARA-X 对高疑落地文件及蜜罐捕获载荷执行高速特征扫描。
4. 第4步【情报富化与 SOAR 自动化分诊】：通过 Shuffle SOAR 监听 SIEM 高危告警，自动向 MISP 与 OpenCTI 查询可观测指标（IOC）关联情报，命中高危阈值后自动在 TheHive 或 DFIR-IRIS 中创建结构化应急调查案件。
5. 第5步【远程终端取证与闭环遏制】：应急分析师借助 Velociraptor 下发 VQL 狩猎任务并远程调用 Hayabusa 提取失陷主机事件日志生成攻击时间线，确认根因后执行远程终端网络隔离，并将新提取的 IOC 回哺至边界 WAF/IPS 与威胁情报库。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    Traffic["外部访问流量与主机行为"] --> Perimeter["边界防护: SafeLine / Coraza + CrowdSec"]
    Traffic --> Deception["欺骗诱捕: OpenCanary / T-Pot / Cowrie"]
    Perimeter --> Telemetry["端网云遥测: Wazuh Agent / Suricata / Zeek / Falco"]
    Deception --> Telemetry
    Rules["检测规则工程: Sigma / OWASP CRS / YARA-X"] --> SIEM["统一检测中心: Wazuh SIEM / Security Onion"]
    Telemetry --> SIEM
    SIEM --> SOAR["自动化编排: Shuffle SOAR"]
    TIP["威胁情报平台: MISP / OpenCTI"] --> SOAR
    SOAR --> Case["协同案件响应: TheHive / DFIR-IRIS"]
    Case --> DFIR["终端取证与遏制: Velociraptor + Hayabusa"]
    DFIR -->|"回哺新IOC与封禁策略"| Perimeter
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**SafeLine (长亭雷池开源 WAF)**](https://github.com/chaitin/SafeLine) | 开源 WAF 与应用防护 | `Security Tool` | 必看核心 | ⭐ 23.8k<br><sub>2026-12-28</sub> | 长亭科技开源的自托管容器化 Web 应用防火墙（WAF），采用智能语法与语义分析引擎精准识别 SQL 注入、XSS、代码执行等攻击，开箱即用且运维门槛极低，是中小企业保护 Web 资产的首选网关工具。<br><sub>💡 首创面向开源社区的智能语义分析算法（非传统纯正则匹配），具备极低误报率与强抗绕过能力；内置动态 HTML/JS 加密防护、人机验证反爬虫（Anti-Bot）与现代化 Web 控制台。</sub> | `基于 Docker 容器化一键部署反向代理，通过可视化 Web UI 配置站点转发、CC 防护阈值与自定义黑白名单。` |
| 2 | [**Wazuh**](https://github.com/wazuh/wazuh) | SIEM / XDR 与网络检测 | `Platform` | 必看核心 | ⭐ 18.5k<br><sub>2026-12-29</sub> | 开源企业级 XDR 与 SIEM 综合安全监控平台标杆，为中小企业提供零授权费用的终端安全可见性、威胁检测、合规审计（PCI DSS / GDPR / 等保参考）与事件响应底座。<br><sub>💡 单平台融合 SIEM 与 XDR 核心能力：支持日志聚合分析、文件完整性监控 (FIM)、终端漏洞清单比对、CIS 合规基线核查 (SCA)、容器安全监控及自动化脚本主动响应（Active…</sub> | `支持通过官方脚本或 Docker 快速部署 Wazuh Server、Indexer (基于 OpenSearch) 与 Dashboar…` |
| 3 | [**CrowdSec**](https://github.com/crowdsecurity/crowdsec) | 开源 WAF 与应用防护 | `Platform` | 必看核心 | ⭐ 16.4k<br><sub>2026-12-29</sub> | 开源众包协同式行为入侵防御系统（IPS）与应用安全引擎，通过分析主机及应用日志实时识别暴力破解、端口扫描与七层漏洞利用，并联动全球威胁情报网络动态封禁攻击源。<br><sub>💡 独创“检测（Security Engine）与阻断（Remediation Bouncers）解耦”架构；内置基于 Coraza 的 AppSec WAF 组件支持虚拟补丁，同时与全球社区…</sub> | `在 Linux/Windows/Kubernetes 部署 CrowdSec Engine 解析日志，并在 iptables、Cloudf…` |
| 4 | [**Sigma (SigmaHQ Rules)**](https://github.com/SigmaHQ/sigma) | 威胁检测工程与规则库 | `GitHub Repo` | 必看核心 | ⭐ 11.9k<br><sub>2026-12-29</sub> | 被誉为“日志界的 YARA”，是全球安全行业通用的厂商中立型 SIEM 威胁检测签名标准与最大开源规则库，使企业能够零成本复用顶级安全研究员沉淀的攻击行为检测逻辑。<br><sub>💡 收录超过 3000 条经社区实战检验的日志威胁检测规则，全面覆盖 Windows Sysmon、Linux Auditd、云平台审计与网络日志，完整标注 MITRE ATT&CK 战术与技…</sub> | `配合官方 `pySigma` 工具链或 `sigma-cli`，将 YAML 格式的 Sigma 规则自动编译转换为 OpenSearch…` |
| 5 | [**Suricata**](https://github.com/OISF/suricata) | SIEM / XDR 与网络检测 | `Security Tool` | 必看核心 | ⭐ 7.10k<br><sub>2026-12-21</sub> | 由 OISF 维护的高性能开源网络入侵检测、入侵防御与网络安全监控（IDS/IPS/NSM）引擎，通过深度包检测（DPI）与特征签名实时捕获恶意网络载荷与 C2 通信。<br><sub>💡 原生多线程与硬件加速架构支持万兆级流量实时线速检测；同时具备 NIDS 告警、内联 IPS 阻断、TLS/HTTP/DNS 应用层协议自动解析与文件提取功能，输出标准 EVE JSON 日…</sub> | `通过包管理器或源码部署在边界网关镜像端口（SPAN/TAP），配合 `suricata-update` 自动拉取 Emerging Thr…` |
| 6 | [**MISP (Malware Information Sharing Platform)**](https://github.com/MISP/MISP) | 威胁情报与 SOAR 编排 | `Platform` | 必看核心 | ⭐ 6.83k<br><sub>2026-12-29</sub> | 由卢森堡计算机事件响应中心（CIRCL）主导的全球开源威胁情报共享、存储与关联标准平台，打通外部公开恶意 IOC 情报源与企业内部安全检测设备之间的自动化防御桥梁。<br><sub>💡 内置极度丰富的威胁指标数据模型（Objects/Galaxies/Taxonomies），支持跨组织联邦式情报同步、自动关联碰撞，以及一键导出为 Suricata、Zeek、YARA、Si…</sub> | `通过官方 `misp-docker` 容器镜像快速部署，订阅 CIRCL OSINT、abuse.ch 等免费高质量公开威胁情报源并联动…` |
| 7 | [**Velociraptor**](https://github.com/Velocidex/velociraptor) | DFIR 应急响应与取证 | `Platform` | 必看核心 | ⭐ 4.66k<br><sub>2026-12-29</sub> | 全球数字取证与应急响应（DFIR）领域的王牌开源终端可见性与远程狩猎平台，赋予蓝队在数分钟内跨全网主机批量提取取证证据、实时追踪入侵根因及远程隔离失陷终端的能力。<br><sub>💡 独创强大的 VQL (Velociraptor Query Language) 查询语言与数百个开箱即用的社区取证 Artifact（涵盖内存进程、注册表持久化、MFT 文件表、浏览器历史…</sub> | `同一个二进制文件即可快速启动服务端与跨平台终端客户端（Windows/Linux/macOS），也可在突发事件中打包生成免安装的离线应急采…` |
| 8 | [**Coraza WAF**](https://github.com/corazawaf/coraza) | 开源 WAF 与应用防护 | `Framework` | 必看核心 | ⭐ 4.16k<br><sub>2026-12-29</sub> | OWASP 基金会旗下的企业级开源云原生 WAF 引擎，作为传统 ModSecurity 的现代化高性能替代方案，专为微服务 API 网关、Service Mesh 与云原生边缘代理设计。<br><sub>💡 采用纯 Go 语言编写的高并发内存安全架构，100% 兼容传统 ModSecurity SecLang 规则语法与 OWASP CRS v4；提供 Caddy、Envoy (Wasm)、T…</sub> | `作为 Go 库直接嵌入自研网关，或通过 coraza-caddy / coraza-proxy-wasm 插件加载至云原生反向代理中执行规…` |
| 9 | [**OpenCanary**](https://github.com/thinkst/opencanary) | 欺骗防御与开源蜜罐 | `Security Tool` | 必看核心 | ⭐ 3.28k<br><sub>2026-12-22</sub> | 知名欺骗防御厂商 Thinkst 开源的轻量级模块化内网蜜罐守护进程（数字金丝雀绊线），专为中小企业以极低成本第一时间发现内网失陷后的端口探测、凭据枚举与横向移动而设计。<br><sub>💡 资源占用极低且配置简单，支持模拟 SMB/Windows 文件共享、HTTP 登录页、SSH、MySQL、MSSQL、FTP、RDP、Redis 等十余种常见内网协议；正常业务绝不会访问该…</sub> | `通过 `pip install opencanary` 或 Docker 部署在内网核心服务器网段，将 Syslog 或 Webhook…` |
| 10 | [**OpenCTI**](https://github.com/OpenCTI-Platform/opencti) | 威胁情报与 SOAR 编排 | `Platform` | 强烈推荐 | ⭐ 10.7k<br><sub>2026-12-29</sub> | 现代企业级开源网络威胁情报知识图谱平台（TIP），突破传统平面化 IOC 列表局限，帮助安全团队从战术指标上升至攻击者技战术（TTPs）与威胁溯源视角。<br><sub>💡 原生基于 STIX 2.1 标准与知识图谱构建，直观展现“攻击组织—战役—恶意软件—漏洞—MITRE ATT&CK 技术—底层 IOC”全貌；提供超过 100 个开箱即用的外部情报源与安全…</sub> | `通过 Docker Compose 或 Helm 部署核心平台与各类 Python Connectors，通过 GraphQL API 与…` |
| 11 | [**T-Pot (Multi-Honeypot Platform)**](https://github.com/telekom-security/tpotce) | 欺骗防御与开源蜜罐 | `Platform` | 强烈推荐 | ⭐ 9.92k<br><sub>2026-12-26</sub> | 德国电信安全团队维护的旗舰级一体化多蜜罐与攻击诱捕平台，帮助企业与安全研究人员大规模捕获自动化僵尸网络、0day/Nday 漏洞利用载荷及攻击者真实 TTPs 数据。<br><sub>💡 通过 Docker 容器编排一键集成超过 20 种开源蜜罐（涵盖 Cowrie、Dionaea、Conpot 工控、Elasticpot、Wordpot 等），自带基于 Kibana 的实…</sub> | `在独立隔离的公网 VPS 或 DMZ 主机上运行官方安装脚本，按需选择标准全量蜜罐集群或分布式 Sensor 节点模式。` |
| 12 | [**Zeek**](https://github.com/zeek/zeek) | SIEM / XDR 与网络检测 | `Framework` | 强烈推荐 | ⭐ 8.41k<br><sub>2026-12-28</sub> | 原名 Bro 的开源网络流量分析与安全监控框架，能够将复杂的原始网络数据流实时转化为高保真、易检索的应用层事务元数据日志，是蓝队网络威胁狩猎的黄金数据源。<br><sub>💡 不同于基于签名的传统 IDS，Zeek 专注于无偏见的协议解析与结构化事务记录（如 conn.log、dns.log、http.log、ssl.log），并提供图灵完备的领域脚本语言用于高…</sub> | `监听核心交换机镜像流量生成 JSON 格式连接与协议日志，接入 SIEM 数据湖用于长周期 C2 心跳排查与横向移动溯源。` |
| 13 | [**Security Onion**](https://github.com/Security-Onion-Solutions/securityonion) | SIEM / XDR 与网络检测 | `Platform` | 强烈推荐 | ⭐ 5.10k<br><sub>2026-12-28</sub> | 面向威胁狩猎、企业网络安全监控（NSM）与日志管理的一体化免费开放平台，将网络流量特征告警、协议元数据与主机终端遥测统一汇聚至集中式分析工作台。<br><sub>💡 开箱即用集成 Suricata、Zeek、Stenographer 全流量包捕获（Full PCAP）、Elastic/OpenSearch 日志检索与图形化狩猎控制台（SOC），省去复杂…</sub> | `通过官方 ISO 镜像或在受支持企业级 Linux 上运行安装程序，按单机评估模式或分布式 Sensor-Manager 架构部署。` |
| 14 | [**TheHive**](https://github.com/TheHive-Project/TheHive) | 威胁情报与 SOAR 编排 | `Platform` | 强烈推荐 | ⭐ 3.95k<br><sub>2025-07-25</sub> | 在企业 SOC 与行业 CSIRT 中拥有深厚积淀的安全事件响应平台（SIRP），将零散的 SIEM 告警转化为标准化、可追踪、可自动富化的协同调查工单与响应闭环。<br><sub>💡 与同生态的 Cortex 自动化分析响应引擎及 MISP 威胁情报平台深度耦合，支持告警队列分诊、标准化应急响应任务模板（Case Templates）、可观测指标一键信誉查询与多租户团队…</sub> | `支持 Docker、DEB/RPM 包部署，通常与 Cortex 及 Elasticsearch/Cassandra 存储后端组合构建完整…` |
| 15 | [**Hayabusa**](https://github.com/Yamato-Security/hayabusa) | DFIR 应急响应与取证 | `Security Tool` | 强烈推荐 | ⭐ 3.60k<br><sub>2026-12-29</sub> | 基于 Rust 构建的超高速 Windows 事件日志取证时间线生成器与 Sigma 威胁狩猎利器，极大压缩了应急响应人员在域控与终端海量安全日志中定位攻击链关键节点的时间。<br><sub>💡 使用 Rust 编写的多线程架构可在数秒至数分钟内扫描数 GB 的 Windows `.evtx` 日志，内置数千条高度优化的 Sigma 检测规则，支持直接导出适配 Timesketch…</sub> | `单可执行文件免安装运行 `hayabusa csv-timeline -d <evtx目录>`，或通过 Velociraptor 内置 A…` |
| 16 | [**OWASP Core Rule Set (CRS)**](https://github.com/coreruleset/coreruleset) | 开源 WAF 与应用防护 | `GitHub Repo` | 强烈推荐 | ⭐ 3.43k<br><sub>2026-12-29</sub> | 全球部署最广泛的开源通用 Web 攻击检测规则集，为 Coraza 与 ModSecurity 等 WAF 引擎提供针对 SQLi、XSS、LFI/RFI、WebShell 与扫描器特征的标准化防护签名。<br><sub>💡 内置分等级的偏执模式（Paranoia Levels 1-4）与异常评分机制（Anomaly Scoring），大幅降低单一规则误报，覆盖 OWASP Top 10 全部主流 Web 漏洞…</sub> | `克隆或下载最新发布版规则包，挂载至 Coraza、ModSecurity 或 CrowdSec AppSec 引擎配置文件中启用。` |
| 17 | [**DFIR-IRIS**](https://github.com/dfir-iris/iris-web) | DFIR 应急响应与取证 | `Platform` | 强烈推荐 | ⭐ 1.69k<br><sub>2026-12-24</sub> | 纯粹开源且高度现代化的数字取证与应急响应协同案件管理平台（Case Management Platform），帮助蓝队规范化追踪入侵调查全生命周期并一键生成结构化应急报告。<br><sub>💡 原生围绕 DFIR 实战流程设计：支持多分析师协同录入失陷资产、IOC 跨案件自动碰撞关联、可视化攻击事件时间线绘制、证据哈希存证管理以及通过模块化插件对接 MISP、VirusTotal…</sub> | `使用官方 `docker compose` 编排文件一键启动 Web 服务、数据库与异步任务工作节点，支持 REST API 与自动化脚本…` |
| 18 | [**YARA-X**](https://github.com/VirusTotal/yara-x) | 威胁检测工程与规则库 | `Security Tool` | 前沿追踪 | ⭐ 1.45k<br><sub>2026-12-28</sub> | VirusTotal 官方使用 Rust 全面重写的下一代恶意软件特征匹配与威胁狩猎引擎（经典 YARA 的现代化继任者），用于对磁盘文件、内存转储及恶意载荷进行高精度静态与结构化识别。<br><sub>💡 相比传统 C 语言版 YARA，采用纯 Rust 构建大幅提升了处理畸形二进制样本时的内存安全性，优化正则表达式与字节码扫描性能，并提供更友好的规则语法报错诊断及 Python/Go/Ru…</sub> | `安装 `yr` 命令行工具或通过 SDK 集成至文件上传网关、Velociraptor 终端狩猎脚本及恶意软件沙箱流水线中执行高速扫描。` |
| 19 | [**Awesome Incident Response**](https://github.com/meirwah/awesome-incident-response) | DFIR 应急响应与取证 | `Awesome List` | 进阶扩展 | ⭐ 9.72k<br><sub>2026-11-26</sub> | GitHub 上最具权威性与影响力的数字取证与安全事件应急响应（DFIR）开源工具、实战剧本与技术指南精选索引清单，是蓝队构建应急武器库的全景参考地图。<br><sub>💡 按应急响应全流程（内存取证、磁盘镜像采集、时间线分析、日志分析、沙箱逆向、全流量取证、案件管理平台与实战 Playbooks）系统分类索引数百款蓝队工具。</sub> | `作为企业安全团队建设应急响应工具箱（Jump Kit）与制定 IR 标准作业程序（SOP）的权威查阅索引。` |
| 20 | [**Cowrie**](https://github.com/cowrie/cowrie) | 欺骗防御与开源蜜罐 | `Security Tool` | 进阶扩展 | ⭐ 7.00k<br><sub>2026-12-28</sub> | 最经典、生态最成熟的开源中高交互式 SSH 与 Telnet 蜜罐，专门用于记录针对远程管理端口的字典暴力破解凭据、攻击者交互命令序列以及后续恶意软件投递行为。<br><sub>💡 提供拟真的 Linux 文件系统与伪造 Shell 命令交互环境，能够完整录制攻击者登录后的终端会话回放（ttylog），并自动拦截保存攻击者通过 wget/curl/SFTP 下载投递的…</sub> | `使用 Docker 容器或 Python 虚拟环境启动，将宿主机的 22/23 诱饵端口流量转发至 Cowrie 监听端口并输出 JSON…` |
| 21 | [**Shuffle SOAR**](https://github.com/Shuffle/Shuffle) | 威胁情报与 SOAR 编排 | `Platform` | 进阶扩展 | ⭐ 2.54k<br><sub>2026-12-09</sub> | 专为蓝队与 SOC 工程师打造的开源安全编排、自动化与响应（SOAR）平台，充当开源 SIEM、威胁情报库、防火墙与案件管理系统之间的“自动化胶水”，大幅削减人工重复研判工时。<br><sub>💡 提供直观的拖拽式低代码工作流编排画布，原生支持 OpenAPI 自动生成应用连接器，拥有与 Wazuh、TheHive、DFIR-IRIS、MISP、OpenCTI、VirusTotal…</sub> | `通过 `docker compose` 本地私有化部署后端与 Orborus 执行引擎，配置 Webhook 接收 Wazuh 告警并自动…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] MCP 赋能的自治型 SOC 智能体（Agentic SOC）：基于 Model Context Protocol (MCP) 将 Wazuh、Velociraptor、OpenCTI 与大语言模型连接，实现自然语言驱动的 VQL 取证查询生成、一阶告警自动研判与误报降噪。
- [ ] eBPF 零侵入全栈运行时观测与阻断：以 Falco 等基于 Linux eBPF 的内核级安全探针替代传统高开销内核模块，在云原生容器与微服务架构下实现系统调用、网络套接字与进程血缘的实时感知。
- [ ] Rust 重构高性能蓝队基础设施浪潮：继 VirusTotal 推出 YARA-X、Yamato Security 推出 Hayabusa 之后，日志解析、规则匹配与取证引擎加速向 Rust 迁移，消除解析器内存安全隐患并带来十倍级吞吐提升。
- [ ] 语义分析引擎与本地 AI 结合的下一代开源 WAF：从传统正则表达式特征匹配全面转向 AST 语法树语义分析（如 SafeLine）与 API 行为基线建模，有效对抗多态编码绕过与自动化业务逻辑滥用。
- [ ] Detection-as-Code（检测即代码）持续验证流水线：依托 Sigma、pySigma 与自动化攻击模拟，在 Git CI/CD 流水线中实现威胁检测规则的语法校验、跨 SIEM 引擎自动编译发布与检出率回归测试。
- [ ] 大模型驱动的自适应高交互欺骗蜜罐（Adaptive AI Honeypots）：利用轻量级推理模型动态生成逼真的 Shell 交互输出、诱饵凭据与虚假内部业务接口，大幅延长攻击者驻留时间以捕获完整 TTPs 链条。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
