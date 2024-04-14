---
marp: true
---

# GPT4DST Meeting

- Topic: Paper Reading & Paper Discussion
- Date: 2024.04.13(Sat.)

---

## [SPRING: Studying the Paper and Reasoning to Play Games](https://arxiv.org/abs/2305.15486) (NeurIPS2023)

> GitHub: <https://github.com/holmeswww/spring>

![SPRING: Studying the Paper and Reasoning to Play Games](https://github.com/Bili-Sakura/GPT4DST/raw/main/assets/SPRING/Arvix.png)

---

## Overview of `SPRING`

![Overview](https://github.com/Bili-Sakura/GPT4DST/raw/main/assets/SPRING/Figure1.png)

---

## Introduction

### Background

Open-world survival games: Minecraft ([Fan et al., 2022](https://arxiv.org/abs/2206.08853)) and Crafter ([Hafner, 2021](https://arxiv.org/abs/2109.06780))

### Challenges

- procedural generation requires strong generalization
- diverse action space requires **multi-task capabilities**
- technology tree requires **long-term planning** and deep exploration
- diverse and conflicting objectives requires **goal prioritization**

---

## Introduction

> Reinforcement learning (RL) has been the go-to approach for game-based problems, with numerous successes in games like Go ([Silver et al., 2017](https://www.nature.com/articles/nature24270)), robotics ([Fu et al., 2020;](https://arxiv.org/abs/2004.07219) [Hafner et al., 2023](https://arxiv.org/abs/2301.04104)) and various video games ([Vinyals et al., 2019;](https://www.nature.com/articles/s41586-019-1724-z)) ([Schrittwieser et al., 2020;](https://www.nature.com/articles/s41586-020-03051-4) [Badia et al., 2020;](https://arxiv.org/abs/2003.13350)[Hafner et al., 2023](https://arxiv.org/abs/2301.04104)).

**Limitation of RL: high sample complexity & incompatibility with prior knowledge**

> LLMs serve as a candidate for incorporating prior knowledge and in-context reasoning for game-based problems, particularly when it comes to addressing the aforementioned limitations of RL.
---

## Introduction

### Main Contributions

• SPRING is the first to tackle a competitive RL benchmark by explicitly extracting multiple interactions and tech-tree dependencies directly from an academic paper.
• We are the first to show SOTA performance in a challenging open world game with a zero-shot LLM-based (GPT-4) policy
• We study the quality of in-context “reasoning” induced by different prompts and propose a controlled chain-of-thought prompting through a DAG of questions for decision making.

> Notes: benchmark; interactions; tech-tree; zero-shot; COT; DAG

---

## Method

### Studying the paper: Context from LATEX source

![Figure2](https://github.com/Bili-Sakura/GPT4DST/raw/main/assets/SPRING/Figure2.png)

---

## Method: Reasoning

![Figure3](https://github.com/Bili-Sakura/GPT4DST/raw/main/assets/SPRING/Figure3.png)

---

## Results and Evaluation: RL Baseline

![Table2](https://github.com/Bili-Sakura/GPT4DST/raw/main/assets/SPRING/Table2.png)

---

## Results and Evaluation: Overall Results

![Figure4](https://github.com/Bili-Sakura/GPT4DST/raw/main/assets/SPRING/Figure4.png)

---

## Related Work

### Paper (Core References)

> First Author: Danijar Hafner (Google Researcher/DeepMind)

[Mastering Atari with Discrete World Models](https://arxiv.org/abs/2010.02193) (ICLR2021)

[Benchmarking the Spectrum of Agent Capabilities](https://arxiv.org/abs/2109.06780) (ICLR2022)

[Mastering Diverse Domains through World Models](https://arxiv.org/abs/2301.04104) (Arvix2023)

### Code

SmartPlay: <https://github.com/microsoft/SmartPlay>
> SmartPlay is a `benchmark` for Large Language Models (LLMs). Uses a variety of games to test various important LLM capabilities as agents. SmartPlay is designed to be easy to use, and to support future development of LLMs.

---

## Take-Home Notes

1. Agent + Knowledge > Reinforcement Learning
2. GPT-4 outperforms other foundation models in reasoning.
3. High quality corpus of domain-specified knowledge is demanded.
4. Compared to previous works on open-world survival game playing agents such as `Minecraft`/`Crafter`/`...`, we are the **pioneers** who implement LLM/Agent on `Don't Starve Together(DST)`. Moreover, `DST` seems to be the only survival game whose environmental variables is available for researchers/developers.

---

## Conception of Our Paper

### DST-Agent: Perception-Based Agent in a Difficult Survival Game

> **Perception** + Inference + Action Execution (Loop/Cycle/Iteration)

---

### Abstract (demo ver.)

Open-world survival games pose significant challenges for AI algorithms. Current works use vision-language models to understand and interact with environment, which demands high computational resources. Don't Starve Together(DST) is a develop-free open world survival game, where environmental variables is available for mod developer. Given the convenience of DST, We propose DST-Agent, an agent whose instruction is deeply integrated with game environment variables by deploying it as an in-game workshop mod. Our DST-Agent framework employs a directed acyclic graph (DAG) with game-related questions as nodes and dependencies as edges. We identify the optimal action to take in the environment by traversing the DAG and calculating LLM responses for each node in topological order, with the LLM’s answer to final node directly translating to environment actions. Our experiments suggest that LLMs, when prompted with consistent chain-of-thought, have great potential in completing sophisticated high-level trajectories.Quantitatively, DST-Agent with GPT-4 outperforms all state-of-the-art RL baselines, trained for 1M steps, without any training.

---

# Appendix：A Survey of `MC-Agent`

## Video PreTraining (VPT): Learning to Act by Watching Unlabeled Online Videos (OpenAI, NeurIPS2022)

## Ghost in the Minecraft: Generally Capable Agents for Open-World Environments via Large Language Models with Text-based Knowledge and Memory （THU, Arxiv2023）

## STEVE-1: A Generative Model for Text-to-Behavior in Minecraft (NeurIPS2023)

## Auto MC-Reward: Automated Dense Reward Design with Large Language Models for Minecraft (CUHK, CVPR2024)

---

## Video PreTraining (VPT): Learning to Act by Watching Unlabeled Online Videos (OpenAI, NeurIPS2022)

基于嘈杂的互联网规模数据集进行对文本、图像等的模型训练技术已经被大量研究。然而，对于许多顺序决策领域，如机器人、视频游戏和计算机使用，公开可用的数据不包含相同的可以用作训练的标签。我们通过半监督模仿学习将互联网规模的预训练范式扩展到顺序决策领域，其中机器通过观看在线无标签视频来学习行动。具体来说，实验表明用少量标记的数据就可以训练一个足够准确的逆动力学模型，来标记一个巨大的未标记的在线数据源。我们通过玩家上传的游玩《我的世界》（Minecraft，MC）的在线视频，从中训练一个一般的行为先验。尽管使用了本地人机界面（20赫兹的鼠标和键盘），我们表明这种行为先验具有重要的零样本学习能力（zero-shot capabilities），并且可以通过模仿学习和强化学习进行微调，以完成不可能通过强化学习从头开始学习的艰苦探索任务。对于许多任务，我们的模型表现出人类水平的性能，我们是第一个报告能够制作钻石工具的机器人，这需要熟练的人类超过20分钟（24,000个环境动作）的游戏时间来完成。

---

Pretraining on noisy, internet-scale datasets has been heavily studied as a technique for training models with broad, general capabilities for text, images, and other modalities. However, for many sequential decision domains such as robotics, video games, and computer use, publicly available data does not contain the labels required to train behavioral priors in the same way. We extend the internet-scale pretraining paradigm to sequential decision domains through semi-supervised imitation learning wherein agents learn to act by watching online unlabeled videos. Specifically, we show that with a small amount of labeled data we can train an inverse dynamics model accurate enough to label a huge unlabeled source of online data – here, online videos of people playing Minecraft – from which we can then train a general behavioral prior. Despite using the native human interface (mouse and keyboard at 20Hz), we show that this behavioral prior has nontrivial zero-shot capabilities and that it can be fine-tuned, with both imitation learning and reinforcement learning, to hard-exploration tasks that are impossible to learn from scratch via reinforcement learning. For many tasks our models exhibit human-level performance, and we are the first to report computer agents that can craft diamond tools, which can take proficient humans upwards of 20 minutes (24,000 environment actions) of game-play to accomplish

---

## Video PreTraining (VPT): Learning to Act by Watching Unlabeled Online Videos (OpenAI, NeurIPS2022)
<!-- ![Figure2(main)](https://github.com/Bili-Sakura/GPT4DST/raw/main/assets/VPT/Figure2.png) -->
<!-- ![Figure2(dev)](https://github.com/Bili-Sakura/GPT4DST/raw/dev/assets/VPT/Figure2.png) -->
![Figure2](https://raw.githubusercontent.com/wiki/Bili-Sakura/GPT4DST/assets/VPT/Figure2.png)

---

## Video PreTraining (VPT): Learning to Act by Watching Unlabeled Online Videos (OpenAI, NeurIPS2022)
<!-- ![Figure6(main)](https://github.com/Bili-Sakura/GPT4DST/raw/main/assets/VPT/Figure6.png) -->
<!-- ![Figure6(dev)](https://github.com/Bili-Sakura/GPT4DST/raw/dev/assets/VPT/Figure6.png) -->
![Figure6](https://raw.githubusercontent.com/wiki/Bili-Sakura/GPT4DST/assets/VPT/Figure6.png)

---

<!-- ![Arxiv(main)](https://github.com/Bili-Sakura/GPT4DST/raw/main/assets/Ghost_in_the_ Minecraft/Arxiv.png) -->
<!-- ![Arxiv(dev)](https://github.com/Bili-Sakura/GPT4DST/raw/dev/assets/Ghost_in_the_ Minecraft/Arxiv.png) -->
![Arxiv](https://raw.githubusercontent.com/wiki/Bili-Sakura/GPT4DST/assets/Ghost_in_the_Minecraft/Arxiv.png)

---

## Ghost in the Minecraft: Generally Capable Agents for Open-World Environments via Large Language Models with Text-based Knowledge and Memory （THU，Arxiv2023）
<!-- ![Figure1(main)](https://github.com/Bili-Sakura/GPT4DST/raw/main/assets/Ghost_in_the_ Minecraft/Figure1.png) -->
<!-- ![Figure1(dev)](https://github.com/Bili-Sakura/GPT4DST/raw/dev/assets/Ghost_in_the_ Minecraft/Figure1.png) -->
![Figure1](https://raw.githubusercontent.com/wiki/Bili-Sakura/GPT4DST/assets/Ghost_in_the_Minecraft/Figure1.png)

---

## Ghost in the Minecraft: Generally Capable Agents for Open-World Environments via Large Language Models with Text-based Knowledge and Memory （THU，Arxiv2023）
<!-- ![Figure2(main)](https://github.com/Bili-Sakura/GPT4DST/raw/main/assets/Ghost_in_the_ Minecraft/Figure2.png) -->
<!-- ![Figure2(dev)](https://github.com/Bili-Sakura/GPT4DST/raw/dev/assets/Ghost_in_the_ Minecraft/Figure2.png) -->
![Figure2](https://raw.githubusercontent.com/wiki/Bili-Sakura/GPT4DST/assets/Ghost_in_the_Minecraft/Figure2.png)

---

## Ghost in the Minecraft: Generally Capable Agents for Open-World Environments via Large Language Models with Text-based Knowledge and Memory （THU，Arxiv2023）
<!-- ![Figure3(main)](https://github.com/Bili-Sakura/GPT4DST/raw/main/assets/Ghost_in_the_ Minecraft/Figure3.png) -->
<!-- ![Figure3(dev)](https://github.com/Bili-Sakura/GPT4DST/raw/dev/assets/Ghost_in_the_ Minecraft/Figure3.png) -->
![Figure3](https://raw.githubusercontent.com/wiki/Bili-Sakura/GPT4DST/assets/Ghost_in_the_Minecraft/Figure3.png)

---

## STEVE-1: A Generative Model for Text-to-Behavior in Minecraft (NeurIPS2023)
<!-- ![Arxiv(main)](https://github.com/Bili-Sakura/GPT4DST/raw/main/assets/STEVE-1/Arxiv.png) -->
<!-- ![Arxiv(dev)](https://github.com/Bili-Sakura/GPT4DST/raw/dev/assets/STEVE-1/Arxiv.png) -->
![Arxiv](https://raw.githubusercontent.com/wiki/Bili-Sakura/GPT4DST/assets/STEVE-1/Arxiv.png)

---

## Auto MC-Reward: Automated Dense Reward Design with Large Language Models for Minecraft (CUHK，CVPR2024)
<!-- ![Arxiv(main)](https://github.com/Bili-Sakura/GPT4DST/raw/main/assets/Auto_MC-Reward/Arxiv.png) -->
<!-- ![Arxiv(dev)](https://github.com/Bili-Sakura/GPT4DST/raw/dev/assets/Auto_MC-Reward/Arxiv.png) -->
![Arxiv](https://raw.githubusercontent.com/wiki/Bili-Sakura/GPT4DST/assets/Auto_MC-Reward/Arxiv.png)

<img src="../assets/Auto_MC-Reward/Arxiv.png" alt="">
<img src="https://raw.githubusercontent.com/wiki/Bili-Sakura/GPT4DST/assets/Auto_MC-Reward/Arxiv.png" alt="">

---

## References

1. Baker, B., Akkaya, I., Zhokov, P., Huizinga, J., Tang, J., Ecoffet, A., ... & Clune, J. (2022). Video pretraining (vpt): Learning to act by watching unlabeled online videos. Advances in Neural Information Processing Systems, 35, 24639-24654.
2. Zhu, X., Chen, Y., Tian, H., Tao, C., Su, W., Yang, C., ... & Dai, J. (2023). Ghost in the minecraft: Generally capable agents for open-world enviroments via large language models with text-based knowledge and memory. arXiv preprint arXiv:2305.17144.
3. Li, H., Yang, X., Wang, Z., Zhu, X., Zhou, J., Qiao, Y., Wang, X., Li, H., Lu, L., & Dai, J. (2023). Auto MC-Reward: Automated Dense Reward Design with Large Language Models for Minecraft. ArXiv, abs/2312.09238.
4. Lifshitz, S., Paster, K., Chan, H., Ba, J., & McIlraith, S. (2024). Steve-1: A generative model for text-to-behavior in minecraft. Advances in Neural Information Processing Systems, 36.
