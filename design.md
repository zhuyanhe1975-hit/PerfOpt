# Design: PerfOpt（最小可运行实现对应）

## 1. 代码结构（与仓库一致）
- 后端仿真：`perfopt/backend/cpu_backend.py`（MuJoCo CPU）
- 控制器：`perfopt/controller/*`
  - `ControllerBase` = PID 反馈 +（可选）逆动力学前馈
  - `MujocoInverseDynamicsFF` 通过 `mujoco.mj_inverse` 给出 qfrc_inverse
- 轨迹：`perfopt/trajectory/limited_linear.py`（关节空间线性 + 限速）
- 正运动学：`perfopt/kinematics/mujoco_fk.py`（用于生成 TCP_ref）
- 指标：`perfopt/metrics/*`（time/error/vibration/energy/torque）
- 评估流水线：`perfopt/eval/runner.py`（backend -> metrics -> loss）
- 损失函数：`perfopt/optimization/loss.py`（三维权重 + 基线归一化）
- 权重模板：`perfopt/configs/scenarios.py`（Quick/True/Stable）

## 2. v0 控制闭环（统一框架）
每一步仿真：
1) 轨迹给出参考 `q_ref/qd_ref/qdd_ref`（限速保证物理可跟随性）
2) 控制器输出关节力矩：`tau = tau_ff + tau_pid`
3) 施加限幅：按关节 torque_limit 截断
4) MuJoCo `mj_step` 推进并记录 TCP、力矩、速度等序列

注意：v0 只实现“最小闭环”，不引入复杂三环结构；三环/更复杂补偿属于后续增量。

## 3. 统一 loss 的解耦方式（v0）
将“快/准/稳”三类目标各自形成可解释子损失，再按权重合成：
- `L_quick = cycle_time_norm + 0.01 * energy_norm`
- `L_true  = e_max_norm + rmse_norm`
- `L_stable = vib_energy_norm`

其中 `*_norm` 支持基线归一化：`x_norm = x / x_baseline`（若基线存在且 >0）。
这样每一项在 1.0 附近有可比性，避免量纲/尺度不一致导致“某些项无法优化”。

## 4. MJCF 接触策略（风险点）
接触/自碰会显著放大误差并误导优化。
目前仓库为了可复现地跑通主线，对 ER15 模型做了“禁用接触/相邻排除”的配置（见 `models/er15-1400.mjcf.xml`）。
后续回归真实工况时，应逐步恢复合理接触，并保留可切换配置（而不是散落在临时脚本里）。

## 5. 最小化原则
- 只保留一个主线评估闭环与必要指标；不引入 GPU/Optuna/复杂 UI。
- 任何新增功能必须直接服务“多性能优化”主线，并可用最小 demo 复现其价值。
