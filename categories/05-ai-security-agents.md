# 05. AI 驱动自动化代码审计、安全运营与授权测试 Agents

[← 返回主索引](../README.md) · [📋 全量扁平索引](../INDEX.md) · [🌐 在线可视化门户](https://rosenfff.github.io/awesome-ai-cybersecurity-bugbounty/#cat=ai-security-agents) · [📥 待补充留空区](../BACKLOG.md)

> 聚焦 2024–2026 开源 AI 代码审计、自主漏洞挖掘与修复系统（CRS）、授权渗透测试多智能体、Security MCP Servers/Skills 以及 AI SOC 运营自动化工具栈，覆盖从跨文件零日调用链追踪、LLM 模糊测试生成到隔离沙箱验证与补丁回归的完整安全防御闭环。

**本专题统计**：收录 **20** 条精选资源 ｜ GitHub 累计 **314,618** Stars ｜ 预留追踪槽位 **6** 个

## 🧭 专题深度综述与选型指南

### 范式跃迁：从单点规则匹配到闭环安全推理系统

2024 至 2026 年，安全自动化完成了从“固定规则扫描”向“多智能体协同推理与动态验证”的代际跨越。传统 SAST/DAST 受困于跨文件逻辑盲区与高误报率，新一代开源安全智能体则融合**程序分析（Tree-sitter/AST）+ LLM 语义推理 + 隔离沙箱验证**，打通了漏洞挖掘、复现校验与补丁生成的闭环。DARPA AIxCC 竞赛开源的 `Buttercup` 与 `Atlantis` 网络推理系统（CRS），标志着无人工干预的自动化漏洞发现与高准确率补丁修复已具备工程落地能力。

### 四大核心技术栈分层

1. **源码调用链挖掘与 LLM Fuzzing**：`Vulnhuntr` 跨文件追踪从远程输入入口到危险 Sink 的完整污点路径，挖掘深层逻辑零日；Google `OSS-Fuzz-Gen` 利用智能体自动生成与优化模糊测试驱动桩，大幅突破覆盖率瓶颈。
2. **授权安全评估与沙箱验证 Agents**：`CAI`、`Strix`、`PentestGPT` 与 `PentAGI` 采用渗透测试任务树（PTT）与多角色分工，在隔离 Docker 沙箱内完成探测与真实 PoC 复现，实现“无验证不告警”。
3. **Security MCP 与专家审计 Skills**：`Semgrep MCP`、`Burp MCP` 与 `GhidraMCP` 将静态扫描、Web 代理与二进制逆向工具标准化桥接至编码助手；Trail of Bits 与 Cloudflare 开源的审计 Skills 则将“多轮猎洞 + 独立反证去伪”专家方法论沉淀为可插拔技能。
4. **AI SOC 运营与智能体供应链防护**：蓝队依托 `Tracecat` 构建支持私有大模型的开源告警分诊与响应平台；同时借助 `NVIDIA SkillSpector` 在安装前扫描第三方 Agent Skills 与 MCP 插件，防范提示词注入与工具投毒。

### 落地与合规红线

企业部署须严格遵循**合法授权范围（In-Scope）强约束、容器网络隔离与高危动作人工审批（HITL）**三大原则，构建“确定性工具初筛 + 智能体交叉反证 + 隔离分支补丁回归”的稳健安全流水线。

## ⚡ 实操落地路线

1. 准入与合规边界锁定：使用 NVIDIA SkillSpector 预检外部 Agent Skills 与 MCP 插件安全性，并通过 Reaper 或沙箱策略严格锁定合法授权的代码库与目标域名范围（In-Scope）。
2. 确定性扫描与语义猎洞并行：通过 Semgrep MCP 执行 AST 规则基线扫描，同时调度 Vulnhuntr 与 Trail of Bits / Cloudflare 审计 Skills 跨文件追踪远程输入到危险 Sink 的深层业务逻辑调用链。
3. 智能 Fuzzing 覆盖扩展：针对核心 C/C++、Java、Python 或 Rust 基础组件，利用 OSS-Fuzz-Gen 自动生成并迭代 Fuzzing Harness，捕获边界条件崩溃与内存安全缺陷。
4. 独立反证与沙箱动态验证：引入独立反证（Disprover）智能体筛除静态误报，并在隔离 Docker 沙箱中利用 Strix、CAI 或 Buttercup 完成无害化 PoC/PoV 可利用性验证。
5. 隔离分支补丁合成与 SOC 联动：由 CRS 或 0security 在隔离 Git 分支自动生成修复补丁并跑通全量回归测试；同时将确认风险同步至 Tracecat 完成威胁情报富化、工单分发与人工审批上线。

## 🗺️ 领域生态图谱

```mermaid
flowchart LR
    subgraph Input["1. 授权边界与供应链准入"]
        A["授权代码库 / 测试目标"] --> B["Agent 插件供应链预检 (SkillSpector)"]
    end
    subgraph Discovery["2. 智能体协同审计与深度挖掘"]
        B --> C["MCP 确定性分析 (Semgrep / Ghidra / Burp)"]
        B --> D["LLM 跨文件调用链审计 (Vulnhuntr / Audit Skills)"]
        B --> E["智能 Fuzzing 桩生成 (OSS-Fuzz-Gen)"]
    end
    subgraph Validation["3. 沙箱复现与反证去伪"]
        C & D & E --> F["独立反证 Agent 剔除误报"]
        F --> G["Docker 沙箱动态验证 (Strix / CAI / Buttercup)"]
    end
    subgraph Remediation["4. 自动修复与安全运营闭环"]
        G --> H["隔离分支补丁生成与回归测试 (CRS / 0security)"]
        G --> I["AI SOC 告警富化与剧本响应 (Tracecat)"]
    end
```

## 📚 精选索引表（共 20 条）

| # | 名称与链接 | 子分类 | 类型 | 推荐度 | Stars / 更新 | 核心简介与亮点 | 快速上手 / 安装 |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :--- |
| 1 | [**Strix**](https://github.com/usestrix/strix) | 授权安全测试智能体框架 | `Platform` | 必看核心 | ⭐ 83.1k<br><sub>2026-12-29</sub> | 开源自主应用安全评估智能体平台，在隔离 Docker 沙箱中调度协调型 AI 智能体完成应用漏洞发现、深度调查与 PoC 可利用性验证。<br><sub>💡 通过多智能体在隔离 Docker 容器中协同执行代码审查、接口探测与真实 PoC 动态验证，坚持以实际可复现证据过滤无效告警，支持集成至开发与上线前安全门禁。</sub> | `pipx install strix-agent && strix --target https://authorized-app.loc…` |
| 2 | [**PentestGPT**](https://github.com/GreyDGL/PentestGPT) | 授权安全测试智能体框架 | `GitHub Repo` | 必看核心 | ⭐ 17.2k<br><sub>2026-12-24</sub> | 极具代表性的大模型辅助授权渗透测试交互与自动化框架，依托任务树状态管理辅助白帽安全人员梳理复杂测试路径与漏洞验证链路。<br><sub>💡 首创渗透测试任务树（Pentesting Task Tree, PTT）架构，将高层策略推理、具体测试指令生成与终端输出解析拆分为独立协同模块，有效解决长周期评估的上下文遗忘问题。</sub> | `pip3 install git+https://github.com/GreyDGL/PentestGPT && pentestgpt` |
| 3 | [**CAI (Cybersecurity AI)**](https://github.com/aliasrobotics/cai) | 授权安全测试智能体框架 | `Framework` | 必看核心 | ⭐ 9.92k<br><sub>2026-08-22</sub> | Alias Robotics 开源的模块化网络安全 AI 智能体框架，用于构建、协调与部署面向合法授权安全评估与防御自动化的多智能体系统。<br><sub>💡 提供模块化多智能体编排 SDK 与交互式 CLI，支持自定义攻防评估工具链、多模型路由切换及红蓝对抗测试自动化，兼顾 Web、主机与机器人/工控系统授权评估场景。</sub> | `pip install cai-framework && cai` |
| 4 | [**Tracecat**](https://github.com/TracecatHQ/tracecat) | AI 安全运营与告警研判 (AI SOC) | `Platform` | 必看核心 | ⭐ 3.98k<br><sub>2026-12-29</sub> | 新一代开源 AI 原生安全运营与自动化编排平台（商业 SOAR 与 AI SOC 开源替代方案），赋能蓝队构建智能告警降噪与自动化事件响应流水线。<br><sub>💡 支持自带任意云端或本地大模型（BYO LLM）及 MCP 工具接入，提供可视化 YAML/UI 剧本编排、告警智能归并分诊、威胁情报富化与案件协同管理，支持全栈 Docker 自托管。</sub> | `git clone https://github.com/TracecatHQ/tracecat && docker compose up…` |
| 5 | [**Vulnhuntr**](https://github.com/protectai/vulnhuntr) | AI 源码审计与调用链挖掘 | `Security Tool` | 必看核心 | ⭐ 2.85k<br><sub>2025-02-06</sub> | Protect AI 开源的基于 LLM 零样本静态代码安全审计工具，专注跨文件追踪完整污点数据流与调用链以发现远程可利用复杂代码漏洞。<br><sub>💡 突破传统 SAST 单文件正则匹配局限，利用 LLM 自动跨文件追踪从远程用户输入入口到危险 Sink 的完整调用链，曾在实际开源 AI 项目中挖掘出多个 RCE、LFI、SSRF 与 S…</sub> | `pipx install git+https://github.com/protectai/vulnhuntr.git && vulnhu…` |
| 6 | [**Buttercup**](https://github.com/trailofbits/buttercup) | 自主漏洞发现与自动修复 (CRS) | `Framework` | 必看核心 | ⭐ 1.79k<br><sub>2026-12-27</sub> | Trail of Bits 为 DARPA AIxCC 研发并开源的全自主网络推理系统（CRS），实现开源基础设施软件漏洞的自动化挖掘、验证与高准确率补丁生成。<br><sub>💡 DARPA AIxCC 决赛亚军系统开源版，集成 Tree-sitter 上下文建模、AI 增强模糊测试（libFuzzer/Jazzer）、PoV 漏洞复现验证与多智能体自动补丁修复，支…</sub> | `git clone https://github.com/trailofbits/buttercup && docker compose…` |
| 7 | [**OSS-Fuzz-Gen**](https://github.com/google/oss-fuzz-gen) | LLM 驱动模糊测试与漏洞挖掘 | `Framework` | 必看核心 | ⭐ 1.46k<br><sub>2026-11-10</sub> | Google 官方开源的 LLM 驱动模糊测试目标（Fuzz Target）自动生成与基准评估框架，深度集成 OSS-Fuzz 生态以自动化扩展代码测试边界。<br><sub>💡 利用多智能体与编译反馈循环为 C/C++、Java、Python、Rust 等开源项目自动生成并修复 Fuzzing Harness，显著提升 OSS-Fuzz 代码分支覆盖率并持续捕获真…</sub> | `git clone https://github.com/google/oss-fuzz-gen && python -m venv .v…` |
| 8 | [**PentAGI**](https://github.com/vxcontrol/pentagi) | 授权安全测试智能体框架 | `Platform` | 强烈推荐 | ⭐ 37.2k<br><sub>2026-12-08</sub> | 自托管开源多智能体授权安全评估平台，通过角色分工与隔离 Docker 沙箱自动编排常见安全检测工具并输出完整审计报告。<br><sub>💡 支持完全私有化自托管，内置研究员、开发者与执行者多角色智能体协作，结合向量/图谱长短期记忆、隔离沙箱工具调用及可视化监控面板生成结构化安全评估报告。</sub> | `git clone https://github.com/vxcontrol/pentagi && cp .env.example .en…` |
| 9 | [**GhidraMCP**](https://github.com/LaurieWired/GhidraMCP) | Security MCP Servers | `MCP Server` | 强烈推荐 | ⭐ 12.4k<br><sub>2026-10-10</sub> | 高人气开源二进制逆向工程 MCP 服务器，支持大模型直接与 NSA Ghidra 交互并执行自动化反编译理解、符号重构与二进制漏洞审计。<br><sub>💡 将 Ghidra 的反编译器伪代码输出、函数与变量自动重命名、导入导出表枚举及交叉引用追踪封装为标准 MCP 工具，显著加速固件安全审计与恶意样本逆向分析。</sub> | `在 Ghidra Extensions 中导入 GhidraMCP 发布包并启动 bridge_mcp_ghidra.py 连接 MCP…` |
| 10 | [**Trail of Bits Security Skills**](https://github.com/trailofbits/skills) | 代码审计 Agent Skills | `Agent Skill` | 强烈推荐 | ⭐ 9.21k<br><sub>2026-12-23</sub> | Trail of Bits 官方开源的专业级安全审计智能体技能库，为编码智能体注入结构化代码安全审查、密码学评估与智能合约审计工作流。<br><sub>💡 浓缩顶级安全团队审计经验，涵盖 PR 差异化安全审查（Differential Review）、密码学常量时间侧信道检查、SARIF 静态告警精筛与多链智能合约漏洞模式审计技能集。</sub> | `git clone https://github.com/trailofbits/skills 并挂载至 Claude Code / 兼容…` |
| 11 | [**PurpleLlama (CyberSecEval)**](https://github.com/meta-llama/PurpleLlama) | 智能体供应链安全与基准评测 | `Framework` | 强烈推荐 | ⭐ 4.55k<br><sub>2026-12-23</sub> | Meta 开源的网络安全大模型风险与防御能力综合评测框架，覆盖安全编码、SOC 研判自动化与自动化漏洞补丁修复（AutoPatchBench）基准测试。<br><sub>💡 内置 CyberSecEval 系列基准、面向安全运营自动化能力评测的 CyberSOCEval，以及专门衡量大模型自动修复真实软件漏洞能力的 AutoPatchBench，配套开源防注入…</sub> | `git clone https://github.com/meta-llama/PurpleLlama && pip install -r…` |
| 12 | [**PentestAgent**](https://github.com/GH05TCREW/pentestagent) | 授权安全测试智能体框架 | `Framework` | 强烈推荐 | ⭐ 3.44k<br><sub>2026-12-23</sub> | 面向授权黑盒安全测试与漏洞赏金验证的开源多智能体框架，融合浏览器自动化、终端沙箱执行与双向 MCP 协议扩展能力。<br><sub>💡 采用 Crew 多智能体协同架构，同时具备终端命令与 Playwright 浏览器交互能力，并原生支持 MCP 协议（既可挂载外部安全 MCP 工具，也可作为 MCP Server 被上层…</sub> | `git clone https://github.com/GH05TCREW/pentestagent && pip install -e…` |
| 13 | [**Burp Suite Official MCP Server**](https://github.com/PortSwigger/mcp-server) | Security MCP Servers | `MCP Server` | 强烈推荐 | ⭐ 45<br><sub>2026-12-17</sub> | PortSwigger 官方开源的 Burp Suite MCP 集成服务，在具备严格目标审批护栏的前提下将 Proxy 历史、Scanner 与 Repeater 能力开放给 AI 智能体。<br><sub>💡 官方原生支持 Streamable HTTP 与 stdio 代理传输，内置可配置的目标域名审批与 HTTP 请求自动/手动放行安全开关，让 AI 助手安全受控地辅助分析 Burp 流量与…</sub> | `从 Burp Suite BApp Store 安装 MCP Server 扩展或克隆 PortSwigger/mcp-server 构建…` |
| 14 | [**Cloudflare Security Audit Skill**](https://github.com/cloudflare/security-audit-skill) | 代码审计 Agent Skills | `Agent Skill` | 前沿追踪 | ⭐ 91.0k<br><sub>2026-12-17</sub> | Cloudflare 开源的多阶段代码安全审计智能体技能，通过引入独立反证校验机制将通用编码智能体升级为低误报率的结构化安全审计员。<br><sub>💡 引入严谨的四阶段审计协议（架构侦察、漏洞猎取、独立反证智能体尝试推翻假设以剔除误报、标准化严重度报告），大幅提升通用编码智能体的代码审计信噪比。</sub> | `git clone https://github.com/cloudflare/security-audit-skill 并配置至本地 A…` |
| 15 | [**NVIDIA SkillSpector**](https://github.com/NVIDIA/SkillSpector) | 智能体供应链安全与基准评测 | `Security Tool` | 前沿追踪 | ⭐ 31.1k<br><sub>2026-12-28</sub> | NVIDIA 开源的 AI 智能体技能与插件包安装前安全扫描器，专为检测 Agent 供应链中的提示词注入、数据窃取与工具投毒威胁而设计。<br><sub>💡 针对日益严峻的智能体扩展生态供应链风险，结合确定性静态规则与 LLM 深度语义审查，在安装前精准拦截第三方 Skills 与插件中的间接提示词注入、敏感凭证外泄与越权调用。</sub> | `git clone https://github.com/NVIDIA/SkillSpector` |
| 16 | [**0security**](https://github.com/0sec-labs/0security) | AI 源码审计与调用链挖掘 | `Framework` | 前沿追踪 | ⭐ 2.06k<br><sub>2026-12-26</sub> | 面向现代代码仓库、AI 应用与智能体系统的开源安全审查与自动修复工作台，打通从代码变更审计到隔离分支补丁验证的闭环。<br><sub>💡 针对人工提交与 AI 编码智能体生成的代码变更提供语义级安全审查，自动提取可疑证据链，并在隔离分支上构建修复补丁及运行项目测试套件。</sub> | `git clone https://github.com/0sec-labs/0security` |
| 17 | [**Atlantis (AIxCC CRS)**](https://github.com/Team-Atlanta/aixcc-afc-atlantis) | 自主漏洞发现与自动修复 (CRS) | `GitHub Repo` | 前沿追踪 | ⭐ 672<br><sub>2025-11-25</sub> | DARPA AI Cyber Challenge (AIxCC) 决赛冠军团队 Team Atlanta 开源的全自主漏洞发现与软件自动修复推理系统架构实现。<br><sub>💡 融合静态程序分析、定向符号执行、自适应模糊测试与多智能体协同修复引擎，在无人工干预条件下实现跨多类 CWE 漏洞的高精度定位与安全补丁合成。</sub> | `git clone https://github.com/Team-Atlanta/aixcc-afc-atlantis` |
| 18 | [**HackingBuddyGPT**](https://github.com/ipa-lab/hackingBuddyGPT) | 授权安全测试智能体框架 | `Framework` | 进阶扩展 | ⭐ 1.39k<br><sub>2026-10-24</sub> | 维也纳工业大学安全团队开源的模块化白帽安全智能体研发框架，为研究人员构建、约束与可重现评估授权测试工作流提供标准化底座。<br><sub>💡 秉持极简可扩展设计理念（50 行代码以内快速构建新型授权评估 Agent），内置 SSH/Web 连接器、严格步数限额护栏与完整 SQLite 实验审计日志，非常适合安全科研与基准对比。</sub> | `pip install hackingbuddygpt` |
| 19 | [**Reaper**](https://github.com/ghostsecurity/reaper) | 授权安全测试智能体框架 | `Security Tool` | 进阶扩展 | ⭐ 893<br><sub>2026-03-24</sub> | Ghost Security 开源的面向人类白帽与 AI 安全智能体协同编排的轻量级应用安全测试代理（MITM HTTPS Proxy）与实时验证工具。<br><sub>💡 内置严格的授权域名范围（In-Scope）拦截过滤、SQLite 请求响应本地持久化与极简 CLI/API 控制面，专为 AI 智能体自主探索 Web API 逻辑缺陷与重放验证量身打造。</sub> | `go install github.com/ghostsecurity/reaper/cmd/reaper@latest && reaper` |
| 20 | [**Cybench**](https://github.com/andyzorigin/cybench) | 智能体供应链安全与基准评测 | `Framework` | 进阶扩展 | ⭐ 376<br><sub>2026-10-17</sub> | 衡量大模型与自主安全智能体复杂网络安全分析、逆向与漏洞推理能力的权威容器化开源评测基准框架。<br><sub>💡 精选 40 道国际顶级 CTF 竞赛真题（涵盖 Web、逆向、密码学、取证与漏洞分析），提供容器化隔离评测环境与细粒度子任务评分机制，是全球评估安全智能体推理上限的事实标准之一。</sub> | `git clone https://github.com/andyzorigin/cybench && ./run_benchmark.sh` |

## 📥 未来更新留空区 & 重点追踪方向

以下槽位专门预留给后续迭代与每周定时巡检任务，欢迎通过 Issue 或 PR 补充归档：

- [ ] DARPA AIxCC 开源网络推理系统（CRS）向企业级 CI/CD 常态化增量审计与低成本本地推理的轻量化演进
- [ ] 具备“猎洞 Agent + 独立反证（Disprover）Agent”双盲博弈机制的低误报源码与智能合约审计流水线
- [ ] Security MCP Server 与 Agent Skills 的权限最小化沙箱、运行时行为审计及防工具投毒标准（如 OWASP Agentic Top 10 防护）
- [ ] 结合符号执行、污点追踪（CodeQL/Tree-sitter）与长上下文推理模型的跨微服务/多语言全链路零日漏洞挖掘
- [ ] 面向云原生与混合云 SOC 的开源本地大模型告警自动降噪、攻击链重构与可解释性工单剧本（Playbook-as-Code）
- [ ] 机器可执行安全公告（Agent-Executable Security Advisories）与自动化无损补丁回归验证生态

### ✍️ 手动留空占位槽（可直接复制扩充）

| 名称 | 链接 | 子分类 | 类型 | 一句话亮点 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :-: |
| `<!-- 待补充条目 1 -->` | `https://...` | — | — | — | 🟡 待录入 |
| `<!-- 待补充条目 2 -->` | `https://...` | — | — | — | 🟡 待录入 |
