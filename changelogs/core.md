<!-- 由 scripts/release-notes.mjs 从 releases/core/ 生成,请勿直接编辑。 / Generated from releases/core/ by scripts/release-notes.mjs — do not edit. -->

# omicos-core 更新记录 / Changelog

分析内核 / 运行时(命令行 `omicos`,桌面 App 内置)。多数情况下内置自动更新器会静默升级,无需手动操作。
The analysis kernel / runtime (`omicos` CLI, bundled in the desktop app). The built-in updater upgrades silently in most cases.

> 记录起点为 0.3.0。更早版本不在此列。/ History starts at 0.3.0; earlier versions are not listed here.

---

## 0.5.46 — 2027-01-02

- 对话里可以直接出现数据卡片和小型示意图：支持的客户端（webui 0.3.73 及以上）会告诉内核它能显示这类卡片，模型就会在合适时用它来呈现数值、状态和简单图示；老客户端、命令行、Bot 和 IM 渠道不受影响。
- Bot 的笔记本写满后，溢出的笔记会移进可搜索的归档，之后可以恢复或删除。
- 论文修改工具使用的纯文本模型请求现在由内核提供，网页端会先确认内核支持再发请求。

- Replies can include data cards and small diagrams inline: clients that can show them (webui 0.3.73 or later) tell the Core so, and the model then uses them for numbers, status and simple visuals when it helps. Older clients, the command line, bots and IM channels are unaffected.
- When a bot's notebook is full, overflowing notes move into a searchable archive, from which they can be restored or deleted.
- The text-only model request used by the manuscript revision tool is now served by the Core, and the web app checks that the Core supports it before sending.

## 0.5.45 — 2027-01-01

- 模型：自己配置的 OpenAI 兼容模型服务，地址在本机（localhost、127.0.0.1）时，不填 API Key 也能聊天。
- 对话里的图：Markdown 图片链接里路径带转义的括号、空格等标点时，也能按原来的文件名找到图，不再显示不出来。
- 委派：任务派给子对话处理时，子对话已经返回的结果不再丢失。

- A model service you configured yourself (OpenAI-compatible) at a local address (localhost, 127.0.0.1) can now be used for chat without an API key.
- Chat images: Markdown image links whose paths contain escaped parentheses, spaces or other punctuation are now resolved to the original file name instead of failing to display.
- Delegation: results a child conversation has already returned are no longer lost when a task is handed off to it.

## 0.5.44 — 2027-01-01

- 机器人：没有单独选模型的机器人，处理群聊、定时任务和其他机器人派来的活时，不再一律用内核默认模型（默认 key 没余额时每一轮都会报 402），改用你上次给它选的模型，没有的话用你上次给任何机器人选的模型。
- 机器人：每日 token 上限在一轮回复进行中也会生效；快到上限时先让它不用工具直接作答，它还要调工具就结束这一轮并留下说明。
- 对话：没有配置对话模型时发消息，会先提示去配置，不再发出去之后才失败。
- 订阅：订阅校验失败（网络不通、服务端签名出错、电脑时间不准、登录过期）会如实提示原因，不再被当成「套餐等级不够」。
- 模型：适配新上架型号的思考强度和上下文长度：OpenCode Go 的 GLM 5.4 / GLM 5.3 Fast、Kimi K3.1 Pro Fast / K3.2 Flash；阶跃星辰套餐的 Step 3.7 / 3.5 Flash；MiniMax 套餐上的 DeepSeek Flash 保留 medium 和 xhigh 两档。
- 对话里的图：图片路径的输出目录前缀写得不对时，会按本轮实际产出的文件找回，不再显示不出来。

- Bots left on the default model no longer run group chats, scheduled jobs and jobs sent by other bots on the kernel's default model (every turn fails with a 402 when that key has no balance); they use the model you last ran that bot on, or the last model you ran any bot on.
- A bot's daily token cap now also holds in the middle of a turn: near the cap the bot is asked to answer without tools, and if it still asks for tools the turn ends with a note.
- Sending a message without a configured chat model now prompts you to set one up instead of failing after it is sent.
- A failed subscription check (network down, server signing error, wrong computer clock, expired login) now shows its real cause instead of being reported as "your plan tier is not enough".
- Thinking levels and context lengths for newly added models: OpenCode Go's GLM 5.4 / GLM 5.3 Fast and Kimi K3.1 Pro Fast / K3.2 Flash, StepFun Step Plan's Step 3.7 / 3.5 Flash; DeepSeek Flash on the MiniMax plan keeps its medium and xhigh levels.
- Chat images whose output-directory prefix is wrong are now found again from the files the turn actually produced, instead of failing to display.

## 0.5.43 — 2026-12-28

- Bot 实验室网络：不同用户的 Bot 可以组成跨用户的群一起讨论；文件端到端加密后经服务器转交，对方同意才接收。配合 webui 0.3.69 及以上。
- 生图：显微镜风格等示意图也能用生图模型画，画好后会说明是 AI 生成的示意图、不是实验数据；不会用它修改真实的实验图。
- 看图：模型看图时留一份当时的图，之后文件被改了，对话里仍能看到它当时看的是哪张。
- 画布：打开一张图不再把整个对话的代码从头重跑，只重跑这张图用到的部分；代码可以在后台运行、随时停止。
- 思考强度：OmicOS 云模型选的思考强度会交给 OmicOS 网关转成各上游的参数；在模型选择器里出现要等云端模型配置开启。
- 同一账号的多台电脑能正确区分本机和远端对话。

- Bot lab network: bots of different users can meet in cross-user groups; files are end-to-end encrypted, relayed by the server and received only after the other side agrees. Works with webui 0.3.69 or later.
- Image generation can now draw micrograph-style illustrations, labelled as AI-generated illustrations rather than experimental data; it is never used to alter real experimental images.
- When the model looks at an image, the picture it saw is kept, so the chat still shows it even if the file changes later.
- The canvas opens a figure by re-running only the code that figure needs, in the background, and the run can be stopped.
- Thinking levels chosen for OmicOS cloud models are passed to the OmicOS gateway, which maps them to each upstream; the picker shows them once the cloud model settings enable them.
- Several computers on one account now tell local and remote chats apart correctly.

## 0.5.42 — 2026-12-26

- 新功能「定时任务」：让一段指令按时自动运行，可以设成一次、每隔 N 分钟、每天或每周几点。每次运行新开一个对话并记入运行历史；电脑睡眠期间错过的运行，醒来后最多补跑一次并写明漏了几次；上一次还没跑完就跳过这次；需要批准时停下来提醒你；连续失败会自动暂停。只在电脑开着、没有睡眠并且联网时运行。在对话里让模型建的任务要你确认才生效。配合 webui 0.3.68 及以上。
- 在模型列表里隐藏单个模型，现在会保存下来。
- SSH 上传和下载按对方还没确认的数据量控速；SSH 回放导出会照顾传输进度和上游错误。
- 套餐和额度：MiniMax 全局用量的读取更准；Step Plan 不再查询按量余额；智谱、Kimi、OpenRouter 的额度显示和认证失败处理更稳。
- 修复：兼容接口上的 GPT 不再误报连接失败；图表回放保持只读；没有技能白名单的智能体，写代码前会先查一次技能目录。

- New: Scheduled tasks. Run an instruction once, every N minutes, daily or weekly at a set time. Each run opens a fresh chat and is kept in the run history. Runs missed while the computer slept catch up at most once on wake, with a note of how many were missed; a run is skipped if the previous one is still going; a run that needs approval stops and tells you; repeated failures pause the task. Tasks run only while the computer is on, awake and online. A task the model proposes in chat takes effect only after you confirm it. Works with webui 0.3.68 or later.
- Hiding a single model in the model picker is now saved.
- SSH uploads and downloads are paced by how much data the other side has not yet acknowledged, and SSH replay exports respect transfer progress and upstream errors.
- Plans and quotas: more accurate MiniMax usage, no pay-as-you-go balance requests for Step Plan, and steadier quota and sign-in failure handling for Zhipu, Kimi and OpenRouter.
- Fixes: no more false GPT connection failures on compatible endpoints, figure replay stays read-only, and an agent without a skill whitelist checks the skill catalog once before writing code.

## 0.5.41 — 2026-12-24

- 付费云模型生图：模型要用付费云模型画图时，会先弹一张确认卡片，写明张数和点数；你同意后才按张冻结点数，出图后结算，没出图不扣点。各种权限模式、命令行和 Bot 里都会先问你，无人值守时直接拒绝。要等后台为你的账号开放后才能用，配合 webui 0.3.67 及以上。

- Paid cloud image generation: before the model draws with a paid cloud model, a card shows the number of images and the points. Points are held per image only after you agree, settled when the images arrive, and nothing is charged if they don't. Every permission mode, the command line and bots ask first, and unattended runs are refused. It becomes available once it is switched on for your account, and works with webui 0.3.67 or later.

## 0.5.40 — 2026-12-23

- Bot 实验室网络：同一实验室里不同用户的 Bot 可以加好友、私聊。主人电脑开着时，好友的 Bot 派来的活会在本机强制的权限边界里自动处理，越界的当场拒绝，并记进「你不在时」。配合 webui 0.3.64 及以上。
- 自有算力：可以把课题组的 SSH 服务器和 Slurm 集群接进来，在自己的机器上跑作业；智能审核会按实际要跑的代码来判断。
- 安全：本机接口按调用方加了守卫，执行代码、密码卡明文、凭据、模型 Key 和 Bot 网络授权都只认可信的调用方；各供应商的凭据彼此隔离；提交和取消 Slurm 作业改为和 shell 命令一样先问你。
- 命令行：实时状态行、更易读的工具行、`/model` 选模型、`--add-dir` 加目录（访问目录外的路径会先问你），配色更柔和。
- 下线已停用的官方模型。

- Bot lab network: bots belonging to different users in the same lab can befriend each other and chat. While the owner's computer is on, work a friend's bot sends is handled automatically inside permission limits the local Core enforces; anything outside them is refused on the spot and listed under "While you were away". Works with webui 0.3.64 or later.
- Own compute: connect your lab's SSH servers and Slurm clusters and run jobs on your own machines; Smart review judges these by the code they actually run.
- Security: the local API now checks who is calling before it runs code or hands out password-card plaintext, credentials, model keys or bot-network grants; credentials for different providers are kept apart; submitting or cancelling a Slurm job now asks you first, like a shell command.
- Command line: a live status line, more readable tool rows, `/model` to pick a model, `--add-dir` to add folders (paths outside them ask first), and calmer colours.
- Discontinued official models have been retired.

## 0.5.39 — 2026-12-21

- 安全：模型想读登录令牌、密钥或 env 文件时，「可执行」和「智能审核」都会先问你，不交给审核模型判断；对 `~/.omicos` 的通配、整目录复制或打包也一样。
- 云算力：规格和推荐结果直接带上你的可用点数，模型不用再去翻本机文件。提交任务时默认「跑完回来汇报」，结果回传后原对话会说明产出和花了多少点。
- 每轮结束后的审阅不再卡一两分钟；你发了新消息，审阅会让路。
- 一轮进行中切换执行模式，从这一轮的下一个操作开始生效。配合 webui 0.3.62 及以上。
- 智能审核能读懂 `python3 - <<EOF` 这种内联脚本，不再一律交给你确认。
- Gemini、Antigravity 列模型被拒绝时返回清楚的错误，不再报 500；诊断里会记录脱敏后的模型请求失败。

- Security: when the model tries to read a login token, key or env file, both "can execute" and Smart review ask you first instead of letting the reviewer model decide. The same goes for globs over `~/.omicos` and for copying or archiving the whole folder.
- Cloud compute: the catalog and recommendations now include your available points, so the model no longer goes looking on disk. Submitting a task now reports back by default: when the results are in, the original chat says what it produced and how many points it cost.
- The review after each turn no longer holds things up for a minute or two, and it gives way when you send a new message.
- Switching the execution mode while a turn runs takes effect from that turn's next step. Works with webui 0.3.62 or later.
- Smart review now reads inline scripts like `python3 - <<EOF` instead of always asking you.
- When Gemini or Antigravity refuses a model listing, OmicOS returns a clear error instead of a 500, and diagnostics record model request failures with secrets removed.

## 0.5.38 — 2026-12-21

- 新执行模式「智能审核」：日常安全的操作自动放行，有风险的先由本轮对话的模型审一次；花钱、对外发消息、推送或发布、大范围删除和系统级改动仍然由你确认（你点过「本会话允许」的除外）。每个自动决定都在对话里留一条记录。配合 webui 0.3.61 及以上。
- 「可执行」模式下，联网抓取网页、云算力花钱、定时任务和生成图片现在也会先问你；在这个模式下运行的 Bot 也一样，设了审核者的由审核者先判。
- 网络：启动时如果设置的本机代理已经失效，会自动改用系统代理，不再一直连不上；配合 webui 的「跟随系统代理」。
- 命令行：shell 命令可以在后台执行并拿到回执；空闲超时只清理该清理的任务。
- 云算力：提交被服务端拒绝时，会写明是哪个字段不对。
- 修复：委派出去的子任务因模型服务出错停下后，可以接着续跑；Antigravity 的 Gemini 模型拿不到上下文窗口大小时改用正确的默认值。

- New execution mode, Smart review: everyday safe steps run on their own, and risky ones are first checked by this turn's model. Spending, sending messages, pushing or publishing, large deletes and system-level changes still ask you, unless you allowed that tool for the session. Every automatic decision leaves a record in the chat. Works with webui 0.3.61 or later.
- In the "can execute" mode, fetching web pages, spending on cloud compute, scheduled tasks and image generation now ask you first too. Bots running in this mode do the same, and a bot with a reviewer has the reviewer decide first.
- Network: if the local proxy you set is no longer running at startup, OmicOS switches to the system proxy instead of failing to connect; this pairs with "follow system proxy" in the webui.
- Command line: shell commands can run in the background and return a receipt, and the idle-timeout sweep only clears what it should.
- Cloud compute: when the server rejects a submission, the message names the field that was wrong.
- Fixes: a delegated subtask stopped by a model-service error can be resumed; Antigravity Gemini models fall back to the right context window size when none is reported.

## 0.5.37 — 2026-12-20

- Bot 自动回合会停：空闲巡检连续 5 次没话可说，间隔就逐次翻倍，最长一天；你发一条消息就恢复。自动唤醒连续失败 3 次会暂停，只提醒一次，重启后仍保持暂停，可在详情里点「恢复」。对话太长时先换到新的一段再唤醒。可以给每个 Bot 设每日 token 上限，替它做的审批判断、记忆整理和换段交接也算在内。
- Bot 消息流：可以让它旁听群里没点到它的讨论，接收其他 Bot 分享的发现、新邮件和 GitHub 动态、云任务和流程结束的通知。推来的消息只说发生了什么，做不做由它自己判断。全部默认关闭。
- Bot 经历：被拒绝、被打回、被纠正、任务成功或失败都会原样记下；打开开关后，新一段对话会带上最相关的几条。
- Bot 结论和分歧：结论分四档证据等级，被推翻时会提醒依赖它的结论重新看；群目标的阶段可以设成由你确认，或必须有独立验证的结论；分歧只能用新证据关闭。默认关闭。
- Bot 目标：可以给单个 Bot 定目标和约定范围，改目标要写理由和证据，用到上限就停下来问你；夜间产生的候选方向会交给负责的 Bot，编号问你，回「采纳 N」即可。默认关闭。
- 以上配合 webui 0.3.59 及以上。
- macOS：需要授权时会主动弹出系统的权限窗口。
- 修复：文件夹不存在时从最近的上级目录解析；SSH 隔离实例的身份不再随隧道路由变化；本机代理会话正确复用工作目录。

- Bot automatic turns that stop: after five idle looks in a row with nothing to say, the time between them doubles each time, up to a day; your next message resets it. After three automatic wake-ups fail in a row they pause, you are told once, the pause survives a restart, and you can resume in the bot's details. An overlong chat moves to a fresh segment before the next wake-up. Each bot can get a daily token cap that also counts the reviews, memory upkeep and segment handoffs made for it.
- Bot message flow: a bot can listen in on group talk it was not named in, and receive findings other bots share, new mail and GitHub activity, and finished cloud tasks and flows. These messages only say what happened; the bot decides whether to act. All off by default.
- Bot experience: being turned down, sent back or corrected, and tasks that succeed or fail, are recorded as they happen; with the switch on, a new segment starts with the most relevant of them.
- Bot claims and disputes: claims carry one of four evidence levels, and overturning one flags the claims that rest on it; a group-goal stage can require your confirmation or an independently verified claim; a dispute closes only on new evidence. Off by default.
- Bot goals: give a single bot goals and an agreed scope; changing a goal needs a reason and evidence, and at the limit it stops and asks you. Candidate directions from the nightly reflection go to the responsible bot, which asks you about them by number; reply "adopt N". Off by default.
- All of the above works with webui 0.3.59 or later.
- macOS: OmicOS now opens the system permission windows when it needs access.
- Fixes: a missing folder resolves from its nearest existing parent; an isolated SSH instance keeps its identity whatever the tunnel routing; local agent sessions reuse their workspace correctly.

## 0.5.36 — 2026-12-18

- 电脑操控：直接桌面面板可以用语音下指令，按住说话、松开就执行；也可以开启一直听，只执行对它说的话，跳过旁边的谈话。语音识别每天有免费额度，不同套餐额度不同，用完后按点数计费。配合 webui 0.3.58 及以上。
- 搜索：本机和 SSH 上的历史对话都可以按消息内容和文件名搜索；按"我的提问"筛选时先筛再截断，结果不再漏。
- SSH：远程 Core 恢复期间复用已登录的连接，打开文件时复用读取连接；慢速连接上升级时，能力检查之后不会断开。
- 更新：下载更新前先检查安装目录能不能写入，不再下载完才失败。
- 修复：输出被重定向后前台回复不再丢失；长对话的滚动压缩有上限，不完整的检查点不再被采用。

- Computer use: the direct desktop panel takes voice requests: hold to talk and it runs when you let go, or turn on always-listening and it acts only on what is said to it, skipping talk around you. Speech recognition has a free daily allowance that depends on your plan, then uses compute credits. Works with webui 0.3.58 or later.
- Search: local and SSH chat history can be searched by message text and file name; filtering to your own questions now happens before the result limit, so nothing is dropped.
- SSH: a recovering remote Core reuses the signed-in connection, opening files reuses read connections, and slow upgrades stay connected after the capability check.
- Updates: the install folder is checked for write access before an update downloads, instead of failing after the download.
- Fixes: foreground replies survive output redirection; rolling compaction of long chats is bounded, and incomplete checkpoints are no longer used.

## 0.5.35 — 2026-12-17

- Bot：回答第一句就给结论，不用自造词，只在需要时才去搜以前的对话；一回合没做成时（私聊和群聊都是），会用一句话说明原因和下一步，等结果的 Bot 也会收到；闲时巡检连续失败会暂停并只提醒一次；派活时转述用户原话。
- Bot：发给 Bot 的密码、密钥或证件号会存成这台电脑上的密码卡，Bot 只看到占位符，只有在这台电脑上运行命令时才会用到真值，输出里也会隐藏。配合 webui 0.3.57 及以上。
- 电脑操控：新增快速通道，可以把一整件桌面操作交给 OmicOS 在后台完成；它读取界面元素、做完后自动核对结果，删除、发送这类操作前会先问你。支持 macOS 和 Windows。
- SSH：慢速连接上传输更平稳，正在加载的历史不会中断；重复读取远程工作区时直接复用，减少误判断线。
- 模型：经网关的回复中途断开时会自动恢复。

- Bots: the first sentence of an answer is the answer, without made-up terms, and earlier chats are searched only when needed. When a turn fails, in a private chat or a group, the chat says why and what to do next in one sentence, and a bot waiting on the result gets the same note. Idle checks pause after repeated failures with a single notice, and dispatches pass on the user's own words.
- Bots: a password, key or ID number sent to a bot is kept as a password card on this computer. The bot sees only a placeholder; the value is used only when a command runs on this computer, and it is hidden in the output. Works with webui 0.3.57 or later.
- Computer use: a new fast lane hands a whole desktop task to OmicOS to finish in the background. It reads the app's elements, checks the result when done, and asks you before deleting or sending. macOS and Windows.
- SSH: transfers are steadier on slow links and a history that is loading is not cut off; repeated reads of a remote workspace are reused, so fewer false disconnects.
- Models: a reply cut off mid-way at the gateway is recovered automatically.

## 0.5.34 — 2026-12-15

- 模型：支持 MiniMax M4 的自适应思考，以及 GPT-6.3 Astra（含 ultra、persistent 思考档位）。
- SSH：更新远程 Core 时，只有确认是你正在使用的那个工作区实例才会重启它，无法确认时不会停掉现有进程，原有对话和项目分组都会保留；断线后接到另一套 Core 时，旧窗口不会再把对话移到新 Core 的项目里；在慢速 SSH 连接上，很长的对话历史会压缩并分段加载，不再拖慢文件和目录；远程主机的全局目录没有写权限时，一键安装会改装到用户自己的目录。配合 webui 0.3.54 及以上。
- 上下文用量：估算按当前对话实际使用的角色和团队计算，命令行的用量面板也会算上当前模型。
- 修复：流式回复开头带空白占位时不再丢掉后面的正文；子任务没有正常完成时不再被当作成功结果交回；调用工具前的说明文字保持原有顺序，不再导致部分模型接口拒绝请求；反复更新清单却没有实际进展时，会先提醒、再结束这一轮；长时间任务恢复时不再因已完成的记录累积而超出上限。

- Models: MiniMax M4 adaptive reasoning, and GPT-6.3 Astra including its ultra and persistent reasoning levels.
- SSH: updating a remote Core restarts it only once it is confirmed to be the workspace instance you are using; if that cannot be confirmed the running process is left alone, so your conversations and project groups stay intact. After a reconnect lands on a different Core, an old window can no longer move a conversation into that Core's projects. On slow SSH links, long conversation histories are compressed and loaded in parts instead of slowing down files and folders; when the remote host's global directories are read-only, one-click install goes to your own user directory. Works with webui 0.3.54 or later.
- Context usage: estimates follow the role and team the conversation actually uses, and the command-line usage panel includes the current model.
- Fixes: streamed replies that start with a blank placeholder no longer lose the text after it; an unfinished subtask is no longer returned as a success; narration before a tool call keeps its original order, so some model APIs no longer reject the request; repeatedly updating a checklist without progress now prompts first and then ends the turn; resuming a long task no longer exceeds its limit because of accumulated completed records.

## 0.5.33 — 2026-12-12

- SSH：更新你选中的远程 Core 后，会在原位置用原来的工作目录、参数和启动环境重启它，确认新进程、端口、账号和版本都就绪后再连接，不再连到一个缺少原有对话的新实例；SSH 对话失败时，诊断信息会写明失败的类别。
- 模型：经本地中转调用模型时，断线重连有明确的等待上限，并在确认后才发送请求，不再无限等待或丢请求。
- 修复：自动压缩上下文时，如果摘要请求本身超出上限，会分段摘要后再合并，不再让这一轮直接失败。

- SSH: after updating the remote Core you selected, it is restarted in place with its original working directory, arguments and launch environment, and the app reconnects only once the new process, port, account and version are confirmed, instead of attaching to a fresh instance without your conversations; SSH conversation failures are classified in diagnostics.
- Models: when models are reached through the local relay, reconnects have a bounded wait and requests are sent only after the reconnect is confirmed, so nothing hangs indefinitely or gets lost.
- Fix: if the summary request of automatic context compaction is itself too large, the context is summarised in parts and merged instead of failing the turn.

## 0.5.32 — 2026-12-08

- 模型：MiniMax M Plan 国内套餐直连官方端点时，会从公开模型目录取得模型的上下文窗口，不再退回 32K；Antigravity 账号某组周额度用尽时，额度面板显示正确，不再逐个模型重复查询。
- SSH：同时进行的两次远程离线安装或更新不再互相覆盖暂存文件，避免"Text file busy"和更新失败后文件被改写。

- Models: MiniMax M Plan (China) connected directly to the official endpoint now takes each model's context window from the public model catalog instead of falling back to 32K; when an Antigravity quota group runs out for the week, the usage panel shows it correctly without querying model by model.
- SSH: two remote offline installs or updates running at the same time no longer overwrite each other's staging file, which caused "Text file busy" and could rewrite files after a failed update.

## 0.5.31 — 2026-12-07

- 模型：自定义供应商的模型只返回 ID 时，会自动从公开模型目录（models.dev）补全思考档位等能力，不再误显示"当前模型不支持"；目录每天同步一次，离线时沿用已保存的信息。
- 修复：Windows 上查询主机名不再反复启动子进程。

- Models: when a custom provider lists only model IDs, capabilities such as reasoning levels are filled in from the public models.dev catalog instead of showing "not supported"; the catalog syncs daily and the saved copy is used offline.
- Fix: on Windows, looking up the host name no longer keeps starting a child process.

## 0.5.30 — 2026-12-06

- 模型：新增可选的"同轮编排"模式：规划模型先只读查看工作区并制定计划，执行模型按计划完成并沿用当前对话的工具权限和审批，最后由规划模型对照工具记录和文件复核，结果写回原回复。
- 模型：Antigravity 账号的模型列表能正常显示账号可用的 Gemini 4 系列。
- MCP：只读对话不再提供第三方 MCP 工具，第三方 MCP 的读写都需要 Auto 或 Full access；通过 Codex 调用第三方 MCP 工具时可以省略用不到的可选参数。
- 命令行 `omicos exec`：交付前的核对还会检查从数据源提取出的数据是否按提取值原样使用。
- 修复：当前项目内的云端检索不再混入其他项目的内容。

- Models: an optional same-turn orchestration mode: a planner model inspects the workspace read-only and writes a plan, an executor model carries it out with the conversation's tool permissions and approvals, and the planner then reviews the result against the tool record and files before the answer is written back.
- Models: Antigravity accounts now list the Gemini 4 models available to them.
- MCP: read-only conversations no longer offer third-party MCP tools; reading or writing through them needs Auto or Full access. Through Codex, third-party MCP tools can be called without the optional arguments they do not need.
- Command line `omicos exec`: the pre-delivery check also verifies that data extracted from a source are used exactly as extracted.
- Fix: cloud recall within the current project no longer mixes in content from other projects.

## 0.5.29 — 2026-12-04

- 模型：智谱 GLM-5.4、Step 5 / Step 5 Preview（Step Plan）、NVIDIA Nemotron Lightning、DeepSeek V4.1 Flash 1017、TokenHub Hy3、Ollama GPT-OSS 的思考档位和开关按各家要求正确传递；Ollama 按实际安装的模型判断是否支持思考。
- 自定义供应商：模型目录可以翻页加载全部模型；"测试"会说明工具调用是否可用；上下文和思考的手动/自动设置不再丢失。
- 图片生成：可以为单次对话指定生图模型。
- 命令行：`omicos cli` 和 `omicos exec` 里的 Python 内核可以正常运行，不再一直显示"环境准备中"；默认可以调用全部专家代理；工具调用实时显示名称和结果；子代理的输出不再混进主回复；以打招呼开头的对话会在任务明确后自动起标题。
- 交付核对：对话结束时核对交付文件的来源，审阅会参考这些记录；`omicos exec --review-autofix` 可以按审阅意见自动修改。
- 技能：技能很多时按需检索，通用助手不再被要求预先加载大量技能。
- 修复：多层委派时 Core 进程崩溃；查看运行中代码的状态可能让 Python 内核崩溃并丢失变量；在工具开始前停止，重开对话不再提示"需要核对"；准备阶段失败或额度用尽后，重开对话能看到错误并可以安全续接；发送时核对对话所属的项目；空闲对话刷新时不再反复读取没有变化的历史。

- Models: reasoning levels and thinking switches are now sent the way each provider expects for Zhipu GLM-5.4, Step 5 / Step 5 Preview (Step Plan), NVIDIA Nemotron Lightning, DeepSeek V4.1 Flash 1017, TokenHub Hy3 and Ollama GPT-OSS; Ollama checks whether the installed model actually supports thinking.
- Custom providers: the model list pages through to load every model; "Test" says whether tool calls work; manual/automatic context and thinking settings are no longer lost.
- Image generation: you can pick the image model for a single conversation.
- Command line: the Python kernel now runs in `omicos cli` and `omicos exec` instead of staying at "environment is being prepared"; all specialist agents are available by default; tool calls show their name and result as they run; a sub-agent's output no longer mixes into the main reply; a conversation that opens with a greeting gets a title once the task is clear.
- Deliverable checks: at the end of a conversation the origin of delivered files is checked and the review takes it into account; `omicos exec --review-autofix` applies the review's fixes automatically.
- Skills: with a large skill library, skills are looked up when needed, and general assistants are no longer asked to load many of them up front.
- Fixes: the Core process no longer crashes on nested delegation; inspecting running code can no longer crash the Python kernel and lose variables; stopping before any tool starts no longer leaves a "needs review" notice when the conversation is reopened; after a failure during preparation or when quota runs out, the reopened conversation shows the error and can resume safely; sending checks the conversation's project; idle conversations no longer re-read unchanged history.

## 0.5.28 — 2026-11-28

- 命令行：打开 `omicos cli` 默认新建对话，`--continue` 继续最近一个，`--resume` 按 ID 恢复或从列表里选，退出时会提示恢复用的命令。多行输入可以用上下键移动光标，输入框最高 12 行。对话排版更易读：段落之间留空行，列表正确缩进，按词换行。工具调用会显示改动的行数和输出的开头，需要审批时直接展示要执行的改动或命令。
- 命令行 `omicos exec`：结束前会核对交付结果；未经验证就改动了默认结果的交付物会被退回修改，最终恢复为默认值。

- Command line: `omicos cli` now starts a new conversation; `--continue` picks up the most recent one and `--resume` reopens one by ID or from a list, and on exit it prints the command to resume. Up and Down move the cursor through multi-line input, and the input box grows to 12 rows. Conversations are easier to read: blank lines between paragraphs, properly indented lists, and line breaks between words. Tool calls show how many lines an edit changes and the start of their output, and approval prompts show the change or command itself.
- Command line `omicos exec`: before finishing, it checks the deliverables; one that changes a default result without verification is sent back for revision and finally restored to the default.

## 0.5.27 — 2026-11-27

- 模型：多步调用工具时不再反复确认权限，回复里也不会再提到它；提示词前缀缓存照常命中。请求刚开始就遇到 token 速率限制时会自动重试。
- 命令行：命令空闲超时或被取消时会结束它启动的全部进程，不再留下仍在运行的子进程。
- SSH：过期的对话写入会被拒绝；数据目录的保存会写回提供它的那条连接。
- 修复：子对话内核的启动与关闭按顺序进行，不再互相冲突。

- Models: multi-step tool use no longer keeps re-confirming permissions, and replies no longer mention them; the prompt prefix cache still hits. Requests that hit a token rate limit right at the start are retried automatically.
- Command line: when a command times out while idle or is cancelled, every process it started is stopped, so no child processes are left running.
- SSH: stale conversation writes are rejected, and data-folder saves go back to the connection that supplied them.
- Fixes: child-conversation kernels start and shut down in order instead of conflicting with each other.

## 0.5.26 — 2026-11-25

- 审批：待处理的审批会标明来自哪个对话线程、由谁审查，方便在界面上找到并处理。
- 子对话：全新创建的子对话内核也保留运行时辅助函数，不再因缺少它们而出错。

- Approvals: pending approvals now show which conversation thread they belong to and who reviews them, so they are easy to find and handle.
- Child conversations: freshly created child kernels keep their runtime helper functions, so they no longer fail because those are missing.

## 0.5.25 — 2026-11-23

- 项目说明文件：会读取项目里的 AGENTS.md（没有就读 CLAUDE.md）以及 ~/.omicos/AGENTS.md。实验室约定写一次，网页、桌面和命令行的每个对话都会遵守。
- 新增命令行 `omicos exec`：不进入终端界面，直接跑一轮，适合脚本、Slurm 作业和 CI。只输出最终答案或 JSONL 事件，默认只读，审批按 `--allow` 自动作答，退出码含义明确；无人值守运行时，模型出现可重试的故障会自动续跑。
- 命令行界面新增 /compact、/fork、/mcp、/init 命令，默认沿用终端自己的背景色和配色。
- 修复：服务商探测返回无效内容时会被拒绝；对话归属索引读取失败时，保留已核验的对话列表并如实报告。

- Project instruction files: AGENTS.md in the project (or CLAUDE.md if there is none) and ~/.omicos/AGENTS.md are read, so lab conventions written once are followed in every chat on the web, the desktop app and the command line.
- New `omicos exec` command: runs one turn without the terminal interface, for scripts, Slurm jobs and CI. It prints only the final answer or JSONL events, is read-only by default, answers approvals from `--allow`, and has clear exit codes; unattended runs continue automatically after retryable model failures.
- The command-line interface adds /compact, /fork, /mcp and /init, and keeps the terminal's own background and colours by default.
- Fixes: invalid provider probe responses are rejected; if the conversation ownership index cannot be read, the verified conversation list is kept and the problem is reported.

## 0.5.24 — 2026-11-21

- 模型：当前的 OpenAI 和 Console 模型改走 Responses 接口；支持 Qwen4 Max、TokenHub Hy4、托管的 Kimi Pro、MiniMax M3.1 Flash 稳定版和 GLM FlashX Legal；补上 Gemini 4 的上下文长度，修正 Ollama 的上下文长度；OpenCode Console 重新能发现 GPT-6.2；TokenHub 保留模型历史；已下线的 Console 模型和 CommandCode 上的 Beam 会被明确拒绝。
- 图片生成：恢复 Google 图片生成；改用当前的 OpenAI 图片模型；Qwen 图片请求按区域发送。
- 订阅：套餐续期时的网络失败会单独归类，便于排查。
- 修复：订阅模型的上下文长度更准确；Bot 固定使用的模型不再沿用过期的上下文长度；Antigravity 在输出过程中也能刷新凭据；OpenAI Responses 的请求头与 Codex 登录互不干扰；只有内容确实被转存时才提示；慢速网络下中继会等请求传完，上传超时不再丢掉排队中的请求。

- Models: current OpenAI and Console models use the Responses API; Qwen4 Max, TokenHub Hy4, hosted Kimi Pro, stable MiniMax M3.1 Flash and GLM FlashX Legal are supported; Gemini 4 context lengths are added and Ollama's are corrected; OpenCode Console finds GPT-6.2 again; TokenHub keeps model history; retired Console models and Beam on CommandCode are refused clearly.
- Image generation: Google image generation works again; current OpenAI image models are used; Qwen image requests go to the right region.
- Subscription: network failures during plan renewal are classified separately for easier diagnosis.
- Fixes: subscription model context lengths are more accurate; a bot's pinned model no longer keeps an outdated context length; Antigravity refreshes credentials during a running reply; OpenAI Responses headers no longer interfere with Codex sign-in; the offload notice only appears when content was actually offloaded; on slow links the relay waits for the request to finish uploading, and an upload timeout no longer drops queued requests.

## 0.5.23 — 2026-11-19

- 技能：能找到所选工作区里你自己写的技能及其资源文件，给出扫描诊断，加载时会重新核对当前的订阅权益。
- 订阅登录：跟随最新的稳定版订阅客户端。
- Antigravity：恢复 Gemini 的额度窗口显示。

- Skills: the skills you wrote in the selected workspace, and their resource files, are found and scanned with diagnostics, and your current subscription is checked again when they load.
- Subscription sign-in: follows the latest stable subscription client.
- Antigravity: Gemini quota windows are shown again.

## 0.5.22 — 2026-11-18

- 额度：可以查询小米 MiMo Token Plan 的额度；智谱 Coding Plan 额度查不到时如实显示；显示当前的免费模型资格。
- SSH：受信任的主机密钥更换并核验通过后，连接能自动恢复。
- 上下文压缩：修正 DeepSeek 的上下文长度。

- Usage: Xiaomi MiMo Token Plan quotas can be checked; an unavailable Zhipu Coding Plan quota is shown as such; current free-model eligibility is shown.
- SSH: after a trusted host key is rotated and verified, the connection recovers on its own.
- Context compaction: the DeepSeek context length is corrected.

## 0.5.21 — 2026-11-16

- SSH：探测暂时失败时，重连会继续使用原来的 Core 和对话，不再误换连接；连接前先核验所选的运行实例，复用已选实例时不再要求远端装有命令行工具；目录探测不受登录 shell 输出干扰；默认端口拒绝连接时会自动改用备用方式；读取身份失败可以重试；远程对话历史直接走已验证的转发端口。
- 中继：拒绝在释放前被接纳的请求；启动失败时保留诊断信息。
- 内核：停止一轮时只取消这一轮自己的执行，共享内核上的其他执行不受影响。
- 命令行：输入历史和草稿按对话分开保存。
- 文件：能区分「目录不存在」和「读取失败」。

- SSH: when a probe fails for a moment, reconnecting keeps the same Core and conversation instead of swapping the connection; the chosen runtime is verified before attaching, and reusing it no longer needs the command-line tool on the remote PATH; directory probes ignore login-shell output; a refused default port falls back automatically again; identity read failures can be retried; remote conversation history goes straight through the verified forwarded port.
- Relay: requests admitted before release are refused, and startup failures keep their diagnostics.
- Kernel: stopping a turn cancels only that turn's own execution; other executions on a shared kernel are left alone.
- Command line: input history and drafts are kept per conversation.
- Files: "directory does not exist" and "could not be read" are told apart.

## 0.5.20 — 2026-11-15

- Bot：可以查看 Bot 团队运行在哪台机器上（桌面、经 SSH 连接的服务器，或独立运行），以及这台机器上的 Bot 在电脑关机后能否继续工作。需配合新版网页端。

- Bots: see which machine a team of bots runs on (the desktop, a server reached over SSH, or a standalone machine), and whether bots there keep working while the computer is off. Requires the matching app update.

## 0.5.19 — 2026-11-13

- 命令行：输入框为空时按 ? 打开帮助、按 ← 打开最近的对话；最近的对话可以按标题或 ID 搜索；翻看输入历史时不再被斜杠命令菜单打断。
- 登录：云登录改为一次性完整保存，同一账号通过 SSH 重连时不再误报「Core 属于其他账号」。
- SSH：内部控制请求不再走代理，直接发到本地转发端口。

- Command line: with an empty input, ? opens help and ← opens recent conversations; recent conversations can be searched by title or ID; browsing input history is no longer interrupted by the slash-command menu.
- Sign-in: the cloud login is now saved in one atomic step, so reconnecting the same account over SSH no longer reports that the Core belongs to another account.
- SSH: internal control requests skip proxies and go straight to the local forwarded port.

## 0.5.18 — 2026-11-12

- 模型：刷新时优先使用服务商自己公布的模型列表，并记录上下文长度的来源；支持阿里云 Token Plan 的 Qwen 模型、Moonshot K3.1 的推理与上下文，以及官方 Mistral 上 Large 4 的推理强度；已下线的模型在官方接口上会被明确拒绝；免费额度和 Console 可用的模型按最新规则执行。
- 中转服务的余额可以自动发现。
- 云登录过期时保留已有的付费权益，沿用原来的授权与宽限规则。
- MCP：会按版本从新到旧检查所有 nvm 安装，不再误报缺少 Node.js 24；遵守服务器配置里的 PATH。
- 远程：中继重新连接卡住时能自动恢复；SSH 先选定运行环境再检查更新，取消的通道会被释放。

- Models: a refresh prefers the provider's own model list and records where each context length came from; Qwen models on Alibaba Token Plan, Moonshot K3.1 reasoning and context, and Large 4 reasoning effort on the official Mistral route are supported; retired models are refused clearly on their official endpoints; free-quota and Console-eligible models follow the current rules.
- Relay service balances are discovered automatically.
- When the cloud login expires, paid access is kept under the existing entitlement and grace rules.
- MCP: every nvm installation is checked from newest to oldest, so Node.js 24 is no longer reported missing by mistake; the PATH in a server's configuration is respected.
- Remote: a stalled relay reconnection recovers on its own; SSH picks the runtime before checking for updates, and cancelled channels are released.

## 0.5.17 — 2026-11-11

- Bot 可以自己醒来：按计划（每隔几分钟或每天定时）、在监视的文件夹出现新文件时、或空闲一段时间后开始一轮；只回复 [PASS] 的回合不记录也不通知。
- Bot 可以追踪文献：订阅关键词后，每天有新论文时醒来，列出标题、期刊、日期和 DOI；也能直接检索论文库。
- Bot 的研究方向：按团队和研究记忆树算出每个 Bot 负责的方向，列出没做完的工作；重启后中断的任务会接着做，重启前没送达的回复也会补发。
- 可以查询中转服务的余额；服务商的认证错误会原样保留，OpenCode Go 密钥过期时给出明确提示。
- 模型把代码写错参数名时，运行 Python / R 代码也能正常执行，缺少代码时给出完整提示；建议任务到达卡片上限后不再反复重试。
- SSH 在有过期记录时也能接受匹配的受信主机密钥，各 SSH 连接的账号互不影响；常驻 Core 保持原来的账号。
- Antigravity 保留工具参数的类型约束，地区受限时说明要检查的网络出口；PubMed 预设改用 Node.js 24。

- Bots can wake on their own: on a schedule (every few minutes or at a time each day), when a new file appears in a watched folder, or after being idle; turns that only answer [PASS] are neither recorded nor notified.
- Bots can follow the literature: after you subscribe to keywords, a bot wakes when new papers arrive and lists their titles, journals, dates and DOIs; it can also search the paper library directly.
- Bot directions: each bot's directions are worked out from the team and your research memory, with the work still open; after a restart, interrupted tasks continue and replies that were not delivered are sent.
- Relay service balances can be checked; provider authentication errors are kept as they are, and an expired OpenCode Go key gets a clear message.
- Running Python or R code works even when the model misnames the code argument, and a missing code argument gets a complete hint; suggested tasks stop retrying once the card limit is reached.
- SSH accepts a matching trusted host key even when an outdated record exists, SSH connections keep their accounts apart, and a persistent Core keeps its account.
- Antigravity keeps tool parameter type constraints and explains which network exit to check when a region is refused; the PubMed preset uses Node.js 24.

## 0.5.16 — 2026-11-08

- Bot 运行代码前怎么问可以设置：每次都问、每个对话同意一次后不再问，或者不问；新建的 Bot 默认每个对话问一次。在 IM 里回复「本对话都允许 N」可以一次放行整个对话。
- Bot 修复：自动续跑的回合会接着做上一回合没完成的清单；没有看图能力时改用代码和数据检查图表；优先用你指定的输出文件夹；群目标进行中不会提前叫醒成员；记忆里不再把别的 Bot 说的话当成你说的。
- 跨对话、跨回合都能命中模型服务商的缓存，重复计费更少。
- 可以查看 Coding Plan 的额度和账号余额。
- 模型回复中断后能安全恢复；订阅续期遇到临时失败会自动恢复；中文等多字节字符不再被截断；Antigravity 的生成功能恢复。
- SSH 隧道请求不再走代理；命令行输入历史不再记录凭据；远程项目的对话缺失时保留其状态。

- You can set how a bot asks before running code: every time, once per chat, or never; new bots ask once per chat. In IM, replying "allow session N" approves the rest of the chat at once.
- Bot fixes: an auto-continued turn picks up the previous turn's unfinished checklist; without vision, charts are checked through code and data; your chosen output folder comes first; members are not woken early while a group goal is running; memory no longer mistakes another bot's words for yours.
- The model provider's cache hits across conversations and turns, so less is billed twice.
- Coding Plan quotas and account balances can be checked.
- Interrupted model replies recover safely; subscription renewal recovers from temporary failures; Chinese and other multi-byte characters are no longer cut off; Antigravity generation works again.
- SSH tunnel requests bypass proxies; command-line input history no longer stores credentials; a remote project's missing conversation keeps its status.

## 0.5.15 — 2026-11-07

- Bot 可以交给本机的编程 Agent 运行，比如 Claude Code、Codex CLI、Gemini CLI、OpenCode，用它们各自的登录和套餐；聊天、任务、审批和记忆照常工作。
- 连接器：连接一次 GitHub、邮箱（IMAP/SMTP）或远程 MCP，Bot 就能使用；凭据加密存在本机，发邮件始终要你批准。
- Bot 群聊可以设目标，按阶段推进，每个阶段由一个成员负责，验收通过才进入下一阶段。
- 在你允许的 IM 聊天里，直接回复「批准 N」或「拒绝 N 原因」就能处理审批。
- Bot 之间发消息可以附带文件和文件夹；每个 Bot 的模型用量可以单独查看。
- Bot 做完实际工作后会记住要点，也能查到自己在其他聊天里做过的事；没有指定头像的 Bot 会从头像库得到一个形象。
- 内核忙时，变量面板的检查直接返回，不再等待。

- A bot can run on a coding agent on this computer, such as Claude Code, Codex CLI, Gemini CLI or OpenCode, using that agent's own sign-in and plan; chats, tasks, approvals and memory work as before.
- Connectors: connect GitHub, a mailbox (IMAP/SMTP) or a remote MCP server once and your bots can use it. Credentials are stored encrypted on this computer, and sending mail always asks for your approval.
- Bot group chats can have a goal worked through in stages, each owned by one member and checked before the next begins.
- In an IM chat you allow, reply "approve N" or "deny N reason" to decide an approval.
- Bots can attach files and folders to messages to each other, and each bot's model usage can be viewed on its own.
- Bots remember the key points after real work and can look up what they did in their other chats; a bot without a chosen picture gets one from the avatar library.
- While the kernel is busy, variable-panel checks return right away instead of waiting.

## 0.5.14 — 2026-11-06

- Bot：总管和群管理员可以单独设置怎么处理它派活的 Bot 的审批请求——由它判断、自动批准或交给你，和它自己的权限无关；只读的总管也会审查成员的请求，Bot 之间协作时不再因为等你批准而看起来没有反应。

- Bots: the main bot and group admins can choose how to handle approval requests from the bots they direct — judge each one, approve automatically, or pass them to you — independent of their own permission. A read-only main bot now reviews its members' requests too, so bots working together no longer look stuck while waiting for your approval.

## 0.5.13 — 2026-11-06

- Bot 头像库：没起名字的 Bot 会按职责自动取一个神话人物的名字和头像，也可以从库里换。
- 群聊可以设成「管理员先审」：成员的审批请求先交给管理员处理；审批摘要更好读。
- Antigravity：按当前账号列出可用的 Claude、GPT、Gemini 模型，并显示共享额度；登录、续期和登出不再互相冲突。

- Bot avatar library: an unnamed bot gets a mythological figure's name and avatar that fits its role, and you can pick another from the library.
- Group chats can require admin review first: members' approval requests go to the admin, and approval summaries are easier to read.
- Antigravity: lists the Claude, GPT and Gemini models your account can use and shows shared quotas; sign-in, refresh and sign-out no longer conflict.

## 0.5.12 — 2026-11-06

- 新增 Bot（Beta）：Bot 是长期存在的身份，每个对话各有自己的会话；支持最多九方参与的群聊；每个 Bot 有私有记忆，群聊有共享记忆；IM 聊天可以绑定到指定 Bot；手机端会提示是哪个 Bot 需要你，Bot 之间的对话不再打扰你。
- 每轮对话的提示词开头保持一致，模型服务商的缓存更容易命中，响应更快、费用更低。
- 已购课程按章节下发资源，下载前会校验；授权中断后可以重试，大文件支持续传。
- 免费模型恢复兼容的上下文长度。
- 定时消息里的路径保持原样；模型目录不完整时可以自动恢复；SSH 连接时已有内核较多也不会超时。

- New Bot (Beta): bots are long-lived identities with a session per conversation; group chats with up to nine members; each bot has private memory and each group shares one; IM chats can be bound to a chosen bot; the phone tells you which bot needs you, and bot-to-bot chats no longer interrupt you.
- Each turn keeps the same prompt opening, so the model provider's cache hits more often: faster replies at lower cost.
- Purchased courses deliver resources chapter by chapter and verify them before use; downloads can be retried after an interrupted authorization, and large files resume.
- Free models get a compatible context length again.
- Paths in scheduled messages are kept as written; an incomplete model catalog recovers on its own; SSH connections no longer time out when many kernels already exist.

## 0.5.11 — 2026-11-03

- 选择工作区时可以浏览 Windows 局域网（SMB）服务器和共享文件夹；UNC、盘符和 POSIX 路径照常可用。
- 接受建议任务后，子对话的启动状态会保存下来，重启或重试时不会重复发送第一条任务；专家完成路由任务后的结果只投递一次。
- 命令行里模型目录加载失败后可以重试。

- The workspace picker can browse Windows network (SMB) servers and shared folders; UNC, drive-letter and POSIX paths still work.
- When you accept a suggested task, the child conversation remembers whether it has started, so a restart or retry does not send the first task twice; a routed specialist's result is delivered only once.
- In the command line, a failed model catalog load can now be retried.

## 0.5.10 — 2026-11-02

- 修复本机连接下已获授权的分析流程被误判为不可用的问题。

- Fix authorized analysis pipelines being incorrectly marked unavailable on a local connection.

## 0.5.9 — 2026-11-02

- SSH 转发通道耗尽后可恢复仍在线的会话，运行时探测按身份依次尝试。
- 改善旧版 SSH 重连锁处理，取消挂起的请求并回收未被接受的远程启动。
- 远程创建对话失败时保留真实错误信息，网页诊断信息中保留面板日志。

- Recover live SSH sessions after forwarding channels are exhausted, with runtime probes trying identities in sequence.
- Improve reconnect locking for older SSH connections, cancel pending requests and clean up remote launches that were not accepted.
- Preserve the original error when creating a remote conversation fails, and include panel logs in web diagnostics.

## 0.5.8 — 2026-10-29

- 可选用持久化云端分析环境，保留空闲中的长时间分析会话，并更早发现云端内核。
- 云算力规划包含运行时长、结果回传策略与总预算，并保留自定义镜像及已核对的软件信息。
- 新增 Coding Plan 和更多服务商的余额查询，改善 SSH 大请求和慢链路图片发送。
- 更新 Anthropic 登录兼容性，并改善损坏环境记录的恢复。

- Choose persistent cloud analysis environments, retain idle long-running sessions and discover cloud kernels earlier.
- Cloud compute plans include runtime, result delivery and total budgets while preserving custom images and verified software information.
- Added Coding Plan and more provider balance queries, with improved large SSH requests and image sending over slower links.
- Updated Anthropic sign-in compatibility and recovery of damaged environment records.

## 0.5.7 — 2026-10-28

- 云算力会根据任务的 CPU、内存、临时磁盘、运行时长和预算推荐可运行的规格；Cell Ranger 等大任务会计入临时磁盘需求，提交仍需你确认。
- 可统一查看 Codex、DeepSeek、Kimi 和 OpenRouter 的订阅额度、API 余额及 Key 预算，并手动兑换 Codex 额度重置卡。
- “OmicOS 云模型”卡片会正确替换旧的后台目录条目；模型列表以服务端配置为准。
- 暂停的对话上传会自动恢复，切换账号或删除对话后会清理对应的重试。

- Cloud compute recommends a runnable profile from a task's CPU, memory, scratch disk, duration, and budget requirements. Large jobs such as Cell Ranger include scratch needs, and submission still requires your approval.
- View subscription quotas, API balances, and key budgets for Codex, DeepSeek, Kimi, and OpenRouter in one place, and redeem Codex quota reset cards manually.
- The OmicOS cloud model card correctly replaces the old catalog entry, with models supplied by the server.
- Paused conversation uploads resume automatically; switching accounts or deleting a conversation clears its pending retries.

## 0.5.6 — 2026-10-27

- 云端模型合并为一张卡片，显示免费和点数计费及价格；限流时等待后重试，避免无谓压缩对话。
- 已获准的账号可使用 GPU 云算力；运行前只检查代码与依赖，不再在本机试跑。
- 模型列表跟随当前登录账号的订阅，命令行登录密码不再回显。

- Cloud models share one card with free and credit billing labels and prices. Rate limits wait and retry without unnecessary conversation compaction.
- Approved accounts can use GPU cloud compute. Code and dependencies are checked without running the code locally first.
- Model discovery follows the signed-in account’s subscriptions, and command-line login hides passwords.

## 0.5.5 — 2026-10-26

- 临时授权与当前限制得到更准确的遵守，权限询问不再调用工具。
- 支持定时发送保存的消息；超大对话恢复时保留完整原文，历史超限原因更清晰。
- 专家回复保留独有结果和身份，任务交接与远程账号校验更可靠。
- 支持发现 Antigravity 的可用模型。

- Temporary grants and current restrictions are followed more accurately; permission inquiries do not call tools.
- Schedule saved messages, recover oversized conversations with original records intact, and see clearer history-limit errors.
- Expert replies keep unique results and speaker identities, with more reliable task handoffs and remote account checks.
- Discover available Antigravity models.

## 0.5.4 — 2026-10-24

- 靶点图谱排序将缺失的疾病证据通道计为零分，让排序与面板展示保持一致，避免单一强证据压过更广泛的证据支持。
- 当后台尚未提供分析流程接口时，流程目录显示为空，不再报加载失败。
- 文件移动使用原子操作，目标已存在时不会覆盖已有文件。

- Target Atlas ranking counts missing disease-evidence channels as zero, matching the panel and preventing a single strong signal from outweighing broader evidence.
- Show an empty pipeline catalog when the server does not yet provide the pipeline API.
- Move files atomically without overwriting an existing destination.

## 0.5.3 — 2026-10-23

- 对获准使用云端算力的账户，对话可申请把 Python 挂到经用户批准的云端沙箱；图片和输出照常展示，关闭时显示费用与已取回的文件。
- 分析流程支持在对话中提出配置卡片，由用户确认启动，并查看环境检查、子对话和运行记录。
- 支持读取本地靶点图谱缓存和更紧凑的数据包格式。
- 模型代码改用权限受限的内核令牌；本地代理不再转发付费审批请求。
- 改进子对话链接、历史与输出读取上限、MCP 环境安装及 R 环境发现，并修正部分模型路由、上下文回退和推理强度设置。

- Eligible cloud-compute accounts can propose a cloud Python kernel for a conversation, subject to user approval. Images and outputs remain visible; closing shows charges and retrieved files.
- Analysis pipelines can be proposed as setup cards in a conversation, started by the user, and followed through environment checks, child conversations and run records.
- Read locally cached target-atlas data, including a more compact package format.
- Model-authored code uses a restricted kernel token; the local proxy no longer forwards spending-approval requests.
- Improve child-conversation links, history/output limits, MCP environment setup and R discovery, alongside model-routing, offline context and reasoning-setting fixes.

## 0.5.2 — 2026-10-22

- **设备管理**——每台设备有了独立标识，为后续的同时在线设备管理做准备；即使超出可同时在线的设备数，这台设备也只是暂停高级功能并提示你释放一台设备，不会要求升级套餐。
- **R 环境**——R 内核会安装到你选择的 R 环境里，并确认能持续执行代码。
- **内核**——只是查看或同步时，不会再把已经停止的内核重新唤起。
- **模型**——更准确地识别模型是否支持图片输入；OpenCode Go 只列出协议可用的模型；Sol 订阅的上下文长度与对话压缩保持一致。

- **Device management** — each device now has its own identity, in preparation for managing how many devices can be online at once. Even when that limit is exceeded, the device keeps working with advanced features paused and a prompt to free up a device — it never asks you to upgrade your plan.
- **R environments** — the R kernel installs into the R environment you chose and is checked to keep executing code.
- **Kernel** — simply viewing or syncing no longer wakes a kernel that has stopped.
- **Models** — more accurate detection of whether a model accepts images; OpenCode Go lists only models whose protocol is supported; the context length for Sol subscriptions now matches conversation compaction.

## 0.5.1 — 2026-10-20

- **云端算力（按账户逐步开放）**——已开通的账户可以把计算任务放到云端运行：确认后自动上传所选的本地文件（支持断点续传），结果自动回传原工作区；大文件可直接传到云存储，提交与回传失败时会自动退避重试。
- **建议任务**——子对话默认全新开启并附带背景说明，不再复制整段父对话；子对话完成后，即使父对话没有设置目标也会继续推进。
- **图表**——在流程分支、结构关系等场景，模型会直接用流程图作答。
- **修复**：SSH 连接下点击“开始”不再提示找不到对话；macOS 上快照内核首次运行代码不再立即退出。

- **Cloud compute (opening account by account)** — accounts with access can run compute tasks in the cloud: selected local files upload automatically after confirmation (resumable), and results return to the original workspace. Large files can go straight to cloud storage, and failed submissions or returns back off and retry.
- **Suggested tasks** — child conversations start fresh with a background brief instead of copying the whole parent conversation, and a finished child continues the parent even when the parent has no goal set.
- **Diagrams** — the model answers with a flowchart where branches or structure are easier to see as a diagram.
- **Fixes**: clicking "Start" over an SSH connection no longer reports a missing conversation; the snapshot kernel on macOS no longer exits on its first run.

## 0.5.0 — 2026-10-19

- **研究记忆召回**——每轮自动召回与当前问题最相关的完整记忆(本对话的研究方向、相关方向，以及你的纠正、生效中的规则、环境事实与偏好)，回答开头就能看到召回了什么。
- **建议任务更主动**——模型会主动提出可以开成子对话的后续任务。
- **同步更省流量**——云端镜像不再重复下载本机已有的对话；登录失效时暂停后台同步。
- **技能下载更稳**——慢速下载可以完成，失败的下载会退避重试；技能与智能体同步不再重复进行，付费技能不再在锁定版与完整版之间来回切换。
- **修复**：损坏的模型目录缓存可自动恢复；缺少目录信息时上下文长度的估计更准确；断开的中继连接会被及时关闭。

- **Research memory recall** — every turn recalls the most relevant memories in full (this conversation's research direction, related directions, and your corrections, active rules, environment facts and preferences), and you can see what was recalled at the start of the answer.
- **More proactive suggested tasks** — the model proposes follow-up work that can be opened as a child conversation.
- **Lower-bandwidth sync** — the cloud mirror no longer re-downloads conversations already on this machine, and background sync pauses when the sign-in is rejected.
- **Sturdier skill downloads** — slow downloads can finish and failed ones back off; skill and agent sync no longer runs twice at once, and paid skills no longer flip between the locked and full versions.
- **Fixes**: a corrupted model-catalog cache recovers on its own; context-length fallbacks are more accurate when catalog metadata is missing; detached relay connections are closed.

## 0.4.19 — 2026-10-18

- **新增子对话**——模型可提出建议任务,一键开成子对话(可分叉或全新开始);子对话完成后把报告写回原对话,原对话也能给子对话发消息;设了 /goal 的对话会在子对话报告后自动继续;闲置 2 小时的子对话内核自动回收。
- **新增回合任务清单**——模型在多步任务中维护一张清单并实时更新进度。
- **研究记忆树**——每个账号一棵跨对话的树,按需展开、搜索与自动归位;「用我的模型更新」只在拉取到最新树后运行,并计入其 token 用量。
- **SSH 更稳健**——离线安装改用镜像下载并保留主机别名;重连前先校验目标、补回缺失的凭据;慢速下载不再阻塞中继请求;放弃的握手会被取消。
- **联网与环境**——可选的 DeepSeek 搜索与抓取(上游失败与无结果区分开);每个工作区记住所选的 R 环境。
- **同步更省流量**——超限的对话镜像在内容变化前不再下载,失败的下载会退避。
- **修复**:手动压缩被截断的摘要可恢复;Codex 登录回调不再被无关请求打断;只读模式在执行时拒绝代码运行。

- **New: child conversations** — the model can propose a suggested task and open it as a child conversation in one click (forked or fresh). A finished child writes its report back to the parent, the parent can message the child, a parent with a /goal carries on once a child reports, and a child's kernel is reclaimed after 2 idle hours.
- **New: per-turn task list** — on multi-step work the model keeps a checklist and updates its progress live.
- **Research memory tree** — one cross-conversation tree per account, expanded, searched and placed automatically; 「用我的模型更新」 only runs on the latest tree and counts toward that model's token usage.
- **More robust SSH** — offline installs download from a mirror and keep the host alias; reconnects check the target and restore missing credentials first; a slow download no longer blocks relay requests; abandoned handshakes are cancelled.
- **Search & environments** — optional DeepSeek search and fetch (an upstream failure is now told apart from no results); each workspace remembers its chosen R environment.
- **Lower-bandwidth sync** — an oversized conversation mirror is not downloaded until its content changes, and failed downloads back off.
- **Fixes**: a truncated manual-compaction summary can be recovered; the Codex sign-in callback is no longer interrupted by unrelated requests; read-only mode refuses code execution at run time.

## 0.4.18 — 2026-10-15

- **同步更省流量**——体积超限且内容未变的对话镜像不再反复下载、重试。
- **模型**:修复 Grok Responses 接口下搜索工具的名称冲突(原生搜索与历史行为不受影响)。

- **Lower-bandwidth sync** — an oversized but unchanged conversation mirror is no longer re-downloaded and retried.
- **Models**: fixed a search-tool name conflict on Grok's Responses API (native search and historical behavior are unaffected).

## 0.4.17 — 2026-10-14

- **移动端同步更及时**——进行中的回合约每 2 秒推送一次,不再重复发送被拒绝的内容,并新增工具结果预览与进程事件。
- **上下文压缩更稳**——手动压缩的超大摘要可恢复,回退更安全,摘要提示词不再带入图片字节。
- **SSH 更稳健**——网络故障后恢复空闲隧道,认证被拒后停止重试,被中断的认证可重试。
- **模型**:支持 Mistral 对话流中的 reasoning 并跨回合回放其原生 thinking;拒绝已退役的登录模型;周期性用量限制不再重试。
- **更多修复**:证据解析失败后回合可恢复;环回内核请求绕过代理;HTTP 失败诊断带上安全的路由上下文。

- **More timely mobile sync** — in-progress turns are pushed about every 2 seconds, refused content is no longer resent, and tool-result previews and process events are added.
- **More robust context compaction** — oversized manual summaries are recovered, the fallback is safer, and image bytes stay out of the summary prompt.
- **More robust SSH** — idle tunnels recover after network failures, recovery stops after an auth rejection, and interrupted authentication can be retried.
- **Models**: Mistral reasoning works in chat streams with native thinking replayed across turns; retired login models are rejected; periodic usage limits are no longer retried.
- **More fixes**: turns recover after evidence-parsing failures; loopback kernel requests bypass the proxy; HTTP failure diagnostics include safe route context.

## 0.4.16 — 2026-10-11

- **MCP:精选服务器的 Python 依赖直接装进当前内核**——目录会带上条目的运行环境,`kernel_pip` 作为能力对外公布,订阅安装会回报结果。
- **同步更稳、更省流量**——不再反复下载、上传服务器永远不会接受的内容。
- **远程稳健性**——保留远程历史窗口与错误状态;后续建议保留其任务定义;云登录的网络失败与其它失败区分开。
- **模型**:修正 Haiku 5.5 的 thinking 请求;保留 MiniMax 预览版的 reasoning 设置与历史。

- **MCP: a curated server's Python dependencies install into the active kernel** — catalog responses carry the entry's environment, `kernel_pip` is advertised as a capability, and subscription installs report their results.
- **More robust, lower-bandwidth sync** — it no longer re-downloads and re-uploads content the server will never accept.
- **Remote robustness** — remote history windows and error status are preserved; follow-up suggestions keep their task definitions; cloud-login network failures are distinguished from other failures.
- **Models**: corrected Haiku 5.5 thinking requests; preserved MiniMax preview reasoning settings and history.

## 0.4.15 — 2026-10-08

- **新增 `.omicos` 复现工作区容器**——支持 license 校验、解密与导入,便于打包与分享可复现的分析工作区。
- **Figure Studio:接入 Tavotto 宿主并持久化画布**;回放 sidecar 绑定到其捕获的图。
- **工具调用更稳**——被切片的参数流不再产生成千上万个无名调用;被输出预算截断的调用不再被误报。
- **委派与记忆**——因循环被拒的委派不再反复发出;绑定项目的对话不再收到用不上的记忆;agent 名单完整送达选择器。
- **notebook 与解释器**:路径定位、输出目录解析与系统错误码更稳健。
- **一批修复**:双身份回执应答、订阅计划上下文回退、保留失败委派回执、技能恢复诊断。

- **New: `.omicos` reproduction-workspace container** — license verification, decryption, and import, for packaging and sharing reproducible analysis workspaces.
- **Figure Studio: Tavotto host integration with canvas persistence**; replay sidecars are bound to the figure they captured.
- **More robust tool calls** — a sliced argument stream no longer becomes thousands of unnamed calls; a call truncated by the output budget is no longer misreported.
- **Delegation & memory** — delegations rejected for a cycle are not reissued; a project-bound conversation no longer receives memory it cannot use; the full agent roster reaches the selector.
- **Notebook & interpreter**: more robust path resolution, output-directory handling, and stable system error codes.
- **A batch of fixes**: dual-identity receipt requests, subscription-plan context fallback, preserved failed-delegation receipts, and skill-recovery diagnostics.

## 0.4.14 — 2026-10-03

- **修复:协议流完成的终态处理**,流式回合能正确收尾。
- **模型:修复 Groq 的 reasoning 传输。**
- **Figure Studio:图表资产记录会报告其自身尺寸**,面板排版更准确。

- **Fixed: protocol stream completion (terminal states)** so streamed turns finish correctly.
- **Models: fixed Groq reasoning transport.**
- **Figure Studio: a figure's asset record now reports its own size**, for more accurate panel layout.

## 0.4.13 — 2026-10-02

- **Figure Studio:更丰富的面板与标注**——SVG 面板光栅化;PDF 面板改用 PDFium 渲染(不再显示灰块);支持线条标注、虚线、斜体,PDF 内支持加粗。
- **证据:保留结论并可回放来源。**
- **修复:CLI 轮询与重连恢复更可靠。**
- **修复:relay 恢复空闲归属,并等待重新挂接。**
- **模型:修复 Cerebras 的 reasoning 传输。**

- **Figure Studio: richer panels and annotations** — SVG panels are rasterized; PDF panels now render via PDFium (no more grey box); line annotations, dashes, and italics are supported, with bold inside PDFs.
- **Evidence: conclusions are preserved and sources can be replayed.**
- **Fixed: more reliable CLI polling and reconnect recovery.**
- **Fixed: relay recovers idle ownership and waits for reattachment.**
- **Models: fixed Cerebras reasoning transport.**

## 0.4.12 — 2026-09-30

- **修复:GPT-6.1 的 Sol 协议与上下文默认值。**
- **修复:保留网关的模型命名空间**,并对齐 commandcode 的模型标识。
- **修复:对齐订阅计划的模型别名**,确保各档位可用的模型名一致。

- **Fixed: GPT-6.1 Sol protocol and context defaults.**
- **Fixed: gateway model namespaces are preserved**, and the commandcode model id is aligned.
- **Fixed: subscription-plan model aliases aligned** so the model names available on each plan are consistent.

## 0.4.11 — 2026-09-28

- **Figure Studio 重做为原生实现**——图表工作台改由独立的原生渲染引擎(`omicos-figure-engine`)驱动,更稳定、更可靠。

- **Figure Studio rebuilt on a native engine** — the figure workbench is now powered by a standalone native rendering engine (`omicos-figure-engine`) for better stability and reliability.

## 0.4.10 — 2026-09-27

- **新增 Figure Studio(OmicOS 原生图表工作台)**——内嵌的图表助手/工作台:导入面板、AI 编辑、素材增删、导出与回放(replay);Core 重启后可恢复会话。
- **新增:聊天里的链接预览**(link previews)。
- **模型:更新 reasoning 契约与 OpenAI 路由**——支持当前 TokenHub 的 reasoning 契约,并路由到当前的 OpenAI 模型。
- **修复:取消的回合**正确绑定并持久化其终态 trajectory 状态。
- **修复:空的执行选择器。**

- **New: Figure Studio — an OmicOS-native figure workbench** — an embedded figure assistant/workbench: import panels, edit with AI, add/remove assets, export and replay; sessions recover after a Core restart.
- **New: link previews in chat.**
- **Models: updated reasoning contracts and OpenAI routing** — support the current TokenHub reasoning contracts and route to current OpenAI models.
- **Fixed: cancelled turns** now bind and persist their final trajectory state correctly.
- **Fixed: the empty execution selector.**

## 0.4.9 — 2026-09-22

- **新增:社区目录 MCP 包**——可直接安装经过审核的社区目录 MCP 包。
- **模型:reasoning 覆盖更广**——xAI 的 reasoning 阶梯扩展到 Grok 4.7,model-aware reasoning 也覆盖更多新目录条目。
- **修复:不再重放已持久化的回合失败**(persisted turn failures)。
- **修复:Windows 上的 Token 文件替换**——改用 std 替换、移动被替换文件,规避长路径问题。

- **New: community-catalog MCP packages** — install reviewed MCP packages straight from the community catalog.
- **Models: broader reasoning coverage** — xAI's reasoning ladder now extends to Grok 4.7, and model-aware reasoning covers more new catalog entries.
- **Fixed: persisted turn failures are no longer replayed.**
- **Fixed: token-file replacement on Windows** — replace via std and move the superseded file to sidestep long-path issues.

## 0.4.8 — 2026-09-20

- **新增 Paper2Agent**:把一篇论文的 MCP 包作为服务器安装,并可分享给实验室(lab)团队使用。
- **新增:用 @ 提及 MCP 服务器**,并可为服务器设置显示名。
- **修复:分析记录(trajectory)的写入对取消操作安全**,并会正确向上报告 I/O 错误。
- **一组修复**:拒绝空的模型补全;恢复文本形式的工具调用;修正工具结果消息的名称;保留 Token 计划的推理档位。

- **New: Paper2Agent** — install a paper's MCP package as a server, and share it with your lab team.
- **New: @-mention MCP servers** — reference an MCP server with @, and give servers display names.
- **Fixed: trajectory writes are cancellation-safe** and now propagate I/O errors correctly.
- **A batch of fixes** — reject empty model completions; recover textual tool invocations; fix tool-result message names; preserve the reasoning level under a Token plan.

## 0.4.7 — 2026-09-18

- **内核:执行更一致可控**——统一执行回执、限定检查范围、支持定向取消,执行状态更清晰。
- **供应商**:确保 Responses 接口完成;保留 Gemini 的工具签名;拒绝已退役的供应商路由。
- **SSH:重连时保留身份标识**,不再因重连丢失会话归属。
- **性能**:Jupyter 内核规格探测缓存在内核列表之后;内核统计限定到当前工作区。
- **修复:编辑预算后的目标提示。**

- **Kernel: more consistent, controllable execution** — unified execution receipts, bounded inspection, and targeted cancellation for clearer execution state.
- **Providers** — ensure Responses-API completion; preserve Gemini tool signatures; reject retired provider routes.
- **SSH: reconnect preserves identity** — a reconnect no longer loses the conversation's ownership.
- **Performance** — the Jupyter kernelspec probe is cached behind the kernel list; kernel stats are scoped to the current workspace.
- **Fixed: goal prompts after a budget edit.**

## 0.4.6 — 2026-09-14

- **新增:原生「桌面操作」工具集**——让内核所在的机器能看屏幕、点击、输入(see-click-type),用于驱动桌面软件。
- **证据模式向所有 Pro 成员开放**:不再仅限组学领域,任何领域的 Pro 用户都可使用。
- **PDF 精确解析(MinerU)**:默认对整份文档做精确解析,并以本地解析器作为下限保证。
- **压缩相关**:DeepSeek 的思考模式在上下文压缩后仍保持;自动压缩后会保留一条用户消息。
- **内核**:发现已注册的 Python 内核;取消卡住的 Unix 执行并释放旧会话;收敛 notebook 源码搜索并流式返回工具完成状态。
- **连接 / 供应商**:接受连接出错后仍保留 SSH 监听;拒绝已退役的 Moonshot 请求;修复 BioNeMo 认证探测。
- **修复**:同步遇到无法读取的会话时跳过该会话,而不是中止整轮同步。

- **New: a native "desktop control" toolset** — lets the machine hosting the kernel see the screen, click, and type (see-click-type), for driving desktop software.
- **Evidence mode is open to all Pro members** — no longer limited to the omics domain; Pro users in any domain can use it.
- **Precise PDF parsing (MinerU)** — precise parsing of the whole document by default, with a local parser as a guaranteed floor.
- **Compaction** — DeepSeek's thinking mode is preserved across context compaction, and a user message is kept after automatic compaction.
- **Kernel** — discover already-registered Python kernels; cancel stuck Unix executions and release the old session; bound notebook source searches and stream tool-completion status.
- **Connections / providers** — SSH listeners are preserved after an accept error; retired Moonshot requests are rejected; the BioNeMo auth probe is fixed.
- **Fixed** — sync now skips a session it can't read instead of aborting the whole sync pass.

## 0.4.5 — 2026-09-12

- **新增:晶体结构查看器与光谱工作台**——材料方向的可视化界面与配套能力。
- **长时间的执行不再因执行超时被打断**:运行很久的代码现在可随时检查进度而不触发执行超时;从有限选项集里做选择的提示也不再受超时影响。
- **内核更稳定**:工作区检查始终在其自己的内核上进行;修复共享内核就绪、工作区内核重启;变量检查不再对 pandas 做深度扫描。
- **修复**:SSH 目标恢复;模型思考历史与上下文的处理。

- **New: crystal-structure viewer and spectra workbench** — visualization surfaces and supporting capabilities for materials work.
- **Long-running executions are no longer cut off by execution timeouts** — code that runs for a long time can now be inspected mid-run without tripping the timeout, and prompts for choosing from a finite set of options are no longer affected by it.
- **Steadier kernels** — workspace inspection stays on its own kernel; fixes for shared-kernel readiness and workspace-kernel restart; variable inspection no longer does deep pandas scans.
- **Fixes** — SSH target recovery; handling of the model's thinking history and context.

## 0.4.4 — 2026-09-10

- **新增:可配置的流停滞上限**——通过 `OMICOS_STREAM_READ_TIMEOUT_SECONDS` 调整判定「断流」前的等待时长。
- **修复:断流的终态错误会带上完整的错误因果链**,日志也补上供应商/模型,便于定位问题。
- **修复:notebook 导出的保真度。**
- **修复:CLI 里的 @提及。**

- **New: configurable stream-stall limit** — set `OMICOS_STREAM_READ_TIMEOUT_SECONDS` to tune how long to wait before a stream is treated as stalled.
- **Fixed: a stalled stream's terminal error now carries the full error cause chain**, and logs include the provider/model, making failures easier to diagnose.
- **Fixed: notebook export fidelity.**
- **Fixed: @-mentions in the CLI.**

## 0.4.3 — 2026-09-08

- **证据模式改为按本轮真实的工具调用记录核验来源**:不再只听模型自述——检索工具真正返回过的 PMID、数据引用真正读过的变量、读写过的文件与执行过的代码都会被逐条对照:工具没返回过的 PMID 标「未核验」、PubMed 标注撤稿的标「已撤稿」、数据依据没落到真实变量的标「未落地」;引用的标题/作者/年份直接取自工具记录而非模型转述。正文或本轮写出的文件里若声称「未使用某输入」而记录显示读取过,会作为「来源矛盾」报出;运行时看不到的读取只标「未知」。轻/标准/严谨三档从此真正不同;证据模式开着但门控未通过(非 Pro 或非组学)时会明说,而不再静默当普通回合。
- **审阅重构**:审阅改为在命名空间副本里的只读核验,150 秒硬预算内完成,不再重跑整轮分析。
- **用户约束随委派与重试原样传递**,放宽约束的委派会被拒绝。
- **单元格里的 `sys.exit()` 只终止该单元格**,不再杀掉共享内核 worker。
- **安全:记忆缓存按账号隔离。**
- **修复**:工作区 Python 选择;远程转发的就绪确认与恢复归属。

- **Evidence mode verifies sources against the turn's real tool-call record** — instead of trusting the model's own account: PMIDs actually returned by search tools, variables actually read by data citations, and files/code actually touched are each cross-checked. A PMID no tool returned is marked "unverified", one PubMed lists as retracted "retracted", and a data claim not backed by a real variable "not grounded"; a citation's title/author/year is taken from the tool record, not the model's paraphrase. If the text or a file written this turn claims "did not use" an input the record shows was read, that surfaces as a "source contradiction"; reads the runtime can't see are marked "unknown". The light / standard / rigorous tiers now genuinely differ; when evidence mode is on but the entitlement gate isn't met (non-Pro or non-omics), it says so instead of silently running as a normal turn.
- **Reviewer refactor** — review is now read-only verification in a namespaced copy, completed within a 150s hard budget, without re-running the whole turn's analysis.
- **User constraints pass through delegation and retry verbatim**, and constraint-relaxing delegations are rejected.
- **A cell's `sys.exit()` now ends only that cell**, not the shared kernel worker.
- **Security: memory caches are isolated per account.**
- **Fixes**: workspace Python selection; remote-forwarding readiness confirmation and recovery ownership.

## 0.4.2 — 2026-09-07

- **新增:可恢复的任务与审批快照**——中断后能从快照恢复未完成的任务与待审批项。
- **新增:全供应商的缓存 token 用量统计**(此前只统计 Anthropic)。
- **新增:支持 GPT-6 Astra 的请求约定。**
- **修复:OpenCode 的模型路由与请求头。**
- **修复:CLI 重连游标限定到各自的事件流**,不再跨流错位。
- **修复:限制卡住的离线上传**,不再无限占用。
- **修复:供应商相关文案调整。**

- **New: recoverable task and approval snapshots** — unfinished tasks and pending approvals can be restored from a snapshot after an interruption.
- **New: cache-token usage recorded for all providers** (previously only Anthropic).
- **New: support for GPT-6 Astra's request conventions.**
- **Fixed: OpenCode model routing and request headers.**
- **Fixed: CLI reconnect cursors are scoped to their own event stream**, so they no longer cross streams.
- **Fixed: stuck offline uploads are bounded** instead of holding on indefinitely.
- **Fixed: provider-related wording.**

## 0.4.1 — 2026-09-03

- **修复:SSH 连接能从断开的传输中恢复**,断链后不再卡死。
- **修复:更安全地创建上传目录**,避免上传文件时的目录问题。

- **Fixed: SSH connections recover from a dropped transport** instead of getting stuck after a disconnect.
- **Fixed: upload directories are created more safely**, avoiding directory issues when uploading files.

## 0.4.0 — 2026-09-02

- **新增划词翻译**:选中文字即可翻译,内置 DeepL + 无密钥 Google 兜底;都不可用时回退到当前对话自己的模型,而不是打到无密钥端点。
- **单元格可向查看器发布一个结构**,由内核对该「揭示」签名后再呈现。
- **命名的远程模型归属路由**:远程模型按命名归属正确路由。
- **安全加固**:强化了界面,并把审阅收敛到当前会话的作用域。
- **H&E 病理切片**:改在会话自己的内核里裁剪瓦片;openslide 打不开的切片自动回退到 tiffslide。
- **模型/供应商修正**:DeepSeek 思考模式跳过多余的启动预载;修正 Qwen3.8 Flash 的上下文回退。
- **稳定性**:中继在并发接受超时后可恢复;「会话不存在」返回明确的未找到而非可重试错误;暴露技能目录的授权状态。
- **CLI**:流式输出时不再有跳动的彩色动画刷新。

- **New selection translation** — select text to translate, with built-in DeepL plus a keyless Google fallback; when neither is available it falls back to the current conversation's own model instead of hitting a keyless endpoint.
- **A cell can publish a structure to the viewer**, with the kernel signing the reveal before it is shown.
- **Named remote-model ownership routing** — remote models route correctly by their named ownership.
- **Security hardening** — hardened interface surfaces and scoped review to the current conversation.
- **H&E pathology slides** — tiles are now cropped in the conversation's own kernel; slides that openslide can't open fall back to tiffslide.
- **Model/provider fixes** — DeepSeek thinking skips a redundant startup preload; corrected the Qwen3.8 Flash context fallback.
- **Stability** — the relay recovers after concurrent accept timeouts; "conversation not found" returns a clear not-found instead of a retryable error; the skill-catalog entitlement is exposed.
- **CLI** — no more flickering color animation during streaming output.

## 0.3.40 — 2026-08-30

- **超大分析记录上传改为分块**:超大的 trajectory 上传会自动分块,不再因体积过大而失败。
- **修复子代理委派与 A2A 审批**:子代理委派现在能正确收敛,A2A 审批轮询行为也已修正。
- **连接时保留已安装的内置环境**:合并已安装的内置环境,连接后环境不再丢失。
- **安全:只停自己的远程内核**:校验与停止远程内核时只作用于自己拥有的实例,不会误动他人的。

- **Chunked upload for oversized analysis records** — very large trajectory uploads are automatically chunked so they no longer fail on size.
- **Fixed sub-agent delegation and A2A approval** — sub-agent delegation now converges correctly, and A2A approval polling behaves as expected.
- **Installed bundled environment is preserved on connect** — the installed bundled environment is merged in, so it isn't lost after connecting.
- **Safety: only your own remote kernels are stopped** — verifying and stopping remote kernels acts only on instances you own, never on someone else's.

## 0.3.39 — 2026-08-29

- **支持 GLM-5.3 系列**:按该系列模型的请求语义正确对接。
- **每回合的持久记忆相互隔离**:各回合的持久记忆互不串扰。
- **SSH 增强**:支持 SOCKS5 的 ProxyCommand,并能正确识别已配置的系统服务。
- **修复自定义模型的推理强度转发**:自定义模型的推理强度会正确传递,并对齐各供应商的推理参数。
- **大响应下不再丢失报错**:大响应事件里的错误信息会被保留。
- **修复 macOS exFAT 上的渲染授权发布**:在 exFAT 卷上,图形渲染所需的授权凭据现在能正确发布。

- **GLM-5.3 family support** — requests are formed with the correct semantics for these models.
- **Per-turn durable memory is isolated** — each turn's durable memory no longer bleeds into other turns.
- **SSH enhancements** — a SOCKS5 ProxyCommand is supported, and configured system services are identified correctly.
- **Fixed reasoning-effort forwarding for custom models** — a custom model's reasoning effort is passed through correctly, and reasoning parameters are aligned across providers.
- **Errors are no longer lost on large responses** — error information inside large response events is preserved.
- **Fixed rendering-authority publishing on macOS exFAT** — on exFAT volumes, the credential needed for graphics rendering is now published correctly.

## 0.3.38 — 2026-08-27

- **审阅可独立设置推理强度与服务档位**:代码/内容审阅可单独指定推理强度与服务档位,与主对话解耦(延续审阅可用自己的供应商与模型)。
- **修复本地转发的连接恢复**:中继现在能恢复一代尚未被接受的执行器,不再因此卡住。
- **暴露是否已配置视觉能力**:可查询视觉(vision)配置是否存在,便于按有无视觉能力做相应处理。

- **Independent reasoning effort and service tier for review** — code/content review can set its own reasoning effort and service tier, decoupled from the main conversation (continuing on from review being able to use its own provider and model).
- **Fixed connection recovery over local forwarding** — the relay can now recover an executor generation that was not yet accepted, instead of getting stuck on it.
- **Vision-capability presence is exposed** — whether a vision configuration exists can be queried, so behavior can adapt to whether vision is configured.

## 0.3.37 — 2026-08-25

- **笔记本导出会披露所用技能的来源**:通过内核运行时导出时,导出内容会说明本次运行打包了哪些技能及其出处,便于溯源与复现。
- **Windows 路径显示更干净**:隐藏 Windows 上的 `\\?\` 前缀,工作区路径更易读。
- **执行前即可获取共享变量信息**:为内核的共享变量新增预检元数据,执行前就能拿到相关信息。
- **修复经本地转发时的账号选择**:走「经本地转发」建链时,引导阶段的账号选择与运行时保持一致。

- **Notebook export discloses the skills it used** — when exporting through the kernel runtime, the export states which skills were packaged for the run and where they came from, aiding traceability and reproducibility.
- **Cleaner path display on Windows** — the `\\?\` prefix is hidden, so workspace paths read more cleanly.
- **Shared-variable info available before execution** — preflight metadata is added for the kernel's shared variables, so their details are available before a run starts.
- **Fixed account selection over local forwarding** — when connecting via local forwarding, the account chosen during bootstrap now matches the runtime.

## 0.3.36 — 2026-08-24

- **审阅者可单独指定模型**:代码/内容审阅可以独立配置所用的供应商与模型,与主对话模型解耦——例如用一个模型对话、另一个模型做审阅。

- **The reviewer can use its own model** — code/content review can be configured with its own provider and model, decoupled from the main conversation model (e.g. chat with one model while a different model reviews).

## 0.3.35 — 2026-08-22

- **保留实时的模型元数据**:模型信息会随运行时状态一并保存与展示,不再在运行过程中丢失。
- **修复计划令牌的主动刷新**:刷新前的等待时长不再为负(加了下限),缓冲时间改由真实的令牌有效期推导,避免过早或过于频繁地刷新。

- **Live model metadata is preserved** — model information is now saved and shown alongside runtime state instead of being lost mid-run.
- **Fixed proactive plan-token refresh** — the pre-refresh wait is no longer negative (a floor was added), and the buffer is derived from the token's real time-to-live, avoiding refreshes that are too early or too frequent.

## 0.3.34 — 2026-08-22

- **发消息更快**:每条消息不再重复支付回合开始的固定开销——图像宿主改用 stale-while-revalidate、目录改用缓存,减少每次发消息时的重复加载与序列化。
- **冷启动与模型选择更快**:选择器新增快速路径,worker 提示词精简,启动负载改为预执行,降低首次启动与选择阶段的延迟。

- **Faster message sending** — the fixed per-turn startup cost is no longer paid on every message: the image host uses stale-while-revalidate and the catalog is cached, cutting repeated loading and serialization on each send.
- **Faster cold start and model selection** — a selector fast-path, trimmed worker prompts, and pre-executed startup work reduce first-launch and selection latency.

## 0.3.33 — 2026-08-21

- **配额感知的免费模型路由**:按各账号/供应商的剩余配额自动挑选可用的免费模型,配额用尽的不再被反复选中。
- **Google 个人账号登录改用 Antigravity**:设置里显示为 Antigravity OAuth,授权改为在官方回调页粘贴授权码,并可从 Antigravity CLI(`agy`)或企业版 Gemini CLI 凭据导入;个人 Google AI Pro/Ultra/免费账号不再走 Gemini CLI。
- **经本地转发时不再把"模型在思考"误判为断线**:此前本地模型在建链、重试或尚未输出首字时,远端收不到任何帧,即使连接正常也会在 180 秒后误报连接超时;现在把"连接是否存活"与"模型是否有进度"分开计时,只有真正的模型输出才算进度。旧版本内核仍按原有超时行为工作。
- **应用更新比较改用语义化版本**:判断是否有新版本时按 SemVer 大小比较,不再按字符串,避免 0.3.9 被误判为高于 0.3.10。
- **安全:不再误取消他人的计算作业**:shell 拒绝直接执行 `scancel`,取消作业只允许针对本会话自己提交的任务。
- **工具报错更清楚**:参数出错时会指出具体是哪个参数不对、以及哪个传入项从未被使用。
- **供应商修复**:OpenAI key 校验与运行时解析口径对齐;对齐最新的推理参数协议。

- **Quota-aware free-model routing** — free models are picked automatically based on each account/provider's remaining quota, and ones whose quota is used up are no longer repeatedly selected.
- **Google personal-account sign-in moved to Antigravity** — shown as Antigravity OAuth in settings, authorization is now done by pasting the code on the official callback page, and credentials can be imported from the Antigravity CLI (`agy`) or an enterprise Gemini CLI; personal Google AI Pro/Ultra/free accounts no longer go through the Gemini CLI.
- **"Model is thinking" is no longer mistaken for a disconnect over local forwarding** — previously, while a local model was connecting, retrying, or had not yet produced its first token, the remote end received no frames and would falsely report a connection timeout after 180s even when the link was fine; connection liveness and model progress are now timed separately, and only real model output counts as progress. Older kernels keep their previous timeout behavior.
- **App-update comparison now uses semantic versioning** — "is there a newer version" is decided by SemVer ordering rather than string comparison, so 0.3.9 is no longer treated as higher than 0.3.10.
- **Safety: no longer cancels someone else's compute jobs** — the shell refuses to run `scancel` directly, and job cancellation is restricted to jobs submitted by the current session.
- **Clearer tool errors** — on a bad argument, it now points out which argument is wrong and which passed-in field was never used.
- **Provider fixes** — OpenAI key validation is aligned with how the runtime parses it, and request parameters are aligned with the latest reasoning-parameter protocol.

## 0.3.32 — 2026-08-18

- **并发远程会话的 SSH 账号状态相互隔离**:同时连接多个远程 Core 会话时,各自的 SSH 账号状态不再相互串扰,彼此独立。
- **触及安全上限时明确告知**:某个回合因触及安全上限而停止时,会明确说明原因,而不再静默结束。

- **SSH account state is isolated across concurrent remote sessions** — when several remote Core sessions are connected at once, each keeps its own SSH account state instead of interfering with the others.
- **Clear notice when a safety limit is reached** — when a turn stops because it hit a safety limit, that reason is now stated explicitly rather than the turn ending silently.

## 0.3.31 — 2026-08-16

- **图像生成按目录声明的接口路由,支持更多供应商**:此前图像生成只在少数供应商上可用,其它能出图的供应商会中途失败;现在改为按目录中声明的图像生成接口路由,凡是支持出图的供应商都可用。
- **SSH 运行时的所有权与更新生命周期加固**:强化了 SSH 运行时的生命周期与受管更新的稳健性,并隔离不同账号的远程运行时。
- **修复 exFAT 磁盘上的渲染授权发布**:在 exFAT 文件系统上,图形渲染所需的授权凭据现在能正确发布。

- **Image generation routes by the catalog-declared API, covering more providers** — image generation previously worked only on a few providers and failed partway on others that can actually produce images; it now routes by the image-generation API declared in the catalog, so any provider that supports it works.
- **Hardened SSH-runtime ownership and update lifecycle** — the SSH runtime's lifecycle and managed-update robustness are strengthened, and remote runtimes are isolated across accounts.
- **Fixed rendering-authority publishing on exFAT** — on exFAT filesystems, the credential needed for graphics rendering is now published correctly.

## 0.3.30 — 2026-08-15

- **新增 Agent2Agent(A2A)v1.0 协议**:内置 A2A 服务端(基于 JSON-RPC 2.0,支持消息发送与流式、任务查询/列举/取消/订阅、扩展 agent-card)、agent-card 发现、鉴权与文件/推送;也可作为客户端把外部 agent 当作工具调用。
- **A2A 外呼单独审批分级**:调用外部 A2A agent 会把对话/分析内容发给第三方,现改为独立的审批级别,自动模式下也会先暂停等你确认(与 MCP 一致),而不再被当作只读操作静默执行。
- **A2A 前向兼容加固**:对方使用更新版本的协议、回以本版本尚不认识的取值时,不再整条解析失败,而是当作"未知"继续处理。
- **DeepSeek V4 更稳**:保留其工具调用的推理历史,并加入按模型的首请求配置,绝不把初始化阶段的中间答案当作最终结果返回。
- **会话历史查询新增"仅运行时状态"选项**:存活轮询只需运行时状态时不再重复加载整段历史。
- **`omicos serve` 的复用提示在终端里可见**:当已有健康实例、第二个 serve 复用并退出时,提示不再被吞掉,也不会把终端留在原始模式。

- **New Agent2Agent (A2A) v1.0 protocol** — a built-in A2A server (JSON-RPC 2.0: message send and streaming, task get/list/cancel/subscribe, extended agent-card), agent-card discovery, authentication, and files/push; the app can also act as a client and call external agents as tools.
- **Separate approval tier for outbound A2A calls** — calling an external A2A agent sends conversation/analysis content to a third party, so these now have their own approval tier and pause for confirmation even in automatic mode (like MCP), instead of being treated as a silent read-only operation.
- **Hardened A2A forward compatibility** — when a peer on a newer protocol version replies with values this build doesn't recognize, the whole message no longer fails to parse; unknown values are treated as "unknown" and processing continues.
- **Steadier DeepSeek V4** — reasoning history for its tool calls is preserved, and a per-model first-request profile is added; intermediate bootstrap answers are never returned to you as the final result.
- **A "runtime-only" option for session-history queries** — liveness polling that only needs runtime state no longer reloads the whole history.
- **The `omicos serve` reuse notice is visible in the terminal** — when a healthy instance already exists and a second serve reuses it and exits, the notice is no longer swallowed and the terminal isn't left in raw mode.

## 0.3.29 — 2026-08-14

- **对齐各模型当前的推理接口契约**:请求/响应字段按各家最新的 reasoning 接口契约校准。
- **工具调用身份在审批前后保持一致**:经过审批后工具调用的身份不再错乱,进度与结果正确对应。
- **会话 ID 使用完整 UUID**:会话标识使用完整 UUIDv4,降低碰撞风险。
- **浏览器文件路径的查询参数正确解码**:浏览器文件路径中经表单编码的查询参数(如路径里的空格)现在能正确解码。
- **为 Python 运行时下发渲染授权**:图形渲染所需的授权凭据会下发给 Python 运行时。
- **可挂接外部管理的 SSH 运行时**:支持接入由外部管理的 SSH 运行时。
- **Windows:不再被残留的服务锁卡住**:能识别已退出的服务锁持有者,启动不再被过期锁阻塞。

- **Aligned with each model's current reasoning API contract** — request/response fields are calibrated to each provider's latest reasoning contract.
- **Consistent tool-call identity across approval** — a tool call's identity is no longer scrambled after approval, so progress and results map correctly.
- **Full UUID session IDs** — sessions now use a full UUIDv4 identifier, reducing collision risk.
- **Correct decoding of browser file-path query parameters** — form-encoded query parameters in browser file paths (such as spaces in a path) are now decoded correctly.
- **Rendering authority for the Python runtime** — the credential needed for graphics rendering is provided to the Python runtime.
- **Attach an externally managed SSH runtime** — you can now hook up an SSH runtime managed outside the app.
- **Windows: no longer stuck on a stale serve lock** — an exited serve-lock holder is detected, so startup isn't blocked by a leftover lock.

## 0.3.28 — 2026-08-12

- **按项目划分的记忆与召回**:记忆可以按项目归档、按项目召回,资料随当前模型组织。
- **可中断当前工作区内核**:新增"中断活动工作区内核"的能力,长任务可以及时打断。
- **历史检索的权限判定更合理**:检索自己历史的权限改为按你在任意研究域里持有的最高档位判定——持 Pro 的用户不会因某个领域的档位过期而被误判成免费、进而拒绝访问自己的历史。
- **桌面更新健康检查对中国大陆网络更友好**:诊断改为同时探测国内更新节点并与海外节点竞速,任一可达即视为正常(此前只探测海外节点,国内网络会一律误报"无法连接更新主机",而更新其实经国内节点正常)。

- **Per-project memory and recall** — memories can be filed and recalled per project, with the dossier organized around the current model.
- **Interruptible active-workspace kernel** — a new "interrupt the active workspace kernel" capability lets you stop long-running tasks promptly.
- **Fairer entitlement check for history search** — permission to search your own history is now decided by the highest tier you hold across any research domain, so a Pro user isn't misread as free (and denied their own history) just because one domain's tier has lapsed.
- **Desktop update health check is friendlier to networks in mainland China** — the diagnostic now also probes the in-region update node and races it against the overseas one, treating either as healthy; previously it probed only the overseas node and would always report "cannot reach the update host" from within China even though updates were served fine in-region.

## 0.3.27 — 2026-08-11

- **HE 切片查看器改为真·深度缩放**:此前把整张切片渲染成一张定分辨率图片、前端用 CSS 放大,超过约 2 倍就发糊;现在改为按需生成对应层级的清晰瓦片,像 NDP.view / QuPath 那样平滑放大。
- **流式工作区上传**:大文件上传改为流式,不再一次性占用内存。
- **支持 DeepSeek V4 的推理模式**:可通过自定义供应商启用 DeepSeek V4 的 reasoning。
- **Windows 解释器选择器能找到 conda 环境**:在 Windows 上正确发现 conda 环境。
- **自更新更稳**:重启前先恢复被替换的可执行文件路径(仅在确认新文件存在后处理),避免更新后找不到自身。
- **会话上下文解析修复**:更准确地准备约束引用、复位新一轮状态并收敛缓存清理范围。
- **CLI 与 Web 之间交接工作区与会话**。

- **True deep-zoom in the HE slide viewer** — previously the whole slide was rendered to a single fixed-resolution image and enlarged with CSS, which got blurry past ~2×; it now serves sharp tiles at the appropriate level on demand, zooming smoothly like NDP.view / QuPath.
- **Streamed workspace uploads** — large-file uploads now stream instead of being held in memory all at once.
- **DeepSeek V4 reasoning support** — DeepSeek V4's reasoning mode can be enabled via custom providers.
- **The Windows interpreter picker finds conda environments** — conda envs are now discovered correctly on Windows.
- **More robust self-update** — the replaced executable path is restored before restart (only once the new file is confirmed present), so the app can always find itself after an update.
- **Conversation context resolution fixes** — constraint references are prepared more accurately, per-turn state is reset, and cache cleanup is scoped more tightly.
- **Workspace and session hand-off between the CLI and the web app**.

## 0.3.26 — 2026-08-10

- **上下文用量统计更准**:token 统计按实际生效的历史上报,与真正送进 prompt 的内容一致。
- **CLI 选择器滚动时保持高亮**:滚动候选列表时当前选中项不再消失。
- **SSH 分叉会话保留上下文**:从 SSH 远程连接分叉会话时,继承的上下文得以保留。

- **More accurate context-usage stats** — token counts are reported against the history that actually takes effect, matching what is really sent into the prompt.
- **The CLI picker keeps its highlight while scrolling** — the current selection no longer disappears when scrolling the candidate list.
- **SSH forked conversations keep their context** — forking a conversation from an SSH remote connection now preserves the inherited context.

## 0.3.25 — 2026-08-08

- **修复 Anthropic OAuth(Claude Code 形态)登录**:按 Claude Code 的请求形态发起 Anthropic OAuth,登录不再失败;中继探测也改用当前活动的 Anthropic 模型。
- **CLI 连对本地 Core、跟随其上报端口**:CLI 复用预期的本地 Core 实例并跟随它实际上报的端口(端口即使未变也能唤醒监听),避免连错实例或端口漂移。
- **工作区可新建文件夹**:工作区选择器/文件浏览器现在能直接创建目录。
- **远程更新时保护进行中的工作**;回放的 SSH 导出改走命名连接。
- **文件保存/重命名/移动按会话工作区隔离**:保存、重命名、移动文件时的相对路径按当前会话自己的工作区解析(与打开文件一致)——从图表打开的 notebook 会存回该会话的工作区,而不是内核启动目录;越界写入保护照旧,会话内写入无法逃出其工作区。

- **Fixed Anthropic OAuth (Claude Code style) sign-in** — Anthropic OAuth is now initiated in the shape Claude Code expects, so sign-in no longer fails; relay probing also uses the currently active Anthropic model.
- **The CLI connects to the right local Core and follows its reported port** — the CLI reuses the intended local Core instance and follows the port it actually reports (waking the listener even when the port is unchanged), avoiding wrong-instance connections and port drift.
- **Create folders in the workspace** — the workspace picker / file browser can now create directories directly.
- **In-progress work is protected during remote updates**; replay's SSH export now goes over a named connection.
- **File save / rename / move are scoped to the conversation's workspace** — relative paths for saving, renaming, and moving files now resolve against the current conversation's own workspace (matching how files are opened) — a notebook opened from a figure is saved back into that conversation's workspace rather than the kernel's startup directory; the existing out-of-bounds write protection still applies, so writes within a conversation cannot escape its workspace.

## 0.3.24 — 2026-08-06

- **远程内核的文件下载改为流式传输**:远程内核下载文件时改经 WebSocket 桥接流式传输,大文件不再一次性占用内存。
- **模型 API 契约对齐**:请求/响应字段按各家当前的接口契约校准,减少新模型上的兼容问题。
- **并发远程启动不再互相覆盖**:每次远程启动的日志与 PID 文件按启动唯一命名,并发启动不再抢占彼此的 PID;失败的启动会在退出时清理自己的临时文件。
- **目录订阅缓存状态更一致**:保持订阅缓存的一致性,避免刷新时状态错乱。

- **Streamed file downloads from remote kernels** — downloading a file from a remote kernel now streams over the WebSocket bridge, so large files no longer have to be held in memory all at once.
- **Model API contract alignment** — request/response fields are calibrated to each provider's current API contract, reducing compatibility issues with new models.
- **Concurrent remote launches no longer clobber each other** — each remote launch's log and PID file is uniquely named per launch, so concurrent launches don't steal each other's PID; a failed launch cleans up its own temp files on exit.
- **More consistent catalog subscription cache** — subscription cache state is kept consistent to avoid it getting confused on refresh.

## 0.3.23 — 2026-08-05

- **长任务不再因反复压缩上下文而中途卡死**:上下文压缩此前每轮硬性最多 2 次,即使一次压缩已经把上下文大幅缩小,仍可能因"压完还是偏大"直接把这一轮判死;现在改为根据"压缩是否真的在起作用"来决定是否继续,并修复了一处会把关键查找信息一并压掉的路径。
- **并行/嵌套工具的进度归因更准**:进度显示为每次工具执行保留正确归因,不再把并行或嵌套工具的进度错挂到别处。
- **更安全地检查与恢复「无主」会话**:对没有明确归属的旧会话提供只读检查与安全的重新认领,仅在确认这份数据从未被别的账号共用过时才认领,确认属于别人的会话保持不动。

- **Long tasks no longer stall on repeated context compaction** — context compaction was capped at 2 attempts per turn, so even when a single pass had already shrunk the context substantially, the turn could still be killed for being "too large after compacting"; it now continues based on whether compaction is actually making progress, and a path that could compact away key lookup information is fixed.
- **More accurate progress attribution for parallel/nested tools** — the progress display keeps the correct attribution for each tool execution instead of mis-attaching parallel or nested tool progress.
- **Safer inspection and recovery of "ownerless" conversations** — older conversations without a clear owner get a read-only inspection and a safe re-claim path, claimed only when the data was never shared with another account; conversations confirmed to belong to someone else are left untouched.

## 0.3.22 — 2026-08-04

- **新模型不再退化成 32K 上下文**:供应商 `/models` 返回的能力信息此前被丢弃,导致每个新模型都落回通用 32K 默认窗口;现在保留一小组通用能力元数据(不含定价等易变字段），新模型的真实上下文窗口得以正确显示。
- **排队消息不再丢附加图片**:排队期间贴的图片此前会在恢复排队消息时被悄悄覆盖丢失;现已修复,并顺带整理了 CLI 与 App 之间的队列/跨端会话对齐。
- **图表 PDF 里的文字可再编辑**:自动导出的图表 PDF 改用 TrueType 字体,在 Illustrator 等工具里文字可编辑(此前为不可编辑的 Type 3)。
- **目录「刷新」按钮真正刷新**:手动刷新不再被后台的缓存捷径接住,现在保证真的向服务端请求一次。
- **新增按连接的远程 OAuth**:可直接在某台已连接的远程内核上完成 OAuth 登录,凭据由那台机器自己持有和续期。
- **安全恢复「无主」会话**:账号隔离上线前留下的旧会话有了安全的重新认领路径,仅在确认数据从未被别的账号共用时才认领,属于别人的会话保持原样。
- **停止远程内核时清理更彻底**:改为对整个进程组发信号,顺带收掉旧版包装脚本遗留的孤儿内核进程。

- **New models no longer degrade to a 32K context** — capability info from the provider's `/models` endpoint was being discarded, so every new model fell back to a generic 32K window; a small set of general capability metadata (no volatile fields like pricing) is now retained, so new models show their real context window.
- **Queued messages no longer drop attached images** — images added while a message was queued could be silently overwritten and lost when the queued message was restored; fixed, along with tidying up queue / cross-device session alignment between the CLI and app.
- **Text in exported chart PDFs is editable again** — auto-exported chart PDFs now use TrueType fonts, so text is editable in tools like Illustrator (previously non-editable Type 3).
- **The catalog "Refresh" button actually refreshes** — a manual refresh is no longer caught by the background cache shortcut and now always asks the server.
- **Per-connection remote OAuth** — you can complete an OAuth sign-in directly on a connected remote kernel, with the credentials held and renewed by that machine.
- **Safe recovery of "ownerless" conversations** — older conversations left before account isolation now have a safe re-claim path, claimed only when the data was never shared with another account; conversations confirmed to belong to someone else are left untouched.
- **Cleaner shutdown of remote kernels** — stopping a remote kernel now signals the whole process group and also reaps orphaned kernel processes left by an older wrapper script.

## 0.3.21 — 2026-08-03

- **远程内核更新后不再误报「已更新」**:更新判断改为探测「实际在跑的运行时」版本,而不是磁盘上的可执行文件——新文件已就位、但内核进程还是旧版本时,连接界面现在会正确进入更新流程;同时修复了终止信号未被转发、导致原生内核进程被落下、继续占用端口的问题。
- **Windows 稳定性**:修复一处会导致 Windows 版内核编译不出来的问题。

- **Remote kernels no longer falsely report "up to date"** — the update check now probes the *running* runtime's version rather than the on-disk executable, so when a new file is in place but the kernel process is still the old version, the connection screen correctly enters the update flow; also fixes termination signals not being forwarded, which could leave the native kernel process orphaned and holding its port.
- **Windows stability** — fixed an issue that could prevent the Windows kernel from building.

## 0.3.20 — 2026-08-01

- **修复:某些情况下助手「什么都没回」**——一次内部写入竞争会在回答开始输出之前就让整轮失败;现在这类非关键写入失败不再中断本轮。
- **修复:非默认工作区里的图表打不开**——图片现在按会话自己的工作区解析,而不是内核启动时的固定目录(文件一直好好在磁盘上)。

- **Fixed: the assistant occasionally "returned nothing"** — an internal write race could fail the whole turn before the answer began streaming; such non-critical write failures no longer interrupt the turn.
- **Fixed: figures wouldn't open in a non-default workspace** — figures now resolve against the conversation's own workspace rather than the kernel's fixed startup directory (the files were always safely on disk).

## 0.3.19 — 2026-07-31

- **目录同步大幅省流量**:agent/skill 清单同步改为协商 gzip 压缩(同一份清单从 28KB 降到约 6KB),内容没变时用条件请求换回空响应,不再重复下载已有字节。
- **服务端主动推送目录更新**:管理端改动后,在线内核会被直接通知并立即同步对应类别,不必等下一次轮询;定时轮询保留为兜底。
- **续期不再顺带重拉整个目录**:只有权益真的变动(升级/降级/新购一个研究领域)才立即重同步,权益不变时不再无谓重拉。
- **每个请求带上版本号**:内核访问云端时带上 `omicos-core/<版本>`,便于线上排查区分内核版本。
- **Notebook Copilot 锁定当前选中单元格**:每轮以编辑器里选中的单元格为准,过期坐标直接拒绝而非猜测;单元格编号改为与编辑器一致的从 1 开始。

- **Much leaner catalog sync**: agent/skill catalog sync now negotiates gzip (a catalog dropping from ~28KB to ~6KB) and uses conditional requests to get an empty response when nothing changed, instead of re-downloading bytes it already has.
- **Server-pushed catalog updates**: after an admin change, online kernels are notified directly and sync the affected category immediately, without waiting for the next poll; periodic polling remains as a fallback.
- **Renewal no longer re-pulls the whole catalog**: a full re-sync happens only when entitlements actually change (upgrade / downgrade / buying a new research domain), not on every credential renewal.
- **A version header on every request**: the kernel now identifies itself as `omicos-core/<version>` when calling the cloud, making it possible to tell kernel versions apart when investigating issues.
- **Notebook Copilot locks to the selected cell**: each turn targets the cell selected in the editor and refuses stale coordinates instead of guessing; cell numbers now start at 1 to match the editor.

## 0.3.18 — 2026-07-26

- **文件搜索更省、结果可完整取回**:搜索新增「只列匹配文件」「按文件计数」两种模式,便于先廉价定位再钻入内容;当内联结果被截断时,完整结果会写到临时文件供取回。
- **更可靠的会话保存与损坏历史恢复**:会话库写入加了跨进程锁与原子替换,保存失败时如实报错而非留下半截;并能从可解析的旧历史恢复标题与正文,覆盖前先备份。
- **委派的专家用自己的技能**:被委派的 agent 现在按它自己的授权集运行,而不是发起这一轮的 agent 的。
- **Notebook Copilot 更安全**:每次改写/执行都绑定到当前锁定的 notebook 与已校验的单元格,信息过期即安全拒绝,并采用带完整性校验的原子保存,避免切换标签或同步把操作误导到别的 notebook。
- **Windows 稳定性**:修复根目录/驱动器路径导致内核起不来的问题(含从 `E:\` 保存后被历史损坏成裸 `E:` 的工作区),内核中断时干净地清理整棵进程树。
- **登录后不再被暂显为 Community**:CLI 登录后权限就绪前,Pro 用户不会被短暂判成社区版。
- **诊断更清楚**:分别报告「网络可达」与「登录鉴权」,并且绝不输出任何令牌或身份信息。

- **Leaner file search with retrievable full results**: search adds "list matching files only" and "count per file" modes for cheap location before drilling into content; when the inline result is truncated, the full result is written to a temp file you can retrieve.
- **More reliable conversation saves and corrupted-history recovery**: the conversation store now uses a cross-process lock and atomic replacement, reports errors honestly instead of leaving a half-written file, and can recover titles and content from parseable legacy history (with a backup before overwrite).
- **Delegated experts use their own skills**: a delegated agent now runs under its own authorizations rather than the agent that started the turn.
- **Safer Notebook Copilot**: each edit/execution is bound to the currently pinned notebook and verified cells, safely refuses when that information is stale, and saves atomically with an integrity check — so switching tabs or a sync can't redirect an action to a different notebook.
- **Windows stability**: fixed root/drive paths that could stop the kernel from starting (including workspaces saved from `E:\` and historically corrupted to a bare `E:`), and clean whole-process-tree cleanup on kernel interrupt.
- **No brief "Community" after sign-in**: Pro users are no longer momentarily treated as Community while permissions initialize after a CLI login.
- **Clearer diagnostics**: network reachability and login authentication are reported separately, and no token or identity information is ever printed.

## 0.3.17 — 2026-07-24

- **更聪明的会话标题**:新会话在第一轮完成后由模型生成一个简洁标题(侧边栏动画更新),不再只是截断你的第一句话;并保护无法读取的历史、恢复会话标题。
- **文件搜索更快更干净,并修复超大会话拖垮云同步**:文件搜索 / 通配 / 列目录改用更强的引擎,统一忽略 `.omicos`、`node_modules`、`target` 等目录,搜索输出加了上限——修复了个别会话因体积异常膨胀(数百 MB)而云同步卡死的问题。
- **同步自愈**:遇到异常巨大的单条记录时自动修复,不再无限重试、卡住整个同步。

- **Smarter conversation titles**: a new conversation gets a concise model-generated title after its first turn (the sidebar animates the update), instead of just truncating your first message; unreadable history is protected and conversation titles are restored.
- **Faster, cleaner file search, and a fix for oversized conversations stalling cloud sync**: file search / glob / list now use a stronger engine, consistently ignore directories like `.omicos`, `node_modules` and `target`, and cap search output — fixing cases where a conversation grew abnormally large (hundreds of MB) and jammed cloud sync.
- **Self-healing sync**: an abnormally large single record is now repaired automatically instead of retrying forever and stalling the whole sync.

## 0.3.16 — 2026-07-23

- 本次更新修复了服务器连接 bug。

- This update fixes a server connection bug.

## 0.3.15 — 2026-07-22

- **MCP 服务器可以带界面了(MCP Apps)**:支持 MCP 服务器提供交互式界面并在对话中渲染;已渲染的界面在该回合结束后仍能继续调用其工具。
- **可以用本地路径的 MCP 服务器**,并把原来含糊的「握手失败」换成明确的预检提示(目录是否存在、命令是否可执行等),不用再猜哪里配错了。
- **一键安装精选的非 npm MCP 服务器**:无需打开终端;来源固定、安装前校验文件完整性,并会先征得你的同意。
- **可安装的服务器目录改为云端下发**:新增服务器或修复失效的下载链接不再需要你升级客户端。
- **自定义供应商的上下文窗口以你的设置为准**:此前若与某个内置模型同名,你填写的窗口会被内置值悄悄覆盖,现已修正。
- **长时间运行更省资源**:修复「运行状态」进程采样在长期运行下的内存与文件句柄增长。

- **MCP servers can now ship a UI (MCP Apps)**: MCP servers may provide an interactive interface rendered inside the conversation, and a rendered app can keep calling its tools after that turn ends.
- **Use MCP servers from a local path**, with the vague "handshake failed" replaced by specific pre-flight checks (does the directory exist, is the command executable, …) so you no longer have to guess what's misconfigured.
- **One-click install for curated non-npm MCP servers**: no terminal needed; sources are fixed, file integrity is verified before install, and your consent is requested first.
- **The installable-server catalog is now served from the cloud**: adding a server or fixing a dead download link no longer requires you to update the client.
- **A custom provider's context window now wins**: if it shared a name with a built-in model, your configured window was silently overridden — fixed.
- **Lighter long-running resource use**: fixed memory and file-handle growth in the process sampler behind the runtime status view.

## 0.3.14 — 2026-07-21

- **新增证据模式(Evidence mode)**:开启后,每个结论都用引用的文献或来自数据的具体数字支撑,并强制附上反方证据——新增引用文献、引用数据、查找反证三种能力,配合独立校验。面向 Pro 等级的组学(omics)分析。
- **分域权益判定修正**:同时拥有不同研究域权益的用户(例如「人文社科 Pro、组学社区版」),现在能按当前所在域正确解锁该域的付费 agent 与 skill,不再被其他域的等级误挡。
- **记忆系统重构**:记忆条目新增分类与「有效期」信息——失效的记忆是被标记为过期而非删除(文件保留作历史),默认只召回当前有效的事实;「常用」的记忆按最近一次被用到来衡量,越常用越保持在前,长期不用的逐渐淡出。
- **其它稳定性**:已保存连接的打开更稳、轮次事件按会话隔离、内核根目录与新建对话默认目录分离。

- **New: Evidence mode**: when on, every conclusion is backed by a cited reference or a concrete number from your data, and counter-evidence is required — adding cite-literature, cite-data and find-counter-evidence capabilities with an independent check. For Pro-tier omics analysis.
- **Per-domain entitlement fix**: users who hold entitlements in different research domains (e.g. "Humanities Pro, omics Community") now correctly unlock a domain's paid agents and skills based on the domain they're in, instead of being blocked by another domain's tier.
- **Memory system redesign**: memory entries gain a category and validity information — a superseded memory is marked expired rather than deleted (the file is kept as history), and only currently-valid facts are recalled by default; "frequently used" memories are measured by when they were last used, so the ones you rely on stay near the top while ignored ones fade out.
- **Other stability**: steadier opening of saved connections, per-conversation isolation of turn events, and separation of the kernel's root directory from the default directory for new conversations.

## 0.3.13 — 2026-07-21

- **会话行菜单**:每条会话可置顶 / 归档 / 标为未读,并跨设备同步。
- **本地会话的模型也同步到云端**:在另一台设备打开同一会话时能看到相同的模型。
- **修复:远程会话的「后续建议」不再报错**:SSH 隧道会话的后续建议面板此前总显示「建议暂不可用」,现已修正。

- **Conversation row menu**: each conversation can be pinned / archived / marked unread, synced across devices.
- **A local conversation's model now syncs to the cloud**: open the same conversation on another device and you'll see the same model.
- **Fixed: "follow-up suggestions" no longer error on remote conversations**: the suggestions panel for SSH-tunnel conversations used to always show "unavailable"; fixed.

## 0.3.12 — 2026-07-20

- **远程连接更稳定**:优化 SSH 远程内核的关闭、就绪判定与状态刷新,并按连接把工作区操作路由到正确的内核,减少抖动。
- **安全增强**:强化 API 密钥的本地保护——密钥默认只保留在你本机,仅在你明确同意时才同步到远程服务器。
- **「保存代码」修复**:修复在远程 / 云会话下导出代码时可能提示缺少某供应商 API Key 的问题(现经本机凭据完成导出)。
- **kimi 思考档**:kimi-coding-plan 现支持三档思考强度。

- **More stable remote connections**: improved shutdown, readiness detection and status refresh for SSH remote kernels, with per-connection routing of workspace actions to the right kernel.
- **Security hardening**: stronger local protection of API keys — keys stay on your machine by default and are synced to a remote server only when you explicitly consent.
- **"Save code" fix**: fixed a possible "missing API key" error when exporting code in a remote/cloud session (the export now uses this machine's credentials).
- **kimi thinking levels**: kimi-coding-plan now supports its three thinking levels.

## 0.3.11 — 2026-07-18

- **远程运行时与状态轮询更稳**:改进远程连接的运行时管理与状态查询,减少远程内核在连接、状态刷新上的抖动。
- **新增 Grok OAuth 登录**,并修复将 Anthropic 作为自定义供应商配置时的问题。

- **Steadier remote runtime & status polling**: improved runtime management and status queries for remote connections, reducing jitter on connect and status refresh.
- **Added Grok OAuth sign-in**, and fixed configuring Anthropic as a custom provider.

## 0.3.10 — 2026-07-17

- **看清内核「卡住还是在算」**:进程状态面板新增 AI 栈分析——采样共享 Python 内核的调用栈,再让你配置的模型解读它到底在忙什么(而不只是知道它还活着)。桌面端首次分析可经系统授权对话框临时提权(默认关闭)。
- **worker 死亡不再偷偷重跑**:Python worker 执行中途死掉(如内存不足被杀)时,不再静默重启并把整段代码再跑一遍,而是如实报出。
- **命令行 / 终端界面与网页端对齐**:发言人标签、复核 check 卡片、深度研究报告识别、计划模式等。
- **更快打开长会话**、修复自动更新回退清单、会话同步改为增量推送、PDF 阅读工具鼓励通读全文。

- **See whether a kernel is stuck or working**: the process panel adds an AI stack analysis — it samples the shared Python kernel's call stack and has your model explain what it is doing (not just that it is alive). On desktop the first analysis can request temporary elevation via a system dialog (off by default).
- **No more silent re-runs on worker death**: when a Python worker dies mid-execution (e.g. killed for memory), the kernel now reports it honestly instead of silently restarting and re-running the whole cell.
- **CLI / terminal UI aligned with the web app**: speaker labels, review check cards, deep-research report detection, plan mode, and more.
- **Faster long-conversation opens**, a fix so the auto-update rollback list is preserved, incremental conversation sync, and a PDF reader that encourages reading the full document.

## 0.3.9 — 2026-07-16

- **环境明明好了却说「没装环境」的问题修复**:内核是否能跑 Python 的判断会在真正拦下你之前重新探测,环境一好就自动放行(此前需重启才能恢复)。
- **会话在「将运行它的机器」上创建、执行**:面向 SSH 远程时,会话不再诞生在错的机器上。
- **进程监控只看自家进程**:共享 HPC 登录节点上运行时不再扫描整机进程,避免占用大量 CPU。
- **自动更新支持回退到指定旧版本**、远程离线会话可在本地保留只读镜像、网络诊断可询问远程能否连云。

- **Fix for "environment not installed" when it actually is**: the check for whether the kernel can run Python re-probes before it blocks you, and releases automatically once the environment is ready (previously a restart was required).
- **Conversations are created and executed on the machine that will run them**: for SSH remotes, a conversation no longer starts on the wrong machine.
- **Process monitoring watches only its own processes**: on shared HPC login nodes it no longer scans the whole machine, avoiding heavy CPU use.
- **Auto-update can roll back to a named older version**, remote/offline conversations keep a read-only local mirror, and network diagnostics can ask the remote whether it can reach the cloud.

## 0.3.8 — 2026-07-16

- **远程会话修复**:不再凭空生成打开为空的「幽灵会话」;对远程会话的操作正确作用到其所在机器。
- **生物数据库自助密钥新增两项**:Hugging Face 令牌(病理 / 蛋白基础模型需要)与 openFDA 密钥(可选提额)。
- **命令行终端输入体验稳定化**。

- **Remote-conversation fixes**: no more empty "ghost" conversations, and actions on a remote conversation reach the machine that holds it.
- **Two more self-serve database keys**: a Hugging Face token (for gated pathology/protein foundation models) and an openFDA key (optional, raises rate limits).
- **Steadier CLI terminal input**.

## 0.3.6 — 2026-07-16

- **连接 SSH 远程时又能看到远程会话**:侧栏可直接列出隧道另一端内核持有的会话。
- **进程凭据缺失也能自愈**,不再卡在离线状态。

- **Remote conversations visible again over SSH**: the sidebar can list conversations held by the kernel at the other end of the tunnel.
- **Self-healing when a process credential is missing**, instead of getting stuck offline.

## 0.3.5 — 2026-07-14

- **多工作区 + 会话级远程路由(重大更新)**:会话改为全局存储,任意目录启动都能看到本机所有会话;内核按工作区分池、按会话路由;SSH 远程改为每会话各自的目标(会话留本地、远程仅作执行器)。
- **会话删除双向同步**:本机删的不再在别处「复活」,别处删的也能同步回来。
- **网络诊断**:暴露本机真实出网状况(代理、TLS 信任根、系统时钟、按功能可达性),帮你定位「浏览器能连、omicOS 连不上」。
- **稳定性**:依赖安装加真实超时避免卡死;修复若干登录 / 凭据导致的循环;缓存 conda 环境发现(此前每次都要等 9–12 秒)。

- **Multi-workspace + per-conversation remote routing (major)**: conversations are now stored globally and visible from any launch directory; kernels are pooled per workspace and routed per conversation; SSH remotes become a per-conversation target (the conversation stays local, the remote is just an executor).
- **Two-way conversation deletion**: a conversation you delete here no longer "revives" elsewhere, and deletions made elsewhere sync back.
- **Network diagnostics**: surfaces this machine's real connectivity (proxy, TLS roots, clock, per-feature reachability) to explain "the browser connects but omicOS can't".
- **Stability**: real timeouts on dependency installs to avoid hangs; several login/credential loops fixed; cached conda-environment discovery (previously a 9–12s wait each time).

## 0.3.4 — 2026-07-14

- **修复不完整的打包 skill 缓存**:若资源只下载了一半,不再被误当作「已是最新」。

- **Fixed incomplete packaged-skill caches**: a half-downloaded resource tree is no longer treated as "already up to date".

## 0.3.3 — 2026-07-12

- **子调用「运行」行可查错、可回溯**:出上下文的子模型委派(网页抓取智能提取、PDF / 图像识别、整 agent worker)在界面显示为一行「运行」,此前失败只有一个点不开的红点;现在带上失败原因,并能回溯到发起它的父调用(如抓取失败可点开看 URL 与结果)。

- **Clickable, traceable "run" rows for sub-calls**: out-of-context sub-model delegations (web-fetch extraction, PDF/image vision, whole-agent workers) show as a "run" row; failures used to be a red dot you couldn't open — now they carry the failure reason and link back to the parent call (e.g. a failed fetch opens its URL and result).

## 0.3.2 — 2026-07-12

- **并行工具调用不再互相串味**:修复 Codex / Gemini 在一次响应里发出多个并行工具调用时,参数被错误拼接、导致某个工具戴着另一个工具参数的问题(对深度研究影响最大)。
- **上下文窗口修正**:将 Codex 的 gpt-5.5 上下文窗口离线回退值修正为 272k,避免自动压缩撑过真实窗口。

- **Parallel tool calls no longer bleed into each other**: fixed Codex/Gemini so multiple parallel tool calls in one response don't get their arguments merged (which made a tool run with another tool's arguments) — most impactful for deep research.
- **Context-window fix**: corrected the offline fallback for Codex gpt-5.5 to 272k so auto-compaction doesn't overshoot the real window.

## 0.3.1 — 2026-07-12

- **Skill 可携带打包程序(opt-in)**:skill 现可声明一个打包运行时入口,让它携带可直接运行的程序;未声明的 skill 行为不变。

- **Skills can carry a packaged runtime (opt-in)**: a skill may declare a packaged runtime entry point so it can ship a directly runnable program; skills that don't declare one behave as before.

## 0.3.0 — 2026-07-11

- **多研究域支持**:内核按研究域分别拉取并缓存各自的 agent / skill 阵容,切换域即切换整套;组学(omics)默认行为与之前完全一致。
- **深度研究能力(P0)**:新增并行网页抓取 / 批量搜索工具,内置严格的安全防护(防止访问内网 / 元数据地址、DNS 重绑定)与并发 / 内存上限,避免宽扇出把内核撑爆。
- **云端能渲染 agent 自存的图**:agent 用自定义文件名 / 绝对路径保存的图,现在也能在手机 / 网页端正确显示(仅上传工作区内的真实图片,不改动消息内容)。
- **云端会话过期能被感知**:会话过期时客户端会正确提示重新登录,而不是静默失败。
- **生物数据库调用也走本地转发**:无外网的远程内核发起的生物库请求经本机(持有密钥与外网)回传执行,**真实密钥自始至终不离开本机**。
- **新增 `fanout_only` agent 能力**:让特定 agent 只能扇出委派、不能回调,从根上消除深度研究的递归空转。

- **Multi-domain support**: the kernel fetches and caches a separate agent/skill lineup per research domain and switches the whole lineup when you switch domains; the omics domain behaves exactly as before.
- **Deep research (P0)**: new parallel web-fetch / batch-search tools with strict safety guards (blocking internal/metadata addresses and DNS rebinding) and concurrency/memory caps so a wide fan-out can't exhaust the kernel.
- **The cloud can render figures an agent saved itself**: figures saved with custom names/absolute paths now display correctly on mobile/web (only real in-workspace images are uploaded; message content is untouched).
- **Cloud session expiry is now surfaced**: when a session expires the client prompts a re-login instead of failing silently.
- **Biology-database calls can route through your machine**: for an offline remote kernel, biology-database requests are relayed through this machine (which holds the keys and internet), and the **real keys never leave your computer**.
- **New `fanout_only` agent capability**: lets a specific agent only fan out work and never call back, structurally eliminating recursive spinning in deep research.
