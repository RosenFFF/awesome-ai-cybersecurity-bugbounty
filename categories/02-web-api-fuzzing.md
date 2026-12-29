# 02. Web 与 API 安全扫描、模板化检测与授权 Fuzzing

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/#cat=web-api-fuzzing) · [📥 待补充留空区](../BACKLOG.md)

> 系统梳理现代 Web 与 REST/GraphQL API 授权安全评估核心开源栈，涵盖 YAML 模板化漏洞扫描、可编程拦截代理、高性能路径与隐藏参数枚举、OpenAPI 契约驱动有状态属性 Fuzzing 及 GraphQL 专项攻防工具链。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **246,355** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 现代 Web 与 API 安全评估范式演进

随着微服务、SPA 及 REST/GraphQL 接口成为业务核心载体，攻击面已从传统网页转向结构化 API 交互层。针对传统扫描器难以解析前端路由与多步状态依赖的痛点，现代开源体系演进出五大协同支柱：

1. **模板化检测与无头侦察**：以 Nuclei 与 Katana 为核心，借 YAML 声明式规则实现“检测即代码”，配合 nuclei-templates 快速核查高危 CVE、错误配置与暴露面。
2. **可编程代理与综合 DAST**：OWASP ZAP 提供主动/被动扫描与 CI/CD 门禁基座；mitmproxy 支持 Python 脚本实时编排流量；Caido 凭 Rust 轻量架构革新人工交互审计体验。
3. **上下文感知的路径与参数 Fuzzing**：ffuf 与 feroxbuster 高并发枚举目录；Kiterunner 基于接口语义发现隐藏路由；Arjun、x8 结合 SecLists 挖掘未公开参数，辅助识别越权（BOLA）与批量赋值隐患。
4. **契约驱动的有状态属性测试**：Schemathesis、RESTler 与 CATS 解析 OpenAPI/GraphQL 规范，自动推导资源依赖链并注入边界载荷，左移捕获 5xx 异常与契约偏离；Akto 则拓展至影子 API 与 AI/MCP 接口检测。
5. **GraphQL 专项攻防闭环**：由 Graphw00f 指纹识别、GraphQL-Cop 审计、InQL 与 Clairvoyance 模式重构，协同 GraphQL Armor 深度与成本限流，构筑完整防线。

**合规准则**：主动扫描与 Fuzzing 须严格限定于合法授权范围与隔离测试环境，启用速率限制与账号隔离，确保业务连续与数据安全。

## ⚡ 实操落地路线

1. 授权界定与安全基线配置：核验书面授权范围（Scope）与目标白名单，优先选用隔离预发布（Staging）环境准备多角色测试账号，统一配置请求标识头与 QPS 速率上限。
2. 现代无头爬虫与隐蔽接口测绘：运行 Katana 解析 SPA 动态前端路由，结合 ffuf、feroxbuster、Kiterunner 与 SecLists 字典发掘未文档化 API 路径，再用 Arjun 或 x8 识别隐藏参数。
3. 模板化已知漏洞与配置基线核查：将测绘端点导入 Nuclei（加载最新 nuclei-templates）及 OWASP ZAP 被动/主动扫描管线，快速排查高危 CVE、CORS 缺陷与敏感资产暴露。
4. 契约驱动属性 Fuzzing 与 GraphQL 专项评估：向 Schemathesis、RESTler 或 CATS 输入 OpenAPI 契约执行多步有状态边界测试；对 GraphQL 端点串联 Graphw00f、GraphQL-Cop、InQL（或 Clairvoyance）验证批处理、嵌套 DoS 与字段暴露风险。
5. 代理人工越权复核与 DevSecOps 左移沉淀：利用 Caido、OWASP ZAP 或 mitmproxy 实施跨租户 BOLA/BFLA 业务逻辑验证，对照 OWASP API Top 10 输出加固方案（如引入 GraphQL Armor），并将自定义模板与契约测试固化至 CI/CD 门禁。

## 🗺️ 领域生态图谱

```mermaid
flowchart TD
    A["1. 授权边界确认与环境限流配置"] --> B["2. 攻击面测绘与隐蔽资产发现"]
    B --> B1["SPA 无头爬虫: Katana"]
    B --> B2["目录与语义路由枚举: ffuf / feroxbuster / Kiterunner"]
    B --> B3["隐藏参数探测: Arjun / x8 + SecLists"]
    B1 --> C["3. 协议分流与结构化契约解析"]
    B2 --> C
    B3 --> C
    C --> D1["模板化 CVE 与配置扫描: Nuclei + nuclei-templates"]
    C --> D2["REST / OpenAPI 有状态属性 Fuzzing: Schemathesis / RESTler / CATS"]
    C --> D3["GraphQL 专项评估: Graphw00f / GraphQL-Cop / InQL / Clairvoyance"]
    D1 --> E["4. 交互式代理深度验证与越权复核: OWASP ZAP / Caido / mitmproxy"]
    D2 --> E
    D3 --> E
    E --> F["5. 纵深加固与 CI/CD 左移回归: GraphQL Armor / Akto / OWASP API Top 10"]
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**SecLists**](https://github.com/danielmiessler/SecLists) | 权威测试基准与 Fuzzing 字典库 | `Data/API` | 必看核心 | ⭐ 75.6k<br><sub>2026-12-29</sub> | 网络安全评估领域最具影响力的开源多维度测试字典集合，为现代 Web 目录探测、REST/GraphQL 隐藏路由识别、参数挖掘及边界输入模糊测试提供高质量语料基座。<br><sub>💡 系统归档 Web 路径与 API 端点枚举词表（Discovery/Web-Content/api）、常见隐藏参数名、GraphQL 专用词表及各类边界测试载荷（Fuzzing），与 ff…</sub> | `git clone --depth 1 https://github.com/danielmiessler/SecLists.git &&…` |
| 2 | [**mitmproxy**](https://github.com/mitmproxy/mitmproxy) | 交互式拦截代理与综合 DAST | `Security Tool` | 必看核心 | ⭐ 48.2k<br><sub>2026-12-28</sub> | 基于 Python 的免费开源交互式 TLS/HTTPS 拦截代理，凭借极高的可编程性成为定制化 API 流量审计、移动端接口抓包分析以及自动化安全测试脚本开发的首选基础设施。<br><sub>💡 提供终端 TUI（mitmproxy）、Web 界面（mitmweb）与命令行流转储（mitmdump）三种形态；强大的 Python Addon 事件钩子可实时动态改写、重放与模糊测试加…</sub> | `pipx install mitmproxy && mitmdump -s custom_audit_addon.py -p 8080` |
| 3 | [**Nuclei**](https://github.com/projectdiscovery/nuclei) | 模板化漏洞扫描与现代侦察 | `Security Tool` | 必看核心 | ⭐ 34.1k<br><sub>2026-12-28</sub> | 基于 Go 构建的高性能可定制化漏洞扫描引擎，通过 YAML 模板实现“检测即代码（Detection-as-Code）”，广泛用于授权资产的 CVE 验证、错误配置核查与 CI/CD 持续安全回归。<br><sub>💡 基于 YAML DSL 的声明式漏洞检测引擎；支持 HTTP/DNS/TCP/SSL/WebSocket/Headless 等多协议；内置请求聚类去重与速率控制，追求极低误报率。</sub> | `go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest…` |
| 4 | [**ffuf (Fuzz Faster U Fool)**](https://github.com/ffuf/ffuf) | 路径、路由与隐藏参数 Fuzzing | `Security Tool` | 必看核心 | ⭐ 17.3k<br><sub>2026-09-26</sub> | 使用 Go 编写的业界标杆级高速 Web 模糊测试工具，兼具极简命令行设计与灵活的多维度响应过滤能力，是目录发现、虚拟主机枚举与接口参数 Fuzzing 的主力利器。<br><sub>💡 支持 URL 路径、虚拟主机（VHost）、HTTP Header 及 POST/JSON 请求体任意位置的多关键字（FUZZ）替换；内置自动校准过滤（-ac）、递归扫描与细粒度响应大小/…</sub> | `go install github.com/ffuf/ffuf/v2@latest && ffuf -u https://example.…` |
| 5 | [**OWASP ZAP (Zed Attack Proxy)**](https://github.com/zaproxy/zaproxy) | 交互式拦截代理与综合 DAST | `Platform` | 必看核心 | ⭐ 16.6k<br><sub>2026-12-29</sub> | 全球应用最广泛的开源 Web 与 API 动态应用安全测试（DAST）综合平台，既适合安全工程师开展深度人工代理审计，也可通过 Docker 与 GitHub Actions 无缝嵌入自动化门禁。<br><sub>💡 集交互式拦截代理、传统/AJAX 爬虫、被动/主动扫描器与 Fuzzer 于一体；拥有丰富的插件市场（含 OpenAPI、GraphQL 与 MCP 扩展）及 Automation Fra…</sub> | `docker run --rm -t zaproxy/zap-stable zap-api-scan.py -t https://exam…` |
| 6 | [**Nuclei Templates**](https://github.com/projectdiscovery/nuclei-templates) | 模板化漏洞扫描与现代侦察 | `GitHub Repo` | 必看核心 | ⭐ 13.6k<br><sub>2026-12-29</sub> | 驱动 Nuclei 扫描引擎的官方开源社区检测规则库，汇集海量经过校验的 CVE 概念验证、API 错误配置与暴露面识别 YAML 模板，是现代模板化威胁响应的核心知识底座。<br><sub>💡 全球安全社区协同维护的数千条实战检测模板；高频同步最新高危 CVE 与 CISA/VulnCheck KEV 目录；覆盖敏感面板暴露、默认凭据、云配置缺陷与新兴服务暴露检测。</sub> | `nuclei -update-templates && nuclei -l targets.txt -t http/cves/ -rl 50` |
| 7 | [**Schemathesis**](https://github.com/schemathesis/schemathesis) | 契约驱动与有状态 API Fuzzing | `Framework` | 必看核心 | ⭐ 3.95k<br><sub>2026-12-29</sub> | 面向 OpenAPI 与 GraphQL 应用的现代属性级 API 模糊测试框架，自动验证服务端崩溃（5xx）、响应契约一致性与边界输入鲁棒性，是研发与安全团队开展 API 左移测试的黄金标准。<br><sub>💡 底层基于 Hypothesis 属性测试（Property-Based Testing）引擎自动生成高质量合法与畸形边界输入；原生支持 OpenAPI 3.x 与 GraphQL、基于 O…</sub> | `pipx install schemathesis && schemathesis run https://example.com/ope…` |
| 8 | [**OWASP API Security Project (API Top 10)**](https://github.com/OWASP/API-Security) | 权威测试基准与 Fuzzing 字典库 | `Guide` | 必看核心 | ⭐ 2.44k<br><sub>2026-09-22</sub> | OWASP 官方 API 安全风险基准项目，定义了全球企业 API 安全架构设计、白帽渗透测试报告评级以及合规审计的统一行业分类语言。<br><sub>💡 系统定义 BOLA（对象级授权破坏）、认证失效、BOPLA（对象属性级授权破坏）、资源无限制消耗、BFLA、SSRF 与资产管理不当十大核心 API 风险模型及防御清单。</sub> | `查阅 https://owasp.org/www-project-api-security/ 并在安全测试与威胁建模中将测试用例逐项映射至…` |
| 9 | [**InQL**](https://github.com/doyensec/inql) | GraphQL 专项安全评估与加固 | `Security Tool` | 必看核心 | ⭐ 1.83k<br><sub>2026-12-28</sub> | 由安全研究机构 Doyensec 打造的旗舰级开源 GraphQL 安全审计工具，大幅降低复杂 GraphQL 模式逆向理解、查询构造及字段级越权人工测试的门槛。<br><sub>💡 自动提取并结构化解析 GraphQL Introspection 模式，一键生成完整 Queries/Mutations/Subscriptions 测试载荷模板；内置关注点（POI）扫描…</sub> | `在客户端扩展市场或通过 GitHub Releases 加载 InQL 扩展，输入目标 GraphQL 端点或本地 Schema JSON…` |
| 10 | [**feroxbuster**](https://github.com/epi052/feroxbuster) | 路径、路由与隐藏参数 Fuzzing | `Security Tool` | 强烈推荐 | ⭐ 8.25k<br><sub>2026-12-25</sub> | 基于 Rust 开发的高性能递归内容发现工具，专注解决大规模 Web 目录与静态/动态资源枚举中的稳定性、限流控制与状态恢复痛点。<br><sub>💡 基于 Rust 异步 tokio 与 reqwest 构建的极速并发能力；原生支持智能深度递归、运行时动态调整速率限制、自动提取页面链接以及扫描状态断点续传（--resume-from）。</sub> | `cargo install feroxbuster && feroxbuster -u https://example.com -w co…` |
| 11 | [**Arjun**](https://github.com/s0md3v/Arjun) | 路径、路由与隐藏参数 Fuzzing | `Security Tool` | 强烈推荐 | ⭐ 6.49k<br><sub>2025-02-20</sub> | 轻量高效的 HTTP 隐藏参数发现套件，能够快速识别后端代码实际接收但未在前端表单或公开文档暴露的参数，常用于授权审计中排查越权（IDOR）、SSRF 与批量赋值风险。<br><sub>💡 通过二分分块请求与响应基线比对算法，仅需数十次 HTTP 请求即可在数万词条字典中定位有效隐藏参数；全面支持 GET、POST-urlencoded、POST-JSON 与 XML 格式。</sub> | `pipx install arjun && arjun -u https://example.com/api/profile -m JSO…` |
| 12 | [**Kiterunner**](https://github.com/assetnote/kiterunner) | 路径、路由与隐藏参数 Fuzzing | `Security Tool` | 强烈推荐 | ⭐ 3.33k<br><sub>2026-07-10</sub> | 由 Assetnote 研发的上下文感知型 API 端点发现与侦察工具，专门针对现代微服务与 RESTful 框架的路由分发特征设计，能高效发掘传统目录扫描遗漏的未文档化 API 路径。<br><sub>💡 突破传统仅检测 GET 路径的状态码模式，内置基于 Swagger/OpenAPI 大数据提炼的路由规范字典，自动匹配 HTTP 方法、请求头与 JSON 参数结构以识别现代 REST 框…</sub> | `kr scan https://example.com -w routes-large.kite -x 10 -j 50 --fail-s…` |
| 13 | [**RESTler**](https://github.com/microsoft/restler-fuzzer) | 契约驱动与有状态 API Fuzzing | `Security Tool` | 强烈推荐 | ⭐ 2.99k<br><sub>2026-06-10</sub> | 由微软研究院开源的首款有状态云原生 REST API 模糊测试引擎，专注于通过自动编排深层多步请求序列来挖掘仅在复杂业务状态流转下才会触发的深层可靠性与安全漏洞。<br><sub>💡 自动分析 OpenAPI 规范中的生产者-消费者（Producer-Consumer）资源依赖关系，动态提取前序创建接口返回的资源 ID 注入后续操作序列，内置越权、资源泄漏与命名空间安全…</sub> | `restler compile --api_spec openapi.json && restler test --grammar_fil…` |
| 14 | [**Caido**](https://github.com/caido/caido) | 交互式拦截代理与综合 DAST | `Platform` | 强烈推荐 | ⭐ 2.80k<br><sub>2026-12-14</sub> | 采用 Rust 与 TypeScript 打造的现代化轻量级 Web 安全审计代理工具包（提供免费版与开源社区插件/问题追踪仓库），以极速响应、低资源消耗与流畅 UX 广受白帽研究员青睐。<br><sub>💡 采用 Rust 后端与 TypeScript 前端分离架构，内存占用远低于传统 JVM 代理；内置 HTTPQL 高级流量检索语言、Automate 并发 Fuzzing 模块与 Work…</sub> | `通过 https://caido.io 下载跨平台客户端或运行容器镜像启动本地 Web UI 代理审计工作台` |
| 15 | [**CATS (Endava)**](https://github.com/Endava/cats) | 契约驱动与有状态 API Fuzzing | `Security Tool` | 强烈推荐 | ⭐ 1.38k<br><sub>2026-12-28</sub> | 由 Endava 开源的零配置 REST API 负向测试与契约模糊测试工具，能够基于 OpenAPI 规范自动生成海量异常边界用例与 OWASP API 安全基线检查，极易作为 CI/CD 质量门禁运行。<br><sub>💡 内置超过 100+ 专项 Fuzzer（覆盖边界数值、Unicode 控制字符、多余/缺失字段、认证绕过与批量赋值检查）；零代码开箱即用，自动生成可视化 HTML 执行报告。</sub> | `cats --contract=openapi.yml --server=http://localhost:8080/api --maxR…` |
| 16 | [**GraphQL-Cop**](https://github.com/dolevf/graphql-cop) | GraphQL 专项安全评估与加固 | `Security Tool` | 强烈推荐 | ⭐ 706<br><sub>2025-11-20</sub> | 轻量级 Python GraphQL 安全配置审计实用程序，专为快速基线评估与 CI/CD 集成设计，可在数秒内识别目标 GraphQL 服务端的高频安全配置疏漏。<br><sub>💡 无侵入快速检测生产环境内省开启、字段拼写建议泄露（Field Suggestions）、别名重载与批量查询（Batching）DoS、GET 型 CSRF 以及调试追踪信息暴露等常见配置缺…</sub> | `python3 graphql-cop.py -t https://example.com/graphql -o json` |
| 17 | [**Akto**](https://github.com/akto-api-security/akto) | 契约驱动与有状态 API Fuzzing | `Platform` | 前沿追踪 | ⭐ 1.57k<br><sub>2026-12-29</sub> | 开源 API 与 AI/MCP 安全态势管理及自动化测试平台，打通从运行时 API 资产持续发现、敏感数据识别到基于 YAML 测试模板的业务逻辑漏洞自动化验证全链路。<br><sub>💡 结合流量连接器实现自动化 API 资产清点、影子接口（Shadow API）与 PII 敏感数据暴露识别；提供覆盖 OWASP API Top 10（如 BOLA/BFLA）及新兴 Gen…</sub> | `docker compose -f docker-compose-local.yml up -d 启动本地 API 安全态势与测试控制台` |
| 18 | [**x8**](https://github.com/Sh1Yo/x8) | 路径、路由与隐藏参数 Fuzzing | `Security Tool` | 进阶扩展 | ⭐ 2.10k<br><sub>2024-09-08</sub> | 基于 Rust 编写的高性能隐藏参数挖掘工具，擅长在复杂动态页面与嵌套 JSON 请求体中通过精细化响应差异检测定位未公开的控制参数。<br><sub>💡 使用 Rust 实现极高吞吐与低内存占用；支持自定义参数注入模板、Header 参数爆破以及高精度的页面动态反射与微小响应差异比对机制。</sub> | `cargo install x8 && x8 -u "https://example.com/api/items" -X POST --a…` |
| 19 | [**Clairvoyance**](https://github.com/nikitastupin/clairvoyance) | GraphQL 专项安全评估与加固 | `Security Tool` | 进阶扩展 | ⭐ 1.57k<br><sub>2025-12-05</sub> | 用于在禁用内省机制下重构 GraphQL API 模式的专业评估工具，能够验证“仅关闭内省但未关闭字段提示”的防御盲区，导出的标准 Schema 可直接对接 InQL 或 GraphQL Voyager 分析。<br><sub>💡 针对已关闭 Introspection 的生产级 GraphQL 接口，利用服务端返回的字段拼写提示（"Did you mean..."）结合专业词表自动化递归推导类型、字段与参数图谱，输…</sub> | `pipx install clairvoyance && clairvoyance https://example.com/graphql…` |
| 20 | [**Graphw00f**](https://github.com/dolevf/graphw00f) | GraphQL 专项安全评估与加固 | `Security Tool` | 进阶扩展 | ⭐ 932<br><sub>2026-05-16</sub> | 受 wafw00f 启发构建的 GraphQL 服务端引擎指纹识别工具，帮助授权审计人员快速判明底层技术栈实现，从而制定针对特定框架默认行为的精准评估策略。<br><sub>💡 通过发送特定探测查询分析不同引擎独有的错误响应签名，支持精准识别 Apollo、Hasura、Graphene、Sangria、graphql-go、Hot Chocolate 等 20…</sub> | `python3 main.py -d -f -t https://example.com/graphql` |
| 21 | [**GraphQL Armor**](https://github.com/Escape-Technologies/graphql-armor) | GraphQL 专项安全评估与加固 | `Framework` | 进阶扩展 | ⭐ 594<br><sub>2026-12-29</sub> | 由 Escape Technologies 开源的高可定制化 GraphQL 服务端安全加固中间件，是修复 GraphQL-Cop 与 Clairvoyance 所检出资源耗尽（DoS）及模式信息泄露风险的标准防御组件。<br><sub>💡 为 Apollo Server、GraphQL Yoga 与 Envelop 提供开箱即用的安全防护插件层，一行配置即可启用查询深度限制（Max Depth）、复杂度成本计算、别名与指令数…</sub> | `npm install @escape.tech/graphql-armor 并在 Apollo/Yoga 服务端挂载中间件启用深度与复杂…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] AI Agent 与 MCP 接口动态安全评估：面向 Model Context Protocol (MCP) 与 LLM 工具端点的自动化 DAST（如 OWASP ZAP MCP 扫描流水线与 Akto AI/MCP 检测）正快速普及。
- [ ] LLM 语义增强的有状态越权（BOLA/BFLA）Fuzzing：将大模型业务字段语义推理与 Schemathesis、RESTler 状态机结合，突破传统模糊测试难以自动发现跨租户逻辑越权的瓶颈。
- [ ] 基于 eBPF 与旁路流量镜像的影子 API 持续发现：在云原生网关与服务网格侧无侵入重建未文档化的 Shadow API 契约，并自动联动增量契约 Fuzzing。
- [ ] Rust 高性能安全底座普及化：以 Caido、feroxbuster、x8 为代表的低内存开销、高并发 Rust 工具链持续重塑交互式代理与大规模内容发现生态。
- [ ] Detection-as-Code 与负向契约测试极速左移：自定义 Nuclei 业务规则与 CATS/Schemathesis 负向测试深度嵌入 Pull Request 门禁，在合并前阻断接口契约退化。
- [ ] GraphQL 联邦子图（Federation）与多协议混合 Fuzzing：针对 GraphQL 联邦网关路由信任边界、WebSocket 订阅流及 gRPC-Web 接口的跨协议模糊测试能力持续演进。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
