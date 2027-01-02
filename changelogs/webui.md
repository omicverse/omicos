<!-- 由 scripts/release-notes.mjs 从 releases/webui/ 生成,请勿直接编辑。 / Generated from releases/webui/ by scripts/release-notes.mjs — do not edit. -->

# omicos 网页端(webui)更新记录 / Changelog

浏览器 / 桌面 App 内的界面。随桌面 App 静默 OTA 更新,无需手动操作。
The in-browser / in-desktop interface. Delivered silently via OTA with the desktop app.

> 网页端与内核是相互独立的两条发版线,版本号不共用。部分改动需配合对应版本的内核。
> The web UI and the kernel are independent release lines with separate version numbers; some changes require a matching kernel version.

---

## 0.3.73 — 2027-01-02

- 对话里可以直接显示数据卡片和小型示意图：数值、分段量表和简单图示会在回复中渲染成卡片，可以放大查看、复制或查看源码。需要 Core 0.5.46 及以上。
- Bot 记忆页可以查看笔记本的归档，搜索、恢复或删除被移出的笔记。需要 Core 0.5.46 及以上。
- 论文修改工具：审稿历史按轮次配对，修改请求只用文字核对；草稿会保留，提交前的检查和导出保持一致；旧内核上不再发出文字请求。
- 微信登录的各个状态跟随语言设置。

- Replies can show data cards and small diagrams inline: numbers, segmented gauges and simple visuals render as cards you can enlarge, copy or view as source. Needs Core 0.5.46 or later.
- The bot memory page shows each notebook's archive, where you can search, restore or delete notes that were moved out. Needs Core 0.5.46 or later.
- Manuscript revision: review histories pair up by round and revision requests are checked with text only; drafts are kept and pre-submission checks match the export; older Cores are no longer sent the text request.
- The WeChat sign-in states follow the language setting.

## 0.3.71 — 2027-01-01

- 新增「论文修改」工具：导入论文各版本和审稿意见，逐条对照原稿整理，补分析、核对证据，起草给审稿人的回复，投稿前有检查清单；在对话里提到审稿回复时会提示打开。
- 更多界面文字跟随语言设置：工作台、模型设置、笔记本、定时消息、云任务、订阅、个人资料、AnnData、套餐、结账、发票、登录、算力和对话。
- 桌面各处的算力点数统一显示两位小数；输出速度面板不再在最后一次读数标签切换时抖动。
- 长时间回复期间实时对话内容的更新不再拖慢界面；较旧的 WebView 也能导入和预览 PDF；本机恢复验证通过后，过时的升级提示会自动消失。
- 发消息时沿用当前对话选中的模型和本地端点；无密钥的本地端点需要 Core 0.5.45 及以上。

- New manuscript revision tool: load your paper versions and the reviewers' comments, match each comment with the manuscript, add analyses and check the evidence, draft the replies, and run a pre-submission checklist. Chat suggests it when you mention a review.
- More of the interface follows the language setting: workbench, model settings, notebook, scheduled messages, cloud tasks, subscriptions, profile, AnnData, plans, checkout, invoices, sign-in, compute and chat.
- Compute credits show two decimals everywhere on desktop, and the output speed panel no longer jumps when its last reading label changes.
- Live updates during long replies no longer slow the interface down, PDFs can be imported and previewed in older webviews too, and outdated upgrade prompts go away once the local kernel is verified as recovered.
- Messages keep using the model and local endpoint selected for the conversation; keyless local endpoints need Core 0.5.45 or later.

## 0.3.70 — 2026-12-29

- Bot：推翻一个假设后，依赖它的结论会标上「依据已推翻，要重新看」，提醒以卡片形式显示；群里负责审批的 Bot 连续批准的操作折成一行，点开可看每一条。
- Bot：排队时会说明是自动轮次用完了还是今日 token 上限到了；token 上限可以填任意整数；添加订阅文件夹、论文或定时唤醒后列表马上更新。

- Bots: when a claim is overturned, conclusions that rest on it are marked for another look and the notice shows as a card; a run of approvals in a group folds into one line you can expand.
- Bots: a waiting Bot says whether it used up its automatic turns or hit today's token cap; the token cap takes any whole number; adding a watched folder, paper feed or schedule updates the list right away.

## 0.3.69 — 2026-12-28

- Bot 实验室网络：好友的 Bot 可以组成跨用户的群一起讨论；文件端到端加密后转交，对方点「收下」才接收。需配合 Core 0.5.43 及以上。
- 画布打开一张图时不再先等代码重跑，代码在后台运行，可以随时停止；对话里能看到模型看图时看的是哪张。
- 修复：SSH 和云端对话在主机身份相同时不再混淆，丢失的 SSH 对话可以在原连接上找回；对话诊断可以预览。

- Bot lab network: friends' bots can meet in cross-user groups, and files travel end-to-end encrypted, arriving only after the other side accepts them. Needs Core 0.5.43 or later.
- The canvas opens a figure before its plotting code has re-run; the code continues in the background and can be stopped. Chats show which picture an image-viewing call looked at.
- Fixes: SSH and cloud chats no longer get mixed up when host identities match, a missing SSH chat can be recovered on its original connection, and chat diagnostics can be previewed.

## 0.3.68 — 2026-12-26

- 新功能「定时任务」：让一段指令按时自动运行，比如每天早上看新论文、检查数据目录里的新文件、跟进在跑的作业。每次运行新开一个对话并记入运行历史，有新结果时侧栏带蓝点；需要你批准时会停下来提醒。任务只在电脑开着、没有睡眠并且联网时运行；错过的运行在醒来后最多补跑一次。需配合 Core 0.5.42 及以上。
- 可以自己选哪些模型出现在对话的模型列表里（隐藏单个模型的设置要 Core 0.5.42 及以上才会保存）；右键对话即可打开菜单。
- 新建对话时可以直接选工作文件夹；订阅授权失效时会提示重新登录；很少的剩余额度不再显示为 0。
- 修复：启动时找回已完成的请求；账号服务短暂中断时不会被登出。

- New: Scheduled tasks. Run an instruction on a schedule, such as checking new papers every morning, watching a data folder for new files or following up running jobs. Each run opens a fresh chat and is kept in the run history, with a blue dot in the sidebar for new results; a run that needs your approval stops and lets you know. Tasks run only while your computer is on, awake and online, and missed runs catch up at most once when it wakes. Needs Core 0.5.42 or later.
- Choose which models appear in the chat model picker (hiding a single model is saved only with Core 0.5.42 or later), and right-click a conversation to open its menu.
- Pick a working folder straight from New Chat; you are asked to sign in again when subscription authorization fails; a small remaining balance no longer shows as 0.
- Fixes: completed requests are recovered at startup, and a brief account-service outage no longer signs you out.

## 0.3.67 — 2026-12-24

- 为付费云模型生图做好准备：出图前会先弹出一张确认卡片，写明张数和要扣的点数，你同意后才扣点；没出图时会说明原因，以及有没有扣点。这项功能要等后台为你的账号开放后才会出现。

- Ready for paid cloud image generation: before anything is drawn, a card shows the number of images and the points it will cost, and nothing is charged until you agree. When no image arrives, it says why and whether you were charged. It appears once it is switched on for your account.

## 0.3.66 — 2026-12-24

- 订阅生命科学、材料科学或人文社科的会员，同期赠送同等级的「泛 AI4S」会员，随原会员一起续期和到期。
- Pro 及以上会员每次付费开通或续费，赠送 1000 点云算力。

- A life science, materials or humanities membership now includes General AI4S at the same tier, renewing and ending with it.
- Pro and higher memberships come with 1,000 compute credits on every paid purchase or renewal.

## 0.3.65 — 2026-12-24

- 付费云模型改成红色，并换上模型厂商的 logo（DeepSeek、Qwen、GLM 等），右下角带一个金币角标，和免费云模型一眼就能分开。
- 付费云模型新增 DeepSeek V4.1 Flash (1214)，排在第一个。
- 订阅套餐的额度：输入框下方完整显示 5 小时、7 天、1 个月几个窗口，额度浮层更紧凑，剩余额度条更清楚。
- Antigravity：Google 要求账号验证时，设置页会提示「前往验证」，在浏览器里验证后回来点「测试」即可。
- 打开长对话时，不会再一直停在「正在恢复阅读位置…」。

- Paid cloud models are now shown in red with their maker's logo (DeepSeek, Qwen, GLM…) and a small coin badge, so they stand apart from the free cloud model at a glance.
- New paid cloud model: DeepSeek V4.1 Flash (1214), listed first.
- Coding-plan quotas: the bar under the composer shows every window (5 hours, 7 days, 1 month), and the quota popover is tighter with clearer remaining-quota bars.
- Antigravity: when Google asks to verify your account, Settings now offers a verify button; finish in the browser, then press Test.
- Opening a long chat no longer gets stuck on "Restoring your reading position…".

## 0.3.64 — 2026-12-23

- Bot 实验室网络（桌面端）：同一实验室里不同用户的 Bot 可以加好友、私聊。电脑开着时，好友的 Bot 派来的活会在本机的权限边界里自动处理，越界的会被拒绝，并记进「你不在时」。配合 Core 0.5.40 及以上。
- 自有算力：可以接入课题组的 SSH 服务器和 Slurm 集群，对话里会出现目标、凭据和作业卡片。配合 Core 0.5.40 及以上。
- 研究记忆延迟同步后，访问权限会自动刷新。

- Bot lab network (desktop): bots belonging to different people in the same lab can become friends and message each other. While your computer is on, work sent by a friend's bot runs inside this machine's limits; anything out of bounds is refused and listed under "While you were away". Works with Core 0.5.40 or later.
- Own compute: connect your lab's SSH servers and Slurm clusters; target, credential and job cards appear in the chat. Works with Core 0.5.40 or later.
- Research memory access refreshes after a delayed sync.

## 0.3.63 — 2026-12-22

- 模型选择里不再逐条列出付费云模型的价格（价格在设置里看，余额在输入框右下角）；免费和付费云模型用颜色区分：免费是青绿色，付费是金色。
- 免费云模型的上下文按它真实的 512K 计算，用量显示更准，长对话不会过早压缩。

- The model picker no longer lists each paid cloud model's prices (see Settings for prices; your balance is at the bottom right of the composer). Free and paid cloud models are told apart by colour: teal for free, gold for paid.
- The free cloud model's context now counts against its real 512K window, so usage reads correctly and long chats are not compacted early.

## 0.3.62 — 2026-12-22

- 免费云模型恢复可用。它回复慢的时候，输入框上方会提示：充值云算力点数后可以换用更快的付费云模型，点一下就去充值或切换。
- 模型选择里 omicOS 云端排在最前面。
- 回复因内容过滤中断时，错误卡片会说明原因，并提示检查问题和引用内容后再试。
- 被拒绝的工具调用不再显示绿色对勾；点数最多显示两位小数；云端任务超过 50 条时显示「50+」。
- 注册和激活页面跟随界面语言。

- The free cloud model works again. When it is slow, a notice above the composer offers a faster paid cloud model: one click to top up compute credits or switch.
- omicOS Cloud now comes first in the model picker.
- When a reply stops because of content filtering, the error card says so and suggests checking the question and quoted content before retrying.
- A refused tool call no longer shows a green check, credits show at most two decimals, and more than 50 cloud tasks read "50+".
- The sign-up and activation screens follow the interface language.

## 0.3.61 — 2026-12-21

- 新执行模式「智能审核」：日常安全的操作自动放行，有风险的先由本轮对话的模型审一次；花钱、对外发消息、推送或发布、大范围删除仍然问你（你点过「本会话允许」的除外）。每个自动决定都在对话里留一条，模式按钮旁显示批准和拦下的次数。配合 Core 0.5.38 及以上。
- 后台运行的 shell 命令显示为回执，每条一行进度；超时时会说明哪些进程是有意保留的。
- 后台任务会显示是哪个智能体在跑，发给它的消息显示为排队中。
- 界面语言默认跟随系统，直到你自己选一种；上下文用量和明细保持一致。

- New execution mode, Smart review: everyday safe steps run on their own, and risky ones are first checked by this turn's model. Spending, sending messages, pushing or publishing and large deletes still ask you, unless you allowed that tool for the session. Every automatic decision leaves a row in the chat, with approved and blocked counts by the mode button. Works with Core 0.5.38 or later.
- Shell commands run in the background show as a receipt with one progress row each; a timeout says which processes it deliberately kept.
- A background task shows which agent runs it, and messages sent to it show as queued.
- The interface language follows the system until you pick one, and context usage stays in step with its breakdown.

## 0.3.60 — 2026-12-21

- 对话：很宽的 Markdown 表格可以左右滚动查看，不再撑出消息区。
- 工作台：右侧栏默认宽度按窗口大小来定，给对话留出更多空间；你拖动过的宽度照旧保留。

- Chats: wide Markdown tables scroll sideways instead of spilling out of the message.
- Workbench: the right panel now opens at a width based on the window size, leaving more room for the conversation; a width you dragged to is kept.

## 0.3.59 — 2026-12-20

- Bot 唤醒：自动唤醒暂停时会写明原因，可以一键恢复；能看到近几天自动回合的结果，还能给每个 Bot 设每日 token 上限。
- Bot 订阅：可以让它旁听群里没点到它的讨论，接收其他 Bot 的发现、新邮件和 GitHub 动态、任务结束的通知，全部默认关闭。
- Bot 新增「经历」「结论」「目标」：看它记下的经历；看结论的证据等级和未决分歧；给它定目标，审批它申请扩大的范围；群目标的阶段可以由你确认或打回。
- 修复：对话里工作区图片改写后的 Markdown 会正确清理；编辑连接后 SSH 历史不再丢失。
- 配合 Core 0.5.37 及以上。

- Bot wake-ups: when automatic wake-ups pause you see why and can resume them in one click; recent automatic turns are tallied, and each bot can get a daily token cap.
- Bot subscriptions: let a bot listen in on group talk it was not named in, and receive other bots' findings, new mail and GitHub activity, and finished tasks. All off by default.
- New bot pages for experience, claims and goals: see what it went through, the evidence level of its claims and open disputes, set its goals and approve wider scope; you can confirm or send back group-goal stages.
- Fixes: markdown is cleaned after workspace image rewrites in chats, and SSH history survives editing a connection.
- Works with Core 0.5.37 or later.

## 0.3.58 — 2026-12-18

- 电脑操控：直接桌面面板支持语音，按住说话，松开就执行；也可以开启一直听，只执行对它说的话。配合 Core 0.5.36 及以上。
- 搜索：全局搜索和对话内搜索用同一套问题筛选，从搜索结果可以直接跳到对话里的那一处。
- 项目：保存的项目不存在了，对话分组会自动恢复；项目名很长也不会卡住同步，中断的同步会自动续上。
- 对话：打开历史时不再重复拉取，分页恢复时保留没发出去的输入，跳转位置不会被自动滚到底打断。

- Computer use: the direct desktop panel takes voice: hold to talk and it runs when you let go, or turn on always-listening and it acts only on what is said to it. Works with Core 0.5.36 or later.
- Search: global and in-chat search share the same question filters, and a result jumps straight to that spot in the conversation.
- Projects: chats regroup when a saved project is gone, very long project names no longer block sync, and an interrupted sync resumes.
- Chats: opening history no longer polls it twice, paged recovery keeps unsent input, and jumping to a message is not overridden by scrolling to the bottom.

## 0.3.57 — 2026-12-17

- Bot：一回合没做成时，会用一句话说明原因并提供「重试」按钮，不再只留下一段报错。
- Bot：发给 Bot 的密码、密钥或证件号会存成这台电脑上的密码卡，Bot 只看到占位符；点卡片可以在本机查看或删除。需配合下一版 Core。
- 电脑操控：可以把一整件桌面操作直接交给 OmicOS，在后台完成并显示进度；敏感操作前会先请你确认。需配合下一版 Core。

- Bots: when a turn fails, the chat says why in one sentence and offers Retry instead of leaving a raw error.
- Bots: a password, key or ID number you send a bot is kept as a password card on this computer and the bot sees only a placeholder; open the card to view or delete it here. Needs the next Core release.
- Computer use: hand a whole desktop task to OmicOS and it works in the background with live progress, asking you before anything sensitive. Needs the next Core release.

## 0.3.56 — 2026-12-16

- Bot：Bot 把活交给其他 Bot 后，对话底部会显示「已交给谁处理 · 已等几分钟」，不用再猜它是不是还在办。需配合下一版 Core。
- 项目：浏览器存储空间满时，对话所属的项目分组也会保留，不再丢失。

- Bots: after a bot hands work to another bot, the chat shows who has it and how long it has been waiting, so you no longer have to guess whether it is still in progress. Needs the next Core release.
- Projects: conversations keep their project groups even when browser storage is full.

## 0.3.55 — 2026-12-16

- 模型：选择器的「最近使用」会从你最近的对话里补充模型，升级后第一次打开也不再是空的。
- SSH：连接状态偶尔查询失败时，远程工作区的文件列表保持显示；连续失败才提示重新连接，恢复后自动重新加载。

- Models: the picker's recently used list is filled from your recent conversations, so it is no longer empty the first time you open it.
- SSH: a single failed connection status check no longer clears the remote workspace file list; you are asked to reconnect only after repeated failures, and the list reloads once the connection is back.

## 0.3.54 — 2026-12-15

- 模型：模型选择器改为搜索优先的单列面板，可跨供应商搜索模型名，按国产、国际、免费等筛选，并在顶部列出最近使用；供应商显示真实图标。
- 云算力：专属云环境准备失败时会如实显示为环境准备失败，不再误报为调度已暂停。
- 上下文用量：圆环和明细按当前对话实际使用的角色统计，不再混入其他角色的开销。
- SSH：更新或重连时会核对仍是原来的工作区 Core；把对话移入项目要等远端确认后才更新侧栏，失败时保留原分组并提示重试。完整保护需配合下一版 Core。

- Models: the model picker is now a single search-first list that searches model names across providers, filters by domestic, international, free and more, and shows recently used models at the top; providers show their real logos.
- Cloud compute: when a private cloud environment fails to prepare, it now says so instead of reporting that dispatch is paused.
- Context usage: the ring and its breakdown count only the role the conversation is actually using, without costs from other roles.
- SSH: updates and reconnects check that you are still on the same workspace Core; moving a conversation into a project updates the sidebar only after the remote confirms, and keeps the old group with a retry prompt if it fails. Full protection needs the next Core release.

## 0.3.53 — 2026-12-11

- SSH：远程 Core 更新后会自动重新连接到你选中的那一个；如果重启后无法确认它已就绪，会请你重新选择，而不是连到别的 Core 上。需配合 Core 0.5.33 及以上。

- SSH: after a remote Core update the app reconnects to the Core you selected; if its restart cannot be confirmed, you are asked to choose again instead of being attached to another Core. Needs Core 0.5.33 or later.

## 0.3.52 — 2026-12-08

- 受邀云算力内测用户可查看已经到账的体验额度，并从通知直接进入云算力页面。通知仅对获赠账号显示，关闭后不重复打扰。
- 通知说明算力钱包的使用范围，以及额度用完后不会自动充值或从支付账户扣款。

- Invited cloud-compute beta users can see their credited trial allowance and open cloud compute directly from the notice. Only credited accounts see it, and dismissing it prevents repeated prompts.
- The notice explains what the compute wallet covers and that running out of credits does not trigger an automatic top-up or payment-account charge.

## 0.3.51 — 2026-12-07

- 模型：自定义供应商的模型会自动识别思考档位等能力（需配合 Core 0.5.31 及以上），不再误显示"当前模型不支持"；只有保存过审阅思考档位的对话才会带上该设置。
- 输入：长按听写在窗口失焦、切换对话或松手后被正确取消，不会把结果写进草稿；窗口较矮时，工作区文件操作按钮保持可见。

- Models: custom provider models now pick up reasoning levels and other capabilities automatically (with Core 0.5.31 or later) instead of showing "not supported"; the review reasoning setting is only sent for conversations that saved one.
- Input: a press-and-hold dictation is cancelled when the window loses focus, the chat changes or the press ends, so nothing lands in the draft; workspace file actions stay visible in short windows.

## 0.3.50 — 2026-12-06

- 模型：新增统一的编排模型选择器，在一处选好同一轮里协作的模型；断线重连或重新打开后，上次选的输出速度会被保留。
- 对话：每个对话各自记住主导代理，副对话沿用来源对话的主导代理；工具消息和排队中的输入留在它们所属的对话里，切换对话后不会把旧的排队内容发出去。
- SSH：重新创建的 SSH 连接会恢复原来的绑定，服务变更后历史记录仍可访问。

- Models: one orchestration model picker for the models that work together in a turn; your output speed setting is kept across reconnects and restarts.
- Chats: each conversation keeps its own lead agent, and side chats use the lead of the conversation they came from; tool messages and queued input stay with their own conversation, and stale queued input is not sent after you switch chats.
- SSH: recreated SSH connections get their bindings back, and history stays reachable after the service changes.

## 0.3.49 — 2026-12-04

- 模型：可以为单次对话单独选生图模型，不用切换聊天模型；自定义供应商的模型选择和参数设置统一到一处，"测试"会说明这次测了什么、工具调用是否可用；GLM 模型显示正确的名称，Hy3 的思考档位设置会被保留。
- 对话：重连时正在生成的回复留在原处；切换对话时，侧栏里仍在运行的对话和副对话会继续运行；已完成的专家步骤会折叠成一组；失败的本地对话可以从保存的历史续接；没有变化的历史不再重复加载，很长的历史在恢复时也能分页。
- 其他：文件右键菜单可以复制图片；对话样式不再影响工作区的其他部分；修复用户消息操作按钮的对齐。

- Models: pick an image model for a conversation without switching the chat model; custom provider model selection and parameters live in one place, and "Test" explains what it checked and whether tool calls work; GLM models show their proper names, and Hy3 reasoning settings are kept.
- Chats: a reply being generated stays in place when the connection comes back; running chats and side chats keep going when you switch conversations; completed expert steps are grouped; a failed local turn can resume from saved history; unchanged history is not reloaded, and very long histories stay pageable during recovery.
- Other: copy images from the file context menu; chat styles no longer leak into the rest of the workspace; user message actions are aligned again.

## 0.3.48 — 2026-11-28

- SSH：远程 Bot 的历史和对话副本会从它们所在的那台服务打开；确认过的对话操作留在对应的 SSH 服务上；账号重新验证期间，你选中的远程历史会保持不变。
- 计划的审批按钮会一直可见，不再被挤出视野。
- 保存数据根目录后会给出明确的反馈；已授权的共享目录可以正常浏览。

- SSH: a remote bot's history and conversation copies open from the service they live on; confirmed conversation actions stay on that SSH service; the remote history you selected stays put while your account is re-verified.
- Plan approval controls stay visible instead of scrolling out of view.
- Saving the data root now gives clear feedback, and authorized shared folders can be browsed normally.

## 0.3.47 — 2026-11-25

- 登录在运行环境较晚就绪时也能正常完成，不再卡在加载状态。
- 委派给你的审批会直接显示在侧栏里，结果标签也写得更清楚。
- SSH 远程对话的历史、标题与删除在重连或切换来源后保持稳定，不再串号或把已删除的对话恢复出来。

- Sign-in now completes even when the runtime finishes preparing late, instead of sticking on a loading state.
- Approvals delegated to you now show up in the sidebar, with clearer result labels.
- SSH chat history, titles and deletions stay correct across reconnects and source switches, so conversations no longer mix owners or come back after being deleted.

## 0.3.46 — 2026-11-23

- Bot 详情打开时，任务记录会自动刷新；只从模型目录发现模型时也会读回已保存的设置；多个自定义模型共用一次 Core 能力检查时不再卡住。

- A bot's task records refresh while its details are open; saved settings load after catalog-only model discovery; custom models sharing one Core capability check no longer hang.

## 0.3.45 — 2026-11-21

- SSH：重连、账号重新验证或账号服务暂时不可用之后，原来打开的远程对话和历史记录会自动恢复；历史只通过核验过的同一台服务读取。
- 模型列表按当前运行的 Core 加载，切换运行环境后会刷新；打开列表时自动定位到已选模型；已下线的模型显示迁移说明；模型设置里加了 OpenAI 账单链接。
- 套餐续期遇到网络问题时会给出可操作的提示；删除远程对话时工作区仍可使用；Bot 的上下文用量按它自己的模型计算。

- SSH: after a reconnect, an account re-check or a brief account outage, the remote chat you had open and its history come back on their own; history is read only through a verified connection to the same service.
- Model lists load for the Core that runs the chat and refresh when you switch runtime; opening the list scrolls to the selected model; retired models show where they moved; model settings link to OpenAI billing.
- Plan renewal network warnings now say what to do; the workspace stays usable while a remote chat is deleted; a bot's context usage follows its own model.

## 0.3.44 — 2026-11-19

- 技能页会列出当前工作区里你自己写的技能，可以重新扫描，并说明哪些技能没能加载、为什么。Plus 及以上套餐可用，需配合新版 Core。
- Antigravity 账户默认使用 Gemini 模型。

- The Skills page lists the skills you wrote in the current workspace, can rescan them, and explains which ones failed to load and why. Available on Plus and above; needs the new Core.
- Antigravity accounts default to a Gemini model.

## 0.3.43 — 2026-11-18

- SSH：远端主机密钥变更后，连接页会显示新的指纹；填入管理员核验过的指纹即可继续连接，原来的目录和设置都保留。需配合新版 Core。
- 小米 MiMo Token Plan 显示计费周期和套餐状态（需配合新版 Core）；套餐额度暂时查不到时会说明原因。

- SSH: when a remote host key changes, the connections page shows the new fingerprint; enter the fingerprint your administrator verified to continue, keeping your directory and settings. Needs the new Core.
- Xiaomi MiMo Token Plan shows its billing cycle and plan status (needs the new Core); when a plan quota is temporarily unavailable, the reason is shown.

## 0.3.42 — 2026-11-16

- 对话里新增紧凑的跳转按钮，短距离跳转带动画；重新打开对话时阅读位置恢复得更准。
- 对话里引用的工作区图片在重绘、重连和目录出错时都能保持显示；几个对话同时加载图片不再互相串。
- SSH：重连后保留选中的服务，旧对话能找回原来的远程连接；切换连接失败会提示，隔离实例的历史记录说明更清楚。
- 重连后保留来源筛选；修改自定义模型后上下文用量会重新计算。

- Chats have compact navigation buttons, with short jumps animated; your reading position comes back more accurately when you reopen a chat.
- Workspace images in a chat stay visible through redraws, reconnects and directory errors, and images loading in several chats at once no longer mix up.
- SSH: the selected service survives reconnects and older chats find their remote connection again; failed connection switches are shown, and isolated instance history is explained more clearly.
- Source filters survive reconnects, and context usage is recalculated after you edit a custom model.

## 0.3.41 — 2026-11-15

- Bot：连上服务器后，可以在 Bot 页顶部切换到服务器，把 Bot 放在服务器上，这台电脑关了它们照样运行；服务器上 Bot 的详情里会显示它能不能常开（已登录、同一账号、自己能调模型、手机能找到）。此项需配合新版 Core。
- Bot 详情里的「唤醒」「方向」和「运行代码」设置之前可能不显示，现在恢复了。
- SSH：账号同步失败时，服务器上已缓存的对话历史不再丢失；连接卡片在窄窗口里排版更合理。

- Bots: once a server is connected, the top of the Bot view can switch to it and keep bots there, where they keep running when this computer is off; a bot on a server shows whether it can stay up (signed in, same account, its own models, reachable from the phone). Requires the matching Core update.
- The Wake-ups, Directions and running-code settings in Bot details could be missing; they show again.
- SSH: cached conversation history on a server is kept when account sync fails; connection cards fit narrow windows better.

## 0.3.40 — 2026-11-13

- SSH：可浏览的连接会记住你选的目录，确认目录后自动连回之前为该目录准备的 Core；切换目录后对话的工作区也会恢复。
- 退出登录时不再丢掉之后新开的会话；合并显示的错误卡片也能点重试；回答还在生成时就能打开文件预览。

- SSH: browsable connections remember the directory you chose, and confirming it reconnects the Core prepared for that directory; a chat's workspace comes back after the directory changes.
- Signing out no longer drops sessions opened after it; grouped error cards have a retry button; file previews open while an answer is still streaming.

## 0.3.39 — 2026-11-12

- 自定义中转服务可以自动发现可用的模型和余额，并显示每个模型来自哪里；刷新后已选的模型会保留。余额自动发现需配合新版 Core。
- 模型列表按正在运行的 Core 显示：当前 Core 用不了的模型会标出原因，例如阿里云 Token Plan 的 Qwen 模型需配合新版 Core；免费额度和 Console 可用的模型按最新规则显示。
- 已下线的模型仍保留在原来的对话和 Bot 设置里并标注出来；模型的上下文长度会注明来源；官方模型名称更简短。
- 输出速度在等待首个字时显示更清楚；旧版本的启动链接仍能连上 Core；Markdown 里的文件链接能正确打开，未绑定项目的对话保留文件路径；退出确认始终显示在最上层。

- Custom relay services can discover their available models and balances on their own, showing where each model came from; your selections stay after a refresh. Automatic balance discovery needs the new Core.
- Model lists follow the Core that runs them: models the current Core cannot use say why, for example the Qwen models on Alibaba Token Plan need the new Core; free-quota and Console-eligible models follow the current rules.
- Retired models stay in the chats and bot settings that use them and are marked; each model's context length notes where it came from; official model names are shorter.
- Output speed is clearer while waiting for the first token; older launch links still connect to the Core; file links in Markdown open correctly, and chats not bound to a project keep their file paths; the quit confirmation always stays on top.

## 0.3.38 — 2026-11-11

- Bot 详情新增「唤醒」：Bot 可以按计划（每隔几分钟或每天定时）、在监视的文件夹出现新文件时、或空闲一段时间后自己开始一轮；对话里以一行事件显示，只回复 [PASS] 的回合不再显示。需配合新版 Core。
- Bot 可以订阅论文关键词，每天有新论文时醒来，列出标题、期刊、日期和 DOI。需配合新版 Core。
- Bot 详情新增「研究方向」：按研究记忆树列出每个 Bot 负责的方向和没做完的工作；重启后会显示它从哪里接着做。需配合新版 Core。
- 对话里显示实时输出速度；可以为中转服务设置余额查询（需配合新版 Core）；过期的 API 密钥会标出来。
- 云登录过期时保留已有的付费权益并提示重新登录，重新登录后旧提示自动关闭。
- SSH：刷新页面后恢复已有会话，恢复期间暂停密钥操作；常驻或远程 Core 保持原来的账号，较旧的 Core 要先升级才能同步账号。
- 恢复历史记录时保留阅读位置；刷新后保留对方的回复；对话的工作区不可用、模型校验不完整时会说明原因；退出确认显示在其他弹窗之上；MCP 下载窗口显示 Node.js 24。

- A bot's details have Wake-ups: a bot can start a turn on its own on a schedule (every few minutes or at a time each day), when a new file appears in a watched folder, or after it has been idle; each wake shows as one line in the chat, and turns that only answer [PASS] are hidden. Needs the new Core.
- A bot can follow keywords for new papers: it wakes when new papers arrive and lists their titles, journals, dates and DOIs. Needs the new Core.
- A bot's details have Directions: the directions each bot owns in your research memory and the work still open; after a restart it shows where it picks up. Needs the new Core.
- Chats show the live output speed; relay services can have a balance query (needs the new Core); expired API keys are marked.
- When the cloud login expires, paid access is kept and you are asked to sign in again; the old prompt closes once you do.
- SSH: existing sessions come back after a page refresh, and key actions pause while they recover; a persistent or remote Core keeps its account, and an older Core must be upgraded before it can sync an account.
- History recovery keeps your reading position; peer replies survive a refresh; an unavailable conversation workspace or an incomplete model check now says why; the quit confirmation stays above other dialogs; the MCP download dialog shows Node.js 24.

## 0.3.37 — 2026-11-08

- Bot 详情新增「运行代码」：Bot 运行代码前可以每次都问、每个对话问一次，或者不问；新建的 Bot 默认每个对话问一次。需配合新版 Core。
- 模型用量里可以看到 Coding Plan 的额度和账号余额。需配合新版 Core。
- Notebook 的代码格可以选 Python 或 R；刷新已保存的 Notebook 不再误报冲突；文档保存失败会提示，关闭未保存的文档前会先确认。
- 中断的回合继续时不会重复已经做过的步骤；订阅恢复后不再残留旧的异常提示。
- 新对话的设置项高度对齐；macOS 上触控板不再误缩放页面；翻译语言改用主题菜单；arXiv 插件改用 Python 3.11。

- A bot's details have Running code: it can ask before every run, once per chat, or never; new bots ask once per chat. Needs the new Core.
- Model usage shows Coding Plan quotas and account balances. Needs the new Core.
- Notebook cells can be Python or R; refreshing a saved notebook no longer reports a false conflict; failed document saves are shown, and closing an unsaved document asks first.
- An interrupted turn resumes without redoing finished steps; old subscription warnings clear once it recovers.
- New-chat settings line up; the macOS trackpad no longer zooms the page by accident; translation languages use the themed menu; the arXiv plugin uses Python 3.11.

## 0.3.36 — 2026-11-07

- 设置里新增「连接器」：在这台电脑上连接一次 GitHub、邮箱或远程 MCP，再在 Bot 详情里为它打开要用的那几个；密码和令牌加密存在本机，Bot 发邮件前都要你批准。此项需配合新版 Core。
- Bot 可以交给本机的编程 Agent 来运行，比如 Claude Code、Codex CLI、Gemini CLI、OpenCode：在 Bot 设置的「模型」里选择，用它们各自的登录和套餐；设置里的「本地 Agent」会列出这台电脑上能用的。此项需配合新版 Core。
- Bot 详情新增「用量」：看它今天、近 7 天、近 30 天调用了多少次模型、用了多少 token，按模型拆开，也能和其他 Bot 比一比。此项需配合新版 Core。
- 群聊可以设目标：管理员和你商量好目标与完成标准，拆成几个阶段交给成员，每个阶段验收通过才进入下一个；群顶部显示进行到哪一步，可以开始、暂停、继续或停止。此项需配合新版 Core。
- 「消息渠道」里可以为单个聊天打开「允许在这里回复批准」：要批准的操作会以带编号的卡片发到聊天里，回复「批准 N」即可。只建议在只有你自己的私聊里打开。此项需配合新版 Core。
- Bot 功能里的中文名称和提示换成了更常用的说法；Bot 回答里用本地路径引用的图片现在能正常显示。
- 内核忙的时候，变量面板会保留已有的变量，等内核空下来再刷新，不再卡住。

- Settings has Connectors: connect GitHub, a mailbox or a remote MCP server once on this computer, then turn on the ones each bot may use in its details. Passwords and tokens stay on this computer, encrypted, and a bot asks for your approval before sending mail. Requires the matching Core update.
- A bot can run on a coding agent on this computer, such as Claude Code, Codex CLI, Gemini CLI or OpenCode: pick it under the bot's Model, and it uses that agent's own sign-in and plan. Settings → Local agents lists the ones this computer has. Requires the matching Core update.
- A bot's details have a Usage tab: its model calls and tokens today, over 7 and 30 days, by model, next to the other bots. Requires the matching Core update.
- Group chats can have a goal: the admin agrees it with you, splits it into stages for the members, and checks each stage before the next one starts. The top of the group shows where it stands, with start, pause, resume and stop. Requires the matching Core update.
- In the IM tab you can let one chat answer approvals: each approval arrives there as a numbered card, and replying "approve N" decides it. Turn it on only for a chat that is yours alone. Requires the matching Core update.
- Clearer Chinese wording across the bot feature; pictures a bot links by a local path now show in its answers.
- While the kernel is busy, the variables panel keeps what it has and refreshes once the kernel is free, instead of waiting.

## 0.3.35 — 2026-11-06

- Bot 之间的私聊里，成员等你批准时卡片直接出现在对话底部，正在干活的 Bot 也会显示「正在分析」；之前这里看不到批准卡，Bot 看起来像没回复。
- 总管和群管理员的详情里可以设置它派活的 Bot 要批准的操作：由它判断、自动批准或都问我，和它自己的权限无关。此项需配合新版 Core。

- In chats between two bots, a bot waiting for your approval now shows its card at the bottom of the chat, and a bot at work shows that it is working; before, the card was missing and the bot looked silent.
- The main bot and group admins get a setting for approval requests from the bots they direct — they judge, approve automatically, or ask you — independent of their own permission. Requires the matching Core update.

## 0.3.34 — 2026-11-06

- Bot：顶部右侧的侧栏按钮在 Bot 页里打开 Bot 或群的详情；Bot 的工作方向以小字显示在名字旁边。
- Bot 可以用希腊、北欧神话里的神作头像和名字；群里成员要批准的操作可以先交给群管理员判断，拿不准再问你。此项需配合新版 Core。
- 模型菜单里的名称更简洁；模型设置的搜索框始终可用，下拉框改为主题弹层。
- Antigravity 账户可以按当前位置列出可用模型和共享额度（需配合新版 Core）；打开较早阅读位置的对话时，恢复不再中断。

- Bots: the right-panel button at the top opens the bot's or group's details in the Bot view, and each bot's work direction shows in small text beside its name.
- Bots can take a Greek or Norse god's portrait and name, and a group admin can review members' approval requests first, asking you only when unsure. Requires the matching Core update.
- Cleaner model names in pickers; model settings keep their search box and use themed dropdowns.
- Antigravity accounts list their available models and shared quotas for the current location (with the matching Core); reopening a conversation at an earlier reading position no longer stalls.

## 0.3.33 — 2026-11-06

- 新增 Bot（Beta）：左侧栏多了 Bot 入口，可以创建长期在线的 Bot，和它们私聊、拉群，Bot 有自己的记忆，也能接入 IM 聊天。此项需配合新版 Core。
- 已购课程可以按章节学习，章节资源随学随取。此项需配合新版 Core。
- 定时消息里的文件路径保持原样；切换对话时输入框不再消失；图库导入的新图片排在最前。
- Core 重新连接期间对话历史可以恢复；商店页面保持布局和发票状态。

- New Bot (Beta): a Bot entry in the left rail for long-lived bots you can chat with one-on-one or in groups, each with its own memory, and connect to IM chats. Requires the matching Core update.
- Purchased courses can be studied chapter by chapter, with each chapter's resources fetched as you go. Requires the matching Core update.
- File paths in scheduled messages are kept as written; the composer stays visible when switching conversations; newly imported gallery images appear first.
- Conversation history recovers while Core reconnects; the store page keeps its layout and invoice state.

## 0.3.32 — 2026-11-03

- 选择工作区时可以浏览并选择 Windows 局域网（SMB）共享文件夹。此项需配合新版 Core。
- 从建议任务开出的子对话会记住是否已开始，刷新后仍可继续，不会重复发送第一条任务。此项需配合新版 Core。
- 在项目中新建话题时保留所选项目，对话列表里的项目归属不再跳动。
- H&E 查看器安装依赖后会检查环境是否兼容，并提示重启内核后再使用。

- The workspace picker can browse and select Windows network (SMB) shared folders. Requires the matching Core update.
- A child conversation opened from a suggested task remembers whether it has started, so it can resume after a refresh without sending the first task twice. Requires the matching Core update.
- Starting a topic inside a project keeps that project, and project membership in the conversation list stays stable.
- After installing dependencies, the H&E viewer checks environment compatibility and asks you to restart the kernel before use.

## 0.3.31 — 2026-11-02

- 云算力请求遇到临时错误时显示真实状态和重试提示，不再误报充值不可用。
- 专家完成路由任务后，流式草稿直接更新为最终答复，避免重复显示；保留独有过程、限制说明和文件入口。此项需配合新版 Core。

- Temporary cloud compute failures show their status and retry guidance instead of an unrelated top-up error.
- When a routed specialist finishes, its streamed draft becomes the final reply without a duplicate; distinct progress, caveats and file links are kept. Requires the matching Core update.

## 0.3.30 — 2026-11-02

- SSH 重连后自动跟随新的连接地址，历史恢复期间保持对话可恢复。
- 修复历史翻页与来源识别，已接受的定时消息卡片自动隐藏。
- 上下文卡片适配当前主题和语言，工作区路径自动换行并过滤失效入口。

- SSH reconnections follow the updated connection address, keeping conversations recoverable while history loads.
- Improved history paging and conversation source identity; accepted scheduled-message cards are hidden automatically.
- Context cards follow your theme and language; workspace paths wrap and stale shortcuts are filtered out.

## 0.3.29 — 2026-10-30

- 云任务存储失败或结果收集超时时，只说明实际失败原因；下载入口以已保存的产物清单为准，不再暗示尚未取回的文件可以下载。

- Cloud storage and result-collection errors describe the failure without implying that missing files are downloadable. Download actions depend on the saved artifact list.

## 0.3.28 — 2026-10-30

- 新建云任务时，参考库按实际物种和分析工具显示名称，未知类型保留原始标识。
- 任务未扣计算点数时，不再据此判断代码没有运行；云存储权限失败和代码结束后的结果收集超时也有独立提示。

- New cloud tasks show reference names for the actual species and analysis tool, preserving unknown identifiers.
- A zero compute charge no longer implies code did not run. Storage authorization failures and result-collection timeouts after code completes also have distinct messages.

## 0.3.27 — 2026-10-30

- 本机内核连接超时时显示重试入口，保留登录和对话；首次准备环境时继续显示实际进度。
- 修复长对话历史翻页、工具结果衔接和滚动位置恢复。

- A timed-out local runtime connection offers a retry while keeping your sign-in and conversations; first-run setup continues to show its progress.
- Improved long-conversation history paging, tool-result continuity and scroll-position restoration.

## 0.3.26 — 2026-10-30

- 新增「设置 → 云空间」：上传的数据会自动只读挂载到云端任务；可按文件夹浏览和批量管理，用点数兑换额外空间，并把临时任务结果保存下来。
- 确认云端任务前可选择共享的 Python / R 环境；任务卡片默认收起，关键操作始终可见。
- 参考数据方案显示实际物种与工具；长输入自动收起，窄窗口下输入栏更紧凑。
- 网络短暂中断后对话历史会自动恢复；粘贴带引号的 FCS 路径也能正常读取。

- New Settings → Cloud space: uploads are mounted read-only in cloud tasks; browse by folder, manage files in bulk, redeem credits for more storage and keep temporary task results.
- Choose a shared Python or R environment before approving a cloud task; task cards start collapsed with key actions always visible.
- Reference-data proposals show the actual species and tool; long inputs are compacted and composer controls fit narrow windows.
- Conversation history recovers after brief network drops, and pasted FCS paths wrapped in quotes are read correctly.

## 0.3.25 — 2026-10-28

- 调整对话字体、字号与间距，后续建议默认收起。
- 修复 Mermaid 图表自动绘制，加载失败时保留源码并显示重试提示。
- 窄窗口展开侧栏时，对话与输入框保持可见。

- Refined chat typography and spacing, with follow-up suggestions collapsed by default.
- Mermaid diagrams draw automatically; failed loads retain the source and show retry guidance.
- Chat and the composer remain visible when the sidebar opens in a narrow window.

## 0.3.24 — 2026-10-28

- 修复靶点图谱标签页的空白栏，拖到右侧后工具栏可随宽度换行。
- 靶点档案新增公开来源的功能描述、通路与定位信息，并保留引用。

- Target Atlas tabs fill their pane, with controls wrapping when moved to a narrow split.
- Target profiles include public-source function descriptions, pathways and localization with references.

## 0.3.23 — 2026-10-28

- 云算力钱包和任务列表改为可展开的摘要，已结束任务、价目和明细默认收起。
- 忙闲时价格显示更完整的适用时段说明。
- 重新加载对话后，旧格式工具参数和已识别的空参数调用不再丢失。

- Cloud compute wallets and tasks use expandable summaries, with completed tasks, prices and details folded away.
- Peak and off-peak prices show clearer schedule information.
- Reloaded conversations preserve legacy tool arguments and identified calls with empty arguments.

## 0.3.22 — 2026-10-27

- OmicOS 云端模型合并为一张卡片，显示免费或点数计费与价格，需要分析内核 0.5.6。
- 云算力显示排队位置、截止时间和 GPU 主机准备进度。
- 改善长对话历史恢复、定时消息卡片与工作区快捷入口，收起历史请求错误。

- OmicOS cloud models share one card with free or credit billing and prices. Requires Core 0.5.6.
- Cloud compute shows queue position, deadlines and GPU host preparation.
- Improved long-history recovery, scheduled message cards and workspace shortcuts, with past request errors collapsed.

## 0.3.21 — 2026-10-26

- 对话支持定时发送，发送前可预览并管理待发送消息，需要分析内核 0.5.5。
- 超大对话支持继续加载历史和分页读取原文；专家回复收起重复正文，保留独有结果。
- 模型设置使用当前执行端的可用模型，侧边栏隐藏不活跃的项目。

- Schedule chat messages with previews and pending-send management. Requires Core 0.5.5.
- Large conversations keep loading history with paged access to original records. Expert replies collapse duplicate text while keeping unique results.
- Model settings use the active runtime’s available models, and inactive projects stay out of the sidebar.

## 0.3.20 — 2026-10-25

- 靶点档案可查看各证据通道的研究明细，Plus 及以上可继续展开完整列表。
- 靶点表新增文献关注、组织和靶点属性分组，开发等级等字段显示易读名称。
- 桌面伴侣支持独立窗口和统一对话入口，需要桌面客户端 0.1.26。
- 移动文件夹时检查同名冲突，旧版分析内核会提示升级。

- Target profiles show the studies behind each evidence channel, with full lists available on Plus and above.
- Target tables group literature attention, tissue and target properties, with readable development-stage labels.
- Desktop companions support separate windows and a shared chat entry on desktop app 0.1.26.
- Folder moves check for name conflicts and ask users of older analysis kernels to upgrade.

## 0.3.19 — 2026-10-24

- 靶点图谱总分把缺失的疾病证据记为 0，只靠单一证据的靶点不再排在前面；可成药性、安全性这类靶点属性缺失时仍不计入。
- 疾病下拉框按领域分组：神经与精神、肿瘤、自身免疫与炎症、代谢与内分泌、肾脏、心血管、呼吸与纤维化、眼科。

- Target Atlas totals now count missing disease evidence as zero, so targets backed by a single piece of evidence no longer top the list; missing target properties such as tractability and safety are still left out.
- The disease picker is grouped by area: neurology and psychiatry, oncology, autoimmune and inflammatory, metabolic and endocrine, renal, cardiovascular, respiratory and fibrotic, and ophthalmology.

## 0.3.18 — 2026-10-24

- 靶点图谱新增 28 个疾病，覆盖神经与精神、肿瘤、自身免疫、代谢与肾脏、心血管等，可在疾病下拉框中切换。
- 桌面宠物新增专属对话，聊到需要分析时可以转到分析工作台继续。
- 高缩放下模型选择器保持可见；更新公告会先于新手引导出现。

- Target Atlas now offers 28 diseases across neurology and psychiatry, oncology, autoimmune, metabolic and kidney, and cardiovascular disease, selectable from the disease picker.
- Desktop pets get their own conversation, which you can carry over to the analysis workspace when it turns into analysis.
- Model pickers stay visible at high zoom, and update announcements now appear before onboarding.

## 0.3.17 — 2026-10-23

- 新增八款 Mirage 主题与半透明 Mist 外观，Notebook 编辑器配色随主题切换。
- 工具页增加搜索、最近使用与详情；靶点图谱支持工作区数据包、机会图、靶点视图和私有分析列。
- 改善高缩放下的输入框显示、对话导航、文件移动和传输操作。
- 桌面宠物支持按需下载运行资源，需要桌面客户端 0.1.25。

- Eight new Mirage themes and translucent Mist styling, with matching notebook editor palettes.
- Tools add search, recents and details. Target Atlas supports workspace packages, opportunity maps, target views and private analysis columns.
- Improved composer visibility at high zoom, chat navigation, file moves and transfers.
- Desktop pets download their runtime on demand. Requires desktop app 0.1.25.

## 0.3.16 — 2026-10-23

- 已获准使用云算力的账号可在对话中确认云端内核方案，查看状态、预算和费用明细。
- 新增分析流程：在对话中确认输入和参数后启动，在流程运行页查看环境检查、步骤和运行记录。需要分析内核 0.5.3。

- Accounts approved for cloud compute can confirm cloud kernel proposals in chat and follow their status, budget and usage receipts.
- New analysis pipelines: confirm inputs and parameters in chat, then follow environment checks, steps and run records. Requires Core 0.5.3.

## 0.3.15 — 2026-10-22

- 泛AI4S 新增 17 位学科专家：气象、气候、海洋、地震、地球物理、地质、水文、粒子物理、等离子体、理论物理、电磁、控制、航空航天、有限元、电力、机器人和信号处理。
- 泛AI4S 补充了近百个技能，覆盖地震与地球物理反演、地质建模与测井、地下水、气象数据与雷达卫星、电磁与流体仿真、有限元求解器、物理信息神经网络与方程发现、Lean 形式化证明等。
- 这些学科专家都有了自己的图标。

- General AI4S adds 17 discipline experts: meteorology, climate, oceanography, seismology, geophysics, geology, hydrology, particle physics, plasma physics, theoretical physics, electromagnetics, control, aerospace, finite elements, power systems, robotics and signal processing.
- General AI4S gains nearly a hundred skills, covering seismology and geophysical inversion, geological modelling and well logs, groundwater, weather data with radar and satellites, electromagnetic and fluid simulation, finite-element solvers, physics-informed neural networks and equation discovery, and Lean formal proofs.
- Each of these discipline experts now has its own icon.

## 0.3.14 — 2026-10-22

- 新增「泛AI4S」领域：在领域切换器里选择，收录量子计算、天文、地球科学、计算化学、数学建模、科学机器学习等方向的智能体和技能。
- 10 月 31 日（北京时间）前，所有账号的泛AI4S 都可免费使用 Pro。
- 新增「教程」页：在左侧「…」菜单里打开，分「文本教程」和「视频教程」两栏。文本教程直接在 OmicOS 里阅读使用文档，界面语言是中文时显示中文文档；视频教程汇集了 OmicOS 的介绍视频，点击后在浏览器里观看。
- 在桌面端阅读文本教程时，文档里指向其他网站的链接会在系统浏览器中打开。
- 修复：输入框靠近窗口顶部或窗口较小时，「+」菜单会根据上下空间选择展开方向，不再被裁掉一部分；放不下时可以滚动。

- New General AI4S domain in the domain switcher, with agents and skills for quantum computing, astronomy, earth science, computational chemistry, mathematical modelling, scientific machine learning and more.
- Until October 31 (Beijing time), every account can use General AI4S Pro for free.
- New Tutorials page, opened from the "…" menu in the left rail, with two tabs. Text tutorials show the user guide right inside OmicOS, in Chinese when the interface is in Chinese. Video tutorials collect OmicOS introduction videos, which open in your browser.
- In the desktop app, links in the text tutorials that point to other sites now open in your system browser.
- Fixed: when the message box is near the top of the window or the window is small, the "+" menu now opens in whichever direction has room instead of being cut off, and scrolls when it still does not fit.

## 0.3.13 — 2026-10-21

- 在项目里新建对话时，首页的「为你推荐」和「编辑精选」只围绕这个项目的研究方向，标题也会写明项目名；还没有研究方向的新项目会先显示全部项目的推荐，并说明原因。
- 不在任何项目里新建对话时，推荐会在各个项目之间轮流挑选，每张卡片标明它来自哪个项目，不再被某一个项目占满。
- 编辑精选每个项目每天各有一批，当天已经生成过的项目不会重新生成，也不会再扣次数；每日次数仍按账号合计。
- 修复：设置里的 API Key 还在读取时输入新 Key，不会再被晚到的旧值覆盖；读取未完成时点「保存全部」不会把其他 Key 清空。
- 修复：更换 Key 后如果保存失败，会直接提示错误，不再继续用旧 Key 去获取模型列表。
- 修复：刷新免费模型时，个别模型暂时限流不会再把它从可用列表里移除。

- When you start a chat inside a Project, the homepage "For you" and "Editorial picks" panels stay on that Project's research, and the heading names the Project. A new Project with no research direction yet shows recommendations across all Projects and says why.
- Outside any Project, recommendations rotate across your Projects, and each card says which Project it is for, so one busy Project no longer fills the page.
- Editorial picks keep one batch per Project per day. A Project that already has today's batch is not regenerated and uses no extra refresh; the daily allowance is still shared across your account.
- Fixed: typing a new API key in Settings while saved keys are still loading is no longer overwritten by the late response, and "Save all" during loading no longer clears other keys.
- Fixed: if saving a changed key fails, Settings now shows the error instead of fetching models with the old key.
- Fixed: refreshing free models no longer drops a model from the available list just because it was briefly rate-limited.

## 0.3.11 — 2026-10-21

- 首页生成推荐时显示分步进度条：能看到正在进行哪一步、已用多长时间；生成失败时会标出失败的步骤和原因，编辑精选可直接重试，失败不扣次数。
- 编辑精选的刷新按钮旁新增「贴近 ↔ 新颖」滑杆：往左更贴近你的研究，往右探索更多相邻方向。调整后在下次刷新时生效，拖动本身不扣次数。
- 修复：发送新消息时，上一轮建议的任务卡片不再跳到正在生成的新回答里。

- Homepage recommendations show a step-by-step progress bar while they are generated, with the current step and elapsed time. A failed run marks the step that failed and why; editorial picks can be retried right away, and failures do not use a refresh.
- Editorial picks add a Close ↔ Explore slider beside the refresh button. Left stays closer to your research, right explores more adjacent directions. It applies on the next refresh, and moving it costs nothing.
- Fixed: suggested-task cards from an earlier turn no longer jump into a new answer while it is being written.

## 0.3.10 — 2026-10-20

- 已开通云端算力的账户可在云端任务中查看本地文件的上传进度，按需购买结果下载额度，并管理云端缓存（续期或提前删除）。
- 对话中提出的转云方案会显示为卡片，点击即可打开审查页确认；未开通的账户会看到“尚未开放”的提示。

- Accounts with cloud compute enabled can follow local file upload progress in Cloud tasks, buy more result downloads when needed, and manage cached cloud files (extend or delete early).
- Cloud placement proposals in a conversation now appear as cards that open the review page for confirmation. Accounts without access see that cloud compute is not yet available.

## 0.3.9 — 2026-10-20

- 编辑精选自动发现与你研究方向相关的新课题，可查看论文来源并新建讨论；研究历史较少时提供随机探索。
- 精选按天缓存，普通版、Plus、Pro、Lab 每日分别可生成 3、10、25、30 批；生成失败不计次数。
- 新建任务页可直接选择运行位置和工作空间。

- Editorial picks automatically suggest new topics for your research, with source papers and a new-discussion shortcut. New researchers can explore a random selection.
- Picks are cached daily. Generate 3, 10, 25 or 30 batches per day on Community, Plus, Pro or Lab; failed generations do not count.
- Choose the execution location and workspace directly from a new task.

## 0.3.8 — 2026-10-20

- 个人信息页可查看云算力余额和使用流水；充值仅向获准账号开放，云端执行暂未开放。
- 建议任务卡支持展示独立任务背景，远程工作区中的子任务继续在原工作区运行。

- View cloud compute credits and usage history in your profile. Recharge is limited to approved accounts; cloud execution is not yet open.
- Suggested task cards show standalone task context, while subtasks in remote workspaces stay in their original workspace.

## 0.3.7 — 2026-10-19

- 首页新增科研方向建议和编辑精选，可查看借鉴来源、验证思路，并一键带入对话讨论。
- 推荐按天缓存，重复打开更快；后台更新时保留已有内容，也可随时手动刷新。

- Explore research directions and editorial picks on the home page, inspect their sources and validation ideas, and bring a suggestion into a conversation.
- Daily recommendation caching makes repeat visits faster. Existing suggestions stay visible during updates, with manual refresh available.

## 0.3.6 — 2026-10-19

- 新建任务页面加入轻盈的序列字符背景动效，适配深浅色主题，并保持输入区域清晰。
- 动效仅在空白对话中显示，后台暂停，并遵循系统的减少动态效果设置。

- New tasks feature a subtle sequence-inspired animated backdrop that adapts to light and dark themes while keeping the input area clear.
- The backdrop appears only in empty conversations, pauses in the background, and respects reduced-motion preferences.

## 0.3.5 — 2026-10-19

- 执行轨迹详情按字段展示参数，正文支持标题、列表和表格，代码单独呈现。
- 支持展开详情阅读长文档，也可切换到原文查看原始参数和结果。

- Trajectory details display parameters as fields, render document headings, lists and tables, and separate code blocks.
- Expand details to read longer documents, or switch to Raw to inspect the original arguments and results.

## 0.3.4 — 2026-10-19

- 执行轨迹采用单行事件和紧凑搜索栏，按轮次标记，点击事件后再展开详情，为阅读留出更多空间。
- 加载页面改为展示 OmicOS 使用小提示，涵盖快捷键、工具调用和分屏操作。

- A cleaner trajectory view with single-line events, turn boundaries, a compact search bar, and details that open on selection.
- Loading screens now show OmicOS usage tips for keyboard shortcuts, tool calls, and split views.

## 0.3.3 — 2026-10-19

- 点击当前「对话」标签，可在对话与执行轨迹之间切换，查看消息、工具调用、参数和结果。
- 执行轨迹支持搜索、按轮次浏览和实时更新；查看时任务继续运行，需要确认时可直接返回对话处理。

- Click the active Chat tab to switch between the conversation and its trajectory, with messages, tool calls, arguments and results.
- Search and browse live events by turn while tasks keep running, with a direct return to the conversation when approval is needed.

## 0.3.2 — 2026-10-19

- 左上角品牌标识更清晰：加大图标并提高浅色、深色主题下的对比度。
- 收起的图标导航栏更窄，为内容留出更多空间；保留便于点击的按钮和原有展开宽度。

- A clearer brand mark: a larger icon with stronger contrast in light and dark themes.
- A narrower collapsed navigation rail leaves more room for content while keeping comfortable click targets and the existing expanded width.

## 0.3.1 — 2026-10-19

- 在「设置 → 外观」选择侧边栏常驻入口，偏好保存在当前设备；「更多」菜单改善了深色配色和小窗口显示。
- 智能体团队与对话协作列表使用和目录一致的专属图标。
- 多行排队消息保持单行预览，操作按钮不再被挤出窗口；已缓存模型也显示最新目录名称和停用提示。

- Choose sidebar entries in Settings → Appearance, saved on this device. The More menu is clearer in dark themes and fits smaller windows.
- Agent team and conversation collaboration lists use the same individual logos as the catalog.
- Queued multiline messages stay on one preview line so controls remain visible. Cached models show the latest catalog names and retirement notices.

## 0.3.0 — 2026-10-19

- **对话侧栏改版**——每个对话一行，状态一眼可见(运行中转圈、待你确认橙点、未读绿点)；可按项目、工作区或时间分组，顶部用「全部 / 运行中 / 未读 / 待确认」快速筛选。
- **建议任务改成一行**——点「开始」就开成子对话，默认带上本对话的数据和变量；想先改一改，点「编辑任务」在原地修改后再开。
- **智能体图标**——每个智能体都有了自己的图标，智能体列表的分类标题前也加上了图标，深浅色主题下都清晰。
- **中断恢复更可靠**——网络抖动或切换后能接着显示同一轮回答，不再重复出现工具步骤；远程会话在刷新列表时保持绑定。
- **其它**——画布按对话所在的文件夹找图，不再误报「文件缺失」；模型目录暂时取不到时会自动重试，且不改动你已选的模型。

- **A redesigned conversation sidebar** — one line per conversation with its state at a glance (a spinner while running, an orange dot when it needs you, a green dot when unread). Group by project, workspace or time, and filter with All / Running / Unread / Needs you at the top.
- **Suggested tasks are a single row** — Start opens it as a child conversation that brings this conversation's data and variables along; Edit brief lets you adjust the first message in place before starting.
- **Agent icons** — every agent now has its own icon, and the agent list's category headers carry one too, legible in both light and dark themes.
- **More reliable recovery** — after a network blip or a switch the same turn picks up without repeating tool steps, and remote conversations keep their binding while the list refreshes.
- **Also** — the canvas finds figures relative to the conversation's folder, so it no longer reports them missing; when the model catalog is briefly unavailable it retries on its own without changing the model you picked.

## 0.2.79 — 2026-10-18

- **子对话与建议任务**——模型可以把一件能单独完成的事提成「建议任务」，一键开成子对话；子对话做完会把报告写回原对话，你也可以在原对话里给它发消息。设了目标(/goal)的对话会在子对话报告后自动接着做。
- **回合任务清单**——做多步任务时，模型会在对话里列一张清单并随进度逐项勾掉。
- **以上两项需要本机 Core 0.4.19 及以上**——点左下角「更新」即可升级。
- **智能体与技能目录改为「列表 + 右侧详情」**——点一项即可看到它能做什么，以及近期的使用情况。
- **设置 → 「隐私与数据」新增「允许用我的使用数据改进 OmicOS」**——默认关闭，随时可以改。
- **其它**——可选的 DeepSeek 联网搜索；每个工作区记住所选的 R 环境；文件浏览器在列目录失败后能恢复，切换对话后不再残留旧预览。

- **Child conversations and suggested tasks** — the model can propose a self-contained piece of work as a suggested task and open it as a child conversation in one click. The child's report lands back in the parent, and you can message the child from the parent; a parent with a /goal carries on by itself once a child reports.
- **Per-turn task list** — on multi-step work the model keeps a checklist in the conversation and ticks items off as it goes.
- **Both need local Core 0.4.19 or newer** — use 「更新」 at the bottom left to upgrade.
- **The agent and skill catalog is now a list with a detail pane** — pick one to see what it does and how it has been used recently.
- **Settings → 「隐私与数据」 adds 「允许用我的使用数据改进 OmicOS」** — off by default, and you can change it at any time.
- **Also** — optional DeepSeek web search; each workspace remembers its chosen R environment; the file browser recovers after a failed listing and no longer leaves a stale preview when you switch chats.

## 0.2.78 — 2026-10-15

- **海外加载更稳**——静态资源节点连不上时，页面会自动改从备用地址加载，不再停在「加载没能完成」。
- **「机器容量」卡片说清原因**——区分 Core 连不上、响应超时、版本过旧和暂无读数，不再一律显示「无法连接」。
- **修复 PDF 查看器因版本不一致打不开的问题。**
- **已下线的模型不再被选中或用于发送。**

- **Steadier loading from overseas** — if the static asset edge cannot be reached, the page now loads from a fallback address instead of stopping at "loading didn't finish".
- **The machine capacity card says why** — it now distinguishes Core unreachable, a timeout, an outdated Core and no reading yet, instead of always showing "cannot be reached".
- **Fixed the PDF viewer failing to open because of a version mismatch.**
- **Retired models are no longer selected or used for sending.**

## 0.2.77 — 2026-10-13

- **云同步停止时会说明原因**——当这台设备的同步被服务端暂停时，顶部会出现提示，请你更新到最新客户端，并说明本地数据不受影响。
- **修复本地 Core 被反复重启的问题。**
- **已删除项目的同步不再卡住**——针对已删除项目的改名或移入操作会提示未应用，然后继续同步其它内容。
- **修复登录授权(OAuth)状态与实际连接不一致的问题。**

- **Cloud sync now tells you when it has stopped** — if sync is paused for this device by the server, a banner asks you to update to the latest client and notes that local data is kept.
- **Fixed the local Core being restarted repeatedly.**
- **Sync no longer stalls on deleted projects** — a rename or move into a project that no longer exists is reported as not applied, and sync carries on.
- **Fixed OAuth sign-in state drifting from the actual connection.**

## 0.2.76 — 2026-10-12

- **网页版加载更快**——脚本与样式重新从静态资源节点加载。
- **SSH 远端对话更稳**——修复并发刷新时旧结果覆盖新结果、连接恢复后仍残留「离线」错误而无法输入的问题；重连后不再误报断开。
- **桌面端里工作区文件链接留在应用内打开。**
- **Figure Studio 缺少 Tavotto 运行时时**——会直接给出跳转到设置的入口。

- **Faster web loading** — scripts and styles are served from the static asset edge again.
- **Steadier SSH remote conversations** — fixed stale refresh results overwriting newer ones and an "offline" error lingering after the connection came back and blocking input; reconnects no longer show a false disconnect.
- **Workspace file links stay inside the desktop app.**
- **When Figure Studio is missing the Tavotto runtime** — it now offers a jump straight to settings.

## 0.2.75 — 2026-10-09

- **修复侧栏「更多」点了没反应**——面板其实已渲染，只是被侧栏裁掉；现在点开即见，收进去的「智能体」「工具」「终端」「变量」「环境」也重新可达。

- **Fixed 「更多」 doing nothing in the left rail** — the panel was rendering but clipped by the rail; it now opens properly, so 「智能体」, 「工具」, 「终端」, 「变量」 and 「环境」 are reachable again.

## 0.2.74 — 2026-10-09

- **左侧栏瘦身**——「智能体」「工具」「终端」「变量」「环境」收进侧栏底部的「更多」(「···」)；常驻的只剩「分析」「笔记本」「Figure Studio」「商城」「团队」。原有的档位与功能限制不变。

- **A shorter left rail** — 「智能体」, 「工具」, 「终端」, 「变量」 and 「环境」 now live under 「更多」 (the 「···」 at the foot of the rail); 「分析」, 「笔记本」, 「Figure Studio」, 「商城」 and 「团队」 stay pinned. Existing plan and feature gates are unchanged.

## 0.2.73 — 2026-10-09

- **「画布」回到工具页**——修复 0.2.72 丢失画布入口的问题，多图拼版、标注、裁剪、导出都在原处。Figure Studio 需要额外的 Tavotto 运行时，在它就绪前原生画布始终可用。

- **「画布」is back on the tools page** — fixes 0.2.72 dropping the canvas entry; multi-panel layout, annotations, cropping and export are where they were. Figure Studio needs an extra Tavotto runtime, and until it is in place the native canvas always works.

## 0.2.72 — 2026-10-09

- **商城新增「课程与工作空间」**——可以购买论文 1:1 复现的工作空间，付款后导入到本机目录，随包附带的课程对话点「打开对话」即可继续看。导入需要本机 Core 0.4.15 及以上。
- **Figure Studio 独立成页**——自带编辑器、Tavotto 智能体面板和 Tavotto MCP 入口，可以把工作区图片导入画布。
- **对话可靠性修复**——明确失败的子代理不再显示为成功；冷重连后不再出现两条回答；云端会话的上下文统计恢复显示。
- **侧边聊天支持语音输入**——识别的文字填进草稿，不会自动发送；浅色主题下发送按钮显示正常。
- **窄输入区收成图标**——宽度不够时按钮隐去文字、只留图标，提示和无障碍名称保留。
- **其它**——启动登录更稳；浅色主题下工作区预览里的嵌套代码不再看不清。

- **The store gains 「课程与工作空间」** — buy a 1:1 paper-reproduction workspace, import it into a local directory after payment, and open the bundled course conversations with 「打开对话」. Import needs local Core 0.4.15 or newer.
- **Figure Studio is now its own page** — with the editor, the Tavotto agent panel and the Tavotto MCP entry, plus importing workspace images onto the canvas.
- **Conversation reliability fixes** — a sub-agent that failed no longer shows as successful; a cold reconnect no longer produces a duplicate answer; context statistics are back for cloud sessions.
- **Voice input in side chat** — recognised text goes into the draft and is not sent automatically; the send button now renders correctly in the light theme.
- **A narrow composer collapses to icons** — controls drop their labels when space is tight, keeping tooltips and accessible names.
- **Also** — steadier startup sign-in; nested code in the light theme's workspace preview is readable again.

## 0.2.71 — 2026-10-03

- **实验室版报价写清楚了**——卡片和购买弹窗显示该账号适用「学术价」还是「标准价」、每席单价、年付/月付和最少席位数。学术优惠按购买账号的机构与邮箱识别，同一团队成员可能看到不同报价。
- **修复设置里 OAuth 登录状态显示错误**——切换运行时或供应商后，迟到的响应不再写进错误的卡片；自定义供应商的草稿只在切换供应商时清空。
- **远端连接的 OAuth 对话框更稳**——关闭后不会被迟到的响应重新弹出，也不会重复轮询。

- **Lab plan pricing is explicit** — the card and purchase dialog show whether this account gets the academic or standard price, the per-seat price, yearly/monthly, and the seat minimum. Academic pricing follows the buying account's institution and email, so teammates may see different quotes.
- **Fixed OAuth sign-in in settings showing the wrong state** — after switching runtime or provider, late responses no longer write into the wrong card; a custom provider's draft is cleared only when the provider changes.
- **A steadier remote-connection OAuth dialog** — a closed dialog is no longer revived by a late response, and polls no longer overlap.

## 0.2.70 — 2026-10-02

- **画布可以放进你自己的图**——拖入文件、「从电脑导入」或「从工作区打开」；PDF 和 SVG 正常渲染，面板按图本身的比例显示。
- **画布新增标注与页面设置**——文字、方框、箭头、引线和裁剪；「页面」里可选版面尺寸、背景色、标尺和网格吸附(不进导出)。画布助手可以照着导入的图用合成数据重写绘图脚本。
- **证据模式回复更干净**——机器可读的记录不再显示为原始 JSON。
- **以上画布功能需要 Core 0.4.13 及以上**——0.4.11 / 0.4.12 上画布仍可用，但 PDF/SVG 面板显示为灰块。

- **Bring your own figure into the canvas** — drop a file, "Import from computer" or "Open from workspace"; PDF and SVG render properly and panels keep the figure's own proportions.
- **Canvas annotations and page settings** — text, boxes, arrows, leader lines and cropping; the Page tab offers page sizes, background colour, rulers and grid snapping (never exported). The figure assistant can rewrite a plotting script from an imported figure using synthetic data.
- **Cleaner evidence-mode replies** — machine-readable records no longer appear as raw JSON.
- **These canvas features need Core 0.4.13 or newer** — on 0.4.11 / 0.4.12 the canvas still works, but PDF/SVG panels show as grey blocks.

## 0.2.69 — 2026-10-01

- **画布支持多图拼版**——一页放多张图，可拖动、缩放或按毫米精确定位，调层级、锁比例、固定、一键平铺，改页面尺寸；每一步都可撤销。需要 Core 0.4.11 及以上。
- **小改进**——打开对话时显示「正在打开」；「免费模型」视图说明它与普通入口共用供应商和 API Key；内置 PDF 查看器起不来时退回逐页渲染并注明是降级显示。

- **Multi-figure layout on the canvas** — put several figures on one page; drag, resize or position them in millimetres, reorder, lock aspect ratio, pin, tile into a grid, and change the page size. Every step can be undone. Needs Core 0.4.11 or newer.
- **Smaller improvements** — the conversation list shows "opening" while a chat loads; the "Free models" view explains it shares the provider and API key with the normal one; when the built-in PDF viewer cannot start, the preview renders pages itself and says it is a degraded view.

## 0.2.68 — 2026-09-28

- **画布编辑器重做**——分析出的图可以直接改标题、轴标签、刻度、图例的文字、字号、颜色和位置，由内核真实重绘。需要 Core 0.4.11 及以上。
- **输入框语音听写**——按住说话，松开转成可编辑文字，不会自动发送。macOS 需要更新到下一个桌面端版本才能使用。
- **聊天链接显示预览卡片。**
- **其它**——模型选择器只显示当前模型真实支持的思考档位；修复切换对话后发送目标跑错、以及 macOS 窗口拖拽区域失效的问题。

- **A rebuilt canvas editor** — edit an analysis figure's title, axis labels, ticks and legend (text, size, colour, position) in place, re-rendered by the core. Needs Core 0.4.11 or newer.
- **Dictation in the composer** — hold to speak, release for editable text; nothing is sent automatically. On macOS this needs the next desktop build.
- **Links in chat show a preview card.**
- **Also** — the model picker shows only the reasoning levels the current model supports; fixed the send target following the wrong conversation after switching chats, and window dragging on macOS.

## 0.2.67 — 2026-09-22

- **设置 → MCP 服务器新增「Paper2Agent 社区」**——浏览社区发布的论文工具，下载后先核对 SHA-256 再一键安装，装好在对话里 @ 即可使用，也可分享给实验室。需要 Core 0.4.9 及以上；安装会运行第三方代码，哈希只验证文件与目录记录一致。
- **免费云端模型出错时说清楚**——被限流或暂不可用时给出说明和「去配置 API Key」的入口；选中免费模型时提示其共享额度与高峰限流。

- **Settings → MCP servers adds a "Paper2Agent community" tab** — browse community paper tooling, verify the SHA-256 on download, install in one step, @-mention it in chat, and optionally share it with your lab. Needs Core 0.4.9 or newer; installing runs third-party code, and the hash only proves the file matches the catalog record.
- **The free cloud model explains failures** — when rate-limited or unavailable it says so and offers to configure your own API key; while selected, a note explains its shared budget and peak-hour limits.

## 0.2.66 — 2026-09-20

- **@ 可以点名 MCP 服务器**——被 @ 的服务器会作为明确指示进入本轮，委派给子智能体时也会带上。界面上统一使用服务器自己声明的名称和 MCP 标识。
- **Paper2Agent**——从输入框的「+」把论文的配套代码装成 MCP 服务器；设置里标明每个服务器的来源，论文安装的可以分享给实验室或撤回。
- **修复状态读取失败时误显示「正在启动本地运行时」。**
- **其它修复**——模型菜单的键盘导航与滚动；已退役模型不再出现在选择器中；以及若干显示问题。

- **@ can name an MCP server** — a mentioned server enters the turn as an explicit instruction and travels with delegated tasks. The interface now uses each server's declared name and a single MCP mark.
- **Paper2Agent** — install a paper's companion code as an MCP server from the composer's 「+」; settings show where each server came from, and paper-installed servers can be shared with your lab or withdrawn.
- **Fixed a failed status read showing as "starting the local runtime".**
- **Other fixes** — keyboard navigation and scrolling in the model menu; retired models no longer appear in the picker; several display fixes.

## 0.2.65 — 2026-09-15

- **PDF 精准解析**——设置的搜索页可以填写 MinerU Token，用于更精确地解析 PDF 的版面、公式和表格；不填则自动使用本地解析。
- **环境选择器显示已注册的 Python 内核。**
- **首次打开 PDF 更快。**
- **已下线的 Moonshot 模型不再可选。**

- **Precise PDF parsing** — the Search page in settings accepts a MinerU token for more precise parsing of PDF layout, formulas and tables; without one, PDFs use the local parser automatically.
- **The environment picker lists registered Python kernels.**
- **The first PDF opens faster.**
- **Retired Moonshot models can no longer be selected.**

## 0.2.64 — 2026-09-13

- **材料科学工作台**——新增晶体结构查看器和谱图工作台，支持原位(operando)热图与等效电路。
- **设置新增「桌面代理」**——可为本地 Core 及其运行的工具单独设置 HTTP(S) 代理，并支持检测系统代理。
- **修复工作区内核控制按钮和已配置模型从选择器消失的问题。**
- **分享工作区变量前会先提醒。**

- **Materials workbench** — a crystal structure viewer and a spectra workbench with operando heatmaps and equivalent-circuit fitting.
- **Settings adds 「桌面代理」** — set an HTTP(S) proxy just for the local Core and the tools it runs, with system proxy detection.
- **Fixed workspace kernel controls and configured models disappearing from the picker.**
- **You are warned before sharing workspace variables.**

## 0.2.63 — 2026-09-11

- **对话搜索**——按标题搜索全部项目的对话(含已归档)。
- **修复内联图片路径被错误拼接到输出目录的问题。**

- **Conversation search** — search conversations by title across all projects, archived ones included.
- **Fixed inline image paths being wrongly joined to the output directory.**

## 0.2.62 — 2026-09-09

- **切换 Python 环境更可靠**——选择新环境后工作目录与内核同步切换，远端解释器不匹配时会直接报错。
- **连接状态更准确**——输入框不再把等待提交误报为「远程离线」。
- **修复分子查看器后台同步卡住、导致新对话发不出去的问题。**
- **证据模式**——列出没能落实的来源，并标出未核验或已撤稿的引用。

- **More reliable Python environment switching** — the working directory and kernel follow a newly chosen environment, and a mismatched remote interpreter is reported as an error.
- **More accurate connection status** — the composer no longer reports a pending submit as "remote offline".
- **Fixed molecule viewer sync hanging and blocking new conversations.**
- **Evidence mode** — lists sources that could not be grounded and flags unverified or retracted citations.

## 0.2.61 — 2026-09-08

- **按账号隔离本地数据**——切换账号或退出后，本地记忆状态随之重置，不会带到另一个账号。
- **修复同时提及项目文件和本轮输出文件时，项目文件路径被加错前缀的问题。**
- **修复笔记本侧栏与 Copilot 面板的宽度和标签显示。**

- **Local data scoped to the account** — switching accounts or signing out now resets local memory state, so it does not carry over to another account.
- **Fixed project file paths getting the wrong prefix when a message mentions both project files and this turn's output files.**
- **Fixed the notebook sidebar and Copilot panel width and labels.**

## 0.2.60 — 2026-09-07

- **宠物伙伴**——新增 XiXi、HuaHua、MoMo 三只应用内伙伴。
- **对话导航栏**——每条用户消息一个刻度，预览只显示你发的内容。
- **模型目录更新**——新增 GPT-6 Astra、Grok 4.6、Gemini 3.8 Flash 与 OpenCode Zen/Go；新装默认使用 OmicOS 云端模型。
- **登录与连接修复**——退出后重新登录不再变成「未登录」；模型偏好同步失败时不再误显示已保存；附件按会话所在工作区上传。

- **Companions** — three in-app companions: XiXi, HuaHua and MoMo.
- **Conversation navigation bar** — one tick per user message, with previews showing only what you sent.
- **Model catalog update** — adds GPT-6 Astra, Grok 4.6, Gemini 3.8 Flash and OpenCode Zen/Go; fresh setups default to the OmicOS cloud model.
- **Sign-in and connection fixes** — signing back in after logout no longer shows "not signed in"; a failed model preference sync no longer shows as saved; attachments upload to the conversation's own workspace.

## 0.2.59 — 2026-09-04

- **「雪白」主题配色更柔和**——用调校过的中性色替代纯灰。
- **修复**——附件保留原始文件名；流式输出时也遵循工具显示样式；文件操作始终限定在工作区内。

- **A softer Snow theme** — a tuned neutral palette replaces pure grey.
- **Fixes** — attachments keep their original filenames; the tool display style is honoured while streaming; file actions stay bound to the workspace.

## 0.2.58 — 2026-09-03

- **「订阅服务」更名为「商城」**——并新增「服务器」页签，可选购合作方提供的云服务器。

- **「订阅服务」 is now 「商城」** — with a new 「服务器」 tab offering cloud servers from a partner.

## 0.2.57 — 2026-09-03

- **工具面板由对话驱动**——智能体作答时自动打开对应面板，并接上内核里已加载的数据；也可以从对话记录里重新打开。
- **划词翻译**——选中文字即可翻译(PDF 里也可以)，注明所用模型，并有 DeepL/Google 兜底。
- **分子查看器**——新增剖面、标注和光照，智能体发出的视图命令能正确作用到查看器。
- **新增「雪白」浅色主题。**

- **Tool panels follow the conversation** — the matching panel opens when its agent answers and picks up data already loaded in the kernel; you can also reopen it from the transcript.
- **Selection translate** — select text to translate it (in PDFs too), with the model named and DeepL/Google as fallback.
- **Molecule viewer** — adds cutaways, captions and lighting, and the agent's view commands now reach the viewer.
- **A new Snow (「雪白」) light theme.**

## 0.2.56 — 2026-08-28

- **审阅(自动纠错)模型选择器补上了「思考强度 / 速度」两行控制**,此前一直写死为「当前模型不支持」。现在与主对话选择器共用同一套解析:跟随对话模型时显示实际生效的档位,固定了审阅模型则显示该模型的目录默认值;审阅器的档位单独存储,不会改到主对话。(需内核 0.3.36。)
- **修复:视觉模型选「默认(跟随主模型)」保存后,重开设置却显示成免费云视觉模型**——内核现在能区分「从未配置」与「已保存为默认」,界面只在真正未配置时才预选免费模型。

- **The review (auto-correct) model picker gains thinking-strength & speed controls** — previously stuck on "not supported". It now shares the main composer's resolution logic (shows the real effective tier while following the conversation model, or a pinned reviewer model's catalog default), and stores the reviewer's tier separately from the main conversation. (Needs Core 0.3.36.)
- **Fixed: vision model set to "Default (follow main model)" showing as the free cloud model after reopening settings** — the core now distinguishes "never configured" from "saved as default", so the free model is preselected only when genuinely unconfigured.

## 0.2.55 — 2026-08-25

- **经本地转发(via-local)连接 SSH 远端时,会先确认账号身份对齐、再展示该远端的对话**,而不是先显示再补一次可能失败的同步。内核太旧、答不出这个确认的,会保持「未验证」并提示升级,不会露出可能属于别的账号的历史。仅影响 via-local 的 SSH 连接。

- **Via-local SSH connections now confirm the remote is account-aligned before showing that remote's chats**, instead of showing them first and patching sync afterward. A remote Core too old to confirm stays "unverified" with an upgrade prompt rather than risking exposure of another account's history. Only affects via-local SSH connections.

## 0.2.54 — 2026-08-24

- **重新设计了对话列表的滚动归属**:没主动上滑时一直跟随底部;一旦上滑就进入「阅读」模式,记住稳定的消息锚点与像素偏移(按账号 / 工作区 / 会话持久化),切换、刷新、重启都能回到原处。
- **真实执行 Python/R/shell 的工具卡补齐了源码 / 输出的展开、收起、复制**(复制取完整源码而非折叠后可见的一截)。
- **审阅(自动纠错)可固定一个独立于对话的模型**(composer 新增「审阅模型」pill,需内核 0.3.36);笔记本侧栏 NbCopilot 也能单独选择并记住自己的模型。
- **修复了几处会话切换的时序问题**(不再误把远端会话标成本地;打开未加载的对话不再闪屏)。

- **Reworked scroll ownership in the conversation list** — pinned to the bottom until you deliberately scroll up, then it remembers a stable message anchor and pixel offset (persisted per account/workspace/conversation) so switching, reloading, or restarting returns you to where you were reading.
- **Real Python/R/shell tool cards get full source & output expand / collapse / copy** (copy takes the full source, not the truncated view).
- **Review (auto-correct) can pin a model independent of the conversation** (a new "review model" pill in the composer; needs Core 0.3.36); NbCopilot in the notebook sidebar can also pick and remember its own model.
- **Fixed several conversation-switch timing issues** (a remote conversation is no longer mis-stamped as local; opening an unloaded conversation no longer flashes).

## 0.2.53 — 2026-08-22

- **修复:项目里的对话数量会自己跳、归属会丢**(叠加的写回时序问题 + 云端快照覆盖本地正确状态)。
- **模型上下文长度不再被低估成 32K**——供应商声明的真实能力现在按供应商缓存并用于聊天与 token 统计。
- **Antigravity OAuth 新增 Gemini 3.7 Flash(高 / 中),修正 Nemotron 3 Nano 免费版上下文。**(需内核 0.3.35。)

- **Fixed: project conversation counts jumping and ownership getting lost** (overlapping write-backs plus a cloud snapshot overwriting correct local state).
- **Model context length is no longer under-counted at 32K** — a provider's real advertised capabilities are cached per provider and used for chat and token stats.
- **Antigravity OAuth adds Gemini 3.7 Flash (high / medium); corrected the Nemotron 3 Nano free-tier context.** (Needs Core 0.3.35.)

## 0.2.52 — 2026-08-22

- **笔记本页新增 Colab 式目录**:Markdown 标题生成侧边目录、点击跳转、可折叠;含糊的「+ Cell」拆成明确的「+ 代码」「+ 文本」。
- **新增一批免费模型**(NVIDIA、Groq、Cerebras、ModelScope、OpenRouter、SiliconFlow、HuggingFace、Mistral、Google、OpenCode Zen),刷新时每个候选都会真跑一次简短对话才算可用。
- **修复**:勾选「同时删除项目记忆」时删除对话报错;绑定到非默认工作区的对话打不开图片 / 结果。
- **Google 个人账号登录改名为 Antigravity OAuth**(需内核 0.3.33)。

- **The notebook page gets a Colab-style table of contents** — Markdown headings build a side outline with click-to-jump and collapsing; the vague "+ Cell" splits into explicit "+ Code" and "+ Text".
- **A batch of free models added** (NVIDIA, Groq, Cerebras, ModelScope, OpenRouter, SiliconFlow, HuggingFace, Mistral, Google, OpenCode Zen), each verified with a short live exchange on refresh.
- **Fixed**: deleting a conversation with "also delete this conversation's project memory" erroring; figures/results not opening in a non-default workspace.
- **Google personal-account sign-in renamed Antigravity OAuth** (needs Core 0.3.33).

## 0.2.51 — 2026-08-17

- **修复:对话会自己换成限速的免费云端模型、一轮跑上几百分钟**。根因是每次发送前的「哪些 API Key 配好了」在挂着 SSH 时被问到了远端。

- **Fixed: a conversation silently switching to a rate-limited free cloud model and running for hundreds of minutes** — the pre-send "which API keys are configured" check was being answered by the remote while SSH was attached.

## 0.2.50 — 2026-08-17

- **新增「创建图片」**(输入框「+」菜单):描述画面即由模型生成,落在工作区 `outputs/` 并进入画廊;支持 OpenAI、Codex、xAI Grok、Google、智谱、通义千问、MiniMax(不支持的模型会置灰并说明原因)。
- **远程内核的运行状态改以远端实际内核池为准**,不再从「隧道是否连通」推断;停止内核也区分「已停止」与「本来就没在跑」。
- **修复:云端进程会话在一轮未跑完时被误判为已结束。**

- **New "Create image"** in the composer's "+" menu — describe it and a capable model generates it into the workspace `outputs/` and the gallery (OpenAI, Codex, xAI Grok, Google, Zhipu, Qwen, MiniMax; unsupported models are greyed out with a reason).
- **Remote-kernel running state now reflects the remote's actual kernel pool** rather than whether the tunnel is up; stopping also distinguishes "stopped" from "wasn't running".
- **Fixed: cloud-process sessions mis-detected as finished mid-turn.**

## 0.2.49 — 2026-08-16

- **修复:连接远程后流量持续偏高**——每 1.8 秒一次的「这轮还在跑吗」心跳把整段对话原样搬了回来(还重复了一份);现在只取运行状态。挂 SSH 时尤其明显。
- **DeepSeek V4 新增「首轮优化」开关**(默认开,仅新对话);并修复其在多轮工具调用中丢失推理上下文。(需内核 0.3.30。)

- **Fixed: sustained high traffic after connecting to a remote** — the every-1.8s "is this turn still running" heartbeat was hauling the whole conversation back (and duplicating it); it now carries only run state. Most noticeable over SSH.
- **DeepSeek V4 "first-turn optimization" toggle** (on by default, new conversations only), and fixed V4 losing reasoning context across multi-turn tool calls. (Needs Core 0.3.30.)

## 0.2.48 — 2026-08-15

- **修复:点「批准 / 拒绝」后按钮变灰、整轮再无下文**(决定可能被丢弃,投递失败也不恢复按钮)——两处都已堵上。
- **Windows**:修复残留锁导致的启动卡死;修复正式出图失败(内核现在自行生成并注入渲染授权密钥)。(需内核 0.3.29。)
- **桌面端只连接自己启动的那个 Core**(不再在冷启动一瞬误连另一个本机 Core);重新登录同一账号后 Core 身份会跟着同步。
- **SSH**:修复第一轮偶尔消失、远端改名被自动命名覆盖;可接管服务器上系统托管的 Core(只读,跨账号关闭)。

- **Fixed: after clicking Approve/Reject the buttons greyed out and the turn stalled** — the decision could be dropped and a failed send didn't re-enable the buttons; both are now closed.
- **Windows**: fixed a startup hang from a stale lock, and fixed figure rendering (Core now provisions and injects the renderer authority key). (Needs Core 0.3.29.)
- **Desktop connects only to the Core it started** (no longer grabbing another local Core during cold start); Core identity re-syncs after signing back into the same account.
- **SSH**: fixed the first turn occasionally vanishing and renamed remotes being overwritten by auto-naming; you can attach a system-managed Core on the server (read-only, cross-account off).

## 0.2.47 — 2026-08-13

- **项目现在有了自己的记忆**:同一项目下的对话共享结论 / 约定 / 关键产物,叠加在你的全局记忆之上,并严格按项目隔离。
- **「停止」现在能真正停下当前工作区的 Python 内核**(而非只停默认内核)。
- **修复:在某个研究域付费、另一域已到期的账号,会话检索被误当免费用户挡下**(现与服务端一致)。(需内核 0.3.28。)
- 导航与对话控件做了一轮打磨。

- **Projects now have their own memory** — conversations in a project share conclusions / conventions / key artifacts, layered on top of your global memory and strictly isolated per project.
- **"Stop" now actually stops the Python kernel of the current workspace** (not just the default one).
- **Fixed: session search wrongly blocked as a free user for accounts paid in one research domain but expired in another** (now consistent with the server). (Needs Core 0.3.28.)
- A round of navigation / conversation-control polish.

## 0.2.46 — 2026-08-11

- **输入框里用 @ 引用另一个对话当背景**——由 Core 在你自己的账号范围内重新读取真实历史(不用页面上显示的文字)。
- **病理切片查看器换成真正的深缩放画布**:放大时从 NDPI 金字塔现裁瓦片,越放越清晰。
- **可把本机文件直接上传到 SSH 远端工作区**(分块、带进度、核对字节数)。
- **Windows**:内核下拉里终于能看到自己的 conda 环境;另修多处(预览闪烁、根目录工作区、.fcs 路径输入、DeepSeek-V4 思考档、CLI→网页工作区交接)。

- **Reference another conversation as context with @** — Core re-reads the real history under your own account (not the text shown on the page).
- **The pathology slide viewer is now a true deep-zoom canvas** — sharp tiles cut from the NDPI pyramid as you zoom.
- **Upload local files straight into an SSH remote's workspace** (chunked, with progress and byte-count verification).
- **Windows**: your own conda environments finally show in the kernel picker; plus fixes (preview flicker, root-directory workspaces, .fcs path entry, the DeepSeek-V4 thinking picker, CLI→web workspace handoff).

## 0.2.45 — 2026-08-10

- **对话里的图片和文件现在能正确打开**——请求跟着文件所属的会话和运行时走,远端服务器上的文件也能直接预览。
- **文件 / 图片统一了右键菜单**(工作区中定位、下载 / 另存为、在文件管理器打开、复制路径);SSH 服务器上的文件可下载到本机。
- **SSH 会话的「从此处分支」不再报 404**(分支创建在真正持有历史的机器上)。需服务器上的 Core 一并更新。

- **Images and files in a conversation open correctly now** — requests follow the session and runtime that own the file, and remote-server files preview inline.
- **A unified right-click menu on files / images** (locate in workspace, download / save-as, open in file manager, copy path); SSH-server files download to this computer.
- **"Branch from here" in SSH sessions no longer 404s** (the branch is created on the machine that holds the history). Needs a matching Core on the server.

## 0.2.43 — 2026-08-08

- **聊天输入框有了本会话的输入历史**(行首 / 行尾按 ↑ ↓ 翻),**未发送的草稿也会持久化**(文字、引用、附件,按账号 / 工作区 / 会话)。
- **画廊可从工作区导入图片**(引用原图,不另存副本);图片的「笔记本中编辑」现在支持 SSH 远端工作区。
- 新建 / 连接时可直接建新文件夹。
- **修复**:服务器 Core 重新注册拿到新进程 id 后仍能自动改绑;身份卡按研究域分别显示套餐。

- **The composer gains per-conversation input history** (↑ / ↓ at the line edges) and **persistent unsent drafts** (text, references, attachments — per account / workspace / conversation).
- **Import workspace images into the gallery** (references to the originals, not copies); "Edit in notebook" for an image now supports SSH remote workspaces.
- Create a new folder while picking a local or remote directory.
- **Fixed**: rebinding after a server Core re-registers with a new process id; the identity card shows plans per research domain.

## 0.2.40 — 2026-08-06

- **可从工具栏 / 右键下载工作区文件**,单个或整批(边下边写、单项与整批进度、可取消)。
- **上下文用量指示器不再闪烁**;「思考强度 / 速度」菜单改为向内展开。
- **团队页重做成巡查台**;新增可浮起对照的**工作区图片画廊**。
- **修复**:CLI 设备授权页先校验登录;多处会话时序与 Windows 扩展路径修复。

- **Download workspace files** from the toolbar / right-click, singly or in batches (streamed to disk, per-file and batch progress, cancelable).
- **The context-usage indicator no longer flickers**; the thinking-strength / speed menus expand inward.
- **The team page is reworked into a review console**; a new **workspace image gallery** can float over the analysis view.
- **Fixed**: the CLI device-authorization page checks login first; assorted conversation-timing and Windows extended-path fixes.

## 0.2.31 — 2026-08-01

- **对话导航现在跟着你实际看到的位置走**(不再永远停在第一轮);新增「跳转」,「从此处开始」改叫「从此处分支」。
- **修复**:非启动目录的对话里图片显示为裂图。
- **修复(桌面版)**:笔记本状态现按实际选中的工作区隔离。
- **macOS**:窗口红绿灯位置对齐标题栏(需重装桌面端)。

- **The conversation navigator now tracks where you actually are** (no longer stuck on the first turn); "Jump" added, and "从此处开始" is renamed "branch from here".
- **Fixed**: figures showing as broken images in conversations outside the startup directory.
- **Fixed (desktop)**: notebook state is now isolated per selected workspace.
- **macOS**: the window traffic-light buttons align to the title bar (desktop reinstall required).

## 0.2.30 — 2026-08-01

- **修复:项目删除完全没反应**(不发请求、不报错、且永久)——被服务端拒绝的一次创建 / 删除也不再堵死整个同步队列。
- **修复:流式回答一边生成一边被切成一列一个词**。
- **远端笔记本不再被拽回本地**;重命名笔记本后不再「改完就断」。
- **付费后权限直接同步给运行中的内核**,不必重启。

- **Fixed: project deletion doing nothing** (no request, no error, and permanent) — and a server-rejected create/delete no longer jams the whole sync queue.
- **Fixed: streaming answers being chopped one word per line** while generating.
- **Remote notebooks stay on their remote runtime**; renaming a notebook no longer "disconnects" it.
- **Entitlements sync to a running kernel right after paying** — no restart.

## 0.2.29 — 2026-07-28

- **笔记本 Copilot 重做**:锁定你发消息时选中的那个单元格,思考时你仍可编辑,改动是精确替换并带冲突检测。
- **新增 Sanger 测序峰图查看器(.ab1/.scf)与流式细胞门控(.fcs)**,助手都能读懂并直接修改。
- **修复**:工作区图片失败后不再永久空白(自动重试);打不开的会话不再显示成空会话;Windows 盘符根 / UNC 工作区路径不再被截断。

- **Notebook Copilot reworked**: it targets the cell you had selected when you sent the message, you can keep editing while it thinks, and edits are precise replacements with conflict detection.
- **New Sanger trace viewer (.ab1/.scf) and flow-cytometry gating (.fcs)** — both readable and editable by the assistant.
- **Fixed**: workspace images retry instead of staying blank after one failure; unreadable conversations are no longer shown as empty; Windows drive-root / UNC workspace paths are no longer truncated.

## 0.2.28 — 2026-07-26

- **工具页改成卡片主页**:每个工具作为独立标签页运行,可并存、可关闭,切换标签不打断正在跑的分析。
- **新增 Motif 分子生物学工作台**(需先连接 motif MCP 服务):质粒图谱、酶切 / 凝胶、Gibson / Golden Gate、引物设计与 PCR、序列比对、Sanger、ORF / 翻译、CRISPR guide。
- **修复**:MCP 应用(如 Motif)现在能随助手结果实时更新。
- 分子查看器顶部新增带残基标尺的序列条。

- **The tools page becomes a card home** — each tool opens as its own tab, coexisting and closable, and switching tabs doesn't interrupt a running analysis.
- **New Motif molecular-biology workbench** (connect the motif MCP server first): plasmid maps, digests / gels, Gibson / Golden Gate, primer design & PCR, alignment, Sanger, ORF / translation, CRISPR guides.
- **Fixed**: MCP apps (e.g. Motif) now update live from the assistant's results.
- The molecular viewer adds a sequence bar with a residue ruler.

## 0.2.27 — 2026-07-25

- **团队版:任何人都能直接购买席位**(不再需要申请);新增只统计用量(绝不涉及对话内容)的团队控制台。
- **修复**:更新后偶尔白屏(现有启动进度条)。
- **修复**:人文社科用户的 Pro 权益被误锁(现按当前所在领域判断)。
- AI 自动生成的会话标题在侧栏以渐变动画显示。

- **Team plan: anyone can buy seats directly** (no application needed); a new team console shows per-member usage only (never any conversation content).
- **Fixed**: an occasional white screen after updating (there's a startup progress bar now).
- **Fixed**: humanities/social-science users' Pro entitlements being wrongly locked (now judged by the current research domain).
- AI-generated conversation titles animate into the sidebar.

## 0.2.22 — 2026-07-23

- **一键安装 MCP 服务器**:从服务端下发的精选目录直接拉取构建(含作者与开源许可证署名,国内走镜像加速);支持本地路径 MCP 服务器,MCP 工具返回的界面(MCP Apps)直接渲染成标签页。
- **真·左右分栏**:任意标签页可拖到右侧独立成栏,拖动中内容不重载。
- LLM 供应商改为一家一张卡;修复自定义模型上下文保存、内核在线时模型 / 技能列表偶尔空白。

- **One-click MCP server install** from a curated, server-provided catalog (with author and open-source-license attribution; CN mirror acceleration); local-path MCP servers are supported, and MCP-tool UIs (MCP Apps) render directly as tabs.
- **True split view** — drag any tab into a second column without reloading.
- One card per LLM provider; fixes for saving a custom model's context window and for the kernel model/skill list occasionally blanking.

## 0.2.21 — 2026-07-22

- **修复:切换目录领域时卡在「切换中…」**——切换现在即时完成,目录在后台刷新。
- **记忆管理**:打开一条记忆编辑时也能直接删除;手动「整理记忆」套用了新的质量标准。

- **Fixed: switching catalog domain hanging on "switching…"** — the switch is instant now and the catalog refreshes in the background.
- **Memory management**: delete a memory from within its editor; manual "organize memory" applies the new quality bar.

## 0.2.20 — 2026-07-22

- **记忆评审面板重做**:提案改为「标题 + 正文 + 分型标签 + 重要度圆点」,按来源(会话 / 做梦 / 手动)分组,更新用「改动前 / 改动后」两栏对照。
- **更聪明的做梦(Pro)**:新增耐久门——一次性的分析琐事不再被记成长期记忆,只留可复用的偏好与失败教训;一键清理旧的低质量做梦记忆(软归档、可恢复)。

- **The memory review panel is redesigned** — proposals now render as title + body with a type tag and an importance dot, grouped by source (conversation / dreaming / manual), with a before/after diff for updates.
- **Smarter dreaming (Pro)** — a durability gate keeps one-off analysis trivia out of long-term memory, keeping only reusable preferences and lessons; one-click cleanup retires old low-quality dream memories (soft-archived, recoverable).

## 0.2.14 — 2026-07-20

- **修复:SSH 远端重连后的一批问题**——502、页面卡住、远端内核启停无效,以及网络不稳时回答变空白。根因相同:对话记住的是一条会随每次重连改变的隧道编号,网络一抖就指向了已不存在的隧道。现在对话绑定的是稳定的连接名称,历史绑定会自动迁移。(需配合内核 0.3.12。)
- **新增:可把本机 API Key 同步到 SSH 服务器**。连接旁的「同步 API Key」会把你选中的 Key 复制到那台机器,让它在「走服务器」模式下用你自己的供应商——即使本机休眠或断开也能继续跑。同步前会逐条说明风险,随时可用「清除服务器上的 Key」撤回。
- **安全修复**:此前只要当前对话绑定了某台 SSH 远端,设置里读写的其实是那台远端上的密钥,而界面无任何提示。现在密钥始终属于本机,只有你主动同步并确认后才会离开这台电脑。
- **修复**:桌面端「断开并结束远端运行时」的确认框现在会正常弹出;终止时核对进程身份,不会误杀你复用的、别人已在跑的实例。
- **改进**:自定义供应商的模型按模型家族给出正确的思考等级,而非一律低 / 中 / 高。

- **Fixed: a cluster of issues after an SSH remote reconnects** — 502s, a stuck page, remote kernel start/stop doing nothing, and blank answers on a flaky network. One cause: a conversation remembered a tunnel id that changes on every reconnect. Conversations now bind to the stable connection name, and existing bindings are migrated. (Needs kernel 0.3.12.)
- **New: sync this computer's API keys to an SSH server**. "Sync API keys" copies the keys you pick to that machine so it can use your own providers in "via server" mode — and keep running while this computer is asleep or disconnected. Risks are spelled out first; "Clear keys on server" takes them back off.
- **Security fix**: previously, whenever the open conversation was bound to an SSH remote, the keys in Settings were read from/written to THAT machine, with nothing saying so. Keys now always belong to this computer and leave it only when you explicitly sync and confirm.
- **Fixed**: on desktop, the "disconnect and stop remote runtime" confirmation now actually appears; termination verifies process identity so a reused, pre-existing instance is never killed by mistake.
- **Improved**: a custom provider's models offer the thinking levels their family actually supports, instead of a single hardcoded low/medium/high.

## 0.2.13 — 2026-07-18

- **改进:断开 SSH 远端不再结束远端上正在跑的任务**。默认「断开」只关本机连接,远端内核和任务继续跑,回来重连即可接上;要真正释放服务器,用单独的「断开并结束远端运行时」(需二次确认,且只会结束由你这台客户端启动的实例)。
- **修复:SSH 远端会话的三个问题**——本地未绑定的对话不再被误标成远端进程;远端历史改名在离线镜像上不再「假成功」;桌面端删除对话现在会正常弹出确认框。
- **新增:设置里可配置 Grok 的 OAuth 登录**。

- **Improved: disconnecting an SSH remote no longer ends what's running on it**. Plain Disconnect now closes only the local connection; the remote kernel and its tasks keep running and reattach on reconnect. To actually free the server, use the separate "disconnect and stop remote runtime" (asks for confirmation, and only stops an instance your client started).
- **Fixed: three SSH-remote conversation problems** — a local unbound conversation is no longer mislabelled as a remote process; renaming a remote conversation against an offline mirror no longer reports false success; and deleting a conversation on desktop now shows its confirmation dialog.
- **New: Grok OAuth sign-in can be configured in Settings**.

## 0.2.10 — 2026-07-17

- **新增:内核「卡住还是在算」现在能看清了**。环境页某个内核旁的「AI 分析」按钮会用 py-spy 采样它的调用栈,再交给你配置的模型解读——内核长时间静默时,用来判断它是在跑耗时计算还是真卡死。(桌面端首次分析会弹系统授权对话框临时提权。)
- **改进:长会话打开更快**。会话先按最后一段消息打开,向上滚动时再按需加载更早内容。
- **修复:云端进程相关的路由**——取消 / 引导 / 记忆会话、以及「保存代码」都正确发往拥有该会话的机器;更新提示弹窗不再被侧栏裁掉。

- **New: see whether a kernel is stuck or just working**. The "AI 分析" button next to a kernel samples its call stack with py-spy and has your model read it — for when a kernel has gone quiet and you can't tell a long computation from a hang. (On desktop the first analysis asks for elevation.)
- **Improved: long conversations open faster**. A conversation opens on its most recent messages and loads earlier ones as you scroll up.
- **Fixed: cloud-process routing** — cancel / guidance / memory-session and "保存代码" now reach the machine that owns the conversation; the update popover is no longer clipped by the rail.

## 0.2.9 — 2026-07-17

- **新增:对话列表可按「来源」筛选**(本地 / 某台 SSH 远端 / 某个云端进程,可多选)。
- **新增:设置 → 关于 可回退到指定的历史稳定版**——列出经确认可安全回退的旧版本,一键装回。
- **改进:SSH 远端相关的一批修复**——关闭隧道后仍能从本地镜像只读查看远端历史;云端进程的 plan / 目标操作正确路由;诊断面板每一行标明它说的是哪台机器。

- **New: filter the conversation list by source** (this computer / a specific SSH remote / a cloud process; multi-select).
- **New: Settings → About can roll back to a named older stable build** — it lists versions confirmed safe to return to, one click to reinstall.
- **Improved: a batch of SSH-remote fixes** — a shut tunnel's history stays readable from the local mirror (read-only); a cloud process's plan/goal actions route correctly; each diagnostics row names the machine it's about.

## 0.2.8 — 2026-07-17

- **修复:SSH 远端的历史对话现在真的能用了**。上一版让它们回到侧栏,但打开是空的、删除没反应——因为操作仍问的是本机;现在打开、删除都作用到真正持有它的机器,空的 `turn_…` 条目也不再出现。
- **新增:设置 → 生物数据库 可自己填 Hugging Face 令牌与 openFDA 密钥**(前者是病理 / 蛋白基础模型的门槛,后者可选提额)。
- **其他**:Kimi Code 移到设置的「订阅」分组下,更好找。

- **Fixed: your history on an SSH remote is actually usable now**. The last release brought those conversations back, but opening one showed nothing and deleting did nothing — actions still asked this computer. Open and delete now reach the machine that holds it, and the empty `turn_…` rows are gone.
- **New: Settings → Biological databases takes your own Hugging Face token and openFDA key** (the first unlocks gated pathology/protein foundation models; the second is optional and raises rate limits).
- **Also**: Kimi Code is filed under Plans in settings, where it's easier to find.
