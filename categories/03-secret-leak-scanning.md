# 03. 代码密钥泄露检测、供应链依赖审计与 SBOM 安全

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/#cat=secret-leak-scanning) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦代码硬编码密钥泄露检测与活性验证、开源依赖漏洞审计（SCA）、第三方包投毒与 CI/CD 工作流防护，以及基于 CycloneDX/SPDX、Sigstore 与 SLSA 框架的 SBOM 全生命周期供应链安全工具体系。

**本专题统计**：收录 **22** 条精选资源 ｜ GitHub 累计 **211,644** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 核心态势与防御架构演进

云原生与 AI 编程普及下，**硬编码密钥泄露**与**开源供应链投毒**已成为研发环境沦陷的首要入口。现代防御体系已从单一正则与被动查 CVE，演进为全生命周期纵深防线：

1. **密钥治理：从静态匹配迈向活性验证与权限测绘**
   传统正则与高熵扫描误报率高。**Gitleaks**、**ggshield** 与基于基线管控的 **detect-secrets** 构成 `pre-commit` 与 PR 阶段的极速门禁；**TruffleHog** 与 **Kingfisher** 则融合语法解析与**在线 API 活性验证**，精准识别有效凭证、测绘云权限爆炸半径并快速吊销。

2. **依赖审计与反投毒：SCA 漏洞治理叠加恶意行为检测**
   依托 **OSV.dev** 与 **deps.dev** 情报，**OSV-Scanner**、**Trivy**、**Grype** 配合 **Renovate / Dependabot** 实现传递依赖漏洞扫描与自动升级闭环。针对零日包投毒与流水线劫持，结合 **GuardDog**（恶意包静态识别）、**Malcontent**（二进制行为反演）、**Capslock**（能力权限分析）、**OpenSSF Scorecard**（上游健康评分）与 **zizmor**（GitHub Actions 安全审计），构筑主动反投毒屏障。

3. **SBOM 与可信溯源：密码学背书的物料账本**
   构建期通过 **Syft** 或 **cdxgen** 生成 **CycloneDX / SPDX** 标准 SBOM，导入 **Dependency-Track** 结合 OpenVEX 持续监控；并遵循 **SLSA** 框架，使用 **Sigstore Cosign** 无密钥签名绑定构建溯源证明（Provenance），确保制品端到端防篡改。

## ⚡ 实操落地路线

1. 开发端左移预防：在本地配置 Gitleaks 或 ggshield 的 pre-commit 钩子（存量大型仓库启用 detect-secrets 基线模式），从源头阻断 API 密钥与私钥进入版本控制历史。
2. 流水线加固与深度凭证核验：使用 zizmor 静态审计 CI/CD 工作流并强制锁定第三方 Action Commit SHA；定期运行 TruffleHog 或 Kingfisher 对全量 Git 历史与制品执行在线活性验证（Live Verification），立即吊销活跃泄露凭证。
3. 依赖准入反投毒审查：引入或升级外部依赖包时，通过 OpenSSF Scorecard 评估上游健康度，并结合 GuardDog、Capslock 与 Malcontent 检测安装脚本窃密、权限异常膨胀与二进制隐藏后门。
4. 自动化漏洞治理与冷静期策略：启用 Renovate 或 Dependabot 自动发起安全更新 PR（配置版本发布冷静期规避短命投毒包），并在 CI 门禁运行 OSV-Scanner、Trivy 或 Grype 执行可达性与漏洞阻断检查。
5. SBOM 签发与生产准入闭环：构建阶段使用 Syft 或 cdxgen 生成 CycloneDX SBOM，通过 Sigstore Cosign 以 OIDC 无密钥方式签发制品签名与 SLSA 溯源证明，同时将 SBOM 推送至 OWASP Dependency-Track 实现全资产零日漏洞持续监控。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Dev["1. 开发与提交左移"]
        A["本地源码与依赖变更"] --> B["Gitleaks / ggshield / detect-secrets 提交前拦截"]
        B --> C["Renovate / Dependabot 自动化依赖更新 PR"]
    end
    subgraph CI["2. CI/CD 深度审计与反投毒"]
        C --> D["zizmor 工作流安全静态审计"]
        D --> E["TruffleHog / Kingfisher 密钥活性验证与权限测绘"]
        D --> F["GuardDog / Malcontent / Capslock / Scorecard 反投毒评估"]
        D --> G["OSV-Scanner / Trivy / Grype 已知漏洞与可达性门禁"]
    end
    subgraph SBOM["3. SBOM 签发与持续监控"]
        E & F & G --> H["Syft / cdxgen 生成 CycloneDX 或 SPDX SBOM"]
        H --> I["Sigstore Cosign 无密钥签名绑定 SLSA 溯源证明"]
        I --> J["Dependency-Track 持续零日风险追踪与生产准入验签"]
    end
```

## 📚 精选索引表（共 22 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Trivy**](https://github.com/aquasecurity/trivy) | SCA 与供应链漏洞扫描 | `Security Tool` | 必看核心 | ⭐ 41.5k<br><sub>2026-12-29</sub> | 云原生领域最普及的全能型开源安全扫描器，集依赖漏洞检测、密钥泄露识别、IaC 合规审计与 SBOM 生成于一体。<br><sub>💡 一站式覆盖容器镜像、文件系统、Git 仓库、Kubernetes 集群、Terraform/Dockerfile 等 IaC 错误配置、软件依赖 CVE、开源许可证合规及硬编码密钥扫描，同…</sub> | `brew install trivy && trivy fs --scanners vuln,secret,misconfig .` |
| 2 | [**Gitleaks**](https://github.com/gitleaks/gitleaks) | 代码密钥泄露检测 | `Security Tool` | 必看核心 | ⭐ 32.2k<br><sub>2026-12-09</sub> | 极致轻量、高性能的开源 Git 密钥静态扫描器，广泛部署于开发者本地 pre-commit 钩子与 CI/CD 门禁流水线以实时拦截硬编码敏感凭证。<br><sub>💡 纯 Go 编写的单二进制轻量架构，扫描速度极快；支持高度可定制的 TOML 正则与熵值规则集、`.gitleaksignore` 指纹豁免机制，并提供官方 pre-commit 钩子与 G…</sub> | `brew install gitleaks && gitleaks git -v .` |
| 3 | [**TruffleHog**](https://github.com/trufflesecurity/trufflehog) | 代码密钥泄露检测 | `Security Tool` | 必看核心 | ⭐ 30.4k<br><sub>2026-12-29</sub> | 业界标杆级深度密钥搜寻与实时活性验证工具，擅长对 Git 历史提交、文件系统、容器层及云存储进行高精度凭证泄漏取证与持续审计。<br><sub>💡 内置 800+ 类凭证检测器，核心杀手锏是支持在线 API 活性验证（Live Verification），能够直接向云厂商与 SaaS 接口确认泄露密钥是否仍然有效，大幅消除死密钥误报，…</sub> | `brew install trufflehog && trufflehog git https://github.com/org/repo…` |
| 4 | [**Renovate**](https://github.com/renovatebot/renovate) | 依赖自动化治理与 CI 防护 | `GitHub Repo` | 必看核心 | ⭐ 23.7k<br><sub>2026-12-29</sub> | 跨平台、高度可编程的自动化依赖更新机器人，支持通过设置版本发布冷静期与不可变哈希锁定来兼顾漏洞快速修复与防投毒安全。<br><sub>💡 支持超过 90 种包管理器、Docker 镜像、Helm Charts 与 GitHub Actions SHA 自动更新；支持分组 PR、自动合并测试通过的补丁、自定义冷静期（Minim…</sub> | `npx renovate --platform=github org/repo` |
| 5 | [**OSV-Scanner**](https://github.com/google/osv-scanner) | SCA 与供应链漏洞扫描 | `Security Tool` | 必看核心 | ⭐ 11.9k<br><sub>2026-12-29</sub> | Google 官方开源的软件成分分析（SCA）与依赖漏洞扫描器，利用精准的版本区间与提交哈希匹配技术识别项目直接与传递依赖风险。<br><sub>💡 直连权威分布式开源漏洞库 OSV.dev，原生解析多语言 lockfile、容器镜像与 SBOM 清单；支持基于函数调用图的可达性分析（Reachability Analysis）及交互式…</sub> | `go install github.com/google/osv-scanner/cmd/osv-scanner@v1 && osv-sc…` |
| 6 | [**Syft**](https://github.com/anchore/syft) | SBOM 生成、签名与合规体系 | `Security Tool` | 必看核心 | ⭐ 10.1k<br><sub>2026-12-28</sub> | 云原生领域事实标准的开源 SBOM（软件物料清单）生成 CLI 与 Go 核心库，可从容器镜像、文件系统和归档包中提取高精度软件资产清单。<br><sub>💡 深度识别 OCI/Docker 容器镜像分层、操作系统包（APK/DEB/RPM）以及 Go、Python、Java、JS、Rust、.NET 等全栈语言依赖，无缝双向转换并输出符合合规标…</sub> | `brew install syft && syft alpine:latest -o cyclonedx-json > sbom.cdx.…` |
| 7 | [**Sigstore Cosign**](https://github.com/sigstore/cosign) | SBOM 生成、签名与合规体系 | `Security Tool` | 必看核心 | ⭐ 6.58k<br><sub>2026-12-28</sub> | Sigstore 开源生态核心制品签名、验证与证明绑定工具，为容器镜像、二进制文件与 SBOM 提供基于 OIDC 身份的无密钥密码学防篡改背书。<br><sub>💡 颠覆传统繁琐的长期私钥托管痛点，基于 OpenID Connect（如 GitHub Actions 工作流身份）颁发短生命周期 Fulcio 证书实现“无密钥签名（Keyless Sig…</sub> | `brew install cosign && cosign sign ghcr.io/org/image@sha256:...` |
| 8 | [**OpenSSF Scorecard**](https://github.com/ossf/scorecard) | 第三方包投毒与恶意行为审计 | `Security Tool` | 必看核心 | ⭐ 5.98k<br><sub>2026-12-29</sub> | OpenSSF 旗舰级开源项目安全健康度自动化评估工具，通过多维工程实践审计量化评估上游开源仓库抵御供应链攻击的韧性。<br><sub>💡 从分支保护、依赖固定（Pinned-Dependencies）、代码审查、CI 模糊测试、二进制文件混入、危险工作流、漏洞响应等近 20 个维度对开源仓库自动化打分（0~10 分），帮助企…</sub> | `brew install scorecard && scorecard --repo=github.com/ossf/scorecard` |
| 9 | [**SLSA Framework**](https://github.com/slsa-framework/slsa) | SBOM 生成、签名与合规体系 | `Framework` | 必看核心 | ⭐ 1.99k<br><sub>2026-12-07</sub> | 源于 Google 并由 OpenSSF 托管的《软件制品供应链安全等级（SLSA）》权威框架与参考实现体系，指导组织建立从源码提交到制品交付的抗篡改信任链。<br><sub>💡 定义了清晰的软件供应链防篡改成熟度等级（SLSA Build Level 1 至 Level 3+），提供配套的 `slsa-github-generator` 与 `slsa-verif…</sub> | `参阅 https://slsa.dev 规范并在 CI 中引入 slsa-framework/slsa-github-generator…` |
| 10 | [**Grype**](https://github.com/anchore/grype) | SCA 与供应链漏洞扫描 | `Security Tool` | 强烈推荐 | ⭐ 13.6k<br><sub>2026-12-25</sub> | Anchore 开源的高速容器镜像与文件系统漏洞扫描器，深度适配 SBOM 输入、EPSS 利用概率评估与 OpenVEX 降噪工作流。<br><sub>💡 与 SBOM 工具 Syft 无缝协同：先生成一次 SBOM，后续即可用 Grype 毫秒级离线反复扫描最新漏洞库；原生集成 OpenVEX 豁免过滤与 EPSS（漏洞利用预测评分系统）风…</sub> | `brew install grype && grype dir:. --only-fixed` |
| 11 | [**Dependabot Core**](https://github.com/dependabot/dependabot-core) | 依赖自动化治理与 CI 防护 | `GitHub Repo` | 强烈推荐 | ⭐ 5.93k<br><sub>2026-12-27</sub> | GitHub 原生依赖自动更新与安全补丁引擎的开源核心库，帮助数百万开源与企业仓库自动修复过时或存在已知 CVE 的第三方组件。<br><sub>💡 驱动 GitHub 原生 Dependabot Alerts 与 Security Updates 的底层解析与升级引擎，支持 Ruby、Python、JS/TS、Go、Rust、Java…</sub> | `在仓库配置 .github/dependabot.yml 开启原生守护或使用 Docker 运行 dependabot-core 本地调试` |
| 12 | [**OWASP Dependency-Track**](https://github.com/DependencyTrack/dependency-track) | SBOM 生成、签名与合规体系 | `Platform` | 强烈推荐 | ⭐ 4.68k<br><sub>2026-12-28</sub> | OWASP 旗舰级企业软件供应链成分分析与 SBOM 持续风险管理平台，实现跨全量应用资产的零日漏洞秒级定位与合规治理。<br><sub>💡 采用“SBOM 优先”架构的企业级持续监控平台，集中纳管全公司所有微服务与制品的 CycloneDX SBOM，实时联动 NVD、OSV、GitHub Advisory 与 EPSS 评估…</sub> | `docker compose up -d (官方提供开箱即用的 Docker Compose 与 Helm 部署编排)` |
| 13 | [**OSV.dev**](https://osv.dev) ([GitHub](https://github.com/google/osv.dev)) | SCA 与供应链漏洞扫描 | `Data/API` | 强烈推荐 | ⭐ 3.18k<br><sub>2026-12-29</sub> | 面向开源生态的分布式权威漏洞数据库与开放查询 API 基础设施，以精确到 Git Commit 与语义版本的颗粒度追踪跨语言安全通告。<br><sub>💡 采用统一的 OpenSSF OSV JSON Schema 规范聚合 PyPI、npm、Crates.io、Go、Maven、Linux 发行版及 GitHub Advisory 等数十个…</sub> | `curl -X POST https://api.osv.dev/v1/query -d '{"package": {"name": "j…` |
| 14 | [**ggshield (GitGuardian Shield)**](https://github.com/GitGuardian/ggshield) | 代码密钥泄露检测 | `Security Tool` | 强烈推荐 | ⭐ 2.04k<br><sub>2026-12-29</sub> | GitGuardian 官方开源的本地与 CI 命令行安全护盾，帮助研发团队在代码推送到远端仓库前精准拦截超过 400 种敏感 API 密钥与证书。<br><sub>💡 可对接 GitGuardian 强大的 400+ 类高精密钥识别引擎，全面覆盖本地 `git commit` 前暂存区检查、CI 环境增量 Diff 扫描、Docker 镜像层以及 IaC…</sub> | `pipx install ggshield && ggshield secret scan pre-commit` |
| 15 | [**GuardDog**](https://github.com/DataDog/guarddog) | 第三方包投毒与恶意行为审计 | `Security Tool` | 强烈推荐 | ⭐ 1.30k<br><sub>2026-12-04</sub> | Datadog 开源的恶意开源软件包静态检测 CLI 工具，支持在引入 PyPI、npm、Go 等生态第三方包前识别后门外联与仿冒投毒特征。<br><sub>💡 结合包注册中心元数据启发式规则（如可疑新账号、抢注相似包名 Typosquatting、空仓库链接）与针对源码的 Semgrep / YARA 规则，精准捕获安装脚本（如 `setup.p…</sub> | `pip install guarddog && guarddog pypi scan requests` |
| 16 | [**cdxgen**](https://github.com/cdxgen/cdxgen) | SBOM 生成、签名与合规体系 | `Security Tool` | 强烈推荐 | ⭐ 1.17k<br><sub>2026-12-29</sub> | OWASP CycloneDX 官方全栈深度 SBOM/CBOM/ML-BOM 生成器，擅长针对复杂源码树与多语言混合工程构建高精度嵌套依赖图谱。<br><sub>💡 OWASP CycloneDX 官方出品的多语言深度生成器，不仅支持常规软件成分 SBOM，还率先支持 CBOM（密码学资产清单）、OBOM（运维环境清单）、ML-BOM（机器学习模型清单…</sub> | `npm install -g @cyclonedx/cdxgen && cdxgen -r -o bom.json .` |
| 17 | [**zizmor**](https://github.com/zizmorcore/zizmor) | 依赖自动化治理与 CI 防护 | `Security Tool` | 前沿追踪 | ⭐ 7.40k<br><sub>2026-12-28</sub> | 专为 GitHub Actions 打造的静态安全审计利器，有效防范 CI/CD 流水线投毒、第三方 Action 标签劫持与构建环境变量密钥窃取。<br><sub>💡 用 Rust 编写的极速 CI/CD 工作流静态安全分析器，精准识别 GitHub Actions 中的模板表达式命令注入、危险的 `pull_request_target` 提权、未固定…</sub> | `brew install zizmor \|\| cargo install --locked zizmor && zizmor .git…` |
| 18 | [**Kingfisher**](https://github.com/mongodb/kingfisher) | 代码密钥泄露检测 | `Security Tool` | 前沿追踪 | ⭐ 1.39k<br><sub>2026-12-28</sub> | MongoDB 于 2025 年开源的下一代 Rust 密钥扫描与凭证响应工具，打通“检测、验证、权限映射、分级与吊销”全生命周期。<br><sub>💡 由 Rust 打造的高性能引擎，融合正则、信息熵、校验和以及覆盖 16+ 编程语言的 Tree-sitter 语法树解析；不仅支持在线验证密钥活性，还能测绘泄露凭证关联的云身份权限爆炸半径…</sub> | `cargo install kingfisher \|\| pip install kingfisher-secret-scanner` |
| 19 | [**Malcontent**](https://github.com/chainguard-dev/malcontent) | 第三方包投毒与恶意行为审计 | `Security Tool` | 前沿追踪 | ⭐ 706<br><sub>2026-12-29</sub> | Chainguard 开源的二进制与软件包恶意行为反演及版本能力差异审计工具，专治预编译制品与版本升级中潜伏的隐蔽供应链后门。<br><sub>💡 依托超过 15,000 条精细化 YARA 行为特征规则，深入拆解编译后二进制文件、容器镜像层与软件包归档的底层系统能力（如反弹 Shell、凭据嗅探、隐蔽加密通信）；尤其擅长 `diff…</sub> | `go install github.com/chainguard-dev/malcontent/cmd/mal@latest && mal…` |
| 20 | [**detect-secrets**](https://github.com/Yelp/detect-secrets) | 代码密钥泄露检测 | `GitHub Repo` | 进阶扩展 | ⭐ 4.71k<br><sub>2026-04-02</sub> | Yelp 开源的企业级基线驱动型密钥预防工具，专为历史包袱较重的大型存量单体仓库设计，聚焦“零新增泄露”的渐进式治理。<br><sub>💡 独创基于 `.secrets.baseline` 基线快照文件的增量治理机制：无需一次性清理庞大的历史遗留代码与测试桩误报，即可立即冻结存量、严格阻断任何新增硬编码密钥合入主干，支持插件化…</sub> | `pip install detect-secrets && detect-secrets scan > .secrets.baseline` |
| 21 | [**Capslock**](https://github.com/google/capslock) | 第三方包投毒与恶意行为审计 | `Security Tool` | 进阶扩展 | ⭐ 1.20k<br><sub>2026-12-15</sub> | Google 开源的软件包系统权限能力静态分析器，帮助研发团队在依赖引入与版本升级时践行最小权限原则、识别越权恶意代码。<br><sub>💡 不依赖滞后的已知 CVE 列表，而是通过调用图静态分析追踪依赖包到底触达了哪些敏感底层权限（如 `CAPABILITY_NETWORK` 网络访问、`CAPABILITY_EXEC` 命令…</sub> | `go install github.com/google/capslock/cmd/capslock@latest && capslock…` |
| 22 | [**deps.dev (Open Source Insights)**](https://deps.dev) | SCA 与供应链漏洞扫描 | `Platform` | 进阶扩展 | —<br><sub>官方在线服务持续运营</sub> | Google 打造的全生态开源依赖图谱洞察平台，帮助架构师与安全研究员可视化排查深层传递依赖链、许可证传染与上游维护健康度。<br><sub>💡 实时解析 npm、PyPI、Maven、Cargo、Go、NuGet 软件包完整传递依赖关系图（Transitive Dependency Graph），直观叠加已知安全公告、开源许可证风…</sub> | `直接访问 https://deps.dev 检索包名或调用 https://api.deps.dev/v3/systems/{system…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] AI Coding 与 MCP 供应链安全审计：针对 MCP Server 配置文件硬编码凭证、工具描述提示词投毒（Tool Poisoning）及 AI 生成幻觉包名劫持（Slopsquatting）的自动化阻断机制。
- [ ] 密钥扫描的爆炸半径测绘与闭环自愈：以 MongoDB Kingfisher 等工具为代表，从单纯识别泄露字符串升级为自动探测云端 IAM 权限范围并联动 API 一键轮换或吊销。
- [ ] CI/CD 构建管道自身防投毒加固：吸取第三方 GitHub Actions 标签篡改与内存凭证窃取事件教训，全面推行不可变 Commit SHA 锁定与 zizmor 静态工作流审计。
- [ ] 基于可达性分析（Reachability）与 OpenVEX 的智能降噪：结合调用图静态分析与 VEX 声明剔除未被实际调用的传递依赖漏洞，将安全团队从海量无效 CVE 告警中解放。
- [ ] 无密钥密码学签名与 SLSA Build L3+ 普及：依托 OIDC 身份联邦（Sigstore Cosign）与隔离构建环境生成不可伪造的溯源证明（Provenance），在生产集群准入控制阶段强制验签。
- [ ] 跨生态软件包行为基线与二进制反演：在合并新版本依赖前利用 Malcontent、GuardDog 与 Capslock 对比历史版本的系统调用与网络外联能力突变，提前拦截维护者账号被盗投毒。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
