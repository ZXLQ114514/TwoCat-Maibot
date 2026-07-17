# TwoCat SCP-CN 资料室

`twocat` 是 MaiBot 第三方插件，使用 SCPPER 的公开结构化接口查询 SCP 中文分部页面、作者、投票和单页讨论区。插件只读取公开数据，不修改 Wikidot 或 SCPPER 上的内容。

项目仓库：[TwoCat-Maibot](https://github.com/ZXLQ114514/TwoCat-Maibot)

## 功能

- 结构化页面查询：按标题、关键词、标签、分类、评分、投票、评论和修订数查询页面。结果会交叉读取页面详情与作者归属。
- 页面交叉核验：同时比对搜索索引、当前页面详情和作者归属；字段不同会明确列出并提示以当前详情为准。
- 标签高分榜：例如查询某个标签下评分最高的十篇页面。
- 站内作者排行榜：支持综合、SCP、故事、GoI、翻译和艺术分类，按总评分、作品数或平均评分排序。
- 项目等级分布：从页面正文中的“项目等级/项目级别/Object Class”字段统计分布，并明确显示本次实际解析的页面数。
- 竞赛作品一览：按竞赛或活动标签列出参赛页面、评分、标签和作者归属。
- 作者画像：查询写手档案、总评分、综合与分项排名、页型统计与按评分排序的代表作。
- 作者交叉核验：比较作者档案、统计、分类页数和作品集；可比对用户提供的作品数、评分或排名。
- 近期页面查询：按首个修订记录列出页面，同时展示数据库版本时间，避免把历史页面批量同步误报成新作。
- 投票画像：按 `pageWikidotId` 保留同一页面的最新投票，避免页面编辑导致的重复记录；会显示读取覆盖范围和标签样本数。
- 投票候选：基于去重后的历史赞成票标签给出可能感兴趣的页面候选，明确标注为启发式推荐，不会把它说成真实的“下一票”。
- 页面、配图与讨论区阅读：读取正文和元数据，也可列出配图、在用户明确要求时发送图片到当前聊天流、尝试描述可见画面，并读取单页讨论主题及最新评论。
- 草稿点评：判定 SCP 文档、故事、GoI 或中心页，聚焦两到四个主问题；每项给出现象、影响和改法，并按需读取已核验的官方站规、标签、项目等级和写作指导页，在末尾标注来源。
- 自然语言研究：将完整原话先解析为受限多步计划，再按需组合页面核验、正文与讨论区阅读、统计、作者与投票画像、官方指导页和草稿点评；未知操作不会执行，只有明确要求时才发送图片。

## 文件结构

```text
plugins/twocat/
├── _manifest.json
├── config.toml
├── plugin.py
├── README.md
└── .gitignore
```

## 配置

默认配置在 `config.toml`：

- `plugin.enabled`：是否启用插件。
- `network.timeout_seconds` / `network.retry_attempts`：公开接口访问超时和重试次数。
- `query.max_cross_validate_pages`：一次页面查询最多交叉核验多少个页面详情与作者归属。
- `query.max_distribution_pages`：项目等级分布统计的最大页面详情数。返回会写明本次解析数量，避免把样本误称为完整总体。
- `query.max_vote_records`：投票画像最多读取多少条原始投票记录。若触及上限，结果会明确说明去重统计只覆盖本次读取范围。
- `query.max_vote_tag_samples`：投票画像最多反查多少个已投页面的标签。
- `query.max_page_content_length`、`query.max_discussion_threads`、`query.max_discussion_posts`：控制正文和讨论区返回量。
- `query.max_ranking_results`：作者排行榜的最大展示人数。
- `query.max_recent_page_results` / `query.batch_sync_gap_days`：控制近期页面查询范围和“疑似批量同步”判定阈值。
- `image.*`：控制配图列表、单次发图、单图下载大小和可选视觉描述的数量/模型。
- `guidance.*`：控制官方指导页核验开关、来源数量和摘录长度。
- `review.max_draft_length`：草稿首轮点评的最大分析字符数。
- `natural_research.*`：控制自然语言规划器、单次研究步骤数、返回长度，以及重写建议候选的票数和篇数阈值。

## MaiBot 中启用

1. 保持目录为 `plugins/twocat/`，并确保存在 `plugin.py` 和 `_manifest.json`。
2. 重启 MaiBot，或在插件管理界面重新扫描插件。
3. 在插件管理界面启用 `third-party.twocat`。
4. 保持 `config.toml` 中 `plugin.enabled = true`。

Bot 可以依据 Tool 描述自动选择查询工具。也可以使用命令：

```text
/twocat 问 请查询《O5-3实在太烧辣》的评分、正文和讨论区评价
/twocat 页面 O5-3实在太烧辣
/twocat 讨论 https://scp-wiki-cn.wikidot.com/kawaii-o5-3
/twocat 标签 故事
/twocat 竞赛 2022夏季征文
/twocat 等级 scp
/twocat 作者 AndyBlocker
/twocat 投票 AndyBlocker
/twocat 预测 AndyBlocker
/twocat 排行 故事
/twocat 核验 O5-3实在太烧辣
/twocat 作者核验 AndyBlocker
/twocat 近期 scp
/twocat 配图 O5-3实在太烧辣
/twocat 发图 O5-3实在太烧辣
/twocat 看图 O5-3实在太烧辣
/twocat 指南 标签,写作
/twocat 点评 <草稿正文>
```

## 测试方式

先验证语法：

```powershell
uv run python -m py_compile plugins/twocat/plugin.py
```

启动 MaiBot 后，建议按以下顺序测试：

1. 发送 `/twocat 页面 O5-3实在太烧辣`，应看到 `kawaii-o5-3` 的页面正文、评分、标签、分类和作者归属。
2. 发送 `/twocat 讨论 https://scp-wiki-cn.wikidot.com/kawaii-o5-3`，应看到单页讨论主题和最新评论。
3. 发送 `/twocat 标签 故事`，检查评分排序、作者归属和页面详情核验说明。
4. 发送 `/twocat 作者 AndyBlocker`，检查总评分、页型统计和代表作列表。
5. 发送 `/twocat 投票 AndyBlocker`，确认结果显示“按 pageWikidotId 保留最新记录”的去重口径和读取范围。
6. 发送 `/twocat 排行 综合`、`/twocat 排行 故事`，检查排名、评分、作品数和均分。
7. 发送 `/twocat 核验 O5-3实在太烧辣`，检查搜索索引、当前详情和作者归属三类来源。
8. 发送 `/twocat 近期 scp`，确认回复以首个修订记录排序，并不会把数据库版本时间直接称作新作发布时间。
9. 发送 `/twocat 配图 O5-3实在太烧辣`，检查图片尺寸、类型和代理地址；在群聊中发送 `/twocat 发图 O5-3实在太烧辣`，确认图片实际送达当前聊天流。
10. 发送 `/twocat 指南 标签,写作`，确认只返回经 URL 和“指导”标签身份核验的官方来源。
11. 粘贴一段 SCP 文档、故事、GoI 或中心页草稿，请 Bot 点评，确认输出两到四个“现象/影响/改法”问题，且末尾包含官方指导页来源。
12. 发送 `/twocat 问 请查询《O5-3实在太烧辣》的评分、正文和讨论区评价`，确认规划器依次调用页面核验、页面阅读和讨论区读取，并复用同一页面数据。
13. 发送 `/twocat 问 请查询 AndyBlocker 的代表作、投票偏好，并给出可能感兴趣的页面`，确认作者、投票与候选查询能在一次自然语言请求中组合，且投票结果仍说明页面 ID 去重口径。
14. 使用自然语言提出标签高分榜、项目等级分布、竞赛作品、站规核验或草稿点评等组合问题，确认回复只包含可验证的已执行步骤；超过 `natural_research.max_steps` 的后续步骤不会执行。

## 公开 API

供其他插件调用的 API：

- `third-party.twocat.twocat_page_lookup`：读取页面结构化数据、正文和作者归属。
- `third-party.twocat.twocat_author_lookup`：读取作者画像与代表作。
- `third-party.twocat.twocat_vote_profile`：读取按页面 ID 去重的投票画像。
- `third-party.twocat.twocat_read_discussion`：读取单页讨论主题和回帖。
- `third-party.twocat.twocat_site_ranking`：读取作者分类排行榜。
- `third-party.twocat.twocat_verify_page`：读取页面交叉核验结果。
- `third-party.twocat.twocat_page_images`：读取页面配图元数据。
- `third-party.twocat.twocat_read_guidance`：读取经身份核验的官方指导页。
