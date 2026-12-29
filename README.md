# Tina 的 Skills 收藏

每天刷 GitHub，找好用、实用性高的 skills，刷到就记进来。每个都写清三件事：保存了什么内容、作用是什么、能干什么。

> 规则：只收免费可用、README 清楚、近期在维护的；标题党、多年没更新、付费才能用的不收。装第三方技能前先过一遍安全检查。

## 最值得先试的 3 个

### 1. 中文 Skills 精选集 — [laolaoshiren/claude-code-skills-zh](https://github.com/laolaoshiren/claude-code-skills-zh)（933 star，MIT）

- **保存了什么：** 456+ 条核验过的技能（全中文说明）+ 22 个原创中文技能。
- **作用：** 不用啃英文 README，直接拿中文技能用。
- **能干什么：** `ai-video-producer` 一句话选题出一支可发布的 AI 视频（中文口播语速、中文字幕断句、抖音/B站/小红书尺寸），正对短剧生产；`skill-translator` 能把英文技能汉化了再用。
- **怎么接：** `npx skills add laolaoshiren/claude-code-skills-zh --skill ai-video-producer` 按需单装。

### 2. n8n-mcp — [czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp)（23,353 star，MIT）

- **保存了什么：** 一个 MCP 服务器 + 3,870 个 n8n 节点和 2,352 个模板的知识库。
- **作用：** 让 AI 直接在 n8n 里面干活。
- **能干什么：** 读失败的执行记录、原地改 workflow、自动修复、跑测试，改前自动存快照可回滚。打通 n8n 接单路线的关键一块（前提：先要有 n8n 实例并开 Public API）。

### 3. 免费漏洞赏金工具 — [Awarexone/Agentic-Bug-Hunter](https://github.com/Awarexone/Agentic-Bug-Hunter)（6,179 star，MIT）

- **保存了什么：** 漏洞赏金全流程：找目标 → 扫描 → 验证 → 出报告。
- **作用：** 免费优先，不用付费订阅。
- **能干什么：** Ollama 本地模型完全免费离线，Groq 有免费层；扫出漏洞后直接生成 HackerOne/Bugcrowd 能提交的报告。只在授权范围（补天/SRC、本地靶场）内用。

## Skills 合集

| 技能 | Star | 保存了什么 / 能干什么 |
| --- | --- | --- |
| [anthropics/skills](https://github.com/anthropics/skills) | 204,833 | Anthropic 官方技能库：docx/pdf/pptx/xlsx 文档技能 + 技能规范模板。写自己的技能时照它的规范来。 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,077 | 1000+ 生产级技能大字典：文档、开发、数据分析、营销、安全等；配合 skill-translator 整批汉化。 |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | 37,843 | 1000+ 官方团队出品技能：MiniMax、Remotion（视频）、Typefully（社媒排期）、Trail of Bits（安全）、n8n 分类。 |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | 30,956 | 410+ 技能 + 120 Agent，按角色打包；`skill-security-auditor` 装第三方技能前先审一遍。 |
| [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) | 28,241 | 中文日常提效技能：小红书卡片、封面图、发帖。先试 `baoyu-xhs-images` 和 `baoyu-cover-image`。 |
| [UnderleveledBuilder/awesome-novel-skills](https://github.com/UnderleveledBuilder/awesome-novel-skills) | 168 | 网文技能精选：244 个项目按扫榜/连载/去 AI 味/短剧剧本分类，带选题盲测实录；新剧选题先查它。清单推的 dramawriter 网站后段付费，不用不影响。 |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | 51,514 | 3,810+ 可装技能大字典 + 本地目录检索预览，装前先看清单；导入技能各有许可证，装前先过 SkillSpector。 |
| [the911fund/skill-of-skills](https://github.com/the911fund/skill-of-skills) | 91 | 按质量排名的技能目录：1,800+ 技能真装验证过能不能跑，不只看 star；可接 MCP 让 agent 查。 |
| [sybil-solutions/skill-distill](https://github.com/sybil-solutions/skill-distill) | 1,490 | 把一次好会话蒸馏成便宜模型也能照做的技能，学生模型重跑三遍对齐才算过；固定流程降本固化用。 |
| [UnderleveledBuilder/awesome-story-skills](https://github.com/UnderleveledBuilder/awesome-story-skills) | 27 | 讲故事工具精选：849 个项目按故事类型和叙事方法分类，附方法指南；长剧挑方法先查它。 |

## 短剧 / 视频制作

| 技能 | Star | 保存了什么 / 能干什么 |
| --- | --- | --- |
| [eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills) | 7,526 | 7 个短剧制作技能：改编大纲→角色设定→角色参考图→美术设定→剧本→开场走位→分镜，带脚本质量门禁。`character-refs` 直接对上定装照流程：先出正面全身锚点，再出头像/侧面/背面/细节图。 |
| [zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills) | 5,451 | 12 个技能：原著分析→分集剧本→视觉设定→提示词→分镜→确认后投产→剪辑成片→审查；确认后才投产、断点续跑，适合 90 集长剧。 |
| [UnderleveledBuilder/awesome-short-drama-skills](https://github.com/UnderleveledBuilder/awesome-short-drama-skills) | 3,163 | 短剧技能精选清单：121 个 skill + 16 个平台，带三轮盲测实录；写剧本、定选题不知道装哪个时先查它。 |
| [xixihhhh/ai-short-drama-skill](https://github.com/xixihhhh/ai-short-drama-skill) | 132 | 一个 `dramake` 技能串起文字到成片，点名抖音/红果短剧双渠道，9:16、720p，声线用 Voice ID 维持，原生对白优先解决口型。star 少，先小范围试一集。 |
| [jtydhr88/screenwriting-skills](https://github.com/jtydhr88/screenwriting-skills) | 2,272 | 专业编剧技能，盲测剧本组赢家：情绪落在动作上、配角有来路；集尾钩子有时不够猛，需自己加码。 |
| [Tomsawyerhu/Chinese-WebNovel-Skill](https://github.com/Tomsawyerhu/Chinese-WebNovel-Skill) | 1,117 | 中文网文/短剧选题技能，盲测选题组赢家：一句话卖点就懂，爽点打在对手脸上；适合新剧选题和前几集。 |
| [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills) | 3,480 | 视频技能大字典：634 个仓库带安全评级和实测；按框架/宣传片/讲解/竖屏/数字人分类直达。 |
| [shihaanhussain/odysseus](https://github.com/shihaanhussain/odysseus) | 54 | 5,001 种视频风格提示词库（每种含提示词+反向提示词+视频计划）+ 免费本地成片管线；一句话出带配音字幕的小视频。风格库最实用，成片是代码绘制动画，不出真人短剧画面。 |
| [remotion-dev/skills](https://github.com/remotion-dev/skills) | 8,896 | Remotion 官方技能：用 React 代码做程序化视频，改代码逐帧改、渲染结果一致；适合固定模板批量出片。 |
| [mromidev/claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) | 6,409 | 免费动画故事短片：2D 角色 + 3D 世界，three.js + Remotion 本地渲染，不用 AI 视频生成器，零生成成本。 |
| [trustfuture/simon-skills](https://github.com/trustfuture/simon-skills) | 570 | 不露脸做视频账号（中文）：调查长片 + 手绘白板讲解，一句选题出成片 + 封面 + 八平台文案；已在真实账号出 80 多期。 |
| [lixiaoxiao9888-create/short-drama-factory](https://github.com/lixiaoxiao9888-create/short-drama-factory) | 771 | 抖音/红果爆款短剧工业化编剧系统 v6.0：纯剧本层，一句话/网文 → 60–100 集剧本，50 赛道双轨分级，12.1 专项治理合规机检 E41~E43，10 个交互模式。写《真假千金》后续剧本前先过合规机检。 |
| [mengxiujie/ManjuForge](https://github.com/mengxiujie/ManjuForge) | 38 | AI 漫剧连载创作引擎：七记忆文件 + 三引擎管长线一致性（人设/伏笔/关系不崩），22 项跨文件一致性检查；MIT-0。90 集长剧的台账做法可直接借鉴。star 少，先读模板和检查脚本。 |
| [ChrisChen667788/wind-comic](https://github.com/ChrisChen667788/wind-comic) | 793 | 一句话出整集短剧的多 Agent 流水线：剧本→角色一致性→配音→口型→字幕→成片，12 个套路模板、节奏审计。完整部署重（Next.js + Docker，生成要付费引擎），先只读它的 skills 和节奏审计做法。 |
| [HitPopAI/hitpop](https://github.com/HitPopAI/hitpop) | 1 | 9 个 Agent + 24 个视频技能；免费部分正对现有管线（Wav2Lip 口型、Whisper 字幕、Edge TTS 配音、FFmpeg 剪辑/发布），只拷单个技能目录用。 |
| [1582345746/GrokVideoSkill](https://github.com/1582345746/GrokVideoSkill) | 1 | 短剧技能，只读参考不建议装：SKILL.md 写得很细，可当短剧技能的写作参考。 |
| [sakuraoxo-clio/weiyu-vibevideo-skills](https://github.com/sakuraoxo-clio/weiyu-vibevideo-skills) | 451 | 喂鱼的 AI 剪辑 Skills：人后大字 + 圆窗关系图 5 个 skills + 钩子库；实测单账号 30 天播放 606.5 万。**个人免费、禁止商用；完整流程要 macOS**，先学方法论和钩子库。 |
| [bmz404/ReelCue](https://github.com/bmz404/ReelCue) | 209 | 参照配乐技能：拿参考视频的风格给自己的成片写原创配乐、按动作卡点配音效、保留对白；短剧声音链最后一块拼图。v1.0.0-beta.1 测试版。 |
| [alchaincyf/huashu-douyin-kit](https://github.com/alchaincyf/huashu-douyin-kit) | 158 | 抖音百宝箱：丢链接拆爆款、对标账号、关键词热点、自己作品复盘。**注意：2026-12-05 抖音收回 CLI 大部分能力**，靠网页补位 + 火山方舟 Seed 2.1 lite（自备 key，按量计费）。 |
| [QAyong/drama-script-review](https://github.com/QAyong/drama-script-review) | 3 | 短剧剧本合规审查：174 条可执行规则（广电+平台标准），送审前自查，出带引文和法源的简报+完整报告；《真假千金》30 集送审前先过它。star 小但贴合红果送审。 |
| [jinchenma94/jinchenma-ai-video-editing](https://github.com/jinchenma94/jinchenma-ai-video-editing) | 106 | 中文口播剪辑：逐字稿审稿→按审定稿剪原声、调停顿、加字幕；暗黑科技风 MG 动画。**完整流程只在 Apple 芯片 Mac 验证过**，Windows 先学方法论。 |
| [echoD886/dramacanva](https://github.com/echoD886/dramacanva) | 72 | DramaCanvas 开源前端：无限画布 + 短剧工作台（故事/人物/分镜）+ 3D 导演工作台；当故事规划画布用。**只有前端，生成要自己接后端。** |
| [Shouzhuo03/Shouzhuo-SFX-skill](https://github.com/Shouzhuo03/Shouzhuo-SFX-skill) | 81 | 读动画代码自动配动效音效（点击/打字/选中/转场），出 WAV + 时间表；片头、转场、解说小视频的音效来源。 |
| [Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill) | 1,748 | 纯代码拍有旁白的电影：剧本+配音+公有领域照片+一个连续长镜头，图章/高亮/数字随旁白卡点；换配音整片自动重定时。诗词朗诵、红楼梦解说的新路子。 |
| [staryone/motlab](https://github.com/staryone/motlab) | 716 | 视频即代码引擎：canvas 场景 + 帧上圈注审片 + 4,897 套风格，导出 4K/ProRes 透明通道；比 Remotion 快 2–3 倍，Windows 能用。片头/解说/标题卡用它做。 |
| [fahniazz/claude-shorts-skills](https://github.com/fahniazz/claude-shorts-skills) | 649 | 3D 卡通故事短片（55–70 秒，three.js + Remotion 本地渲染，不用 AI 视频生成器）+ 逐词同步字幕绿幕条；已有频道做出 180 万播放。 |
| [blotato/contentskills](https://github.com/blotato/contentskills) | 648 | 竖屏短视频全套流水线 + 网页审片：Agent 写分镜、网页上看预览圈注点通过；1000+ 特效、免费配音、反向工程爆款 Reel。本地跑，不上传。 |
| [mileson/chaojifeng-video-content-creator](https://github.com/mileson/chaojifeng-video-content-creator) | 117 | 中文视频全流水线：选题→口播稿→分镜→口播清洗（去口水词、剪口质检）→148 个特效按字幕排节拍→发布包；阶段门禁，朗诵/旁白清洗可借鉴。 |
| [luxifayy-netizen/short-drama-auditor](https://github.com/luxifayy-netizen/short-drama-auditor) | 1 | 剧本“去 AI 味”+ 分镜防穿帮：人话改写（有古装权谋透镜）+ Seedance/Kling/Veo 提示词编译器（防多出人、防 2,000 字符截断）。star 小但贴合生产痛点。 |
| [renrensun7-png/ai-short-drama-skills](https://github.com/renrensun7-png/ai-short-drama-skills) | 1 | 6 个中文技能串起整条线：剧本→分镜→定角锁定→Seedance/即梦/可灵提示词→剪映+FFmpeg 导出→抖音复盘；点的全是 Tina 在用的工具。 |
| [zhuxiaoweb/DramaCut](https://github.com/zhuxiaoweb/DramaCut) | 1 | Windows + 剪映专业版精剪：按对白气口收紧时间线、配乐音效对位，写回可编辑草稿副本；附 CC0 音效。**需自备剪映交付助手后端**，先小范围试。 |
| [Kayshen-X/novel-to-short-drama](https://github.com/Kayshen-X/novel-to-short-drama) | 2 | 小说改编短剧：从原著挑一段能独立成戏的戏，改成 40–60 秒短剧（选段/人设/分镜/有声成片），附 MiniMax H3 核验参考；红楼梦“一集一名场面”正用得上。 |
| [yvze233-commits/comfyui-minimax-h3-operator](https://github.com/yvze233-commits/comfyui-minimax-h3-operator) | 3 | ComfyUI + MiniMax H3 全自动短剧制片：10 道预检门先拦烧钱失败，场景锁定模式背景零漂移；**许可证未确认**，先读流程别整套部署。 |
| [0xsline/short-drama](https://github.com/0xsline/short-drama) | 1,743 | 短剧剧本全流程：13 种题材、四层反派、五种钩子、节奏曲线、付费卡点、合规审查，`/start→/plan→/episode→/compliance` 命令流；纯剧本端分量最重的一个。 |
| [JamesDimachkie/make-the-film](https://github.com/JamesDimachkie/make-the-film) | 789 | 一句话出短片：画面声音全代码写、声画同步，先低清样片审看再出母版；**最佳效果要强 NVIDIA GPU**，没卡走 Colab 租算力。 |
| [op7418/guizang-audio-drama-skill](https://github.com/op7418/guizang-audio-drama-skill) | 71 | 广播剧配画面：只出静态图、运动全代码，5 分钟约 324 积分（视频模型几十分之一）；**出图/音频走即梦要花积分**。AGPL-3.0。 |
| [lixiaoxiao9888-create/forest-laoli-h3](https://github.com/lixiaoxiao9888-create/forest-laoli-h3) | 130 | MiniMax H3 短剧导演中枢：六项锁 + H1~H36 机检，只交纯文本投喂包不绑渲染端；H3 调用成本另算。 |
| [artokun/comfyui-mcp](https://github.com/artokun/comfyui-mcp) | 1,002 | ComfyUI 全控制 MCP：38 工具 + 42 模型技能（含 MiniMax H3），Agent 逐节点搭工作流、付费节点花费前先问；前提是有显卡机器跑 ComfyUI。 |
| [walkskysu/digital-human-koubo-comfyui](https://github.com/walkskysu/digital-human-koubo-comfyui) | 52 | 一张照片出对口型数字人口播，全本地零积分；**要 24GB 显卡（RTX 3090 实测）**，声音克隆只许用自己的。 |
| [lixiaoxiao9888-create/manju-laoli-skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) | 3,834 | 漫剧老李全流程：1 总控 + 10 子技能、五道锁 + 画风锁、资产先锁后拍、C1~C41 机检；**只支持 Seedance 2.5/2.0，README 带算力广告别顺着注册**。 |
| [liangdabiao/Seedance2-Storyboard-Generator](https://github.com/liangdabiao/Seedance2-Storyboard-Generator) | 3,063 | 小说转多集视频：四幕剧本 + C/S/P 素材编号 + 时间轴分镜 + 尾帧串集，示例全是古典名著改编；**无开源许可证，只学方法**。 |
| [liangdabiao/han-gongbi-seedance-storyboard](https://github.com/liangdabiao/han-gongbi-seedance-storyboard) | 24 | 汉风绢本工笔短剧配方：画风锚定段逐字复用、参考图只挂一张、声音五层、最小核心集省积分；**参考图版权归原作者，商用别直接挂**。 |
| [HeyChengC/vibe-knowledge-film](https://github.com/HeyChengC/vibe-knowledge-film) | 1,952 | 抖音知识大赏短片纯代码逐帧画：夜曲/寓言两画风、先 30 秒样片后全片；红楼梦讲解、诗词典故解说用。学习对照样例别当自己作品发。 |
| [Vincentwei1021/video-talkcraft](https://github.com/Vincentwei1021/video-talkcraft) | 2,818 | 口播动效工作室：字级配音同步 + 108 张 Remotion 动效卡 + 剪映式工作台；**PolyForm 非商用，工具商用需授权，做出的视频归你**。 |
| [Hommy-master/capcut-mate](https://github.com/Hommy-master/capcut-mate) | 2,287 | 开源剪映小助手：API 生成剪映草稿（素材/字幕/特效/关键帧）、云渲染导出，可接 n8n；**素材上传接口按 MB 计费，本地部署可绕开**。 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 87,416 | 开源智能体视频生产系统：10+ 条产线 + 700+ 技能文件 + 分镜审批门 + 预算治理；零 key 用 Piper 配音+免费素材出片，接生成模型才花钱。**AGPL-3.0，体量大先读中文 README**。 |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | 16,478 | 给 agent 的本地剪辑器：41 个 FFmpeg 工具 + MCP，无云无 key，剪完自量时长/分辨率/LUFS 响度再交付；拼片查规格不用手写命令。 |
| [liangdabiao/smy-seedance-storyboard](https://github.com/liangdabiao/smy-seedance-storyboard) | 310 | 上美影复古手绘动画配方：风格咒语 + 防 3D 化狠命令 + 一剧一色盘，可切水墨淡彩/剪纸/敦煌重彩；**许可证未标明，只学方法，生成花积分**。 |
| [zhenbai123/GPT-code-video-skills](https://github.com/zhenbai123/GPT-code-video-skills) | 767 | 视频逆向拆解：给参考视频自动切镜出故事板和逐镜三联帧，反推生图/生视频提示词与二创模板；另收 662 个视频技能带安全评级。拆爆款先用它。 |
| [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video) | 770 | 纯代码复刻 100+ 爆款解说频道画风，132 个模板本地渲染 1080p 带配音字幕，零 API 账单；红楼梦/诗词解说可试，别冒充原频道。 |
| [feicaiclub/ai-avatar-skill](https://github.com/feicaiclub/ai-avatar-skill) | 92 | 数字人口播流程：参考照+口播稿→分段生成保一致→剪辑→按指定音色重配音；**生成走 Gemini Omni + Seed Audio 付费模型**，音色只用自己的。 |
| [zhaotoday/awesome-ai-video](https://github.com/zhaotoday/awesome-ai-video) | 87 | AI 视频生产全品类索引：短剧产线/切片/剪辑器/字幕/配音/云 API 一张表；**许可证未标明，只查表不用代码**，不少是付费产品。 |
| [serenawangCU/chapter-progress-bar](https://github.com/serenawangCU/chapter-progress-bar) | 44 | 字幕生成透明章节进度条 overlay，6 种风格出 HEVC Alpha MOV；**许可证未标明，macOS 验证**，Windows 先试兼容。 |
| [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | 27,282 | 代码拍宣传片：124 张镜头配方卡 + Remotion 动效 + **导出可编辑剪映草稿**（逐镜/字幕/音效分轨）；Apache-2.0，剪映导出在 macOS 验证，Windows 先试兼容。 |
| [zenstory-ai/video-recap-skills](https://github.com/zenstory-ai/video-recap-skills) | 695 | 视频解说包：看抽帧写解说、旁白原声配比、按实测时长排镜头，导出剪映草稿；零依赖本地跑，云端配音可选。解说他人剧注意版权。 |
| [doorlessai/stickman-video-director](https://github.com/doorlessai/stickman-video-director) | 11,957 | 火柴人动画导演：20+ 风格、脚本配音字幕一条龙；代码引擎免费，**模型引擎走付费 API**。 |
| [Vincentwei1021/anything2explainer](https://github.com/Vincentwei1021/anything2explainer) | 4,115 | 选题变黑底动效解说片：纯代码逐帧画、字幕逐词对齐、章节进度条；**PolyForm 非商用**，中文配音自备 TTS。 |
| [0xsline/OpenChatCut](https://github.com/0xsline/OpenChatCut) | 3,643 | 对话式剪辑器：AI 每刀落在多轨时间线，工程可编辑可撤销，MCP + Remotion；AGPL，开源版免费、Pro 付费。 |
| [iart-ai/motion-skills](https://github.com/iart-ai/motion-skills) | 3,176 | 动效技能包：56 个技能（动态排版/数据图/口播 B-roll/竖屏短片），纯代码零 key；在线版付费，本地免费。 |
| [LearnPrompt/awesome-seedance](https://github.com/LearnPrompt/awesome-seedance) | 2,859 | Seedance 提示词实证库：1,163 案例溯源核验 + 494 次跨模型复测 + 27 模板 + 91 技能；生成花积分。 |
| [smixs/visual-skills](https://github.com/smixs/visual-skills) | 929 | AI 电影导演技能：先戏剧后语法，逐镜带秒数焦段运镜，各模型语法路由；CC BY 4.0 商用须署名。 |
| [jnMetaCode/ai-shortfilm-prompts](https://github.com/jnMetaCode/ai-shortfilm-prompts) | 616 | 短片提示词：21 题材模板 + 在线填空生成器 + 免费漫剧实战课；生成花模型积分。 |
| [liangdabiao/seedance-storyboard-generator-realman](https://github.com/liangdabiao/seedance-storyboard-generator-realman) | 326 | 真人感分镜六支柱（介质/皮肤/空间/物理/微表情/口型）去塑料感；**许可证未标明只学方法**，出片走即梦花积分。 |
| [A-cat-with-carrots/OnlyShot](https://github.com/A-cat-with-carrots/OnlyShot) | 458 | 短剧工业流水线：一句话→市场情报→剧本→分镜图确认→视频→初剪（自动加字幕和 AI 标识）；17 种即梦失败模式、dry-run 先算积分（一集约 ¥160 实测账）；真出片走即梦花积分。 |
| [konlu/story-studio](https://github.com/konlu/story-studio) | 1,611 | 故事工坊：选题→文案→配音→配图→剪映草稿一条龙，历史/人物故事写作 DNA+370 篇对标库；**CC BY-NC-SA 非商用**，配音生图另花模型钱。 |
| [krillinai/OpenCreator](https://github.com/krillinai/OpenCreator) | 15,109 | 创作者工作台（原 KrillinAI）：脚本/视频/图片/配音/翻译/剪辑一个工作区，Apache-2.0；**README 带付费 API 赞助广告别顺着注册**，生成接模型另收费。 |
| [kunchenguid/reav](https://github.com/kunchenguid/reav) | 303 | 视频逆向测量：量剪辑点/节拍/响度，每条结论带时间码证据并盲审，出原创复刻方案；拆爆款拿证据不拿感觉，只拆有权用的视频。 |
| [dexhunter/seedance2-skill](https://github.com/dexhunter/seedance2-skill) | 4,683 | Seedance 2.0 提示词技能：输入约束、@ 参考语法、运镜与品类模板，源自字节官方手册；生成走即梦花积分，9 月后未更新。 |
| [zhanghao123vip/ai-manju-skills](https://github.com/zhanghao123vip/ai-manju-skills) | 1,163 | AI 漫剧 21 题材零依赖模板：点子→企划/资产图提示词/分集剧本/分镜/发布文案，可粘贴到聊天工具用；出图出片另花模型钱。 |
| [like-attract/video-to-note](https://github.com/like-attract/video-to-note) | 234 | 视频转带时间轴 Markdown 笔记：B站/抖音/本地视频、平台字幕优先、本机离线转写，Windows 便携版+MCP+Skill；生成笔记自备大模型。 |
| [AzenYes/leaderai-media-toolkit](https://github.com/AzenYes/leaderai-media-toolkit) | 299 | 自媒体工具包：口播文案/口播剪辑/知识讲解动画三技能；**README 推自家模型平台别顺着充值**，技能本地可用。 |
| [wangcanyu/daihuo-fanpai](https://github.com/wangcanyu/daihuo-fanpai) | 137 | 带货/剧情复刻管线：反推爆款→资产锚定→多模型生成→对位精剪出 MP4/剪映草稿；生成和反推 API 都收费，学结构别搬内容。 |
| [Melvynx/video-agent-skills](https://github.com/Melvynx/video-agent-skills) | 319 | 免费视频技能组：自带本地渲染引擎（Windows 可用）写稿/剪辑/字幕/发布文案；翻译和发布的可选服务可不用。 |
| [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | 19,887 | 视频逐镜逆向：判断实拍/AI/代码并给出复刻法，拆解写成 VIDEO.md；抖音拆爆款看懂工艺。只拆有权用的视频。 |
| [zenstory-ai/oh-story-claudecode](https://github.com/zenstory-ai/oh-story-claudecode) | 9,513 | 网文写作包：扫榜/拆文/大纲/连载/伏笔追踪/去 AI 味/封面；短剧选题的上游，和 drama-skills 同一家。 |
| [mutonby/openshorts](https://github.com/mutonby/openshorts) | 10,650 | 长视频切竖屏高光：人脸追踪、字幕、钩子句、爆款分，自托管 MIT 免费无水印；**自备 Gemini 等 key**。 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 30,624 | 99 种代码电影风格（风格提示词+样片），逐帧画+配乐+旁白；**文档 CC BY-NC 非商用，代码 MIT**。 |
| [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | 20,212 | 参考视频复刻成可编辑动效工程（带品牌套件）导出 MP4；**自备模型 key**，别顺着注册云版。 |
| [alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | 8,854 | 艺术动画：36 种艺术风格 + 9 种解说语法，纯代码让画动起来；红楼梦工笔/诗词水墨解说用。MIT。 |
| [FireRedTeam/FireRed-OpenStoryline](https://github.com/FireRedTeam/FireRed-OpenStoryline) | 3,834 | 说人话指挥剪辑：自动搜集素材、切分理解、按主题生成脚本粗剪；**要 LLM key，素材注意版权**。 |
| [LuoJiangYong/muse-video-skill](https://github.com/LuoJiangYong/muse-video-skill) | 498 | 虚拟剧组：六角色+38 案例技法库+质量门，开拍前出策划案和模型调用包；开发中先小范围试。 |
| [YvonneMovingon/short-drama-skills](https://github.com/YvonneMovingon/short-drama-skills) | 114 | LuxReal 工业化短剧提示词规则：剧本→镜头序列→视频提示词，跨集角色一致性；MIT，不用注册平台。 |
| [op7418/guizang-yingzao-skill](https://github.com/op7418/guizang-yingzao-skill) | 555 | 中国古建/街巷照片变编辑海报（中文排版+图像模型重绘）；**许可证未标明，出图花积分**。小红书封面用。 |
| [gnipbao/story-to-handdrawn-video](https://github.com/gnipbao/story-to-handdrawn-video) | 2,627 | 手绘故事动画：中文故事/图片变 3:4 手绘日记漫画视频，297 画风配方，静音成片后期配音；红楼梦/诗词新画法。 |
| [suihe1/short-drama-production](https://github.com/suihe1/short-drama-production) | 192 | 短剧生产总控：制品哈希+依赖追踪，改定装自动标出受影响镜头，付费步步确认；只借状态管理不用其付费生成端。 |
| [andyhuo520/vibe-knowledge](https://github.com/andyhuo520/vibe-knowledge) | 1,216 | 知识短片：一个知识点一条精品短片、每句有出处，44 风格含古风水墨；基础档零积分，增强档 Renoise 付费。 |
| [doublesq97-ui/su-ai-short-drama](https://github.com/doublesq97-ui/su-ai-short-drama) | 81 | 女频/男频双版短剧技能：八岗位分工+项目档案，女频版对真假千金；作者低维护，先借方法。 |

| [VanGong1999/screen-creative-skills](https://github.com/VanGong1999/screen-creative-skills) | 561 | 影视策划评估 31 技能：竖屏短剧策划/评估、IP 改编潜力、人物小传、拉片分析；新剧先评估再生产。 |
| [digitalsamba/agent-video-toolkit](https://github.com/digitalsamba/agent-video-toolkit) | 3,089 | 开源模型视频工具箱：脚本+Qwen3-TTS 配音+FLUX 生图+音乐，跑自己云 GPU 按成本计费，90 秒实测 $0.33；英文。 |
| [zenstory-ai/novel-to-game](https://github.com/zenstory-ai/novel-to-game) | 1,413 | 小说改游戏 5 技能：拆书标出处、策划、构建、盲玩验收，含互动影游和抖音小游戏；短剧 IP 第二出口。 |

| [eternityspring/reelbench-skills](https://github.com/eternityspring/reelbench-skills) | 1,295 | 拉片拆镜：ffmpeg 实测切点逐镜出景别/运镜/节奏作用，交互报告页离线看；另有画面+数据对照视频、元数据清理。无依赖无 key，README 带付费工作台广告别顺着注册。拆爆款和自查远近景节奏用。 |
| [XiaoyeCodes/code-animation-prompts](https://github.com/XiaoyeCodes/code-animation-prompts) | 2,141 | 代码动画风格库：341 种风格提示词+196 张参考静帧+离线挑选器，含水墨/工笔/剪纸/敦煌中国风；查风格零 key，导出 MP4 要 Playwright+FFmpeg。**免费使用分享约定、非 MIT，第三方素材各有许可，商用逐个看来源。** |
| [isYangs/jianying-editor-skill](https://github.com/isYangs/jianying-editor-skill) | 709 | 剪映 AI 自动化剪辑：素材/配音/字幕对齐/配乐/特效/导出一句话指挥；Windows 完全支持，**自动导出要求剪映专业版 5.9 或更低**，先确认版本。 |
| [wuwangzhang1216/DirectorSKILL](https://github.com/wuwangzhang1216/DirectorSKILL) | 541 | 导演技能：剧本→节拍/走位/分镜/关键帧与视频提示词/连续性圣经，19 种生成失败修复手册+20 种导演风格透镜；只出方案，真生成花模型积分。 |
| [jangviktor-web/novel2voice](https://github.com/jangviktor-web/novel2voice) | 34 | 小说多角色配音：自动切旁白对话、每角色独立音色、跨章不换声，Edge 中文 28 音色免 key，字幕可转语音；MiMo 要自备 key，star 少先小段试。 |
| [liangdabiao/comic-story-video](https://github.com/liangdabiao/comic-story-video) | 77 | 漫画面讲故事：线稿边画边说+台词气泡，110–135 秒竖屏成片；出图 AGNES 免费或 apiz 按张计费，**许可证未明确，先学方法**。 |

| [chuspeeism/dashi-animationstyle](https://github.com/chuspeeism/dashi-animationstyle) | 539 | 中文口播变 7 种画风讲解动画：纯 HTML/Canvas 代码画、无头 Chrome 逐帧合成，零生图积分，可进剪映接着剪；横屏为主。 |
| [kaomei/hand-drawn-video-prompts](https://github.com/kaomei/hand-drawn-video-prompts) | 380 | 手绘风视频提示词：口播拆 4–6 秒语义镜头，锁画风防漂移、预留字幕安全区；只出提示词，生成走 Flow/Nano Banana 花积分。 |
| [Vi7QY/screenwriter-skill](https://github.com/Vi7QY/screenwriter-skill) | 134 | 短剧编剧审稿：37–38 条铁律、第一集生死线、爽感清单、人设对照；《真假千金》送审前自查，只审不写。 |

| [syydaniel/renwei](https://github.com/syydaniel/renwei) | 47 | 口播稿去 AI 腔：改稿流程+表达库攒规则、套话/口头禅检查脚本、多音字标念稿版；配音前先把稿改得像人话。打分器依赖大先不用。 |
| [Rimagination/dy-note](https://github.com/Rimagination/dy-note) | 186 | 抖音链接转学习笔记：字幕/本地转写/评论资产包、证据分级、作者原话与评论分开；每日采样拆爆款用。内置 AI 路线要登录抖音网页版。 |
| [tance-mang/chinese-webnovel-skills](https://github.com/tance-mang/chinese-webnovel-skills) | 201 | 网文工坊 39 技能：选题→大纲→开篇→爽点→追读诊断→投稿，男女频双线+伏笔档案；终端/网页版自备模型 key。 |
| [scenario-labs/skills](https://github.com/scenario-labs/skills) | 5,974 | Scenario 官方技能包：分镜/漫剧/角色身份库/质量门禁/生成前报价；**真生成走其平台按量付费**，先借流程纪律。 |
| [Agents365-ai/video-podcast-maker](https://github.com/Agents365-ai/video-podcast-maker) | 1,760 | 讲解视频管线：中文口播稿→分段配音字幕→Remotion 按音频时钟排画面→成片；**配音走 Azure 自备 key**，可借口播规则换免费配音。 |
| [hopechen067/MapStage](https://github.com/hopechen067/MapStage) | 575 | 历史叙事地图：羊皮纸底图、路线行军、地名浮现、镜头跟旁白，内置地图合规规则；诗词地理/历史解说用，运行时联网拉瓦片。 |

| [atsicadellianef-hub/lapian](https://github.com/atsicadellianef-hub/lapian) | 5 | 导演级拉片：逐镜拉片表+逐句剧本还原+响度节奏图，换皮改编只留机制、出 Seedance 分段提示词；需 ffmpeg，复刻只作学习。 |
| [LingK9999/jianying-draft-kit](https://github.com/LingK9999/jianying-draft-kit) | 2 | 剪映专业版草稿直读直写（Windows 已验证）：120+ 接口改原生字幕/关键帧、加密草稿、备份回滚、后台渲染帧自查；先在工程副本试。 |
| [Aminark/vibe-short-video](https://github.com/Aminark/vibe-short-video) | 5 | 国风工笔有声知识短片：离线中文配音+重音字幕+纯 Python/FFmpeg 渲染，一键出成片/封面/SRT/发布文案，零 API 费。 |
| [didigu-ai/drama-dialogue-doctor](https://github.com/didigu-ai/drama-dialogue-doctor) | 1 | 短剧台词手术刀：八维诊断治播音腔/网文括号/匀速念经，标点写气口、括号换可拍动作；纯提示词零依赖。 |
| [mjch77/7sir-ai-script-audit](https://github.com/mjch77/7sir-ai-script-audit) | 1 | 剧本前审台：内容转化×AI 制作适配双层裁决、问题逐字引原文、15/30 秒可拍改写；**README 带付费推广，只用免费审稿**。 |
| [solor-ackerman/zhangjing](https://github.com/solor-ackerman/zhangjing) | 0 | 章镜：人物知情台账查提前泄密、伏笔追踪、逐镜对小说原文、导出分镜 CSV/SRT；零第三方包，长剧防穿帮。 |
| [haidrrrry/claude-remotion-skill](https://github.com/haidrrrry/claude-remotion-skill) | 1,977 | Remotion 动效手艺：10 条硬规则+17 组件+渲染后抽帧自查；片头/逐词字幕/解说小视频用。英文，需 Remotion+Claude。 |
| [harveyzhang/jianying-editor-skill](https://github.com/harveyzhang/jianying-editor-skill) | 193 | 剪映自动化安全延续版：原仓 404 后清理远程执行脚本与非公开接口；Windows 5.9/6.x 草稿、Edge TTS 字幕对齐，自动导出仅 5.9 或更低最稳。 |
| [subclip-app/community-video-editing-skills](https://github.com/subclip-app/community-video-editing-skills) | 105 | 视频剪辑技能目录：121 技能带循环预览先看再装，sha256 校验；完整体验绑定 Subclip，付费步先报积分。 |
| [egguy886/write-screenplay-skill](https://github.com/egguy886/write-screenplay-skill) | 22 | 编剧双模式：国内短剧/出海微短剧，开场站位门禁+时长估算+制作圣经，附机检脚本；star 少先试一集，生成花积分。 |
| [kurbaitaev/ghost-editor](https://github.com/kurbaitaev/ghost-editor) | 1,594 | 口播粗剪：废话录音挑最佳遍剪成竖屏成片，21 风格+逐词字幕+交付自查；**主要跑 Mac，Windows 未实测**，先学方法。 |
| [talsiach/take-one](https://github.com/talsiach/take-one) | 591 | 一句话出短片：免费纯代码路线+网页审片间，真人真景可选付费模型（花钱先报价）；README 带联盟链接别顺着注册。 |
| [riponcm/CharAI](https://github.com/riponcm/CharAI) | 28 | 2D 角色动画引擎：一个文件定角色、脚本导演动作情绪，浏览器零依赖；角色一致性零成本，卡通解说新画法小试。 |
| [021gink/short-drama-ai-skills](https://github.com/021gink/short-drama-ai-skills) | 102 | 短剧提示词技能库：分镜/角色一致性/场景/风格/审核筛查分类齐全，配合 Seedance 等平台；**许可证未标明，只学方法**。 |
| [lixiaoxiao9888-create/manju-laoli-custom-packs](https://github.com/lixiaoxiao9888-create/manju-laoli-custom-packs) | 23 | 漫剧老李定制双包：韩系电影感全流程+唯美资产分镜，纯规则包；横屏为主，生成花积分。 |
| [mangaflow-drama/mangaflow-cli-skills](https://github.com/mangaflow-drama/mangaflow-cli-skills) | 75 | 漫剧平台技能：自然语言指挥拆分镜、画布生成、剪辑导出，先审再花钱；**绑定平台，费用先核清**。 |
| [Scorpio-meow/ListenMiao](https://github.com/Scorpio-meow/ListenMiao) | 5 | 本地字幕转写：视频/录音转可校对字幕和逐字稿，数据不出本机，Docker 部署；star 少先小试。 |
| [HBAI-Ltd/Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app) | 25,445 | 短剧漫剧一站式平台：无限画布剧本分镜+3D白模预演+角色场景资产+逐镜生成，Windows EXE 本地部署；**工具免费，生成接模型 API 按量收费**。 |
| [Forget-C/Jellyfish](https://github.com/Forget-C/Jellyfish) | 7,804 | AI 短剧工作台：剧本拆解+分镜+角色一致性管理+视频生成，带 MCP；Docker 部署，生成花模型钱。 |
| [xuanyustudio/LocalMiniDrama](https://github.com/xuanyustudio/LocalMiniDrama) | 2,744 | 本地短剧助手：下载即用、数据不出本机，接 Seedance 2.0/万相/Vidu/可灵；工具免费，生成按 API 收费。 |
| [DU8866-nice/awesome-ai-drama](https://github.com/DU8866-nice/awesome-ai-drama) | 63 | AI 短剧工具大全：按剧本/分镜/一致性/生成/配音口型/剪辑/合规分类，每周刷新 star 与更新时间；找工具先查它。 |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 25,420 | 长视频切短：播客/访谈/课程自动剪成抖音小红书短片，带字幕封面文案，本地优先+MCP；AI 分析自备 key 或本地离线。 |
| [buxuku/SmartSub](https://github.com/buxuku/SmartSub) | 6,443 | 本地字幕配音一站式：转写→翻译→校对→TTS配音→烧录，本地模型离线、**全流程可免费**；云端增强可选收费。 |
| [liuzhao1225/YouDub-Desktop](https://github.com/liuzhao1225/YouDub-Desktop) | 6,053 | 视频翻译配音：识别+翻译+逐句克隆原声+保留背景音出双语成片，短剧出海英文版用；只克授权声音。 |
| [JimLiu/baocut](https://github.com/JimLiu/baocut) | 2,026 | Agent 剪辑器：agent 操作可编辑时间线做转写/字幕/翻译/配音/剪切，人审微调；**许可证未标明**，模型自备。 |
| [alibaba/lumenx](https://github.com/alibaba/lumenx) | 1,578 | 阿里开源 AI 短漫剧平台：剧本分析提取角色/场景/道具、角色三视图与场景定调图、分镜视频、多音色配音、时间线合成；MIT 可商用，**工具免费，生成接模型 API 按量收费**。和 Toonflow 对照看它怎么锁资产。 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 137,229 | 开源版 ElevenLabs：声音克隆/设计、视频配音、转写、有声书全在本机，646 种语言，有桌面版；AGPL-3.0。**只克隆自己或已授权的声音**，README 有付费入口别顺着付费。 |
| [YILS-LIN/short-video-factory](https://github.com/YILS-LIN/short-video-factory) | 6,566 | 桌面短视频工厂：AI 一键生成产品营销与泛内容短视频、批量自动剪辑，Windows/macOS 中文界面；AGPL-3.0，生成可能接模型 API 花钱。 |
| [dramaclaw/dramaclaw](https://github.com/dramaclaw/dramaclaw) | 5,216 | 通用 AIGC 视频引擎：剧本→分镜→资产→成片流水线，漫剧/广告/电商都能做；Elastic License 2.0（可自用可卖成品，不能包装成 SaaS），生成接模型 API 花钱。 |
| [shuyu-labs/BigBanana-AI-Director](https://github.com/shuyu-labs/BigBanana-AI-Director) | 2,524 | 大香蕉漫剧工场：先锁角色/场景资产再用首尾关键帧控镜头，反对抽卡；**PolyForm 非商业免费，商用需授权**，模型调用按量付费，README 带付费课程广告。 |
| [xixihhhh/clipforge](https://github.com/xixihhhh/clipforge) | 1,791 | 电商短视频工具：一张产品图出带货视频，免密钥本地改字幕价格，导出 SRT/VTT 与剪映草稿，带 MCP 和 Agent Skill；AGPL-3.0，AI 生成镜头接 API 可能计费。 |

## 自动化 / n8n

| 技能 | Star | 保存了什么 / 能干什么 |
| --- | --- | --- |
| [czlonkowski/n8n-skills](https://github.com/czlonkowski/n8n-skills) | 6,767 | n8n-mcp 的配套技能库：14 个技能教 AI 建生产级 n8n workflow（表达式、校验、节点配置、部署），和 n8n-mcp 配对用。**2026-12-08 大更新：n8n 3.x 自托管模板 + 升级指南**，自部署按 3.x 模板来。 |
| [enescingoz/awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates) | 26,701 | 280+ 个 n8n workflow JSON 模板，含 Instagram/X 社媒分类；下载单个 .json 导入改凭证就能用，导入前先检查。 |
| [faloppad/agent-social-calendar](https://github.com/faloppad/agent-social-calendar) | 1 | 多账号社媒日历：策略文件 + Agent 写稿排期 → Airtable 人工批 → 定时发（X/Instagram/Threads 等），n8n 可选接入；**许可证未确认**，先读审批流程。 |
| [walidboulanouar/n8n-claude-code-template](https://github.com/walidboulanouar/n8n-claude-code-template) | 24 | n8n 建造脚手架：入职 Agent 问 6 问自动配置 + 7 个 n8n skills + n8n-mcp 预配置，说 hey 就开工；**许可证未确认**，前提先有 n8n 实例。 |
| [n8n-io/self-hosted-ai-starter-kit](https://github.com/n8n-io/self-hosted-ai-starter-kit) | 15,445 | n8n 官方自托管套件：Docker 一条命令起 n8n + Ollama 本地模型 + Qdrant + PostgreSQL；**前提先装 Docker，官方定位快速验证非生产**。 |
| [EtienneLescot/n8n-as-code](https://github.com/EtienneLescot/n8n-as-code) | 1,682 | n8n 当代码管：537 节点 schema、7,700+ 模板、workflow 转 TypeScript、Git 同步与回滚；接单交付留版本用。 |
| [freddy-schuetz/n8n-claw](https://github.com/freddy-schuetz/n8n-claw) | 566 | 跑在 n8n+PostgreSQL 上的自托管 agent：Telegram 对话、自造 MCP 工具、记忆提醒；**前提 Docker+自备 LLM key**。 |
| [haunchen/n8n-skills](https://github.com/haunchen/n8n-skills) | 426 | n8n 节点百科：545 节点文档+20 模板+30 社区包，查参数荐组合；**许可证未确认**，前提先有 n8n 实例。 |

## 广告 / 日常提效

| 技能 | Star | 保存了什么 / 能干什么 |
| --- | --- | --- |
| [Ryze-AI-Adgent/meta-ads-skills](https://github.com/Ryze-AI-Adgent/meta-ads-skills) | 166 | Meta 广告审计：读 Ads Manager 导出的 CSV，找烧钱广告组、判素材疲劳、解读 A/B 测试；不用接 Ryze 也能用全套，想拉实时数据才需要接。 |
| [tadshino/free-model-rotation-skill-for-ai-agents](https://github.com/tadshino/free-model-rotation-skill-for-ai-agents) | 55 | 免费模型轮换运维：月次调查、钉死使用顺序、周度微型基准，防免费额度悄悄变、网关悄悄换模型；免费路线走得稳的制度。日文 README，有英文版。 |
| [nengong/download-anything](https://github.com/nengong/download-anything) | 284 | 全能下载 + 结构化归档：分享口令丢进去，视频/字幕/封面/独立音轨一次落盘，ffprobe 校验完整性；抖音采样下载参考视频正用得上。只作学习参考，别直接发布。 |
| [aronhy/marketing-skill-hub](https://github.com/aronhy/marketing-skill-hub) | 285 | 海外营销技能库（中英双语）：Meta/Google/TikTok 广告、UGC 拆解、投放复盘；广告复盘发截图就行，不用接账号。**许可证未确认**，出海取向，国内规则不适用。 |
| [ChefZihengChen/text-to-collage](https://github.com/ChefZihengChen/text-to-collage) | 31 | 文字变抽象拼贴封面：博物馆馆藏原图、13 种构图，不用生图模型、不用 API key；8 分钟出 2400×2400 母版 + 5 种尺寸。诗词/解说封面用。**许可证未确认**。 |
| [op7418/guizang-social-card-skill](https://github.com/op7418/guizang-social-card-skill) | 8,490 | 小红书图文 + 公众号封面对：28 个版式骨架、11 个品类适配，单文件 HTML 出 PNG；红楼梦小红书引流、诗词图文用。AGPL-3.0。 |
| [lucky-Luor/bilibili-douyin-notes](https://github.com/lucky-Luor/bilibili-douyin-notes) | 227 | 抖音/B站/YouTube/小红书视频一键转 Markdown 笔记：字幕抓取 + 本地语音识别，免登录、不调付费 API；抖音采样拆爆款用。 |
| [UnderleveledBuilder/awesome-social-media-skills](https://github.com/UnderleveledBuilder/awesome-social-media-skills) | 400 | 自媒体技能大字典：390 个项目 + 54 个工具，抖音/小红书/X 等全平台，清单本身可当 finder skill 用；装前逐个核 README。 |
| [threerocks/article2media](https://github.com/threerocks/article2media) | 688 | 一篇文章/一条视频变全套：小红书图文+长图+公众号+口播视频，零 npm 依赖；AI 插画要出图能力（Codex 登录或付费 key）。 |
| [Jesseovo/last30days-skill-cn](https://github.com/Jesseovo/last30days-skill-cn) | 2,381 | 中文互联网近 30 天研究：微博/小红书/B站/知乎/抖音等 8 平台热点，报告附原始来源；选题前先看趋势。 |
| [liuhaisi2026212-maker/taishang-laojun](https://github.com/liuhaisi2026212-maker/taishang-laojun) | 790 | 抖音/小红书口播炼丹炉：找对标拆爆款→选题→口播稿→复盘，带发前合规排雷；**CC BY-NC 非商用**，学方法可以。 |
| [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) | 32,168 | 设计 skill：92 种风格库、小红书 3:4 图文组、可编辑 PPTX、信息图、动画；MIT 商用免费。红楼梦小红书引流、诗词图文用它出。 |
| [minghe36/haoone-app](https://github.com/minghe36/haoone-app) | 676 | AI 专业字幕软件：本地转录 + 词语级对齐 + 文稿匹配 + skill 封装；**基础免费、增强买断、远程转录计费**，先用免费部分。 |
| [oil-oil/oil-cover](https://github.com/oil-oil/oil-cover) | 343 | 视频封面 skill：选帧分析一次出小红书 3:4 + B站 4:3 + 16:9 三画幅；**脚本模式要 ZenMux key，Agent 自主模式零 key**。 |
| [chengyi-ai/native-subtitle-quote-image](https://github.com/chengyi-ai/native-subtitle-quote-image) | 3,044 | 视频字幕长图：台词定位+精确取帧+拼图质检，原生字幕只裁画面不重绘；每集金句长图发小红书引流。 |
| [xianyu110/ecommerce-video-skills](https://github.com/xianyu110/ecommerce-video-skills) | 186 | 电商带货 13 个技能：一张商品图→钩子分镜→edge-tts 配音→ffmpeg 本地成片 9:16，零 API key；带货变现的现成管线。 |
| [imraywang/rayskills](https://github.com/imraywang/rayskills) | 417 | 中文内容 9 件套：长文/口播稿/科普稿/封面/解说视频一路做到公众号和 X 草稿箱，只做草稿不代发；**CC BY-NC 非商用**。 |
| [Jane-xiaoer/xiaoer-wx-svg](https://github.com/Jane-xiaoer/xiaoer-wx-svg) | 267 | 公众号纯 SVG 动效长图：滑动动画不用视频/GIF，附实测"公众号会删什么"规则文档；推草稿箱要 AppID+IP 白名单，或用粘贴台。 |
| [yinhcao/yinchao-ai-music-skill](https://github.com/yinhcao/yinchao-ai-music-skill) | 25 | AI 音乐生成：文字/歌词出完整歌曲、BGM、续写，中文咬字是卖点；**走音潮平台 API，免费额度未核实**，商用看平台条款。 |
| [PenglongHuang/chinese-novelist-skill](https://github.com/PenglongHuang/chinese-novelist-skill) | 6,398 | 中文长篇小说写作：三层问答定大纲、偏好记忆、中断续写、逐章校验，10–50 章写完；README 带中转赞助别顺着注册。 |
| [white0dew/XiaohongshuSkills](https://github.com/white0dew/XiaohongshuSkills) | 3,675 | 小红书自动化：发布/检索/数据导出；**⚠️ 作者明说有封号风险，只用检索和数据抓取，发布手动，自动点赞评论不要用**。 |
| [oil-oil/xhs-check](https://github.com/oil-oil/xhs-check) | 128 | 小红书发前过审：查字幕/画面 OCR/标题封面，给时间码和改法，本地跑无需密钥；规则含作者经验，当提醒不当保证。 |
| [oil-oil/oil-subtitle](https://github.com/oil-oil/oil-subtitle) | 139 | 中文字幕全流程：转录校对预览烧录 + 个人词库越用越准；**走百炼 ASR 自备 key 按量付费，许可证未标明**。 |
| [kangarooking/cangjie-skill](https://github.com/kangarooking/cangjie-skill) | 13,802 | 仓颉蒸馏：把书/长视频/播客的方法论蒸馏成可调用技能，带增量更新与回滚；只蒸馏方法，别整段搬受版权原文分发。 |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 66,756 | 营销技能库：转化优化/文案/SEO/分析/增长，英文偏海外市场；README 带课程广告别顺着买。 |
| [Affitor/affiliate-skills](https://github.com/Affitor/affiliate-skills) | 850 | 联盟营销 52 技能八阶段：选品调研→推广帖→落地页→追踪优化；英文偏海外，守广告标识规则。 |
| [yanhua1010/self-media-content-workflow](https://github.com/yanhua1010/self-media-content-workflow) | 787 | 自媒体全流程 10 技能：选题到发布包、五道人工审批门、默认不自动发；海外趋势模式走付费 API 不用即可。 |
| [blader/humanizer](https://github.com/blader/humanizer) | 82,196 | 去 AI 味：26 种 AI 腔模式改写英文文本，可模仿本人语气；Fiverr 英文文案用，中文效果未验证。 |

| [JuneYaooo/self-media-compliance-review](https://github.com/JuneYaooo/self-media-compliance-review) | 152 | 发布前合规审核：六平台规则参考+本地视频证据包，Pass→Blocker 五级风险带时间码；默认本地零费用，实时证据走付费 API 可选。 |
| [lonely-dance-lab/viral-topic-distill](https://github.com/lonely-dance-lab/viral-topic-distill) | 395 | 爆款选题蒸馏：YouTube/TikTok/Reddit 爆款+热评数据出 10 个选题；走 Monid 接口要 Key，海外平台免费、国内平台按次付费。 |
| [helloianneo/ian-xhs-carousel](https://github.com/helloianneo/ian-xhs-carousel) | 372 | 小红书图文排版：20 母版 3:4 轮播图，先分镜确认再出图，浅/深两版；产品界面风。 |

| [chubbyguan/chubbyskills](https://github.com/chubbyguan/chubbyskills) | 1,385 | 中文全渠道采集入库：抖音/B站/小红书/公众号/X/播客存成带出处的 Markdown 知识库，字幕优先免 GPU，订阅调度+每日简报+MCP；核心零 key，抖音转录要重依赖，云转录可选付费。抖音采样存参考正用得上。 |

| [ziguishian/xhs-visual-director-skill](https://github.com/ziguishian/xhs-visual-director-skill) | 1,677 | 小红书视觉导演：24 种风格、先问 10 问、先出样例图确认再整套出图，附提示词记录和自检清单；真出图花模型积分。 |
| [LunarXuan/image-prompt-reverse](https://github.com/LunarXuan/image-prompt-reverse) | 1,567 | 图片反推提示词：整图复现/画风迁移/构图复用/定点修词，拆骨架与画风指纹；GPL-3.0，只学画风构图别整图复刻商用。 |
| [GiMi-Xiaomi/gimi-illustration-skill](https://github.com/GiMi-Xiaomi/gimi-illustration-skill) | 740 | 文章/口播配图：三种风格、自定义 IP 跨图不换脸；默认 Gimi 形象不在 MIT 范围，录自己的 IP 更稳。 |
| [atian-create/lingzao-skill](https://github.com/atian-create/lingzao-skill) | 316 | 灵造创作者研究：对标账号筛选、爆款拆解、账号诊断、发布复盘；基础免费，详细分析/生图接 API 积分付费。 |
| [mahaonanStart/novel-anti-ai-polish](https://github.com/mahaonanStart/novel-anti-ai-polish) | 67 | 中文网文去 AI 味：650 部经典统计模型、零依赖本地体检；**非商用许可证，个人免费**。 |

| [zhuyansen/agent-skills-hub](https://github.com/zhuyansen/agent-skills-hub) | 536 | 技能目录站：267,000+ 项目 10 维评分+安全评级、8 小时刷新；找技能先看评级，装前仍过 SkillSpector。 |
| [JuneYaooo/xhs-writer-skill](https://github.com/JuneYaooo/xhs-writer-skill) | 240 | 小红书笔记生成器：卖点分析+爆款拆解+5 种标题公式+9:16 卡片组；**图生图自备 API key**，没 key 出纯文字卡片。 |
| [37800556-boop/product-story-skill](https://github.com/37800556-boop/product-story-skill) | 134 | 剧情带货编剧：商品→60–90 秒情感短片故事线，11 条案例+12 类情节；纯文本零依赖，产品数据别编。 |

| [seo-skills/seo-audit-skill](https://github.com/seo-skills/seo-audit-skill) | 1,288 | SEOmator 网站审计：398 条规则 20 类别出评分+优先级报告，CLI/桌面/skill 三形态；可打包成网站体检接单服务，只审授权站。 |
| [quyiting/xiaohongshu-skills](https://github.com/quyiting/xiaohongshu-skills) | 0 | 小红书双技能：写笔记流水线（只存草稿永不自动发布）+ 只读数据复盘闭环；配图自备生图 key，复盘偏 macOS。 |
| [cathyzhang0905/wechat-article-reader](https://github.com/cathyzhang0905/wechat-article-reader) | 2 | 公众号文章阅读器：链接变干净 Markdown 带出处、零依赖本机读取、可存 Obsidian；读不了付费/粉丝专属内容。 |
| [mcncarl/yichen-research-skill](https://github.com/mcncarl/yichen-research-skill) | 242 | 16 平台调研：抖音/小红书等找真实帖子评论，报告带原帖链接，免费来源优先；付费数据可选、先报价需批准。 |
| [mao5532123/creator-ledger](https://github.com/mao5532123/creator-ledger) | 1 | 作品账本：抖音/小红书/B站数据填 Excel，首日/72h/7天对照+38 条诊断规则；自动同步实验中，数据留本机。 |
| [cb274709726/short-video-factors](https://github.com/cb274709726/short-video-factors) | 1 | 爆款因素分析：62 项有出处因素逐项审选题/脚本/分镜，附本地 CSV 对照；**许可证未标明，只学方法**。 |
| [oil-oil/oil-video](https://github.com/oil-oil/oil-video) | 80 | 动效讲解视频：免费 3 种风格（白板/macOS/iOS，MIT 可商用），中文说明；完整功能 Pro 付费，先用免费版。 |
| [Jackywxsz/motioncool](https://github.com/Jackywxsz/motioncool) | 258 | 中文讲解动画：口播稿变动画先看关键帧再本地导出，免费 3 套画风；**Pro ¥59 解锁 11 套，竖屏画风在 Pro**。 |
| [mcncarl/yichen-skills](https://github.com/mcncarl/yichen-skills) | 5,603 | 中文收藏导出：抖音/小红书收藏、公众号文章导出、音视频转文字；**个人非商业免费，商用需许可**。 |
| [wxkingstar/SpecFusion](https://github.com/wxkingstar/SpecFusion) | 86 | 国内开放平台 API 文档检索：20 平台 65,600+ 篇文档在 agent 里直接搜，零配置；对接国内平台查参数用。 |
| [jnMetaCode/agency-agents-zh](https://github.com/jnMetaCode/agency-agents-zh) | 22,966 | 中文专家角色库：328 个 AI 专家（22 部门，含 67 个小红书/抖音/微信等中国市场原创），按需点名干活；README 带赞助广告别顺着注册。 |
| [gitcoffee-os/postbot](https://github.com/gitcoffee-os/postbot) | 1,919 | 多平台同步发布：文章/笔记/图片/视频/音频一键发到微信/微博/头条/小红书/知乎/视频号/抖音/快手/B站等；Apache-2.0。**只发自己账号、守平台规则，别群发刷量，有封号风险。** |

## 网络安全

| 技能 | Star | 保存了什么 / 能干什么 |
| --- | --- | --- |
| [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) | 33,582 | 漏洞扫描器，3000+ 社区模板；安全接单的吃饭工具，可自己写检测模板。只在授权范围内用。 |
| [elementalsouls/Claude-OSINT](https://github.com/elementalsouls/Claude-OSINT) | 3,255 | 8 个 OSINT 侦察技能：100+ 侦察能力、80 条密钥正则、80+ dork；先把目标资产和暴露面摸清再动手，补上挖洞前的侦察一环。只在授权范围内用。 |
| [H-mmer/pentest-agents](https://github.com/H-mmer/pentest-agents) | 1,426 | 50 个 Agent 的漏洞赏金全套框架：26 条命令、19 个 CLI 工具、2 个 MCP 服务器（16 个赏金平台）；先验证再报告、查重复再提交。**未声明开源许可证**，先读方法论，别整套部署。 |
| [MyuriKanao/src-hunter-skill](https://github.com/MyuriKanao/src-hunter-skill) | 657 | 中文 SRC/众测挖洞 skill：19 个攻击 playbook、305 个 payload、263 个 WAF 绕过、2,887 份 H1 案例；国产组件指纹，最对补天胃口。**仓库已归档**，内容冻结但照常用。只在授权范围内用。 |
| [yeswehack/claude-kit](https://github.com/yeswehack/claude-kit) | 407 | YesWeHack 官方报告插件：常驻纪律层防编造 + `/ywh:write` 起草、`/ywh:triage` 投递前 verdict、`/ywh:gotchas` 按类别查证据标准；专治夸大影响和 CVSS 虚高。GPL-3.0。 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 36,767 | 85 个挖洞技能 + 16 条命令：58 个 hunt-* 技能（681 份 H1 报告提炼）、企业边界攻击矩阵（Entra/Okta/vCenter）、七问验证关卡；安全路线分量最重的一个。只在授权范围内用。 |
| [Awarexone/web3-bug-bounty-hunting-ai-skills](https://github.com/Awarexone/web3-bug-bounty-hunting-ai-skills) | 209 | Web3/智能合约赏金技能：2,749 份 Immunefi 报告提炼的 10 大漏洞类别、grep 武器库、18 个 Foundry PoC 模板、Slither/Aderyn MCP；补上 Web3 赏金一块。只在授权范围内用。 |
| [NULL200OK/null200ok-bug-bounty-skill](https://github.com/NULL200OK/null200ok-bug-bounty-skill) | 42 | 单个 105 KB 的 SKILL.md，把 6 个安全技能库浓缩成一份：打 `NULL200OK` 一句话激活，recon/12+ 类漏洞/Web3/报告全套；图便携，内容和已收的重叠。只在授权范围内用。 |
| [Awarexone/public-skills-builder](https://github.com/Awarexone/public-skills-builder) | 267 | 造技能的工具：喂 500+ 份公开赏金报告，自动生成 18 个漏洞类别的技能文件；可定期刷新打法。**需要 Anthropic API key（按量付费）**，先小批量试成本。 |
| [riomulyadi/bug-slop](https://github.com/riomulyadi/bug-slop) | 7 | 赏金验真：提交前先证伪，专杀 AI 味误报（双账号验 IDOR、200 OK 看正文、拦教科书式非漏洞）；和 Claude-BugHunter 前后手：一个找洞、一个验。只在授权范围内用。 |
| [mdpsec/bug-bounty-hunting-prompts](https://github.com/mdpsec/bug-bounty-hunting-prompts) | 1,045 | 证据优先的赏金提示词序列，可装成 skills；不含私有工具链需自适配。**许可证未确认**，只在授权范围内用。 |
| [transilienceai/communitytools](https://github.com/transilienceai/communitytools) | 650 | 26 个渗透技能 + Kali Docker 一键环境（侦察到报告）；Docker 启动带跳过权限参数，自己用建议去掉。只在授权范围内用。 |
| [Zyrexnn/Cybermes](https://github.com/Zyrexnn/Cybermes) | 1,108 | 自主攻防框架：200+ playbook + MCP + PoC 验证门禁 + 自动报告，支持 Windows 原生；**需自备模型 API key，README 带中转返利推广别顺着注册**。只在授权范围内用。 |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | 29,645 | NVIDIA 官方技能安全扫描器：装第三方 skill 前扫漏洞/恶意模式/提示注入；抽查 26.1% 技能有漏洞。以后新技能入库前先过它。 |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | 87,082 | Cloudflare 官方代码审计技能：整库审计+六阶段复核，报告带攻击路径和独立 verdict；**运行花模型钱（中等仓库约 $17–51）**，只在授权范围内用。 |
| [Tencent/AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard) | 8,077 | 腾讯朱雀实验室 AI 红队平台：技能/MCP/Agent/基础设施扫描+越狱评估；扫描要自备模型 key，平台无鉴权别上公网。只在授权范围内用。 |
| [snyk/agent-scan](https://github.com/snyk/agent-scan) | 3,395 | Snyk 官方扫描：自动发现本机 agent/MCP/技能扫 14 类风险；需免费 token 有日额度，不信任的 MCP 配置先放沙箱。 |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 37,521 | 818 个网络安全技能、34 个领域、映射 MITRE/NIST 等 6 框架；社区项目与 Anthropic 无关，按领域挑单个装、装前先扫。只在授权范围内用。 |
| [yaklang/hack-skills](https://github.com/yaklang/hack-skills) | 2,872 | yaklang 官方黑客技能库：102 个深度技能、14 个安全领域，总入口→分类→深度渐进加载，中文文档+在线检索站。只在授权范围内用。 |
| [26zl/cybersec-toolkit](https://github.com/26zl/cybersec-toolkit) | 124 | 安全工具箱：670+ 工具 + 880 技能 + MCP 沙箱执行（默认隔离、外部目标默认关）；体量大先只装技能，别在主力机整套装。只在授权范围内用。 |
| [Netw0rkNoob/VulnClaw](https://github.com/Netw0rkNoob/VulnClaw) | 4,094 | 中文 AI 渗透 CLI：自然语言走侦察→漏洞发现→PoC 验证→报告；**需自备模型 key 按量付费**，只在授权范围内用。 |
| [trailofbits/skills](https://github.com/trailofbits/skills) | 9,022 | Trail of Bits 官方技能市场：智能合约安全、代码审计、C/C++ 审查；CC BY-SA，只在授权范围内用。 |
| [ljagiello/ctf-skills](https://github.com/ljagiello/ctf-skills) | 3,900 | CTF 全套技能：Web/pwn/密码学/逆向/取证/OSINT/AI 安全；练基本功，只在靶场内用。 |
| [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) | 5,036 | NVIDIA 技能评测：质量/安全/兼容性打分 + 装前装后效果对比，基础档无 key；和 SkillSpector 配对。 |
| [samugit83/redamon](https://github.com/samugit83/redamon) | 3,844 | 自托管 AI 渗透平台：攻击面图谱+审批门+修复 PR；**很重（7GB 内存/80GB 磁盘）先别装**，有服务器再部署。只在授权范围内用。 |
| [killvxk/cybersecurity-skills-zh](https://github.com/killvxk/cybersecurity-skills-zh) | 64 | 安全技能库中文翻译版 734+：查打法少语言关；数量少于英文原版，以原版为准。只在授权范围内用。 |

| [gadievron/raptor](https://github.com/gadievron/raptor) | 4,138 | 自主攻防研究框架：攻击面测绘→静态分析→八阶段可利用性验证→PoC+补丁，供应链检查出 SBOM，自带沙箱防恶意仓库；**很重、LLM 分析花模型钱**，只在授权范围内用。 |

| [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill) | 46,687 | 逆向技能路由包：45 模块+44 路由规则，APK/二进制/JS 加密/CTF/渗透自动选工具链出证据报告；需 JDK/Node/Python，README 带赞助广告别顺着注册，只在授权范围内用。 |
| [WP-Security-Checklist/skill](https://github.com/WP-Security-Checklist/skill) | 1 | WordPress 安全体检：审计/讲解双模式，逐项证据+修复法，正对 Fiverr Gig A；star 小，只审授权站、默认只读。 |
| [mghdotco/web-audit-skills](https://github.com/mghdotco/web-audit-skills) | 0 | 网站审计 7 技能：性能/SEO/安全头/WordPress 等，零依赖零 key 统一报告；star 为 0 先在自己站试，只审授权站。 |
| [briiirussell/cybersecurity-skills](https://github.com/briiirussell/cybersecurity-skills) | 584 | 防守审计技能包：OWASP/API/依赖/云审计+报告模板，不懂安全也能跑；推自家扫描服务不用不影响，只在授权范围内用。 |
| [engrshoaibh/owasp-security-audit-skill](https://github.com/engrshoaibh/owasp-security-audit-skill) | 19 | OWASP 审计技能：陌生项目先审再跑、新项目安全起步；star 少，只审授权项目。 |
| [screem500/prompt-injection-auditor](https://github.com/screem500/prompt-injection-auditor) | 19 | 提示词注入审计：静态扫描+攻击目录+防御清单，查自己的提示词防不防注入；红队载荷只在授权系统用。 |
| [wpscanteam/wpscan](https://github.com/wpscanteam/wpscan) | 9,926 | WordPress 安全扫描器：扫核心/插件/主题已知漏洞，配漏洞数据库，有 Docker 镜像；Fiverr WP 检查 Gig 的核心武器。**只扫授权站点，漏洞库 API 有免费额度限制。** |
| [topscoder/nuclei-wordfence-cve](https://github.com/topscoder/nuclei-wordfence-cve) | 1,314 | WordPress 漏洞模板库：96,616 条核心/插件/主题 CVE 检测模板，每日自动更新，配 nuclei 一行命令扫描；MIT。**只扫授权站点，先按严重程度过滤别全量跑。** |

## CSDN 热门榜单 Top 10（2026-12-06，截图核实）

来源：CSDN 星图AI 文章截图，按累计安装量排。10 个全部在 GitHub 上核实到仓库和 SKILL.md；收录 9 个，1 个因底层服务付费未收录。完整核实记录：[sweeps/csdn-top10-2026-12-06.md](sweeps/csdn-top10-2026-12-06.md)。

| 分类 | 技能 | 保存了什么 / 能干什么 |
| --- | --- | --- |
| 找技能 | [find-skills](https://github.com/vercel-labs/skills)（42,497 star，440万安装） | “帮你找 skill 的 skill”：说出你要干什么，它搜出该装什么。不知道装哪个时先问它。 |
| 视频制作 | [hyperframes-cli](https://github.com/heygen-com/hyperframes)（160万） | HeyGen 全家桶命令行入口：建项目、改时间线、预览、渲染全走命令行，能进自动化流水线。 |
| 视频制作 | [hyperframes](https://github.com/heygen-com/hyperframes)（160万） | 做、改、渲染视频的主技能：改 HTML 就能逐帧改，渲染结果每次一致；竖屏短片直接支持。 |
| 视频制作 | [media-use](https://github.com/heygen-com/hyperframes)（150万） | 全家桶素材处理件：音乐、音效、图片、配音、数字人、字幕、抠图、调色收成一个入口。 |
| 视频制作 | [hyperframes-registry](https://github.com/heygen-com/hyperframes)（140万） | 约 450 个现成视频块和组件（转场、贴片、标题、字幕、图表），找现成的改改就能用。 |
| 浏览器自动化 | [agent-browser](https://github.com/vercel-labs/agent-browser)（55,674 star，160万） | 让 AI 自己开浏览器干活：填表、抓数、巡检、截图；你动嘴它动手。 |
| 方案复盘 | [grill-me](https://github.com/mattpocock/skills)（160万） | 像面试官一样盘问你的方案，把漏洞一个个问出来；投稿大纲、剧本结构先给它盘一遍。 |
| 方案复盘 | [grill-with-docs](https://github.com/mattpocock/skills)（130万） | grill-me 升级版：盘问的同时把讨论过程自动整理成文档存下来。 |
| 社媒运营 | [reddit-automation](https://github.com/flowkit-labs/skills)（52 star，150万） | Reddit 运营自动化：找真正需要你产品的人，起草回复；只产草稿不自动发，每条都要人过目。注意平台红线，别当水军用。 |

未收录：design-mobile-apps（一句话出手机 App 设计稿）——技能本身免费，但底层 Sleek 服务持续用要 Pro 套餐（$69/月），免费试用只有约一次，按“只收免费可用”的规矩先不收。

## 扫荡记录

- 2026-12-06 第一轮：[sweeps/sweep-2026-12-06.md](sweeps/sweep-2026-12-06.md)（13 条，逐个核过 star 数和 README）
- 2026-12-06 CSDN 榜单：[sweeps/csdn-top10-2026-12-06.md](sweeps/csdn-top10-2026-12-06.md)（10 条，收录 9 个）
- 2026-12-07 第二轮：[sweeps/sweep-2026-12-07.md](sweeps/sweep-2026-12-07.md)（11 条，短剧垂类大丰收 + n8n 配套技能）
- 2026-12-08 第三轮：[sweeps/sweep-2026-12-08.md](sweeps/sweep-2026-12-08.md)（6 条，安全链条补齐 recon→挖洞→报告 + 短剧剧本引擎与连载记忆）
- 2026-12-09 第四轮：[sweeps/sweep-2026-12-09.md](sweeps/sweep-2026-12-09.md)（5 条，安全收官：36,767 star 的 Claude-BugHunter 大包 + Web3 智能合约赏金 + 单文件便携版 + 自己造技能的工具；视频补 5,001 风格提示词库）
- 2026-12-10 第五轮：[sweeps/sweep-2026-12-10.md](sweeps/sweep-2026-12-10.md)（9 条，短剧生产链补齐：喂鱼 AI 剪辑 451 star + ReelCue 参照配乐 + 抖音拆爆款 + 剧本合规自查 174 条规则；另补 Meta 广告审计和免费模型轮换；n8n-skills 出 3.x 自托管大更新）
- 2026-12-11 第六轮：[sweeps/sweep-2026-12-11.md](sweeps/sweep-2026-12-11.md)（15 条，“代码做视频”三条新路：cinematic-skill 纯代码叙事片 1,748 star + motlab 视频引擎 716 star + 3D 卡通短片 649 star；另补分镜审计、小说改编、剪映精剪、下载归档、赏金验真、社媒日历；ReelCue 197→209 star）
- 2026-12-12 第七轮：[sweeps/sweep-2026-12-12.md](sweeps/sweep-2026-12-12.md)（15 条，短剧剧本引擎 0xsline/short-drama 1,743 star + 小红书图文 guizang-social-card 8,490 star + 中文热点研究 2,381 star；另补抖音转笔记、ComfyUI 全控制、本地对口型口播、安全提示词库、n8n 脚手架；cinematic-skill 1,748→1,792 star）
- 2026-12-13 第八轮：[sweeps/sweep-2026-12-13.md](sweeps/sweep-2026-12-13.md)（12 条，huashu-design 设计 32,168 star + 剪映小助手 capcut-mate 2,287 star + 漫剧老李全流程 3,834 star + 汉风工笔配方；另补 n8n 官方自托管套件、n8n-as-code、字幕软件、封面 skill、口播动效、知识短片、安全框架）
- 2026-12-14 第九轮：[sweeps/sweep-2026-12-14.md](sweeps/sweep-2026-12-14.md)（9 条，OpenMontage 视频生产系统 87,416 star + NVIDIA SkillSpector 技能安全扫描 + ffmpeg-skill 本地剪辑 16,478 star；另补上美影配方、字幕长图、带货视频、网文清单、Cloudflare 审计、818 个安全技能库）
- 2026-12-15 第十轮：[sweeps/sweep-2026-12-15.md](sweeps/sweep-2026-12-15.md)（13 条，视频逆向拆解反推提示词 767 star + 51,514 star 技能大字典 + yaklang 官方 hack-skills 2,872 star；另补纯代码解说画风库、数字人口播、公众号动效长图、中文内容九件套、AI 音乐、质量排名技能目录、技能蒸馏）
- 2026-12-16 第十一轮：[sweeps/sweep-2026-12-16.md](sweeps/sweep-2026-12-16.md)（15 条，video-shotcraft 代码宣传片 27,282 star 可导出剪映草稿 + zenstory 视频解说包零依赖出剪映草稿 + 小红书发前过审检查；另补火柴人动画、中文小说写作、Seedance 实证提示词库、真人感分镜六支柱、安全工具箱）
- 2026-12-17 第十二轮：[sweeps/sweep-2026-12-17.md](sweeps/sweep-2026-12-17.md)（13 条，OnlyShot 短剧流水线 dry-run 先算积分 + 故事工坊直达剪映草稿 + OpenCreator 创作者工作台 15,109 star；另补视频逆向测量、Seedance 官方语法、漫剧 21 题材、视频转笔记、仓颉蒸馏、营销技能库、中文渗透 CLI）
- 2026-12-18 第十三轮：[sweeps/sweep-2026-12-18.md](sweeps/sweep-2026-12-18.md)（15 条，rea-video 逐镜逆向 19,887 star + oh-story 网文扫榜拆文 9,513 star + OpenShorts 长切短自托管 10,650 star；另补 99 种代码电影风格、艺术动画、Trail of Bits 官方安全技能、CTF 技能包、NVIDIA 技能评测、n8n 自托管 agent、联盟营销技能包）
- 2026-12-19 第十四轮：[sweeps/sweep-2026-12-19.md](sweeps/sweep-2026-12-19.md)（8 条，手绘故事动画 2,627 star + 短剧生产总控状态管理 + 自媒体全流程五道审批门；另补知识短片、女频短剧技能、去 AI 味 82,196 star、AI 渗透平台、安全技能中文版）
- 2026-12-20 第十五轮：[sweeps/sweep-2026-12-20.md](sweeps/sweep-2026-12-20.md)（6 条，发布前合规审核六平台五级风险 + 影视策划评估 31 技能 + 爆款选题数据化；另补开源模型视频工具箱、小说改互动影游、小红书图文排版）
- 2026-12-21 第十六轮：[sweeps/sweep-2026-12-21.md](sweeps/sweep-2026-12-21.md)（8 条，中文全渠道采集入库 1,385 star + 拉片拆镜实测节奏 1,295 star + 代码动画风格库 341 种 2,141 star；另补剪映自动化、导演技能、小说多角色配音、漫画面讲故事、自主攻防框架 RAPTOR）
- 2026-12-22 第十七轮：[sweeps/sweep-2026-12-22.md](sweeps/sweep-2026-12-22.md)（9 条，逆向技能路由大包 46,687 star 核完入库 + 小红书视觉导演 1,677 star + 图片反推提示词 1,567 star；另补风格动画、手绘提示词、编剧审稿、口播配图、灵造研究、去 AI 味）
- 2026-12-23 第十八轮：[sweeps/sweep-2026-12-23.md](sweeps/sweep-2026-12-23.md)（9 条，口播去 AI 腔 renwei + 抖音转笔记 DyNote 186 star + 网文工坊 39 技能；另补 Scenario 官方包 5,974 star、讲解视频管线、历史叙事地图、技能目录站、小红书笔记生成器、剧情带货编剧）
- 2026-12-24 第十九轮：[sweeps/sweep-2026-12-24.md](sweeps/sweep-2026-12-24.md)（9 条，导演级拉片 lapian + Windows 剪映草稿直读直写 + 国风工笔离线短片；另补台词手术刀、剧本前审台、章镜知情台账、SEO 审计接单、小红书写复盘闭环、公众号阅读器）
- 2026-12-25 第二十轮：[sweeps/sweep-2026-12-25.md](sweeps/sweep-2026-12-25.md)（9 条，Remotion 动效技能 1,977 star + 16 平台真实评论调研 + 剪映安全延续版；另补腾讯 AI 红队平台 8,077 star、Snyk 扫描、n8n 节点百科、作品账本、爆款因素、视频技能预览目录）
- 2026-12-26 第二十一轮：[sweeps/sweep-2026-12-26.md](sweeps/sweep-2026-12-26.md)（9 条，国内/出海双模式编剧 + WordPress 安全体检接单 + 零依赖网站审计；另补口播粗剪 1,594 star、一句话出短片、2D 角色动画、防守审计包、中文讲解动画两条）
- 2026-12-27 第二十二轮：[sweeps/sweep-2026-12-27.md](sweeps/sweep-2026-12-27.md)（8 条，中文收藏导出 5,603 star + 短剧提示词技能库 + 本地字幕转写；另补漫剧老李定制双包、MangaFlow 平台技能、国内开放平台 API 检索、安全审计两件套）
- 2026-12-28 第二十三轮：[sweeps/sweep-2026-12-28.md](sweeps/sweep-2026-12-28.md)（9 条，补收短剧平台大件 Toonflow 25,445 star + 长视频切短 AutoClip 25,420 star + 本地字幕配音 SmartSub 6,443 star；另补 Jellyfish、LocalMiniDrama、短剧工具大全、YouDub 翻译配音、BaoCut agent 剪辑、中文专家角色库）
- 2026-12-29 第二十四轮：[sweeps/sweep-2026-12-29.md](sweeps/sweep-2026-12-29.md)（9 条，阿里 LumenX 短漫剧平台 1,578 star + 本地声音工作室 VoiceStudio 137,229 star + 短视频工厂 6,566 star；另补 DramaClaw、大香蕉漫剧工场、ClipForge 电商短视频、WPScan 与 WP 漏洞模板库、多平台同步发布 PostBot）
