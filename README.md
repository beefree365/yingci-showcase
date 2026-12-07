# 影词英语（YingCi）— 产品设计与功能快照

> **在线体验**：[https://yingci.cc](https://yingci.cc)  
> **快照版本**：`v1.1.2`  
> **快照日期**：`2026-12-07`  
> **定位**：面向中文英语学习者的影视语境精读与智能记忆 Web 应用（免下载，微信/手机浏览器即开即用）

本仓库用于公开归档 **影词英语（YingCi）** 各阶段的产品交互设计、核心功能架构与真实界面快照，记录产品原创设计演进历程。

---

## 核心设计理念

传统英语学习中，「看美剧输入」与「单词本复习」长期割裂：
- 看剧时遇到生词无法低阻力查词与沉淀，看完即忘；
- 背词时脱离声音、画面与上下文语境，记住中文释义却听不懂真实口语。

**影词英语**构建了一套完整的闭环：
**个人云盘直连看剧 → 多源帧率级字幕智能匹配 → 遮罩精读 / AI 语境查词 / 单句盲听 → 收藏生词自动截取原声视频切片 → L1~L4 十二种渐进题型复习 → FSRS 智能记忆引擎 + 单单词专属遗忘曲线 + 个性化参数训练**。

---

## 一、云盘直连片库与全网字幕智能匹配

- **首页续播与台词锚点**：自动记录多部剧集的精确播放进度与上次停留台词，首页一键续播并联动今日待复习生词入口。
- **个人云盘直连**：支持挂载个人网盘（阿里云盘 / 139 云盘 / 天翼云盘等），直接在线播放高清剧集（MKV / MP4 等），无需本地下载占满手机空间。
- **全网多源智能匹配字幕**：自动识别剧名、季集（如 `S01E19`）与视频帧率（如 `23.976fps`），聚合 OpenSubtitles / SubDL / SubSource 多源检索并打分排序，一键下载归档至云盘并加载。

<table>
  <tr>
    <td align="center" width="25%"><img src="./images/01-home-continue.jpg" alt="首页续播与生词追踪" /><br /><sub>首页：片库续播与待复习入口</sub></td>
    <td align="center" width="25%"><img src="./images/02-cloud-library.png" alt="个人云盘片库直连" /><br /><sub>个人云盘整季高清片库直连</sub></td>
    <td align="center" width="25%"><img src="./images/03-subtitle-match.png" alt="全网多源智能匹配字幕" /><br /><sub>多源字幕帧率匹配与打分</sub></td>
    <td align="center" width="25%"><img src="./images/04-subtitle-library.png" alt="云盘字幕目录管理" /><br /><sub>云盘字幕归档与快速切换</sub></td>
  </tr>
</table>

---

## 二、沉浸式精读、AI 查词与单句盲听训练

- **内嵌硬字幕高斯模糊遮罩 + AI 地道短语高亮**：自由调节遮罩位置/高度/模糊度，遮挡视频自带中文字幕；AI 自动提取句子中的地道短语与固定搭配并高亮呈现。
- **点词即查（同步自动播报读音）**：点击字幕任意单词/短语即弹出 AI 语境精析卡片（释义、结合当前剧情的语境拆解、整句翻译、词根助记、图解）；请求解析的同时自动播放标准单词读音，在潜移默化中强化听觉记忆。
- **单句盲听与精细化参数定制**：一键隐藏字幕进入声波盲听模式；支持自定义单句循环次数、毫秒级重播间隔、「盲听前 N 次隐藏字幕后自动显示」、倍速、发音重复次数以及单词音节中圆点标注（如 `beau·ti·ful`）。

<table>
  <tr>
    <td align="center" width="20%"><img src="./images/05-player-phrase-highlight.png" alt="AI短语高亮与硬字幕遮罩" /><br /><sub>硬字幕遮罩 + AI 短语高亮</sub></td>
    <td align="center" width="20%"><img src="./images/06-player-ai-lookup.png" alt="AI语境精析与同步发音" /><br /><sub>点词即查 + 同步播报读音</sub></td>
    <td align="center" width="20%"><img src="./images/07-player-blind-hearing.png" alt="单句盲听训练" /><br /><sub>单句盲听声波可视化</sub></td>
    <td align="center" width="20%"><img src="./images/08-player-listening-settings.png" alt="精听参数设置" /><br /><sub>精听循环与盲听隐藏设置</sub></td>
    <td align="center" width="20%"><img src="./images/09-player-lookup-settings.png" alt="查词与发音设置" /><br /><sub>发音重复与音节标注设置</sub></td>
  </tr>
</table>

---

## 三、原声视频切片 + L1~L4 十二种渐进难度测验

- **收藏即切片**：看剧收藏生词时，系统后台自动截取对应台词的原声视频片段并与该生词绑定，复习时原画、原声、原台词完整复现。
- **L1~L4 十二种智能渐进题型**：
  - **L1 认知入门**：单词选义、语境选词、释义选词
  - **L2 听觉建立**：听音辨义、看义选音、语境选音
  - **L3 真实语境**：听句辨义、**看片辨义**
  - **L4 彻底输出**：短语拼装、拼写填空、**原声听写**、看义拼写
- **深度解析答案页**：集成音节拆分（如 `in·quiry`）、AI 词根助记、原声视频片段重放、单单词记忆曲线入口以及回忆难易反馈（有点吃力 / 正常想起 / 比较轻松）。

<table>
  <tr>
    <td align="center" width="25%"><img src="./images/10-quiz-config-12modes.png" alt="12种渐进难度题型配置" /><br /><sub>L1~L4 十二种智能渐进出题</sub></td>
    <td align="center" width="25%"><img src="./images/11-quiz-clip-to-meaning.png" alt="L3看片辨义" /><br /><sub>L3 看片辨义（原声视频片段）</sub></td>
    <td align="center" width="25%"><img src="./images/12-quiz-native-dictation.png" alt="L4原声听写" /><br /><sub>L4 原声听写（看片拼词）</sub></td>
    <td align="center" width="25%"><img src="./images/13-quiz-context-cloze.png" alt="L1语境选词" /><br /><sub>L1 原剧语境选词</sub></td>
  </tr>
  <tr>
    <td align="center" width="25%"><img src="./images/14-quiz-meaning-to-audio.png" alt="L2看义选音" /><br /><sub>L2 看义选音</sub></td>
    <td align="center" width="25%"><img src="./images/15-quiz-sentence-audio.png" alt="L3听句辨义" /><br /><sub>L3 听句辨义</sub></td>
    <td align="center" width="25%"><img src="./images/16-quiz-answer-inquiry.png" alt="复习答案页与原声复现" /><br /><sub>答案页：原声复现与记忆反馈</sub></td>
    <td align="center" width="25%"><img src="./images/17-quiz-answer-spare.png" alt="复习答案页示例二" /><br /><sub>答案页：音节/助记/视频片段</sub></td>
  </tr>
</table>

---

## 四、FSRS 智能记忆仪表盘、单单词专属曲线与个性化模型训练

- **一屏记忆仪表盘**：实时计算全库平均记忆率、平均记忆保持天数、7/14/30 天平均记忆率趋势曲线（含可调目标记忆率虚线）及复习节奏柱线图。
- **每一个单词独立记忆曲线**：为词库中的每一个单词单独记录从收藏起的所有复习节点、难易反馈与遗忘衰减曲线，支持深度追踪每个词的真实掌握状态。
- **个人专属 FSRS 参数训练**：当有效复习样本达标后，可根据用户真实复习历史一键训练个性化 FSRS 遗忘参数，让调度算法贴合个人大脑记忆节奏。

<table>
  <tr>
    <td align="center" width="20%"><img src="./images/18-fsrs-dashboard-overview.png" alt="FSRS记忆仪表盘总览" /><br /><sub>记忆仪表盘一屏总览</sub></td>
    <td align="center" width="20%"><img src="./images/19-fsrs-structure-feedback.png" alt="记忆结构与反馈分布" /><br /><sub>记忆结构与反馈分布</sub></td>
    <td align="center" width="20%"><img src="./images/20-fsrs-word-memory-curve.png" alt="单单词专属遗忘曲线" /><br /><sub>单单词独立记忆曲线追踪</sub></td>
    <td align="center" width="20%"><img src="./images/21-fsrs-daily-detail.png" alt="每日复习明细" /><br /><sub>每日复习明细列表</sub></td>
    <td align="center" width="20%"><img src="./images/22-fsrs-personal-optimizer.png" alt="专属FSRS模型训练" /><br /><sub>个人专属 FSRS 参数训练</sub></td>
  </tr>
</table>

---

## 版权与原创声明

- **产品名称**：影词英语（YingCi）
- **官方网站**：[https://yingci.cc](https://yingci.cc)
- **原创快照**：本仓库中的所有界面设计、交互流程、文案与截图均为影词英语原创产品设计记录（当前归档版本 `v1.1.2`，日期 `2026-12-07`）。未经授权，禁止复制、冒用界面设计或用于商业侵权用途。
