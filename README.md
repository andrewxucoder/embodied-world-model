# embodied-world-model

> 三仓 Physical Intelligence 生态中的**共享枢纽**:跨**驾驶**(driving-vla-flow)与**机器人操作**(robot-vla-flow)两域的 **action-conditioned latent world model**——`(z_t, a_t) → z_{t+1}`。对外提供统一的闭环 simulator 接口、imagined rollout,并作为下游 policy 的**评价器 / DPO 偏好信号源**,同时托管三仓共享抽象 `embodied_flow_core`。

**系统级主线**:生成式策略「提议」、**本仓 world model「把关」**——作为跨 driving 与 robot 的统一**评价器 / 偏好信号源**,把「生成 + 外部验证」闭环回流到两域策略优化;这正是三仓共享的主线,em-wm 是其中的验证器枢纽。

## TL;DR — 是什么 / 不是什么

**是**:一套**领域无关的 latent dynamics**(DreamerV3 / TD-MPC2 风格),让 driving 的轨迹 waypoints 和 manipulation 的 joint/EE command **共用同一套 dynamics**;observation encoder 按域可插拔(state / image / multiview)。它既能当闭环 sim 给 policy 做评测,也能当 reward / preference 信号源回流到两域的策略优化。

**不是**:不做 pixel-level video generation(GAIA / Sora / Genie 太贵跑不动);不训练任何 VLM 基座(一律 frozen);不走在线 RL(优先 imagined rollout + DPO 的 offline 路线)。

## 这套系统能做什么(能力 × 可开展的实验 × 验证状态)

每一行 = 一项**已实现的能力** + 它**支持开展的实验** + 当前**想法验证状态**(✅ 已验证 / 🟡 跑通待量化 / 🟢 接口就位待真跑):

| 能力 | 能开展的实验 | 状态 |
|---|---|---|
| 跨域 latent dynamics `(z,a)→z'`(driving / robot 共用) | **一套 dynamics 跨域**复用 | ✅ |
| 可插拔 observation encoder(state / CNN image / 6-cam multiview) | 不同观测模态对比 | ✅ |
| imagined rollout + k-step 预测质量(divergence ratio) | WM 预测质量量化 | ✅ |
| 跨域**归一化** RMSE | 跨尺度域的 dynamics 对比 | ✅ |
| bicycle-model prior + residual(driving) | prior ablation | ✅ |
| WM 作闭环 simulator(`ClosedLoopSimulator` Protocol) | WM 当 sim 给 policy 闭环评测 | ✅ |
| WM score 一致性(vs 真 planner,Spearman) | WM 能否**像 planner 那样排序**策略 | 🟢 gated on 外部 PDM |
| WM 作 DPO 偏好信号源 | 给 driving / robot 产 preference pairs | ✅ |
| 托管 `embodied_flow_core` 共享 core | 三仓共享 Episode / Protocol / dynamics | 🟡 v0 scaffold |

研究入口:训练 / 评测 / 跨域 / DPO 信号走 `scripts/`(9 个 CLI)。

## 这套系统验证了哪些想法

把它当成「假设 → 能不能跑通 / 成不成立」的验证台(数字只作**证据**,且诚实标注 caveat):

- **一套 latent dynamics 能不能跨 toy / robot / driving 三域?** → 能:三域**归一化** RMSE@1 落在同量级(0.003–0.075);用归一化消除尺度差(robot obs_std ~0.4 vs driving ~12)才可比。
- **WM 能不能当 physical agent 的评价器 / 偏好源?** → **偏好源**:已产 162(driving)+ 32(lift)pairs 喂下游 DPO,`pairs.pt` 与下游脚本路径契约校验通过;**评价器**(WM-score 与真 planner 的 Spearman 一致性)**仍 gated on 外部 PDM 分**,不夸大。


## Quick Start

```bash
pip install -e ".[dev]"

# Stage 1: toy 2D latent dynamics
python scripts/train_toy.py --config configs/toy.yaml --max-steps 500
python scripts/eval_rollout.py --checkpoint outputs/toy/model.pt --horizon 10

# Stage 2: RoboMimic proprio world model(lift PH 200 demos)
python scripts/train_robomimic.py --config configs/robomimic_lift.yaml \
    --hdf5-path data/robomimic/lift/ph/low_dim_v15.hdf5 --max-steps 2000
python scripts/eval_rollout_robomimic.py --checkpoint outputs/robomimic_lift_proprio/model.pt \
    --hdf5-path data/robomimic/lift/ph/low_dim_v15.hdf5 --filter-key valid --horizons 1,5,10,20

# Stage 4: WM 作 DPO 偏好源(robomimic 域;driving 域换 --domain driving + --data-path val.pt)
python scripts/generate_dpo_pairs_via_wm.py --domain robomimic \
    --wm-checkpoint outputs/robomimic_lift_proprio/model.pt \
    --robomimic-hdf5 data/robomimic/lift/ph/low_dim_v15.hdf5 \
    --output-dir outputs/dpo_signal/lift_via_wm
# 跨域归一化 RMSE 表:scripts/cross_domain_mse.py(需 toy/robomimic/nuplan 三域 ckpt,见 --help)
```

驾驶域 WM 当闭环 sim、跨仓 PDM Spearman 接口见 `scripts/eval_driving_with_world_model.py` 。

## 三仓 Physical Intelligence 生态

本仓是**枢纽**,另两域平级:

| repo | 角色 | 接入点 |
|---|---|---|
| [driving-vla-flow](https://github.com/andrewxucoder/driving-vla-flow/tree/dev) | 驾驶域 VLA 规划 | import 本仓 `embodied_flow_core`;`NavSimClosedLoopSimulator` 实现本仓 `ClosedLoopSimulator` Protocol;消费 WM 偏好对 |
| [robot-vla-flow](https://github.com/andrewxucoder/robot-vla-flow/tree/dev) | 机器人操作域 VLA | Stage 7 把本仓 WM 包成 `WorldModelSim` 做 verifier / 一致性;消费 WM 偏好对 |
| **embodied-world-model**(本仓) | **共享枢纽** | 跨域 WM + 闭环 sim + 偏好信号源 + 托管共享 core |

```text
 (instruction, history) ─► Policy (driving / robot) ─[action]─► 本仓 WM:z_t ─► z_{t+1} ─► obŝ
                                                                      │
                                          imagined rollout / 闭环 eval / 跨域 dynamics / DPO 信号
```

> **共享 core 现状**:`embodied_flow_core` 目前**仅 re-export** `embodied_wm` 内部模块,未独立 `pip install`**。


## 明确边界(Out of Scope)

- Pixel-level video generation(GAIA / Sora / Genie 类)
- 训练大语言基座(任何 VLM 一律 frozen)
- 在线 RL(PPO / SAC)——优先 imagined rollout + DPO 的 offline 路线
- 真机部署 / 大规模 sim2real
- WM-score 作评价器的**效果性结论**:gated on 外部 PDM / NAVSIM 分,当前只到接口与 gate

## 项目结构

```text
src/embodied_flow_core/   # 三仓共享 core 的 v0 scaffold(re-export Episode / LatentDynamics / ClosedLoopSimulator)
src/embodied_wm/
├── data/         # 统一 Episode · toy / robomimic / nuplan adapter
├── models/       # encoder(state/image/multiview)· dynamics(跨域共用)· driving_dynamics(bicycle+residual)· decoder · world_model 装配
├── training/     # toy / robomimic / nuplan 训练循环 + config
├── evaluation/   # rollout · metrics · rollout_quality · cross_domain · dpo_signal
├── interfaces/   # ClosedLoopSimulator + WorldModelSimulator + NuPlanWorldModelSimulator
└── utils/        # seed

scripts/          # 9 个 CLI:train_{toy,robomimic,nuplan} · eval_rollout{,_robomimic} · eval_driving_with_world_model · cross_domain_mse · generate_dpo_pairs_via_wm · visualize_rollout
configs/          # toy.yaml · robomimic_lift.yaml · nuplan_mini.yaml
tests/            # 163 passed
```

