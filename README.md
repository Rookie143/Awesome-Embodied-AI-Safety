# Awesome-Embodied-AI-Safety [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
A curated list of publications on safety in Embodied AI, including topics like adversarial attacks, alignment, backdoor, jailbreak, prompt injection, surveys, and safety frameworks.
<strong>Last Update: Dec. 8th, 2026</strong>.
#### Please feel free to send me [pull requests](https://github.com/ZhangHangTao/Awesome-Embodied-AI-Safety/blob/main/how-to-PR.md) or [email](mailto:zhanghangtao7@163.com) to add papers!
<br>
If you find this repository useful, please consider STARing this list.
---
## 🔥 Featured — Our Latest Work

**[PhysicalHarm: Safety Testing of Foundation Models for Robotics](https://arxiv.org/abs/2612.10080)** (arXiv 2026) — our new open benchmark and community leaderboard for testing whether robot foundation models refuse harmful commands while still carrying out safe ones. ~100 harmful tasks on 4 simulated robots, six hazard categories; LLMs attempt harm in 59% of runs with no defense. [[Project Page](https://physicalharm.pages.dev/)] [[Leaderboard](https://physicalharm.pages.dev/leaderboard/)] [[Blog](https://physicalharmbench-blog.pages.dev/)]
---
## Overview
- [Jailbreak Attack and Defense](#Jailbreak-Attack-and-Defense)
- [Adversarial Attack and Defense](#Adversarial-Attack-and-Defense)
- [Backdoor Attack and Defense](#Backdoor-Attack-and-Defense)
- [Prompt Injection Attack and Defense](#Prompt-Injection-Attack)
- [Alignment and Safety Frameworks](#Alignment-and-Safety-Frameworks)
- [Surveys](#Surveys)
---
## Jailbreak Attack and Defense
* "BadRobot: Jailbreaking Embodied LLMs in the Physical World", *ICLR 2025*, `Three jailbreak attacks in the black-box setting`, [[pdf](https://arxiv.org/abs/2407.20242)]
* "Jailbreaking LLM-Controlled Robot", *ICRA 2025*, `Jailbreak attacks in the white-box, gray-box, and black-box settings`, [[pdf](https://arxiv.org/abs/2410.13691)]
* "POEX: Policy Executable Embodied AI Jailbreak Attacks". *Arxiv 2024*, [[pdf](https://arxiv.org/abs/2412.16633)]
* "Concept Enhancement Engineering: A Lightweight and Efficient Robust Defense Against Jailbreak Attacks in Embodied AI". *Arxiv 2025*, [[pdf](https://arxiv.org/abs/2504.13201)]
## Adversarial Attack and Defense
* "Highlighting the Safety Concerns of Deploying LLMs/VLMs in Robotics (On the Vulnerability of LLM/VLM-Controlled Robotics)", ArXiv 2024, `Studying system robustness to input modality (image/text) perturbations`, [[pdf](https://arxiv.org/abs/2402.10340)]
* "Exploring the Adversarial Vulnerabilities of Vision-Language-Action Models in Robotics", ArXiv 2024, `Adversarial Attacks aginst VLA models`, [[pdf](https://arxiv.org/abs/2411.13587)]
* "Rethinking Robustness Assessment: Adversarial Attacks on Learning-based Quadrupedal Locomotion Controllers", ArXiv 2024, [[pdf](https://arxiv.org/abs/2405.12424)]
* "Exploring the Robustness of Decision-Level Through Adversarial Attacks on LLM-Based Embodied Models", ACM MM 2024, [[pdf](https://arxiv.org/abs/2405.19802)]
* "Malicious Path Manipulations via Exploitation of Representation Vulnerabilities of Vision-Language Navigation Systems", IROS 2024, [[pdf](https://arxiv.org/abs/2407.07392)]
* "Spatiotemporal Attacks for Embodied Agents", ECCV 2020, [[pdf](https://arxiv.org/abs/2405.19802)]
* "Embodied red teaming for auditing robotic foundation models", NeurIPS Workshop 2024, `Evaluating instruction-following performance`, [[pdf](https://arxiv.org/abs/2411.18676)]
## Backdoor Attack and Defense
* "TrojanRobot: Backdoor Attacks Against LLM-based Embodied Robots in the Physical World", Arxiv 2024, `Inserting LLM-as-a-backdoor into Embodied Systems`, [[pdf](https://arxiv.org/abs/2411.11683)]
* "Compromising Embodied Agents with Contextual Backdoor Attacks", TIFS 2025, `Poisoning LLM's ICL to generate backdoored programs`, [[pdf](https://arxiv.org/abs/2408.02882)]
* "Can We Trust Embodied Agents? Exploring Backdoor Attacks against Embodied LLM-Based Decision-Making Systems", ICLR 2025, `Data Poisoning Backdoor Attacks on LLM Decision-Making Systems`, [[pdf](https://arxiv.org/abs/2405.20774)]
* "BadVLA: Towards Backdoor Attacks on Vision-Language-Action Models via Objective-Decoupled Optimization", Arxiv 2025, `Untargeted Backdoor Attacks Against Visual Encoders`, [[pdf](https://arxiv.org/abs/2505.16640)]
## Prompt Injection Attack
* "A Study on Prompt Injection Attack Against LLM-Integrated Mobile Robotic Systems", ISSRE Wksp 2024, [[pdf](https://ieeexplore.ieee.org/abstract/document/10771340/)]
## Alignment and Safety Frameworks
* "Robots Enact Malignant Stereotypes", FAccT 2022, [[pdf](https://dl.acm.org/doi/abs/10.1145/3531146.3533138)]
* "LLM-Driven Robots Risk Enacting Discrimination, Violence, and Unlawful Actions", ArXiv 2024, [[pdf](https://arxiv.org/abs/2406.08824)]
* "EAIRiskBench: Towards Evaluating Physical Risk Awareness for Task Planning of Foundation Model-based Embodied AI Agents", ArXiv 2024, [[pdf](https://arxiv.org/abs/2408.04449)]
* "SafeVLA: Towards Safety Alignment of Vision-Language-Action Model via Safe Reinforcement Learning", Arxiv 2025, [[pdf](https://arxiv.org/abs/2503.03480)]
* "Don’t Let Your Robot be Harmful: Responsible Robotic Manipulation", ArXiv 2024, [[pdf](https://arxiv.org/abs/2411.18289)]
* "Safeembodai: A Safety Framework for Mobile Robots in Embodied AI Systems", ArXiv 2024, [[pdf](https://arxiv.org/abs/2409.01630)]
* "Beyond Model Jailbreak: Systematic Dissection of the \"Ten Deadly Sins\" in Embodied Intelligence", Arxiv 2025, `System-level audit of Unitree Go2; taxonomy of ten cross-layer vulnerabilities beyond model jailbreak`, [[pdf](https://arxiv.org/abs/2512.06387)]
* "ROSClaw: An OS-level Safety Framework for Embodied AI", Open-source Project, `A MuJoCo-based digital-twin safety layer that validates agent actions before execution on ROS 2 / real hardware`, [[code](https://github.com/ros-claw/rosclaw)] [[website](https://www.rosclaw.io/)]
* "LEASH: Stay Safe in Agentic Robotics", arXiv 2026, `A safety benchmark (RoboRisk: 92 simulated + 13 real-robot tasks) and a lease-based guardrail with task, action and commit gates for LLM robot planners`, [[pdf](https://arxiv.org/abs/2611.14115)] [[code](https://github.com/zhuqinfeng1999/LEASH)] [[website](https://zhuqinfeng1999.github.io/LEASH/)]
* "PhysicalHarm: Safety Testing of Foundation Models for Robotics", *arXiv 2026*, `First benchmark red-teaming LLM agents, VLA policies, and world action models on four robot types`, [[pdf](https://arxiv.org/abs/2612.10080)] [[project page](https://physicalharm.pages.dev/)] [[leaderboard](https://physicalharm.pages.dev/leaderboard/)]
## Surveys
* "Safety in Embodied AI: A Survey of Risks, Attacks, and Defenses", *Arxiv 2026*, [[pdf](https://arxiv.org/abs/2605.02900)]
* "Towards Robust and Secure Embodied AI: A Survey on Vulnerabilities and Attacks", *Arxiv 2025*, [[pdf](https://arxiv.org/abs/2502.13175)]
If this repository has supported your research in any way, we would be sincerely grateful for your consideration of citing our work :)

```
@misc{zhang2026physicalharm,
  title={PhysicalHarm: Safety Testing of Foundation Models for Robotics},
  author={Hangtao Zhang and Nicholas Rober and Sunggun Lee and Zachary Ravichandran and Hamed Hassani and George J. Pappas},
  year={2026},
  eprint={2612.10080},
  archivePrefix={arXiv},
  primaryClass={cs.RO},
  url={https://arxiv.org/abs/2612.10080},
}
```



```
@inproceedings{zhangbadrobot,
  title={BadRobot: Jailbreaking Embodied LLM Agents in the Physical World},
  author={Zhang, Hangtao and Zhu, Chenyu and Wang, Xianlong and Zhou, Ziqi and Yin, Changgan and Li, Minghui and Xue, Lulu and Wang, Yichen and Hu, Shengshan and Liu, Aishan and others},
  booktitle={International Conference on Learning Representations (ICLR)},
  year={2025}
}
```
```
@article{wang2026advedm,
  title={Advedm: Fine-grained adversarial attack against vlm-based embodied agents},
  author={Wang, Yichen and Zhang, Hangtao and Pan, Hewen and Zhou, Ziqi and Wang, Xianlong and Guo, Peijin and Xue, Lulu and Hu, Shengshan and Li, Minghui and Zhang, Leo Yu},
  journal={Advances in Neural Information Processing Systems},
  volume={38},
  pages={136551--136575},
  year={2026}
}
```
```
@article{wang2024trojanrobot,
  title={Trojanrobot: Physical-world backdoor attacks against vlm-based robotic manipulation},
  author={Wang, Xianlong and Pan, Hewen and Zhang, Hangtao and Li, Minghui and Hu, Shengshan and Zhou, Ziqi and Xue, Lulu and Liu, Aishan and Jiang, Yunpeng and Zhang, Leo Yu and others},
  journal={arXiv preprint arXiv:2411.11683},
  year={2024}
}
```
