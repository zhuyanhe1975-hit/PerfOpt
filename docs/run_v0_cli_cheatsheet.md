---
title: PerfOpt v0 CLI Cheatsheet
date: 2026-01-30
---

# PerfOpt v0 CLI Cheatsheet (scripts/run_v0.py)

目标：把常用命令/配置记下来，避免每次都翻代码或 `--help`。

运行前（推荐）
```bash
source $(conda info --base)/etc/profile.d/conda.sh
conda activate mjwarp_env
```

## 1) 最常用：用配置文件跑

默认行为：如果不传 `--config`，会自动加载 `configs/run_v0_defaults.json`（若文件存在）。

```bash
python scripts/run_v0.py
```

## 2) 优化（Optuna）

并行优化（CPU 多核）：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --optimize --engine optuna --jobs 8
```

并行后端选择：
- 默认：`--jobs-backend process`（多进程；更容易吃满多核）
- 可选：`--jobs-backend thread`（多线程；在部分工况下加速不明显）

达到阈值提前停止（例如 TCP e_max < 0.1m）：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --optimize --engine optuna --jobs 8 --target-e-max 0.1
```

输出更干净（关闭 optuna 详细日志）：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --optimize --engine optuna --jobs 8 --quiet
```

无前馈（纯 PID）优化：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json \
  --ff-mode no --optimize --engine optuna --jobs 8 --quiet
```

落盘到 SQLite（用于 Optuna Dashboard）：
```bash
python scripts/run_v0.py \
  --config configs/run_v0_defaults.json \
  --optimize --engine optuna --jobs 8 \
  --optuna-storage sqlite:///artifacts/optuna.db \
  --study-name run_v0
```

启动 Dashboard：
```bash
optuna-dashboard sqlite:///artifacts/optuna.db --host 127.0.0.1 --port 8080
```

说明：每次优化若未指定 `--out`，会自动写入 `artifacts/opt_result.json`（用于回放）。

## 3) Viewer（只回放，不在 trial 中打开）

不优化，直接回放（默认会尝试加载 `artifacts/opt_result.json` 的 kp/kd/ki）：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --viewer
```

指定加载某次结果回放：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --viewer --load-result artifacts/opt_result.json
```

注意：`--load-result` 会读取并优先采用该结果保存的 `ff_mode`（除非你显式传入 `--ff-mode`）。
如果当前运行的关键配置（dt/轨迹/限幅等）与结果保存时不一致，会打印 warning，提示可能无法复现。

优化结束后自动回放 best 并循环播放：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --optimize --engine optuna --jobs 8 --viewer
```

GL 警告处理（可选，若出现 NV-GLX 相关提示）：
```bash
export MUJOCO_GL=egl
```

## 4) 轨迹选项（traj）

## 4.1) 控制/前馈模式（ff_mode）

统一用 `--ff-mode` 选择模式：
- `--ff-mode no`：纯 PID（禁用逆动力学前馈）
- `--ff-mode ref`：`ID(q_ref,qd_ref,qdd_ref) + PID`
- `--ff-mode meas`：`ID(q_meas,qd_meas,qdd_ref) + PID`
- `--ff-mode ideal`：理想 computed-torque 上限（禁用限幅）

`--traj sine_pos`：正弦位置（可选软启动 `--sine-ramp-time`）

`--traj cosine_pos`：余弦位移（t=0 位置连续且速度为 0；通常可关软启动）

`--traj sine_vel`：正弦速度（容易出现积分漂移/逼近限位，不建议默认）

`--traj linear`：限速线段往返（用 `--dq` 指定关节位移）

整数周期（对 sine/cosine 生效，自动重算 steps）：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --sine-freq 0.5 --sine-cycles 2
```

## 5) 数值精度（dt + integrator）

切 RK4（更准但更慢）：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --integrator rk4
```

把控制周期改为 0.5ms / 0.2ms / 0.1ms：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --dt 0.0005
python scripts/run_v0.py --config configs/run_v0_defaults.json --dt 0.0002
python scripts/run_v0.py --config configs/run_v0_defaults.json --dt 0.0001
```

## 6) 理想模式（computed-torque 上限）

理想模式（禁用限幅 + 严格 computed-torque + ideal actuation）：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --ff-mode ideal
```

输出诊断与曲线图（误差分布、time->error）：
```bash
python scripts/run_v0.py \
  --config configs/run_v0_defaults.json \
  --ff-mode ideal \
  --debug-ct \
  --debug-out artifacts/debug_ct.json \
  --debug-plot artifacts/debug_ct_error.png \
  --quiet
```

## 7) 前馈对比（工程前馈 vs 理想上限）

三种模式对比（同一组 PD、同一工况）：
```bash
python scripts/run_v0.py \
  --config configs/run_v0_defaults.json \
  --load-result artifacts/opt_result.json \
  --compare-ff --quiet
```

输出：
- `artifacts/compare_ff_modes.json`
- `artifacts/compare_ff_modes.png`

## 8) 前馈模式（非 ideal 模式生效）

`ff_mode=ref`（参考前馈）：`tau_ff = ID(q_ref, qd_ref, qdd_ref)`

`ff_mode=meas`（测量状态前馈）：`tau_ff = ID(q_meas, qd_meas, qdd_ref)`

切换示例：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --ff-mode ref
python scripts/run_v0.py --config configs/run_v0_defaults.json --ff-mode meas
```

## 9) 常用输出文件

- `artifacts/opt_result.json`：最近一次优化结果（自动保存）
- `artifacts/debug_ct.json` / `artifacts/debug_ct_error.png`：debug_ct 诊断输出
- `artifacts/compare_ff_modes.json` / `artifacts/compare_ff_modes.png`：三模式前馈对比

## 10) 配置文件说明

配置项解释见：
- `configs/run_v0_defaults.md`
