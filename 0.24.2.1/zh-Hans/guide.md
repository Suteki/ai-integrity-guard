# AI Integrity Guard · 0.24.2.1

[使用手册](https://suteki.github.io/ai-integrity-guard/0.24.2.1/zh-Hans/) · [下载 Mac 版](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)


### 快速入门

- [概览](#overview)
- [安装并检查覆盖率](#install)
- [使用编程代理](#cases)
- [在依赖回滚之前](#limits)

### 示例项目

- [保留路线，撤销燃料储备的更改](#moonpost)

### 操作指南

- [智能体自动保护](#g-connect)
- [受保护的运行](#g-run)
- [活动动态](#g-activity)
- [继续工作](#pulse)
- [回放](#replay)
- [会话历史记录](#g-history)
- [还原点](#g-points)
- [Guard历史](#g-storage)
- [智能体防火墙](#g-rules)
- [决定哪些请求可以继续处理](#firewall)
- [技能](#g-skills)
- [统计](#g-reports)
- [隔离](#g-isolation)
- [健康检查](#g-recovery)
- [与 Veil 配对](#connected)
- [保持一条恢复路径](#recovery)

### 参考资料

- [快捷键与偏好设置](#shortcuts)
- [辅助功能](#accessibility)
- [终端和MCP](#terminal)
- [CLI 参考](#cli-reference)
- [MCP 工具](#mcp-tools)
- [离线模式](#offline)
- [控制正在运行的任务](#cancel)
- [版本说明](#release)

<a id="overview"></a>

## 概览

**AI Integrity Guard** 是一款 macOS 应用，可跟踪 AI 编程智能体的操作，并撤销不需要的文件更改。

Guard 可以在代理启动前对您的项目进行本地快照。在代理运行过程中，您可以查看它修改了哪些文件、运行了哪些工具以及连接了哪些位置。您可以对比一个或多个会话的差异，并仅恢复您选择的文件。

Guard 独立运行。搭配 [Veil](https://suteki.github.io/veil/0.24.2.1/zh-Hans/) 使用，可对你的代码的掩码副本进行监控。

[GateCheck](https://github.com/Suteki/gatecheck) 以只读方式检查 macOS 安全设置、DNS 和 Git 仓库。

![从Kiro和五名工人到两个选定文件和一个回滚记录](../media/zh-Hans/moonpost.gif)

*Moonpost 的 MP-07 航班。画面来自 Guard，智能体和流量均为虚构。演示会更改磁盘上的五个文件并回滚其中两个。CPU、配额和令牌数据仅用于示例。*

<a id="install"></a>

## 安装并检查覆盖率

[下载 Mac 版 · 0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

再次打开应用会返回同一 macOS 账户的活动窗口。CLI 和 MCP 可同时运行。

要更改语言，请打开 **设置**，并在右上角的地球图标菜单中进行选择。

![设置](../media/zh-Hans/appearance.png)

1. 打开适用于 Apple 芯片的已签名、已公证的 DMG 文件（macOS 14 或更高版本）。将 **AI Integrity Guard** 拖拽至“应用程序”文件夹并启动它。保持一个活跃的实例。在替换应用程序之前，完成所有记录。

   ![1 · AI Integrity Guard](../media/zh-Hans/welcome.png)

2. 在 **设置 → 保护** 中连接您的客户端。Codex Desktop 和 CLI、Antigravity、Gemini CLI 以及 Claude Code 可以发送钩子。如果被提示，请确认信任该客户端，然后启动一个新会话。对于其他工具，请使用 **受保护运行** 并选择其命令。

   ![2 · 智能体自动保护](../media/zh-Hans/protection.png)

3. 打开 **Health Check** 并在一次性文件上运行 **Recovery Test**。在依赖回滚之前，请检查项目文件夹、存储预留情况以及捕获状态。仅一个连接钩子并不能证明快照的存在。

   ![3 · 健康检查](../media/zh-Hans/health.png)

[智能体连接](../media/zh-Hans/protection.png) · [会话历史记录](../media/zh-Hans/history.png) · [实时活动](../media/zh-Hans/activity.png)

<a id="cases"></a>

## 使用编程代理

**地图上能看到 Codex。下一次修改可以撤销吗？** 检查[代理连接](../media/zh-Hans/protection.png)，在项目文件夹中开启新对话。等该文件夹的快照创建完成后再开始。如果空间不足，先暂停任务。事后腾出空间无法恢复修改前的文件。

![智能体自动保护](../media/zh-Hans/protection.png)

**我和两个代理改了同一个项目。** 在[会话历史](../media/zh-Hans/history.png)中选中两次运行。要保留自己对 `config.json` 的修改，请勿勾选该文件。在回滚预览中确认只列出了生成的文件。

![会话历史记录](../media/zh-Hans/history.png)

**新技能请求连接陌生域名。** 如果 Guard 询问是否允许，请拒绝当前请求。查看[技能来源和调用方](../media/zh-Hans/skills.png)，核对域名是否与预期服务相符。仅凭共享 IP 地址无法确定调用方。

![技能](../media/zh-Hans/skills.png)

**夜间的令牌用量突然上升。** 在[统计](../media/zh-Hans/statistics.png)中选择日期，比较不同代理和模型。如果增长主要来自缓存输入，请查看服务商的实际账单。

![统计](../media/zh-Hans/statistics.png)

<a id="limits"></a>

## 在依赖回滚之前

- 确认 **快照已准备就绪**，以确保与具体项目完全匹配。空间不足、缺少权限或文件夹不可用，可能导致仅留下活动记录。请保持独立备份。
- 一个文件夹快照可以包含隐藏文件和凭证。请保护导出的归档文件。在分享前请阅读报告。清除历史记录可能会删除恢复所需的版本。
- 同一文件夹中其他进程所做的更改可能出现在同一个差异中。回滚操作无法召回已上传的数据，也无法撤销远程 API 调用或恢复整个 Mac。
- 一个连接可以承载多个请求。加密流量、子进程以及外部工具可能仅部分可见。对于必须与原始环境隔离的工作，建议使用独立的访客系统。

![仅记录日志 · 无快照](../media/zh-Hans/space.png)

<a id="moonpost"></a>

## 保留路线，撤销燃料储备的更改

在 Moonpost 演示中，一个代理优化了配送路线，但同时也减少了燃料储备，并留下了一个调试文件。保留新的路线，撤销这两个不希望的更改。

[下载 Moonpost](../examples/moonpost-guard.zip) 并解压到一个新文件夹中。你可以无需模型账户来运行此练习。其中包含的 README 文件说明了复制命令的使用方法。

1. 按 **⌘N**，选择仅 `Moonpost/Before`，选择 **自定义命令**，并输入以下内容。

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

![1 · 受保护的运行](../media/zh-Hans/launch.png)

2. 选择 **准备运行**。检查路径和初始快照，然后选择 **运行**。打开 [会话](../media/zh-Hans/session.png) 并查看 [文件差异](../media/zh-Hans/files.png)。共有 48 个地块和 3 个停靠点，但燃油储备仅剩 5%。

   ![2 · 会话历史记录 · Moonpost](../media/zh-Hans/session.png) ![2 · 文件 → 之前 / 之后 / 差异](../media/zh-Hans/files.png)

3. 选择仅 `flight.json` 和 `debug.trace`。点击 **预览回滚… → 安全**。预计会进行一次替换和一次删除。若看到其他路径，请取消操作。

   ![3 · 安全预览，包含一个替换和一个删除](../media/zh-Hans/rollback.png)

4. 选择 **Roll Back · 2**。查看 [回滚记录](../media/zh-Hans/result.png)。备份已恢复至 20%。追踪信息已消失。路线、地图和测试保持不变。

   ![4 · 会话历史记录 · Moonpost](../media/zh-Hans/result.png)

还可以在 [Agent Pulse 中查看实时变更批次](../media/zh-Hans/batch.png)。在 **会话历史记录** 中选择多次运行，查看合并预览。安全模式会跳过冲突、记录缺失或来源不明的更改。选择其他策略前，请检查重叠的编辑。多个智能体协作前，请先创建还原点。

![选择会话 → 查看变更 → 预览回退](../media/zh-Hans/batch.png)

<a id="g-connect"></a>

## 智能体自动保护

**设置 → 保护 → 智能体自动保护** · 已连接的智能体默认开启此选项。取消勾选会暂停自动记录和地址检查。重新连接后仍保留此设置。

![设置 → 保护 → 智能体自动保护](../media/zh-Hans/paused.png)

先在临时项目中测试集成。请智能体只创建一个 `check.txt` 文件，然后在 Guard 中打开对应记录。

1. **设置 → 保护 → 智能体自动保护 → 连接** (⌘,). 连接要使用的客户端，然后开始新会话。

2. **检查通道**。此测试只验证连接，不会创建快照。

   ![1–2 · 智能体自动保护](../media/zh-Hans/protection.png)

3. 交付实际项目前，请确认以下状态。**快照已就绪**.

   ![3 · 快照已就绪](../media/zh-Hans/session.png)

### 客户端

- **Codex Desktop / CLI** · 在 Hooks 中批准 Guard 命令。记录从发出请求开始，直到客户端报告完成。
- **Antigravity** · 多次模型调用可能属于同一条记录。请等待主请求结束。
- **Gemini CLI** · 检查智能体回合的开始和结束事件，或会话结束事件。
- **Claude Code** · 检查请求以及停止、失败或会话结束事件。

**仅记录日志 · 无快照**。检查预留空间或换一个更小的文件夹试试。仅凭日志无法恢复文件。

![仅记录日志 · 无快照](../media/zh-Hans/space.png)

**断开连接**。等待当前任务结束后再断开客户端连接。

<a id="g-run"></a>

## 受保护的运行

选择仓库外的空文件夹，执行一次 `touch check.txt`。应该只出现一个新文件。

1. **⌘N → 选择文件夹 → 自定义命令**。使用不含密码和密钥的非交互式命令。

   ![1 · 受保护的运行](../media/zh-Hans/launch.png)

2. **保护另一个文件夹**。检查隐藏文件和其他文件夹。

   ![2 · 保护另一个文件夹](../media/zh-Hans/folders.png)

3. **准备运行 → 运行** → 文件 → 差异

   ![3 · 文件 → 之前 / 之后 / 差异](../media/zh-Hans/files.png)

**设置 → 集成 → 添加自定义代理**。选择智能体的可执行文件。选择 Node.js 等共享解释器也可能匹配无关进程。

**Cursor / GitHub Copilot** · **集成 → 复制事件设置**。检查配置片段，将所需条目合并到客户端设置中。仅复制不会更改设置。仅有事件也不会生成快照。

![设置 → 集成 → 添加自定义代理](../media/zh-Hans/integrations.png)

**设置 → 监控 → 检测后台代理进程**。文件夹事件无法识别是谁修改了文件。更改前请先创建还原点。

![设置 → 监控 → 检测后台代理进程](../media/zh-Hans/monitoring.png)

<a id="g-activity"></a>

## 活动动态

如果一个进程在读取文件，同时另一个进程在发送数据，请先查明分别是谁启动了这两个进程，再判断二者是否有关。

1. **⇧⌘L → Agent Pulse → 树**。按 PID 搜索并打开子节点。检查父进程和已运行时间。

   ![1 · Agent Pulse](../media/zh-Hans/tree.png)

2. **资源**。代理总值包含子进程。条形图相对于每列中的最大值进行归一化。

   ![2 · 资源](../media/zh-Hans/resources.png)

3. **目标位置**。箭头表示数据流向。共享地址不会建立代理间的通信。

   ![3 · 目标位置](../media/zh-Hans/destinations.png)

4. **⇧⌘A → 活动动态 → 15 分钟 → 暂停**。仅暂停显示，记录仍会继续。

5. **仅显示标记项** · 路径、代理或地址

   ![4–5 · 活动动态](../media/zh-Hans/activity.png)

**网络 → 本次运行的诊断** · 已接收 / 已发送 / 连接 / 集成请求

![网络 → 本次运行的诊断](../media/zh-Hans/session.png)

<a id="pulse"></a>

## 继续工作

![Agent Pulse](../media/zh-Hans/tree.png)

在 **Agent Pulse** 中，打开节点以查看其父节点、观察到的活动、时间以及可用的文件或网络详情。在回放模式中，Kiro 通过 RTK 和匿名化工具转发至 Codex、Antigravity、Claude Code，以及两个本地工作节点 Qwen3 和 Qwen4。该下载练习仅需一个本地命令即可完成。

![Agent Pulse · PID](../media/zh-Hans/processes.png) ![Agent Pulse · 继续工作](../media/zh-Hans/board.png)


- 按进程比较 [资源使用情况](../media/zh-Hans/resources.png)。通过时间线查看工作重叠时间，或通过目的地对连接进行分组。在设置中隐藏未使用的视图。

![资源](../media/zh-Hans/resources.png) ![Agent Pulse · 活动动态](../media/zh-Hans/timeline.png) ![目标位置](../media/zh-Hans/destinations.png) ![快捷键与偏好设置](../media/zh-Hans/views.png)

- 在 [统计](../media/zh-Hans/statistics.png) 中，按代理和模型过滤日历。颜色标识领导者，活动强度显示综合活动水平。对比输入、缓存令牌、输出及报告配额。RTK节省值为存在测量数据时的估算值，缺失值表示 Guard 无相关读数。

![统计](../media/zh-Hans/statistics.png)

- 审查 [被标记的活动](../media/zh-Hans/suspicious.png) 和 [技能](../media/zh-Hans/skills.png)。 直接传递到解释器的下载行为值得深入调查。 在移除任何技能之前，必须检查其源代码、文件及调用者。 仅发出警告并不能推断出意图。

![安全性 → 活动](../media/zh-Hans/suspicious.png) ![技能](../media/zh-Hans/skills.png)

<a id="replay"></a>

## 回放

**所有组 → 按应用分组** · 比较所有组或按应用合并进程。两个 PID 可能属于同一对话。

![Agent Pulse · 继续工作](../media/zh-Hans/board.png)

**⌥⌘L** · **全屏观察** · 先将窗口移到所需的显示器上。按 Esc 返回。

### Agent Pulse → 地图 → 回放

选择智能体、项目和通道。点击时间轴，或在时间轴获得焦点后按 ← 和 →。空格键切换播放与暂停。切换视图会保留当前位置。

![回放](../media/zh-Hans/replay.png)

**遇风险时暂停** · 在标记的事件处暂停播放。记录仍会继续。

**添加书签 → 书签** · 保存当前事件，再从旁边的菜单返回该事件。清除历史记录时书签也会移除。

![回放](../media/zh-Hans/clock.png)

### 所选区间

**对比 → 事件** · 设置 A 和 B，或按住 Shift 拖动。事件筛选器会缩小列表范围。比较区间内最早和最晚的可用快照。差异无法证明谁在何时编辑了文件。

**对比 → 快照 → 预览回退** · 在主窗口选择具有两份快照的完整会话。事件筛选器不会限制文件列表。确认前请核对路径并取消勾选要保留的更改。Guard 会跳过冲突。

![对比 → 事件](../media/zh-Hans/interval.png)

**报告** · 将选定区间或可见时间范围导出为 PDF 或 TXT。

![统计 · PDF](../media/zh-Hans/summary.png)

<a id="g-history"></a>

## 会话历史记录

如果两个智能体都修改了 `route.json`，请暂停两者并将自己的更改另存到其他位置。

1. **⌘2 → ⌘F** · 项目、文件、代理或 PID. 无快照的会话记录在日志中。无法确认文件保持不变。

   ![1 · 会话历史记录](../media/zh-Hans/history.png)

2. **更改地图** → `route.json`

   ![2 · 更改地图](../media/zh-Hans/session.png)

3. **文件 → 之前 / 之后 / 差异**。检查后续编辑中是否有需要保留的更改。

   ![3 · 文件 → 之前 / 之后 / 差异](../media/zh-Hans/files.png)

4. **选择会话 → 查看变更 → 预览回退** (⇧⌘R). 选中两次运行。清除筛选条件，核对所有选中的路径，包括待删除的文件，然后再确认。

   ![4 · 选择会话 → 查看变更 → 预览回退](../media/zh-Hans/batch.png)

### 预览回退

- **安全**。跳过冲突、历史缺失和来源不明的更改。
- **合并编辑**。保留可兼容的文本修改。跳过冲突未解决的文件。
- **完整还原**。将各项目选中的路径恢复到所选最早会话的初始状态。此操作可能会覆盖较新的更改。

![会话历史记录](../media/zh-Hans/rollback.png)

**撤销回退**。要撤销回滚，请打开新生成的记录，检查反向操作计划并确认。涉及多个项目时，逐条审核记录。

![会话历史记录 · Moonpost](../media/zh-Hans/result.png)

<a id="g-points"></a>

## 还原点

在迁移前保存初始状态，并在名称中加入日期。

1. **⇧⌘S → 恢复点名称 → 保存恢复点**。等所有写入操作结束。检查文件夹及跳过的项目。

   ![1 · 还原点](../media/zh-Hans/point.png)

2. **还原点 → 与 Mac 对比**。迁移后对比差异，仅选择需要恢复的路径。

   ![2 · 文件 → 之前 / 之后 / 差异](../media/zh-Hans/files.png)

3. **设置 → 存储 → 在Guard运行时安排 → 选择调度文件夹**。设置间隔并保持 Guard 运行。

   ![3 · 设置 → 存储 → 管理数据](../media/zh-Hans/storage.png)

4. **选择外部存储**。使用容量至少与内置磁盘相同且受支持的驱动器。读取版本时保持连接。

   ![4 · 选择外部存储](../media/zh-Hans/drives.png)

**开始 Time Machine 备份**。首先在系统设置中配置 Time Machine 磁盘。Guard 恢复点独立运行。

<a id="g-storage"></a>

## Guard历史

更换 Mac 前，结束正在进行的记录，并连接所有保存了版本的驱动器。

1. **设置 → 存储 → 管理数据** · Guard历史

   ![1 · 设置 → 存储 → 管理数据](../media/zh-Hans/storage.png) ![1 · Guard历史](../media/zh-Hans/archive.png)

2. **导出 → 密钥已保存 → 选择文件夹并导出**。将归档保存在项目之外。

   ![2 · 导出 → 密钥已保存 → 选择文件夹并导出](../media/zh-Hans/export.png)

3. **导入 → 选择归档 → 归档密钥 → 验证归档**。将密钥与归档分开保管。清空历史记录前先验证归档。

4. **导入**。仅导入自己的归档。项目保持不变。

   ![3–4 · 导入 → 选择归档 → 归档密钥 → 验证归档](../media/zh-Hans/import.png)

**清除全部**。清理也会删除固定的恢复点和已连接磁盘上的关联版本。

![清除全部](../media/zh-Hans/clear.png)

<a id="g-rules"></a>

## 智能体防火墙

为真实服务选择授权时长前，先使用虚构域名进行测试。

1. **安全性 → 智能体防火墙 → 智能保护**。仅保护支持的工具调用和托管隧道。

   ![1 · 智能体防火墙](../media/zh-Hans/firewall.png)

2. **风险列表 → 询问**。添加 `orbit.example`。此规则同样涵盖 `data.orbit.example`。

   ![2 · 风险列表 → 询问](../media/zh-Hans/threats.png)

3. **仅允许一次 / 当前会话**。允许一次调用或连接，或允许至本回合或受保护运行结束。

   ![3 · 仅允许一次 / 当前会话](../media/zh-Hans/prompt.png)

4. **异常 → 撤销**。明确的阻止规则优先。

   ![4 · 异常 → 撤销](../media/zh-Hans/access.png)

**添加规则 → 目标 → 端口 → 时长** · 1 小时 / 24 小时

![添加规则 → 目标 → 端口 → 时长](../media/zh-Hans/firewall.png)

**风险列表 → 文件** · 导入 / 导出个人列表 / 导出完整列表

**HaGeZi TIF Mini** · 下载 → 应用 → 每8小时更新一次

![HaGeZi TIF Mini](../media/zh-Hans/threats.png)

**管理 HTTPS → 关闭连接**。运行受保护命令时，使用支持身份验证的 CONNECT 代理的客户端。此操作可能中断传输，代理可重新连接

![管理 HTTPS → 关闭连接](../media/zh-Hans/connection.png)

**智能体阻止列表 → 阻止访问文件夹**。从下次受保护运行起，文件夹和全部内容都将被阻止访问。该规则适用于所有受保护启动中的代理。其他应用的权限保持不变。

![智能体阻止列表 → 阻止访问文件夹](../media/zh-Hans/blocks.png)

<a id="firewall"></a>

## 决定哪些请求可以继续处理

![一个虚构的子域名请求匹配父域名](../media/zh-Hans/prompt.png)

在 **安全 → Agent 防火墙** 中选择 **智能防护**。在 **安全 → 风险列表** 中选择 **询问**。打开 [目标列表](../media/zh-Hans/threats.png)，添加 `orbit.example`，并为支持的工具调用选择提示策略。在本例中，`data.orbit.example` 匹配该规则。可临时阻止或允许该调用，仅在本次会话中生效，或通过已保存的规则进行管理。当不再需要例外情况时，可移除该例外。

![智能体防火墙](../media/zh-Hans/firewall.png) ![风险列表 → 询问](../media/zh-Hans/threats.png)

- 使用 **监控** 来观察匹配项，使用 **先询问** 来审查未知目的地，或使用 **封锁** 来限制请求仅限于明确的权限。将规则作用范围限定在目标主机、端口、代理和持续时间。使用 **文件** 导入或导出列表。一个 URL 只贡献其主机部分。在应用该列表或开启自动刷新前，请先查看可选的 HaGeZi 列表。
- 对于兼容的受保护命令，需启用 **管理 HTTPS**。客户端需要一个已认证的 CONNECT 代理。[关闭连接](../media/zh-Hans/connection.png) 会终止一个管理流程。添加一个阻断规则，以防止新的受保护连接建立。图片中使用的是模拟流程。
- 单独检查[文件和文件夹规则](../media/zh-Hans/access.png)。运行智能体前，请先查看[当前保护模式](../media/zh-Hans/firewall.png)。

![管理 HTTPS → 关闭连接](../media/zh-Hans/connection.png) ![异常 → 撤销](../media/zh-Hans/access.png)

**此版本不含系统级网络过滤器。** 规则仅适用于受支持的客户端钩子和托管隧道。其他流量仍可能通过。请保留企业安全工具、VPN 和设备管理配置。

<a id="g-skills"></a>

## 技能

如果有陌生脚本运行，请将事件中的技能路径与已安装的副本进行比对。

![技能](../media/zh-Hans/groups.png)

1. **⇧⌘K → 技能 → 库** · 搜索技能

   ![1 · ⇧⌘K → 技能 → 库](../media/zh-Hans/library.png)

2. **安全性 → 技能 → 立即检查**。Guard 会本地检查指令和脚本而不执行它们。在上下文中查看警告标志。扫描未发现匹配项不能保证安全。

3. **启动时扫描**。展开警告，结合上下文检查对应行，并查看跳过的文件。

   ![2–3 · 技能](../media/zh-Hans/skills.png)

4. **库 → 移至废纸篓**。等技能停止使用后再移除。移除副本会影响整个文件夹及所有共享该副本的智能体。必要时可从废纸篓恢复。

   ![4 · ⇧⌘K → 技能 → 库](../media/zh-Hans/library.png)

**安全性 → 活动** · 下载并传递至解释器 / 启动或钩子变更 / 地址在风险列表中

![安全性 → 活动](../media/zh-Hans/suspicious.png)

<a id="g-reports"></a>

## 统计

用量突然上升时，请对比同一天计入和排除缓存输入后的结果。

1. **⇧⌘U → 代理与模型 → 排除缓存**。未配置令牌计数的来源，请在日历中选择会话。

2. **活动日历 → 每日 / 每周 / 累计** · 显示排名

3. **数据源及配额**。配额与所选时间段无关。

   ![1–3 · 统计](../media/zh-Hans/statistics.png)

4. **报告 → 报告内容 → 显示图表 → PDF / TXT**

   ![4 · 统计 · PDF](../media/zh-Hans/summary.png)

**概览 → 报告 → 完整报告**。选择所需章节或完整报告，共享前先查看预览。

![统计 · TXT](../media/zh-Hans/text.png)

<a id="g-isolation"></a>

## 隔离

为 64 GiB 的虚拟磁盘及工作副本预留空间。使用不含敏感数据的测试项目。

1. **隔离 → 从 IPSW 创建 → 空文件夹 → 配置基础系统**。安装工具并关闭虚拟机。

2. **选择项目 → 执行独立副本**。检查 `Input` 中的隐藏文件。在虚拟机中运行智能体。将结果保存到 `Export/Project` 或 `Export/Other`，再关闭虚拟机。

   ![1–2 · 隔离 → 从 IPSW 创建 → 空文件夹 → 配置基础系统](../media/zh-Hans/isolation.png)

3. **检查所选项 → 仅项目文件**。确认前检查相对路径及导入计划。

4. **所有变更 → 选择其他结果的保存位置**。为其他结果单独选择一个文件夹。

   ![3–4 · 检查所选项 → 仅项目文件](../media/zh-Hans/guest-import.png)

<a id="g-recovery"></a>

## 健康检查

如果能看到智能体但没有可用快照，请在下次请求前检查保护状态。

1. **设置 → 健康检查 → 保护评分 · 24小时**。已完成的自动记录中具有完整快照的比例。

2. **恢复测试**。测试使用临时项目。测试通过并不表示之前的快照已通过验证。

3. **历史记录与钥匙串**。检查密钥和日志的访问权限

   ![1–3 · 健康检查](../media/zh-Hans/health.png)

4. **正在导出诊断信息**。仅检查结果和数量。不包含路径、文件内容或密钥。

   ![4 · JSON · 健康检查](../media/zh-Hans/diagnostics.png)

**设置 → 健康检查 → 导出外观 / 导入外观**

<a id="connected"></a>

## 与 Veil 配对

在 Veil 中创建一个掩码副本，启用 Guard 保护，并在 Agent Pulse 中验证会话。[检查交接情况](../media/zh-Hans/handoff.png) 以查看报告的命令、尝试访问原始源以及被拒绝的情况。单独的 Codex 示例记录了三条命令，一次尝试访问源，以及一次被拒绝的情况。访问次数取决于客户端报告的路径。检查 Veil 中恢复的名称，并将提案另存为独立文件。最终决定在您自己的仓库中提交哪些内容。

![AI Integrity Guard · Agent Pulse](../media/zh-Hans/handoff.png)

<a id="recovery"></a>

## 保持一条恢复路径

在 **恢复点** 中，可在执行长时间任务前保存文件夹的当前工作状态。在 **设置 → 存储** 中，可检查保留策略和可用空间，或选择外部存储。定时快照需要 Guard 正在运行。Time Machine 备份是另一种独立的恢复选项。

![还原点](../media/zh-Hans/point.png) ![设置 → 存储 → 管理数据](../media/zh-Hans/storage.png)

使用 **管理数据…** 导出加密的历史记录。请将密钥单独保存，并在清除任何数据前验证归档文件。仅导入你信任的归档文件。如需报告，请选择你希望分享的段落，而不是导出完整历史记录。

![Guard历史](../media/zh-Hans/archive.png) ![管理数据…](../media/zh-Hans/export.png)

<a id="shortcuts"></a>

## 快捷键与偏好设置

在应用中使用这些快捷键前，请先关闭对话框。搜索范围为当前列表。

- `⌘,` · 设置
- `⌘1` · 概览
- `⌘2` · 会话历史记录
- `⌘N` · 受保护的运行
- `⇧⌘S` · 创建还原点
- `⌥⌘G` · 保护中心
- `⌥⌘L` · 在新窗口中打开代理概览
- `⇧⌘L` · 代理地图
- `⇧⌘A` · 活动动态
- `⇧⌘U` · 统计
- `⇧⌘K` · 技能

![快捷键与偏好设置](../media/zh-Hans/views.png)

### 设置 → 外观

系统 · 浅色 · 深色 · MIL

![设置 → 外观](../media/zh-Hans/appearance.png)

### AI Integrity Guard → 检查更新…

更新前请完成正在执行的任务并保存工作。从“应用程序”重新打开应用并检查版本。

![AI Integrity Guard → 检查更新…](../media/zh-Hans/updates.png)

### AI Integrity Guard → 提供反馈…

请说明版本、操作步骤和预期结果。发送前移除私人路径、密钥和项目内容。

![AI Integrity Guard → 提供反馈…](../media/zh-Hans/feedback.png)

<a id="accessibility"></a>

## 辅助功能

**设置 → 外观 → 辅助功能** · 选择色觉配置或单色模式。开启形状并提高对比度。每个应用可独立设置。

![辅助功能](../media/zh-Hans/appearance.png)

**调色板**

- 红色盲

- 绿色盲

- 蓝色盲

- 单色

- 使用形状和图案

- 增强对比度

<a id="terminal"></a>

## 终端和MCP

使用拥有运行通道的可执行文件。这些命令用于检查注册、存储和恢复。

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

![CLI · --help](../media/cli.png)

打开 **设置 → 健康检查 → 配置 MCP**，选择客户端并检查配置。重启客户端并调用 `guard_status`。要使用 `guard_preflight`，请启用 **已保护任务需审批** 并重启客户端。受保护的启动需要完整快照，且须在 90 秒内确认。报告可从预览中导出为 PDF 或 TXT。

![健康检查](../media/zh-Hans/health.png) ![AI Integrity Guard · MCP](../media/zh-Hans/mcp.png)

<a id="cli-reference"></a>

## CLI 参考

在终端中运行示例。请将大写占位符换成实际值，包含空格的路径要用引号括起来。

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --version
"$guard" --help
"$guard" --activity "Claude Code"
"$guard" --usage
```

![CLI · --help](../media/cli.png)

| 命令 | 结果 |
| --- | --- |
| `--version` · `--help` | 检查已安装的版本和支持的参数。 |
| `--status` | 查看通道、钩子和磁盘空间。如果出现 `mismatch`，请使用正在运行的应用副本。 |
| `--health-json` | 查看正在进行的记录和快照覆盖情况。读取日志可能需要访问钥匙串。 |
| `--activity [AGENT]` | 统计过去 24 小时内开始且已完成的自动记录。缺少字节数表示未测量。 |
| `--usage` | 查看今日的令牌用量、活跃会话和缓存的配额。 |
| `--recovery-test` | 使用临时文件测试恢复。 |
| `--report pdf NEW_FILE` · `--report txt NEW_FILE` | 将摘要保存到新文件。 |
| `--mcp-config [--with-journal] [--workflow]` | 输出客户端配置。修改后重启客户端。 |
| `--mcp [--with-journal] [--workflow]` | 通过标准输入和输出运行的本地服务器。按 Control-D 结束手动测试。 |

**AGENT** · Codex, Antigravity, Gemini CLI, Claude Code, Kiro, Ollama, OpenCode, Cursor, GitHub Copilot, LM Studio, Windsurf, Aider, Cline, Continue.

同一文件在两次运行中均有修改时会计为两次。缺少初始快照时可能会漏掉部分更改。看到零值时，请先检查快照覆盖情况。

### --mcp-monitor

`--mcp-monitor NAME -- /absolute/server [ARGS...]`

要中继受信任的本地服务器，请先保存原配置。只替换命令和参数，重启客户端，然后查看 Agent Pulse。要断开连接，请恢复原配置项。

```json
{
  "command": "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp",
  "args": ["--mcp-monitor", "catalog", "--", "/absolute/path/to/catalog", "--stdio"]
}
```

客户端可能会转发结果。请勿在参数中填写机密信息。

<a id="mcp-tools"></a>

## MCP 工具

输出客户端配置。修改后重启客户端。

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --mcp-config
```

![AI Integrity Guard · MCP](../media/zh-Hans/mcp.png)

### Codex · TOML

```toml
[mcp_servers.guard]
command = "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
args = ["--mcp"]
```

| 访问权限 | 结果 |
| --- | --- |
| `guard_status` | 查看通道、钩子和磁盘空间。如果出现 `mismatch`，请使用正在运行的应用副本。 |

### --with-journal

```toml
args = ["--mcp", "--with-journal"]
```

| MCP | 结果 |
| --- | --- |
| `guard_coverage` | 查看正在进行的记录和快照覆盖情况。读取日志可能需要访问钥匙串。 |
| `guard_activity {"agent":"Codex"}` | 统计过去 24 小时内开始且已完成的自动记录。缺少字节数表示未测量。 |
| `guard_usage` | 查看今日的令牌用量、活跃会话和缓存的配额。 |
| `guard_report {"format":"txt"}` · `guard_report {"format":"pdf"}` | 文本或以 Base64 编码的 PDF。 |

![统计 · TXT](../media/zh-Hans/text.png)

### --workflow

```toml
args = ["--mcp", "--workflow"]
```

| MCP | 结果 |
| --- | --- |
| `guard_preflight` | 编辑前检查是否准备就绪。 |
| `guard_start` | 选择并确认文件夹。等待返回 `"snapshot": "complete"`。 |
| `guard_finish` | 在同一服务器上结束会话，并在 Guard 中查看更改。不会自动回滚。 |

![会话历史记录](../media/zh-Hans/session.png)

如果出现 `"ready": false`，请先检查已签名的 Guard 应用、存储空间和正在进行的记录，再重试。断开连接后，请在 Guard 中检查初始快照。使用 Veil 时只需 `veil_start`。

客户端可能会转发结果。请勿在参数中填写机密信息。

这些设置只适用于此服务器。请单独检查客户端的其他文件和 Shell 权限。

### 找不到工具时

在现有配置项中替换参数，无需添加第二台服务器。重启客户端并查看工具列表。更新后检查可执行文件路径。若要断开连接，移除该配置项并重启客户端。

<a id="offline"></a>

## 离线模式

打开 **设置 → 隐私** 可查看 Mac 上保留了哪些数据、应用连接时的行为以及如何检查已安装版本。开启 **离线模式** 可暂停更新检查、下载、远程完整性校验和反馈功能。您仍可验证本地签名。Guard 也会暂停威胁列表的刷新、IP 查询以及通过其管理隧道的新连接。

![离线模式](../media/zh-Hans/privacy.png)

在每个应用中单独启用它。它不会隔离其他代理、浏览器或系统服务。如需接收更新，请将其关闭。

<a id="cancel"></a>

## 控制正在运行的任务

- 快照和回滚准备阶段会显示当前步骤及已用时。在恢复开始前，可按取消或按 Esc 键退出。Guard 在开始执行日志提交或文件恢复时即会完成操作。
- 一个受保护的 CLI 或 MCP 启动需要完整的基线以及本地决策，时长不得超过 90 秒。断开连接的调用者将丢失待处理请求。
- 取消 Time Machine 等待会将控制权返回给 Guard。备份可以在 macOS 中继续进行。其他代理保持其记录。

![控制正在运行的任务](../media/zh-Hans/cancel.png)

退出前查看活动任务。手动打开 Guard 即可恢复保护。请求日志摘要前，请在主窗口授权访问钥匙串。

<a id="release"></a>

## 版本说明

[版本说明 · v0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

[智能体自动保护](#g-connect) · 已连接的智能体默认开启此选项。取消勾选会暂停自动记录和地址检查。重新连接后仍保留此设置。

![智能体自动保护](../media/zh-Hans/protection.png)

[回放](#replay) · 比较所有组或按应用合并进程。两个 PID 可能属于同一对话。

![回放](../media/zh-Hans/replay.png)

[辅助功能](#accessibility) · 选择色觉配置或单色模式。开启形状并提高对比度。每个应用可独立设置。

![辅助功能](../media/zh-Hans/appearance.png)

### 安装


使用开发者 ID DMG 在 Apple 芯片上配合 macOS 14 或更高版本。请先完成录制。该应用显示版本 0.24.2.1，其下载使用四段式版本 0.24.2.1 实现自动更新。请使用下载文件夹中的相邻校验和文件验证镜像。

```sh
shasum -a 256 -c AI-Integrity-Guard-0.24.2.1-arm64-DeveloperID.dmg.sha256
```

安装后检查可用空间和快照覆盖情况。仅凭活动日志无法恢复文件。

![AI Integrity Guard → 检查更新…](../media/zh-Hans/updates.png)
