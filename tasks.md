# Tasks: PerfOpt 开发任务清单（最小可运行主线）

说明：本清单以“能稳定跑通并产生可信对比结果”为优先级，严格最小化。每个任务都对应到具体模块/文件。

## Phase 0: 工程卫生（已完成）
- [x] P0.1 清理临时脚本与临时产物（仅保留 `scripts/validate_mjcf.py`）
- [x] P0.2 清理 `artifacts/` 输出与缓存文件（`__pycache__`/`*.pyc`）
- [x] P0.3 修复清理后的导入与包结构（`perfopt/trajectory/__init__.py` 等）

## Phase 1: 最小评估闭环（CPU + MuJoCo）
- [ ] P1.1 MJCF 校验与可复现加载（`perfopt/mjcf/validator.py`，`models/er15-1400.mjcf.xml`）
- [ ] P1.2 CPU 后端单次 rollout（`perfopt/backend/cpu_backend.py`）
- [ ] P1.3 轨迹：关节空间线性 + 限速（`perfopt/trajectory/limited_linear.py`）
- [ ] P1.4 参考 TCP：MuJoCo FK 生成 tcp_ref（`perfopt/kinematics/mujoco_fk.py`）
- [ ] P1.5 控制器：固定 PID + 力矩限幅（`perfopt/controller/base.py`）
- [ ] P1.6 可选前馈：MuJoCo 逆动力学（`perfopt/controller/mujoco_ff.py`）
- [ ] P1.7 指标计算（节拍/误差/振动/能耗/力矩统计）（`perfopt/metrics/*`，`perfopt/eval/single_runner.py`）
- [ ] P1.8 统一 loss + 基线归一化（`perfopt/optimization/loss.py`，`perfopt/eval/runner.py`）

## Phase 2: 多性能模式对比（Quick/True/Stable）
- [ ] P2.1 权重模板（Quick/True/Stable）（`perfopt/configs/scenarios.py`）
- [ ] P2.2 模式对比输出（JSON 为主；必要时再画图）（建议新增：`scripts/run_demo.py`）
- [ ] P2.3 合理默认工况（载荷/力矩上限/速度范围/接触开关），并写入文档（`requirements.md` + `design.md`）

## Phase 3: 可信度提升（不扩规模，先把“对”做实）
- [ ] P3.1 接触策略收敛：从“全禁用”恢复到“可控自碰/相邻排除”（`models/er15-1400.mjcf.xml`）
- [ ] P3.2 误差定义自检：TCP 是否随 `q` 刷新、ref 与实际是否对齐（`perfopt/backend/cpu_backend.py`，`perfopt/kinematics/mujoco_fk.py`，`perfopt/metrics/error.py`）
- [ ] P3.3 指标量纲与尺度校准：保持可解释、可比较（`perfopt/optimization/loss.py`）

## Phase 4: 以后再做（明确非 v0）
- [ ] P4.1 多进程批量评估（CPU）
- [ ] P4.2 GPU 后端与一致性（MJX/JAX 或 mujoco_warp）
- [ ] P4.3 在线辨识、复杂三环、完整轨迹 time-scaling/jerk 规划器
