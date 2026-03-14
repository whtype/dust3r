# DUST3R + B-3DGS 整合使用指南

## 📖 简介

本文档说明如何使用整合后的DUST3R + 贝叶斯3DGS端到端训练系统。该系统可以直接从输入图片生成并训练具有不确定性量化能力的3D高斯散射模型。

## 🚀 快速开始

### 环境要求

```bash
# 激活环境
conda activate dust3r

# 确保已安装所有依赖
cd gaussian-splatting
pip install -r requirements.txt
```

### 基础使用

```bash
cd gaussian-splatting

# 最简单的用法
python train_dust3r_b3dgs.py --image_dir /path/to/your/images

# 完整参数示例
python train_dust3r_b3dgs.py \
    --image_dir ../tandt_db/db/playroom/images \
    --output_dir ./output/my_experiment \
    --dust3r_model ../checkpoints/DUSt3R_ViTLarge_BaseDecoder_512_dpt.pth \
    --iterations 7000 \
    --sh_degree 3 \
    --eval_interval 1000
```

## 📋 参数说明

| 参数 | 说明 | 默认值 |
|-----|------|--------|
| `--image_dir` | 输入图片目录（必需） | - |
| `--output_dir` | 输出目录 | `./output/dust3r_b3dgs` |
| `--dust3r_model` | DUST3R模型路径 | `../checkpoints/DUSt3R_ViTLarge_BaseDecoder_512_dpt.pth` |
| `--iterations` | 训练迭代次数 | 7000 |
| `--sh_degree` | 球谐函数最大阶数 | 3 |
| `--eval_interval` | 评估间隔 | 1000 |

## 🔄 工作流程

### 阶段1: DUST3R场景初始化

1. 加载DUST3R模型
2. 加载输入图片
3. 创建图像对并进行推理
4. 全局对齐生成3D场景
5. 提取点云、颜色、相机参数

### 阶段2: 贝叶斯高斯模型初始化

1. 从DUST3R输出生成3DGS参数
   - 位置 (xyz)
   - 缩放 (scales)
   - 旋转 (rotations)
   - 颜色 (rgb)
   - 不透明度 (opacity)

2. 初始化贝叶斯参数
   - 为 opacity、scaling、features_dc 创建均值和对数方差参数
   - 初始化 log_var = -10.0（低不确定性）

3. 创建相机列表
   - 从DUST3R提取相机位姿和内参
   - 转换到3DGS坐标系

### 阶段3: 训练贝叶斯3DGS

1. 训练循环
   - 随机选择视角渲染
   - 计算光度损失（L1 + SSIM）
   - 计算KL散度损失（贝叶斯正则化）
   - 反向传播和优化

2. 自适应密集化
   - 从第500次迭代开始
   - 每100次迭代执行一次
   - 到第6000次迭代停止

3. 定期评估
   - 渲染所有视角
   - 计算PSNR和SSIM
   - 保存渲染结果

## 📊 输出结构

```
output_dir/
├── models/
│   ├── initial_gaussians.ply      # 初始模型
│   └── gaussian_iter_7000.ply     # 最终模型
└── eval_renders/
    ├── iteration_1/
    │   ├── view_000_image1.jpg
    │   ├── gt_view_000_image1.jpg
    │   └── ...
    ├── iteration_1000/
    ├── iteration_2000/
    └── ...
```

## 🎯 核心特性

### 1. 端到端流程

- **输入**: 图片目录
- **输出**: 训练好的贝叶斯3DGS模型
- **无需**: 手动准备点云、相机参数等

### 2. 贝叶斯不确定性量化

- 对 opacity、scaling、features_dc 进行贝叶斯化
- 训练时使用重参数化技巧随机采样
- 推理时使用均值参数（确定性）
- 可查询任意3D点的不确定性

### 3. 自动内存管理

- DUST3R推理完成后自动释放模型
- 训练过程中及时清理中间变量
- 支持6GB显存设备运行

### 4. 完整评估系统

- 定期评估所有视角
- 计算PSNR和SSIM指标
- 保存渲染结果和GT对比

## 💡 使用技巧

### 1. 图片准备

- **数量**: 建议10-50张图片
- **质量**: 清晰、光照均匀
- **覆盖**: 多角度覆盖场景
- **格式**: JPG、PNG均可

### 2. 参数调整

**小场景/快速测试**:
```bash
--iterations 3000 \
--eval_interval 500
```

**大场景/高质量**:
```bash
--iterations 15000 \
--eval_interval 2000 \
--sh_degree 3
```

**低显存设备**:
- 减少图片数量（10-20张）
- 降低图片分辨率
- 减少迭代次数

### 3. 监控训练

训练过程中会显示：
- 当前损失值
- PSNR指标
- 点云数量
- 训练进度

定期评估时会输出：
- 平均PSNR
- 平均SSIM
- 当前点云数量

## 🔧 故障排除

### 问题1: CUDA Out of Memory

**解决方案**:
1. 减少输入图片数量
2. 降低图片分辨率（在DUST3R加载时）
3. 减少迭代次数
4. 增加评估间隔

### 问题2: DUST3R导入失败

**解决方案**:
```bash
# 确保dust3r文件夹在正确位置
cd dust3r_3dgs
ls  # 应该看到 dust3r/ 和 gaussian-splatting/
```

### 问题3: 点云数量异常

**症状**: 点云数量过少或过多

**解决方案**:
- 调整置信度阈值（代码中的 `confidence_threshold`）
- 检查输入图片质量
- 调整密集化参数

### 问题4: 训练不收敛

**症状**: Loss不下降或PSNR很低

**解决方案**:
1. 检查输入图片是否正确
2. 增加训练迭代次数
3. 调整学习率参数
4. 检查KL权重是否过大

## 📈 性能指标

### 测试配置

- **GPU**: RTX 3060 (6GB)
- **图片**: 20张，512×512
- **迭代**: 7000次
- **时间**: 约15-20分钟

### 预期结果

- **初始PSNR**: 15-20 dB
- **最终PSNR**: 25-30 dB
- **点云数量**: 50k-150k
- **内存占用**: 4-6 GB

## 🔬 高级功能

### 1. 不确定性查询

训练完成后，可以查询模型的不确定性：

```python
# 加载训练好的模型
gaussians = GaussianModel(sh_degree=3)
gaussians.load_ply("output/models/gaussian_iter_7000.ply")

# 查询整体不确定性
uncertainty = gaussians.get_uncertainty()  # (N, 1)

# 查询特定点的不确定性
point_xyz = torch.tensor([0.0, 0.0, 0.0], device='cuda')
u = gaussians.query_uncertainty_at_point(point_xyz, k=5)

# 生成不确定性热力图
heatmap = gaussians.get_uncertainty_heatmap(resolution=128)
```

### 2. 自定义训练参数

修改 `TrainingConfig` 类中的参数：

```python
class TrainingConfig:
    # 修改KL权重
    kl_weight_init = 5e-7  # 降低正则化强度
    
    # 修改密集化阈值
    densify_grad_threshold = 0.0003  # 更激进的密集化
    
    # 修改学习率
    position_lr_init = 0.0002  # 更大的初始学习率
```

### 3. 批量处理

```bash
# 创建批处理脚本
for scene in scene1 scene2 scene3; do
    python train_dust3r_b3dgs.py \
        --image_dir ../data/$scene/images \
        --output_dir ./output/$scene \
        --iterations 7000
done
```

## 📚 相关文档

- [项目README](README.md) - 项目总体介绍
- [项目状态](PROJECT_STATUS.md) - 开发进度
- [实现报告](IMPLEMENTATION_COMPLETE.md) - 技术细节

## 🎓 引用

如果使用本代码进行研究，请引用：

```bibtex
@article{b3dgs2024,
  title={B-3DGS-Refine: Iterative 3D Reconstruction Based on Bayesian Inference and Pose Refinement},
  author={Your Name},
  journal={arXiv preprint arXiv:XXXX.XXXXX},
  year=2024}
}
```

## 📞 技术支持

遇到问题？
1. 查看本文档的故障排除部分
2. 检查终端输出的错误信息
3. 查看输出目录中的日志文件

---

**最后更新**: 2025年1月15日  
**版本**: V1.0 - 端到端整合完成
