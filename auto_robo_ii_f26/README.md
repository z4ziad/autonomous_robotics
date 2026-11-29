<p align="center">
  <img src="../learning_policies_lab/assets/logo.png" alt="CMU ECE Autonomous Robotics logo" width="420">
</p>
<h1 align="center">Autonomous Robotics II: Robot Learning Policies</h1>

<p align="center">
  Carnegie Mellon University · Electrical and Computer Engineering · Fall 2026<br>
  18-842 / 18-442 · Instructor: Prof. Ziad Youssfi
</p>

---

**Contents:** [Course description](#course-description) · [Lectures](#lectures) · [Lab](#lab)

## Course description

For most of their history, robots have been programmed with explicit rules: e.g., move the arm x degrees to the left and z degrees down and close the gripper. That works on a factory line where nothing changes, but it fails the moment a part is out of place. Today, a robot can be taught a task in an afternoon of showing, recognize objects, follow instructions it was never shown, and keep improving on its own. This course is about how these learning methods or "policies" work.

The course examines three learning policy types:

- **Copying (Imitation Learning):** We record a person doing the task through the robot and train a model to reproduce the motion. This policy works, but the robot knows only what it has seen.
- **Generalizing (VLA):** We start from an LLM that has already learned from the Internet what things look like and what words mean, and attach the LLM to the robot's motors. Now the robot knows, for example, what a vial is before it has seen one, though it can still only move in ways it was shown.
- **Rewarding (Reinforcement Learning):** We let the robot try the task, tell it when it succeeded, and let it improve from its own attempts.

Today, the models for these robot learning policies are a hundred times smaller than just a couple of years ago. New robotic arms can be 3D printed to reduce cost. Thus, a team of students with a desktop PC can collect data, train open-source policies, and get real answers in a semester and find out which policies work best for which tasks.

## Lectures

The lectures follow one path: LLM → VLM → imitation learning → VLA → reinforcement learning. Each title links to the slides (PDF) in [`lectures/`](lectures/). Lecture numbers match the slide file names.

### Foundations: language and vision models

**Lecture 0 · [Autonomous Robotics II: Introduction](lectures/00_Intro.pdf)**. 
Course learning objectives, grading and hardware.
The three pillars of the course: foundation models, imitation learning and reinforcement learning.

**Lecture 1 · Large Language Models: [Part 1](lectures/01_LLMs.pdf)** & **[part 2](lectures/01_LLMs_2.pdf)**.   
Part1: How GPT-2 reads a sentence: tokens, embeddings, and self-attention with queries, keys and values.
Part 2: Adds self-attention heads using the matrix view, the feed-forward layer and next-token prediction.<br>   
- *Papers:*
  - Vaswani et al., [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (2017)
  - Radford et al., [Language Models are Unsupervised Multitask Learners](https://github.com/openai/gpt-2) (GPT-2, 2019)

**Lecture 2 · [Can Transformers "See" Images? ViT & CLIP](lectures/02_ViT_CLIP%20%282%29.pdf)**.  
ViT cuts an image into patches and feeds them to a transformer as tokens. CLIP trains an image encoder and a text encoder on captioned images, so that both share one embedding space.<br>   
- *Papers:*. 
  - Dosovitskiy et al., [An Image is Worth 16x16 Words](https://arxiv.org/abs/2010.11929) (ViT, 2021) · 
  - Radford et al., [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020) (CLIP, 2021)

### Copying: imitation learning

**Lecture 3 · [Learning by Copying: Behavior Cloning, Why It Drifts and How DAgger Fixes It](lectures/03_Imitation_learning.pdf)**.  
Behavior cloning is supervised learning on recorded observation and action pairs.
Small errors compound into drift, and the fixes are varied data, DAgger, and fewer decisions per episode.<br>  
- *Papers:* 
  - Pomerleau, [ALVINN: An Autonomous Land Vehicle in a Neural Network](https://proceedings.neurips.cc/paper/1988/hash/812b4ba287f5ee0bc9d43bbf5bbe87fb-Abstract.html) (1988) · 
  - Ross, Gordon & Bagnell, [A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning](https://arxiv.org/abs/1011.0686) (DAgger, 2011) · 
  - Ross & Bagnell, [Efficient Reductions for Imitation Learning](https://proceedings.mlr.press/v9/ross10a.html) (2010)

**Lecture 4 · [Pixels to Motor Commands & Sim-to-Real Gap](lectures/04_Pixels_to_Motor.pdf)**.  
In 2016, one network learned to go from camera pixels to motor torques, taught by a convolution neural networks as trajectory optimizer. A simulator can be the teacher too, but it suffers from the sim-to-real four gaps.  The strategies address them are discussed.<br> 
- *Papers:* 
  - Levine, Finn, Darrell & Abbeel, [End-to-End Training of Deep Visuomotor Policies](https://arxiv.org/abs/1504.00702) (2016) · 
  - Tobin et al., [Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World](https://arxiv.org/abs/1703.06907) (2017)

**Lecture 5 · [The ACT Imitation Learning Policy & The ALOHA Robot](lectures/05_ACT_ALOHA.pdf)**. 
ACT predicts a chunk of 100 actions at once and averages overlapping chunks for smooth motion. A style variable lets it learn from varied human demonstrations on the low-cost ALOHA robot.<br>
- *Papers:* 
  - Zhao, Kumar, Levine & Finn, [Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware](https://arxiv.org/abs/2304.13705) (ACT, 2023) · 
  - Sohn, Lee & Yan, [Learning Structured Output Representation using Deep Conditional Generative Models](https://papers.nips.cc/paper/2015/hash/8d55a249e6baa5c06772297520da2051-Abstract.html) (CVAE, 2015) · 
  - Carion et al., [End-to-End Object Detection with Transformers](https://arxiv.org/abs/2005.12872) (DETR, 2020)

**Lecture 6 · [Diffusion Policy: Generating Robotic Actions from Learned Diffusion](lectures/06_Diffusion_.pdf)**
A diffusion model learns to remove noise step by step, the way image generators do. Diffusion Policy uses the same idea to generate chunks of robot actions from camera observations.<br>
- *Papers:* 
  - Chi et al., [Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://arxiv.org/abs/2303.04137) (2023) · 
  - Ho, Jain & Abbeel, [Denoising Diffusion Probabilistic Models](https://arxiv.org/abs/2006.11239) (2020) · 
  - Song, Meng & Ermon, [Denoising Diffusion Implicit Models](https://arxiv.org/abs/2010.02502) (2021)

### Generalizing: vision-language-action models

**Lecture 7 · [LLaVA (Large Language and Vision Assistant): A Large Language Model that Can See](lectures/07_LLaVA.pdf)**
LLaVA joins a frozen CLIP image encoder to a language model through a small trained connector. It answers questions about a picture but outputs only words, which sets up the step from sentences to actions.<br>
- *Papers:* 
  - Liu, Li, Wu & Lee, [Visual Instruction Tuning](https://arxiv.org/abs/2304.08485) (LLaVA, 2023) · 
  - Radford et al., [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020) (CLIP, 2021) · 
  - Liu, Li, Li & Lee, [Improved Baselines with Visual Instruction Tuning](https://arxiv.org/abs/2310.03744) (LLaVA-1.5, 2023)

**Lecture 8 · [RT-1, Behavior Cloning at Scale: With No Language Model Inside](lectures/08_RT-1.pdf)**
RT-1 is behavior cloning on 130,000 demonstrations of 700 tasks from 13 robots, with each action output as tokens. Its data study shows that the variety of tasks matters more than the number of episodes.<br>
- *Papers:* 
  - Brohan et al., [RT-1: Robotics Transformer for Real-World Control at Scale](https://arxiv.org/abs/2212.06817) (2022) · 
  - Perez et al., [FiLM: Visual Reasoning with a General Conditioning Layer](https://arxiv.org/abs/1709.07871) (2018) · 
  - Ryoo et al., [TokenLearner](https://arxiv.org/abs/2106.11297) (2021)

**Lecture 9 · [RT-2: The Language Model Emits the Action Tokens](lectures/09_RT-2.pdf)**
RT-2 fine-tunes a vision-language model on web data and robot data together, so that its answer is an action. It doubles RT-1's success on unseen cases, but it learns no new motions and runs at 1 to 3 Hz from a data center.<br>
- *Papers:* 
  - Brohan et al., [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control](https://arxiv.org/abs/2307.15818) (2023) · 
  - Chen et al., [PaLI-X](https://arxiv.org/abs/2305.18565) (2023) · Driess et al., [PaLM-E: An Embodied Multimodal Language Model](https://arxiv.org/abs/2303.03378) (2023)

**Lecture 10 · [Data Collection: The Procedure](lectures/10_Data_Collection.pdf)** 
Five teams record vial-to-rack episodes on three stations, real and simulated, following one procedure. We discuss the procedure so that the separately recorded parts can merge into one class dataset.<br>
- *Papers:* 
  - Brohan et al., [RT-1: Robotics Transformer for Real-World Control at Scale](https://arxiv.org/abs/2212.06817) (2022), for its data study

**Lecture 11 · [The Web Teaches What, Not How: And Charges for It](lectures/11_The_Web_Teaches_Only_What.pdf)**  
Web pre-training teaches what things are and what words mean, and only robot data teaches how to move. The price is memory and time per decision, and the lecture gives five ways to pay less.<br>     
- *Papers:* 
  - Brohan et al., [RT-2](https://arxiv.org/abs/2307.15818) (2023) · 
  - Hu et al., [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685) (2021)

**Lecture 12 · [Open X-Embodiment & OpenVLA: The Generalist Policy Approach](lectures/12_OpenVLA.pdf)**
Open X-Embodiment pools recordings from 22 robots so that one model improves on each of them. OpenVLA is an open 7-billion-parameter model trained on that pool, and the lecture checks whether it fits on our GPU.<br>
- *Papers:* 
  - Open X-Embodiment Collaboration, [Open X-Embodiment: Robotic Learning Datasets and RT-X Models](https://arxiv.org/abs/2310.08864) (2023) · 
  - Kim et al., [OpenVLA: An Open-Source Vision-Language-Action Model](https://arxiv.org/abs/2406.09246) (2024)

**Lecture 13 · [Faster, Smoother Actions: Classification vs. Regression](lectures/13_Faster%2C%20Smoother%20Actions.pdf)**.   
Actions output as binned tokens are slow and can jitter, because a classifier has no sense of neighboring bins. π₀ replaces the classifier with regression: flow matching over a whole chunk of actions.<br>
- *Papers:* 
  - Black et al., [π₀: A Vision-Language-Action Flow Model for General Robot Control](https://arxiv.org/abs/2410.24164) (2024) · 
  - Lipman et al., [Flow Matching for Generative Modeling](https://arxiv.org/abs/2210.02747) (2023) · 
  - Pertsch et al., [FAST: Efficient Action Tokenization for Vision-Language-Action Models](https://arxiv.org/abs/2501.09747) (2025)·

### Learning with Rewards: Reinforcement Learning

**Lecture 14 · [Why Reward: The Limits of Copying](lectures/14_The%20Reward.pdf)**. 
Copying has a ceiling, which is the person who demonstrated, and it has no data on how to recover from errors. A reward lets the policy improve from its own scored attempts, at a cost in robot time.<br>
- *Papers:* 
  - Ross & Bagnell, [Efficient Reductions for Imitation Learning](https://proceedings.mlr.press/v9/ross10a.html) (2010) · 
  - Ross, Gordon & Bagnell, [A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning](https://arxiv.org/abs/1011.0686) (2011) ·
  - Luo, Xu, Wu & Levine, [Precise and Dexterous Robotic Manipulation via Human-in-the-Loop Reinforcement Learning](https://arxiv.org/abs/2410.21845) (HIL-SERL, 2024) ·

**Lecture 15 · [The Vial-to-Rack Task as an MDP](lectures/15_MDP_vials.pdf)** 
The vial task written as a Markov decision process: state, action chunk, reward and return. Value functions, the Bellman equation and value iteration, and why their assumptions do not hold on a real robot.<br>
- *References:* 
  - Sutton & Barto, [Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html), 2nd ed. (2018), ch. 3 and 4 · 
  - Kalashnikov et al., [QT-Opt: Scalable Deep Reinforcement Learning for Vision-Based Robotic Manipulation](https://arxiv.org/abs/1806.10293) (2018) ·
  - Abbeel, [Foundations of Deep RL, L1](https://www.youtube.com/watch?v=2GwBez0D20A) (video)

**Lecture 16 · [From Rows to a Policy: DQN, Policy Gradient, SAC](lectures/16_Policy%20Gradient%20for%20RL.pdf)**
Three ways to turn recorded robot experience into a better policy: DQN, the policy gradient, and the actor–critic pair DDPG and SAC. Each is compared with supervised learning: what is one example, where does its label come from, and what is the loss.<br>
- *Papers:* 
  - Mnih et al., [Human-level control through deep reinforcement learning](https://www.nature.com/articles/nature14236) (DQN, 2015) · 
  - Williams, [Simple statistical gradient-following algorithms for connectionist reinforcement learning](https://link.springer.com/article/10.1007/BF00992696) (REINFORCE, 1992) · 
  - Haarnoja, Zhou, Abbeel & Levine, [Soft Actor-Critic](https://arxiv.org/abs/1801.01290) (SAC, 2018)

## Lab

### Setup

- **The task.** Vial-to-rack: the robot arm picks up a vial from the table and places it in a rack. Every episode is stored with the same task sentence, "Pick up the vial and place it in the rack."
- **The stations.** The lab has three stations, A, B and C. Each has an [SO-101](https://huggingface.co/docs/lerobot/so101) leader arm, an SO-101 follower arm, two cameras, and a PC with an NVIDIA RTX 5080 GPU (16 GB).
- **The software.** [Hugging Face LeRobot](https://github.com/huggingface/lerobot) records, trains and deploys every policy. NVIDIA Isaac Sim provides a simulated copy of the station.
- **The data.** Five teams move the follower arm through the leader arm and record episodes, both on the real arm and in simulation. Each team's quota is 80 real and 30 simulated episodes. All recordings are merged into three class datasets on Hugging Face: `vials_real_v1`, `vials_sim_v1` and `vials_all_v1`.

The lab guides are in [`learning_policies_lab/`](../learning_policies_lab/):

- [Student Session Guide: Collecting Vial-to-Rack Episodes](../learning_policies_lab/Student%20Session%20Guide%20Collecting%20Vial-to-Rack%20Episodes.md)
- [Vial-to-Rack Data Collection: Station Runbook and Merge Protocol](../learning_policies_lab/Vial-to-Rack%20Data%20Collection%20Station%20Runbook%20and%20Merge%20Protocol.md)
- [Training and Deploying a Policy on the Vial-to-Rack Dataset](../learning_policies_lab/Training%20and%20Deploying%20a%20Policy%20on%20the%20Vial-to-Rack%20Dataset.md)
- [Fit-and-timing report](../learning_policies_lab/fit_and_timing_report.md)

### Part 1: every team trains ACT and Diffusion Policy

All five teams train the two imitation policies of Lectures 5 and 6 from scratch on the class dataset. Each team then deploys both policies on a station's follower arm and measures how often the vial ends up in the rack. These two results are the baseline for everything that follows.

| Policy | How it produces actions | LeRobot code on GitHub | LeRobot docs |
| --- | --- | --- | --- |
| ACT | A transformer predicts a whole chunk of actions in one pass | [`policies/act`](https://github.com/huggingface/lerobot/tree/main/src/lerobot/policies/act) | [ACT](https://huggingface.co/docs/lerobot/act) |
| Diffusion Policy | A network turns noise into a chunk of actions over several denoising steps | [`policies/diffusion`](https://github.com/huggingface/lerobot/tree/main/src/lerobot/policies/diffusion) | |

### Part 2: each team trains one advanced policy

Each team takes one of five larger policies, trains or fine-tunes it on the same class dataset, and compares it with its own ACT and Diffusion Policy results on the same task.

| Team | Policy | What the team does | LeRobot code on GitHub | LeRobot docs |
| --- | --- | --- | --- | --- |
| 1 | DiT (Multitask Diffusion Transformer) | Trains from scratch: CLIP image and text encoders with a diffusion-transformer action head | [`policies/multi_task_dit`](https://github.com/huggingface/lerobot/tree/main/src/lerobot/policies/multi_task_dit) | [Multitask DiT](https://huggingface.co/docs/lerobot/multi_task_dit) |
| 2 | SmolVLA (0.45 B parameters) | Fine-tunes the pretrained base model: the vision-language model stays frozen and the action expert is trained | [`policies/smolvla`](https://github.com/huggingface/lerobot/tree/main/src/lerobot/policies/smolvla) | [SmolVLA](https://huggingface.co/docs/lerobot/smolvla) |
| 3 | π₀ (3.3 B parameters) | Fine-tunes the pretrained base model: the action expert first, then LoRA on the vision-language model if memory allows | [`policies/pi0`](https://github.com/huggingface/lerobot/tree/main/src/lerobot/policies/pi0) | [π₀](https://huggingface.co/docs/lerobot/pi0) |
| 4 | π₀-FAST (3.3 B parameters) | Fine-tunes the pretrained base model, which outputs actions as compressed FAST tokens | [`policies/pi0_fast`](https://github.com/huggingface/lerobot/tree/main/src/lerobot/policies/pi0_fast) | [π₀-FAST](https://huggingface.co/docs/lerobot/pi0fast) |
| 5 | GR00T (3 B parameters) | Fine-tunes NVIDIA's pretrained GR00T N1.5 or N1.7 model | [`policies/groot`](https://github.com/huggingface/lerobot/tree/main/src/lerobot/policies/groot) | [NVIDIA GR00T](https://huggingface.co/docs/lerobot/groot) |

Two of these policies also have a repository from their original authors: [Physical-Intelligence/openpi](https://github.com/Physical-Intelligence/openpi) for π₀ and π₀-FAST, and [NVIDIA/Isaac-GR00T](https://github.com/NVIDIA/Isaac-GR00T) for GR00T.

Every team follows the same four steps:

1. **Fit and timing.** Measure whether the model fits in the 16 GB of the station GPU for training, and how long one decision takes at run time. The result is the team's [fit-and-timing report](../learning_policies_lab/fit_and_timing_report.md).
2. **Train.** Train or fine-tune the policy on the class dataset. The 3 B-parameter models need a reduced recipe, such as training only the action expert or adding LoRA.
3. **Deploy.** Run the trained policy on a station's follower arm.
4. **Compare.** Report the policy's success on the vial-to-rack task next to the team's ACT and Diffusion Policy results.
