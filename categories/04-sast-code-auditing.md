# 04. 静态代码安全审计 (SAST)、污点分析与漏洞规则库

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/#cat=sast-code-auditing) · [📥 待补充留空区](../BACKLOG.md)

> 全面覆盖源代码与字节码静态安全审计（SAST）核心技术栈，涵盖多语言快速语法扫描引擎（Semgrep/Opengrep）、工业级跨过程污点分析与代码属性图框架（CodeQL/Joern/Pysa/YASA）、主流语言原生审计工具（Bandit/gosec/Brakeman/Cppcheck）、高信噪比漏洞规则集以及面向 AI 编程智能体的 MCP 实时安全护栏。

**本专题统计**：收录 **22** 条精选资源 ｜ GitHub 累计 **135,555** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 技术演进与架构分层

现代静态应用安全测试（SAST）已从早期的正则匹配与词法扫描，演进为**语法模式匹配、跨过程数据流/污点分析（Taint Analysis）与代码属性图（CPG）查询**三足鼎立的技术体系：

1. **轻量级语法感知层（AST Pattern Matching）**：以 **Semgrep**、社区开源分叉 **Opengrep** 及各语言原生扫描器（Python **Bandit**、Go **gosec**、Rails **Brakeman**）为代表。它们直接解析抽象语法树（AST）或静态单赋值（SSA），无需完整编译构建，扫描速度达秒级，适合嵌入 IDE、AI 智能体护栏与 Pull Request 门禁拦截高频已知危险反模式。
2. **深度语义与全局污点分析层（Semantic & Inter-procedural Taint）**：以 **GitHub CodeQL**、**Joern**、Meta **Mariana Trench / Pysa** 及蚂蚁 **YASA-Engine** 为核心。引擎将源码或字节码转化为关系型数据库、统一抽象语法树（UAST）或融合 AST/CFG/PDG 的代码属性图（CPG），严格追踪不受信任的输入源（Source）经复杂调用链抵达高危执行点（Sink），并校验是否存在有效净化器（Sanitizer），是挖掘跨文件注入、越权与 0-day 漏洞变体（Variant Analysis）的核心底座。
3. **规则生态与智能体协同层（Rule Packs & Agentic Guardrails）**：SAST 的实战检出率高度依赖高信噪比规则库（如 `semgrep-rules`、Trail of Bits 审计规则集与 CodeQL 官方查询包）。当前行业正加速向**神经符号融合（Neuro-Symbolic SAST）**演进：一方面通过 **MCP Server**（如 `semgrep/mcp`）在 AI 生成代码阶段实施实时静态校验；另一方面利用大语言模型自动推断第三方框架的污点摘要，并对 SARIF 告警开展上下文误报消减。

### 选型与合规建议

工程团队宜采用“**双速流水线**”策略：在本地与 PR 阶段运行轻量 AST 引擎保障研发流速，在夜间或发版流水线运行 CodeQL/CPG 深度污点引擎覆盖跨模块数据流，并统一以 **SARIF** 标准格式汇聚治理。所有静态审计与变体查询均须严格用于合法授权的白帽防御研发、隐私合规自查与开源生态安全加固。

## ⚡ 实操落地路线

1. 技术栈测绘与双速引擎选型：盘点仓库语言与框架构成，配置轻量级 AST 扫描器（Semgrep/Opengrep + Bandit/gosec）用于 IDE/MCP 与 PR 秒级拦截，搭配深度语义引擎（CodeQL/Joern/Pysa）用于全量跨文件数据流审计。
2. 构建中间表示与攻击面建模：生成代码数据库、UAST 或代码属性图（CPG），梳理外部不可信输入入口（HTTP 参数、RPC 接口、反序列化点）作为 Taint Source，标注命令执行、SQL 查询、文件读写与敏感日志作为 Taint Sink。
3. 高信噪比规则加载与基线裁剪：引入官方与顶级安全团队（如 Trail of Bits、CodeQL Security Extended）规则包，剔除低置信度噪音规则，建立历史存量基线（Baseline）以聚焦增量新代码零高危引入（Clean as You Code）。
4. 跨过程污点追踪与变体挖掘：运行全局污点可达性查询，审计污点传播路径上的净化函数（Sanitizer）是否完备；一旦人工确认真实漏洞，立即提炼为自定义 YAML 或 QL/CPGQL 规则在全库开展变体扫除（Variant Analysis）。
5. SARIF 汇聚、误报消减与修复闭环：将多引擎结果统一输出为 SARIF 标准格式接入代码托管平台安全面板，结合调用图可达性与 AI 辅助研判剔除测试目录与不可达死代码误报，并在补丁提交后自动触发回归静态验证。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["多语言源码与字节码 (Source / Bytecode)"] --> B["前端解析与中间表示 (AST / SSA / UAST / CPG)"]
    B --> C["轻量级语法模式匹配 (Semgrep / Opengrep / Bandit / gosec)"]
    B --> D["跨过程全局污点分析 (CodeQL / Joern / Pysa / YASA)"]
    E["高信噪比漏洞规则库 (CWE / OWASP / 审计变体规则)"] --> C
    E --> D
    C --> F["SARIF 标准化安全告警汇聚"]
    D --> F
    F --> G["上下文可达性研判与 LLM 误报消减"]
    G --> H["CI/CD 质量门禁拦截与 AI MCP 实时修复"]
```

## 📚 精选索引表（共 22 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Semgrep**](https://github.com/semgrep/semgrep) | 通用多语言 SAST 引擎与平台 | `Security Tool` | 必看核心 | ⭐ 18.6k<br><sub>2026-12-29</sub> | 轻量级、极速且对开发者高度友好的多语言开源静态代码分析引擎（LGPL-2.1），广泛用于 IDE 实时检查与 CI/CD Pull Request 安全门禁。<br><sub>💡 无需复杂编译构建即可秒级扫描 30+ 种编程语言；独创贴近源代码形态的 YAML 规则语法（如 `$X == $X`），大幅降低安全团队编写定制业务安全规则的门槛，并支持过程内数据流追踪。</sub> | `brew install semgrep 或 pip install semgrep；执行 semgrep scan --config a…` |
| 2 | [**SonarQube Community Build**](https://github.com/SonarSource/sonarqube) | 通用多语言 SAST 引擎与平台 | `Platform` | 必看核心 | ⭐ 11.3k<br><sub>2026-12-28</sub> | 全球企业采用率最高的开源持续代码质量与安全检测平台社区版，支持“Clean as You Code”增量研发安全治理。<br><sub>💡 融合代码坏味道、可维护性技术债与安全漏洞/安全热点（Security Hotspots）审计，提供完善的企业级 Web 控制台、PR 增量质量门禁（Quality Gate）与 30+ 语…</sub> | `docker run -d --name sonarqube -p 9000:9000 sonarqube:community，配合 so…` |
| 3 | [**GitHub CodeQL (Query & Library Repo)**](https://github.com/github/codeql) | 通用多语言 SAST 引擎与平台 | `GitHub Repo` | 必看核心 | ⭐ 10.6k<br><sub>2026-12-25</sub> | 秉持“将代码视为数据”理念的工业级语义代码分析标准库与官方安全查询仓库，可将多语言代码编译为关系数据库以执行深度跨过程污点追踪。<br><sub>💡 支持用面向对象声明式逻辑语言 QL 编写跨文件、跨过程的全局污点分析查询；是安全研究员开展漏洞变体分析（Variant Analysis）及 GitHub Advanced Securit…</sub> | `安装 CodeQL CLI 后拉取本仓库查询包：codeql database create db --language=java，随后运…` |
| 4 | [**gosec (Golang Security Checker)**](https://github.com/securego/gosec) | 语言专项安全审计利器 | `Security Tool` | 必看核心 | ⭐ 9.06k<br><sub>2026-12-23</sub> | Go 语言生态最权威的开源源代码静态安全扫描器，专为云原生与微服务 Go 代码库审计打造。<br><sub>💡 同时扫描 Go 抽象语法树（AST）与静态单赋值（SSA）中间代码，有效识别 SQL 拼接注入、目录遍历、`crypto/tls` 证书校验绕过、弱随机数、`unsafe` 内存操作与整数…</sub> | `go install github.com/securego/gosec/v2/cmd/gosec@latest；在工程目录运行 gose…` |
| 5 | [**Bandit**](https://github.com/PyCQA/bandit) | 语言专项安全审计利器 | `Security Tool` | 必看核心 | ⭐ 8.46k<br><sub>2026-12-13</sub> | 由 Python 代码质量委员会维护的 Python 生态事实标准 AST 静态安全审计工具，轻量零依赖，极易集成至 Pre-commit 与 CI。<br><sub>💡 通过解析 Python AST 执行数十项内置安全插件测试，精准捕获 `pickle`/`yaml.load` 反序列化、`subprocess` `shell=True` 命令注入、硬编…</sub> | `pip install bandit；执行 bandit -r ./src -f sarif -o bandit.sarif 递归扫描项目…` |
| 6 | [**Joern**](https://github.com/joernio/joern) | 代码属性图 (CPG) 与深度污点分析框架 | `Framework` | 必看核心 | ⭐ 3.74k<br><sub>2026-12-29</sub> | 基于代码属性图（Code Property Graph, CPG）的开源代码安全分析与 0-day 漏洞挖掘工作台，支持 C/C++、Java、JS、Python、PHP、Kotlin 及二进制字节码。<br><sub>💡 将抽象语法树（AST）、控制流图（CFG）与程序依赖图（PDG）融合为统一图结构，提供基于 Scala 的交互式图查询语言 CPGQL 与强大的跨函数污点可达性引擎 `reachableB…</sub> | `下载并运行 joern-install.sh；启动交互式终端 joern，执行 importCode("./project") 后使用 c…` |
| 7 | [**Semgrep Official Rules Repository**](https://github.com/semgrep/semgrep-rules) | 权威漏洞规则集、AI MCP 与生态目录 | `GitHub Repo` | 必看核心 | ⭐ 1.35k<br><sub>2026-12-28</sub> | Semgrep 官方与社区维护的多语言静态安全审计规则库，收录数千条实战验证的框架漏洞与配置缺陷检测规则。<br><sub>💡 覆盖 Python、JS/TS、Java、Go、C#、Terraform、Dockerfile 等 30 余种技术栈与主流框架的 CWE/OWASP 漏洞模式，是研究如何编写高精度 AST…</sub> | `克隆仓库至本地后运行 semgrep --config ./semgrep-rules/python/lang/security/ tar…` |
| 8 | [**Meta Infer**](https://github.com/meta/infer) | 代码属性图 (CPG) 与深度污点分析框架 | `Security Tool` | 强烈推荐 | ⭐ 15.8k<br><sub>2026-12-28</sub> | Meta 开源的超大规模模块化静态程序验证与缺陷分析引擎，支持 Java、C、C++ 与 Objective-C。<br><sub>💡 采用分离逻辑（Separation Logic）与双向溯因（Bi-abduction）实现高度可组合的过程间增量分析，内置 Pulse 引擎可精准发现空指针解引用、内存泄漏、Use-Aft…</sub> | `brew install infer 或使用官方 Docker 镜像；执行 infer run -- javac MyFile.java…` |
| 9 | [**Awesome Static Analysis (analysis-tools.dev)**](https://github.com/analysis-tools-dev/static-analysis) | 权威漏洞规则集、AI MCP 与生态目录 | `Awesome List` | 强烈推荐 | ⭐ 15.0k<br><sub>2026-12-28</sub> | GitHub 上最全面、分类最严谨的跨语言静态代码分析工具、安全 Linter 与代码质量引擎全景索引库。<br><sub>💡 按编程语言（超过 50 种）、基础设施配置（Kubernetes/Terraform）、字节码及二进制分类整理开源与商业静态分析器，并标注许可协议与维护状态，是架构师构建多语言 SAST…</sub> | `直接在 GitHub 查阅分类列表或访问其配套检索门户 analysis-tools.dev 按技术栈筛选开源安全扫描器。` |
| 10 | [**Brakeman**](https://github.com/presidentbeef/brakeman) | 语言专项安全审计利器 | `Security Tool` | 强烈推荐 | ⭐ 7.30k<br><sub>2026-12-29</sub> | 专为 Ruby on Rails Web 应用深度定制的零配置静态安全漏洞扫描器。<br><sub>💡 无需启动应用服务器或配置数据库，直接静态还原 Rails 整个路由、Controller、Model 与 ERB/Haml 视图模板的数据流，对 SQL 注入、XSS、Mass Assig…</sub> | `gem install brakeman 或使用 Docker 镜像；在 Rails 项目根目录直接运行 brakeman -o repo…` |
| 11 | [**Pyre / Pysa (Python Static Analyzer)**](https://github.com/meta/pyre-check) | 代码属性图 (CPG) 与深度污点分析框架 | `Security Tool` | 强烈推荐 | ⭐ 7.18k<br><sub>2026-06-26</sub> | Meta 开源的高性能 Python 类型检查器 Pyre 及其内置的跨函数安全污点分析引擎 Pysa，专为大型 Python Web 后端审计设计。<br><sub>💡 依托 Pyre 的增量类型推断底座，Pysa 通过声明式 `.pysa` 模型文件定义 Source、Sink 与 Sanitizer，解决了动态语言跨模块污点追踪难题，在 Instagr…</sub> | `pip install pyre-check；在项目初始化配置与 taint 模型后运行 pyre analyze 执行全局污点安全分析。` |
| 12 | [**Cppcheck**](https://github.com/cppcheck-opensource/cppcheck) | 语言专项安全审计利器 | `Security Tool` | 强烈推荐 | ⭐ 6.83k<br><sub>2026-12-26</sub> | 以“追求极低误报率”为核心设计目标的开源 C/C++ 静态代码安全与内存缺陷分析器。<br><sub>💡 针对非标准语法与嵌入式宏定义具备极强容错解析能力，利用双向值流与符号分析精准检测缓冲区越界、内存泄漏、空指针解引用、未初始化变量及 MISRA C/C++ 合规违规。</sub> | `apt/brew install cppcheck；执行 cppcheck --enable=warning,performance,po…` |
| 13 | [**Opengrep**](https://github.com/opengrep/opengrep) | 通用多语言 SAST 引擎与平台 | `Security Tool` | 强烈推荐 | ⭐ 3.57k<br><sub>2026-12-29</sub> | 由多家应用安全厂商与开源社区联合维护的 Semgrep 完全开源分叉引擎，提供无商业平台绑定的静态代码安全扫描底座。<br><sub>💡 在 Semgrep 调整部分特性与规则库许可后发起，完整保留 LGPL-2.1 开源自由度，兼容现有 Semgrep YAML 规则生态，致力于在无专有 SaaS 锁定的前提下持续演进跨函…</sub> | `从 GitHub Releases 下载对应平台二进制文件，执行 opengrep scan -f rules/ . 即可运行兼容规则扫描。` |
| 14 | [**Bearer CLI**](https://github.com/Bearer/bearer) | 通用多语言 SAST 引擎与平台 | `Security Tool` | 强烈推荐 | ⭐ 2.82k<br><sub>2026-12-28</sub> | 聚焦敏感数据流追踪、隐私合规风险与源代码漏洞发现的开源 SAST 扫描器，支持 JS/TS、Ruby、Java、Go、PHP 与 Python。<br><sub>💡 内置针对敏感数据类型（PII、PHI、凭证、支付数据）的深度数据流分类与追踪引擎，不仅能检测 OWASP Top 10 注入缺陷，还能自动生成隐私数据流向报告以满足 GDPR/HIPAA…</sub> | `brew install bearer/tap/bearer；在代码根目录运行 bearer scan . 或 bearer scan .…` |
| 15 | [**Find Security Bugs**](https://github.com/find-sec-bugs/find-sec-bugs) | 语言专项安全审计利器 | `Security Tool` | 强烈推荐 | ⭐ 2.46k<br><sub>2026-11-03</sub> | 构建于 SpotBugs 之上的旗舰级 Java/JVM（支持 Java、Kotlin、Scala、Groovy）字节码安全审计插件。<br><sub>💡 直接在编译后的 JVM 字节码层运作（兼容无源码 JAR 包与混合语言工程），内置超过 140 种针对 Spring MVC、Struts、JDBC、Hibernate、XXE、密码学误用…</sub> | `作为 Maven/Gradle SpotBugs 插件的 `<plugin>` 扩展引入，或下载独立 CLI 执行 findsecbugs…` |
| 16 | [**Trail of Bits Semgrep Rules**](https://github.com/trailofbits/semgrep-rules) | 权威漏洞规则集、AI MCP 与生态目录 | `GitHub Repo` | 强烈推荐 | ⭐ 561<br><sub>2026-12-28</sub> | 顶级安全研究与代码审计机构 Trail of Bits 开源的一线实战高信噪比 Semgrep 漏洞挖掘规则集。<br><sub>💡 不同于泛化的通用基础规则，该库聚焦白帽专家在真实安全审计中提炼的高危隐患，涵盖 Go 并发与切片陷阱、密码学常数与随机数误用、C/C++ 边界缺陷及 JWT/认证绕过反模式，信噪比极高。</sub> | `执行 semgrep --config "p/trailofbits" 或克隆仓库后运行 semgrep -f trailofbits-r…` |
| 17 | [**Semgrep MCP Server**](https://github.com/semgrep/mcp) | 权威漏洞规则集、AI MCP 与生态目录 | `MCP Server` | 前沿追踪 | ⭐ 685<br><sub>2025-10-28</sub> | Semgrep 官方实现的 Model Context Protocol (MCP) 服务器，将确定性静态代码安全审计能力无缝赋予 AI 编程智能体。<br><sub>💡 允许 Claude Code、Cursor、Windsurf 等支持 MCP 的 AI 编程助手在生成或重构代码时直接调用本地 Semgrep 扫描、查询 AST 结构并验证自定义规则，防…</sub> | `使用 uvx semgrep-mcp 或 Docker 镜像 ghcr.io/semgrep/mcp 配置到 IDE / Agent 的…` |
| 18 | [**YASA-Engine**](https://github.com/antgroup/YASA-Engine) | 代码属性图 (CPG) 与深度污点分析框架 | `Framework` | 前沿追踪 | ⭐ 385<br><sub>2026-12-22</sub> | 蚂蚁集团开源的基于统一抽象语法树（UAST）的多语言工业级静态程序分析与深度污点追踪引擎。<br><sub>💡 首创高保真统一抽象语法树（UAST）规范，将 Java、JavaScript、Go、Python 等异构语言映射至统一语义空间，使同一套静态污点求解器与规则查询（UQL）能够跨语言复用并支…</sub> | `克隆仓库编译引擎二进制后，指定目标语言前端与规则包对源码目录执行统一 UAST 构建与污点分析并导出 SARIF 报告。` |
| 19 | [**Psalm**](https://github.com/vimeo/psalm) | 语言专项安全审计利器 | `Security Tool` | 进阶扩展 | ⭐ 5.96k<br><sub>2026-12-29</sub> | Vimeo 开源的 PHP 高级静态类型与跨过程安全污点分析工具，原生支持 GitHub Code Scanning SARIF 集成。<br><sub>💡 除工业级类型推断外，内置专用的 `--taint-analysis` 安全污点追踪引擎，支持通过 PHPDoc 注解定义自定义 Taint Source/Sink，在 Laravel/Sy…</sub> | `composer require --dev vimeo/psalm；初始化配置后运行 ./vendor/bin/psalm --tain…` |
| 20 | [**Tai-e**](https://github.com/pascal-lab/Tai-e) | 代码属性图 (CPG) 与深度污点分析框架 | `Framework` | 进阶扩展 | ⭐ 1.84k<br><sub>2026-12-19</sub> | 南京大学 PASCAL 实验室开源的现代化、易扩展 Java 与 Android 静态程序分析与指针/污点分析框架。<br><sub>💡 以极高可读性与模块化架构著称，内置先进的上下文敏感指针分析（Pointer Analysis）、反射处理、调用图构建与可配置污点分析模块，是开展 JVM 深度安全分析与静态分析算法研发的首…</sub> | `基于 Gradle 构建或引用发布包：java -jar tai-e-all.jar --options-file options.yml…` |
| 21 | [**Mariana Trench**](https://github.com/meta/mariana-trench) | 代码属性图 (CPG) 与深度污点分析框架 | `Security Tool` | 进阶扩展 | ⭐ 1.27k<br><sub>2026-12-23</sub> | Meta 专为大型 Android 与 Java 应用打造的工业级高性能安全污点分析平台。<br><sub>💡 直接针对 Dalvik 与 Java 字节码运行高度并行化的全局跨过程污点传播求解，内置对 Android 生命周期、Intent 组件通信与反射入口的精细建模，能在千万行级移动应用中快速…</sub> | `pip install mariana-trench；准备 APK 及源码配置后执行 mariana-trench --apk-path…` |
| 22 | [**SootUp**](https://github.com/soot-oss/SootUp) | 代码属性图 (CPG) 与深度污点分析框架 | `Framework` | 进阶扩展 | ⭐ 850<br><sub>2026-12-28</sub> | 经典 Java 静态分析框架 Soot 的全新现代化重构版，提供轻量模块化的 JVM 字节码与源码中间表示及数据流分析基础设施。<br><sub>💡 彻底摒弃传统 Soot 的全局单例历史包袱，支持按需加载类视图、清晰的 Jimple 三地址码中间表示（IR）生成以及与 Heros IFDS/IDE 数据流求解框架的无缝对接。</sub> | `在 Maven/Gradle 项目中引入 org.soot-oss:sootup.core 与 sootup.java.bytecode.…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 神经符号融合审计（Neuro-Symbolic SAST）：利用 LLM 自动推断复杂第三方框架的 Source/Sink/Sanitizer 污点摘要，结合 CodeQL/Joern 形式化数据流引擎实现低误报 0-day 与业务逻辑漏洞挖掘。
- [ ] AI 编码智能体实时护栏（Agentic SAST via MCP）：通过 Semgrep MCP、CodeQL 开发 MCP 等协议将增量静态扫描嵌入 Cursor、Claude Code 等智能体生成闭环，从“提交后拦截”左移至“落盘前自愈”。
- [ ] 开源 SAST 引擎与规则许可演进：跟踪 Opengrep 社区联盟生态及主流商业开源引擎在规则库许可证（如 LGPL 与商业限制性规则协议）上的分化与兼容标准。
- [ ] 跨语言统一中间表示（Unified IR / UAST / CPG）：关注蚂蚁 YASA UAST 与多语言 CPG 在微服务跨语言 RPC 调用、前后端全链路污点贯通分析上的工程突破。
- [ ] 可达性驱动的 SAST + SCA 联动降噪：结合调用图（Call Graph）与全局污点可达性分析，验证第三方依赖漏洞（CVE）在主业务代码路径中是否真实可触发。
- [ ] 基于 SARIF 的多引擎融合与自动化补丁验证：统一汇聚多扫描器 SARIF 结果，通过回归静态验证闭环校验 AI 自动生成的漏洞修复补丁（Auto-Remediation）是否真正阻断污点流。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
