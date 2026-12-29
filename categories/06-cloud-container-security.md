# 06. 云原生安全态势 (CSPM)、Kubernetes 与 IaC 配置审计

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/#cat=cloud-container-security) · [📥 待补充留空区](../BACKLOG.md)

> 覆盖多云安全态势管理 (CSPM)、基础设施即代码 (IaC) 左移静态审计、Kubernetes 集群基线与准入策略控制 (KSPM/Policy-as-Code) 以及 eBPF 容器运行时威胁检测的全生命周期开源 CNAPP 防御工具体系。

**本专题统计**：收录 **21** 条精选资源 ｜ GitHub 累计 **136,773** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 云原生全生命周期防御：从单点扫描走向开源 CNAPP 闭环

随着企业全面转向多云（AWS/GCP/Azure）与 Kubernetes 架构，云原生安全已升级为贯通**代码构建、部署准入与生产运行**的 CNAPP 纵深防御体系：

1. **IaC 左移静态审计**：多数云上入侵源于错误配置。**Checkov**（属性图跨资源关联分析）、**Trivy**（集 IaC、镜像漏洞与 SBOM 于一体）及 **KICS** 可在 CI/CD 阶段对 Terraform、Helm 与 K8s 清单实施毫秒级校验，从源头阻断公网暴露与特权容器。
2. **准入控制与 K8s 态势（KSPM）**：**Kyverno**（原生 YAML 策略）与 **OPA Gatekeeper**（Rego 引擎）在 API Server 准入层拦截违规工作负载并自动补全安全基线；**kube-bench** 核查节点 CIS 配置，**Kubescape** 与 **Polaris** 结合 NSA/CISA 框架与 RBAC 分析持续治理配置漂移。
3. **多云态势（CSPM）与资产图谱**：**Prowler** 提供覆盖 25+ 合规标准的自动化多云审计；**Steampipe** 与 **Powerpipe** 实现云 API 的实时 SQL 查询与合规大屏即代码；**Cloud Custodian** 驱动事件级自动修复，**Cartography** 依托 Neo4j 图谱揭示跨 IAM 攻击路径。
4. **eBPF 运行时防护与 AI 演进**：针对容器逃逸与零日攻击，**Falco** 确立了内核调用与云审计流检测标准，**Cilium Tetragon** 与 **Tracee** 实现内核态 `SIGKILL` 同步阻断与取证。配合 **Prowler MCP Server**，开源云安全正迈向 AI Agent 研判与自愈闭环。

## ⚡ 实操落地路线

1. 阶段一（开发与 PR 左移门禁）：在 Git Pre-commit 与 CI/CD 流水线集成 Checkov、Trivy 与 KubeLinter，对 Terraform、Helm Charts 及 Dockerfile 执行静态配置审计、SBOM 生成与硬编码凭据拦截，输出 SARIF 报告嵌入代码评审。
2. 阶段二（Kubernetes 动态准入护栏）：在集群 API Server 部署 Kyverno 或 OPA Gatekeeper 准入控制器，强制实施禁止特权容器、只读根文件系统、制品签名验签与新建 Namespace 默认 NetworkPolicy 自动下发。
3. 阶段三（集群 CIS 加固与 KSPM 巡检）：定期通过 kube-bench 核查控制平面与工作节点 CIS Kubernetes Benchmark 基线，并利用 Kubescape、Polaris 与 Popeye 持续审计 RBAC 越权链路、NSA/CISA 合规得分及运行时实际可达漏洞。
4. 阶段四（多云 CSPM 审计与攻击路径治理）：采用 Prowler 执行跨 AWS/GCP/Azure 多合规框架巡检，配合 Steampipe/Powerpipe 开展 SQL 实时资产查询、Cartography 构建 Neo4j 攻击路径图谱，并由 Cloud Custodian 对配置漂移执行事件级自动修复。
5. 阶段五（eBPF 运行时威胁防护与 AI 闭环）：在节点层部署 Falco、Cilium Tetragon 或 Tracee 实时监控内核系统调用与容器逃逸行为，执行高危告警、内核态 SIGKILL 联机阻断与入侵现场取证，并结合 Prowler MCP Server 辅助安全团队自动生成 IaC 修复补丁。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph ShiftLeft["1. 开发与 CI/CD 左移 (Build)"]
        IaC["Terraform / Helm / Dockerfile"] --> Checkov["Checkov / KICS (IaC 图谱扫描)"]
        IaC --> Trivy["Trivy / KubeLinter (漏洞与配置审计)"]
    end
    subgraph Admission["2. 集群准入与基线 (Deploy)"]
        Checkov --> Gate["Kyverno / OPA Gatekeeper (准入控制)"]
        Trivy --> Gate
        Gate --> K8s["Kubernetes 生产集群"]
        K8s --> KSPM["Kubescape / kube-bench / Polaris"]
    end
    subgraph CloudPosture["3. 多云态势与图谱 (CSPM)"]
        Cloud["AWS / GCP / Azure 环境"] --> Prowler["Prowler (多云合规审计)"]
        Cloud --> SQL["Steampipe + Powerpipe / CloudQuery"]
        Cloud --> Graph["Cartography (Neo4j 攻击路径图谱)"]
        Prowler --> AutoFix["Cloud Custodian / Prowler MCP (自动治理)"]
    end
    subgraph Runtime["4. 内核运行时防护 (Runtime eBPF)"]
        K8s --> Falco["Falco (eBPF 威胁检测告警)"]
        K8s --> Tetragon["Cilium Tetragon (内核态 SIGKILL 阻断)"]
        K8s --> Tracee["Tracee (行为追踪与容器取证)"]
    end
```

## 📚 精选索引表（共 21 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Prowler**](https://github.com/prowler-cloud/prowler) | 多云安全态势与合规审计 (CSPM) | `Security Tool` | 必看核心 | ⭐ 15.5k<br><sub>2026-12-29</sub> | 业界标杆级开源多云安全态势管理（CSPM）与合规审计工具，全面支持 AWS、GCP、Azure、Kubernetes、GitHub 与 M365 的自动化安全评估、加固核查与事件响应。<br><sub>💡 原生映射 CIS Benchmarks、NIST 800-53、ISO 27001、SOC 2、HIPAA、GDPR 等 25+ 权威合规框架；同时提供 CLI、Web 控制台（Prowl…</sub> | `pip install prowler && prowler aws（亦可通过 Docker 容器执行多云与 K8s 扫描）` |
| 2 | [**Kubescape**](https://github.com/kubescape/kubescape) | Kubernetes 安全态势与基线审计 (KSPM) | `Platform` | 必看核心 | ⭐ 12.1k<br><sub>2026-12-29</sub> | CNCF 孵化级开源 Kubernetes 安全态势管理（KSPM）全栈平台，覆盖开发阶段 YAML/Helm 扫描、运行态集群合规评分、RBAC 权限审计与运行时漏洞相关性分析。<br><sub>💡 内置 NSA/CISA 加固指南、MITRE ATT&CK® 与 CIS 框架；创新利用 eBPF 节点探针识别容器内实际加载的运行时软件包，精准剔除未加载组件的无效 CVE 告警噪音。</sub> | `kubescape scan framework nsa,mitre` |
| 3 | [**Falco**](https://github.com/falcosecurity/falco) | 容器与云原生运行时威胁检测 (Runtime Security) | `Security Tool` | 必看核心 | ⭐ 9.77k<br><sub>2026-12-21</sub> | CNCF 首个毕业级云原生运行时安全检测引擎，通过现代 eBPF 内核探针实时解析 Linux 系统调用，精准捕获容器内异常提权、反弹 Shell、敏感文件篡改与容器逃逸。<br><sub>💡 拥有云原生社区最完备的 YAML 运行时威胁规则库；通过插件体系将检测视野从主机内核拓展至 AWS CloudTrail、K8s Audit Logs、GitHub 与 Okta 审计流，…</sub> | `helm repo add falcosecurity https://falcosecurity.github.io/charts &&…` |
| 4 | [**Checkov**](https://github.com/bridgecrewio/checkov) | IaC 左移配置审计 (IaC Security) | `Security Tool` | 必看核心 | ⭐ 9.26k<br><sub>2026-12-28</sub> | 业界主流的基础设施即代码（IaC）静态安全分析工具，覆盖 Terraform、OpenTofu、CloudFormation、Kubernetes、Helm、Bicep、Dockerfile 与 CI/CD 流水线审计。<br><sub>💡 内置基于属性图的上下文关联扫描引擎（Graph-based Policies）与 1000+ 预置合规策略，可跨资源模块评估安全组、子网与 IAM 组合风险并输出标准 SARIF 报告。</sub> | `pip install checkov && checkov -d ./terraform --framework terraform` |
| 5 | [**Kyverno**](https://github.com/kyverno/kyverno) | 准入控制与策略即代码 (Policy-as-Code) | `Framework` | 必看核心 | ⭐ 8.48k<br><sub>2026-12-29</sub> | 专为 Kubernetes 原生架构设计的 CNCF 孵化级策略即代码引擎，无需学习额外领域语言，直接通过标准 Kubernetes YAML 资源定义准入控制与自动化治理规则。<br><sub>💡 全面支持 Validate（违规拦截/后台审计）、Mutate（自动注入安全上下文）、Generate（新命名空间自动生成默认隔离 NetworkPolicy）以及基于 Sigstore…</sub> | `helm repo add kyverno https://kyverno.github.io/kyverno/ && helm inst…` |
| 6 | [**kube-bench**](https://github.com/aquasecurity/kube-bench) | Kubernetes 安全态势与基线审计 (KSPM) | `Security Tool` | 必看核心 | ⭐ 8.33k<br><sub>2026-12-14</sub> | 基于 CIS Kubernetes Benchmark 官方基准构建的集群底层安全合规核查标准工具，通过声明式 YAML 测试集全面审计控制平面与工作节点主机安全配置。<br><sub>💡 自动识别 Kubernetes 版本及主流托管发行版（EKS、GKE、AKS、ACK、OpenShift、RKE2），深入核查 API Server 参数、etcd 加密、kubelet…</sub> | `kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-…` |
| 7 | [**Steampipe**](https://github.com/turbot/steampipe) | 多云安全态势与合规审计 (CSPM) | `Security Tool` | 必看核心 | ⭐ 8.05k<br><sub>2026-12-29</sub> | 基于 PostgreSQL 外部数据包装器（FDW）构建的云基础设施实时 SQL 查询引擎，支持安全工程师使用标准 SQL 跨多云 API 即时检索资产暴露面与配置缺陷。<br><sub>💡 支持 AWS、GCP、Azure、Kubernetes、Terraform、GitHub 等百余款官方插件；零预同步延迟实时拉取云端配置，把分散的异构云 API 转化为统一的关系型安全视图。</sub> | `steampipe plugin install aws kubernetes && steampipe query "select na…` |
| 8 | [**OWASP Kubernetes Top Ten**](https://github.com/OWASP/www-project-kubernetes-top-ten) | AI 安全辅助与权威指南 (MCP & Guides) | `Guide` | 必看核心 | ⭐ 624<br><sub>2026-11-18</sub> | OWASP 官方维护的 Kubernetes 十大核心安全风险分类体系与防御实践指南，帮助平台工程与安全团队确立集群加固优先级。<br><sub>💡 深度拆解不安全工作负载配置（K01）、供应链漏洞（K02）、过度宽松的 RBAC 权限（K03）、缺乏集中式策略强制（K04）与集群网络未隔离（K07）等十大高危场景及加固清单。</sub> | `在线查阅风险分类文档，作为企业 KSPM 扫描策略裁剪、架构威胁建模与防御审计演练的权威基准。` |
| 9 | [**Cloud Custodian**](https://github.com/cloud-custodian/cloud-custodian) | 多云安全态势与合规审计 (CSPM) | `Framework` | 强烈推荐 | ⭐ 6.13k<br><sub>2026-12-22</sub> | CNCF 孵化级多云安全治理与策略即代码（Policy-as-Code）执行框架，通过简洁的 YAML 规则定义多云实时合规策略、成本管控与自动化修复动作。<br><sub>💡 突破传统扫描器只读限制，原生支持挂载至 AWS CloudTrail/EventBridge 等无服务器函数触发器，实现公网 S3 存储桶、未加密磁盘等高危违规的秒级自动闭环处置。</sub> | `pip install c7n && custodian run --output-dir=./out policy.yml` |
| 10 | [**Tracee**](https://github.com/aquasecurity/tracee) | 容器与云原生运行时威胁检测 (Runtime Security) | `Security Tool` | 强烈推荐 | ⭐ 4.72k<br><sub>2026-12-24</sub> | 基于 eBPF 技术的 Linux 与容器运行时行为追踪、威胁特征检测及数字取证与事件响应（DFIR）开源引擎。<br><sub>💡 支持无文件内存执行攻击检测、动态库劫持发现，并具备独特的现场证据自动捕获（Capture Artifacts）能力，可将可疑网络包、执行二进制与篡改文件自动留存供安全团队溯源分析。</sub> | `helm repo add aqua https://aquasecurity.github.io/helm-charts/ && hel…` |
| 11 | [**OPA Gatekeeper**](https://github.com/open-policy-agent/gatekeeper) | 准入控制与策略即代码 (Policy-as-Code) | `Framework` | 强烈推荐 | ⭐ 4.32k<br><sub>2026-12-28</sub> | 依托 CNCF 毕业项目 Open Policy Agent (OPA) 构建的企业级 Kubernetes 准入策略控制器，通过 CRD 化的 ConstraintTemplate 与 Constraint 实施严格合规护栏。<br><sub>💡 基于高表达力的 Rego 语言与 External Data 机制，支持复杂跨资源上下文校验、动态变更（Mutation）、存量资源周期性合规审计以及 Kubernetes 原生 CEL…</sub> | `kubectl apply -f https://raw.githubusercontent.com/open-policy-agent/…` |
| 12 | [**Polaris**](https://github.com/FairwindsOps/polaris) | Kubernetes 安全态势与基线审计 (KSPM) | `Security Tool` | 强烈推荐 | ⭐ 3.41k<br><sub>2026-12-24</sub> | 集本地 CLI 静态检查、集群态势评分 Web 仪表盘与动态准入 Webhook 于一体的 Kubernetes 工作负载安全最佳实践审计工具。<br><sub>💡 从安全性、资源效率与高可用性三维量化评估工作负载健康分，支持使用标准 JSON Schema 定制企业专属合规策略并阻断不合规发布。</sub> | `polaris audit --audit-path ./deploy/ 或 polaris dashboard --port 8080` |
| 13 | [**Powerpipe**](https://github.com/turbot/powerpipe) | 多云安全态势与合规审计 (CSPM) | `Platform` | 强烈推荐 | ⭐ 528<br><sub>2026-12-27</sub> | 与 Steampipe、CloudQuery 深度协同的“仪表盘与合规基准即代码（Dashboards & Benchmarks as Code）”开源可视化与合规报告引擎。<br><sub>💡 使用 HCL 声明式定义安全态势大屏与自动化合规检查套件（Mods），官方 Hub 提供数千条预置 CIS、NIST、SOC 2 多云与 Kubernetes 合规基准查询。</sub> | `powerpipe mod install github.com/turbot/steampipe-mod-aws-compliance…` |
| 14 | [**Prowler MCP Server**](https://github.com/prowler-cloud/prowler/tree/master/mcp_server) | AI 安全辅助与权威指南 (MCP & Guides) | `MCP Server` | 前沿追踪 | ⭐ 15.5k<br><sub>2026-12-29</sub> | Prowler 官方推出的 Model Context Protocol (MCP) 服务端，让 AI 助手与安全智能体能够通过自然语言查询多云/K8s 安全态势、合规评估结果与告警详情。<br><sub>💡 打通 Prowler Cloud、自托管 Prowler App 与 Prowler Hub 合规知识库，支持安全工程师在 IDE 或 Agent 工作流中直接检索数百种修复指南并自动生成…</sub> | `docker run -i --rm -e PROWLER_API_KEY=<key> prowlercloud/prowler-mcp（…` |
| 15 | [**Cilium Tetragon**](https://github.com/cilium/tetragon) | 容器与云原生运行时威胁检测 (Runtime Security) | `Security Tool` | 前沿追踪 | ⭐ 5.37k<br><sub>2026-12-29</sub> | Cilium 生态旗下的超低开销 eBPF 安全可观测性与内核态实时联机阻断（Inline Enforcement）运行时防护引擎。<br><sub>💡 直接在 Linux 内核态完成 Kubernetes 身份感知（Pod/Namespace/Label）与事件过滤，大幅降低 CPU 开销；支持通过 TracingPolicy 在恶意系统…</sub> | `helm repo add cilium https://helm.cilium.io && helm install tetragon…` |
| 16 | [**Cartography**](https://github.com/cartography-cncf/cartography) | 多云安全态势与合规审计 (CSPM) | `Security Tool` | 前沿追踪 | ⭐ 4.25k<br><sub>2026-12-29</sub> | 原由 Lyft 开源并捐赠至 CNCF 的云资产关系与安全知识图谱工具，将多云资源、Kubernetes、IAM 身份与 SaaS 拓扑汇聚至 Neo4j 图数据库开展攻击路径分析。<br><sub>💡 擅长利用 Cypher 图查询挖掘跨系统的“有毒组合（Toxic Combinations）”与爆炸半径，如定位从公网暴露工作负载经 IAM Role 越权访问核心数据库的最短链路。</sub> | `pip install cartography && cartography --neo4j-uri bolt://localhost:7…` |
| 17 | [**CloudQuery**](https://github.com/cloudquery/cloudquery) | 多云安全态势与合规审计 (CSPM) | `Framework` | 进阶扩展 | ⭐ 6.60k<br><sub>2026-12-28</sub> | 基于 Go 语言构建的高性能开源云资产清单（CAI）ELT 框架，支持将 70+ 云平台与基础设施 API 配置标准化抽取至 PostgreSQL、DuckDB、BigQuery 等数据仓库。<br><sub>💡 采用高并发无状态流式同步插件架构，适合超大规模多账号云环境构建自研安全数据湖（Security Data Lake）与历史配置漂移追溯平台。</sub> | `cloudquery sync aws_to_postgresql.yml` |
| 18 | [**Popeye**](https://github.com/derailed/popeye) | Kubernetes 安全态势与基线审计 (KSPM) | `Security Tool` | 进阶扩展 | ⭐ 6.48k<br><sub>2025-12-08</sub> | 面向运行态 Kubernetes 集群的轻量级配置净化与风险巡检 CLI 工具，能够快速识别废弃关联资源、过度分配配额与潜在安全配置失误。<br><sub>💡 只读无侵入扫描 Pod、ServiceAccount、RBAC、NetworkPolicy 与端口映射错误，生成直观的等级评分报告（Sanitizer Score），常与 k9s 配合用于…</sub> | `popeye --all-namespaces --out html --output-file report.html` |
| 19 | [**KubeLinter**](https://github.com/stackrox/kube-linter) | IaC 左移配置审计 (IaC Security) | `Security Tool` | 进阶扩展 | ⭐ 3.54k<br><sub>2026-12-23</sub> | 由 StackRox（Red Hat）开源的 Kubernetes YAML 清单与 Helm Charts 专用轻量级静态安全与生产就绪度检查工具。<br><sub>💡 聚焦工作负载最小权限与生产可靠性（如禁止特权模式、强制只读根文件系统、非 Root 运行及资源配额检查），开箱即用且极易接入 Git Pre-commit 与 GitHub Actions。</sub> | `kube-linter lint ./k8s-manifests/` |
| 20 | [**KICS (Keeping Infrastructure as Code Secure)**](https://github.com/Checkmarx/kics) | IaC 左移配置审计 (IaC Security) | `Security Tool` | 进阶扩展 | ⭐ 2.77k<br><sub>2026-12-21</sub> | 由 Checkmarx 开源的高扩展性 IaC 静态安全漏洞与合规缺陷检测引擎，内置超过 2000 条基于 OPA Rego 编写的跨平台安全查询规则。<br><sub>💡 全面覆盖 Terraform、Kubernetes、Helm、CloudFormation、Ansible、Pulumi 与 OpenAPI 规范，自定义规则统一采用标准 Rego 语法，…</sub> | `docker run -t -v "$PWD":/path checkmarx/kics:latest scan -p /path -o…` |
| 21 | [**Awesome Kubernetes Security**](https://github.com/ksoclabs/awesome-kubernetes-security) | AI 安全辅助与权威指南 (MCP & Guides) | `Awesome List` | 进阶扩展 | ⭐ 968<br><sub>2023-12-15</sub> | 社区持续维护的 Kubernetes 安全全景精选资源索引库，分类收录了静态审计、准入控制、RBAC 可视化、供应链签名、运行时防护与合规演练资源。<br><sub>💡 系统整理了 CNCF 安全白皮书、NSA/CISA 加固手册、各大云厂商托管集群（EKS/GKE/AKS）专项加固实践及历史高危 Kubernetes CVE 防御文献。</sub> | `按构建期、部署期、运行期与合规框架目录在 GitHub 仓库中检索对应开源工具链与白皮书。` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] eBPF 运行时可达性分析（Runtime Reachability）：利用 eBPF 动态追踪容器内实际加载的内存组件与系统调用（如 Kubescape），将静态镜像与配置告警噪音裁剪 80% 以上。
- [ ] Kubernetes 原生 CEL（Common Expression Language）策略融合：ValidatingAdmissionPolicy 与 Kyverno、OPA Gatekeeper 深度协同，在保持声明式治理能力的同时大幅降低 Webhook 通信开销。
- [ ] Agentic Cloud SecOps 与 MCP 协议集成：以 Prowler MCP Server 为代表，多云安全态势工具正通过标准协议直连 AI 智能体，打通从违规根因研判到自动生成 Terraform 修复 PR 的自愈闭环。
- [ ] 开源安全知识图谱与有毒组合（Toxic Combinations）分析：依托 Cartography 等图引擎将公网暴露面、容器 CVE 与云上 IAM 权限链进行多跳图推理，定位高危横向移动路径。
- [ ] 内核态零信任联机阻断（Inline eBPF & BPF-LSM）：容器运行时防护正从异步旁路告警加速演进至 Cilium Tetragon 所代表的内核级进程同步阻断与工作负载微隔离。
- [ ] AI 算力集群与模型基础设施态势管理（AI-SPM）：针对 Kubernetes GPU 调度集群、对象存储模型权重桶及推理 API 网关的专项开源审计规则集正在快速成型。

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
