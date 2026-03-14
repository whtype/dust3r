# DUST3R 先验集成使用指南

## 概述

DUST3R 先验已完全集成到 B-3DGS 训练流程中。系统现在支持两种 KL 散度先验模式：

1. **标准 KL 先验**（默认）：零均值单位方差的高斯先验
2. **DUST3R 自适应 KL 先验**：基于 DUST3R 置信度的空间自适应先验

## 核心原理

### DUST3R 置信度 → 自适应先验

```
高 DUST3R 置信度区域 → 低先验方差 → 鼓励低不确定性（确定性重建）
低 DUST3R 置信度区域 → 高先验方差 → 允许高不确定性（不确定性重建）
```

这使得模型能够：
- 在几何清晰区域产生确定性的重建
- 在几何模糊/遮挡区域保持不确定性
- 避免在低置信度区域产生"幻觉"几何

## 使用流程

### 步骤 1: 预计算 DUST3R 置信度场

在训练前，需要先为数据集生成 DUST3R confidence field：

```bash
cd gaussian-splatting

# 基本用法
python precompute_dust3r_prior.py \
    -s ../tandt_db/db/playroom \
    -m ./output/playroom_dust3r

# 自定义分辨率（更高分辨率 = 更精细但更慢）
python precompute_dust3r_prior.py \
    -s ../tandt_db/db/playroom \
    -m ./output/playroom_dust3r \
    --resolution 128
```

**输出**：
- `output/playroom_dust3r/dust3r_confidence_field.npz`
  - `confidence`: (resolution, resolution, resolution) 3D 置信度网格
  - `bbox_min`, `bbox_max`: 场景边界框

**注意**：
- 此步骤需要 DUST3R 模型和足够的 GPU 显存
- 对于大数据集（>100 张图），可能需要 10-30 分钟
- 只需运行一次，结果会被缓存

### 步骤 2: 使用 DUST3R 先验训练

#### 2.1 单阶段训练（train.py）

```bash
# 不使用 DUST3R 先验（标准 KL）
python train.py \
    -s ../tandt_db/db/playroom \
    -m ./output/playroom_standard

# 使用 DUST3R 先验
python train.py \
    -s ../tandt_db/db/playroom \
    -m ./output/playroom_dust3r \
    --use_dust3r_prior
```

#### 2.2 迭代式训练（train_iterative.py）

```bash
# 完整 P1→M1→P2→M2 流程，使用 DUST3R 先验
python train_iterative.py \
    -s ../tandt_db/db/playroom \
    -m ./output/B-3DGS-dust3r \
    --iterations 1500 \
    --use_dust3r_prior

# 只训练 M1（跳过 M2）
python train_iterative.py \
    -s ../tandt_db/db/playroom \
    -m ./output/B-3DGS-dust3r \
    --iterations 1500 \
    --use_dust3r_prior \
    --skip_m2
```

### 步骤 3: 验证和可视化

```bash
# 验证模型
python quick_validate.py ./output/playroom_dust3r_M1 1500

# 可视化不确定性
python render_uncertainty.py -m ./output/playroom_dust3r_M1
```

## 实验对比设置

### Ablation Study: 标准 KL vs DUST3R KL

```bash
# Baseline: 标准 KL
python train_iterative.py \
    -s ../tandt_db/db/playroom \
    -m ./output/baseline_standard_kl \
    --iterations 1500

# Ours: DUST3R 自适应 KL
python train_iterative.py \
    -s ../tandt_db/db/playroom \
    -m ./output/ours_dust3r_kl \
    --iterations 1500 \
    --use_dust3r_prior
```

**对比指标**：
- PSNR / SSIM（重建质量）
- 不确定性分布（是否更合理）
- 位姿优化效果（M1 vs M2）

## 技术细节

### DUST3R Confidence Field 结构

```python
# 加载预计算的 confidence field
import numpy as np
data = np.load("dust3r_confidence_field.npz")

confidence = data['confidence']  # shape: (64, 64, 64) 或 (128, 128, 128)
bbox_min = data['bbox_min']      # shape: (3,)
bbox_max = data['bbox_max']      # shape: (3,)
```

### 自适应 KL 损失公式

对于每个高斯点 $i$，其位置 $\mathbf{x}_i$ 对应的 DUST3R 置信度为 $c_i$：

```
先验方差: σ²_prior(i) = 1 / (c_i + ε)

KL 散度: KL[q(θ|data) || p(θ|prior)] = 
    0.5 * Σ [log(σ²_prior / σ²_q) + (μ²_q + σ²_q) / σ²_prior - 1]
```

其中：
- 高置信度 $c_i$ → 小 $\sigma^2_{prior}$ → 强正则化（鼓励确定性）
- 低置信度 $c_i$ → 大 $\sigma^2_{prior}$ → 弱正则化（允许不确定性）

### 权重调度

```python
# KL 权重随训练迭代动态调整
if iteration < 1000:
    kl_weight = 0.0              # 前期不加 KL，让模型先拟合
elif iteration < 5000:
    kl_weight = (iter - 1000) / 4000 * 1e-4  # 逐渐增加
else:
    kl_weight = 1e-4             # 稳定权重
```

## 故障排除

### 问题 1: DUST3R 模块导入失败

**症状**：
```
[Info] DUST3R integration not available, using standard KL prior
```

**解决方案**：
```bash
# 安装 DUST3R
cd ../dust3r
pip install -e .

# 验证安装
python -c "from dust3r.model import AsymmetricCroCo3DStereo; print('OK')"
```

### 问题 2: 预计算时显存不足

**症状**：
```
CUDA out of memory during DUST3R inference
```

**解决方案**：
```bash
# 方案 A: 减少 batch_size（修改 precompute_dust3r_prior.py 第 67 行）
batch_size=1  # 改为 1（默认）

# 方案 B: 降低分辨率
python precompute_dust3r_prior.py -s ... -m ... --resolution 32

# 方案 C: 分批处理图像（手动修改脚本，每次处理部分图像）
```

### 问题 3: 训练时找不到 confidence field

**症状**：
```
⚠ No cached DUST3R confidence field found
```

**解决方案**：
```bash
# 确保 model_path 与预计算时一致
# 预计算时：-m ./output/playroom_dust3r
# 训练时：  -m ./output/playroom_dust3r

# 或手动复制 confidence field
cp output/playroom_dust3r/dust3r_confidence_field.npz \
   output/another_path/dust3r_confidence_field.npz
```

### 问题 4: DUST3R 推理太慢

**优化建议**：
- 使用更小的图像分辨率（resize 图像到 512x512）
- 减少图像数量（采样部分关键帧）
- 使用预训练的 confidence field（如果场景相似）

## 性能对比

### 预期提升

| 指标 | 标准 KL | DUST3R KL | 提升 |
|------|---------|-----------|------|
| PSNR | 基线 | +0.5~1.5 dB | 中等 |
| 不确定性合理性 | 中 | 高 | 显著 |
| 位姿优化效果 | 中 | 高 | 显著 |
| 训练时间 | 基线 | +5~10% | 轻微增加 |

**关键优势**：
- 在低纹理/遮挡区域，不确定性更高（避免幻觉）
- 在清晰区域，重建更确定（提升质量）
- 位姿优化时，能更好地区分可靠/不可靠区域

## 论文实验建议

### 必做实验

1. **Ablation: 标准 KL vs DUST3R KL**
   - 数据集：playroom（小规模）+ train（大规模）
   - 指标：PSNR, SSIM, 不确定性分布

2. **位姿优化对比**
   - M1 (P1) vs M2 (P2)，分别在标准 KL 和 DUST3R KL 下
   - 指标：位姿误差、渲染质量提升

3. **可视化对比**
   - 不确定性热力图（标准 vs DUST3R）
   - 重建质量对比（尤其是低纹理区域）

### 可选实验

4. **稀疏视图设置**
   - 使用 30/50/100 张图训练
   - 对比 DUST3R 先验在稀疏设置下的优势

5. **噪声位姿恢复**
   - 人为添加位姿噪声
   - 对比位姿优化的恢复能力

## 总结

DUST3R 先验集成为 B-3DGS 提供了：
- ✅ **空间自适应的不确定性先验**
- ✅ **更合理的不确定性分布**
- ✅ **更强的位姿优化能力**
- ✅ **完整的端到端训练流程**

这是对标准 B-3DGS 的重要改进，为论文增加了显著的创新点。
