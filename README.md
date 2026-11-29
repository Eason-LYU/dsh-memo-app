# 小蓝 · 手机端 AI 伴侣（PWA）

把桌面端 AI 助手的「人格 + 规则 + 记忆」搬到手机上，做成一个能添加到主屏幕的网页 App。
没有后台服务器：**前端挂 GitHub Pages，数据挂你自己的私有仓库**，两端靠 GitHub 同步。

> 当前版本 **1.65**（2026-11-29）。

---

## 它现在能做什么

**聊天**
- 流式输出、可折叠的思考过程、Markdown + KaTeX 公式（公式里的 `%` 会自动转义）
- 模型切换（`deepseek-flash` / 更强的推理档）、思考深度、联网开关

**输入**
- 图片直传（长图可选手动切 2–3 段，帮你看清小字）
- PDF / Word / Excel / PPT：上传到 DeepSeek 的 Files API 解析，**图表会被单独裁出来给模型看**
- 语音：录音 → 16k 单声道 WAV → DeepSeek ASR 转文字（iOS 主屏幕模式下也能用）
- 语音识别结果可选再过一遍纠错，专修术语和数字

**联网与文件**
- 搜索、读链接由服务端完成（`deepseek_web_search` / `deepseek_read_url`），不需要客户端来回搬运

**记忆**
- 每天的手机笔记、跨天成立的长期事实、更早事情的索引、电脑端插件清单，都会在对话时自动带上
- 模型可以用 `memory_search` 翻历史、`memory_write` 记当天结论、`memory_note` 记长期事实
- 「记忆 → 长期记忆」里可以直接看和改，写错了能自己删

**稳定性**
- 断流保留：切后台或网络断了，已生成的部分不会消失，气泡下有「继续写 / 重试」
- 渲染兜底：渲染结果比原文少 30% 以上时自动退回纯文本，宁可难看也不丢字
- 历史规范化：自动修掉「assistant 连续出现」「开头不是 user」这类会让接口 400 的结构
- 离线：外壳与渲染库预缓存；写的笔记进本地队列，联网自动补传
- 诊断：应用内 400 条环形日志，一键上传到私有仓，电脑端可直接读

---

## 架构

```
┌──────────────┐  读 pack/*.md（只读）   ┌─────────────────┐
│  手机 PWA     │ ◄────────────────────── │ dsh-memo-app     │ 公开：页面/脚本（Pages）
│  (GitHub     │                         │                  │
│   Pages)     │  写 phone/*.md（追加）   └─────────────────┘
│              │ ──────────────────────► ┌─────────────────┐
└──────────────┘                         │ dsh-memo-data    │ 私有：记忆包
        ▲                                 │  pack/ phone/    │
        │      每小时 / 开机后 2 分钟       └─────────────────┘
        │                                          ▲
   ┌────┴──────────────────────────────────────────┴────┐
   │ 电脑端：node tools/memo.mjs sync                    │
   │ 读本地记忆 → 生成 pack → 推仓库 → 拉手机笔记 → 回灌  │
   └────────────────────────────────────────────────────┘
```

两个仓的原因：页面要公开才能用免费的 Pages；记忆是私人的，必须放私有仓。

---

## 10 分钟部署

### 1. Fork 这个仓库
- Settings → Pages → Source 选 `main` / 根目录
- 地址形如 `https://你的用户名.github.io/仓库名/`

### 2. 建私有数据仓
新建 **私有** 仓库，例如 `dsh-memo-data`，不用放任何文件。

### 3. 建 Fine-grained PAT
GitHub → Settings → Developer settings → Personal access tokens → Fine-grained：
- Repository access：只选上面两个仓
- 权限：`Contents: Read and write`（数据仓必需）、`Pages: Read and write`（想让脚本自动开 Pages 时）

### 4. 初始化
```bash
git clone https://github.com/你的用户名/仓库名.git
cd 仓库名
cp tools/config.example.json tools/config.json   # 填 repo / appRepo / workspace
echo "github_pat_xxx" > token.txt                # 或设环境变量 MEMO_GH_TOKEN
node tools/setup.mjs
```
`workspace` 填 `~/.dsh/memory/workspaces/` 下的目录名（形如 `--C--Users-you--`）。

### 5. 手机安装
1. iPhone 用 **Safari** 打开 Pages 地址
2. 分享 → **添加到主屏幕**
3. 打开 App → 设置 → 填 API Key、数据仓、分支、PAT、包目录
4. 保存并同步，看到「记忆 xx KB」就通了

> 只有 Safari 的「添加到主屏幕」能全屏独立运行；Chrome / 微信内置浏览器加的还是带地址栏的网页。

---

## 记忆怎么流动

| 层 | 文件 | 谁写 | 什么时候 |
|---|---|---|---|
| 当天笔记 | `pack/phone/YYYY-MM-DD.md` | 手机 | 每轮回答后自动写一行 |
| 长期事实 | `pack/phone/durable.md` | 手机 | 你说「记住」/ 每天首次打开自动升格 / 手动改 |
| 更早索引 | `pack/earlier.md` | 电脑 | 同步时把 7 天前的日志压成一行一条 |
| 记忆包 | `pack/*.md` | 电脑 | 同步时重新生成（人格/规则/风格/近况/摘要/技能/环境） |

- 手机 → 仓库：即时
- 仓库 → 电脑：计划任务，登录后 2 分钟起每小时（`run-sync-hidden.vbs` 静默执行）
- 电脑 → 仓库 → 手机：App 启动时拉一次

Windows 计划任务示例：
```powershell
$act = New-ScheduledTaskAction -Execute "wscript.exe" -Argument '"你的路径\run-sync-hidden.vbs"'
$trg = New-ScheduledTaskTrigger -AtLogOn
$trg.Repetition = (New-ScheduledTaskTrigger -Once -At (Get-Date) -RepetitionInterval (New-TimeSpan -Hours 1)).Repetition
Register-ScheduledTask -TaskName "dsh-memo-sync" -Action $act -Trigger $trg
```

---

## 排障

**回答显示到一半没了 / 只剩尾巴**
渲染兜底会退回纯文本；看日志有没有 `render.fallback`（渲染丢了字，已兜住）或 `render.shrink`（内容本身变短）。

**报 `an assistant message must follow a user message`**
历史结构被断流打断过。1.64 起会自动规范化；若仍出现，看 `history.build {raw,fixed}`。

**语音第二次按没反应**
确认设置里「语音引擎」是 `DeepSeek ASR`，不是系统听写（系统听写在 iOS 主屏幕模式下常直接 `aborted`）。

**没网能看历史吗**
能。发消息不行（模型在云端）。

**怎么把日志给维护者**
设置 → 查看日志 → 上传给阿蓝，会写到数据仓 `pack/phone/logs/`。

---

## 安全

- **不要提交** `token.txt`、`tools/config.json`、`.memo-state.json`、`pack-out/`（`.gitignore` 已排除）
- PAT 只给两个仓的最小权限
- App 是纯静态页面，API Key 与 PAT 只存在手机 localStorage，不上传
- 数据仓务必 **Private**

---

## 目录

```
index.html            单文件 App
sw.js                 Service Worker（离线外壳）
manifest.webmanifest  PWA 清单
stickers.json         表情清单
vendor/               marked / DOMPurify / KaTeX / PDF.js（自托管，不走 CDN）
tools/
  memo.mjs            记忆包生成 / 拉取 / 推送
  setup.mjs           一键初始化
  check.mjs           仓库连通性检查
  pushsrc.mjs         源码备份到数据仓
```

---

## 版本

版本号形如 `1.65`，页面标题副行显示，设置页底部也有。改动记录见 [CHANGELOG.md](CHANGELOG.md)。

## License

代码 MIT；`vendor/` 与表情素材遵循各自上游许可（表情素材版权归原作者，请勿商用）。
