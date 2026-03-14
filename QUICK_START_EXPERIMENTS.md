# 快速开始实验指南

## 🎯 目标

完成论文所需的核心对比实验，验证 B-3DGS + DUST3R 先验的有效性。

---

## 📋 实验清单

### 必做实验（答辩必须）

- [ ] **实验 1**: B-3DGS vs 标准 3DGS（或 baseline）
- [ ] **实验 2**: M1 vs M2（位姿优化效果）
- [ ] **实验 3**: 标准 KL vs DUST3R KL（消融实验）

### 加分实验（时间允许）

- [ ] **实验 4**: 稀疏视图设置（30/50/100 张图）
- [ ] **实验 5**: 噪声位姿恢复

---

## 🚀 实验 1: B-3DGS vs Baseline

### 目标
证明贝叶斯化 3DGS 的有效性（不确定性量化 + 重建质量）

### 步骤

#### 1.1 训练 Baseline（标准 KL，不带位姿优化）

```bash
cd gaussian-splatting

# 只训练 M1，不做位姿优化
python train_iterative.py \
    -s ../tandt_db/db/playroom \
    -m ./output/exp1_baseline \
    --iterations 1500 \
    --skip_m2 \
    --disable_viewer
```

**预期输出**:
- `output/exp1_baseline_M1/point_cloud/iteration_1500/point_cloud.ply`
- `output/exp1_baseline_M1/uncertainty_field.npz`

#### 1.2 训练 Ours（标准 KL + 位姿优化）

```bash
# 完整的 P1→M1→P2→M2 流程
python train_iterative.py \
    -s ../tandt_db/db/playroom \
    -m ./output/exp1_ours \
    --iterations 1500 \
    --disable_viewer
```

**预期输出**:
- `output/exp1_ours_M1/` - 初始模型
- `output/exp1_ours_M2/` - 优化后模型

#### 1.3 评估和对比

```bash
# 验证 Baseline
python quick_validate.py ./output/exp1_baseline_M1 1500

# 验证 Ours M1
python quick_validate.py ./output/exp1_ours_M1 1500

# 验证 Ours M2
python quick_validate.py ./output/exp1_ours_M2 1500

# 可视化不确定性
python render_uncertainty.py -m ./output/exp1_baseline_M1
python render_uncertainty.py -m ./output/exp1_ours_M1
python render_uncertainty.py -m ./output/exp1_ours_M2
```

#### 1.4 记录结果

创建 `experiments/exp1_results.txt`:
```
Experiment 1: B-3DGS vs Baseline
================================

Baseline (M1 only):
- PSNR: [从训练日志中提取]
- SSIM: [从训练日志中提取]
- 训练时间: [记录]
- 不确定性范围: [从 quick_validate 输出]

Ours (M1):
- PSNR: [记录]
- SSIM: [记录]
- 训练时间: [记录]
- 不确定性范围: [记录]

Ours (M2):
- PSNR: [记录]
- SSIM: [记录]
- 训练时间: [记录]
- 不确定性范围: [记录]

结论:
- M1 vs Baseline: PSNR 提升 X dB
- M2 vs M1: PSNR 提升 Y dB
- 位姿优化有效性: [分析]
```

---

## 🔬 实验 2: 标准 KL vs DUST3R KL

### 目标
证明 DUST3R 自适应先验的贡献（消融实验）

### 步骤

#### 2.1 预计算 DUST3R Confidence Field

```bash
# 为 playroom 预计算 DUST3R 置信度场
python precompute_dust3r_prior.py \
    -s ../tandt_db/db/playroom \
    -m ./output/exp2_dust3r \
    --resolution 64
```

**预期输出**:
- `output/exp2_dust3r/dust3r_confidence_field.npz`

**注意**: 
- 这一步需要 DUST3R 模型和较大显存
- 如果失败，可以降低 `--resolution` 到 32
- 只需运行一次，结果会被缓存

#### 2.2 训练 Standard KL

```bash
# 使用标准 KL 先验
python train_iterative.py \
    -s ../tandt_db/db/playroom \
    -m ./output/exp2_standard_kl \
    --iterations 1500 \
    --skip_m2 \
    --disable_viewer
```

#### 2.3 训练 DUST3R KL

```bash
# 使用 DUST3R 自适应 KL 先验
python train_iterative.py \
    -s ../tandt_db/db/playroom \
    -m ./output/exp2_dust3r \
    --iterations 1500 \
    --skip_m2 \
    --use_dust3r_prior \
    --disable_viewer
```

#### 2.4 对比分析

```bash
# 验证两个模型
python quick_validate.py ./output/exp2_standard_kl_M1 1500
python quick_validate.py ./output/exp2_dust3r_M1 1500

# 可视化不确定性对比
python render_uncertainty.py -m ./output/exp2_standard_kl_M1
python render_uncertainty.py -m ./output/exp2_dust3r_M1
```

#### 2.5 记录结果

创建 `experiments/exp2_results.txt`:
```
Experiment 2: Standard KL vs DUST3R KL
========================================

Standard KL:
- PSNR: [记录]
- SSIM: [记录]
- 不确定性分布: [记录均值、方差、范围]

DUST3R KL:
- PSNR: [记录]
- SSIM: [记录]
- 不确定性分布: [记录均值、方差、范围]

对比:
- PSNR 差异: [分析]
- 不确定性合理性: [对比热力图，分析是否更合理]
- DUST3R 先验的贡献: [结论]
```

---

## 📊 实验 3: 完整对比（M1 vs M2，带 DUST3R）

### 目标
展示完整系统的效果（B-3DGS + 位姿优化 + DUST3R 先验）

### 步骤

#### 3.1 训练完整系统

```bash
# 完整流程：P1→M1→P2→M2，使用 DUST3R 先验
python train_iterative.py \
    -s ../tandt_db/db/playroom \
    -m ./output/exp3_full_system \
    --iterations 1500 \
    --use_dust3r_prior \
    --disable_viewer
```

**预期输出**:
- `output/exp3_full_system_M1/` - 初始模型（P1 + DUST3R KL）
- `output/exp3_full_system_M2/` - 优化后模型（P2 + DUST3R KL）
- `output/exp3_full_system_M1/refined_poses.json` - 优化后的位姿

#### 3.2 评估

```bash
python quick_validate.py ./output/exp3_full_system_M1 1500
python quick_validate.py ./output/exp3_full_system_M2 1500

python render_uncertainty.py -m ./output/exp3_full_system_M1
python render_uncertainty.py -m ./output/exp3_full_system_M2
```

#### 3.3 记录结果

创建 `experiments/exp3_results.txt`:
```
Experiment 3: Full System (B-3DGS + Pose Refine + DUST3R)
===========================================================

M1 (P1 + DUST3R KL):
- PSNR: [记录]
- SSIM: [记录]
- 不确定性: [记录]

M2 (P2 + DUST3R KL):
- PSNR: [记录]
- SSIM: [记录]
- 不确定性: [记录]

位姿优化效果:
- PSNR 提升: [M2 - M1]
- 位姿变化: [分析 refined_poses.json]
- 不确定性变化: [对比]

结论:
- 完整系统的有效性: [总结]
```

---

## 🎨 可视化对比

### 生成对比图

```bash
# 为每个实验生成不确定性热力图
python render_uncertainty.py -m ./output/exp1_baseline_M1
python render_uncertainty.py -m ./output/exp1_ours_M2
python render_uncertainty.py -m ./output/exp2_standard_kl_M1
python render_uncertainty.py -m ./output/exp2_dust3r_M1
python render_uncertainty.py -m ./output/exp3_full_system_M1
python render_uncertainty.py -m ./output/exp3_full_system_M2
```

### 整理可视化结果

创建 `experiments/visualizations/` 文件夹，收集：
- 不确定性热力图
- 渲染结果对比
- PSNR/SSIM 曲线图（如果有 tensorboard）

---

## 📝 实验报告模板

### `experiments/EXPERIMENT_REPORT.md`

```markdown
# B-3DGS-Refine 实验报告

## 实验环境
- 数据集: playroom (225 images)
- 硬件: [GPU 型号, 显存]
- 训练迭代: 1500
- 分辨率: 4

## 实验 1: B-3DGS vs Baseline

### 设置
- Baseline: B-3DGS M1 only (no pose refinement)
- Ours: B-3DGS M1 + Pose Refinement → M2

### 结果

| 模型 | PSNR (dB) | SSIM | 训练时间 | 不确定性范围 |
|------|-----------|------|----------|-------------|
| Baseline | XX.XX | 0.XXX | XXs | [min, max] |
| Ours M1 | XX.XX | 0.XXX | XXs | [min, max] |
| Ours M2 | XX.XX | 0.XXX | XXs | [min, max] |

### 分析
- M2 相比 M1 提升了 X.XX dB
- 位姿优化有效改善了重建质量
- 不确定性分布更加合理

## 实验 2: Standard KL vs DUST3R KL

### 设置
- Standard KL: 零均值单位方差先验
- DUST3R KL: 基于 DUST3R 置信度的自适应先验

### 结果

| 模型 | PSNR (dB) | SSIM | 不确定性均值 | 不确定性方差 |
|------|-----------|------|-------------|-------------|
| Standard KL | XX.XX | 0.XXX | X.XXX | X.XXX |
| DUST3R KL | XX.XX | 0.XXX | X.XXX | X.XXX |

### 分析
- DUST3R KL 在 PSNR 上提升了 X.XX dB
- 不确定性分布更加空间自适应
- 在低纹理区域保持了合理的不确定性

## 实验 3: 完整系统

### 结果

| 阶段 | PSNR (dB) | SSIM | 说明 |
|------|-----------|------|------|
| M1 (P1 + DUST3R) | XX.XX | 0.XXX | 初始位姿 + DUST3R 先验 |
| M2 (P2 + DUST3R) | XX.XX | 0.XXX | 优化位姿 + DUST3R 先验 |

### 总结
- 完整系统达到了最佳性能
- 三个模块（B-3DGS + 位姿优化 + DUST3R）协同工作
- 证明了方法的有效性

## 可视化

### 不确定性热力图对比
[插入图片]

### 重建质量对比
[插入图片]

## 结论

1. B-3DGS 能够有效量化重建不确定性
2. 位姿优化显著提升重建质量（+X.XX dB）
3. DUST3R 自适应先验进一步改善不确定性分布
4. 完整系统达到最佳性能

## 下一步

- [ ] 在更大数据集上验证（tandt/train）
- [ ] 稀疏视图实验
- [ ] 噪声位姿恢复实验
```

---

## ⏱️ 时间估算

### 实验 1 (B-3DGS vs Baseline)
- 训练 Baseline: ~1 小时
- 训练 Ours (M1+M2): ~1.5 小时
- 评估和可视化: ~30 分钟
- **总计**: ~3 小时

### 实验 2 (Standard KL vs DUST3R KL)
- 预计算 DUST3R: ~30 分钟 - 1 小时
- 训练 Standard KL: ~1 小时
- 训练 DUST3R KL: ~1 小时
- 评估和对比: ~30 分钟
- **总计**: ~3-4 小时

### 实验 3 (完整系统)
- 训练: ~1.5 小时
- 评估: ~30 分钟
- **总计**: ~2 小时

### 总时间
- **核心实验**: 8-9 小时
- **整理和分析**: 2-3 小时
- **总计**: 10-12 小时（1-2 天）

---

## 🐛 常见问题

### Q1: 训练时显存不足

**解决方案**:
```bash
# 降低分辨率
--resolution 8  # 或更高

# 减少迭代次数
--iterations 1000
```

### Q2: DUST3R 预计算失败

**解决方案**:
```bash
# 降低分辨率
--resolution 32

# 或跳过 DUST3R 实验，专注于实验 1
```

### Q3: 训练太慢

**解决方案**:
```bash
# 使用更少的迭代
--iterations 1000

# 或使用更小的数据集
# 从 playroom 中选择部分图像
```

---

## ✅ 检查清单

实验完成后，确保你有：

- [ ] 至少 3 个训练好的模型
- [ ] 每个模型的 PSNR/SSIM 结果
- [ ] 不确定性热力图（至少 3 张）
- [ ] 实验报告（记录所有结果）
- [ ] 可视化对比图

---

## 🎯 下一步

完成这些实验后：

1. **整理结果** → `experiments/EXPERIMENT_REPORT.md`
2. **制作图表** → 用于论文
3. **撰写论文** → 方法 + 实验章节
4. **准备答辩** → PPT + Demo

加油！🚀
