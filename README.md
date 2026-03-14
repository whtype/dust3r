# B-3DGS-Refine: 基于贝叶斯推断与位姿精炼的迭代式3D重建

**Bayesian 3D Gaussian Splatting with Iterative Pose Refinement**

---

## 📖 项目简介

B-3DGS-Refine 是一个创新的3D重建系统，解决了传统3D Gaussian Splatting的两大核心问题：

1. **缺乏不确定性感知** - 标准3DGS在稀疏视图/弱纹理区域会产生"幻觉"几何体，但无法量化自身的不确定性
2. **依赖静态先验** - 3DGS的质量完全依赖初始位姿，无法自我纠正位姿误差

### 核心创新

- **贝叶斯3DGS (B-3DGS)**: 通过变分推断将3DGS贝叶斯化，实时量化重建不确定性
- **不确定性加权位姿优化**: 使用3D不确定性场引导位姿精炼，自动忽略"幻觉"区域
- **迭代式框架**: P1 → M1 → Uncertainty → P2 → M2，逐步提升重建质量

### 应用场景

- **安全路径规划**: 3D不确定性场作为机器人导航的"风险成本地图"
- **稀疏视图重建**: 在有限观测下提供可信度评估
- **位姿-重建联合优化**: 突破传统单向依赖的瓶颈

---

## 🏗️ 项目结构

```
dust3r_3dgs/
├── gaussian-splatting/           # B-3DGS核心代码
│   ├── scene/
│   │   └── gaussian_model.py    # ✨ 贝叶斯高斯模型
│   ├── train.py                  # ✨ 训练循环+KL损失
│   ├── train_dust3r_b3dgs.py     # 🆕 DUST3R+B-3DGS端到端训练
│   ├── train_iterative.py        # 🚀 迭代训练框架
│   ├── dust3r_integration.py     # 🔗 DUST3R先验集成
│   ├── pose_refinement.py        # 🎯 不确定性加权位姿优化
│   ├── quick_validate.py         # 🔍 快速验证工具
│   ├── render_uncertainty.py     # 📊 不确定性可视化
│   ├── test_integration.py       # 🧪 整合测试脚本
│   ├── run_dust3r_b3dgs.bat      # 🎬 Windows运行脚本
│   ├── run_dust3r_b3dgs.sh       # 🎬 Linux/Mac运行脚本
│   └── run_full_pipeline.bat     # 🎬 原有流程脚本
│
├── dust3r/                        # DUST3R模块
├── tandt_db/                      # 数据集
├── DUST3R_B3DGS_INTEGRATION.md   # 🆕 整合使用指南
├── PROJECT_STATUS.md              # 项目状态
├── NEXT_STEPS.md                  # 开发指南
└── README.md                      # 本文件

✨ = 核心修改文件
🆕 = 新增整合功能
🚀 = 端到端脚本
🔗 = 模块集成
🎯 = 高级功能
🧪 = 测试工具
```

---

## 🚀 快速开始

### 环境配置

```bash
# 1. 激活环境
conda activate dust3r

# 2. 确保已安装3DGS依赖
cd gaussian-splatting
pip install -r requirements.txt
```

### 🆕 DUST3R + B-3DGS 端到端训练（推荐）

**从图片直接训练贝叶斯3DGS模型，无需手动准备数据！**

```bash
cd gaussian-splatting

# Windows
run_dust3r_b3dgs.bat [图片目录] [输出目录] [迭代次数]

# Linux/Mac
chmod +x run_dust3r_b3dgs.sh
./run_dust3r_b3dgs.sh [图片目录] [输出目录] [迭代次数]

# Python直接运行
python train_dust3r_b3dgs.py --image_dir /path/to/images --iterations 7000

# 测试整合是否正确
python test_integration.py
```

**详细文档**: 查看 [DUST3R_B3DGS_INTEGRATION.md](DUST3R_B3DGS_INTEGRATION.md)

### 原有端到端流程（需要预处理数据）

```bash
# Windows
run_full_pipeline.bat [数据集路径] [输出路径] [迭代次数]

# 示例：使用默认参数
run_full_pipeline.bat

# 自定义参数
run_full_pipeline.bat ../tandt_db/db/playroom ./output/my-test 2000
```

### 手动运行各阶段

#### 阶段1-3: P1 → M1 → Uncertainty

```bash
python train_iterative.py \
    -s ../tandt_db/db/playroom \
    -m ./output/B-3DGS-test \
    --iterations 1500 \
    --resolution 4 \
    --disable_viewer \
    --skip_m2
```

**输出**:
- `output/B-3DGS-test_M1/` - 第一个B-3DGS模型
- `output/B-3DGS-test_M1/uncertainty_field.npz` - 不确定性场

#### 验证模型

```bash
python quick_validate.py ./output/B-3DGS-test_M1 1500
```

**检查项**:
- ✅ 贝叶斯参数存在性
- ✅ 重参数化采样正确性
- ✅ 不确定性查询功能

#### 可视化不确定性

```bash
python render_uncertainty.py -m ./output/B-3DGS-test_M1
```

**输出**: `uncertainty_heatmap.png` - 不确定性热力图

#### 阶段4: 训练最终M2（完整流程）

```bash
# 移除 --skip_m2 标志
python train_iterative.py \
    -s ../tandt_db/db/playroom \
    -m ./output/B-3DGS-final \
    --iterations 3000 \
    --resolution 2
```

**输出**:
- `output/B-3DGS-final_M1/` - 初始模型
- `output/B-3DGS-final_M2/` - 精炼后模型

---

## 📊 核心技术细节

### 1. 贝叶斯化3DGS

**修改**: `scene/gaussian_model.py`

将确定性参数替换为概率分布：

```python
# 原始 3DGS
self._opacity = nn.Parameter(torch.tensor(...))

# B-3DGS
self.opacity_mean = nn.Parameter(torch.tensor(...))      # 均值 μ
self.opacity_log_var = nn.Parameter(torch.tensor(...))   # 对数方差 log(σ²)
```

**贝叶斯参数**:
- `opacity` (不透明度)
- `scaling` (缩放尺度)
- `features_dc` (颜色特征)

### 2. 重参数化技巧

**实现**: `get_opacity`, `get_scaling`, `get_features_dc`

```python
@property
def get_opacity(self):
    std = torch.exp(0.5 * torch.clamp(self.opacity_log_var, -10, 2))
    
    if self.training:
        # 训练时采样: z = μ + ε·σ
        epsilon = torch.randn_like(std)
        sampled = self.opacity_mean + epsilon * std
    else:
        # 推理时使用均值
        sampled = self.opacity_mean
    
    return self.opacity_activation(sampled)
```

**关键点**:
- `training=True`: 随机采样，梯度可流动
- `training=False`: 确定性，使用均值

### 3. KL散度损失

**修改**: `train.py`

```python
# 总损失 = 光度损失 + KL散度
L_total = L_photometric + λ_KL · L_KL

# KL散度（标准正态先验）
KL = -0.5 * Σ(1 + log(σ²) - μ² - σ²)
```

**参数**:
- `kl_weight = min(1.0, iter/5000) * 1e-6` (动态调整)

### 4. 不确定性查询

**接口**: `gaussian_model.py`

```python
# 综合不确定性
uncertainty = gaussians.get_uncertainty()  # (N, 1)

# 空间查询
u = gaussians.query_uncertainty_at_point(xyz)  # 单点

# 热力图
heatmap = gaussians.get_uncertainty_heatmap(resolution=128)
```

**组合策略**:
```
U_total = 0.4·U_opacity + 0.4·U_scaling + 0.2·U_color
```

### 5. 不确定性加权位姿优化

**实现**: `pose_refinement.py`

```python
# 权重 = f(不确定性)
certainty = 1.0 - normalized_uncertainty
weight = clamp(certainty, min=0.1, max=1.0)

# 加权光度损失
L_refine = Σ weight · |Render(P, M1) - GT|²
```

**效果**:
- 高确定性区域 (weight=0.7-1.0) → 主导优化
- 低确定性区域 (weight=0.1-0.3) → 自动忽略

---

## 🔬 实验结果

### 测试配置

- **数据集**: `playroom` (225 images)
- **设置**: resolution=4, iterations=1500
- **硬件**: RTX 3060 6GB

### 验证结果

```
✓ 点数增长: 37,005 → 116,299 (densification正常)
✓ 贝叶斯参数: 全部正确初始化
✓ 重参数化: 训练时随机，推理时确定
✓ 不确定性查询: 功能完整
```

### 性能指标

| 阶段 | PSNR | 训练时间 | GPU内存 |
|-----|------|---------|---------|
| M1 (初始位姿) | 14.86 dB | 51s | ~5.5GB |
| M2 (精炼位姿) | TBD | TBD | TBD |

*注: M2结果需要完整位姿优化实现*

---

## 🛠️ 开发状态

### ✅ 已完成 (V0.4)

- [x] **V0.1**: 单参数贝叶斯化 (opacity)
- [x] **V0.2**: 完整贝叶斯化 (opacity + scaling + features_dc)
- [x] **V0.2**: Densification支持
- [x] **V0.3**: DUST3R集成模块
- [x] **V0.4**: Co-Refinement框架
- [x] **V0.4**: 端到端训练脚本
- [x] 不确定性查询API
- [x] 快速验证工具
- [x] 可视化工具

### 🔄 进行中

- [ ] 2D不确定性投影（像素级权重）
- [ ] 相机参数优化（实际梯度更新）
- [ ] DUST3R先验融合（自适应KL损失）

### 📋 待完成

- [ ] M1 vs M2 完整对比实验
- [ ] 大规模数据集测试 (tandt/train, 301图)
- [ ] 路径规划应用demo
- [ ] 论文撰写与图表生成

---

## 📚 使用示例

### 示例1: 基础训练

```bash
# 最简单的用法
python train.py \
    -s path/to/dataset \
    -m ./output/basic-test \
    --iterations 2000
```

### 示例2: 迭代式训练

```python
# 使用Python API
from train_iterative import train_stage1_b3dgs, extract_and_analyze_uncertainty

# 训练M1
m1_path = train_stage1_b3dgs(dataset, opt, pipe, ...)

# 提取不确定性
gaussians = extract_and_analyze_uncertainty(m1_path)

# 查询不确定性
uncertainty = gaussians.get_uncertainty()
```

### 示例3: 自定义权重

```python
# 在 train.py 中修改 KL 权重
kl_weight = min(1.0, iteration / 10000.0) * 5e-7  # 降低正则化

# 在 pose_refinement.py 中修改组合权重
total_uncertainty = (
    0.5 * opacity_uncertainty +   # 提高opacity权重
    0.3 * scaling_uncertainty +
    0.2 * features_uncertainty
)
```

---

## 🐛 故障排除

### 问题1: CUDA Out of Memory

**症状**: 训练时显存不足

**解决方案**:
```bash
# 方案A: 降低分辨率
--resolution 4  # 或更高 (8, 16)

# 方案B: 减少迭代次数
--iterations 1500

# 方案C: 使用更小的数据集
-s ../tandt_db/db/playroom  # 而不是 tandt/train
```

### 问题2: 验证时出现 NaN

**症状**: `quick_validate.py` 输出NaN权重

**原因**: 所有点的不确定性相同导致分位数计算失败

**解决方案**: 正常现象，训练时间较短时参数未充分分化。训练更久或检查 `kl_weight` 是否过小。

### 问题3: DUST3R导入失败

**症状**: `ImportError: No module named 'dust3r'`

**解决方案**:
```bash
# DUST3R无需安装，使用sys.path导入
# 确保 dust3r/ 文件夹与 gaussian-splatting/ 同级
cd ..
ls  # 应该看到 dust3r/ 和 gaussian-splatting/
```

---

## 📖 参考文献

### 相关工作

1. **3D Gaussian Splatting**  
   Kerbl et al., "3D Gaussian Splatting for Real-Time Radiance Field Rendering", SIGGRAPH 2023

2. **DUST3R**  
   Wang et al., "DUST3R: Geometric 3D Vision Made Easy", CVPR 2024

3. **Bayesian Neural Networks**  
   Blundell et al., "Weight Uncertainty in Neural Networks", ICML 2015

### 技术参考

- 变分推断 (Variational Inference)
- 重参数化技巧 (Reparameterization Trick)
- KL散度正则化 (KL Divergence Regularization)
- 不确定性量化 (Uncertainty Quantification)

---

## 📄 许可证

本项目基于原始3D Gaussian Splatting的许可证。

**引用**:
```bibtex
@article{b3dgs2024,
  title={B-3DGS-Refine: Iterative 3D Reconstruction Based on Bayesian Inference and Pose Refinement},
  author={Your Name},
  journal={arXiv preprint arXiv:XXXX.XXXXX},
  year={2024}
}
```

---

## 👥 贡献与联系

**项目维护**: [Your Name]  
**问题反馈**: 请在GitHub Issues中提交  
**技术交流**: [Your Email]

---

## 🎯 路线图

### 近期 (1-2周)
- [ ] 完善2D不确定性投影
- [ ] 实现完整位姿优化循环
- [ ] 小规模对比实验 (M1 vs M2)

### 中期 (1-2月)
- [ ] DUST3R先验完整集成
- [ ] 大规模数据集实验
- [ ] 性能优化与加速
- [ ] 详细论文撰写

### 长期 (3-6月)
- [ ] 路径规划应用demo
- [ ] 更多场景验证
- [ ] 开源发布与社区推广
- [ ] 论文投稿

---

**最后更新**: 2024年11月9日  
**项目状态**: 🟢 核心功能完成，积极开发中

**快速链接**:
- [项目状态](PROJECT_STATUS.md)
- [开发指南](NEXT_STEPS.md)
- [验证工具](gaussian-splatting/quick_validate.py)
- [端到端脚本](gaussian-splatting/train_iterative.py)





