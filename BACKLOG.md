# 📥 未来更新留空区与定时发现池 — Awesome AI Cybersecurity, Bug Bounty, AppSec & LLM Security

[← 返回 README](README.md) · [📋 全量索引表](INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/)

> 最后同步时间：`2026-12-29`。本文件用于集中管理后续新增条目、各方向追踪清单以及每周 GitHub Actions 自动发现的新项目候选。

## 1. 顶层预留主题槽位（Reserved Slots）

| 槽位 ID | 目标分类 | 预留扩展方向 | 当前状态 | 说明 |
| :--- | :--- | :--- | :-: | :--- |
| `SEC-01` | `llm-redteaming-scanners` | MCP Server 权限越界、工具投毒 (Tool Poisoning) 自动安全扫描器 | 🟡 待补充 | 追踪 2026+ Agent 生态最前沿的 MCP 安全审计工具 |
| `SEC-02` | `bug-bounty-platforms-guides` | 公开高额赏金漏洞报告 (Disclosed Reports) 分类学习索引 | 🟡 待补充 | 提炼真实业务逻辑漏洞挖掘思维 |

## 2. 定时巡检自动发现候选池（Auto-Discovered Inbox）

> 🟢 当前候选池为空。每周一定时工作流（或手动运行 `scheduled-update.yml`）会自动将新发现的高星项目填充到此处与 `data/pending_inbox.json`。

## 3. 手动快速录入模板（复制到 `data/catalog.json` 对应分类后运行 `python scripts/render_docs.py`）

```json
{
  "id": "custom-01",
  "name": "待补充项目或文章名称",
  "url": "https://github.com/owner/repo",
  "github_repo": "owner/repo",
  "category_id": "recon-attack-surface",
  "category_title": "外部攻击面管理 (EASM) 与自动化资产侦察工具链",
  "subcategory": "子分类名",
  "resource_type": "GitHub Repo",
  "summary": "一句话清晰说明核心价值与适用场景",
  "highlights": "关键亮点或实测指标",
  "tags": [
    "Tag1",
    "Tag2"
  ],
  "author_or_org": "作者或机构",
  "year_or_status": "2026",
  "install_or_usage": "可选安装命令或入口",
  "recommended_level": "强烈推荐"
}
```

## 4. 12 大分类细分追踪清单（Watchlist）

### 01. 外部攻击面管理 (EASM) 与自动化资产侦察工具链

- [ ] AI Agent 与 MCP 原生侦察编排：基于 Model Context Protocol (MCP) 将 Shodan、Censys 与 ProjectDiscovery 工具链无缝接入大模型安全智能体，实现自然语言驱动的暴露面假设验证与资产关联推理。
- [ ] 从 EASM 向持续威胁暴露面管理 (CTEM) 演进：新一代开源平台（如 Open-ASM）正将外部资产发现与漏洞可达性验证、攻击路径图谱及业务风险优先级评分深度融合。
- [ ] 云原生与临时性影子资产实时捕获：针对 Serverless 函数、多云存储桶、CI/CD 临时预览环境（Preview URLs）及 CDN 悬挂记录的准实时证书透明度流（CT Log Streaming）监听技术。
- [ ] 现代 API 与 GraphQL/gRPC 隐式攻击面测绘：结合前端 JS Bundle 静态分析与动态无头渲染，自动化还原未文档化的微服务 API 端点与 Schema 结构。
- [ ] IPv6 双栈空间测绘与目标地址预测算法：基于前缀熵分析与生成式种子扩展模型的 IPv6 活跃资产探测技术，突破传统遍历扫描在 128 位地址空间下的性能瓶颈。
- [ ] 加密资产清单（CBOM）与后量子迁移审计：利用 TLS 深度探针自动化盘点公网证书链、密钥算法与密码套件，支撑企业零信任网关演进与后量子密码（PQC）合规改造。

### 02. Web 与 API 安全扫描、模板化检测与授权 Fuzzing

- [ ] AI Agent 与 MCP 接口动态安全评估：面向 Model Context Protocol (MCP) 与 LLM 工具端点的自动化 DAST（如 OWASP ZAP MCP 扫描流水线与 Akto AI/MCP 检测）正快速普及。
- [ ] LLM 语义增强的有状态越权（BOLA/BFLA）Fuzzing：将大模型业务字段语义推理与 Schemathesis、RESTler 状态机结合，突破传统模糊测试难以自动发现跨租户逻辑越权的瓶颈。
- [ ] 基于 eBPF 与旁路流量镜像的影子 API 持续发现：在云原生网关与服务网格侧无侵入重建未文档化的 Shadow API 契约，并自动联动增量契约 Fuzzing。
- [ ] Rust 高性能安全底座普及化：以 Caido、feroxbuster、x8 为代表的低内存开销、高并发 Rust 工具链持续重塑交互式代理与大规模内容发现生态。
- [ ] Detection-as-Code 与负向契约测试极速左移：自定义 Nuclei 业务规则与 CATS/Schemathesis 负向测试深度嵌入 Pull Request 门禁，在合并前阻断接口契约退化。
- [ ] GraphQL 联邦子图（Federation）与多协议混合 Fuzzing：针对 GraphQL 联邦网关路由信任边界、WebSocket 订阅流及 gRPC-Web 接口的跨协议模糊测试能力持续演进。

### 03. 代码密钥泄露检测、供应链依赖审计与 SBOM 安全

- [ ] AI Coding 与 MCP 供应链安全审计：针对 MCP Server 配置文件硬编码凭证、工具描述提示词投毒（Tool Poisoning）及 AI 生成幻觉包名劫持（Slopsquatting）的自动化阻断机制。
- [ ] 密钥扫描的爆炸半径测绘与闭环自愈：以 MongoDB Kingfisher 等工具为代表，从单纯识别泄露字符串升级为自动探测云端 IAM 权限范围并联动 API 一键轮换或吊销。
- [ ] CI/CD 构建管道自身防投毒加固：吸取第三方 GitHub Actions 标签篡改与内存凭证窃取事件教训，全面推行不可变 Commit SHA 锁定与 zizmor 静态工作流审计。
- [ ] 基于可达性分析（Reachability）与 OpenVEX 的智能降噪：结合调用图静态分析与 VEX 声明剔除未被实际调用的传递依赖漏洞，将安全团队从海量无效 CVE 告警中解放。
- [ ] 无密钥密码学签名与 SLSA Build L3+ 普及：依托 OIDC 身份联邦（Sigstore Cosign）与隔离构建环境生成不可伪造的溯源证明（Provenance），在生产集群准入控制阶段强制验签。
- [ ] 跨生态软件包行为基线与二进制反演：在合并新版本依赖前利用 Malcontent、GuardDog 与 Capslock 对比历史版本的系统调用与网络外联能力突变，提前拦截维护者账号被盗投毒。

### 04. 静态代码安全审计 (SAST)、污点分析与漏洞规则库

- [ ] 神经符号融合审计（Neuro-Symbolic SAST）：利用 LLM 自动推断复杂第三方框架的 Source/Sink/Sanitizer 污点摘要，结合 CodeQL/Joern 形式化数据流引擎实现低误报 0-day 与业务逻辑漏洞挖掘。
- [ ] AI 编码智能体实时护栏（Agentic SAST via MCP）：通过 Semgrep MCP、CodeQL 开发 MCP 等协议将增量静态扫描嵌入 Cursor、Claude Code 等智能体生成闭环，从“提交后拦截”左移至“落盘前自愈”。
- [ ] 开源 SAST 引擎与规则许可演进：跟踪 Opengrep 社区联盟生态及主流商业开源引擎在规则库许可证（如 LGPL 与商业限制性规则协议）上的分化与兼容标准。
- [ ] 跨语言统一中间表示（Unified IR / UAST / CPG）：关注蚂蚁 YASA UAST 与多语言 CPG 在微服务跨语言 RPC 调用、前后端全链路污点贯通分析上的工程突破。
- [ ] 可达性驱动的 SAST + SCA 联动降噪：结合调用图（Call Graph）与全局污点可达性分析，验证第三方依赖漏洞（CVE）在主业务代码路径中是否真实可触发。
- [ ] 基于 SARIF 的多引擎融合与自动化补丁验证：统一汇聚多扫描器 SARIF 结果，通过回归静态验证闭环校验 AI 自动生成的漏洞修复补丁（Auto-Remediation）是否真正阻断污点流。

### 05. AI 驱动自动化代码审计、安全运营与授权测试 Agents

- [ ] DARPA AIxCC 开源网络推理系统（CRS）向企业级 CI/CD 常态化增量审计与低成本本地推理的轻量化演进
- [ ] 具备“猎洞 Agent + 独立反证（Disprover）Agent”双盲博弈机制的低误报源码与智能合约审计流水线
- [ ] Security MCP Server 与 Agent Skills 的权限最小化沙箱、运行时行为审计及防工具投毒标准（如 OWASP Agentic Top 10 防护）
- [ ] 结合符号执行、污点追踪（CodeQL/Tree-sitter）与长上下文推理模型的跨微服务/多语言全链路零日漏洞挖掘
- [ ] 面向云原生与混合云 SOC 的开源本地大模型告警自动降噪、攻击链重构与可解释性工单剧本（Playbook-as-Code）
- [ ] 机器可执行安全公告（Agent-Executable Security Advisories）与自动化无损补丁回归验证生态

### 06. 云原生安全态势 (CSPM)、Kubernetes 与 IaC 配置审计

- [ ] eBPF 运行时可达性分析（Runtime Reachability）：利用 eBPF 动态追踪容器内实际加载的内存组件与系统调用（如 Kubescape），将静态镜像与配置告警噪音裁剪 80% 以上。
- [ ] Kubernetes 原生 CEL（Common Expression Language）策略融合：ValidatingAdmissionPolicy 与 Kyverno、OPA Gatekeeper 深度协同，在保持声明式治理能力的同时大幅降低 Webhook 通信开销。
- [ ] Agentic Cloud SecOps 与 MCP 协议集成：以 Prowler MCP Server 为代表，多云安全态势工具正通过标准协议直连 AI 智能体，打通从违规根因研判到自动生成 Terraform 修复 PR 的自愈闭环。
- [ ] 开源安全知识图谱与有毒组合（Toxic Combinations）分析：依托 Cartography 等图引擎将公网暴露面、容器 CVE 与云上 IAM 权限链进行多跳图推理，定位高危横向移动路径。
- [ ] 内核态零信任联机阻断（Inline eBPF & BPF-LSM）：容器运行时防护正从异步旁路告警加速演进至 Cilium Tetragon 所代表的内核级进程同步阻断与工作负载微隔离。
- [ ] AI 算力集群与模型基础设施态势管理（AI-SPM）：针对 Kubernetes GPU 调度集群、对象存储模型权重桶及推理 API 网关的专项开源审计规则集正在快速成型。

### 07. 大模型与 Agent 安全评测、OWASP LLM Top 10 与红队扫描

- [ ] MCP 与 A2A（Agent-to-Agent）跨智能体通信协议的零信任鉴权、动态权限边界审计与自动化工具投毒拦截标准
- [ ] 针对多模态大模型（VLM/音频/视频流）跨模态隐写提示词注入与视觉越狱的自动化白帽评测基准
- [ ] 面向长周期自主智能体持久化记忆投毒（Memory & RAG Context Poisoning）的溯源检测与清洗工具链
- [ ] 基于形式化验证与指令层级隔离（Instruction Hierarchy）的硬件/系统级防提示词劫持架构
- [ ] 欧盟 AI 法案（EU AI Act）、NIST AI RMF 与 OWASP Agentic Top 10 在 CI/CD 流水线中的自动化合规策略即代码（Policy-as-Code）引擎
- [ ] 针对 AI 编码助手与沙盒执行环境的供应链投毒（如包名幻觉抢注 Slopsquatting 与恶意 Agent Skills）静态与动态联合扫描器

### 08. 大模型运行时防火墙、输入输出护栏与注入防御

- [ ] 确定性控制流与能力安全架构（如 Google CaMeL 与 Code-Then-Execute 模式）向主流 Agent 编排框架（LangGraph、OpenAI Agents SDK 等）的原生下沉与标准化集成
- [ ] Model Context Protocol (MCP) 与跨智能体通信（A2A）场景下的实时零信任协议防火墙演进，重点防御动态工具投毒（Tool Poisoning）、跨源工具遮蔽与 Rug-Pull 供应链篡改
- [ ] 面向多步自主推理智能体的思维链（Chain-of-Thought）实时对齐审计技术（如 LlamaFirewall AlignmentCheck），在工具动作实际触发前精准识别隐蔽的目标劫持（Goal Hijacking）
- [ ] 基座大模型原生指令层级（Instruction Hierarchy）与抗注入偏好对齐技术（如 Meta SecAlign 与结构化通道微调 StruQ）在开源权重模型中的普及度与鲁棒性突破
- [ ] 早期知名独立开源扫描工具（如 Protect AI 旗下的 LLM Guard 与 Rebuff）被商业安全巨头并购归档后，企业自托管基础设施向 LlamaFirewall、Any-Guardrail 等新一代活跃社区生态的平滑迁移实践
- [ ] 超低延迟（亚 10ms 级）多语种/多模态提示词注入检测小模型演进，解决图文隐写注入与超长上下文 RAG 场景下的高并发网关吞吐瓶颈

### 09. 全球漏洞赏金平台 (HackerOne/Bugcrowd)、公开报告库与实战手册

- [ ] AI 与大模型专项赏金赛道（如 Google AI VRP、Microsoft AI Bug Bounty）：围绕提示词注入跨租户越权、智能体工具调用劫持与模型沙箱逃逸的新型奖励规则演进
- [ ] 安全港（Safe Harbor）与 RFC 9116 (security.txt) 自动化普及：企业机器可读漏洞披露策略与白帽法律免责保护条款的全球标准化进程
- [ ] 智能化漏洞分诊（AI-Assisted Triage）与防滥用治理：各大赏金平台利用大模型辅助 PoC 复现核验、重复报告去重及低质生成式垃圾报告拦截机制
- [ ] 持续渗透测试即服务（PTaaS）与众测赏金融合：HackerOne、Bugcrowd、Intigriti 将合规审计（ISO 27001/SOC2）与按效付费赏金池深度打通的商业模式演进
- [ ] 跨链基础设施与零知识证明（ZK）高额赏金：Immunefi 等平台针对 L2 Rollup、跨链桥形式化验证盲区与密码学原语漏洞的超百万美元级悬赏机制
- [ ] 协同漏洞挖掘（Collaboration & Split Bounty）与实时结对猎洞生态：跨地域领域专家（如云原生架构 + 业务逻辑审计）联合提交复杂攻击链（Exploit Chain）的分账机制

### 10. 开源 WAF、SIEM 威胁检测、蜜罐与应急响应 (DFIR)

- [ ] MCP 赋能的自治型 SOC 智能体（Agentic SOC）：基于 Model Context Protocol (MCP) 将 Wazuh、Velociraptor、OpenCTI 与大语言模型连接，实现自然语言驱动的 VQL 取证查询生成、一阶告警自动研判与误报降噪。
- [ ] eBPF 零侵入全栈运行时观测与阻断：以 Falco 等基于 Linux eBPF 的内核级安全探针替代传统高开销内核模块，在云原生容器与微服务架构下实现系统调用、网络套接字与进程血缘的实时感知。
- [ ] Rust 重构高性能蓝队基础设施浪潮：继 VirusTotal 推出 YARA-X、Yamato Security 推出 Hayabusa 之后，日志解析、规则匹配与取证引擎加速向 Rust 迁移，消除解析器内存安全隐患并带来十倍级吞吐提升。
- [ ] 语义分析引擎与本地 AI 结合的下一代开源 WAF：从传统正则表达式特征匹配全面转向 AST 语法树语义分析（如 SafeLine）与 API 行为基线建模，有效对抗多态编码绕过与自动化业务逻辑滥用。
- [ ] Detection-as-Code（检测即代码）持续验证流水线：依托 Sigma、pySigma 与自动化攻击模拟，在 Git CI/CD 流水线中实现威胁检测规则的语法校验、跨 SIEM 引擎自动编译发布与检出率回归测试。
- [ ] 大模型驱动的自适应高交互欺骗蜜罐（Adaptive AI Honeypots）：利用轻量级推理模型动态生成逼真的 Shell 交互输出、诱饵凭据与虚假内部业务接口，大幅延长攻击者驻留时间以捕获完整 TTPs 链条。

### 11. 安全合规自动化 (SOC 2 / ISO 27001 / 等保) 与开源 GRC

- [ ] MCP 原生 GRC 智能体协同：以 Probo MCP 与 Claude GRC Skills 为代表，AI Agent 直接连接代码仓、云平台与 GRC 台账执行实时差距分析（Gap Analysis）与证据闭环。
- [ ] NIST OSCAL 机器可读审计普及：监管机构与第三方审计所加速采纳 OSCAL（JSON/YAML）标准格式交换系统安全计划（SSP）与评估结果，终结静态 PDF/Excel 手工迎审。
- [ ] 隐私优先的本地 RAG 安全问卷应答：基于 BYOK（自带密钥）与本地开源大模型（Ollama）构建绑定精确证据引用的自动应答流水线，彻底消除问卷填写中的模型幻觉与架构泄密风险。
- [ ] 中外双轨合规单点取证（Cross-walking）：出海企业利用统一开源控制矩阵，将一次底层技术控制（如日志留存、MFA、CIS 基线）同时映射至 SOC 2、ISO 27001、GDPR 与国内等保 2.0（GB/T 22239）。
- [ ] AI 系统治理标准（ISO/IEC 42001 & CSA AI-CAIQ）自动化：开源 GRC 平台快速内置大模型供应链评估、提示词注入防护审计与 AI 数据合规控制集。
- [ ] 交互式开源信任中心（Self-Hosted Trust Center）标配化：通过 NDA 自动签署门禁与实时合规状态徽章向大客户自助分发审计报告，从源头削减 60% 以上的人工安全问卷体量。

### 12. 网络安全、AppSec、LLM 安全与 Bug Bounty 顶级合集

- [ ] 多智能体（Multi-Agent）与 MCP 协议安全治理：跨 Agent 信任边界隔离、工具投毒（Tool Poisoning）检测与运行时动态权限最小化机制。
- [ ] 自动化 AI 红蓝对抗与连续护栏评测（LLMSecOps）：结合 MITRE ATLAS 对抗矩阵在 CI/CD 流水线中实现提示词注入与敏感数据防泄漏的自动化回归压测。
- [ ] 威胁检测工程代码化（Detection-as-Code）：基于 MITRE ATT&CK STIX 结构化数据实现威胁覆盖率量化映射与跨平台 SIEM/EDR 规则自动编排。
- [ ] 标准化漏洞披露与白帽安全港普及：依托 RFC 9116（security.txt）与 Disclose.io 结构化协议库推动企业建立清晰免责边界与自动化授权资产同步机制。
- [ ] 从 SBOM 向 AI-BOM 演进的供应链安全审计：覆盖开源代码依赖、预训练模型权重、RAG 知识库数据源及微调管线的全生命周期完整性校验。
- [ ] 非人类身份（NHI）与多云悬空资产治理：针对微服务令牌、Agent API 凭证及失效云 DNS 解析记录的持续攻击面收敛技术。
