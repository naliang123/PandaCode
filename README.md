# PandaCode

PandaCode 是一个基于 Python（>= 3.11）构建的轻量级终端 AI 编程助手（Coding Agent CLI）。通过自然语言驱动自主代码检索、文件编辑、命令验证与长会话记忆，将多模型流式调度、安全沙箱审批与 MCP 外部工具生态整合在可观测、可扩展的终端交互界面中。

## 架构概览

```mermaid
flowchart TB
    TUI["终端交互层 (Textual TUI / 异步事件消费)"]
    Engine["执行引擎层 (ReAct Loop / 快慢车道并发调度 / max_tokens 自愈)"]
    LLM["多协议流式客户端 (Anthropic 层次块 & OpenAI 交错流归一化)"]
    Tools["工具与扩展层 (内置文件/搜索/Bash 工具 + MCP stdio/HTTP 按需发现)"]
    Safety["安全与审批层 (危险命令拦截 / 路径沙箱 / 三级规则引擎 / 权限模式 / HITL)"]
    State["状态与记忆层 (两层上下文压缩 / JSONL 持久化 / 双目录自动记忆)"]

    TUI <--> Engine
    Engine --> LLM
    Engine --> Safety
    Safety --> Tools
    Engine <--> State
```

## 核心设计亮点

### 1. 多协议流式引擎与快慢车道并发调度
- **流式协议归一化**：客户端层抹平 Anthropic（层次分块事件）与 OpenAI / 兼容端点（平铺交错 delta）的流式协议差异，对外统一输出异步事件流（文本增量、工具调用、用量统计、轮次状态），使引擎与 TUI 彻底解耦。
- **快慢车道并发执行**：基于 Python `asyncio` 与异步生成器（`async generator`），对并发安全的只读工具（读文件、Glob、Grep）在流式解析阶段即触发抢跑并发执行；对写文件与命令执行工具采用延迟串行执行并经由 `Future`/`await` 挂起等待人工审批。
- **输出截断自愈与边界校验**：遇到 `max_tokens` 截断时自动分阶段抬升输出上限并续写；在请求发往模型前的唯一出口校验 `tool_use` 与 `tool_result` 的一一配对关系，对中断或异常导致的悬空调用进行临时补位（不污染磁盘日志）。

### 2. 纵深安全防护与人机协同（HITL）
- **五道纵深防线**：危险命令正则拦截（防管道/拼接绕过）→ 路径沙箱（真实物理路径与符号链接解析，禁止逃逸与敏感配置篡改）→ 三级权限规则引擎（`deny` 具有最高优先级且不可翻转）→ 四种权限模式（`default` / `acceptEdits` / `plan` / `bypassPermissions`）→ 异步挂起的人机确认弹窗（HITL）。
- **Plan Mode 安全规划**：通过动态上下文指令约束模型先调研出方案、仅允许写入隔离规划区，避免修改静态 `system` 与 `tools` 列表破坏 Prompt Cache。
- **OS 级沙箱兜底**：支持在支持的平台启用操作系统级进程/文件/网络隔离。

### 3. MCP 外部工具生态与跨厂商延迟加载
- **双传输接入**：完整实现 MCP（JSON-RPC 2.0）客户端，支持本地子进程 `stdio` 管道与远程 `Streamable HTTP` 两种传输模式，并在启动期对单个 Server 异常做隔离降级，避免拖垮主流程。
- **客户端自管理按需发现**：针对接入大量 MCP Server 后工具 Schema 挤占上下文的问题，启动时将完整工具定义缓存在本地注册表，仅在上下文暴露精简工具名；模型按需检索后再动态注入目标工具 Schema，兼容 Anthropic 与各类 OpenAI 兼容模型，显著降低工具定义 Token 占用。

### 4. 长会话上下文管理与成本控制
- **Prompt Cache 友好设计**：遵循「写入即终态」原则，保持系统提示词与历史前缀字节级稳定，避免每轮动态改动头部导致缓存失效。
- **两层渐进式压缩**：
  - **工具结果预算落盘**：对超出单次阈值或同轮聚合预算的超长工具输出自动溢写至临时磁盘目录，上下文仅留预览片段与文件路径，并对回读操作提供豁免防死循环。
  - **结构化自动摘要**：结合真实返回 Token 用量与动态安全余量触发结构化摘要，严格按完整对话轮次边界切分（防拆断 `tool_use`/`tool_result`），并内置连续失败熔断与极端超长时的尾部保护降级。

### 5. 协议无关持久化与零守护自动记忆
- **JSONL 崩溃安全存储**：采用追加式 JSONL 与「先写磁盘、再更新内存」策略保存协议无关的对话结构，支持断电/强杀后的单行容错恢复与跨模型厂商无缝续聊。
- **多层指令加载**：按全局 → 项目 → 个人本地优先级拼接项目指令文件，支持 `@` 模块化引用递归展开（含深度限制、循环引用检测、代码块围栏豁免与越界路径拦截）。
- **低开销自动记忆治理**：按「用户偏好/纠错」与「项目知识/引用」双目录独立存储，启动时仅加载 200 行轻量索引；无常驻守护进程，在每轮循环结束后通过多级廉价懒门控链与双语义 PID 文件锁触发后台静默整理，兼顾低 Token 成本与多窗口并发安全。

## 环境要求

- Python >= 3.11
- 推荐使用 [uv](https://docs.astral.sh/uv/) 管理依赖（也支持标准 `pip`）

## 快速开始

```bash
# 1. 克隆仓库
git clone https://github.com/naliang123/PandaCode.git
cd PandaCode

# 2. 安装依赖
uv sync
# 或使用 pip: pip install -e .

# 3. 初始化项目配置
mkdir -p .pandacode
# 按下方示例创建 .pandacode/config.yaml
```

### 启动运行

```bash
uv run pandacode
# 或安装后直接运行
pandacode
```

进入终端交互界面后直接输入自然语言需求即可：

```text
> 帮我在项目里找出所有旧接口的调用点并列出影响范围
> 为工具注册模块补充边界条件的单元测试
> 先进入规划模式，分析登录模块的改造方案
```

### 常用交互命令

| 命令 | 说明 |
| --- | --- |
| `/help` | 查看可用命令列表 |
| `/status` | 查看当前模型、会话与 Token 用量状态 |
| `/plan` | 切换规划模式，先调研出方案再执行修改 |
| `/permission` | 查看或切换当前权限模式 |
| `/compact` | 手动触发对话上下文压缩 |
| `/session` | 查看、切换或恢复历史会话 |
| `/memory` | 查看与管理跨会话自动记忆 |
| `/mcp` | 查看已连接的 MCP 服务器与工具状态 |
| `/clear` | 清空当前对话上下文 |

## 配置说明

配置按以下顺序分层加载与合并（后层覆盖前层）：

1. `~/.pandacode/config.yaml` — 全局默认配置
2. `<项目根目录>/.pandacode/config.yaml` — 项目共享配置
3. `<项目根目录>/.pandacode/config.local.yaml` — 本地私有覆盖（已被 `.gitignore` 忽略）

### 配置示例

```yaml
# .pandacode/config.yaml
providers:
  - name: default-provider
    protocol: anthropic                 # anthropic | openai | openai-compat
    base_url: https://api.example.com
    model: claude-sonnet-4-5
    api_key: ${ANTHROPIC_API_KEY}       # 推荐通过环境变量注入密钥
    thinking: false
    context_window: 0                   # 0 表示自动探测，正数表示显式指定
    max_output_tokens: 0

permission_mode: default                # default | acceptEdits | plan | bypassPermissions

mcp_servers:
  - name: github
    command: npx                        # stdio 本地子进程模式
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_TOKEN: ${GITHUB_TOKEN}
  - name: remote-service
    url: https://api.example.com/mcp    # Streamable HTTP 远程模式
    headers:
      Authorization: Bearer ${API_TOKEN}

sandbox:
  enabled: false                        # 可选启用 OS 级沙箱
  auto_allow: false
  network_enabled: false
```

## 运行测试

```bash
uv run pytest
```

默认运行单元测试与核心流程测试；涉及真实模型接口的端到端测试会在未配置测试环境变量时自动跳过。
