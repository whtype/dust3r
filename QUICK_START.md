# 🚀 DUST3R + B-3DGS 快速开始

## 一分钟快速开始

```bash
# 1. 进入目录
cd dust3r_3dgs/gaussian-splatting

# 2. 测试整合
python test_integration.py

# 3. 运行训练（修改图片目录）
python train_dust3r_b3dgs.py --image_dir /path/to/your/images
```

就这么简单！🎉

## 详细步骤

### 步骤1: 环境检查

```bash
# 激活环境
conda activate dust3r

# 检查CUDA
python -c "import torch; print(f'CUDA: {torch.cuda.is_available()}')"
```

### 步骤2: 测试整合

```bash
cd gaussian-splatting
python test_integration.py
```

**预期输出**:
```
✅ 所有导入测试通过！
✅ 贝叶斯模型测试通过！
✅ CUDA测试通过！
✅ 文件结构测试通过！
🎉 所有测试通过！系统已准备就绪。
```

### 步骤3: 准备图片

将你的图片放在一个目录下，例如：
```
my_scene/
├── image_001.jpg
├── image_002.jpg
├── image_003.jpg
└── ...
```

**建议**:
- 10-50张图片
- 清晰、光照均匀
- 多角度覆盖场景

### 步骤4: 运行训练

#### 方式1: 使用脚本（推荐）

**Windows**:
```bash
run_dust3r_b3dgs.bat D:\my_scene\images .\output\my_test 7000
```

**Linux/Mac**:
```bash
chmod +x run_dust3r_b3dgs.sh
./run_dust3r_b3dgs.sh /path/to/my_scene/images ./output/my_test 7000
```

#### 方式2: 直接运行Python

```bash
python train_dust3r_b3dgs.py \
    --image_dir /path/to/my_scene/images \
    --output_dir ./output/my_test \
    --iterations 7000
```

### 步骤5: 查看结果

训练完成后，检查输出目录：

```
output/my_test/
├── models/
│   ├── initial_gaussians.ply      # 初始模型
│   └── gaussian_iter_7000.ply     # 最终模型
└── eval_renders/
    ├── iteration_1000/
    ├── iteration_2000/
    └── ...
```

打开 `eval_renders/iteration_7000/` 查看渲染结果！

## 常用命令

### 快速测试（3000次迭代）
```bash
python train_dust3r_b3dgs.py \
    --image_dir /path/to/images \
    --iterations 3000 \
    --eval_interval 500
```

### 标准训练（7000次迭代）
```bash
python train_dust3r_b3dgs.py \
    --image_dir /path/to/images \
    --iterations 7000 \
    --eval_interval 1000
```

### 高质量训练（15000次迭代）
```bash
python train_dust3r_b3dgs.py \
    --image_dir /path/to/images \
    --iterations 15000 \
    --eval_interval 2000
```

## 参数说明

| 参数 | 说明 | 默认值 | 推荐值 |
|-----|------|--------|--------|
| `--image_dir` | 图片目录 | 必需 | - |
| `--output_dir` | 输出目录 | `./output/dust3r_b3dgs` | - |
| `--iterations` | 迭代次数 | 7000 | 3000-15000 |
| `--sh_degree` | 球谐阶数 | 3 | 2-3 |
| `--eval_interval` | 评估间隔 | 1000 | 500-2000 |

## 预期结果

### 训练过程
```
训练进度: 100%|████████| 7000/7000 [15:23<00:00, 7.58it/s, Loss=0.0234, PSNR=28.45, Points=125432]

========================================
Iteration 7000: 评估开始
========================================
✓ 平均 PSNR: 28.45 dB
✓ 平均 SSIM: 0.9234
✓ 点云数量: 125432
========================================
```

### 性能指标
- **训练时间**: 15-20分钟（7000次迭代）
- **最终PSNR**: 25-30 dB
- **点云数量**: 50k-150k
- **内存占用**: 4-6 GB

## 故障排除

### ❌ CUDA Out of Memory
**解决**: 减少图片数量或迭代次数
```bash
python train_dust3r_b3dgs.py \
    --image_dir /path/to/images \
    --iterations 3000  # 减少迭代
```

### ❌ 导入错误
**解决**: 检查dust3r目录位置
```bash
cd dust3r_3dgs
ls  # 应该看到 dust3r/ 和 gaussian-splatting/
```

### ❌ 训练不收敛
**解决**: 增加迭代次数或检查图片质量
```bash
python train_dust3r_b3dgs.py \
    --image_dir /path/to/images \
    --iterations 10000  # 增加迭代
```

## 下一步

### 查看详细文档
- [完整使用指南](DUST3R_B3DGS_INTEGRATION.md)
- [整合总结](INTEGRATION_SUMMARY.md)
- [检查清单](CHECKLIST.md)

### 高级功能
- 查询不确定性
- 自定义配置
- 批量处理

### 论文实验
- 对比实验
- 消融实验
- 场景测试

## 需要帮助？

1. **运行测试**: `python test_integration.py`
2. **查看配置**: `example_config.py`
3. **阅读文档**: `DUST3R_B3DGS_INTEGRATION.md`

---

**开始你的3D重建之旅！** 🚀

**版本**: V1.0  
**更新**: 2025-01-15
