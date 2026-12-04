# Acting-And-Art-Skill

<p align="center">
  <img src="./assets/cover.jpg" alt="Acting-And-Art-Skill — Somatic Performance Prompt Engine" width="100%" />
</p>

<p align="center">
  <strong>把抽象的人物情绪标签，转译为镜头可拍、演员可演、模型可渲染的物理与生理表演提示词。</strong>
</p>

<p align="center">
  <img alt="Architecture" src="https://img.shields.io/badge/Architecture-Progressive%20Disclosure-1f2937?style=flat-square" />
  <img alt="Output" src="https://img.shields.io/badge/Output-中文拆解%20%2B%20中文提示词%20%2B%20English%20Prompt-8b5cf6?style=flat-square" />
  <img alt="Branches" src="https://img.shields.io/badge/Branches-Image%20%7C%20Video%20%7C%20Directing%20%7C%20Writing-0ea5e9?style=flat-square" />
  <img alt="Theory" src="https://img.shields.io/badge/Grounded%20in-FACS%20%C2%B7%20Laban%20LMA%20%C2%B7%20Stanislavski-d97706?style=flat-square" />
</p>

---

## 为什么需要 Acting-And-Art-Skill？

直接向 AI 图像/视频模型（Midjourney、Flux、Kling、Veo、Seedance、Sora）或真人演员输入抽象情绪词（如 `"sad face"`、`"angry expression"`、“冷酷的样子”），几乎必然得到**刻板、浮夸、充满“表演痕迹/AI 味”**的结果。

在真实的心理学与电影表演学中，情绪并不是一个静态形容词，而是由**面部微肌群、眼神焦点、呼吸节奏、脊柱重心、手部无意识动作与时间微转折**共同构成的生理事件。**Acting-And-Art-Skill** 将这套跨学科理论工程化为一套轻量、按需加载的 Agent Skill：

- **去抽象化（Anti-Cliché）**：严禁在提示词中使用空洞情绪形容词，全部替换为镜头可见的客观物理描述。
- **全谱系覆盖**：内置 12 大情绪家族（八大基础情绪 1–5 级强度阶梯 + 自我意识情绪 + 高冷抽离态 + 复合/压抑泄密态 + 生理叠加态）。
- **多场景分支路由**：自动区分 **AI 静态文生图 / AI 动态文生视频 / 真人导演讲戏 / 小说剧本描写** 四种输出语法。
- **固定三段式交付**：每次稳定输出 **「一、中文表演拆解」+「二、中文提示词」+「三、英文提示词」**，开箱即用。

---

## 系统架构与工作流

采用 **Progressive Disclosure（渐进式披露）** 架构：主文件 `SKILL.md` 保持精简（<100 行），只在需要时按需加载 `references/` 下的专业词库，兼顾表达深度与低 Token 消耗。

```mermaid
flowchart LR
    A["用户输入<br/>情绪 / 剧情 / 角色状态"] --> B["Step 1: 状态定标与路由<br/>强度 1-5 · 外放/压抑 · 场景分支"]
    B --> C["Step 2: 按需检索词库<br/>FACS · Oculesics · Laban · Spectrum"]
    C --> D["Step 3: 五维物理转译<br/>眼神 / 微肌群 / 呼吸躯干 / 肢体 / 微时序"]
    D --> E["Step 4: 反套路过滤 & 三段式输出<br/>中文拆解 + 中文提示词 + 英文提示词"]
```

### 四大场景分支（Scenario Branches）

| 分支 | 适用工具 / 场景 | 核心转译策略 |
| :--- | :--- | :--- |
| **分支 A · AI 静态文生图** | Midjourney / Flux / Seedream / 商业摄影 | 定格张力最强的单一瞬间（Apex），聚焦静态肌肉形态、眼神落点与构图张力，禁止先后时间词 |
| **分支 B · AI 动态文生视频** | Kling / Veo / Seedance / Sora / Runway | 构建 3–10 秒连贯微表演时序（Onset → Apex → Offset），含眨眼、呼吸起伏、视线移动与微泄密 |
| **分支 C · 真人导演讲戏** | 影视实拍 / 排练 / 配音 / 动捕 | 遵循 Judith Weston 导演法，输出可执行动作动词（Playable Actions）、心理支点与物理阻力小动作 |
| **分支 D · 小说与剧本描写** | 网文 / 电影剧本 / 视觉小说 | 严格执行 Show, Don't Tell，不出现情绪名本身，将生理细节与环境互动自然织入叙事句 |

---

## 理论与文献支撑（Theoretical Foundations）

本 Skill 的五维转译规则与词库均锚定在心理学、运动学与表演学领域的经典著作与同行评审论文之上：

| 表演维度 | 核心理论模型 | 支撑文献与经典著作 |
| :--- | :--- | :--- |
| **情绪颗粒度与强度** | 效价-唤醒度环形模型、情绪轮、情绪建构论 | Russell (1980) *A circumplex model of affect* (*JPSP*); Plutchik (1980) *Emotion: A Psychoevolutionary Synthesis*; Barrett (2017) *How Emotions Are Made* |
| **面部微肌群** | FACS 面部动作编码系统、非言语微泄密 | Ekman & Friesen (1978/2002) *Facial Action Coding System (FACS)*; Ekman & Friesen (1969) *Nonverbal Leakage and Clues to Deception* (*Psychiatry*); Ekman (2003) *Emotions Revealed* |
| **眼神与视觉行为** | 视线落点、凝视时长与眨眼频率研究 | Argyle & Cook (1976) *Gaze and Mutual Gaze* (Cambridge Univ. Press); Kendon (1967) *Some functions of gaze-direction in social interaction* (*Acta Psychologica*) |
| **躯干、呼吸与动作质感** | 拉班动作分析（LMA 四因子）、情绪肢体神经科学 | Laban & Lawrence (1947) *Effort*; Laban (1950) *The Mastery of Movement*; de Gelder (2006) *Towards the neurobiology of emotional body language* (*Nature Reviews Neuroscience*) |
| **手部行为与表演实操** | 自我安抚/阻隔动作、形体动作法、可执行导演指令 | Navarro (2008) *What Every BODY is Saying*; Stanislavski *An Actor Prepares*; Weston (1996) *Directing Actors*; Ackerman & Puglisi (2019) *The Emotion Thesaurus* |

---

## 目录结构

```text
Acting-And-Art-Skill/
├── SKILL.md                           # 核心 4 步转译引擎、反套路规则与三段式输出模板
├── README.md                          # 工程化说明文档与实战案例
├── assets/
│   └── cover.jpg                      # 仓库视觉封面图
└── references/                        # 按需加载的专业知识库
    ├── emotion-spectrum.md            # 12 大情绪家族全谱系（1-5级强度 + 复合/冷酷/黑化/生理态）
    ├── facs-and-gaze.md               # FACS 面部动作单元视觉映射表 + 5 维眼神物理矩阵
    ├── body-and-laban.md              # Laban 动作四因子 + 呼吸/脊柱重力 + 手部安抚与泄密词库
    └── scenario-branches.md           # 4 大场景分支的专属语法与输出规范
```

---

## 安装与使用

### 1. 安装到 Agent 技能目录

将本仓库克隆至你使用的 AI Agent 全局或项目级 `skills/` 目录即可自动被识别触发：

```bash
# Antigravity / Gemini 全局技能目录示例
git clone https://github.com/demon820308/Acting-And-Art-Skill.git ~/.gemini/config/skills/Acting-And-Art-Skill

# 或通用 .agents 技能目录
git clone https://github.com/demon820308/Acting-And-Art-Skill.git ~/.agents/skills/Acting-And-Art-Skill
```

### 2. 直接对话触发

无需记忆固定指令，直接描述人物状态、剧情或场景即可：
- `忧伤，强度 2 级，给我 Flux 静态文生图提示词`
- `面对自己讨厌的人，还要面带一丝微笑和对方聊天`
- `1920年代的中国美女面对杀父仇人，先背对强忍悲怒，转身表现无事发生，最后 1.5 秒眼底微泄密，10 秒视频提示词`
- `帮我把“表面冷酷但内心动摇”写成给真人演员讲戏的导演指令`

---

## 精选实战示例（Showcase）

### 示例一：复合社交伪装 ——「面对讨厌的人，还要面带一丝微笑和对方聊天」

> **场景定位**：面对厌恶对象的社交敷衍微笑（强度 2/5 · 复合/克制泄密）｜**分支 B · AI 动态文生视频**

#### 一、中文表演拆解
- **眼神与视线**：目光礼貌地停在对方眉心或鼻梁一带而非直入眼底；眼周肌肉完全静止、毫无笑纹，眼底干涩清冷，眨眼克制而略显迟缓，偶有半秒极轻的视线偏离。
- **脸部微肌群**：嘴角对称地牵起一丝克制的浅弧度，笑意完全止步于下半张脸，苹果肌与眼尾纹丝不动；鼻翼与咬肌维持着极轻微的紧绷感。
- **呼吸与躯干**：脊柱坐得笔直却透着生硬，双肩微绷；上半身不着痕迹地向后微撤半寸并略微侧肩，拉开微妙的物理边界，呼吸浅而平稳。
- **肢体与手部**：倾听时礼貌而机械地轻点一下头，动作精准受控；交叠在桌下或身前的手指悄然扣紧，拇指无意识地轻抵另一侧指节。
- **微时序 / 克制泄密**：均匀浅笑点头倾听 → 在对方话音间歇的半秒里，嘴角弧度微不可察地僵硬一瞬、上眼睑极轻地沉了半分 → 一次极浅的吸气后，重新端起恰到好处的礼貌嘴角开口回应。

#### 二、中文提示词
> 人物脊柱端正微绷，上半身不着痕迹地略微后撤并轻侧双肩，与对话者保持着微妙的物理边界。嘴角对称地牵起一丝极浅的礼貌弧度，笑意却完全止步于下半张脸，眼尾与眼周肌肉纹丝不动，目光清冷克制地停留在视线前方。倾听时有节奏地轻点一下头，动作精准而略显僵硬；交叠在身前的手指悄然扣紧，拇指轻抵指节。在停顿的半秒里，上眼睑微不可察地轻沉一瞬，随即以平稳的浅呼吸重新稳住嘴角弧度，从容开口回应。

#### 三、英文提示词
> The subject sits upright with subtle tension across the shoulders, torso imperceptibly angled slightly back to maintain a quiet physical boundary. The corners of the mouth curve upward into a thin, symmetrical polite smile that never reaches the eyes—the skin around the outer eye corners remains completely still and smooth, while the gaze stays cool, dry, and measured, resting near the listener's brow rather than making warm eye contact. Listening calmly, the subject gives a single measured, controlled nod while their clasped fingers beneath the frame quietly tighten, thumb pressing against a knuckle. For a split second during a pause, the upper eyelids dip barely a millimeter before a shallow, steady breath resets the composed curve of the lips as they begin to speak.

---

### 示例二：三段式电影级强反差 ——「1920年代中国美女面对杀父仇人（10 秒连贯长镜头）」

> **场景定位**：背对悲怒隐忍 → 转身“无事发生”温婉伪装 → 收尾 1.5 秒眼底温度骤降的极隐蔽泄密（强度 4/5 · 三段式强反差微表演）｜**分支 B · AI 动态文生视频（含台词）**

#### 一、中文表演拆解
- **眼神与视线**：转身正面对视时，目光温润平静、眨眼轻缓，表面滴水不漏；当 40 岁军官移开视线准备落座的最后 1.5 秒里，她视线极轻地错开半寸，**眼周柔和感瞬间抽空，瞳孔归于冰冷死寂且不再眨眼**。
- **脸部微肌群**：对话时眉眼舒展、嘴角挂着得体浅笑；收尾泄密瞬间，**嘴角仍维持着分毫不差的浅笑弧度纹丝未动，但眼周肌肉彻底静止**，瞬间从温和笑意切换为毫无温度的冰冷面具。
- **呼吸与躯干**：0–3 秒背对时，肩背微不可察地轻颤后被一口深气强行按平；3–8.5 秒全程保持端庄松弛的民国闺秀体态；最后 1.5 秒呼吸骤然放极浅，脊柱在不显山露水间重新绷紧。
- **肢体与手部**：背对时手指死死攥紧旗袍侧襟至指节发白 → 转身前刻意松开并顺势抚平褶皱，双手优雅交叠于身前 → 收尾 1.5 秒，在军官转身迈步的视觉盲区里，垂落身侧的指尖悄然再度扣紧掌心。
- **10 秒微时序与台词**：
  - **0–3s（背对泄密与收敛）**：背对 40 岁国民党军官，双肩极轻一颤，身侧手指攥紧衣襟至指节发白；深吸一口气，松手抚平褶皱。
  - **3–5.5s（转身戴上完美面具）**：优雅转身面对军官，眉眼彻底舒展，嘴角自然浮现温婉浅笑，双手从容交叠。
  - **5.5–8.5s（云淡风轻的日常台词）**：迎着军官的目光轻缓颔首，温声说道：**“长官久等了，刚沏好的茶，还热着呢。”**
  - **8.5–10s（视觉盲区微泄密）**：军官微微移开视线朝茶桌迈步的刹那，她嘴角仍挂着分毫不差的浅笑，眼底的温度却在半秒内彻底归零、变得冰冷静止，身侧指尖悄然再度扣紧。

#### 二、中文提示词
> 1920年代民国室内电影感中近景，10秒连贯长镜头。画面伊始，一位身着深色素雅民国旗袍、发髻精致的中国年轻女子背对着身后站立的一名40岁国民党军官（身着1920年代笔挺军官制服与武装带，神态沉稳冷峻地看着她）。0至3秒：女子背影静立，双肩微不可察地轻颤一瞬，垂在身侧的手指死死攥紧旗袍衣襟至指节发白；紧接着她无声地深吸一口气，稳住肩背，五指缓缓松开并顺势抚平衣侧褶皱。3至5.5秒：她以轻缓优雅的姿态转身面对军官；转身定格的瞬间，她的眉心彻底舒展，眼周柔和自然，嘴角浮现一抹温婉得体的浅笑，眼神平静清澈，双手自然交叠在身前，仿佛一切从未发生。5.5至8.5秒：她迎着军官的目光从容微微颔首，用温和轻缓、毫无波澜的嗓音开口说道：“长官久等了，刚沏好的茶，还热着呢。”8.5至10秒：就在军官微微移开视线朝茶桌迈步的刹那，镜头仍留在女子脸上——她嘴角那抹礼貌的浅笑弧度纹丝未动，眼底的柔和与温度却在半秒内彻底抽空、变得冰冷静止且不再眨眼，垂在身侧的指尖悄然再度扣紧。

#### 三、英文提示词
> Cinematic 1920s Republican-era China medium close-up, 10-second continuous dramatic shot. At 0–3s, a refined young Chinese woman in a dark, understated 1920s qipao with a neat period updo stands with her back turned to a 40-year-old Kuomintang military officer in a tailored 1920s uniform and Sam Browne belt watching her calmly from behind. From behind, her shoulders tremble almost imperceptibly for a fraction of a second while her hands at her sides clench the fabric of her qipao until her knuckles turn white; then she draws one deep, silent breath, steadying her back as her fingers deliberately unclench and smoothly brush away the creases on her dress. At 3–5.5s, she turns around gracefully and unhurriedly to face the officer; the instant she completes the turn, her brow is completely smooth, her hands fold neatly in front of her, and a warm, effortless, polite smile settles across her lips—her eyes calm, soft, and blinking naturally, as if nothing had ever happened. At 5.5–8.5s, giving a subtle, gracious nod, she speaks in Mandarin with a gentle, unhurried, completely steady voice: "长官久等了，刚沏好的茶，还热着呢。" ("Apologies for the wait, Officer—the tea was just brewed, it's still warm.") At 8.5–10s, the exact moment the officer glances away and steps slightly toward the tea table, the camera lingers on her face: the polite curve of her lips remains completely unchanged, yet all warmth drains instantly from her eyes, leaving her gaze flat, unblinking, and ice-cold as her fingers at her side quietly curl back into a tight fist.

---

## License

MIT License — 欢迎自由使用、二次扩展情绪词库与自定义行业分支。
