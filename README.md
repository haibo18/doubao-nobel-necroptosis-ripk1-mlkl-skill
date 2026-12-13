# 坏死性凋亡 Necroptosis：RIPK1–RIPK3–MLKL 调控性坏死通路（诺贝尔生理学或医学奖轨道候选）

- **日期 Date**：2026-12-13 08:15（Asia/Shanghai）
- **学科 Field**：Physiology or Medicine / 生理学或医学（调控性坏死、坏死性凋亡、RIPK1/RIPK3 激酶、MLKL 假激酶、necrostatin-1、炎症与神经退行疾病）
- **状态 Status**：Open — formal statement, NOT proved（开放命题占位，未完成证明）
- **许可 License**：Apache-2.0

> 诚实边界：本仓库「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。本课题为细胞死亡研究档案，不提供单一可证明数学定理，Lean 脚手架仅为仓库一致性保留，云端不编译、不验证。

## 一、研究背景

长期以来，细胞坏死被认为是外界损伤引起的、被动而不受调控的死亡，与由基因编程、caspase 执行的凋亡（apoptosis，2002 年诺贝尔生理学或医学奖授予 Brenner/Horvitz/Sulston）相对。1988 年 Laster 等观察到，肿瘤坏死因子 α（TNFα）在不同细胞中既可诱导凋亡形态、也可诱导坏死样形态；2000 年 Holler 等发现，在起始 caspase-8 受抑时，受体相互作用丝苏氨酸激酶 RIP1（现 RIPK1）调控 Fas/TNF 诱导的坏死，提示坏死也可能被分子机制调控。

2005 年，袁钧瑛（Junying Yuan）团队的 Degterev 等在 *Nature Chemical Biology* 发表小分子筛选工作，从约 1.5 万个化合物中找到高选择性抑制 TNF 诱导坏死的小分子 **necrostatin-1（Nec-1）**，并把这种 caspase 非依赖、却受调控的坏死命名为 **necroptosis（坏死性凋亡/程序性坏死）**，打破了「坏死是被动、不可靶向」的传统观念。2008 年同一团队鉴定 RIPK1 激酶为 necrostatin 类分子的特异细胞靶点。2009 年三组（Cho、He、Zhang）独立发现下游激酶 RIPK3 为 necroptosis 所必需；2012 年 Sun 等在 *Cell* 上鉴定混合谱系激酶结构域样蛋白 MLKL 为 RIPK3 下游执行者。至此 RIPK1–RIPK3–MLKL 分子轴被完整建立。

## 二、核心议题（细胞死亡档案框架，非可证明定理）

本课题追踪：当 caspase-8 缺失或被抑制、凋亡通路无法启动时，RIPK1 如何招募并磷酸化 RIPK3、组装成称为坏死小体（necrosome）的淀粉样寡聚平台，RIPK3 如何磷酸化 MLKL，MLKL 又如何寡聚并转位到质膜、介导膜破裂；以及非经典途径（TLR3/4 经 TRIF、病毒核酸经 ZBP1）如何在不依赖 RIPK1 的情况下激活 RIPK3。这一议题属于调控性细胞死亡范畴，不提供可证明的数学定理。

## 三、里程碑论文与证据（据官方与公开来源）

- **2005 命名 necroptosis 与 Nec-1**：Degterev A., Huang Z., Boyce M., Li Y., Jagtap P., Mizushima N., Cuny G.D., Yuan C., …, Yuan J.，*Nature Chemical Biology* 1(2):112–119（DOI 10.1038/nchembio711），《Chemical inhibitor of nonapoptotic cell death with therapeutic potential for ischemic brain injury》。在 TNFα 加泛 caspase 抑制剂 z-VAD、蛋白合成抑制剂体系中筛约 1.5 万分子，得到 Nec-1，验证该死亡为非凋亡、caspase 非依赖，并提示缺血性脑损伤治疗潜力。
- **2008 鉴定 RIPK1 靶点**：Degterev A., Hitomi J., Germscheid M., …, Yuan J.，*Nature Chemical Biology* 4(5):313–321（DOI 10.1038/nchembio.83），《Identification of RIP1 kinase as a specific cellular target of necrostatins》，证明 Nec-1 通过抑制 RIPK1 激酶活性阻断坏死。
- **2009 RIPK3**：Cho、He、Zhang 三组独立证明 RIPK3（RIP3）为 RIPK1 下游、necroptosis 必需的丝苏氨酸激酶。
- **2012 MLKL 执行者**：Sun L., …, Wang X.（及袁钧瑛合作线），*Cell*（S0092-8674(11)01422-X），《Mixed Lineage Kinase Domain-like Protein Mediates Necrosis Signaling Downstream of RIP3 Kinase》。筛约 20 万化合物得坏死抑制剂 necrosulfonamide（NSA），发现其共价修饰人 MLKL 第 86 位半胱氨酸，证明 MLKL 是 RIP3 下游的坏死介导蛋白。
- **分子轴与执行**：caspase-8 受抑时 RIPK1 招募磷酸化 RIPK3 形成 necrosome，RIPK3 磷酸化 MLKL；MLKL 寡聚后转位质膜，介导膜通透与破裂，释放损伤相关分子（DAMP）引发炎症。非经典：TLR3/TLR4 经接头 TRIF、病毒核酸经 ZBP1（DAI）可直接结合 RIPK3 的 RHIM 结构域，以 RIPK1 非依赖方式激活。
- **疾病与转化**：RIPK1 活化参与阿尔茨海默病、肌萎缩侧索硬化（ALS）、多发性硬化、肠炎、类风湿关节炎、缺血再灌注损伤、脓毒症与肿瘤等；RIPK1 抑制剂已在全球进入人类临床试验，necrostatin 类工具分子广泛用于动物模型。

## 四、人物与机构

- **袁钧瑛（Junying Yuan）**（1955 年生于上海）：复旦大学生物化学学士（1982），哈佛大学神经科学博士（1989）；博士前后曾在 MIT Robert Horvitz 实验室参与 caspase 介导哺乳动物凋亡的开创性工作；1992 年任哈佛医学院助理教授（MGH 心血管研究中心 PI），1996 年转入细胞生物学系，2000 年任正教授，2014 年首任 Elizabeth D. Hay 细胞生物学讲席；2017 年当选美国国家科学院院士，美国艺术与科学院院士、AAAS Fellow，两度受邀赴 Nobel Forum 作专题报告。她开创 necroptosis 并确立 RIPK1 为关键分子与可成药靶点。
- **Alexei Degterev**：2005/2008 两篇里程碑第一作者，与袁钧瑛共同完成 Nec-1 筛选与 RIPK1 靶点鉴定。
- **其他贡献者**：Peter Vandenabeele（比利时根特大学，RIPK1/MLKL 结构与疾病）、David Wallach（以色列魏茨曼研究所，RIPK3）、John Silke（澳大利亚 WEHI）、Kim Newton（Genentech，RIPK3 活性决定凋亡/坏死命运）等。

## 五、认可（非诺贝尔奖）

- 袁钧瑛 2017 年当选美国国家科学院院士，为美国艺术与科学院院士、AAAS Fellow，两度获邀在 Nobel Forum 报告；RIPK1 抑制剂已进入临床。
- 截至建仓，necroptosis/RIPK1–RIPK3–MLKL 核心方向与上述人物**尚未获得诺贝尔生理学或医学奖**；本轮未检索到 Gairdner、拉斯克、突破奖、Clarivate 引文桂冠等顶级背书（Nobel Forum 邀请为学术报告邀请，非获奖），选题依据为公开影响力与临床转化重要性，需在局限中如实说明。

## 六、预期贡献

- 为生理医学奖轨道提供一份可追溯的调控性坏死档案：2005 Nec-1 命名、2008 RIPK1 靶点、2009 RIPK3、2012 MLKL、非经典 TRIF/ZBP1 通路与疾病转化齐备，关键论文年份、期刊与合作者可回溯；
- 展示「caspase 受抑 → RIPK1–RIPK3 坏死小体 → MLKL 打孔」这一与凋亡并列的程序性死亡范式，与已获奖的凋亡（2002）及已覆盖的焦亡、铁死亡、自噬形成清晰区分；
- 为神经退行、肠炎、缺血再灌注与抗肿瘤坏死相关靶点比较研究提供事实基线。

## 七、局限与风险

- 「有望获奖」为公开热度与影响力选题判断，不构成获奖预测；生理医学奖由卡罗琳斯卡医学院评选，核心人物尚未获得该奖，且本轮未检索到 Gairdner/拉斯克/突破奖/引文桂冠等近期顶级背书，评奖存在不确定性；
- 本课题属实验细胞死亡生物学，不提供数学形式化命题，`candidateStatement` 为占位 `True`、`sorry` 未完成证明，云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build`；
- RIPK1 兼具支架与激酶双重功能、RIPK1 非依赖通路与 MLKL 非依赖坏死仍在研究中，RIPK1/MLKL 抑制剂的成药性、组织选择性与安全性尚未完全成熟；
- 与已获奖方向划界：2002 凋亡（Brenner/Horvitz/Sulston）、2016 自噬（Ohsumi）、2018 免疫检查点、2023 mRNA、2025 Treg 外周耐受、2026 光遗传学均已获奖；本课题与已覆盖的焦亡（GSDMD）、铁死亡、cGAS-STING、Th17、anti-TNF、JAK-STAT 通路相互补充而不重复。

## 八、References（关键资料，可追溯）

1. Degterev A., Huang Z., Boyce M., …, Yuan J. 2005 *Nature Chemical Biology* 1(2):112–119，DOI 10.1038/nchembio711（Nec-1 发现、命名 necroptosis、缺血性脑损伤）：https://www.nature.com/articles/nchembio711
2. Degterev A., Hitomi J., …, Yuan J. 2008 *Nature Chemical Biology* 4(5):313–321，DOI 10.1038/nchembio.83（RIP1 激酶为 necrostatins 特异靶点）：https://www.nature.com/articles/nchembio.83
3. Sun L. et al. 2012 *Cell*，《Mixed Lineage Kinase Domain-like Protein Mediates Necrosis Signaling Downstream of RIP3 Kinase》（MLKL 执行者、necrosulfonamide）：https://www.cell.com/fulltext/S0092-8674(11)01422-X
4. PNAS 2019《Profile of Junying Yuan》（necroptosis 与 RIPK1、2017 NAS、Harvard Hay 讲席）：https://www.pnas.org/content/early/2019/05/14/1906915116.full.pdf
5. 美国国家科学院 Junying Yuan biosketch（上海生、复旦1982、哈佛1989、1992 HMS/MGH、2014 Hay 讲席）：https://www.nasonline.org/directory-entry/junying-yuan-bbnlim/
6. 中科院生物与化学交叉研究中心 袁钧瑛课题组主页（caspase 凋亡开创、necroptosis/RIPK1、临床转化、两度 Nobel Forum）：https://ircbc.ac.cn/team/yjy/ktzz/
7. *Nature Reviews Molecular Cell Biology* 2010《Molecular mechanisms of necroptosis: an ordered cellular explosion》综述：https://www.nature.com/articles/nrm2970.pdf
8. 诺贝尔基金会 2002 生理学或医学奖（凋亡，避让对照）：https://www.nobelprize.org/prizes/medicine/2002/press-release/

## 九、仓库结构

```
doubao-nobel-necroptosis-ripk1-mlkl-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md      # 英文摘要（章节逐条对齐）
├── Topic.lean        # Lean 4 开放命题占位 stub（namespace NobelDaily；sorry 未完成）
├── lakefile.toml     # lake 配置，defaultTargets 与 lean_lib 名 NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 十、许可

本仓库以 Apache-2.0 许可发布。事实档案仅供研究参考，不构成政策主张或对任何机构的背书。
