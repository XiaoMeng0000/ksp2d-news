# ksp2d-news

KSP 2D 的**在线内容仓库**，目前承载两份内容：

| 文件 | 用途 | 游戏内表现 |
|---|---|---|
| `news.json` | 「最新消息」摘要 | 启动进主菜单弹出的小节弹窗（内置插画 + 正文 + 「去公告查看」） |
| `announcements.json` | 「游戏公告」全文 | 主菜单一级入口「游戏公告」面板（左侧版本导航 + 右侧卡片流） |

两者分工：**最新消息只写摘要**（制作组最近在干嘛 + 游戏最新动态），**公告写完整版本更新说明**，摘要里引导玩家去公告看详情。

本仓库与游戏本体仓库完全分离：**改这里不影响游戏代码**，改完推送、等缓存刷新即可生效，不需要发版。

## 仓库里有什么

- `news.json` —— 最新消息数据，客户端只读这一个文件；
- `announcements.json` —— 游戏公告数据（全部历史版本 + 常驻条目）；
- `docs/最新消息编写规范.md` —— 最新消息的字段、文案、发布流程；
- `docs/公告编写规范.md` —— 公告的卡片切分、标题分级与**数组顺序规则**（改公告前先读它）。

本仓库**没有图片目录**：最新消息的配图已改为游戏内置图库（随游戏本体发布），
`news.json` 的通知类型字段 `type`（`release` / `progress` / `issue`）决定客户端用哪张插画；
公告是纯文字，无图。远端不下发任何图片文件。

## 怎么发一条新消息（最短步骤）

1. 改 `news.json` 的 `text`（≤200 字纯文本）和 `type`（`release` / `progress` / `issue` 三选一）；
2. **换新 `id`**（格式 `YYYY-MM-DD-序号`，改内容必须换）并同步更新 `updated`（ISO 8601 UTC 时间）；
3. 提交并推送到 `main`；
4. 等 CDN / Pages 缓存数分钟；
5. 重启游戏即可看到。

临时下线：把 `news.json` 里的 `enabled` 改成 `false` 再推送，客户端会清掉本地缓存、不弹窗。

## 怎么发一条新公告（最短步骤）

1. 在 `announcements.json` 的 `announcements` 数组**最前面**插入新条目
   （`version` / `title` / `sections[].title` / `sections[].paragraphs`）；
2. 更新顶层的 `updated`；
3. 提交并推送到 `main`，等缓存数分钟，重启游戏。

⚠️ **数组顺序就是游戏里的显示顺序**（客户端完全不排序）：最新版本放最前面，
无版本号的常驻条目（公测公告 / 近期动态 / 反馈渠道）固定放最后。
条目规划与卡片切分规则见 `docs/公告编写规范.md`。

## 三种访问地址（客户端多源竞速，谁先返回合法内容用谁）

```text
pages    : https://xiaomeng0000.github.io/ksp2d-news/<文件>
jsdelivr : https://cdn.jsdelivr.net/gh/XiaoMeng0000/ksp2d-news@main/<文件>
raw      : https://raw.githubusercontent.com/XiaoMeng0000/ksp2d-news/main/<文件>
```

`<文件>` 为 `news.json` 或 `announcements.json`。三种地址内容相同，均无需任何密钥即可匿名访问
（因此本仓库必须保持**公开**）。根目录的 `.nojekyll` 用于关闭 GitHub Pages 的 Jekyll 处理，加快部署。

说明：jsDelivr 对 `@main` 分支有 12 小时级缓存，客户端把它排在最后兜底；
**正常以 Pages 为准**（推送后约 1~10 分钟生效）。
