# German Idealism Codex Skills

> 一套在 **OpenAI Codex**（云端编码 Agent）上生成 / 打磨的德国观念论哲学技能套装。
> 两天的高强度对话里跑完了两周的额度，单日 token 消耗破亿——这些技能就是那次爆发留下的成品。

本仓库收录 **22 个可执行 Skill**，分两套：

- **`kant/`** —— 康德批判哲学诊断套件（12 个）：当你面对"必然/普遍/普世"的断言，需要判断它到底是分析还是综合、先天还是后天、是不是把思维结构当成了世界结构时调用。
- **`hegel-phenomenology/`** —— 黑格尔《精神现象学》精读套件（10 个）：把"读书"从摘金句、背术语变成跟随规定、差异、转折与结果的劳动，输出一条可回测的论证链。

两套路数一致：**不替你下结论，而是把隐藏的前提、错位的范畴、被跳过的环节摊开**，让你自己看清楚一个判断是怎么成立的、又在哪漏了。

---

## 目录结构

```
german-idealism-codex-skills/
├── kant/                         # 康德批判哲学诊断套件（12）
│   ├── a-priori-synthetic-detector/
│   ├── antinomy-diagnosis/
│   ├── category-checklist/
│   ├── common-sense-scope/
│   ├── copernican-reversal/
│   ├── critical-method/
│   ├── illusion-diagnosis/
│   ├── intuition-concept-coupling/
│   ├── judgment-quadrants/
│   ├── reason-delimiter/
│   ├── regulative-ideals/
│   └── transcendental-deduction-probe/
├── hegel-phenomenology/         # 黑格尔《精神现象学》精读套件（10）
│   ├── conceptual-reading-labor/
│   ├── concrete-freedom/
│   ├── conscience-forgiveness/
│   ├── desire-labor-objectification/
│   ├── experience-scale-revision/
│   ├── immanent-critique/
│   ├── purpose-action-reality/
│   ├── recognition-dynamics/
│   ├── representation-to-concept/
│   └── spirit-structure/
├── README.md
└── LICENSE
```

每个技能目录内含 `SKILL.md`（含 frontmatter 的 `name` / `description`）与 `test-prompts.json`（触发示例）。

---

## 安装

把需要的技能目录整体复制到你的 Agent skills 目录即可（以 WorkBuddy 为例）：

```bash
# 全部安装
cp -r kant/* ~/.workbuddy/skills/
cp -r hegel-phenomenology/* ~/.workbuddy/skills/

# 只装康德套件
cp -r kant/* ~/.workbuddy/skills/

# 只装黑格尔套件
cp -r hegel-phenomenology/* ~/.workbuddy/skills/
```

装好后，当对话中出现对应的触发信号（例如"这是普世真理""两边都有道理""我想精读这段哲学"），Agent 会自动加载相应技能。

---

## 康德套件（12）一览

| 技能 | 作用 |
|------|------|
| `a-priori-synthetic-detector` | 识别某主张是否"先天综合"（既扩展知识又普遍必然），并反推其如何可能 |
| `antinomy-diagnosis` | 诊断"正反都看似有理"的立场死结，找出双方共用的错误前提 |
| `category-checklist` | 用 12 范畴（量/质/关系/样式）审计一条经验判断是否偷用了超验概念 |
| `common-sense-scope` | 界定"常识/良知"能裁决什么、不能裁决什么（经验判断 vs 思辨命题） |
| `copernican-reversal` | 反转主客预设：不是认识符合对象，而是对象符合主体的先天认识形式 |
| `critical-method` | 给一门知识领域做"科学化体检"，判断它是否配称"科学" |
| `illusion-diagnosis` | 诊断"我觉得必然=对象必然"的幻相，即把思维结构当成世界结构 |
| `intuition-concept-coupling` | 检验知识主张是否同时具备可配耦的经验直观（内容）与概念（规则） |
| `judgment-quadrants` | 判断一个论断的认识性质：分析/综合、先天/后天 |
| `reason-delimiter` | 划定理性概念的合法使用边界（内在/调节性使用 vs 越界独断） |
| `regulative-ideals` | 区分调节性理想（研究罗盘）与被误当成既成实体的统制性宣称 |
| `transcendental-deduction-probe` | 追问自称"天赋/天然"的概念（人权、自由、正义）的客观有效性根据 |

## 黑格尔套件（10）一览

| 技能 | 作用 |
|------|------|
| `conceptual-reading-labor` | 精读哲学/复杂论证：把阅读变成跟随规定、差异、转折、结果的劳动，输出可回测论证链 |
| `concrete-freedom` | 区分空洞的抽象自由（否定一切规则）与包含内容、中介、差异的具体自由 |
| `conscience-forgiveness` | 分析"本意对但做错"、审判资格、责任、关系破裂与宽恕的结构 |
| `desire-labor-objectification` | 分析欲望如何经劳动/延宕固定为能力、作品与稳定关系（即时满足 vs 长期目标） |
| `experience-scale-revision` | 面对失败/反例/卡顿时，同时检查知识、对象理解、判断尺度如何共同改变 |
| `immanent-critique` | 从原则自身定义出发追踪其被贯彻后的自相矛盾，构造更充分的规定 |
| `purpose-action-reality` | 把目的、具体行动、行动造成的现实性并列检查，据结果改写目的 |
| `recognition-dynamics` | 分析权力/身份/亲密/上下级关系中的相互承认与依赖 |
| `representation-to-concept` | 把神话、宗教、艺术、口号、梗、个人叙事从表象翻译为概念结构 |
| `spirit-structure` | 把个体放回精神性关系网络，分析制度/语言/习俗/财富/历史如何塑造群体 |

---

## 来源说明

- **黑格尔套件**：直接取自 Codex 工作区 `books/phenomenology-of-spirit/`，由对《精神现象学》的逐章蒸馏生成。
- **康德套件**：同一工作环境下产出的批判哲学诊断 companion set，与黑格尔套件共用"把前提摊开"的方法论。

两套装都源自那次 Codex 上的高强度生成，现整理开源，供同样在啃德国观念论、或想给自己的 Agent 装上"哲学探伤仪"的人直接使用。

## License

MIT —— 见 [LICENSE](./LICENSE)。署名 **Equinox7379**。
