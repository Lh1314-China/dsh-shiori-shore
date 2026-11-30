# 汐岸 · dsh-shiori-shore

版本 0.3.2 · MIT

把 B 站常用操作注册成 DSH 工具的插件：搜索、观看、互动、直播、私信、本地账本，一共 61 个工具。插件自带一个 Python MCP 服务端，DSH 启动时把它拉起来，再把工具动态注册成 `shore_*`。

## 它能做什么

- 看：搜视频、读评论/字幕/弹幕、取视频详情、抽视频画面、看用户与收藏夹、看首页推荐与关注动态、看榜单与热搜。
- 写：点赞、投币、收藏、关注/拉黑、发评论或回复（可带一张图）、在 UP 主邀请楼里回复、发纯文本动态。
- 直播：查直播间、看直播热门、读弹幕、蹲一段时间收新弹幕、发一条弹幕。
- 私信与通知：发私信、读会话、看未读、看 @ 与回复通知、把私信/AT/回复揉成统一收件箱、标记已读。
- 本地账本：写报告并回解析成 `history.jsonl`、判重表、归档、`memory.jsonl`、日记、一句话状态、设置读写。
- 可选的新消息唤醒：每 N 秒读一次**本地**收件箱队列，有事件才往指定会话投一条摘要；没事件就静默。

### 工具

#### 登录与凭据

| 工具 | 做什么 |
| --- | --- |
| `shore_login` | 生成 B 站登录二维码（PNG，返回本地路径）供扫码 |
| `shore_login_check` | 查扫码状态：`waiting` / `scanning` / `done` / `expired` |
| `shore_check_credential` | 查当前登录凭证是否有效 |

#### 看（只读）

| 工具 | 做什么 |
| --- | --- |
| `shore_search` | 搜 B 站视频：标题、BV 号、播放量、UP、时长 |
| `shore_comments` | 取视频评论，可按热度或时间排序 |
| `shore_circle_scan` | 只扫 UP 主本人发出的一级邀请评论，不发任何评论 |
| `shore_subtitle` | 取视频 AI 字幕全文 |
| `shore_danmaku` | 取视频弹幕 |
| `shore_video_info` | 取视频详细信息 |
| `shore_frames` | 用 ffmpeg 抽 1–5 帧存成 jpg，返回本地路径 |
| `shore_crawl` | 按关键词批量搜视频，并抓每个视频的评论与字幕 |
| `shore_video_zones` | 列常用分区 ID（上传选 tid 时用） |
| `shore_hot_videos` | 当前热门视频列表 |
| `shore_hot_buzzwords` | 热搜词；`source=hot` 实时热搜，`lexicon` 旧热词图鉴 |
| `shore_weekly_hot` | 每周必看；`week=0` 取期数目录，`week>0` 取该期视频 |
| `shore_rank` | 各分区排行榜 |
| `shore_user_info` | 用户详细信息 |
| `shore_user_videos` | 用户的投稿视频列表 |
| `shore_favorite_lists` | 收藏夹列表（`uid=0` 表示当前登录账号） |
| `shore_favorite_content` | 收藏夹内的视频列表 |
| `shore_feed` | 首页推荐流（登录态；拿不到退回热门，返回里 `source` 说明走了哪条路） |
| `shore_dynamic_feed` | 关注动态：关注的人最近发了什么 |

#### 写（互动与发布）

| 工具 | 做什么 |
| --- | --- |
| `shore_like` | 点赞 / 取消点赞视频 |
| `shore_fav` | 收藏 / 取消收藏；不给 `media_id` 就进默认收藏夹 |
| `shore_coin` | 给视频投币（每支最多 2 枚） |
| `shore_follow` | 关注 / 取关 / 拉黑 / 取消拉黑 |
| `shore_reply` | 在视频下发评论或回复某条评论，可带一张本地 jpg/png/webp |
| `shore_circle_reply` | 只回复 UP 主邀请评论的楼中楼（工具内硬闸） |
| `shore_send_dynamic` | 发布纯文本动态（带图与定时会明确报错） |
| `shore_send_opus` | 图文 Opus：本版明确未实现（P2） |
| `shore_upload_video` | 上传视频：本版明确未实现（P2） |
| `shore_upload_video_multi` | 上传多 P 视频：本版明确未实现（P2） |

#### 直播

| 工具 | 做什么 |
| --- | --- |
| `shore_live_room` | 看直播间：在不在播、标题、主播、分区、人气 |
| `shore_live_hot` | 当前直播热门房间 |
| `shore_live_chat` | 读直播间最近的弹幕（只读，不发） |
| `shore_live_listen` | 在直播间蹲 N 秒，只收这期间的新弹幕 |
| `shore_live_send_danmaku` | 发一条弹幕（普通用户单条上限 20 字） |

#### 私信与通知

| 工具 | 做什么 |
| --- | --- |
| `shore_send_message` | 给显式指定的 `receiver_uid` 发私信 |
| `shore_unread_messages` | 未读数：私信、@、回复、点赞 |
| `shore_dm_inbox` | 读「指定用户 ↔ 本号」的私信内容；不给 uid 读最新会话 |
| `shore_dm_threads` | 私信会话列表：谁最近找过我、未读数、最后一句 |
| `shore_received_replies` | 最近收到的评论回复通知 |
| `shore_received_at_and_likes` | 最近收到的 @ 与点赞通知 |
| `shore_guard_scan` | 一次拿回「谁 @ 了我」+「我视频下的新评论」 |
| `shore_inbox` | 私信 + AT + 回复揉成一条时间线，倒序 |
| `shore_inbox_pending` | 取监听队列里还没投递的事件；`mark=true` 推进游标 |
| `shore_inbox_ack` | 把指定几条标记成已读 / 已忽略 |
| `shore_dm_autoreply` | 自动回复专用发送口，带暂停/安静时段/黑名单/频率/去重闸门 |

#### 监听

| 工具 | 做什么 |
| --- | --- |
| `shore_listen_set` | 改监听配置：`enabled` / `types` / `interval` / `auto_reply` / `pause` / 安静时段等 |
| `shore_listen_status` | 监听状态：是否活着、心跳多久前、队列积压、当前配置 |

#### 本地账本与设置

| 工具 | 做什么 |
| --- | --- |
| `shore_report_save` | 把本轮 Markdown 报告写到 `out/<今天>.md`，并回解析进 `history.jsonl` |
| `shore_report_harvest` | 把某天的报告回解析成 `history.jsonl`（不传日期就是今天） |
| `shore_seen_read` | 读判重表 `seen.md` 尾部 |
| `shore_seen_append` | 往判重表追加一行 |
| `shore_archive_append` | 往归档 `out/<YYYY-MM>.md` 追加记录 |
| `shore_memory_append` | 往 `memory.jsonl` 追加一条值得跨天记住的观察 |
| `shore_memory_read` | 读回最近 N 条记忆 |
| `shore_diary_write` | 把当天日记整份写到 `diary/<今天>.md`（覆盖写，一天一篇） |
| `shore_say` | 留一句「鱼说的话」（≤50 字，覆盖上一句） |
| `shore_setting_get` | 读当前设置 |
| `shore_setting_set` | 改一个设置；会改自动行为的键必须传 `confirm=true` |

## 装之前要知道

- **需要 B 站登录凭证。** 先调 `shore_login` 扫码，或用 `shore_login_check` 确认；凭证默认写到 `<dataDir>/bili_credential.json`，也认环境变量 `BILI_CRED_FILE`。没有登录时，多数接口会返回 `-101` 未登录或直接报错。
- **只读 / 可写分界**：上面「看」「登录」「监听（状态）」「本地账本」里的读类工具不改 B 站 账号状态；「写」、`shore_send_message`、`shore_dm_autoreply`、`shore_live_send_danmaku`、`shore_inbox_ack` 会真的落笔。发出去的评论、私信、弹幕都撤不回来。
- **没有自动评论循环。** 所有写工具只在被调用时执行一次；插件不会自己刷评论。唯一的自动发送入口是 `shore_dm_autoreply`，它同样只在被调用时发，并受 `pause`、安静时段、黑名单、最小间隔、每小时上限约束。
- **私信必须显式给 `receiver_uid`**：没有默认收件人，也没有群发；但插件**不设收件人白名单**，任意 uid 都会被真实发出，目标要自己把关。
- **无额度 / 无理由 / 无审批闸门**：插件不要求写理由、不限制调用次数、不弹权限确认。想加约束就在上层 agent 或预设里加。
- **平台侧限制不归插件管**：`-352` / `-412` 风控、禁言、弹幕 20 字上限、投稿实名、每日投币/关注上限，都是 B 站 的物理限制，撞上就退，别硬刚。
- **评论的子回复不能带图**：B 站 对楼中楼带图返回 `-400 子评论不能带图`；工具会提前拦住，要发图请发顶层评论。
- **Windows 低完整性（Low IL）写入问题**：DSH 自带的 Python 运行时可能是 Low 完整性，写 `~/.dsh/shiori-shore` 会 `WinError 5`。解决办法：把 `dataDir` 设成 Low IL 目录（如 `~/.dsh/bili-duty/shiori-shore`），或对目标目录 `icacls <dir> /setintegritylevel "(OI)(CI)Low"`。
- **装完要重启 DSH**：app 只在启动时读 profile，热加载不生效。
- **Python 侧要求**：Python ≥ 3.10，装 `python/requirements.txt`（只有 `mcp`）；Node ≥ 22。找得到能 `import mcp` 的解释器才会注册工具，否则插件照常加载但一个工具都没有（日志会写明原因）。
- **二维码依赖可选包**：`shore_login` 会尽量把二维码渲染成 PNG base64 一起返回；`python/requirements.txt` 只装 `mcp`，没装 `qrcode` 时只返回 `url` 和 `qrcode_key`，需要自己把 url 转成二维码再扫。

## 和谁一起用

| 插件 | 为什么 |
| --- | --- |
| `dsh-shiori-bridge` | 用 `bridge_dispatch` 把「读评论 → 起草回复 → 发出去」拆给多个子代理：子代理用 `shore_comments` 读、`shore_reply` 发，主脑用 `bridge_synthesis` 对照几份草稿再定稿 |
| `dsh-shiori-driver` | 把 `shore_inbox_pending` 里待处理的消息写进 `today.json`，driver 派给挂了 shore 工具的工人会话去回，回完用 `shore_inbox_ack` 标记 |
| `dsh-cortex-memory` | 唤醒消息只带最近 5 条 `memory.jsonl`；要跨天保留的结论，处理完用 `cortex_write` 落进长期记忆，别只留在 shore 的短账本里 |

## 需要额外装的软件

### Python

插件自带 Python MCP 服务端，需要一个 Python ≥ 3.10 解释器并装它的唯一依赖 `mcp`：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r python\requirements.txt
```

装好后，在插件配置里把 `pythonPath` 指向 `.\.venv\Scripts\python.exe`（或设环境变量 `SHORE_PYTHON`）。不指也可以：插件会依次探测 `python` / `py -3` / `python3`，只认能 `import mcp` 的那个。

想直接拿到二维码图片，再装可选的 `qrcode`：`.\.venv\Scripts\python.exe -m pip install qrcode`。

### ffmpeg（只有 `shore_frames` 需要）

`shore_frames` 用 ffmpeg 把视频抽成 jpg。没有 ffmpeg 时其它 60 个工具照常工作，只有抽帧会报「找不到 ffmpeg」。

```powershell
winget install Gyan.FFmpeg
```

或从 [ffmpeg.org](https://ffmpeg.org/download.html) 下载，把 `bin` 加进 PATH；也可以用环境变量 `SHORE_FFMPEG` 直接指定 `ffmpeg.exe` 路径。

## 安装

### 一键包（Windows）

1. 解压压缩包到任意目录；
2. 双击 `install.cmd`；
3. 想先看它要做什么，就在 PowerShell 里跑 `.\install.ps1 -DryRun`（不会改任何东西）。

脚本会找 `dsh` 命令、校验 SHA256、备份 profile 的 `package.json`，再装进 `desktop` profile。装完**重启 DSH** 生效，然后先调 `shore_check_credential` 看登录状态。

### npm

```powershell
dsh plugin --profile desktop add dsh-shiori-shore@0.3.2
```

## 卸载

```powershell
dsh plugin --profile desktop remove dsh-shiori-shore
```

数据目录 `~/.dsh/shiori-shore/`（凭证副本、账本、报告、记忆、日记）可保留；删掉只是丢这些本地文件，不影响 B 站 账号本身。

## 许可

MIT © 2026 Lh1314-China
