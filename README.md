# Chinese Normative Academic Writing

一套面向中文哲学、伦理学、科技伦理学及相邻规范研究的学术写作 Skill（适配 Codex、Antigravity 与其他支持 `SKILL.md` 的智能体环境）。

它不只是做字面润色或标点纠错，而是同时管住好文章的**外在骨架**与**内在血肉**：

~~~text
首段亮明实践议题中的规范张力（技术理解退居幕后支撑）
→ 锁定唯一中心问题与同层递进步骤
→ 围绕竞争性回答展开理由比较与极简反例检验（替代“找现象套理论”）
→ 控制句段信息浓度与中文完整句法
→ 按含金量织入直接引语与深度转述，保持来源边界
→ 清除术语拼盘、段尾套话与公文小标题，正面发布最强贡献
~~~

## 为什么持续迭代这个 Skill

规范学术写作中最常见的失分点，往往不只是句子不通顺，而是：

- 开篇连写半页故事或两段技术流程说明书，读者翻到第二页还看不出要研究什么哲学问题；
- 把论文写成“技术现象描述 + 现成哲学理论贴标签”的两张皮，缺少对竞争性回答的理由检验；
- 将不同逻辑层次的选项（如“是否允许差异并存”“采用何种计票程序”“何种实质负担原则构成约束”）平铺为同级并列方案；
- 收束或过渡时堆砌“把 A、B、C 与 D 结合起来”的术语拼盘，或每段末尾机械贴上“这项研究说明……”；
- 小标题堆叠“主体、困境、转向、局限、权力边界”等空泛词，或在综述中作“国外重技术实证、国内重伦理思辨”的粗暴二分；
- 一句话同时塞入定义、原因、限定、反例和结论，或用机械逗号、冒号、破折号切断紧密的中文句法；
- 给普通背景常识硬套引号充当直接引用，或将顺序编码独立文献合并成 `[1,2]`；
- 为了显得谨慎而穿满防御性盔甲，或每轮修改不断新造术语框架、永无停止线。

本 Skill 将经典与当代优秀哲学论文的论证方法及实战审稿教训转化为可执行的写作与审核准则。

## 标志性原则

- **首段立规范张力，技术居幕后，案例作试金石。**
- **靠竞争性回答的递进检验推进，不搞“找现象套理论”。**
- **一篇文稿只保留一个中心问题，并列步骤必须处于同一逻辑层次。**
- **严格区分“研究内容”与“理论意义”，不把步骤复述当理论贡献。**
- **一句话原则上只完成一个主要论证动作，重要内容按读者处理顺序出现。**
- **用单变量微调的极简例子让推理可见，举例后立即回到一般判断。**
- **共享立场归类合标，承重文献完整重建；直接引语讲究不可替代性与前后推进。**
- **先完整句法，后决定标点；判断动词与宾语之间默认不断开。**
- **用一句实质思想动作代替术语拼盘，删去段尾机械点评签，小标题中性具体。**
- **保留真实边界，不穿防御盔甲；达到学术充分性后立即停止重构。**

## 目录结构与强制路由分工

~~~text
Chinese-Normative-Academic-Writing/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── real-question-and-argument.md
    ├── concrete-language-and-story.md
    ├── evidence-and-academic-release.md
    ├── collaborative-learning-and-citation.md
    └── revision-and-sufficiency.md
~~~

各文件职责：

| 文件 | 核心职责 |
| --- | --- |
| [SKILL.md](SKILL.md) | 好文章四项共性、按任务强制加载路由、句法与学术品味红线、交付前六查 |
| [real-question-and-argument.md](references/real-question-and-argument.md) | 外在骨架：问题立意、技术幕后原则、竞争性回答递进法、同层检验与意义区分 |
| [concrete-language-and-story.md](references/concrete-language-and-story.md) | 内在血肉：开篇节奏、信息浓度、句法标点、单变量微调例子与学术品味四则 |
| [evidence-and-academic-release.md](references/evidence-and-academic-release.md) | 证据层级、综述详略配重、反粗暴二分、学术发布与非防御表达 |
| [collaborative-learning-and-citation.md](references/collaborative-learning-and-citation.md) | 参与式协作、向哲学名篇学架子与血肉、阵营合标与承重深挖、直引三步织入法 |
| [revision-and-sufficiency.md](references/revision-and-sufficiency.md) | 先诊断后改写、最小完整修改、奥卡姆剃刀、控制/读者双检查与停止线 |

## 安装与同步

### Codex 环境

~~~powershell
git clone https://github.com/gearssocial-arch/Chinese-Normative-Academic-Writing.git "$env:USERPROFILE\.codex\skills\chinese-normative-academic-writing"
~~~

### Antigravity / 通用 `.agents` 环境

~~~powershell
git clone https://github.com/gearssocial-arch/Chinese-Normative-Academic-Writing.git "$env:USERPROFILE\.agents\skills\chinese-normative-academic-writing"
~~~

## 与其他 Skills 协同

- `academic-research-suite`：完整深度研究、系统综述、全流程审核和同行评审；
- `nature-academic-search`：多源文献检索、DOI、引文与引用关系核验；
- `writing-anti-ai`：用户明确要求的去 AI 痕迹或终稿自然度审校（不得改变核心论证、必要限定、术语、引文或作者立场）。

## 版本纪律

当前版本：**V1.4**

- **V1.4**：对照伦理学经典与当代分析哲学、科技伦理期刊优秀论文，系统重构“外在骨架”与“内在血肉”：（1）修正旧版“叙事开篇”误区，明确首段立规范张力、技术理解居幕后、严格区分研究内容与理论意义；（2）引入“竞争性回答的递进检验法”替代“现象+理论贴签”，增加并列项同层逻辑检验与单变量微调案例法；（3）新增学术品味硬约束（禁术语拼盘、禁段尾机械点评签、小标题中性具体、禁印象式中外二分、直引含金量与三步织入法、顺序编码独立标注 `[1][2]`）；（4）将主文件软路由升级为按任务强制分册加载与交付前六查，防止执行时漏看分册规则。
- **V1.3**：增加参与式学术协作、以相关优秀研究为范例的学习，以及引文位置与正文论证关系的判断。
