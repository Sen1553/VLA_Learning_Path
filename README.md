# VLA Learning Path

> 💡 **Vision-Language-Action（VLA）个人学习路线记录：精选重要工作，并用简短总结与 Poster笔记 梳理学习脉络。**



### 🎯 收录原则

VLA 领域工作众多，本仓库不追求完整收录，仅记录具有代表性、里程碑意义，或对技术路线有重要影响的工作。

本仓库不提供逐篇文字笔记。每篇论文仅保留一份由个人阅读笔记提炼而成的**总结 PDF**，用于快速回顾核心方法、模型结构与实验结论。

## 分类方式

表中的类别按照 VLA 领域两条主要技术分支组织：

| 类别 | 生成方式 |
| --- | --- |
| **Autoregressive** | 以自回归 VLA 为主线 |
| **Diffusion/Flow-based** | 通过去噪或流匹配生成动作，可直接建模连续、多峰的动作分布 |


## 学习路线

| # | 分类 | 论文 | 时间 | TL;DR | 阅读总结 |
| :---: | :---: | --- | :---: | --- | :---: |
| 1 | Autoregressive | [OpenVLA: An Open-Source Vision-Language-Action Model](https://arxiv.org/abs/2406.09246) | 2024.06 | 开源的 7B VLA，在 97 万条真实机器人轨迹上训练，将视觉、语言与离散动作 token 统一到自回归生成框架中。 | 待整理 |
| 2 | Autoregressive | [OpenVLA-OFT: Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success](https://arxiv.org/abs/2502.19645) | 2025.02 | 提出 OFT 微调方案，以并行解码、动作分块、连续动作表示和 L1 回归显著提升 OpenVLA 的推理速度与任务成功率。 | 待整理 |
| 3 | -- | [LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning](https://arxiv.org/abs/2306.03310) | 2023.06 | 面向机器人终身学习与知识迁移的基准，提供 4 个任务套件、共 130 个任务及配套的人类遥操作演示数据。 | 待整理 |
| 4 | Diffusion/Flow-based | [$\pi_{0}$: A Vision-Language-Action Flow Model for General Robot Control](https://arxiv.org/abs/2410.24164) | 2024.10 | 在预训练 VLM 上引入 Flow Matching 动作专家，并利用跨机器人平台的大规模数据训练通用机器人策略。 | 待整理 |
| 5 | Diffusion/Flow-based | [$\pi_{0.5}$: a Vision-Language-Action Model with Open-World Generalization](https://arxiv.org/abs/2504.16054) | 2025.04 | 在 $\pi_{0}$ 之上引入异构数据协同训练与高层语义子任务预测，使机器人能在未见过的家庭环境中完成长时程、灵巧操作。 | <a href="./reading_note/pi05/pi05.png"><img src="./reading_note/pi05/pi05.png" alt="π_0.5 总结 PDF 首页" width="160"></a> |
| 6 | Diffusion/Flow-based | [$π^{*}_{0.6}$: a VLA That Learns From Experience](https://arxiv.org/abs/2511.14759) | 2025.11 | 引入价值网络，提出RECAP迭代式离线强化学习框架，利用demonstration、部署后rollout数据、人类干预数据迭代变强 |<a href="./reading_note/pi06/pi06.png"><img src="./reading_note/pi06/pi06.png" alt="π_0.6 总结 PDF 首页" width="160"></a>  |
| 7 | -- | [State of VLA Research at ICLR 2026](https://mbreuss.github.io/blog_post_iclr_26_vla.html) | 2025.10 | 基于ICLR 2025的提交论文，梳理VLA研究现状（定义、研究热点、benchmark等） | <a href="./reading_note\state_of_vla\state_of_vla.png"><img src="./reading_note\state_of_vla\state_of_vla.png" alt="State of VLA Research at ICLR 2026 总结 PDF 首页" width="160"></a>  |
| 8 | Diffusion/Flow-based | [RL Token: Bootstrapping Online RL with Vision-Language-Action Models](https://arxiv.org/abs/2604.23073) | 2026.04 | 引入RL token，利用VLA表征和任务的基础完成能力，结合轻量Actor-Critic进行在线学习，提高任务成功率和执行速度 | <a href="./reading_note/RLT/RLT.png"><img src="./reading_note/RLT/RLT.png" alt="RL Token: Bootstrapping Online RL with Vision-Language-Action Models 总结 PDF 首页" width="160"></a>  |
| 9 | Diffusion/Flow-based | [$π_{0.7}$: a Steerable Generalist Robotic Foundation Model with Emergent Capabilities](https://arxiv.org/abs/2604.15483) | 2026.04 | π0.7 通过向模型提供包含子任务指令、子目标图像及回合元数据的多样化提示，使其能从质量参差的海量数据中学习并获得跨本体与组合泛化的能力 | <a href="./reading_note/pi07/pi07.png"><img src="./reading_note/pi07/pi07.png" alt="π0.7: a Steerable Generalist Robotic Foundation Model with Emergent Capabilities 总结 PDF 首页" width="160"></a>  |
| 10 | Autoregressive | [EVOLVE-VLA: Test-Time Training from Environment Feedback for Vision-Language-Action Models](https://arxiv.org/abs/2512.14666) | 2025.12 | EVOLVE-VLA 是一种基于在线强化学习的测试时训练框架，利用累积进度估计和渐进式horizon扩展来缓解奖励噪声，使 VLA 在部署中持续进化，提升少样本、long horizon与跨任务泛化性能 | <a href="./reading_note/evolve_vla/evolve_vla.png"><img src="./reading_note/evolve_vla/evolve_vla.png" alt="EVOLVE-VLA: Test-Time Training from Environment Feedback for Vision-Language-Action Models 总结 PDF 首页" width="160"> </a>|
| 11 | Diffusion/Flow-based | [VLAs are Confined yet Capable of Generalizing to Novel Instructions](https://arxiv.org/abs/2505.03500) | 2025.05 | 提出 libero‑ood，由 LIBERO 标准任务外推出的 20 个 VLA 本有能力却普遍失败的任务，并通过文本隐变量插值（TLI）使 π0 的成功率从 9% 跃升至 83% | <a href="./reading_note/libero_ood/libero_ood.png"><img src="./reading_note/libero_ood/libero_ood.png" alt="VLAs are Confined yet Capable of Generalizing to Novel Instructions 总结 PDF 首页" width="160"> </a> |
| 12 | Diffusion/Flow-based | [When Vision Overrides Language: Evaluating and Mitigating Counterfactual Failures in VLAs](https://arxiv.org/abs/2602.17659) | 2026.07 | 揭示了视觉-语言-动作模型（VLA）中因视觉捷径导致的"反事实失败"现象，提出 LIBERO-CF 基准进行系统评估，并设计了无需修改模型架构的反事实动作引导（CAG）方法，在仿真和真实世界中一致地增强了语言遵循能力 | <a href="./reading_note/libero_cf/libero_cf_1.png"><img src="./reading_note/libero_cf/libero_cf_1.png" alt="When Vision Overrides Language: Evaluating and Mitigating Counterfactual Failures in VLAs 总结 PDF 首页" width="160"> </a> |
| 13 | Diffusion/Flow-based | [Affordance Field Intervention: Enabling VLAs to Escape Memory Traps in Robotic Manipulation](https://arxiv.org/abs/2512.07472) | 2025.12 | 提出 AFI 框架，通过 3D 空间可供性场（SAF）作为免训练插件，检测并干预 VLA 在分布偏移下陷入的 memory trap（复现记忆轨迹而非适应新场景），以回滚、路点采样和轨迹重排提升操作成功率。 | <a href="./reading_note/memory_trap/memory_trap_1.png"><img src="./reading_note/memory_trap/memory_trap_1.png" alt="Affordance Field Intervention: Enabling VLAs to Escape Memory Traps in Robotic Manipulation 总结 PDF 首页" width="160"> </a> |
| 14 | Autoregressive | [Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware](https://arxiv.org/abs/2304.13705) | 2023.04 | 提出了 ALOHA 低成本的双手遥操作硬件系统，以及 ACT模仿学习算法，使低成本机器人仅用约 10 分钟人类演示就能学会精细双手操作任务，并在多个真实任务上达到 80–90% 的成功率 | <a href="./reading_note/act/act_1.png"><img src="./reading_note/act/act_1.png" alt="Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware 总结 PDF 首页" width="160"> </a>  |
| 15 | Diffusion/Flow-based | [LA4VLA: Learning to Act without Seeing via Language-Action Pretraining](https://arxiv.org/abs/2606.27295) | 2026.06 | LA4VLA 提出一种"无视觉"的语言-动作预训练方法：把专家演示拆成原子动作段并配上低层动作描述，构建 LA-33K 数据集,让策略在去掉视觉输入的情况下学习语言条件化的动作先验，从而减少视觉捷径依赖，并在仿真与真实任务上稳定提升 VLA 策略的成功率与鲁棒性。 | <a href="./reading_note/LA4VLA/LA4VLA_1.png"><img src="./reading_note/LA4VLA/LA4VLA_1.png" alt="LA4VLA: Learning to Act without Seeing via Language-Action Pretraining 总结 PDF 首页" width="160"> </a>  |
| 16 | Diffusion/Flow-based | [Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents](https://arxiv.org/abs/2607.08448) | 2026.07 | 接触丰富的任务由 冻结的VLA执行，解析式原语 如 move to 导航等非接触丰富的任务由Code agent执行 并结合Memory设计 | <a href="./reading_note/harness_vla/harness_vla_1.png"><img src="./reading_note/harness_vla/harness_vla_1.png" alt="Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents 总结 PDF 首页" width="160"> </a>  |
| 17 | Diffusion/Flow-based | [Stable Language Guidance for Vision-Language-Action Models](https://arxiv.org/abs/2601.04052) | 2026.01 | 提出残差语义引导（RSS）框架，通过蒙特卡洛句法积分（MCSI）利用大模型扩展指令表达，并以残差可供性引导（RAS）抑制视觉先验、强化语言信号，提升 VLA 在指令改写、遮蔽及分布外语义迁移下的鲁棒性。 | <a href="./reading_note/RSS/RSS.png"><img src="./reading_note/RSS/RSS.png" alt="Stable Language Guidance for Vision-Language-Action Models 总结 PDF 首页" width="160"> </a>  |
| 18 | Diffusion/Flow-based | [Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://arxiv.org/abs/2303.04137) | 2023.03 | 将视觉运动策略建模为条件去噪扩散过程，以视觉观测为条件迭代生成动作序列，结合滚动时域控制实现闭环执行，有效建模多模态动作分布并提升机器人操作性能。 | <a href="./reading_note/diffusion_policy/diffusion_policy_1.png"><img src="./reading_note/diffusion_policy/diffusion_policy_1.png" alt="Diffusion Policy: Visuomotor Policy Learning via Action Diffusion 总结 PDF 首页" width="160"> </a>  |
| 19 | Diffusion/Flow-based | [Restoring Linguistic Grounding in VLA Models via Train-Free Attention Recalibration](https://arxiv.org/abs/2603.06001) | 2026.03 | 揭示 VLA 在矛盾指令下依赖视觉先验的语言盲视现象，构建基于 LIBERO 的 ICBench 基准，并提出免训练的推理时注意力重校准方法 IGAR，增强语言指令对动作的约束，在保持正常任务性能的同时减少矛盾指令下的错误执行。 | <a href="./reading_note/IGAR/IGAR_1.png"><img src="./reading_note/IGAR/IGAR_1.png" alt="Restoring Linguistic Grounding in VLA Models via Train-Free Attention Recalibration 总结 PDF 首页" width="160"> </a>  |
| 20 | Diffusion/Flow-based | [Flow Matching for Generative Modeling](https://arxiv.org/abs/2210.02747) | 2022.10 | Flow Matching 是一种通过学习时间相关的速度场，将随机噪声沿概率路径逐步变换为目标数据的生成方法；在 VLA 中，它作为动作生成专家，根据视觉、语言和机器人状态条件生成连续的机器人动作序列。 | <a href="./reading_note/flow_matching/flow_matching_1.png"><img src="./reading_note/flow_matching/flow_matching_1.png" alt="Flow Matching for Generative Modeling 总结 PDF 首页" width="160"> </a>  |
| 21 | Diffusion/Flow-based | [VLS: Steering Pretrained Robot Policies via Vision-Language Models](https://arxiv.org/abs/2602.03973) | 2026.02 | 提出免训练的视觉语言引导（VLS）框架，利用 VLM 生成对轨迹可微的奖励函数，在冻结策略参数的情况下引导扩散或 Flow Matching 策略的动作去噪与采样，使机器人在物体、场景和指令变化等分布外条件下适应新的空间与任务约束。 | <a href="./reading_note/VLS/VLS_1.png"><img src="./reading_note/VLS/VLS_1.png" alt="VLS: Steering Pretrained Robot Policies via Vision-Language Models 总结 PDF 首页" width="160"> </a>  |
| 22 | Diffusion/Flow-based | [Guided Action Flow: Value-Guided Sampling for Frozen Vision-Language-Action Policies](https://arxiv.org/abs/2607.02092) | 2026.07 | 提出 GAF，冻结经监督微调的 VLA，利用机器人任务 rollout 训练轻量动作价值 critic，在推理时通过 critic 对动作块的梯度引导 Flow Matching 采样，将任务反馈融入动作生成，提升真实机器人在常规任务及光照变化、物体干扰条件下的操作成功率。 | <a href="./reading_note/gaf/gaf_1.png"><img src="./reading_note/gaf/gaf_1.png" alt="Guided Action Flow: Value-Guided Sampling for Frozen Vision-Language-Action Policies 总结 PDF 首页" width="160"> </a>  |
| 23 | - | [Test-Time Gradient Guidance of Flow Policies in Reinforcement Learning](https://arxiv.org/abs/2606.11087) | 2026.06 | 提出 QGF（Q-Guided Flow），先通过行为克隆训练参考流策略并学习价值函数，在测试时预测动作去噪终点，利用该处的 Q 值梯度修正当前采样方向，无需更新策略参数即可生成更高价值的动作，在高维动作空间的离线强化学习基准上取得有竞争力的表现。 | <a href="./reading_note/qgf/qgf_1.png"><img src="./reading_note/qgf/qgf_1.png" alt="Test-Time Gradient Guidance of Flow Policies in Reinforcement Learning 总结 PDF 首页" width="160"> </a>  |
