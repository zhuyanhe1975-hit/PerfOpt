---
title: PerfOpt v0 Development Log
date: 2026-01-30
---

# PerfOpt v0 开发日志（摘记版）

只记录“对后续工业机器人开发有复用价值”的结论与复现实验条件。

## 2026-01-29~30 关键踩坑与修复

### MJCF 碰撞/接触导致的弯路
- 现象：跟踪误差巨大、怎么调 PID 都不稳定，指标异常。
- 结论：优先排查/隔离自碰撞与相邻连接体碰撞；否则控制器会被接触约束“污染”。
- 策略：先在无碰撞/无接触的最小闭环环境跑通，再逐步打开必要碰撞。

### Viewer “闪退”与退出行为
- 原因：窗口生命周期/同步异常与变量名遮蔽（`time` 列表遮蔽 `time` 模块导致 `time.sleep` 失效）。
- 修复：
  - viewer 常驻直到用户关闭；
  - 关闭窗口后程序退出；
  - 避免名称遮蔽。

### computed-torque 诊断对齐
- 重要：用 `mj_inverse(q,qd,qacc)` 与 `tau_applied` 对比时必须在“同一时刻对齐”。
- 做法：写入力矩后先 `mj_forward` 生成当前 `qacc`，再 `mj_inverse` 回算，避免一步错位造成假残差。

## 2026-01-30 理想上限验证（computed-torque + ideal actuator）

### 核心控制律（理想上限）
- `tau = ID(q_meas, qd_meas, qdd_cmd)`
- `qdd_cmd = qdd_ref + Kp*(q_ref-q_meas) + Kd*(qd_ref-qd_meas)`
- 力矩施加通道：强制 `qfrc_applied`（ideal actuator），清零 `ctrl`
- 一致性诊断：`||tau_applied - qfrc_inverse(state)||` -> 0

### 轨迹设计结论：余弦位移优于“正弦相位+无软启动”
- 失败案例：为让 t=0 速度为 0 把 `sine_phase=-pi/2` 且关闭软启动，会导致 `q_ref(0)=q0-B`（位置阶跃），误差爆炸（出现 ~2π 级别关节误差）。
- 推荐：`traj=cosine_pos`（余弦位移）
  - `q_ref(0)=q0` 且 `qd_ref(0)=0`，无需软启动，数值更友好。

### 数值精度决定误差地板（dt + RK4）
固定工况（周期约 4s，RK4，cosine_pos，更激励）下观察到：
- dt=0.0005：TCP e_max ≈ 0.422mm
- dt=0.0002：TCP e_max ≈ 0.168mm
- dt=0.0001：TCP e_max ≈ 0.084mm（<0.1mm 达成）
结论：在理想模式下，误差主要由离散实现/数值积分决定，dt 越小误差越低。

## 2026-01-30 三种前馈/上限对比

对比条件（示例一次跑出的结果；以实际 `artifacts/compare_ff_modes.json` 为准）：
- dt=0.002
- integrator=rk4
- traj=cosine_pos, sine_freq=0.5Hz, sine_cycles=2
- gains：从 `artifacts/opt_result.json` 加载（同一组 PD）

三种模式：
1) `ff_ref`：`tau_ff = ID(q_ref, qd_ref, qdd_ref)`（参考前馈）
2) `ff_meas`：`tau_ff = ID(q_meas, qd_meas, qdd_ref)`（测量状态前馈）
3) `ideal_ct`：理想上限 `tau = ID(q_meas, qd_meas, qdd_cmd)`（computed-torque）

一次结果（示例）：
- ff_ref:  e_max=0.142277m, rmse=0.034562m
- ff_meas: e_max=0.090787m, rmse=0.043122m
- ideal_ct: e_max=0.005359m, rmse=0.002868m

解读：
- `ff_meas` 往往能压峰值（e_max 更小）但可能使 rmse 变大（对 qd 噪声/瞬态敏感）。
- `ideal_ct` 是理论上限参照，用于判断“是否被数值地板/轨迹设计卡住”。

## 2026-01-30 compare-ff 扩展为四模式 + 力矩曲线输出

### compare-ff 四模式
在 `--compare-ff` 中加入第 4 组对照：
- `no_ff`：纯 PD（禁用逆动力学前馈）
- `ff_ref`：`ID(q_ref, qd_ref, qdd_ref) + PD`
- `ff_meas`：`ID(q_meas, qd_meas, qdd_ref) + PD`
- `ideal_ct`：理想 computed-torque 上限（`ID(q_meas, qd_meas, qdd_cmd)`）

输出文件：
- `artifacts/compare_ff_modes.png`：TCP 误差时序
- `artifacts/compare_ff_torque.png`：6 关节力矩时序（四模式叠加）
- `artifacts/compare_ff_modes.json`：指标 + `torque_stats`（每关节 |tau| 均值/最大值）

### 单次运行输出力矩图
新增：`--plot-torque <png_path>`，用于非 compare-ff 的单次运行输出关节力矩时序图。

## 2026-01-30 经验：旧结果复用会误导（load_result 的陷阱）

现象：
- 用 `--load-result artifacts/opt_result.json` 做 compare-ff，在新工况（dt/频率/幅值）下可能出现离谱的 `ff_ref` 退化。

结论：
- `opt_result.json` 里的 PD 必须与当前工况匹配（dt/integrator/traj/freq/amp/vel_limits/torque_limit 等），否则 compare-ff 结论不可信。
- 建议：保存结果时按工况命名（例如 `opt_result_dt0p001_f0p5_amp0p8.json`），只加载匹配条件的结果。

## 2026-01-30 手动 PID 很关键（对抗重力稳定跑）

经验：
- 先手动把 PD 调到“能稳定跑、无饱和、无奇怪震荡”，再做优化，效率和可信度都更高。
- 已支持在 `configs/run_v0_defaults.json` 中写入 `kp/kd/ki` 作为默认初始值（不传 `--kp/--kd/--ki` 时生效）。

案例（同一组手调 PID，dt=0.001, f=0.25Hz, amp=0.5）：
- `no_ff` 仍有 0.1m 量级误差
- `ff_ref/ff_meas` 可达到 ~4e-5 m 量级（几十微米）且力矩波形平滑

## 2026-01-30 理想 computed-torque 的 dt 敏感性 + 能耗指标注意事项

### dt 敏感性验证
同工况（f=0.5Hz, amp=0.8）下观察：dt 变小会显著降低 `ideal_ct` 的误差（离散/数值误差主导）。

### 能耗指标目前是 proxy（dt 依赖）
现状：当前 `energy` 是简化 proxy，随 dt 变化明显，不能用于不同 dt 的横向对比结论。
后续方向（待做）：改成更物理的能耗：有符号机械功（tau·qd）+ 电机热损耗（与 tau^2 相关）。

## 2026-01-30 里程碑（Good Node）

这一节点的目标：在“最小可运行 Demo”前提下，实现可复现的四模式对比、力矩可视化、并行优化。

- `ff_mode` 统一四档：`no/ref/meas/ideal`（兼容旧的 `--no-ff/--ideal`）。
- `--compare-ff` 统一输出：TCP 误差曲线 + 6 关节力矩曲线 + JSON（含 `torque_stats`）。
- `--plot-torque` 支持单次运行直接出关节力矩图。
- `--load-result` 支持：自动采用结果保存的 `ff_mode`，并对 dt/轨迹/限幅等关键参数不一致给出 warning。
- `--jobs-backend process`（默认）启用多进程并行 Optuna（自动使用 sqlite storage），在 trial 很短时也更容易吃满多核。

验证命令（示例）：
```bash
python scripts/run_v0.py --compare-ff --quiet --dt 0.001 --sine-freq 0.25 --sine-amp-scale 0.5
```

## 可复现实验命令（备忘）

理想上限 + 诊断：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --ff-mode ideal --debug-ct --quiet
```

提高精度（dt 扫描）：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --dt 0.0002 --ff-mode ideal --debug-ct --quiet
python scripts/run_v0.py --config configs/run_v0_defaults.json --dt 0.0001 --ff-mode ideal --debug-ct --quiet
```

三模式前馈对比：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --load-result artifacts/opt_result.json --compare-ff --quiet
```

四模式对比（含 no_ff）+ 力矩曲线：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --compare-ff --quiet
```

单次运行输出关节力矩图：
```bash
python scripts/run_v0.py --config configs/run_v0_defaults.json --ff-mode no \
  --plot-torque artifacts/torque_no_ff.png --quiet
```
