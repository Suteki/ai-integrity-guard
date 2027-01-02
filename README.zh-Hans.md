# AI Integrity Guard

[![版本 0.25.1](badges/zh-Hans/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![测试 457/457](badges/zh-Hans/total.svg)](#安全与透明度) [![单独测试 5/5](badges/zh-Hans/separate.svg)](#安全与透明度) [![安全与隐私 8/8](badges/zh-Hans/checks.svg)](#安全与透明度) [![macOS 已公证](badges/zh-Hans/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![报告 已签名](badges/zh-Hans/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip)

[开发者检查与版本历史](#安全与透明度)

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [Português do Brasil](README.pt-BR.md) · **简体中文** · [한국어](README.ko.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [繁體中文](README.zh-Hant.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [Nederlands](README.nl.md)

**[使用手册](https://suteki.github.io/ai-integrity-guard/0.25.1/zh-Hans/)** · [下载 Mac 版](https://github.com/Suteki/ai-integrity-guard/releases) · [发行说明 · 0.25.1](NOTES.zh-Hans.md)

**AI Integrity Guard** 是一款 macOS 应用，可跟踪 AI 编程智能体的操作，并撤销不需要的文件更改。

Guard 可以在代理启动前对您的项目进行本地快照。在代理运行过程中，您可以查看它修改了哪些文件、运行了哪些工具以及连接了哪些位置。您可以对比一个或多个会话的差异，并仅恢复您选择的文件。

Guard 独立运行。搭配 [Veil](https://github.com/Suteki/veil) 使用，可对你的代码的掩码副本进行监控。

[GateCheck](https://github.com/Suteki/gatecheck) 以只读方式检查 macOS 安全设置、DNS 和 Git 仓库。

[首次使用](#安装并检查覆盖率) · [使用场景](#使用编程代理) · [试用 Moonpost](#保留路线撤销燃料储备的更改) · [Veil + Guard](#与-veil-配对) · [CLI / MCP](#终端和mcp)

![从Kiro和五名工人到两个选定文件和一个回滚记录](media/zh-Hans/moonpost.gif)

*Moonpost 的 MP-07 航班。画面来自 Guard，智能体和流量均为虚构。演示会更改磁盘上的五个文件并回滚其中两个。CPU、配额和令牌数据仅用于示例。*

Moonpost 的所有数据均为虚构，包括会话和卡片 ID。

## 安装并检查覆盖率

要更改语言，请打开 **设置**，并在右上角的地球图标菜单中进行选择。

1. 打开适用于 Apple 芯片的已签名、已公证的 DMG 文件（macOS 14 或更高版本）。将 **AI Integrity Guard** 拖拽至“应用程序”文件夹并启动它。保持一个活跃的实例。在替换应用程序之前，完成所有记录。
2. 在 **设置 → 保护** 中连接您的客户端。Codex Desktop 和 CLI、Antigravity、Gemini CLI 以及 Claude Code 可以发送钩子。如果被提示，请确认信任该客户端，然后启动一个新会话。对于其他工具，请使用 **受保护运行** 并选择其命令。
3. 打开 **Health Check** 并在一次性文件上运行 **Recovery Test**。在依赖回滚之前，请检查项目文件夹、存储预留情况以及捕获状态。仅一个连接钩子并不能证明快照的存在。

[智能体连接](media/zh-Hans/protection.png) · [会话历史记录](media/zh-Hans/history.png) · [实时活动](media/zh-Hans/activity.png)

**设置 → 保护 → 智能体自动保护**

首次安装时默认勾选此项。请分别连接各客户端。取消勾选会暂停自动快照和对这些客户端所报告地址的检查。Guard 会在结束正在进行的记录前请求确认。 关闭窗口时选择 **保持后台运行** 即可继续保护。退出 Guard 后，请手动打开一次以恢复自动启动。

![安装并检查覆盖率](media/zh-Hans/protection.png)

[智能体自动保护](media/zh-Hans/integrations.png) · [监控](media/zh-Hans/monitoring.png)

## 使用编程代理

**地图上能看到 Codex。下一次修改可以撤销吗？** 检查[代理连接](media/zh-Hans/protection.png)，在项目文件夹中开启新对话。等该文件夹的快照创建完成后再开始。如果空间不足，先暂停任务。事后腾出空间无法恢复修改前的文件。

**我和两个代理改了同一个项目。** 在[会话历史](media/zh-Hans/history.png)中选中两次运行。要保留自己对 `config.json` 的修改，请勿勾选该文件。在回滚预览中确认只列出了生成的文件。

**新技能请求连接陌生域名。** 如果 Guard 询问是否允许，请拒绝当前请求。查看[技能来源和调用方](media/zh-Hans/skills.png)，核对域名是否与预期服务相符。仅凭共享 IP 地址无法确定调用方。

**夜间的令牌用量突然上升。** 在[统计](media/zh-Hans/statistics.png)中选择日期，比较不同代理和模型。如果增长主要来自缓存输入，请查看服务商的实际账单。

![活动动态](media/zh-Hans/suspicious.png)

## 安全与透明度

**0.25.1 · 2027-01-02** · 全部 457 项测试均已通过。首次运行时跳过的 5 项测试已单独运行并全部通过。下表列出已签名报告中的原始结果。

开发者会对该安装包的测试统计、压力测试、安全和隐私检查摘要进行签名。跳过的测试单独统计。

开发者检查仅涵盖列出的构建版本和场景。检查未分析加密流量的内容，也无法排除其他流程中发生数据传输的可能性。这些结果不代表独立认证。

| 版本 | 构建号 | 测试 · 项通过 | 已跳过 | 安全与隐私 | 报告 |
|---|---:|---:|---:|---:|---|
| [0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) | 115 | 452 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip) |
| [0.25.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.0.0) | 114 | 451 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.0.0/guard-privacy-0.25.0.zip) |
| [0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1) | 102 | 393 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.24.2.1/guard-privacy-0.24.2.1.zip) |

### 离线模式

打开 **设置 → 隐私** 可查看 Mac 上保留了哪些数据、应用连接时的行为以及如何检查已安装版本。开启 **离线模式** 可暂停更新检查、下载、远程完整性校验和反馈功能。您仍可验证本地签名。Guard 也会暂停威胁列表的刷新、IP 查询以及通过其管理隧道的新连接。

在每个应用中单独启用它。它不会隔离其他代理、浏览器或系统服务。如需接收更新，请将其关闭。

![离线模式](media/zh-Hans/privacy.png)

### 验证安装程序

下载同一版本的 DMG 和 `guard-privacy-0.25.1.zip`。将 ZIP 解压至空文件夹，并将 DMG 放入其中。通过另一个可信渠道核对公钥指纹。在“终端”中进入该文件夹运行以下命令。如有任何检查失败，请停止操作。

```sh
printf '%s  public.pem\n' 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5 | shasum -a 256 -c - &&
openssl dgst -sha256 -verify public.pem -signature SHA256SUMS.sig SHA256SUMS &&
shasum -a 256 -c SHA256SUMS
```

[辅助功能](media/zh-Hans/appearance.png)

## 保留路线，撤销燃料储备的更改

在 Moonpost 演示中，一个代理优化了配送路线，但同时也减少了燃料储备，并留下了一个调试文件。保留新的路线，撤销这两个不希望的更改。

[下载 Moonpost](examples/moonpost-guard.zip) 并解压到一个新文件夹中。你可以无需模型账户来运行此练习。其中包含的 README 文件说明了复制命令的使用方法。

1. 按 **⌘N**，选择仅 `Moonpost/Before`，选择 **自定义命令**，并输入以下内容。

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. 选择 **准备运行**。检查路径和初始快照，然后选择 **运行**。打开 [会话](media/zh-Hans/session.png) 并查看 [文件差异](media/zh-Hans/files.png)。共有 48 个地块和 3 个停靠点，但燃油储备仅剩 5%。
3. 选择仅 `flight.json` 和 `debug.trace`。点击 **预览回滚… → 安全**。预计会进行一次替换和一次删除。若看到其他路径，请取消操作。
4. 选择 **Roll Back · 2**。查看 [回滚记录](media/zh-Hans/result.png)。备份已恢复至 20%。追踪信息已消失。路线、地图和测试保持不变。

![安全预览，包含一个替换和一个删除](media/zh-Hans/rollback.png)

还可以在 [Agent Pulse 中查看实时变更批次](media/zh-Hans/batch.png)。在 **会话历史记录** 中选择多次运行，查看合并预览。安全模式会跳过冲突、记录缺失或来源不明的更改。选择其他策略前，请检查重叠的编辑。多个智能体协作前，请先创建还原点。

[受保护的运行](media/zh-Hans/launch.png)

## 继续工作

![Kiro, RTK，一个匿名化工具和 Agent Pulse 中的五个工作分支](media/zh-Hans/tree.png)

在 **Agent Pulse** 中，打开节点以查看其父节点、观察到的活动、时间以及可用的文件或网络详情。在回放模式中，Kiro 通过 RTK 和匿名化工具转发至 Codex、Antigravity、Claude Code，以及两个本地工作节点 Qwen3 和 Qwen4。该下载练习仅需一个本地命令即可完成。

- 按进程比较 [资源使用情况](media/zh-Hans/resources.png)。通过时间线查看工作重叠时间，或通过目的地对连接进行分组。在设置中隐藏未使用的视图。
- 在 [统计](media/zh-Hans/statistics.png) 中，按代理和模型过滤日历。颜色标识领导者，活动强度显示综合活动水平。对比输入、缓存令牌、输出及报告配额。RTK节省值为存在测量数据时的估算值，缺失值表示 Guard 无相关读数。
- 审查 [被标记的活动](media/zh-Hans/suspicious.png) 和 [技能](media/zh-Hans/skills.png)。 直接传递到解释器的下载行为值得深入调查。 在移除任何技能之前，必须检查其源代码、文件及调用者。 仅发出警告并不能推断出意图。

在实时树状图中选择 **所有组** 或 **按应用分组**。按 ⌥⌘L，将概览移到目标屏幕，再选择 **全屏观察**。按 Esc 返回。

在文本比较中启用 **仅显示更改** 和 **显示空白字符**，以找出不易察觉的更改。在 **外观 → 辅助功能** 中选择色觉配置，或启用形状和图案。

在 **所有组** 中打开 **仅活动状态**，保留活跃分支及其父节点。把窗口移到目标显示器，全屏打开卡片，按 Esc 返回。选择 **最小化为窄条** 后仍会继续监控。点击已收起的组或选择 **全部恢复**。

打开 RTK 或 bash 卡片，查看命令摘要及可用的测试名称。省略号表示隐藏了参数。检查连接的 PID 和协议。地址与端口吻合或同时出现模型请求，只能作为判断传输原因的线索。共享屏幕前请关闭 **在 Agent Pulse 中显示任务详情**。

![命令摘要](media/zh-Hans/command.png)

![网络连接](media/zh-Hans/destination.png)

### 排查两个事件之间的更改

**Agent Pulse → 地图 → 回放**

选择智能体或项目。将光标拖到文件发生变化的时刻，切换视图以查看同一时刻的网络活动。为事件添加书签。**遇风险时暂停** 只暂停回放，记录仍会继续。

**对比 → 快照**

按住 Shift 拖动以标记 A 和 B。比较事件，或通过 **报告** 将汇总数据导出为 PDF 或 TXT。在主窗口中选择记录完整的会话并预览回滚计划。快照覆盖整个会话，事件筛选条件不会缩小文件选择范围。

用书签设置 A 和 B。在 **对比 → 文件** 中点击文件事件，即使没有快照也可以跳转。风险计数和报告随所选区间变化。比较内容需要快照。筛选不会将回滚范围限制为可见文件。

![回放](media/zh-Hans/review.gif)

[概览](media/zh-Hans/replay.png) · [回放 · 对比](media/zh-Hans/interval.png) · [回放 · 文件](media/zh-Hans/interval-files.png) · [快捷键与偏好设置](media/zh-Hans/views.png)

## 决定哪些请求可以继续处理

![一个虚构的子域名请求匹配父域名](media/zh-Hans/prompt.png)

在 **安全 → Agent 防火墙** 中选择 **智能防护**。在 **安全 → 风险列表** 中选择 **询问**。打开 [目标列表](media/zh-Hans/threats.png)，添加 `orbit.example`，并为支持的工具调用选择提示策略。在本例中，`data.orbit.example` 匹配该规则。可临时阻止或允许该调用，仅在本次会话中生效，或通过已保存的规则进行管理。当不再需要例外情况时，可移除该例外。

- 使用 **监控** 来观察匹配项，使用 **先询问** 来审查未知目的地，或使用 **封锁** 来限制请求仅限于明确的权限。将规则作用范围限定在目标主机、端口、代理和持续时间。使用 **文件** 导入或导出列表。一个 URL 只贡献其主机部分。在应用该列表或开启自动刷新前，请先查看可选的 HaGeZi 列表。
- 对于兼容的受保护命令，需启用 **管理 HTTPS**。客户端需要一个已认证的 CONNECT 代理。[关闭连接](media/zh-Hans/connection.png) 会终止一个管理流程。添加一个阻断规则，以防止新的受保护连接建立。图片中使用的是模拟流程。
- 单独检查[文件和文件夹规则](media/zh-Hans/access.png)。运行智能体前，请先查看[当前保护模式](media/zh-Hans/firewall.png)。

**此版本不含系统级网络过滤器。** 规则仅适用于受支持的客户端钩子和托管隧道。其他流量仍可能通过。请保留企业安全工具、VPN 和设备管理配置。

## 与 Veil 配对

Veil → **隐私检查 → 项目排除项 → 使用 .gitignore 规则**

规则也适用于子文件夹和 Git 已跟踪的文件。取消勾选即可同时检查这些文件。

在 Veil 中创建一个掩码副本，启用 Guard 保护，并在 Agent Pulse 中验证会话。[检查交接情况](media/zh-Hans/handoff.png) 以查看报告的命令、尝试访问原始源以及被拒绝的情况。单独的 Codex 示例记录了三条命令，一次尝试访问源，以及一次被拒绝的情况。访问次数取决于客户端报告的路径。检查 Veil 中恢复的名称，并将提案另存为独立文件。最终决定在您自己的仓库中提交哪些内容。

![与 Veil 配对](media/zh-Hans/handoff.png)

## 终端和MCP

使用拥有运行通道的可执行文件。这些命令用于检查注册、存储和恢复。

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

打开 **设置 → 健康检查 → 配置 MCP**，选择客户端并检查配置。重启客户端并调用 `guard_status`。要使用 `guard_preflight`，请启用 **已保护任务需审批** 并重启客户端。受保护的启动需要完整快照，且须在 90 秒内确认。报告可从预览中导出为 PDF 或 TXT。

![健康检查](media/zh-Hans/health.png)

![GuardApp --help](media/cli.png)

`--workflow` · `guard_set_goal`

每一步都更新同一张卡片。指定 24 个字符的 ID 或组内唯一的类型，后续使用返回的 ID。对于 MCP 服务器本身，请省略 `target`。可选的 `subject` 最多为 96 个字符且不超过 240 个 UTF-8 字节。请勿包含提示词、机密、路径或个人信息。标签会在 5 分钟后消失。若要提前清除，请发送不带主题的 `clear`。

![代理报告的目标](media/zh-Hans/goal.png)

[隔离](media/zh-Hans/isolation.png)

## 保持一条恢复路径

在 **恢复点** 中，可在执行长时间任务前保存文件夹的当前工作状态。在 **设置 → 存储** 中，可检查保留策略和可用空间，或选择外部存储。定时快照需要 Guard 正在运行。Time Machine 备份是另一种独立的恢复选项。

使用 **管理数据…** 导出加密的历史记录。请将密钥单独保存，并在清除任何数据前验证归档文件。仅导入你信任的归档文件。如需报告，请选择你希望分享的段落，而不是导出完整历史记录。

![保持一条恢复路径](media/zh-Hans/storage.png)

[Guard历史](media/zh-Hans/archive.png) · [还原点](media/zh-Hans/point.png)

## 在依赖回滚之前

- 确认 **快照已准备就绪**，以确保与具体项目完全匹配。空间不足、缺少权限或文件夹不可用，可能导致仅留下活动记录。请保持独立备份。
- 一个文件夹快照可以包含隐藏文件和凭证。请保护导出的归档文件。在分享前请阅读报告。清除历史记录可能会删除恢复所需的版本。
- 同一文件夹中其他进程所做的更改可能出现在同一个差异中。回滚操作无法召回已上传的数据，也无法撤销远程 API 调用或恢复整个 Mac。
- 一个连接可以承载多个请求。加密流量、子进程以及外部工具可能仅部分可见。对于必须与原始环境隔离的工作，建议使用独立的访客系统。

![在依赖回滚之前](media/zh-Hans/space.png)
