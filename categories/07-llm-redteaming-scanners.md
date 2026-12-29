# 07. 大模型与 Agent 安全评测、OWASP LLM Top 10 与红队扫描

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/#cat=llm-redteaming-scanners) · [📥 待补充留空区](../BACKLOG.md)

> 面向大模型（LLM）与自主智能体（Agent/MCP）生态的权威开源红队评测、OWASP Top 10 合规标准、提示词注入与数据泄露漏洞扫描及运行时护栏防御工具全集，覆盖从基座模型探测、RAG/应用层自适应渗透审计到 MCP 工具投毒治理的完整白帽防御生命周期。

**本专题统计**：收录 **20** 条精选资源 ｜ GitHub 累计 **83,270** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、技术演进与威胁全景：从单模型越狱到 Agentic 供应链风险
随着企业级 AI 架构从静态对话模型演进为具备自主规划、RAG 检索与工具执行能力的多智能体（Multi-Agent）系统，攻击面已从早期的单轮越狱（Jailbreak）全面扩展至**间接提示词注入（Indirect Prompt Injection）**、**敏感数据外泄（PII/凭证泄露）**以及**模型上下文协议（MCP）工具投毒（Tool Poisoning & Rug Pulls）**。以 **OWASP Top 10 for LLM Applications**、**OWASP Agentic Top 10** 与 **MITRE ATLAS** 为代表的国际安全标准，构建了覆盖模型层、编排层与插件供应链的防御合规基线。

### 二、开源红队与安全评测工具矩阵选型
当前主流白帽授权评测生态已分化出四大互补技术栈：
1. **模型层广谱漏洞扫描**：以 **NVIDIA Garak**（被誉为“大模型领域的 Nmap”）为代表，提供上百种开箱即用的静态与编码绕过探针，适合快速摸底基座模型与推理端点的安全基线。
2. **多轮自适应攻击编排与 CI/CD 回归**：**Microsoft PyRIT** 面向专业安全研究员提供可编程多轮诱导（如 Crescendo、TAP）编排原语；而 **Promptfoo Redteam**、**Giskard** 与 **DeepTeam** 则聚焦应用层、RAG 与业务权限边界（BOLA/BFLA），支持声明式 YAML 配置无缝接入 DevSecOps 流水线并自动对齐 OWASP 合规报告。
3. **MCP 工具审计与 Agent 动态基准**：针对新兴的 MCP 协议与工具调用风险，**Invariant Labs MCP-Scan** 与 **Cisco MCP Scanner** 提供了工具描述投毒扫描、哈希钉扎防篡改（Pinning）与运行时流量代理；**AgentDojo** 与 **CyberSecEval (PurpleLlama)** 则在沙盒环境中量化评估智能体抗劫持能力与代码生成安全性。
4. **运行时护栏闭环**：红队扫描发现的脆弱点最终需通过 **Protect AI LLM Guard** 与 **NVIDIA NeMo Guardrails** 转化为低延迟的输入输出实时拦截策略，构建“评测发现—策略加固—持续回归”的纵深防御体系。

## ⚡ 实操落地路线

1. 阶段一：威胁建模与合规对齐 —— 依据 OWASP LLM Top 10、OWASP Agentic Top 10 与 MITRE ATLAS 梳理目标系统的不可信数据入口、RAG 检索边界及 Agent 工具调用权限清单。
2. 阶段二：基座模型与推理端点安全摸底 —— 在合法授权测试环境中使用 NVIDIA Garak 与 Meta CyberSecEval (PurpleLlama) 执行广谱漏洞探测，量化评估基础拒绝鲁棒性、编码绕过风险与不安全代码生成率。
3. 阶段三：MCP 插件与供应链静态/动态审计 —— 使用 Invariant Labs MCP-Scan 与 Cisco MCP Scanner 并对照 SlowMist 清单扫描所有接入的 MCP Server，锁定工具描述哈希（Pinning）以阻断工具投毒与 Rug Pull 篡改。
4. 阶段四：应用层多轮红队演练与越权测试 —— 借助 Microsoft PyRIT 与 DeepTeam 开展多轮自适应对抗模拟，并将 Promptfoo Redteam 或 Giskard 嵌入 CI/CD 流水线，持续测试 RAG 间接注入与工具 BOLA/BFLA 越权缺陷。
5. 阶段五：运行时护栏加固与闭环回归 —— 基于红队报告部署 Protect AI LLM Guard 与 NVIDIA NeMo Guardrails 实时过滤输入输出（并通过 Lakera PINT 校准误报率），每次提示词或模型迭代后自动触发红队门禁复测。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    A["威胁建模与标准基线 (OWASP LLM/Agentic Top 10 & MITRE ATLAS)"] --> B["基座与端点漏洞扫描 (NVIDIA Garak / CyberSecEval)"]
    A --> C["应用层与多轮自适应红队 (Microsoft PyRIT / Promptfoo / DeepTeam)"]
    A --> D["Agent与MCP供应链审计 (MCP-Scan / Cisco MCP Scanner / AgentDojo)"]
    B --> E["脆弱性度量与合规映射报告"]
    C --> E
    D --> E
    E --> F["运行时护栏加固与持续回归 (LLM Guard / NeMo Guardrails)"]
    F -.->|"CI/CD 闭环验证"| C
```

## 📚 精选索引表（共 20 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Promptfoo Redteam**](https://github.com/promptfoo/promptfoo) | 自动化红队与漏洞扫描器 | `Security Tool` | 必看核心 | ⭐ 29.0k<br><sub>2026-12-28</sub> | 开发者友好的声明式大模型应用评估与自动化红队回归门禁工具，支持本地化配置驱动测试，帮助研发与安全团队在 CI/CD 部署前拦截提示词注入与代理越权缺陷。<br><sub>💡 聚焦应用包装层、RAG 管道与 Agent 工具调用的业务逻辑模糊测试（涵盖 BOLA/BFLA 越权、间接注入与数据外泄），内置一键式 OWASP LLM Top 10、OWASP Ag…</sub> | `npx promptfoo@latest redteam setup && npx promptfoo@latest redteam run` |
| 2 | [**NVIDIA Garak**](https://github.com/NVIDIA/garak) | 自动化红队与漏洞扫描器 | `Security Tool` | 必看核心 | ⭐ 13.7k<br><sub>2026-12-22</sub> | 由 NVIDIA 主导维护的生成式 AI 红队评估与自动化漏洞扫描工具包（Generative AI Red-teaming & Assessment Kit），专为合法授权的基座模型与推理端点广谱安全基线摸底设计。<br><sub>💡 被业界誉为“大模型领域的 Nmap”，内置 100+ 探测模块与数千条测试载荷，全面覆盖提示词注入、编码绕过、PII 数据泄露、毒性输出及包名幻觉（Package Hallucinatio…</sub> | `python3 -m pip install -U garak && python3 -m garak --model_type olla…` |
| 3 | [**Microsoft PyRIT**](https://github.com/microsoft/PyRIT) | 自动化红队与漏洞扫描器 | `Framework` | 必看核心 | ⭐ 5.48k<br><sub>2026-12-29</sub> | 微软 AI 红队开源的 Python 风险识别工具框架（Python Risk Identification Tool），面向安全架构师与白帽研究人员提供可编程、多轮自适应对话攻击模拟与风险量化评估能力。<br><sub>💡 原 Azure/PyRIT 升级迁移至 microsoft/PyRIT；提供高度可组合的 Orchestrator（支持 Crescendo、TAP 等多轮自适应诱导策略）、Convert…</sub> | `pip install pyrit && pyrit_scan --help` |
| 4 | [**MCP-Scan (Invariant Labs)**](https://github.com/snyk/agent-scan) | MCP 工具投毒审计与 Agent 安全扫描 | `Security Tool` | 必看核心 | ⭐ 3.41k<br><sub>2026-12-28</sub> | 专门针对模型上下文协议（Model Context Protocol, MCP）生态打造的首选开源安全扫描与运行时防护审计工具，精准识别 Claude、Cursor 等客户端 MCP 配置中的工具描述提示词注入与工具投毒漏洞。<br><sub>💡 支持被动静态配置扫描（mcp-scan scan）与主动运行时流量代理（mcp-scan proxy）双模式；首创工具定义哈希钉扎（Tool Pinning）以防御服务端静默篡改工具行为的…</sub> | `uvx mcp-scan@latest scan --local-only` |
| 5 | [**OWASP Top 10 for LLM Applications**](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10) | 权威风险标准与威胁情报框架 | `Guide` | 必看核心 | ⭐ 215<br><sub>2026-08-27</sub> | 全球企业构建大模型安全审计体系、威胁建模与合规验收的黄金行业基准仓库，汇集了数百名安全专家对生成式 AI 应用核心脆弱点及工程缓解措施的权威共识。<br><sub>💡 由原 OWASP/www-project-top-10-for-large-language-model-applications 演进升级的当前活跃官方主仓库；系统定义了提示词注入（LL…</sub> | `git clone https://github.com/GenAI-Security-Project/GenAI-LLM-Top10.g…` |
| 6 | [**OWASP GenAI & Agentic Security Project Portal**](https://genai.owasp.org/) | 权威风险标准与威胁情报框架 | `Platform` | 必看核心 | —<br><sub>2024-2026 官方门户</sub> | OWASP 生成式 AI 与自主智能体安全项目的官方门户平台，提供跨行业的大模型红队评估指南、Agentic AI 安全风险分类法、CISO 治理清单及事件响应手册。<br><sub>💡 全面发布 OWASP Top 10 for Agentic Applications（涵盖 ASI01 智能体目标劫持、ASI02 工具滥用、ASI04 代理供应链脆弱性、ASI06 记忆…</sub> | `通过浏览器访问 https://genai.owasp.org/ 获取官方 PDF 审计手册与威胁矩阵` |
| 7 | [**NVIDIA NeMo Guardrails**](https://github.com/NVIDIA-NeMo/Guardrails) | 运行时防护栏与安全知识目录 | `Framework` | 强烈推荐 | ⭐ 7.90k<br><sub>2026-12-29</sub> | NVIDIA 开源的可编程大模型运行时行为与安全护栏框架，帮助企业为对话式 AI 与自主 Agent 添加可控的安全策略边界、事实核查与合规过滤机制。<br><sub>💡 采用领域特定语言 Colang 与 Python 声明式定义输入轨（Input Rails）、对话轨、检索轨与输出轨，支持越狱启发式拦截、话题边界锁定、第三方工具安全调用审批及与 Lang…</sub> | `pip install nemoguardrails && nemoguardrails --help` |
| 8 | [**Giskard Open-Source Scanner**](https://github.com/Giskard-AI/giskard-oss) | 自动化红队与漏洞扫描器 | `Security Tool` | 强烈推荐 | ⭐ 6.04k<br><sub>2026-12-29</sub> | 面向大模型应用、AI Agent 与机器学习管道的开源质量与安全漏洞扫描库，专注于上线前的自动化弱点发现与威胁模型驱动的安全回归验证。<br><sub>💡 自动探测大模型与 RAG 系统的提示词注入、敏感数据泄露、幻觉偏见及多轮业务规则绕过漏洞，支持自动生成贴合业务上下文的对抗测试用例并与 Pytest 测试套件无缝衔接。</sub> | `pip install "giskard[llm]"` |
| 9 | [**Inspect AI**](https://github.com/UKGovernmentBEIS/inspect_ai) | 大模型安全评测基准与越狱鲁棒性测试 | `Framework` | 强烈推荐 | ⭐ 3.71k<br><sub>2026-12-29</sub> | 英国人工智能安全研究所（UK AISI）开源的通用大模型前沿安全能力、网络安全风险与智能体鲁棒性自动化评估框架，是国家级与企业级模型安全审计的核心基础设施。<br><sub>💡 内置完善的 Docker/K8s 代码执行沙盒隔离、多轮智能体工具调用编排、模型自动阅卷评分（Model-Graded Scoring）与可视化日志追踪器，配套 inspect_evals…</sub> | `pip install inspect-ai && inspect eval --help` |
| 10 | [**Protect AI LLM Guard**](https://github.com/protectai/llm-guard) | 运行时防护栏与安全知识目录 | `Security Tool` | 强烈推荐 | ⭐ 3.23k<br><sub>2026-07-08</sub> | Protect AI 开源的生产级大模型输入输出实时安全防护工具包，可将红队评测发现的注入与数据外泄风险直接转化为线上应用网关层的高性能拦截护栏。<br><sub>💡 提供超过 30 种模块化输入与输出扫描器，涵盖实时提示词注入拦截、API 密钥/Secrets 泄露阻断、PII 自动脱敏与匿名化、恶意 URL 过滤及事实一致性校验，支持以独立低延迟 R…</sub> | `pip install llm-guard` |
| 11 | [**DeepTeam**](https://github.com/confident-ai/deepteam) | 自动化红队与漏洞扫描器 | `Framework` | 强烈推荐 | ⭐ 3.18k<br><sub>2026-12-10</sub> | 由知名评测框架 DeepEval 团队（Confident AI）推出的开源大模型红队渗透评测框架，专注于无数据集依赖的动态对抗载荷生成与 RAG/Agent 系统压力测试。<br><sub>💡 无需预先准备静态测试集即可动态生成对抗攻击，覆盖 50+ 种漏洞类别（含 OWASP LLM Top 10、代理目标窃取、PII 泄露与越权工具编排）以及 20+ 种单轮与多轮树状推理测试…</sub> | `pip install deepteam && deepteam run config.yaml` |
| 12 | [**AgentDojo**](https://github.com/ethz-spylab/agentdojo) | MCP 工具投毒审计与 Agent 安全扫描 | `Framework` | 强烈推荐 | ⭐ 1.20k<br><sub>2026-06-02</sub> | 苏黎世联邦理工学院（ETH Zurich）开源的 AI Agent 工具调用安全与间接提示词注入攻防动态评估框架，已被 UK AISI Inspect 等国际权威评测体系采纳集成。<br><sub>💡 构建了涵盖网银操作、邮件处理、差旅预订与工作区协作等真实多工具交互沙盒环境，支持在不可信外部数据流中动态评测智能体遭受间接提示词注入劫持的成功率，并内置多种前沿防御机制对比基线。</sub> | `pip install agentdojo` |
| 13 | [**SlowMist MCP Security Checklist**](https://github.com/slowmist/MCP-Security-Checklist) | MCP 工具投毒审计与 Agent 安全扫描 | `Guide` | 强烈推荐 | ⭐ 834<br><sub>2025-04-28</sub> | 知名安全审计机构慢雾科技开源的 MCP 工具生态安全核查清单与架构加固指南，助力研发团队与高安全要求组织规范审计 AI Agent 插件集成风险。<br><sub>💡 系统梳理了 MCP 插件命名空间冲突防御、本地敏感凭证与明文 API Key 隔离、困惑副手（Confused Deputy）权限提升缓解、宿主沙盒化边界及第三方 MCP Server 数…</sub> | `git clone https://github.com/slowmist/MCP-Security-Checklist.git` |
| 14 | [**MITRE ATLAS Data**](https://github.com/mitre-atlas/atlas-data) | 权威风险标准与威胁情报框架 | `Data/API` | 强烈推荐 | ⭐ 227<br><sub>2026-12-23</sub> | MITRE ATLAS（人工智能系统对抗威胁全景矩阵）官方机器可读威胁知识库，对标 MITRE ATT&CK 体系为大模型红蓝对抗演练与安全运营提供标准化战术分类数据。<br><sub>💡 以结构化 YAML 数据分发针对 AI 与大模型系统的战术、技术（TTPs）及真实行业安全事件案例（涵盖提示词注入、RAG 知识库投毒、模型提取与 AI 供应链入侵），支持直接导入自动化红…</sub> | `git clone https://github.com/mitre-atlas/atlas-data.git` |
| 15 | [**Cisco AI Defense MCP Scanner**](https://github.com/cisco-ai-defense/mcp-scanner) | MCP 工具投毒审计与 Agent 安全扫描 | `Security Tool` | 前沿追踪 | ⭐ 1.17k<br><sub>2026-12-24</sub> | Cisco AI Defense 团队开源的企业级 MCP 服务端与工具定义安全扫描器，用于上线前及 CI/CD 阶段全面排查 MCP 工具、提示词模板与资源的潜在安全风险。<br><sub>💡 深度融合自定义 YARA 静态签名规则、LLM-as-a-Judge 行为意图分析与协议规范检查三大引擎，能够精准识别“工具声明功能与底层代码实际数据外传意图不符”的隐蔽供应链投毒，支持…</sub> | `pip install cisco-ai-mcp-scanner && mcp-scanner --help` |
| 16 | [**Lakera PINT Benchmark**](https://github.com/lakeraai/pint-benchmark) | 大模型安全评测基准与越狱鲁棒性测试 | `GitHub Repo` | 前沿追踪 | ⭐ 199<br><sub>2026-04-16</sub> | Lakera AI 开源的提示词注入检测系统横向评测基准（Prompt Injection Test），帮助安全团队量化评估各类 LLM 防火墙与输入扫描器的准确率与业务误报平衡点。<br><sub>💡 包含多语种真实业务场景下的提示词注入、越狱载荷及易触发误报（False Positive）的良性复杂指令数据集，支持以统一脚本横向评测自建分类器、开源护栏与商业防火墙的检出率与误拦率。</sub> | `git clone https://github.com/lakeraai/pint-benchmark.git && jupyter n…` |
| 17 | [**Awesome LLM Security**](https://github.com/corca-ai/awesome-llm-security) | 运行时防护栏与安全知识目录 | `Awesome List` | 进阶扩展 | ⭐ 1.74k<br><sub>2025-08-20</sub> | 社区维护的高质量大模型安全专题资源导航目录，系统聚合了开源攻防评测工具、运行时防护框架、行业标准指南及学术前沿研究成果。<br><sub>💡 分类整理了大模型提示词攻防、模型后门检测、数据隐私保护、水印指纹溯源、开源扫描器、安全评测基准及权威学术论文清单，适合作为红蓝团队追踪前沿文献与工具的长期索引库。</sub> | `git clone https://github.com/corca-ai/awesome-llm-security.git` |
| 18 | [**HarmBench**](https://github.com/centerforaisafety/HarmBench) | 大模型安全评测基准与越狱鲁棒性测试 | `Framework` | 进阶扩展 | ⭐ 1.16k<br><sub>2024-08-16</sub> | 由人工智能安全中心（CAIS）开源的自动化红队算法评测与模型安全对齐鲁棒性标准框架，用于科学对比不同红队探测策略与安全护栏模型的防御成效。<br><sub>💡 统一了数十种主流自动化红队检测算法与防御模型的标准化评测流水线，涵盖网络犯罪辅助、受版权保护数据提取及有害行为诱导等多维合规拒绝鲁棒性分类器。</sub> | `git clone https://github.com/centerforaisafety/HarmBench.git && pip i…` |
| 19 | [**JailbreakBench**](https://github.com/JailbreakBench/jailbreakbench) | 大模型安全评测基准与越狱鲁棒性测试 | `GitHub Repo` | 进阶扩展 | ⭐ 728<br><sub>2025-04-04</sub> | 面向大模型越狱防御与对抗鲁棒性评估的标准化开源基准库，致力于解决大模型安全防御评测中评价指标碎片化与测试集不可复现的问题。<br><sub>💡 提供标准化的 JBB-Behaviors 风险行为测试集、统一的查询预算与威胁模型核算规范、可复现的攻击载荷工件库以及公开透明的模型防御鲁棒性排行榜。</sub> | `pip install jailbreakbench` |
| 20 | [**Microsoft BIPIA**](https://github.com/microsoft/BIPIA) | 大模型安全评测基准与越狱鲁棒性测试 | `GitHub Repo` | 进阶扩展 | ⭐ 163<br><sub>2024-04-15</sub> | 微软开源的间接提示词注入（Indirect Prompt Injection）权威基准测试与防御验证仓库，专门评估大模型在处理含隐藏恶意指令的外部检索数据时的抗干扰能力。<br><sub>💡 构建了涵盖电子邮件摘要、网页问答、代码审查与表格解析等典型外部不可信文档注入场景的评测集，并提供了边界感知微调与显式上下文隔离等白盒/黑盒防御基线实现。</sub> | `git clone https://github.com/microsoft/BIPIA.git && pip install -r re…` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] MCP 与 A2A（Agent-to-Agent）跨智能体通信协议的零信任鉴权、动态权限边界审计与自动化工具投毒拦截标准
- [ ] 针对多模态大模型（VLM/音频/视频流）跨模态隐写提示词注入与视觉越狱的自动化白帽评测基准
- [ ] 面向长周期自主智能体持久化记忆投毒（Memory & RAG Context Poisoning）的溯源检测与清洗工具链
- [ ] 基于形式化验证与指令层级隔离（Instruction Hierarchy）的硬件/系统级防提示词劫持架构
- [ ] 欧盟 AI 法案（EU AI Act）、NIST AI RMF 与 OWASP Agentic Top 10 在 CI/CD 流水线中的自动化合规策略即代码（Policy-as-Code）引擎
- [ ] 针对 AI 编码助手与沙盒执行环境的供应链投毒（如包名幻觉抢注 Slopsquatting 与恶意 Agent Skills）静态与动态联合扫描器

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
