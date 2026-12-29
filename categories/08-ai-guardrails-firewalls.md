# 08. 大模型运行时防火墙、输入输出护栏与注入防御

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/#cat=ai-guardrails-firewalls) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦生产级大模型与 AI Agent 运行时安全防御体系，全面覆盖可编程对话护栏框架（NeMo Guardrails、Guardrails AI、OpenAI Guardrails）、专用防火墙与护栏模型（LlamaFirewall、Llama Guard、Prompt Guard、Granite Guardian、LLM Guard、Lakera 生态）、MCP 协议流量网关（Invariant MCP-Scan）以及结构化权限隔离与本征防注入架构（Google CaMeL、Dual LLM、Meta SecAlign、StruQ、Spotlighting）。

**本专题统计**：收录 **16** 条精选资源 ｜ GitHub 累计 **11,784** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 一、威胁演进：从单轮越狱到智能体“致命三角”
大模型应用正全面迈向具备外部检索与工具调用能力的自主智能体。当系统同时接触**外部不可信数据**、**内部私有敏感资产**与**状态变更工具**（即“致命三角”）时，潜伏在网页或文档中的**间接提示词注入**即可劫持控制流，诱发静默数据外泄与越权执行。单纯依赖系统提示词加固已失效，生产级应用必须构建“概率型运行时防火墙 + 确定性权限隔离”的纵深防御体系。

### 二、三大开源防御层核心范式
1. **运行时护栏编排与多层扫描**：以 NeMo Guardrails、LlamaFirewall、Guardrails AI 与 OpenAI Guardrails 为核心，在输入前置、思维链推理与输出后置阶段实施并发拦截。底层结合毫秒级分类器（Prompt Guard）与策略裁判模型（Llama Guard、Granite Guardian）实现越狱阻断、敏感信息脱敏与结构化校验，并可通过 Any-Guardrail 统一调度。
2. **协议级工具流量防火墙**：针对 MCP 生态的工具投毒与跨源遮蔽攻击，Invariant MCP-Scan 通过静态配置审计与运行时动态代理实时阻断恶意工具调用链。
3. **本征防注入与结构化隔离**：为突破概率分类器的对抗绕过上限，前沿方案从根源分离控制流与数据流。模型与提示侧借助 StruQ、Meta SecAlign 及 Spotlighting 强化指令与数据边界；架构侧则落地 Dual LLM 与 Google CaMeL 框架，以确定性伪代码控制流配合细粒度能力溯源标签，提供可证明的防注入安全保证。

### 三、生产落地选型建议
鉴于 LLM Guard、Rebuff 等早期项目并购后已归档，企业应优先选用活跃演进的 LlamaFirewall 或 NeMo Guardrails 构建网关底座，对高危工具强制实施 CaMeL 式权限隔离与人工审批，并依托 PINT Benchmark 持续评测拦截率与误报率。

## ⚡ 实操落地路线

1. 威胁建模与“致命三角”边界识别：盘点 AI 应用中所有外部不可信输入源（RAG 文档、网页抓取、邮件、第三方 MCP 工具返回）及高权限状态变更工具，识别潜在的间接注入与数据外泄路径。
2. 前置低延迟输入防火墙布防：在 API 网关入口部署毫秒级判别式扫描器（如 Prompt Guard 2、Lakera Guard 或 Any-Guardrail 封装模型）及 Spotlighting 数据来源标记，拦截显式越狱并对 PII 敏感输入执行前置脱敏。
3. 结构化权限隔离与控制流解耦：针对具备工具调用权限的 Agent，采用 Plan-Then-Execute、Dual LLM 或 Google CaMeL 架构，使特权规划器仅通过符号变量操作经隔离模型解析后的不可信数据，从架构上阻断控制流劫持。
4. 推理轨迹与 MCP 工具运行时网关审计：启用 LlamaFirewall AlignmentCheck 监控思维链目标偏移，并在工具执行层挂载 Invariant MCP-Scan 动态代理与细粒度能力策略（Capability Policy），对高风险外发或写操作强制触发人机回环（HITL）确认。
5. 输出结构化护栏与基准持续压测：通过 NeMo Guardrails、Llama Guard、Granite Guardian 及 Guardrails AI 校验最终响应的事实忠实度、合规性与 JSON Schema 完整性，并定期使用 Lakera PINT Benchmark 结合业务负样本回归验证拦截率与误报率。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    U["用户请求 (可信意图源)"] --> IG["输入防火墙 (Prompt Guard 2 / Lakera / LLM Guard)"]
    D["外部不可信数据 (RAG / 网页 / 邮件)"] --> QLLM["来源标记与隔离解析 (Spotlighting / Quarantined LLM)"]
    IG --> PLLM["特权规划与对话控制流 (NeMo Guardrails / CaMeL P-LLM)"]
    QLLM -->|"仅传递符号句柄与能力标签"| PLLM
    PLLM --> COT["思维链与能力策略审计 (LlamaFirewall / CaMeL Policy)"]
    COT --> MCP["工具与协议运行时代理 (Invariant MCP-Scan / CodeShield)"]
    MCP --> OG["输出合规与结构化护栏 (Llama Guard / Granite Guardian / Guardrails AI)"]
    OG --> OUT["安全响应与受控工具执行"]
```

## 📚 精选索引表（共 16 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Guardrails AI**](https://github.com/guardrails-ai/guardrails) | 生产级运行时护栏框架 | `Framework` | 必看核心 | ⭐ 7.73k<br><sub>2026-12-22</sub> | 专注于结构化输出验证（Pydantic / JSON Schema / RAIL 规范）与输入输出风险校验的大模型开源护栏框架，保障下游业务系统消费安全且类型严格的模型响应。<br><sub>💡 拥有丰富的 Guardrails Hub 社区验证器插件市场，支持在检测到格式损坏、PII 泄露、毒性文本或竞争对手提及时自动触发确定性修复或重提示（Re-asking）闭环。</sub> | `pip install guardrails-ai && guardrails configure` |
| 2 | [**Google CaMeL (Defeating Prompt Injections by Design)**](https://github.com/google-research/camel-prompt-injection) | 结构化权限隔离与本征防注入架构 | `GitHub Repo` | 必看核心 | ⭐ 457<br><sub>2025-06-20</sub> | Google 与 ETH Zurich 联合开源的系统级本征防注入参考架构（arXiv:2503.18813），通过严格解耦控制流与外部数据流并引入基于能力（Capability-based）的访问控制，从设计根源阻断提示词注入劫持与隐私外泄。<br><sub>💡 无需微调底层大模型，将可信用户意图编译为受控伪 Python 控制流，结合特权模型（P-LLM）与无权限隔离模型（Q-LLM），并为数据对象绑定细粒度能力溯源标签（Capabilities…</sub> | `git clone https://github.com/google-research/camel-prompt-injection &…` |
| 3 | [**Dual LLM Pattern (Simon Willison)**](https://simonwillison.net/2023/Apr/25/dual-llm-pattern/) | 结构化权限隔离与本征防注入架构 | `Guide` | 必看核心 | —<br><sub>经典架构基石指南</sub> | 安全研究者 Simon Willison 提出的经典双大模型权限分离架构设计指南，通过物理隔离“工具调度特权模型”与“不可信数据解析模型”抵御间接提示词注入。<br><sub>💡 清晰界定“特权规划器（拥有工具执行权但绝不直接读取不可信文本）”与“隔离工作器（解析外部网页/邮件但零工具权限）”的信任边界，由确定性传统代码传递符号变量引用（如 $VAR1），启发了 C…</sub> | `架构设计指南，直接参考文中控制器符号句柄传递模式改造 Agent 编排层` |
| 4 | [**OWASP LLM Prompt Injection Prevention Cheat Sheet**](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) | 防注入评测基准与知识库 | `Guide` | 必看核心 | —<br><sub>持续更新 (OWASP 官方标准)</sub> | OWASP 官方维护的大模型提示词注入防御实战速查表，系统化定义了直接/间接注入威胁模型与企业级分层缓解工程规范。<br><sub>💡 结合 OWASP Top 10 for LLM Applications (LLM01) 标准，给出涵盖最小权限工具授权、结构化参数校验、高风险动作人机回环（HITL）审批、输入输出双向护…</sub> | `直接作为企业 AI 应用安全架构评审（Threat Modeling）与上线前合规核查清单使用` |
| 5 | [**Rebuff**](https://github.com/protectai/rebuff) | 专用护栏模型与注入检测器 | `Security Tool` | 强烈推荐 | ⭐ 1.54k<br><sub>2024-08-07</sub> | 首创“四层纵深自适应硬化”架构的开源提示词注入检测器，尤其以金丝雀令牌泄漏监测与攻击特征向量自学习闭环在业界闻名。<br><sub>💡 融合四大检测机制：启发式规则过滤、专用 LLM 攻击意图裁判、历史攻击向量库（VectorDB）相似度检索自动免疫，以及在系统提示词中植入随机“金丝雀词（Canary Word）”实时监控…</sub> | `pip install rebuff` |
| 6 | [**Prompt Injection Defenses Curated List**](https://github.com/tldrsec/prompt-injection-defenses) | 防注入评测基准与知识库 | `Awesome List` | 强烈推荐 | ⭐ 744<br><sub>2025-02-22</sub> | 知名安全研究社区 tl;dr sec 维护的提示词注入防御技术全景追踪清单，系统汇总了学术界与工业界所有主流防注入手段与优劣权衡。<br><sub>💡 按防御层级清晰归类为输入输出过滤、提示工程加固、模型微调对齐、确定性系统架构隔离（CaMeL / Dual LLM）及商业/开源 AI 防火墙横评，附带每类方案的局限性与绕过边界分析。</sub> | `在线查阅或 git clone https://github.com/tldrsec/prompt-injection-defenses…` |
| 7 | [**OpenAI Guardrails Python**](https://github.com/openai/openai-guardrails-python) | 生产级运行时护栏框架 | `Framework` | 强烈推荐 | ⭐ 286<br><sub>2026-12-28</sub> | OpenAI 官方推出的可配置运行时安全与合规检查库，通过包装标准客户端调用并与 OpenAI Agents SDK 深度协同，提供越狱拦截、防幻觉与敏感数据保护。<br><sub>💡 支持将业务主模型流式生成与异步护栏安全校验并行执行（Tripwire 熔断机制），显著降低端到端首字延迟，同时官方提供对称的 TypeScript/JS 版本（openai-guardra…</sub> | `pip install openai-guardrails` |
| 8 | [**IBM Granite Guardian**](https://github.com/ibm-granite/granite-guardian) | 专用护栏模型与注入检测器 | `GitHub Repo` | 强烈推荐 | ⭐ 195<br><sub>2026-10-16</sub> | IBM 基于 Apache 2.0 宽松开源协议发布的企业级大模型风险检测模型家族与实战手册，全面覆盖用户输入与模型响应的多维安全及幻觉评估。<br><sub>💡 除常规有害内容、越狱与社会偏见识别外，专门强化了企业 RAG 场景急需的上下文相关性、事实忠实度（Groundedness）以及 Function Calling 工具调用幻觉风险评估能力。</sub> | `ollama run granite3-guardian` |
| 9 | [**Mozilla Any-Guardrail**](https://github.com/mozilla-ai/any-guardrail) | 生产级运行时护栏框架 | `Framework` | 强烈推荐 | ⭐ 140<br><sub>2026-12-23</sub> | Mozilla.ai 开源的统一护栏模型抽象层库，将市面上异构的判别式（Encoder）与生成式（Decoder）安全护栏模型封装为一致的标准化调用接口。<br><sub>💡 消除业务层对单一安全模型的供应商锁定，支持通过统一 Python API 快速热切换与横向对比 Llama Guard、Prompt Guard、ShieldGemma、Granite G…</sub> | `pip install any-guardrail` |
| 10 | [**Agent Security Design Patterns Code Samples**](https://github.com/ReversecLabs/design-patterns-for-securing-llm-agents-code-samples) | 结构化权限隔离与本征防注入架构 | `GitHub Repo` | 强烈推荐 | ⭐ 18<br><sub>2025-06-27</sub> | 配套权威论文《Design Patterns for Securing LLM Agents against Prompt Injections》（arXiv:2506.08837）的 Python/Chainlit 实战演示代码库，直观展现六种抗注入智能体架构范式。<br><sub>💡 完整落地六大安全 Agent 设计模式：Action-Selector（固定动作白名单选择）、Plan-Then-Execute（先规划后接触数据）、LLM Map-Reduce、Dual…</sub> | `git clone https://github.com/ReversecLabs/design-patterns-for-securin…` |
| 11 | [**Lakera Guard**](https://www.lakera.ai) | 企业级 AI 运行时防火墙生态 | `Platform` | 强烈推荐 | —<br><sub>商业活跃运营</sub> | Lakera 打造的企业级实时大模型运行时安全防火墙平台，专注于以极低延迟阻断直接/间接提示词注入、越狱攻击、敏感 PII 数据泄露与有害交互。<br><sub>💡 依托全球著名提示词攻防靶场 Gandalf 积累的海量对抗情报持续迭代，提供亚 50ms 级超低延迟 REST API 接入，可无缝挂载于 LiteLLM 等主流大模型企业网关之前。</sub> | `通过 HTTPS 调用 https://api.lakera.ai/v2/guard 进行实时输入输出审计` |
| 12 | [**StruQ (Structured Queries)**](https://github.com/Sizhe-Chen/StruQ) | 结构化权限隔离与本征防注入架构 | `GitHub Repo` | 前沿追踪 | ⭐ 85<br><sub>2025-11-10</sub> | 发表于 USENIX Security 的结构化查询防注入框架开源实现，通过物理隔离“可信提示词”与“不可信数据”输入通道并结合结构化微调根治注入混淆。<br><sub>💡 借鉴防范 SQL 注入的参数化查询思想，设计专用安全前端过滤转义特殊分隔符，并通过结构化指令微调（Structured Instruction Tuning）训练模型严格区分系统指令区与外…</sub> | `git clone https://github.com/Sizhe-Chen/StruQ` |
| 13 | [**Meta SecAlign**](https://github.com/facebookresearch/Meta_SecAlign) | 结构化权限隔离与本征防注入架构 | `GitHub Repo` | 前沿追踪 | ⭐ 79<br><sub>2026-06-11</sub> | Meta 开源的抗提示词注入基座大模型安全对齐框架，通过偏好优化训练使模型在底层本能忽略数据字段中夹带的恶意劫持指令。<br><sub>💡 构建合成提示词注入对抗偏好三元组，采用类似 DPO 的安全偏好优化训练基座模型，使其在无需牺牲通用指令遵循效用的前提下，对训练期未见过的强自适应注入攻击展现出极低攻击成功率（ASR）。</sub> | `git clone https://github.com/facebookresearch/Meta_SecAlign` |
| 14 | [**Vigil-LLM**](https://github.com/deadbits/vigil-llm) | 专用护栏模型与注入检测器 | `Security Tool` | 进阶扩展 | ⭐ 514<br><sub>2024-01-31</sub> | 面向私有化自托管场景的模块化提示词注入与越狱评估框架（提供 Python 库与 REST API），结合 YARA 特征库与深度学习分类器实施输入输出审计。<br><sub>💡 创新引入传统威胁情报领域的 YARA 签名规则引擎，配合本地 Transformer 分类模型、向量相似度匹配与“提示词-响应”语义偏移分析，支持研究人员快速编写自定义注入特征规则。</sub> | `git clone https://github.com/deadbits/vigil-llm && pip install -r req…` |
| 15 | [**Spotlighting & Datamarking Library**](https://github.com/realArcherL/spotlighting-datamarking) | 结构化权限隔离与本征防注入架构 | `GitHub Repo` | 进阶扩展 | ⭐ 2<br><sub>2026-09-12</sub> | 基于 Microsoft Research《Defending Against Indirect Prompt Injection Attacks With Spotlighting》论文思想的开源实现库，对外部不可信文本施加显式数据来源标记以辅助模型区分指令与数据。<br><sub>💡 实现了随机动态边界分隔（Delimiting）、词间插入特殊溯源标记（Datamarking）以及 Base64/ROT13 编码隔离（Encoding）三大技术，无需重训模型即可将间接注…</sub> | `git clone https://github.com/realArcherL/spotlighting-datamarking` |
| 16 | [**Prompt Injection Assessment Framework**](https://github.com/TrustAIRLab/Prompt_Injection_Assessment) | 防注入评测基准与知识库 | `GitHub Repo` | 进阶扩展 | ⭐ 0<br><sub>2026-04-17</sub> | 面向大模型提示词注入攻防对抗的系统化开源评估套件，支持一键对不同输入输出护栏组合与对齐防御策略开展红蓝基准测试。<br><sub>💡 统一封装了多种经典与自适应注入攻击载荷及多种主流防御基线（含前置分类拦截、提示分隔包装及对齐微调模型），便于研发团队在统一实验基准下量化验证纵深防御效果。</sub> | `git clone https://github.com/TrustAIRLab/Prompt_Injection_Assessment` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] 确定性控制流与能力安全架构（如 Google CaMeL 与 Code-Then-Execute 模式）向主流 Agent 编排框架（LangGraph、OpenAI Agents SDK 等）的原生下沉与标准化集成
- [ ] Model Context Protocol (MCP) 与跨智能体通信（A2A）场景下的实时零信任协议防火墙演进，重点防御动态工具投毒（Tool Poisoning）、跨源工具遮蔽与 Rug-Pull 供应链篡改
- [ ] 面向多步自主推理智能体的思维链（Chain-of-Thought）实时对齐审计技术（如 LlamaFirewall AlignmentCheck），在工具动作实际触发前精准识别隐蔽的目标劫持（Goal Hijacking）
- [ ] 基座大模型原生指令层级（Instruction Hierarchy）与抗注入偏好对齐技术（如 Meta SecAlign 与结构化通道微调 StruQ）在开源权重模型中的普及度与鲁棒性突破
- [ ] 早期知名独立开源扫描工具（如 Protect AI 旗下的 LLM Guard 与 Rebuff）被商业安全巨头并购归档后，企业自托管基础设施向 LlamaFirewall、Any-Guardrail 等新一代活跃社区生态的平滑迁移实践
- [ ] 超低延迟（亚 10ms 级）多语种/多模态提示词注入检测小模型演进，解决图文隐写注入与超长上下文 RAG 场景下的高并发网关吞吐瓶颈

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
