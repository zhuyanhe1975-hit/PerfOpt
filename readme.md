source $(conda info --base)/etc/profile.d/conda.sh
conda activate mjwarp_env

# Optuna（可选）
# 安装：
#   pip install optuna
#
# 推荐：把常用输入条件写进 JSON 统一管理
#   python scripts/run_v0.py --config configs/run_v0_defaults.json --optimize
#
# 使用 Optuna 进行优化（替代默认 random 搜索）：
#   python scripts/run_v0.py --mjcf models/er15-1400.mjcf.xml --preset truemove --use-baseline \
#     --optimize --engine optuna --target-e-max 0.1 --print-interval 1 --max-trials 8000

# 最小运行
python scripts/run_v0.py --mjcf models/er15-1400.mjcf.xml

# 用预设模式（Quick/True/Stable）+ 基线归一化（先跑一遍 baseline 再归一化 loss）
python scripts/run_v0.py --mjcf models/er15-1400.mjcf.xml --preset truemove --use-baseline

# 改仿真步数/步长
python scripts/run_v0.py --mjcf models/er15-1400.mjcf.xml --steps 800 --dt 0.001

# 改轨迹激励（dq 相对初始 q0），并设置参考限速
python scripts/run_v0.py --mjcf models/er15-1400.mjcf.xml \
  --dq 0.5,-0.3,0.4,-0.6,0.4,-0.2 --vel-limits 0.8,0.8,0.8,1.2,1.2,1.2

# 改控制器参数/力矩限制
python scripts/run_v0.py --mjcf models/er15-1400.mjcf.xml \
  --kp 200,200,150,120,80,60 --kd 10,10,8,6,4,3 --torque-limit 150,150,120,80,50,30

# 可选：禁用逆动力学前馈
python scripts/run_v0.py --mjcf models/er15-1400.mjcf.xml --no-ff

# 可选：把结果写 JSON（默认只打印摘要）
python scripts/run_v0.py --mjcf models/er15-1400.mjcf.xml --out artifacts/run_v0.json
