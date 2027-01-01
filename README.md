# dsh-fastload

**简体中文** · [English](README.en.md)

这是一个带宿主端和少量 Web 客户端代码的 DSH 插件。它缩小长会话**首次**打开
时的历史页，同时不改变用户实际看到的尾部内容。宿主端只改写初始
`session/follow` 请求为 **100 条消息 / 至少 40 条 / 至少 2 个 turn**，并可选
按字节预算裁掉更老的完整 turn。如果这个首屏比视口还短，Web 客户端会在后台
用内置“加载更早”把视口补齐。

默认目标保留 2 个 turn，但它不是硬下限：`maxMessages` 才是硬上限，最新一个
turn 自身超过 100 条消息时，会在该 turn 内部切。这个目标仍然有意义：只保留
1 个 turn 时，页面可能只有 267 px、102 个可见字符（最后一条是折叠的工具调用），
firstAnchor 看起来很快，实际上是一个空页。

从 0.4 开始，宿主端另外加了三层优化：会话头索引复用未变化文件的 zstd
首行、首屏快照按 persistence revision 校验后落盘、首帧剥离回放用的
`assistant/message.data.stream`。三者各有独立开关，任何异常都会静默回退到
原始路径；日志文件本身永远不被修改。

### 行为

- 首屏：`maxMessages = 100`，`turnWindow = { minMessages: 40, minTurns: 2 }`。
  turnWindow 是尽力而为；`maxMessages` 仍是硬上限，最新 turn 自身超过 100 条
  消息时会切进该 turn 内部。
- 带 `beforeSeq` / `throughSeq` 的请求（加载更早、跳转、live 续接）不改。
- 调用方显式要求更小的首屏时尊重原值；`DSH_FASTLOAD_FORCE=1` 可强制改写。
- 可选 `maxBytes` 只在 `turn/start` 边界裁切，始终保留最新 `minTurns` 个完整
  turn；如果这两个 turn 超过软预算但不超过硬上限，就保留它们，不切进 turn 内部。
- 禁用、卸载或热重载插件会还原 `sessionController.follow` 并清除 `__dshFastload`
  标记；重新启用后按当前配置重新包装，不会沿用旧配置。
- 空白自愈：Web 端发现“有页、有加载更早按钮、正文 0 行”且窗口里存在
  `/rewind` 命令时，直接用内置“加载更早”往回补一页（保留锚点，最多 4 次、
  间隔 ≥700ms），而不是重建视图；重建对 rewind 隐藏的内容无效。
- 后台补齐：首帧渲染后，Web 客户端等一个短暂的输入空闲窗口；如果 transcript
  不可滚动（`scrollHeight <= clientHeight`），就自动点一次内置“加载更早”。
  这条路径走 `ChatNavigation.loadEarlier()`，会保留视口锚点，使尾部上下文与
  stock 500/50/2 一致。如果首屏本身已经可滚动，则不动作：最新内容已经在底部。
- 运行期（Agent 正在输出）不补页：此时首屏本来就是被刻意裁短的尾部窗口，补页会让
  Host 返回一个空闲尺寸的普通页。实测同一会话在 250 KiB 首屏之后 1.0–1.35 s 内补回
  两次请求、解码后约 5.2–5.7 MiB，DOM 从 9 行涨到 158–172 行——等于把裁剪原样抵消，
  而用户这时只看尾部。运行位读的是 Session 快照（`snapshot.running`，Host 经绑定
  的 relay 下发），不做 DOM 猜测；turn 结束后重新挂载照常补页。
- rewind 感知首屏：初始页里出现完整的 `/rewind` 命令对时，若该页的可见
  消息被 rewind 插件的裁剪区间全部隐藏，就把页起点向前扩一页（只补一次），
  让第一次派发就带可见内容。正常会话不触发，零额外开销。
- 预测性预加载：鼠标悬停或键盘聚焦侧栏会话行 150 ms 后，Web 端用
  `activate: false` 的被动 `session/follow` 预建首屏页并写入页缓存（不开 Agent、
  不改会话）；真正点击时直接命中缓存。队列最多 4 个、串行执行，同一会话 10 分钟内
  只预热一次；延迟窗口内移开指针会取消，已经开始的预热会跑完（只读、不激活）。
  `localStorage['dsh-fastload.prewarm'] = '0'` 或
  `window.__DSH_FASTLOAD_PREWARM__ = false` 可关闭。
- 启动预热：页面启动时读取 `localStorage['dsh.sessions.current']`，在 workspace /
  sessions 列表仍加载时，用同一个只读的 `activate: false` follow 预建上次会话的
  首屏页。解析失败、空选择、子代理地址、已删除/空白会话或拿不到 UI 选择信号时
  静默跳过；不等列表 ready、不写选择、不导航、不建正式 Session。原生恢复开始
  打开同一会话（或用户改选别的会话）时取消尚在等待的预热；只中止本插件自己
  发起的只读流，正式打开的流不会被中断。成功后同一标签页 60 秒内不重复预热。
  与悬停预加载共用串行队列和 10 分钟 TTL，但**默认关闭**：每次页面加载多一次
  首屏读取，只有显式开启才值得。
- 诊断分层：Fiber 采样、assembler/Builder 探针、conversation/session 深度快照、
  console 包装和 7 个仅用于埋点的延时器默认全部不运行，`window.__DSH_FASTLOAD__`
  也不挂载。需要取证时打开 `localStorage['dsh-fastload.diagnostics'] = '1'`（或
  `window.__DSH_FASTLOAD_DIAGNOSTICS__ = true`）；原型 patch 还要叠加
  `dsh-fastload.debug`。关闭诊断不改变补页、空白自愈、错误恢复和两种预热。
- 安装位置回退：`sessionController.follow` 的 wrapper 优先装到 `cordis.original` 背后的原始
  服务上；宿主不再暴露该符号时退回公开对象，诊断记 `wrapper: 'public'`，并经
  `ctx.logger.warn` 提示一次，而不是静默装到一个可能不生效的影子对象上。正常宿主记
  `wrapper: 'original'`。
- 会话头索引：`session/list` 对未变化的会话文件直接复用上次解析出的 header，
  并把一次启动内的重复列表请求合成一次；索引写入 1.5 秒防抖、原子替换，
  文件大小或 mtime 变了自然失效。
- 首屏快照缓存：初始页按“会话 revision + 页窗口 + 裁剪配置”落盘（zstd）。
  命中时先发缓存页面，真实 `follow` 仍在后台构建，用 cursor 对齐后续事件；
  对不齐就丢弃缓存，绝不下发第二个 snapshot。只缓存**稳定页**：首帧还带着
  进行中的 assistant attempt 时不落盘，因为下一个 chunk 就会让这份快照作废。
  支持宿主永久删除通知且页缓存开启时，按确认删除的会话 ID 尽力移除所有可识别的首屏快照，阻止本进程迟到的写入；归档或临时释放不做删除。旧宿主、插件未运行、损坏或其他进程写入的缓存不保证被清理。
- 运行期小页：Agent 正在输出（`running`）时，初始页窗口收缩到
  `DSH_FASTLOAD_RUNNING_MAX_MESSAGES`（默认 24）条消息，并默认跳过页缓存
  （`DSH_FASTLOAD_RUNNING_PAGE_CACHE=0`）。工具密集的 turn 里 100 条消息可以是
  900 多条事件、数 MB 的首帧；正在输出时用户只看尾部，更早的历史由“加载更早”
  按原语义补回。turn 结束后的下一次打开自动恢复 100 条窗口。
- 运行期字节上限（可选，默认关闭）：消息窗口按条数算，工具/派发事件会随消息一起进来，
  24 条消息仍可能带回数百 KiB 的首帧（实测同一会话 239 条记录 / 451 KiB）。字节裁剪只能
  整组丢弃消息，窗口会随之变小；真机重放里最坏的 24 条窗口是 1806 KiB，而保留 4 条仍有
  558 KiB、保留 12 条 1034 KiB——窗口明显缩小，字节却仍远超预算。因此
  `DSH_FASTLOAD_RUNNING_MAX_BYTES` 默认 `0`（不裁），首屏窗口恒为 24 条；需要硬上限的环境
  可显式设成正数，切点仍在**消息边界**，并至少保留 `DSH_FASTLOAD_RUNNING_MIN_MESSAGES`
  （4）条最新消息，更早内容由“加载更早”补回。空闲打开不受影响，仍按 turn 语义裁切。
- 裁剪决策遥测：只写 `trim` 行时，一次运行期打开“没有 trim”无法区分两种情况——
  页面本来就小于预算，或者找不到可切的点。配置了正数预算时，每次运行期打开都会补一行
  `trim-skip sid=… at=message bytes=… records=… budget=… reason=…`，reason 为
  `under-budget` / `no-cut-point`，并计入诊断的 `trimSkips` 与 `lastTrimSkip`。
  预算关闭（默认）或空闲打开不写这一行，默认日志保持安静；`runningTrims` 只统计运行期
  预算真正做出的裁切。
- replay stream 剥离：首帧里 `assistant/message.data.stream` 被替换成 `[]`
  （不是删除键，客户端会直接迭代它）。transcript 从 `data.message` 渲染、
  用量从 `data.usage` 读，所以可见内容不变。

### 不做什么

- 未命中页缓存时不减少 Host 对完整日志的解码；命中时直接读快照、跳过建页。
  它减少的是 snapshot 字节、WebSocket 传输和 renderer 挂载量。
- 不改 transcript 布局、Markdown 渲染或滚动模型。
- 不删除历史；“加载更早”仍按原语义向前翻页。
- 后台补齐每个挂载的 transcript 最多一次，且只在视口偏短时触发；不是通用的
  自动翻页循环。运行期直接跳过：那一页是裁剪出来的尾部窗口，补页只会把它拉回原尺寸。

### 配置

| 环境变量 | 默认值 | 含义 |
|---|---:|---|
| `DSH_FASTLOAD_ENABLED` | `1` | 设为 `0` 只关闭 Host 端首屏改写与裁剪；Web 端一次后台补齐仍会运行。 |
| `DSH_FASTLOAD_FORCE` | `0` | 强制改写所有首屏，包括显式的小页。 |
| `DSH_FASTLOAD_MAX_MESSAGES` | `100` | 首屏消息上限。 |
| `DSH_FASTLOAD_RUNNING_MAX_MESSAGES` | `24` | Agent 正在输出时的首屏消息上限；只作用于初始页。设为与 `MAX_MESSAGES` 相同即关闭运行期收缩。该值不会超过 `MAX_MESSAGES`：把 `MAX_MESSAGES` 调到 24 以下时会同时压低运行期窗口，而不是把首屏放大。 |
| `DSH_FASTLOAD_RUNNING_MAX_BYTES` | `0` | Agent 正在输出时的首屏字节预算，由插件在消息边界裁切（Host 分页只能按 turn 切）。默认关闭：字节裁剪只能整组丢消息、会缩小首屏窗口；设为正值才启用，最小 32 KiB，与 `MAX_BYTES` 同时设置时取更小值。 |
| `DSH_FASTLOAD_RUNNING_MIN_MESSAGES` | `4` | 运行期字节裁剪至少保留的最新消息数；这些消息本身超预算时优先保留，直到 `HARD_CAP_BYTES`。 |
| `DSH_FASTLOAD_MIN_MESSAGES` | `40` | turnWindow 允许裁切前的最小消息数。 |
| `DSH_FASTLOAD_MIN_TURNS` | `2` | turnWindow 目标保留的尾部 turn 数；仍受 `maxMessages` 硬上限约束。 |
| `DSH_FASTLOAD_MAX_BYTES` | `0` | 软字节预算；`0` 表示不按字节裁。 |
| `DSH_FASTLOAD_HARD_CAP_BYTES` | `8388608` | 受保护 turn 超过该值时不再裁切。 |
| `DSH_FASTLOAD_SCAN_CACHE` | `1` | 会话头索引与列表 TTL memo；`0` 恢复每次全量读 header。 |
| `DSH_FASTLOAD_STRIP_STREAM` | `1` | 首帧剥离回放用的 `data.stream`。 |
| `DSH_FASTLOAD_PAGE_CACHE` | `1` | 持久化首屏快照。 |
| `DSH_FASTLOAD_RUNNING_PAGE_CACHE` | `0` | Agent 正在输出时是否仍读写页缓存。默认关闭：流式期写入的快照下一个 chunk 就作废，命中后也会被丢弃并整页重开。 |
| `DSH_FASTLOAD_IDLE_CACHE_REFRESH` | `0` | 空闲时用只读 follow（`activate: false`）预热页缓存；不写 session store、不改原始日志，构建前后校验 `revision`。 |
| `DSH_FASTLOAD_DEFER_LIVE_BUILD` | `1` | 页缓存命中后把真实 follow 延后最多 16 ms，让缓存首帧先绘制；默认开启。0.2.2-rc.1 的真实点击打开带 `activate=true`，点击路径实际不生效；只影响 `activate:false` 的被动请求（预热/恢复）。设为 `0` 关闭（见 `docs/design.md`）。 |
| `DSH_FASTLOAD_REWIND_AWARE` | `1` | 初始页被 `/rewind` 全部隐藏时向前扩一页。 |
| `DSH_FASTLOAD_SERVE_LOG` | `1` | 在缓存目录写 `serve.log`（每次 follow 一行，512 KiB 轮转）。 |
| `DSH_FASTLOAD_PAGE_CACHE_BYTES` | `100663296` | 页缓存总量上限（96 MiB，下限 1 MiB）。 |
| `DSH_FASTLOAD_PAGE_CACHE_FILES` | `400` | 页缓存文件数上限。 |
| `DSH_FASTLOAD_CACHE_DIR` | 空 | 缓存目录；空表示 `$DSH_HOME/cache/dsh-fastload`。 |
| `DSH_FASTLOAD_DEBUG` | `0` | 每次裁切写一条 DSH 日志。 |

运行期小页只改写初始页（无 `beforeSeq`/`throughSeq`）的请求，并且要求能读到
Session 的实时 Agent 状态：状态不是 `running`（含查询抛错）时保持 100 条窗口。
小页的 `turnWindow` 为 `{ minMessages: min(MIN_MESSAGES, RUNNING_MAX_MESSAGES), minTurns: 1 }`，
即短 turn 整段保留、长 turn 最多 24 条消息。页缓存默认同时跳过，因为缓存键里的
persistence revision 在流式期每帧都在变，命中后真实首帧的 `assistantStream.revision`
也几乎必然前进，结果要么未命中、要么命中即丢弃。实测数据见
`docs/research/streaming-open-latency.md`。一个 turn 可以超过任何消息窗口；显式配置
`RUNNING_MAX_BYTES` 时，运行期首屏还会在消息边界再裁一次，该预算只收缩不放大（与
`MAX_BYTES` 同设时取更小值），每次裁切写一条 `serve.log`（`at=message`、前后字节与记录数）。
默认不裁，窗口恒为 24 条。

延后默认开启，只有缓存确实命中、请求为初始页（无 `beforeSeq`/`throughSeq`）、
`activate !== true`、`assistantStream` 没有进行中的 attempt，且能确认 Agent 空闲时才生效。
同 session 新请求、abort 或 Agent 转忙都会取消尚未执行的延后；延后期间出错回退到原时序。
0.2.2-rc.1 的用户点击打开会传 `activate=true`，因此点击路径不会延后，实际只覆盖预热、恢复
等被动请求，且最多 16 ms。阶段 5 的 A/B 实测未发现真实 follow 与首帧绘制之间的可测竞争；
默认开启保留为随客户端时序复验的保守时序，设置 `DSH_FASTLOAD_DEFER_LIVE_BUILD=0` 即可
恢复阶段 3 的时序、字节和日志。

Web 端还有五个不进环境变量的开关；前两个极性相反，别写反：

- `localStorage['dsh-fastload.prewarm'] = '0'`（或
  `window.__DSH_FASTLOAD_PREWARM__ = false`）关闭会话悬停预测性预加载，**默认开启**。
- `localStorage['dsh-fastload.restore-prewarm'] = '1'`（或
  `window.__DSH_FASTLOAD_RESTORE_PREWARM__ = true`）开启启动预热，**默认关闭**。
  缺省、空值或任何非 `'1'` 的字符串都不会开启它。
- `localStorage['dsh-fastload.diagnostics'] = '1'`（或
  `window.__DSH_FASTLOAD_DIAGNOSTICS__ = true`）开启 Web 端诊断取证层，**默认关闭**。
  关闭时不遍历 React Fiber、不做深度对象快照、不保留错误日志数组、不包装
  `console.error`、不注册仅诊断用的轮询和延时器；补页、自愈、错误恢复与 P6/启动
  预热的行为和节奏常量都不变。原型 `instrument` 探针需要诊断与 `dsh-fastload.debug`
  同时开启。
- `localStorage['dsh-fastload.lazy-groups'] = '1'`（或
  `window.__DSH_FASTLOAD_LAZY_GROUPS__ = true`）开启“永久占位”折叠组懒挂载实验，
  **默认关闭**；只替换已完成折叠组里的 tool-call 占位。
- `localStorage['dsh-fastload.lazy-progressive'] = '1'`（或
  `window.__DSH_FASTLOAD_LAZY_PROGRESSIVE__ = true`）开启“渐进补挂”对照实验，
  **默认关闭**；两者同时开启时渐进模式优先。渐进模式在首帧后分片补回原生节点，
  本轮在 turn rail / 未加载历史场景实测出严重后台长任务，判定 **NO-GO**，仅保留作对照。

### 阶段 4 实验：折叠组懒挂载（默认关闭）

本分支带两个默认关闭的 Web 端实验，均只改 `conversation.chat.flow` entry 的
`component`，不新增槽位声明，也不改动会话日志、Host 协议或上游源码。

#### 永久占位（permanent，可作条件 GO 的实验）

把**已完成且折叠**的 process group 里的 `tool-call` 节点替换成纯文本占位，避免在
首屏为隐藏内容挂载完整工具视图；group 外层（标题、统计、展开按钮、滚动锚点）仍由
原生 `ChatGroupSeat` 渲染。

- 开关：`localStorage['dsh-fastload.lazy-groups'] = '1'`（或
  `window.__DSH_FASTLOAD_LAZY_GROUPS__ = true`），**默认关闭**。
- 只处理 `node.kind === 'tool-call'`、所属 process 已 foldable 且当前 `open=false`、
  `anchorSeq` 落在 `processStartSeq` 与 `answerAnchorSeq` 之间的节点；assistant-step、
  turn-process、运行中、交错输入、待审批、异常和被强制展开的组一律委托原生
  `renderSlot`。
- 占位文本来自 `node.data` 的有界递归提取（最多 4000 字符），目的是让折叠组内的
  文本仍留在 DOM 中；它不是原生折叠摘要的精确副本，可能包含折叠态不显示的原始
  参数，也可能漏掉摘要里的措辞。真实 `FindInPage` 已验证：结构性揭示通过，但活动
  匹配/高亮/滚动会丢失，且存在误报/漏报；不能作为 Ctrl+F 等价方案。
- 展开时占位立即换回完整原生节点，再折叠时重新变占位。该路径会卸载节点视图，
  节点内部的局部状态（如工具输出内的滚动位置、展开状态）不保证保留。
- 实测（DSH 0.2.2-rc.1、headless Chrome 157、warm host、standard/compact/detailed，
  normal/long 各 6 次交替 A/B）：normal 点击→首行 481.6 → 428.6 ms（−11.0%），
  DOM 8598 → 4888；long 265.9 → 237.0 ms（−10.9%），DOM 4114 → 2869。long 首行后
  会多出约 39 ms 的第二个 Long Task（settled 142.5 → 181.5 ms），总 Long Task 时间
  可能反而增加；详见 `docs/research/stage4-revisit.md`。

#### 渐进补挂（progressive，本轮 NO-GO）

首帧只给隐藏 tool-call 放占位，双 `requestAnimationFrame` 确认绘制后，用
`requestIdleCallback`（无则 `setTimeout 0`）按每片最多 4 个节点 / 约 5 ms 补回原生
`renderSlot`；Ctrl+F 捕获阶段先用 `flushSync` 全量补回，`beforematch` 兜底。

- 开关：`localStorage['dsh-fastload.lazy-progressive'] = '1'`（或
  `window.__DSH_FASTLOAD_LAZY_PROGRESSIVE__ = true`），**默认关闭**；同时开启永久
  模式时渐进模式优先。
- 首开收益与永久模式同量级，最终 DOM/文本/滚动与原生一致；normal 补挂约 0.8–0.9 s、
  long 约 0.13–0.19 s，首开补挂分片未见 >50 ms 长任务。
- 但 turn rail 跳转到未加载历史时，渐进模式总补挂 12.9 s、产生 93 个 69–110 ms
  Long Task；同一场景 stock 只有 1 个 781 ms 任务。按“后台长任务明显变差”判
  **NO-GO**，不作为可发布方案，仅保留代码与数据供复现。
- 实现依赖私有接口：读取 `ctx.slots.entries('conversation.chat.flow')` 的 entry 并
  临时替换 `entry.component`。安装前做能力检测，任何未知形状都不安装；卸载时
  仅当 `entry.component` 仍是本插件的 wrapper 才还原。该接口不在 DSH 公共 API
  承诺内，升级后可能失效，因此两个实验都默认关闭，也不建议作为默认行为发布。

### 卸载、禁用与回退

- 在 profile 中禁用或移除 `dsh-fastload` 后，插件的 disposer 会还原被包装的
  `sessionController.follow`、删除 `__dshFastload` 标记、停止空闲刷新计时器/监听/在飞构建、
  取消尚未执行的延后构建，并 flush 页缓存；DSH 回到 stock 行为。
- 页缓存与 `serve.log` 留在 `$DSH_HOME/cache/dsh-fastload`（或 `DSH_FASTLOAD_CACHE_DIR`）；
  它们不会被 stock 读取，可随时手动删除。插件从不修改会话日志、会话选择或正式 Session Store。
- 空闲刷新、启动预热、诊断、折叠组懒挂载、渐进补挂默认关闭；延后构建默认开启，但不会延后带 `activate=true` 的真实点击。环境变量非法时回退默认值。
  卸载或关闭开关不需要迁移数据。
- Web 端读取宿主 assembler 私有字段（`contexts` / `inputs` / `locationIndex` / `views` /
  `groups` / `viewDefinitions`）全部经同一个守卫读取器：字段缺失、getter 抛错、容器形状变化
  （Map 变成普通对象）都只记为降级，`console.warn` 每页提示一次，然后退回原生 transcript
  路径（不 nudge、不重建、不重激活），绝不把异常抛给宿主。正常路径的渲染与提示语序不变；
  降级状态挂在 `window.__DSH_FASTLOAD_CLIENT__.assemblerSurface` 上可查。实现与用例见
  [src/assembler-surface.js](src/assembler-surface.js) 与
  [test/assembler-surface.test.js](test/assembler-surface.test.js)。
- 私有接口与未知 DSH 版本的降级路径见 `AGENTS.md`「私有接口与能力检测」；完整集成/回归
  证据见 `docs/research/plugin-optimization-final-report.md`。

### 安装

- **DSH 桌面版：** 打开 **插件 → 添加插件**，输入 `dsh-fastload` 并确认。
  桌面版管理自己的 profile，不要用 CLI 安装到桌面 profile。
- **`dsh web` 或自定义 profile：** 运行
  `dsh plugin --profile web add dsh-fastload`，然后重启该 Host。
- **本地开发：** 克隆仓库、运行 `npm test`，再通过同一个“添加插件”对话框
  选择本地目录（或使用
  `dsh plugin --profile <profile> add <本地路径>`）。

包内自带 bundle patch，通过 profile 管理器安装时不需要额外 YAML。若要手工
写 profile overlay，把包安装到 profile 的 `node_modules`，然后在 profile
patch（或用 `--patch` 传入）中加入：

```yaml
- insert:
    - id: dsh-fastload
      name: 'dsh-fastload'
```

### 开发与验证

```bash
npm test
```

测试覆盖首屏判定、两 turn 下限、turn 边界裁切、硬上限回退，以及客户端契约
（被动预加载、启动预热的开关/取消/只读）。默认参数的
真实浏览器数据见 `docs/research/dsh-cdp-benchmark-results.md`。

## 实测依据

在 `session-cd3c83f5…`（冷启动 Host、干净 profile、相同可见文本 850 字符）上：

| 指标 | stock 500/50/2 | fastload 100/40/2 |
|---|---:|---:|
| wire 字节 | 3,424,190 | 872,394 |
| 点击 → 首个 transcript | 555.4 ms | 301.3 ms |
| DOM 节点 | 9,946 | 4,601 |
| transcript 锚点 | 486 | 168 |
| 长任务总耗时 | 310 ms | 161 ms |

更早的 100/40/1 结果（283.5 ms）故意**不用**作标题数据：它只渲染出 267 px、102 个可见字符的页面。完整矩阵见
`docs/research/dsh-long-session-first-open.md` 与
`docs/research/dsh-cdp-benchmark-results.md`，其中包括为什么字节上限只是回退方案。

2026-11-12 又在 `session-0ce06eba…`（15.4 MB 日志、2 个 turn、每 turn 84 步、
861 条事件）上做了 A/B。这个会话只有 2 个 turn，turn 窗口保护使它无法按字节
再裁小，因此它衡量的正是“页体积 + 首帧处理”这条路：

| 指标 | stock 500/50/2 | fastload 默认 |
|---|---:|---:|
| wire 字节 | 2,821,398 | 1,562,989（−44.6%） |
| `follow` → snapshot | 325 / 330 ms | 247 / 260 ms |
| 首屏行出现 | 950.8 / 1,055.6 ms | 839.5 / 951.0 ms |
| 可见文本 | 175 行 / 56,984 字符 | 完全一致 |
| `session/list` 构建 | 238.7 ms | 82.0 ms（有索引首调）、1.1–1.8 ms（TTL 命中） |
| 缓存页读取 | — | 16.9–17.7 ms（冷建页 583.5 ms） |

2026-11-12 的 rewind 会话 A/B（`session-6e1e17af…`，9 turn、首屏页 532 条事件，
整段落在两次 `/rewind` 的裁剪区间内；DSH 0.2.2-rc.1 + dsh-rewind-plugin 0.21.2，
无头 Chrome、每轮新开页面、清空页缓存后首轮为冷启动）：

| 指标 | 关闭 rewind 感知 | 默认（rewind 感知） |
|---|---:|---:|
| 首行出现 | 902 / 956 / 1,237 ms | 820 / 835 / 839 / 878 ms |
| “加载更早”补页 | 3/3 轮各 1 次（681–1,237 ms） | 0 次 |
| 点击前正文 | 空白（只剩胶囊） | 76 行可见 |
| 同机页缓存回放 | 18.0 ms，冷建首帧 144.0 ms | 19.8–28.2 ms，冷建首帧 181.7 ms |

扩页只在前一页与当前页 `seq` 正好接上时合并，且只往回补一页；页缓存命中后仍按
cursor / revision 校验并补发增量。

### 2026-11-14 运行期打开（Agent 正在输出）

用户点进一个正在流式输出的会话时，宿主 `follow` 本身只要 20–60 ms（`serve.log` 的
`open→live`），慢在 renderer 要 ingest 整页；页缓存命中反而要花 56–106 ms 解压 + 解析，
所以运行期默认跳过缓存。同一宿主进程（pid 4172）、同一前端构建，点击侧栏会话行到首行出现：

| 打开对象 | 首页规模 | 点击 → 首行 |
|---|---:|---:|
| 正在输出（running 24 条窗口，页缓存关） | —（未记录） | 105 / 118 / 119 / 109 / 176 ms |
| 已结束的重型会话（100 条窗口，页缓存命中） | 951 条记录 | 277 / 274 / 284 ms |

这是**跨会话**对照：running 那几次会话还在早期，页本来就更小；同一会话的开关 A/B
需要改环境变量并重启宿主，本轮没有做。后来补了同一会话上的运行期/空闲对照，见下文
“合并后端到端复核”。

同一会话（`session-0333c160…`，用真实日志重放宿主分页 + 本插件的 compact/strip/trim）
的首帧载荷：

| 请求 | 记录 | wire 字节 |
|---|---:|---:|
| 空闲默认 100/40/2 | 958 | 4.0 MiB |
| 运行期 24/24/1（阶段 9） | 239 | 451 KiB |
| + `RUNNING_MAX_BYTES` = 256 KiB（阶段 10，可选） | 141 | 232 KiB |

数字是 2026-11-14 17:00 左右的日志快照（会话仍在增长，重放会随之变化）。阶段 9 的
24 条窗口让首屏比空闲 100 条窗口小约 18×；阶段 10 的字节预算再小约 2×，但它默认关闭
（见上文“运行期字节上限”），下表两臂测的就是该预算开启时的收益。

#### 隔离实例 A/B（2026-11-14 17:40）

跨会话对照不够干净，另起了一个独立 DSH 实例（独立 `DSH_HOME`、随机端口、本地 mock
LLM），把真实重型会话日志和附件复制进去，在会话里跑一个 25 轮工具调用的 turn（每轮
结果 40 KB），两臂都 `cache=off`：

| 臂 | 首页载荷 | 点击 → 首帧（5 次） |
|---|---:|---|
| A：只有阶段 9 的 24 条窗口（`RUNNING_MAX_BYTES=0`） | 593–878 KB | 54 / 42 / 42 / 45 / 50 ms |
| B：阶段 10，256 KiB 字节裁剪 | 249–252 KB | 38 / 39 / 34 / 33 / 39 ms |

`serve.log` 里是同一会话：A 臂 `mode=running max=24 turns=24/1 cache=off`，B 臂每页都带
`trim … at=message bytes=593493->252011 records=137->34`。B 臂量测时 DOM 里已累计约 400 个
flowItem（此前整页打开过一次），A 臂只有 33 个，所以 B 的领先是个偏保守的下界。

两臂都只影响“点进正在输出的会话”这一条路径。阶段 10 的预算自 2026-11-16 起默认
关闭：它能把首屏压到约 250 KiB，但代价是窗口从 24 条缩到 4–12 条；对本机最坏页
（1806 KiB）来说，缩小窗口并不能换来“低于预算”，因此保留窗口、按需开启预算更划算。

#### 合并后端到端复核（2026-11-15，同一会话）

阶段 11 进 main（`bf9aba7`）后，在独立的第二个实例里用**同一条会话**
（`session-0333c160…`，单 turn、历史很大，当时日志 5.5 MB）做运行期与空闲对照：
先在会话里发一条要求长输出的 prompt 让 turn 持续流，再交替从侧栏点击它。

| 臂 | 首屏请求 | 点击 → 首次 DOM 插入 | long task | DOM items | 打开后分页请求 |
|---|---|---:|---:|---:|---:|
| 运行期（3 次） | `max=24 turns=24/1`，约 250 KiB | 34 / 45 / 37 ms | 62 / 54 / 52 ms | 12–15 | 0 |
| 空闲·冷开（383 records） | `max=100 turns=40/2` | 83 ms | 52 ms | 82 | 0 |
| 空闲·页缓存命中 | 同上，`hit` 在 open 后 +13 ms | 79 ms | 51 ms | 82 | 0 |

运行期每次 `serve.log` 都记 `mode=running cache=off` 并带一行
`trim … bytes=999288->249822 records=120->30`；客户端诊断 `runningSkips=3`、
`loads=0`，且打开后的 `scrollHeight` 恰好等于视口高度 726——正是过去触发自动补页的
条件，现在被守卫拦下。早期那两次合计 5.2–5.7 MiB 的分页请求随之消失，“打开很快、
一秒后卡一下”的感知也没有了。运行期首行反而比空闲更快，因为首屏只发尾部约
250 KiB 的窗口。

逐项评估、未实施项的原因和上游改造方案见
`docs/research/dsh-first-open-p1-p8-assessment.md`。

## 我的其他 DSH 项目

长会话首屏瘦身只是 DSH 的一小块。下面这些插件也都由我维护，按需取用。

- **[dsh-better-choice](https://github.com/TLEWA/dsh-better-choice)** —— `ask_user_question` 增强：右键选项补备注，选之前先拿同一份上下文旁问模型一句。
- **[dsh-if](https://github.com/TLEWA/dsh-if)** —— `/if` 命令：让模型结合上文判断条件，成立才把下面的指令作为用户消息发出。
- **[dsh-opencode-go-router](https://github.com/TLEWA/dsh-opencode-go-router)** —— 上下文折叠或系统提示被重写后轮换 OpenCode Go 路由，少丢一点提示缓存。
- **[dsh-sidebar-organizer](https://github.com/TLEWA/dsh-sidebar-organizer)** —— 七区域布局整理器：侧栏、侧栏底部、对话标签、输入框、会话头部、右侧栏、设置导航都能长按拖拽排序，面板可以收进「更多」再拖回来。
- **[dsh-sidebar-row-menu](https://github.com/TLEWA/dsh-sidebar-row-menu)** —— 侧栏行右键菜单：工作区行、会话行与会话正文各有自己的右键菜单，含「打开方式」「更多操作」二级菜单。
- **[dsh-utf8-output](https://github.com/TLEWA/dsh-utf8-output)** —— 修复 Windows 下 DSH 子进程 GBK/CP936/GB18030 输出乱码。
- **[dsh-ptc-noargs](https://github.com/TLEWA/dsh-ptc-noargs)** —— 修复 PTC `run_code` 中无参工具调用被拒绝的问题：把省略或 `undefined` 的首参归一化为 `{}`。
- **[dsh-ps51-guard](https://github.com/TLEWA/dsh-ps51-guard)** —— 通过 `ops_bash` 调用的 Windows PowerShell 5.1 护栏：UTF-16LE 传输保护、兼容改写与执行结果归一化（脚手架阶段）。
- **[dsh-image-formats](https://github.com/TLEWA/dsh-image-formats)** —— `read_image` 与 composer 的 AVIF/TIFF/SVG 支持：自动转 PNG 后交给现有附件通道。

## 许可证

MIT.

## Codex PR 审阅

本仓采用[中心 CI](https://github.com/TLEWA/dsh-plugin-ci)的 v1 公共审阅规则，实际规则保存在 AGENTS.md。云端 Codex 审阅 PR 及新提交，维护者保留最终批准权，合并按当前生效的维护流程执行；审阅结论必须对应最新提交。审阅消耗订阅用量，漏触发时可用 `@codex review` 补审。
