# 更新日志 / Changelog

## 1.8.2 — 修复切换 AI 时的"假死"与页面劫持

**现象**：切到 Gemini 后面板长时间停在旧站（走代理访问 Google 首包要 5~11 秒），
看起来像没切过去；中途再切 DeepSeek/ChatGPT 后，前一次 Gemini 的慢速重定向链
晚到时把面板劫走，表现为"页面乱跳、DeepSeek 也切不过去"。

**修复**：切换时先 `webNavigation.stop(STOP_ALL)` 停掉在途导航、载入 `about:blank`
清空面板，再导航到目标站点——切换瞬间面板变白（明确反馈已动手），同时取消慢导航，
杜绝晚到重定向劫走新页面。另把 `loadURI` 的 nsIURI 形式提为首选（字符串形式在
Zotero 10.0.10 必抛 TypeError，之前每次切换都在日志里报错）。

## 1.8.1 — 插件图标更换为蓝色星芒

- 侧边栏图标与插件管理器图标全部换成蓝色描边四角星 + 右上角加号（透明底 SVG），
  替换原来的紫色气泡方块；20px（侧栏）/ 48 / 96px（插件图标）三档同步。

## 1.8.0 — 新增 Gemini + 文案精简

**新增 Gemini 服务**
- `gemini.google.com`：输入框为 Quill 富文本（`rich-textarea .ql-editor`），发送按钮
  `button.send-button`，优先回车发送；SPA 路由、不整页跳转，可正常等待确认。
- 登录走 Google 账号（`accounts.google.com` 已在剥离名单内）；会话 cookie 检测
  `__Secure-1PSID / SAPISID / SID` 等（`.google.com` 域）。
- 图标取自官方星芒 logo（蓝紫红渐变 SVG，明暗主题同图），16/20px 各两份。
- 设置页 provider 下拉与标题栏下拉菜单均新增 Gemini（后者按配置表自动生成）。

**文案精简**（去掉不必要的提示与解释）
- 「已发送到对话框」→「已发送」；「没找到 AI 输入框（可能未登录或页面还没加载完）」→
  「未找到输入框」；「内容已复制，去侧边栏输入框 Ctrl+V 粘贴即可」→「已复制，请到侧边栏粘贴」等，
  中英两份字符串表全部缩短；右键菜单、PDF 状态提示同步精简。
- 条目快捷提问模板精简：「请阅读并总结…分条输出：1)…2)…」→「请用中文分条总结：研究问题、方法、主要结论、创新点、局限」。

## 1.7.7 — 登录排查：修正被清洗坏的 UA + 挑战页取证

**排查结论**：邮箱登录（`chatgpt.com/auth/login_with`）本身是通的，但它一定会跳到
`auth.openai.com/oauth/authorize`，而该域名会先返回 **403 + "Just a moment..."**
（Cloudflare 托管挑战），十几秒后才放行。同一个网络下用真实 Chrome 访问同一页面
是 200、无挑战，说明触发点在于内嵌浏览器的指纹/UA。日志里实测这次 QQ 邮箱登录：
`403 → 18s 后 302 → email-verification`，最后 `callback/openai?code=…` 登录成功。

**修复**：`zscPlainUA()` 之前把 Zotero 的 `Zotero/10.0.10` 后缀删掉就完事了，剩下
`Mozilla/5.0 (…) Gecko/20100101` —— **真实浏览器不会发这种 UA**（Firefox 必有
`Firefox/x`，Chrome 必有 `Chrome/x`），Cloudflare 的浏览器完整性检查会把它当脚本客户端。
现在新增 `zscNormalizeUA()`：缺产品标识时按 `rv:` 补回 `Firefox/<版本>`；自定义 UA
pref 也走同一套规范化。

**取证**：
- `UA-SENT <host> | <实际发出去的 UA>`（每次运行最多 5 条，只记文档请求）——
  区分"UA 没设上"与"设上了仍被拦"
- `UA=… readback=ok` —— 确认 customUserAgent 真落到 browsingContext 上
- `CF-CHALLENGE title=… url=…` —— 面板停在人机校验页时单独记一条

## 1.7.6 — 去掉「显示/隐藏侧边栏 (Ctrl+Shift+S)」的悬浮提示

**现象**：鼠标停在侧边栏面板上（"AI 侧边栏"标题那一带）会弹出
「显示/隐藏侧边栏 Ctrl+Shift+S」的黑气泡，一直去不掉。

**做法**：不去猜它挂在哪，直接按文案拦：
- 新增 `zscIsSidebarToggleTip()`：只认「显示/隐藏…侧边栏(窗格)」
  「开/合…窗格」「Show/Hide Sidebar」这一类，别的提示不动
- 启动时扫一遍文档，把已经挂上的匹配提示摘掉
  （`zscStripSidebarTooltips`，并在 1.5s / 4s 各补扫一次，覆盖后渲染出来的节点）
- 再加一道 `mouseover` 捕获监听：鼠标一进元素就摘属性。
  Zotero 的气泡要等鼠标停 500ms 才弹，所以它根本没机会出现
- 顺手取证：把侧边栏里所有带提示的节点记进 `zsc_debug.log`
  （`tooltip owner: ...`，去重最多 30 条），万一还有别的怪气泡，
  一看日志就知道挂在哪
- 日志关键字：`strip tooltip: <attr>=<文案> @<tag#id.class>`

## 1.7.5 — DeepSeek 发送：真实键盘事件 + 发送后回读自愈

**现象**：手动在 DeepSeek 里打字按回车正常，插件"直接发送"却没反应。

**根因**：插件模拟的回车是合成事件（`isTrusted=false`），DeepSeek 的发送
处理不认它；发送按钮又是按位置启发式认出来的，一旦认错页面毫无反应，
消息就静静躺在输入框里。

**修法**：
- **发送后自动回读**：派发发送动作 2.5 秒后，用一次独立注入读输入框——
  空了 = 真发出去了；还有字 = 没发出去，自动补救
- **补救第一优先用真实键盘事件**：Zotero 是特权代码，从父进程经
  `windowUtils.sendKeyEvent` 发出的回车与物理按键同级（isTrusted=true），
  和手按回车走同一条路；还不行再在页内补一发合成回车兜底
- **文字注入避开 PDF 流程**：PDF 正在附加时文字注入先等它结束（最多 24 秒），
  修复"提示语先被发送、PDF 卡片还没就位被一起清掉"的竞争
  （日志表现为 ATTACHED_UNCHECKED）
- 判定收紧：只有回读到"输入框已空"或页面跳转才报"已发送"，
  补救后仍然失败会如实提示，不再硬说成功
- 新日志标记：`trusted enter dispatched/failed`、`VERIFY_EMPTY`、
  `VERIFY_LEN n`、`VERIFY_RETRY SENT/STILL`

## 1.7.4 — 侧边栏图标固定为中性气泡

- 右侧图标条上的那一格不再跟随 AI 换 logo，固定用中性紫色气泡图标
  （`ai-20.svg`）——一排 Zotero 原生彩色小图标里插服务 logo 会显得突兀，
  而且每切一次 AI 就变一次，视觉上不稳定
- 面板标题栏的 AI 选择按钮仍然显示当前服务的 logo（鲸鱼 / 结形），
  这是"当前在用哪家"的主要指示

## 1.7.3 — 界面去品牌化：文案中性 + 全新插件图标

- **划词按钮改名**：「发送到 ChatGPT」→「**发送到对话框**」——插件现在支持两家 AI，
  按钮不该替你决定发给谁；英文版同步改为 "Send to sidebar"
- **插件图标换新**：插件管理器 / 设置页里的小鲸鱼换成了中性的
  靛紫渐变对话气泡 + AI 星芒（`ai-48/96.svg`），不再偏向任何一家服务
- **侧边栏图标跟随 AI 更可靠**：以前只有"会话内手动切换"才会刷新，
  重启 Zotero / 重开窗口后侧边栏图标会退回注册时的静态图标；
  现在 section 注册时直接用当前服务的图标，且每次 section 重建
  （重启、切标签页）都会把侧边栏、标题栏图标刷成当前 AI 的 logo
- 面板内所有写死「ChatGPT」的提示文案（打开侧边栏、右键菜单、
  登录 / 加载 / PDF 发送进度等约 30 条）全部中性化为「AI 侧边栏」；
  保底标签页的标题也改为当前服务名
- 附带 1.7.2 的 DeepSeek 发送修复（见下条）

## 1.7.2 — 修复 DeepSeek 模式下发送失效

**现象**：DeepSeek 模式下点发送，文字已经进了输入框，但状态栏报"发送失败"，
内容还会被复制到剪贴板；PDF 附件上传成功后同样卡在最后一步。

**根因**：DeepSeek 在首页发出第一条消息时会整页跳到 `/a/chat/s/...`，
页面 window global 一换，Zotero 用来注入脚本的 translator actor 就被销毁。
原来的发送逻辑派发回车后还要 `await sleep(500)` 再检查输入框清空，
这个 await 正好跨在页面跳转上，于是 `translate()` 以
`Actor 'Translation' destroyed before query 'translate' was resolved` 被 reject，
被插件当成"没发出去"。

**修法**：
- DeepSeek 走"派发即返回"：点按钮或派发回车后立刻 return，不再 await。
  是否真发出去改由父进程看 URL 是否跳到会话页来确认
- 发送按钮不再只靠 aria-label 猜：新增位置启发式——在输入框附近容器里找
  "最靠右下、尺寸像图标按钮"的那个，并硬性限定在输入框中线右侧，
  把左侧的「深度思考 / 联网搜索 / 上传」开关挡在外面
- 输入框查找加了可见性过滤，隐藏的 textarea 不会再被误选
- 日志新增 `SEND_BTN` / `DISPATCHED_BUTTON|ENTER` / `NAVIGATED_AFTER_SEND`，
  下次再出问题一看日志就知道卡在哪一步
- 顺带修好了 1.7.1 在 DeepSeek 下 `TRY_ENTER` 之后必然报错的老问题

## 1.7.1 — AI 选择改成图标下拉菜单

- **面板标题栏新增 AI 选择按钮**：按钮图标就是当前服务的 logo（ChatGPT 结形 / DeepSeek 小鲸鱼），
  点一下弹出带图标的下拉菜单，点哪个就切哪个，切换后侧边栏立刻载入对应站点，不用重启
- 侧栏图标条、面板标题图标会跟着当前服务自动换（鲸鱼 ↔ 结形），一眼能看出在用哪家
- 设置面板里的「AI 服务」由单选按钮改成下拉框，和标题栏按钮双向同步
- 新增 8 个服务图标：`openai-16/20`、`deepseek-16/20`（含深色主题浅色版）
- 修正少量遗留的 ChatGPT 专属文案（提示气泡标题改成当前服务名）

## 1.7.0 — 支持 DeepSeek，一个插件两家通用

- **新增 DeepSeek 支持**：设置里多出「AI 服务」单选项（ChatGPT / DeepSeek），
  切换后侧边栏自动载入对应站点，不用重启
- 两家的差异（网址、登录域名、输入框与发送按钮选择器、发送方式）抽成
  `ZSC_PROVIDERS` 配置表，页面注入脚本按配置动态生成，只维护一份代码
- DeepSeek 的输入框是普通 `textarea#chat-input` 但被 React 接管，写入走
  原生 setter + `input` 事件；发送优先用回车（原生 Enter 发送），
  按钮只认能明确识别的，避免误点「深度思考 / 联网搜索」开关
- 「自定义网址」输入框移除，改为服务选择（网址随服务固定），避免切换服务后
  网址残留在另一家上导致白屏
- 插件更名为 **Zotero AI Sidebar**（addon id 不变，老用户可原地升级）

## 1.6.2 — 支持自动更新

- 新增 `build.py`：一键打包 xpi 并生成 Zotero 自动更新用的 `update.json`
- `manifest.json` 的 `update_url` 指向本仓库的 `update.json`
  （原值指向一个不存在的地址，导致自动更新实际不可用）
- 新增 `build.bat`：Windows 下双击即可填用户名出包
- 新增 `CHANGELOG.md`、`.gitignore`

> 从本版起，Zotero 会定期检查 `update_url` 并在有新版本时提示更新。

## 1.6.1 — 修复字体缩放不生效

**问题**：点 A− / A+ 完全没反应。

**根因**：`Zotero.Prefs.set()` 在该 pref 尚不存在时只接受布尔 / 字符串 / **整数**，
浮点数会直接抛 `Invalid preference value`。缩放值以 `0.85` 这样的浮点存储，
于是每次点击都在写偏好那一步抛异常，缩放永远停在默认 85%。

**修复**：

- 缩放改为存储**整数百分比** `zoomPercent`（默认 85），读取时兼容旧版浮点值
- 若 Zotero 插件 API 仍拒绝写入，兜底直接写 `Services.prefs`（已处理 Zotero
  在插件 key 前附加的 `extensions.zotero.` 前缀）
- 缩放应用改为**三条通道依次尝试**：`browsingContext` → `docShell` → 元素属性，
  并**读回校验**。Zotero 10 的 `browser-custom-element` 未必实现 `fullZoom`，
  原写法可能只是加了个静默失效的属性。真不生效时状态行会提示「缩放未生效」
- 默认配置 `prefs.js` 同步改为整数百分比

## 1.6.0 — 新增字体缩放调节

- **面板标题栏 A− / A+ 按钮**（纸飞机左侧）：每点一次 ±10%，即时生效，
  不弹系统小窗，只在面板底部小字显示当前值（如「缩放 90%」）
- 缩放范围放宽到 **50%–200%**（原上限 180%），新值会被记住，重启 Zotero 后保持
- 对「在标签页中打开 ChatGPT」的窗口同样生效
- **设置面板新增缩放控件**：`A− | 85% | A+ | 重置`，百分比实时跟随
- 新增 A− / A+ 图标（浅色 / 深色两套），中英文 tooltip 补齐

> 当前是**整页缩放**（fullZoom），布局会随字号一起缩放，不会挤变形。

## 1.5.5 — 精简提示文案

- 「PDF 已放进 ChatGPT 输入框（论文页保持不动），等文件卡片出现后按回车发送」
  → **「PDF 已放进输入框，按回车发送」**
- 未确认成功时的兜底提示同步缩短，英文版一并精简

## 1.5.4 — 修复 PDF 发送失败（重要）

**问题**：点纸飞机发 PDF，提示「没能把文件放进输入框（路径已复制）」。
日志显示文件读取成功、分片全部送达（`CHUNK 3/3`），但拼接时报错。

**根因**：拼接 PDF 字节时使用了**页面 window 的 `Uint8Array`**。Zotero 10.0.6
换用新 Gecko 内核后，**禁止沙箱代码跨 Xray 逐字节读写其他域的 TypedArray**：

```
JOIN_ERR: Accessing TypedArray data over Xrays is slow, and forbidden...
```

结果是 3 片数据都到了却拼不出缓冲区（`ATTACH_NO_BYTES`）。这是 Zotero 升级
触发的兼容性问题，与网络、操作无关。

**修复**：`ZSC_JOIN_CHUNKS` 与 `ZSC_LOOKS_PDF` 两处改用**沙箱自身的
`Uint8Array`**（同域访问不受限制），页面域的仅作兜底。
