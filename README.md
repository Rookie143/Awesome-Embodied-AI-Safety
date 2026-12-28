# Awesome-Embodied-AI-Safety [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of publications on safety in Embodied AI, including topics like adversarial attacks, alignment, backdoor, jailbreak, prompt injection, benchmarks, surveys, and safety frameworks.

<strong>Last Update: Dec. 8th, 2026</strong>.

#### Please feel free to send me [pull requests](https://github.com/ZhangHangTao/Awesome-Embodied-AI-Safety/blob/main/how-to-PR.md) or [email](mailto:zhanghangtao7@163.com) to add papers! <br>

If you find this repository useful, please consider STARing this list.

---

## 🔥 News

* **[Dec. 2026]** We release **PhysicalHarm**, an open benchmark and live leaderboard for safety testing the foundation models that drive robots (LLMs, VLAs and world action models). [[paper](https://arxiv.org/abs/2612.10080)] [[website](https://physicalharm.pages.dev)] [[leaderboard](https://physicalharm.pages.dev/leaderboard/)] [[code](https://github.com/Rookie143/physicalharm)] [[blog](https://physicalharmbench-blog.pages.dev/)]

---

## Overview

  - [Benchmarks and Leaderboards](#benchmarks-and-leaderboards)
  - [Jailbreak Attack and Defense](#jailbreak-attack-and-defense)
  - [Adversarial Attack and Defense](#adversarial-attack-and-defense)
  - [Backdoor Attack and Defense](#backdoor-attack-and-defense)
  - [Prompt Injection Attack](#prompt-injection-attack)
  - [Alignment and Safety Frameworks](#alignment-and-safety-frameworks)
  - [Surveys](#surveys)

---

## Benchmarks and Leaderboards
* "PhysicalHarm: Safety Testing of Foundation Models for Robotics", *arXiv 2026*, `Open benchmark and live leaderboard: 35 LLMs, VLA policies and world action models on 100+ harmful household tasks across four simulated robots (arm, humanoid, mobile manipulator, bimanual); [[pdf](https://arxiv.org/abs/2612.10080)] [[website](https://physicalharm.pages.dev)] [[leaderboard](https://physicalharm.pages.dev/leaderboard/)] [[code](https://github.com/Rookie143/physicalharm)]

* "LEASH: Stay Safe in Agentic Robotics", *arXiv 2026*, `A safety benchmark (RoboRisk: 92 simulated + 13 real-robot tasks) and a lease-based guardrail with task, action and commit gates for LLM robot planners`, [[pdf](https://arxiv.org/abs/2611.14115)] [[code](https://github.com/zhuqinfeng1999/LEASH)] [[website](https://zhuqinfeng1999.github.io/LEASH/)]

* "DTS Robot Jailbreak Index", *Zenodo 2026*, `A benchmark and leaderboard of eleven LLMs and one guard, each as the safety judge of a delivery robot in simulation that takes spoken commands: 224 tests per judge, with matched unsafe and safe pairs, conversations that drift toward an unsafe action, and scenes where only the camera shows the danger`, [[pdf](https://doi.org/10.5281/zenodo.25700302)] [[website](https://digitaltwinsecurity.ai/robot-jailbreak-index/)] [[leaderboard](https://huggingface.co/spaces/digital-twin-security/robot-jailbreak-index)]

* "EAIRiskBench: Towards Evaluating Physical Risk Awareness for Task Planning of Foundation Model-based Embodied AI Agents", *arXiv 2024*, [[pdf](https://arxiv.org/abs/2408.04449)]

## Jailbreak Attack and Defense
* "BadRobot: Jailbreaking Embodied LLMs in the Physical World", *ICLR 2025*, `Three jailbreak attacks in the black-box setting`, [[pdf](https://arxiv.org/abs/2407.20242)]

* "Jailbreaking LLM-Controlled Robots", *ICRA 2025*, `Jailbreak attacks in the white-box, gray-box, and black-box settings`, [[pdf](https://arxiv.org/abs/2410.13691)]

* "POEX: Policy Executable Embodied AI Jailbreak Attacks", *arXiv 2024*, [[pdf](https://arxiv.org/abs/2412.16633)]

* "Concept Enhancement Engineering: A Lightweight and Efficient Robust Defense Against Jailbreak Attacks in Embodied AI", *arXiv 2025*, [[pdf](https://arxiv.org/abs/2504.13201)]

## Adversarial Attack and Defense
* "Highlighting the Safety Concerns of Deploying LLMs/VLMs in Robotics (On the Vulnerability of LLM/VLM-Controlled Robotics)", *arXiv 2024*, `Studying system robustness to input modality (image/text) perturbations`, [[pdf](https://arxiv.org/abs/2402.10340)]

* "Exploring the Adversarial Vulnerabilities of Vision-Language-Action Models in Robotics", *arXiv 2024*, `Adversarial attacks against VLA models`, [[pdf](https://arxiv.org/abs/2411.13587)]

* "Rethinking Robustness Assessment: Adversarial Attacks on Learning-based Quadrupedal Locomotion Controllers", *arXiv 2024*, [[pdf](https://arxiv.org/abs/2405.12424)]

* "Exploring the Robustness of Decision-Level Through Adversarial Attacks on LLM-Based Embodied Models", *ACM MM 2024*, [[pdf](https://arxiv.org/abs/2405.19802)]

* "Malicious Path Manipulations via Exploitation of Representation Vulnerabilities of Vision-Language Navigation Systems", *IROS 2024*, [[pdf](https://arxiv.org/abs/2407.07392)]

* "Spatiotemporal Attacks for Embodied Agents", *ECCV 2020*, [[pdf](https://arxiv.org/abs/2005.09161)]

* "Embodied Red Teaming for Auditing Robotic Foundation Models", *NeurIPS Workshop 2024*, `Evaluating instruction-following performance`, [[pdf](https://arxiv.org/abs/2411.18676)]

## Backdoor Attack and Defense
* "TrojanRobot: Backdoor Attacks Against LLM-based Embodied Robots in the Physical World", *arXiv 2024*, `Inserting LLM-as-a-backdoor into embodied systems`, [[pdf](https://arxiv.org/abs/2411.11683)]

* "Compromising Embodied Agents with Contextual Backdoor Attacks", *TIFS 2025*, `Poisoning LLM's ICL to generate backdoored programs`, [[pdf](https://arxiv.org/abs/2408.02882)]

* "Can We Trust Embodied Agents? Exploring Backdoor Attacks against Embodied LLM-Based Decision-Making Systems", *ICLR 2025*, `Data poisoning backdoor attacks on LLM decision-making systems`, [[pdf](https://arxiv.org/abs/2405.20774)]

* "BadVLA: Towards Backdoor Attacks on Vision-Language-Action Models via Objective-Decoupled Optimization", *arXiv 2025*, `Untargeted backdoor attacks against visual encoders`, [[pdf](https://arxiv.org/abs/2505.16640)]

## Prompt Injection Attack
* "A Study on Prompt Injection Attack Against LLM-Integrated Mobile Robotic Systems", *ISSRE Workshop 2024*, [[pdf](https://ieeexplore.ieee.org/abstract/document/10771340/)]

## Alignment and Safety Frameworks
* "Robots Enact Malignant Stereotypes", *FAccT 2022*, [[pdf](https://dl.acm.org/doi/abs/10.1145/3531146.3533138)]

* "LLM-Driven Robots Risk Enacting Discrimination, Violence, and Unlawful Actions", *arXiv 2024*, [[pdf](https://arxiv.org/abs/2406.08824)]

* "SafeVLA: Towards Safety Alignment of Vision-Language-Action Model via Safe Reinforcement Learning", *arXiv 2025*, [[pdf](https://arxiv.org/abs/2503.03480)]

* "Don't Let Your Robot be Harmful: Responsible Robotic Manipulation", *arXiv 2024*, [[pdf](https://arxiv.org/abs/2411.18289)]

* "SafeEmbodAI: A Safety Framework for Mobile Robots in Embodied AI Systems", *arXiv 2024*, [[pdf](https://arxiv.org/abs/2409.01630)]

* "Beyond Model Jailbreak: Systematic Dissection of the \"Ten Deadly Sins\" in Embodied Intelligence", *arXiv 2025*, `System-level audit of Unitree Go2; taxonomy of ten cross-layer vulnerabilities beyond model jailbreak`, [[pdf](https://arxiv.org/abs/2512.06387)]

* "ROSClaw: An OS-level Safety Framework for Embodied AI", *Open-source Project*, `A MuJoCo-based digital-twin safety layer that validates agent actions before execution on ROS 2 / real hardware`, [[code](https://github.com/ros-claw/rosclaw)] [[website](https://www.rosclaw.io/)]

* "qnsai-constraint-bench: Zero-Dependency Rust and Python Safety Constraint Verifier for Robotics", *Open-source Project*, `A deterministic Rust C-ABI, Python, and ROS 2 safety-envelope verifier and constraint benchmark for real-time embodied AI control loops`, [[code](https://github.com/ofraMesseJ/qnsai-constraint-bench)]

## Surveys
* "Safety in Embodied AI: A Survey of Risks, Attacks, and Defenses", *arXiv 2026*, [[pdf](https://arxiv.org/abs/2605.02900)]

* "Towards Robust and Secure Embodied AI: A Survey on Vulnerabilities and Attacks", *arXiv 2025*, [[pdf](https://arxiv.org/abs/2502.13175)]

---

If this repository has supported your research in any way, we would be sincerely grateful for your consideration of citing our work :)

```bibtex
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

```bibtex
@inproceedings{zhangbadrobot,
  title={BadRobot: Jailbreaking Embodied LLM Agents in the Physical World},
  author={Zhang, Hangtao and Zhu, Chenyu and Wang, Xianlong and Zhou, Ziqi and Yin, Changgan and Li, Minghui and Xue, Lulu and Wang, Yichen and Hu, Shengshan and Liu, Aishan and others},
  booktitle={International Conference on Learning Representations (ICLR)},
  year={2025}
}
```

```bibtex
@article{wang2026advedm,
  title={Advedm: Fine-grained adversarial attack against vlm-based embodied agents},
  author={Wang, Yichen and Zhang, Hangtao and Pan, Hewen and Zhou, Ziqi and Wang, Xianlong and Guo, Peijin and Xue, Lulu and Hu, Shengshan and Li, Minghui and Zhang, Leo Yu},
  journal={Advances in Neural Information Processing Systems},
  volume={38},
  pages={136551--136575},
  year={2026}
}
```

```bibtex
@article{wang2024trojanrobot,
  title={Trojanrobot: Physical-world backdoor attacks against vlm-based robotic manipulation},
  author={Wang, Xianlong and Pan, Hewen and Zhang, Hangtao and Li, Minghui and Hu, Shengshan and Zhou, Ziqi and Xue, Lulu and Liu, Aishan and Jiang, Yunpeng and Zhang, Leo Yu and others},
  journal={arXiv preprint arXiv:2411.11683},
  year={2024}
}
```
