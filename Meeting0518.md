# GPT4DST Meeting

- Topic: Programing Progress & Free Discussion
- Date: 2024.05.18(Sat.)

## Proceedings in Game Playing Agent @Sakura

> Wu, Y., Tang, X., Mitchell, T., & Li, Y. (2023, October 13). *SmartPlay: A Benchmark for LLMs as Intelligent Agents*. The Twelfth International Conference on Learning Representations. <https://openreview.net/forum?id=S2oTVrlcp3>

> GitHub Repository: <https://github.com/microsoft/SmartPlay>
>
> First Arthor: [Yue Wu | OpenReview](https://openreview.net/profile?id=~Yue_Wu17)

> - Game Agent
> - Benchmark
> - ICLR 2024
> - Microsoft Research & Carnegie Mellon University

![](./assets/SmartPlay/teaser.png)

Figure 1: SmartPlay provides a unified and expandable API with text observations and guidance to perform turn by turn LLM inference on Two-armed Bandits, Rock Paper Scissors, Messenger (Hanjie et al., 2021), Crafter (Hafner, 2021), and Minecraft (Fan et al., 2022) creative navigation tasks.

![](./assets/SmartPlay/fig2.png)

### Background

We introduce a benchmark for evaluating capabilties of a LLM agent, including reasoning with object dependencies, planning ahead, spatial reasoning, learning from history, and understanding randomness.

### Related Work

#### LLM Evaluation

  - using a wide range of tasks and languages (Hendrycks et al., 2020; Liang et al., 2022; Srivastava et al., 2022a; Zhong et al., 2023)
  - automated with poerful LLMs that serve as experts (Zheng et al., 2023; Chiang & Lee, 2023; Dubois et al., 2023)

<details>
    <summary>reference</summary>
  > Dan Hendrycks, Collin Burns, Steven Basart, Andy Zou, Mantas Mazeika, Dawn Song, and Jacob Steinhardt. Measuring massive multitask language understanding. arXiv preprint arXiv:2009.03300, 2020. `MMLU`
  >
  > Percy Liang, Rishi Bommasani, Tony Lee, Dimitris Tsipras, Dilara Soylu, Michihiro Yasunaga, Yian Zhang, Deepak Narayanan, Yuhuai Wu, Ananya Kumar, et al. Holistic evaluation of language models. arXiv preprint arXiv:2211.09110, 2022.
  >
  > Aarohi Srivastava, Abhinav Rastogi, Abhishek Rao, Abu Awal Md Shoeb, Abubakar Abid, Adam Fisch, Adam R Brown, Adam Santoro, Aditya Gupta, Adria Garriga-Alonso, et al. Beyond the imitation game: Quantifying and extrapolating the capabilities of language models. arXiv preprint arXiv:2206.04615, 2022a.
  >
  > Wanjun Zhong, Ruixiang Cui, Yiduo Guo, Yaobo Liang, Shuai Lu, Yanlin Wang, Amin Saied, Weizhu Chen, and Nan Duan. Agieval: A human-centric benchmark for evaluating foundation models. arXiv preprint arXiv:2304.06364, 2023.
  >
  > Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, Siyuan Zhuang, Zhanghao Wu, Yonghao Zhuang, Zi Lin, Zhuohan Li, Dacheng Li, Eric Xing, et al. Judging llm-as-a-judge with mt-bench and chatbot arena. arXiv preprint arXiv:2306.05685, 2023. `NurIPS 2024`
  >
  > Cheng-Han Chiang and Hung-yi Lee. Can large language models be an alternative to human evaluations? arXiv preprint arXiv:2305.01937, 2023.
  >
  > Yann Dubois, Xuechen Li, Rohan Taori, Tianyi Zhang, Ishaan Gulrajani, Jimmy Ba, Carlos Guestrin, Percy Liang, and Tatsunori B. Hashimoto. Alpacafarm: A simulation framework for methods that learn from human feedback, 2023. `NuerIPS 2024`

</details>

#### Using Games to Evaluate Generalist Agents

- **Minecraft (Guss et al., 2021; Fan et al., 2022)**

<details>
    <summary>reference</summary>
> William H Guss, Mario Ynocente Castro, Sam Devlin, Brandon Houghton, Noboru Sean Kuno, Crissman Loomis, Stephanie Milani, Sharada Mohanty, Keisuke Nakata, Ruslan Salakhutdinov, et al. The minerl 2020 competition on sample efficient reinforcement learning using human priors. arXiv preprint arXiv:2101.11071, 2021.
>
> Linxi Fan, Guanzhi Wang, Yunfan Jiang, Ajay Mandlekar, Yuncong Yang, Haoyi Zhu, Andrew Tang, De-An Huang, Yuke Zhu, and Anima Anandkumar. Minedojo: Building open-ended embodied agents with internet-scale knowledge. arXiv preprint arXiv:2206.08853, 2022. `NeurIPS 2022`

</details>

#### Creating/Coverting to Text Games

Text games (Côté et al., 2018; Küttler et al.,2020; Zhong et al., 2019; Hanjie et al., 2021) are interactive simulations where the game state and action space are in natural language, often used to benchmark skills like planning, exploration, and memory. SmartPlay features a text game (Messenger) with procedural game rule generation (Hanjie et al., 2021) to test the generalization of the LLM agents at language understanding and planning. To capture real-world challenges like spatial-reasoning, we study converting 2D/3D games into text-games. Shridhar et al. (2020b) demonstrated the possibility of converting a 3D embodied indoor environment (Shridhar et al., 2020a) into a TextWorld (Côté et al., 2018) game by “listing” all the objects in text. However, such conversion relies on low-level controllers and teleportation, trivializing the environments for current LLMs (Micheli & Fleuret, 2021; Wu et al., 2023b). Therefore, we follow Wu et al. (2023c) to offer a list of objects/observations with directional relationship to the agent: “to your south-east.” Such description allows LLMs to make meaningful progress without low-level controllers (Wu et al., 2023c).

<details>
    <summary>reference</summary>
> Marc-Alexandre Côté , Akos K ́ ad ́ ar, Xingdi Yuan, Ben Kybartas, Tavian Barnes, Emery Fine, James Moore, Matthew Hausknecht, Layla El Asri, Mahmoud Adada, et al. Textworld: A learning environment for text-based games. In Workshop on Computer Games, pp. 41–75. Springer, 2018. `IJCAI`
>
> Heinrich Küttler , Nantas Nardelli, Alexander Miller, Roberta Raileanu, Marco Selvatici, Edward Grefenstette, and Tim Rockt ̈ aschel. The nethack learning environment. Advances in Neural Information Processing Systems, 33:7671–7684, 2020. `NeurIPS 2020`
>
> Victor Zhong, Tim Rockt ̈ aschel, and Edward Grefenstette. Rtfm: Generalising to novel environment dynamics via reading. arXiv preprint arXiv:1910.08210, 2019.
>
> Austin W Hanjie, Victor Y Zhong, and Karthik Narasimhan. Grounding language to entities and dynamics for generalization in reinforcement learning. In International Conference on Machine Learning, pp. 4051–4062. PMLR, 2021. `PMLR 2021`
>
> Mohit Shridhar, Xingdi Yuan, Marc-Alexandre Cˆ ot ́ e, Yonatan Bisk, Adam Trischler, and Matthew Hausknecht. Alfworld: Aligning text and embodied environments for interactive learning. arXiv preprint arXiv:2010.03768, 2020b.
>
> Mohit Shridhar, Jesse Thomason, Daniel Gordon, Yonatan Bisk, Winson Han, Roozbeh Mottaghi, Luke Zettlemoyer, and Dieter Fox. Alfred: A benchmark for interpreting grounded instructions for everyday tasks. In Proceedings of the IEEE/CVF conference on computer vision and pattern recognition, pp. 10740–10749, 2020a. `CVPR 2020`
>
> Vincent Micheli and Fran ̧ cois Fleuret. Language models are few-shot butlers. arXiv preprint arXiv:2104.07972, 2021.
>
> Yue Wu, So Yeon Min, Yonatan Bisk, Ruslan Salakhutdinov, Amos Azaria, Yuanzhi Li, Tom Mitchell, and Shrimai Prabhumoye. Plan, eliminate, and track–language models are good teachers for embodied agents. arXiv preprint arXiv:2305.02412, 2023b.
>
> Yue Wu, So Yeon Min, Shrimai Prabhumoye, Yonatan Bisk, Ruslan Salakhutdinov, Amos Azaria, Tom Mitchell, and Yuanzhi Li. Spring: Gpt-4 out-performs rl algorithms by studying papers and reasoning. arXiv preprint arXiv:2305.15486, 2023c.

</details>

### Main Contributions

- a benchmark named `SmartPlay` is introduced, including Two-armed Bandits, Rock Paper Scissors, Messenger, Crafter, and Minecraft
- `SmartPlay` evaluates basic abilities and noval abilities
  - instruction following and in-context reasoning
  - planning, understanding of randomness, 2D/3D spatial reasonging and error handling

### Methodology and Experiments

#### Minecraft

For the human written instruction manual, we inform the agent that its **goal** is to <u>find a specific biome `g` in Minecraft, and offer an advice on how to interpret the visual descriptor output for Minecraft</u>.

To succeed in the creative “find” tasks, a LLM agent has to have enough domain knowledge about different biomes in Minecraft, and be able to correlate visual observation (text description of visual world) with domain knowledge, and navigate in a 3D environment. Overall, the challenges include: 1) planning, 2) domain knowledge, 3) 3D spatial reasoning, 4) generalization.

##### Example input

```python
Instruction Manual: 
You are in Minecraft and your goal is to find a forest biome. You are not allowed to craft anything. 

In your observation, you are provided the amount of space an object takes in your field of view. Note that objects of the same size takes more space when they are closer to you. 

Observation Example: 
You took action Move East. 

Coordinate (-253.12,71.75,248.64). Facing east. 

You’re not aiming at any block. 
Around you: 
- leaves, 3.96 blocks away, above you to north-west 
- wood, 4.24 blocks away, to north-west 
- grass block, 1.34 blocks away, below you to north-east 
- dirt, 3.33 blocks away, below you to north-east 
- stone, 4.67 blocks away, below you to north-east 

You see: 
- grass block, 1.36 blocks away, below you to north-west, taking 51% of screen 
- sand, 8.29 blocks away, below you to south-west, taking 4% of screen 
- leaves, 4.47 blocks away, above you to north-west, taking 17% of screen - grass, 5.49 blocks away, above you to north-west, taking 1% of screen 
- wood, 11.07 blocks away, above you to north-west, taking 0% of screen
```



#### (omitted) Other 5 games

### Results

| Env | Input | Manual | History | Rollout | Action Space | Trials |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
|   Bandits   |    Text  |   Background   |  50    |    50  |   2   |   20   |
|    RockPaperScissors  |  Text    |  Background,Rules    |  50    |   50   |   3   |   20   |
| Hanoi | Text | Background,Rules,Examples | 30 | 30 | 6 | 10 |
| Messenger | Visual   description | Background,Rules,Advice | 2 | 4~128 | 5 | 100 |
| Crafter | Visual description | Background,Rules,Advice | 5 | 10k | 17 | 10 |
| Minecraft | Visual description | Objective | 2 | 200 | 4 | 20 |

<div align="center">
    Table 1: Specifications for each game in SmartPlay. In addition to the table, the manual input contains a list available actions for all games. Input, manual, action space, and rollout length should not be modified. History length and trial numbers could be increased to suite future needs.
</div>

| LLM              | Bandit | RPS  | Hanoi | MessengerL1 | MessengerL2 | Craft | Minecraft |
| ---------------- | ------ | ---- | ----- | ----------- | ----------- | ----- | --------- |
| Human Baseline   | 1.00   | 1.00 | 1.00  | 1.00        | 1.00        | 1.00  | 1.00      |
| GPT-4-0613       | 1.00   | 0.91 | 0.83  | 0.90        | 0.93        | 0.26  | 0.61      |
| GPT-4-0314       | 0.97   | 0.98 | 0.90  | 0.87        | 0.97        | 0.32  | 0.59      |
| text-davinci-003 | 1.04   | 0.40 | 0.50  | 0.62        | 0.46        | 0.07  | 0.45      |
| Claude           | 0.72   | 0.47 | 0.67  | 0.44        | 0.60        | 0.05  | 0.50      |
| Bard             | 0.86   | 0.30 | 0.67  | 0.61        | 0.40        | 0.04  | 0.54      |
| llama-2-13b      | 0.50   | 0.35 | 0.37  | 0.12        | 0.13        | 0.04  | 0.61      |
| llama-13b        | 0.68   | 0.50 | 0.33  | 0.16        | 0.06        | 0.04  | 0.50      |
| vicuna-13b       | 0.64   | 0.17 | 0.07  | 0.00        | 0.12        | 0.02  | 0.43      |

<div align="center">
    Table 2: Comparison of performance of different LLMs in terms of average score on BanditTwoArmedHighLowFixed-v0, RockPaperScissorBasic-v0, Hanoi3Disk-v0, MessengerL1v0, MessengerL2-v0, Crafter-v0, MinedojoCreative0-v0. All scores are normalized relative to human performance (unnormalized version in Table 4). GPT-4 variants out-perform other LLMs by significant margins, but still greatly under-perform human baselines. We observe significant performance gaps between SOTA LLMs and human baseline on Hanoi, Crafter, and Minecraft. Hanoi, Crafter challenges planning and reasoning, and Minecraft challenges 3D spatial reasoning.
</div>
