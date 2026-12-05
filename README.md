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

在真实的心理学与电影表演学中，情绪并不是一个静态形容词，而是由**面部微肌群、眼神焦点、呼吸节奏、脊柱重心、手部无意识动作、声音语调与时间微转折**共同构成的生理事件。**Acting-And-Art-Skill** 将这套跨学科理论工程化为一套轻量、按需加载的 Agent Skill：

- **去抽象化（Anti-Cliché）**：严禁在提示词中使用空洞情绪形容词，全部替换为镜头可见的客观物理描述，并内置防恐怖谷（上脸静止）、防定格摆拍、防声音混淆与防双人抢跑等硬线规则。
- **2 核心 + 6 按需模块**：默认常驻「眼神 + 面部」，按景别与场景自动路由「呼吸躯干 / 手部动作 / 微时序 / 声音语调 / 双人倾听 / 角色基线」，头像特写不硬塞手部，同时支持用户自然语言随口点菜增删。
- **全谱系覆盖**：内置 12 大情绪家族（八大基础情绪 1–5 级强度阶梯 + 自我意识情绪 + 高冷抽离态 + 复合/压抑泄密态 + 生理叠加态）。
- **多场景分支路由**：自动区分 **AI 静态文生图 / AI 动态文生视频 / 真人导演讲戏 / 小说剧本描写** 四种输出语法。
- **固定三段式交付**：每次稳定输出 **「一、中文表演拆解」+「二、中文提示词」+「三、英文提示词」**，开箱即用。

---

## 系统架构与工作流

采用 **Progressive Disclosure（渐进式披露）** 架构：主文件 `SKILL.md` 保持精简（~100 行），只在需要时按需加载 `references/` 下的专业词库，兼顾表达深度与低 Token 消耗。

<p align="center">
  <img src="./assets/workflow.svg" alt="Acting-And-Art-Skill 系统架构与工作流" width="100%" />
</p>

### 四大场景分支（Scenario Branches）

| 分支 | 适用工具 / 场景 | 核心转译策略 |
| :--- | :--- | :--- |
| **分支 A · AI 静态文生图** | Midjourney / Flux / Seedream / 商业摄影 | 定格张力最强的单一瞬间（Apex），聚焦静态肌肉形态、眼神落点与构图张力，禁止先后时间词 |
| **分支 B · AI 动态文生视频** | Kling / Veo / Seedance / Sora / Runway | 构建 3–10 秒连贯微表演时序（Onset → Apex → Offset），含眨眼、呼吸起伏、视线移动与微泄密 |
| **分支 C · 真人导演讲戏** | 影视实拍 / 排练 / 配音 / 动捕 | 遵循 Judith Weston 导演法，输出可执行动作动词（Playable Actions）、心理支点与物理阻力小动作 |
| **分支 D · 小说与剧本描写** | 网文 / 电影剧本 / 视觉小说 | 严格执行 Show, Don't Tell，不出现情绪名本身，将生理细节与环境互动自然织入叙事句 |

---

## 理论与文献支撑（Theoretical Foundations）

本 Skill 的物理转译规则与词库均锚定在心理学、运动学与表演学领域的经典著作与同行评审论文之上：

| 表演维度 | 核心理论模型 | 支撑文献与经典著作 |
| :--- | :--- | :--- |
| **情绪颗粒度与强度** | 效价-唤醒度模型、情绪轮、峰值肢体定调 | Russell (1980) *JPSP*; Plutchik (1980); Barrett (2017/2019); Aviezer, Trope & Todorov (2012, *Science*) |
| **面部微肌群与防恐怖谷** | FACS 动作编码、Duchenne 动态校验、上脸静止效应 | Ekman & Friesen (1978/2002); Frank et al. (1993, *JPSP*); Krumhuber & Manstead (2009, *Emotion*); Tinwell et al. (2011) |
| **眼神、特写与动作传导链** | 视线行为、特写定眼法则、眼先动于头、证伪方向测谎 | Argyle & Cook (1976); Kendon (1967); Michael Caine (1990) *Acting in Film*; Ed Hooks *Acting for Animators*; Wiseman et al. (2012, *PLoS ONE*) |
| **躯干、呼吸与动作质感** | 拉班动作分析（LMA 四因子）、情绪肢体神经科学 | Laban & Lawrence (1947); Laban (1950); de Gelder (2006, *Nature Rev. Neurosci.*); Navarro (2008) |
| **声音、双人倾听与导演实操** | 相对基线声学线索、注视窗口与倾听回路、可执行动词 | Juslin & Laukka (2001/2003); Banse & Scherer (1996); Bavelas et al. (2002/2011); Clark & Krych (2004); Stanislavski; Weston (1996) |

### 完整参考文献（同行评审论文 DOI 与经典表演学书目）

#### 1. 情绪理论与身体定调
- Russell, J. A. (1980). A circumplex model of affect. *Journal of Personality and Social Psychology, 39*(6), 1161–1178. https://doi.org/10.1037/h0077714
- Plutchik, R. (1980). *Emotion: A Psychoevolutionary Synthesis*. Harper & Row.
- Barrett, L. F. (2017). *How Emotions Are Made: The Secret Life of the Brain*（中译：《情绪》）. Houghton Mifflin Harcourt.
- Barrett, L. F., Adolphs, R., Marsella, S., Martinez, A. M., & Pollak, S. D. (2019). Emotional expressions reconsidered: Challenges to inferring emotion from human facial movements. *Psychological Science in the Public Interest, 20*(1), 1–68. https://doi.org/10.1177/1529100619832930
- Aviezer, H., Trope, Y., & Todorov, A. (2012). Body cues, not facial expressions, discriminate between intense positive and negative emotions. *Science, 338*(6111), 1225–1229. https://doi.org/10.1126/science.1224313
- de Gelder, B. (2006). Towards the neurobiology of emotional body language. *Nature Reviews Neuroscience, 7*(3), 242–249. https://doi.org/10.1038/nrn1872

#### 2. 面部微肌群、微泄密、微笑动态与恐怖谷
- Ekman, P., & Friesen, W. V. (1969). Nonverbal leakage and clues to deception. *Psychiatry, 32*(1), 88–106. https://doi.org/10.1080/00332747.1969.11023575 *(本 Skill 仅作微泄密表演设计参考，不作测谎诊断依据)*
- Ekman, P., & Friesen, W. V. (1978); Ekman, P., Friesen, W. V., & Hager, J. C. (2002). *Facial Action Coding System (FACS) Manual*. Research Nexus.
- Ekman, P. (2003). *Emotions Revealed: Recognizing Faces and Feelings to Improve Communication and Emotional Life*（中译：《情绪的解析》）. Times Books / Henry Holt.
- Frank, M. G., Ekman, P., & Friesen, W. V. (1993). Behavioral markers and recognizability of the smile of enjoyment. *Journal of Personality and Social Psychology, 64*(1), 83–93. https://doi.org/10.1037/0022-3514.64.1.83
- Krumhuber, E. G., & Manstead, A. S. R. (2009). Can Duchenne smiles be feigned? New evidence on felt and false smiles. *Emotion, 9*(6), 807–820. https://doi.org/10.1037/a0017844
- Tinwell, A., Grimshaw, M., Abdel Nabi, D., & Williams, A. (2011). Facial expression of emotion and perception of the Uncanny Valley in virtual characters. *Computers in Human Behavior, 27*(2), 741–749. https://doi.org/10.1016/j.chb.2010.10.018

#### 3. 眼神、双人倾听与互动回路
- Argyle, M., & Cook, M. (1976). *Gaze and Mutual Gaze*. Cambridge University Press.
- Kendon, A. (1967). Some functions of gaze-direction in social interaction. *Acta Psychologica, 26*, 22–63.
- Wiseman, R., Watt, C., ten Brinke, L., Porter, S., Couper, S.-L., & Rankin, C. (2012). The eyes don't have it: Lie detection and Neuro-Linguistic Programming. *PLoS ONE, 7*(7), e40259. https://doi.org/10.1371/journal.pone.0040259
- Bavelas, J. B., Coates, L., & Johnson, T. (2002). Listener responses as a collaborative process: The role of gaze. *Journal of Communication, 52*(3), 566–580. https://doi.org/10.1111/j.1460-2466.2002.tb02562.x
- Bavelas, J. B., & Gerwing, J. (2011). The listener as addressee in face-to-face dialogue. *International Journal of Listening, 25*(3), 178–198.
- Clark, H. H., & Krych, M. A. (2004). Speaking while monitoring addressees for understanding. *Journal of Memory and Language, 50*(1), 62–81. https://doi.org/10.1016/j.jml.2003.08.004

#### 4. 声音与情绪语调
- Juslin, P. N., & Laukka, P. (2001). Impact of intended emotion intensity on cue utilization and decoding accuracy in vocal expression of emotion. *Emotion, 1*(4), 381–412. https://doi.org/10.1037/1528-3542.1.4.381
- Juslin, P. N., & Laukka, P. (2003). Communication of emotions in vocal expression and music performance: Different channels, same code? *Psychological Bulletin, 129*(5), 770–814. https://doi.org/10.1037/0033-2909.129.5.770
- Banse, R., & Scherer, K. R. (1996). Acoustic profiles in vocal emotion expression. *Journal of Personality and Social Psychology, 70*(3), 614–636. https://doi.org/10.1037/0022-3514.70.3.614
- Scherer, K. R. (1986). Vocal affect expression: A review and a model for future research. *Psychological Bulletin, 99*(2), 143–165. https://doi.org/10.1037/0033-2909.99.2.143
- Laukka, P., Juslin, P. N., & Bresin, R. (2005). A dimensional approach to vocal expression of emotion. *Cognition & Emotion, 19*(5), 633–653. https://doi.org/10.1080/02699930441000445
- Pell, M. D., & Kotz, S. A. (2011). On the time course of vocal emotion recognition. *PLoS ONE, 6*(11), e27256. https://doi.org/10.1371/journal.pone.0027256

#### 5. 电影表演、动作分析、动画与写作工具书
- Stanislavski, K. (1936 / 2008). *An Actor Prepares*（中译：《演员的自我修养》） / *An Actor's Work*. Routledge.
- Laban, R., & Lawrence, F. C. (1947). *Effort*; Laban, R. (1950). *The Mastery of Movement*（中译：《动作的掌握》）. Macdonald & Evans.
- Caine, M. (1990). *Acting in Film: An Actor's Take on Movie Making*. Applause Theatre Books.
- Weston, J. (1996 / 2021). *Directing Actors: Creating Memorable Performances for Film and Television*（中译：《导演演员》）. Michael Wiese Productions.
- Hooks, E. (2000 / 2017). *Acting for Animators* (4th ed.). Routledge.
- Navarro, J., & Karlins, M. (2008). *What Every BODY is Saying*（中译：《FBI教你读心术》）. William Morrow / HarperCollins.
- Ackerman, A., & Puglisi, B. (2012; 2nd ed. 2019). *The Emotion Thesaurus: A Writer's Guide to Character Expression*（中译：《情绪词典》）. JADD Publishing.

---

## 目录结构

```text
Acting-And-Art-Skill/
├── SKILL.md                           # 核心 4 步引擎、2核心+6按需模块路由、反套路禁令与三段式模板
├── README.md                          # 工程化说明文档与实战案例
├── assets/
│   ├── cover.jpg                      # 仓库视觉封面图
│   └── workflow.svg                   # 系统工作流矢量示意图
└── references/                        # 按需加载的专业知识库
    ├── emotion-spectrum.md            # 12 大情绪家族全谱系（1-5级强度 + 复合/冷酷/黑化/生理态）
    ├── facs-and-gaze.md               # FACS 面部动作单元视觉映射表 + 眼神与特写定眼矩阵
    ├── body-and-laban.md              # Laban 动作四因子 + 呼吸/脊柱重力 + 手部安抚与泄密词库
    ├── voice-and-prosody.md           # 声音与语调速查表（相对基线 5 槽位 + 怒/惧/喜与冷怒判别）
    ├── listening-and-reaction.md      # 双人倾听与反应 4 条硬规则（禁抢跑 / 注视窗口 / 闭合回路）
    └── scenario-branches.md           # 4 大场景分支语法、动作传导链与极简角色基线卡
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

### 示例一：三段式电影级强反差 ——「1920年代中国美女面对杀父仇人（10 秒连贯长镜头）」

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

### 示例二：以静衬动的冷怒压迫 ——「深夜办公室高管对峙（10 秒单镜头）」

> **场景定位**：冷怒 / 极度受控的压迫（强度 4/5 · 压抑 / 高掌控）｜**分支 B · AI 动态文生视频（10 秒，含中文台词，示范信号预算与以静衬动）**

#### 一、中文表演拆解
- **信号预算分工**：**主通道** = 眼神锁定 + 冷硬切断的台词；**唯一泄密点** = 腮帮咬肌鼓起收紧一次；**静止基线** = 躯干、双肩与呼吸全程稳如磐石（零多余呼吸/肢体动作）。
- **眼神与视线（主通道）**：前段低垂注视下方桌面，听完借口后**眼球先向上抬起**锁定镜头前方（锁死对方单眼），上眼睑微压、下眼睑轻微收紧，目光干涩冰冷、全程几乎不眨眼，没有任何视线游移。
- **脸部微肌群（唯一泄密点）**：全脸大部分肌肉保持近乎凝固的平静，眉心不拧出深纹、嘴唇平直闭合；仅在抬眼对视的刹那，**右侧腮帮咬肌清晰地鼓起收紧一次**随即松平，成为整张脸上唯一的张力泄密。
- **呼吸与躯干（静止基线）**：脊柱挺直、双肩平展稳定，呼吸均匀极浅，胸廓起伏几乎不可见——用绝对的躯干静止衬托眼神与咬肌的压迫，不做任何叹气、耸肩或前倾动作。
- **声音与语调（主通道）**：语速中速偏稳、刻意受控；音高偏低且起伏极小（平直无波）；音量收住绝不拔高，起音稳而硬；音质偏紧偏干，“说完了？”句尾不夸张上扬，“重做。”两字咬字短促利落、直接切断，不留多余气声尾音。
- **微时序与动作链**：`低眼静止（0–3秒）→ 眼先上抬、下巴极缓抬平跟上（3–5.5秒）→ 咬肌一紧、吐出短促台词（5.5–8秒）→ 话音切断后不眨眼、维持绝对静止（8–10秒）`。

#### 二、中文提示词
> 中近景冷色调办公室夜景，10秒连续单镜头，桌面台灯从侧下方勾勒出清晰下颌线。一位35岁左右的中国男性身着深灰西装与白衬衫端坐于办公桌后，脊柱挺直，双肩平展，胸廓平稳静止。起初（0–3秒），他低垂着眼睑注视下方桌面，全脸肌肉平直无波，纹丝不动。紧接着（3–5.5秒），他的眼球先缓缓向上抬起，直直锁定镜头前方的一点，下巴随后极缓慢地抬平跟上；上眼睑微微下压，下眼睑轻微收紧，目光干涩锐利且完全不眨眼。随后（5.5–8秒），他腮帮处的咬肌微不可察地鼓起收紧一次又归于平整，双唇微启，用中速偏稳、音调低平、几乎没有高低起伏的干燥嗓音说出：“说完了？重做。”音量克制不拔高，起音稳硬，“重做”二字咬字短促利落、干脆切断，毫无多余尾音。最后（8–10秒），话音落定后双唇重新合拢成一条平直线，他既不眨眼也不移开视线，保持端正而彻底静止的坐姿直视前方。

#### 三、英文提示词
> Medium close-up in a cool-toned office at night, 10-second continuous take, a desk lamp casting crisp side-underlighting along the jawline. A Chinese man in his mid-thirties in a dark grey suit and crisp white shirt sits behind a desk with an upright spine, level shoulders, and completely steady, barely perceptible breathing. Initially (0–3s), his eyelids stay lowered toward the desk below, his face flat and motionless. Next (3–5.5s), his eyes lift first to lock steadily onto a single point straight ahead, followed a fraction of a beat later by his chin raising smoothly to level; his upper eyelids sit slightly hooded and his lower lids tighten, holding a dry, sharp, unblinking stare. Then (5.5–8s), the masseter muscle along his jaw visibly flexes once and settles; his lips part slightly as he speaks in Mandarin at a controlled, even pace with a low, flat pitch, minimal inflection, and a dry, firm tone—keeping his volume restrained while clipping the final words sharply with no trailing breath: "说完了？重做。" Finally (8–10s), his lips close back into a thin, straight line; without blinking or breaking his gaze, he holds absolute stillness staring straight ahead.

---

## License

MIT License — 欢迎自由使用、二次扩展情绪词库与自定义行业分支。
