### Hi, I'm Wiem 👋

RL research engineer with 3 years at InstaDeep. I work on multi-agent reinforcement learning (MARL), sequence models for RL, and evaluation that holds up across seeds. JAX (TPU), Flax and PyTorch.

## Research

**[Sable: a Performant, Efficient and Scalable Sequence Model for MARL](https://arxiv.org/abs/2410.01706)** · ICML 2025 · joint first author · [code](https://github.com/instadeepai/Mava/tree/develop/mava/systems/sable)
- A MARL sequence model built on recurrent retention rather than attention. It trains in parallel like a transformer and acts recurrently, with a fixed-size state per step.
- It set the state of the art on 34 of 45 cooperative MARL tasks. Its memory grows linearly past 1,000 agents, where the transformer baseline exhausts an 80 GB GPU, and it reaches up to 6.5x that baseline's throughput.
- 💡 The ablation is the interesting part: *"Sable's performance improvement stems from its ability to use temporal memory, rather than from the retention mechanism itself."*

**[Breaking the Performance Ceiling in Reinforcement Learning requires Inference Strategies](https://arxiv.org/abs/2505.21236)** · NeurIPS 2025 oral · co-author · [code](https://github.com/instadeepai/rl-inference-strategies)
- 💡 Converged policies still leave reward on the table. With 30 seconds of test-time search (64 parallel attempts), performance rose by 45% on average and by up to 126%, over the best policy without search, across 17 tasks.

**[Oryx: a Scalable Sequence Model for Many-Agent Coordination in Offline MARL](https://arxiv.org/abs/2505.22151)** · NeurIPS 2025 · co-author · [code](https://github.com/instadeepai/og-marl/blob/main/docs/research/oryx.md)
- Takes Sable's retention backbone offline, with a sequential, autoregressive form of ICQ.
- 💡 On a memory task (T-Maze), removing memory drops success from 0.99 to 0.58.

**[On Diagnostics for Understanding Agent Training Behaviour in Cooperative MARL](https://arxiv.org/abs/2312.08468)** · AAAI 2024 XAI workshop · first author
- 💡 Reward curves show *that* algorithms differ, not *why*. On Level-Based Foraging, MAA2C beats MAPPO with probability close to 1, and the policy diagnostics suggest MAPPO stays stuck in an early local optimum for over 1M steps. On RWARE, Q-learning's failure is "not purely due to sparsity": the winning policy-gradient agents lean on the no-op action.

## Open source

- **[Level-Based Foraging for Jumanji](https://github.com/instadeepai/jumanji/pull/218):** I built this cooperative multi-agent environment in pure JAX. It uses static shapes and no Python branching, so one step can be jitted and vmapped across thousands of environments.
- **[Mava](https://github.com/instadeepai/Mava)**, the JAX MARL framework behind Sable. I'm a long-term contributor ([commits](https://github.com/instadeepai/Mava/commits?author=WiemKhlifi)), including:
  - the LBF wrapper and logger ([#952](https://github.com/instadeepai/Mava/pull/952))
  - continuous actions across Mava's PPO systems ([#1037](https://github.com/instadeepai/Mava/pull/1037))
  - choosing the action head from the action spec ([#1104](https://github.com/instadeepai/Mava/pull/1104))
  - support for the latest Jumanji ([#1134](https://github.com/instadeepai/Mava/pull/1134))

## Find me

[LinkedIn](https://linkedin.com/in/wiem-khlifi) · [Google Scholar](https://scholar.google.com/citations?user=FD4IWoIAAAAJ&hl=en)
