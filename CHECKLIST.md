# DUST3R + B-3DGS 整合检查清单

## ✅ 使用前检查

### 环境检查
- [ ] Python 3.8+ 已安装
- [ ] CUDA 可用（推荐）
- [ ] PyTorch 已安装
- [ ] 所有依赖已安装 (`pip install -r requirements.txt`)

### 文件检查
- [ ] `dust3r/` 目录存在
- [ ] `gaussian-splatting/` 目录存在
- [ ] DUST3R模型文件存在 (`checkpoints/DUSt3R_ViTLarge_BaseDecoder_512_dpt.pth`)

### 运行测试
```bash
cd gaussian-splatting
python test_integration.py
```

预期输出：
```
✅ 所有导入测试通过！
✅ 贝叶斯模型测试通过！
✅ CUDA测试通过！
✅ 文件结构测试通过！
🎉 所有测试通过！系统已准备就绪。
```

## 📋 第一次使用步骤

### 1. 准备数据
- [ ] 准备10-50张图片
- [ ] 图片清晰，光照均匀
- [ ] 多角度覆盖场景
- [ ] 放在同一目录下

### 2. 快速测试（3000次迭代）
```bash
cd gaussian-splatting

# Windows
run_dust3r_b3dgs.bat [你的图片目录] ./output/test 3000

# Linux/Mac
./run_dust3r_b3dgs.sh [你的图片目录] ./output/test 3000
```

### 3. 检查输出
- [ ] `output/test/models/initial_gaussians.ply` 存在
- [ ] `output/test/models/gaussian_iter_3000.ply` 存在
- [ ] `output/test/eval_renders/` 目录包含渲染结果
- [ ] 终端显示PSNR和SSIM指标

### 4. 查看结果
- [ ] 打开 `output/test/eval_renders/iteration_3000/`
- [ ] 对比 `view_*.jpg` 和 `gt_view_*.jpg`
- [ ] 检查渲染质量

## 🎯 论文实验检查清单

### 数据准备
- [ ] 准备多个测试场景
- [ ] 每个场景20-50张图片
- [ ] 记录场景特征（纹理、光照、复杂度等）

### 实验配置
- [ ] 确定实验参数（迭代次数、学习率等）
- [ ] 准备对比方法（标准3DGS等）
- [ ] 设计评估指标（PSNR、SSIM、不确定性等）

### 运行实验
- [ ] 标准3DGS基线实验
- [ ] B-3DGS实验
- [ ] 消融实验（不同KL权重）
- [ ] 记录所有结果和日志

### 结果分析
- [ ] 计算平均PSNR/SSIM
- [ ] 生成对比图表
- [ ] 分析不确定性分布
- [ ] 可视化结果

## 🔧 常见问题检查

### 问题：CUDA Out of Memory
- [ ] 减少图片数量（10-20张）
- [ ] 降低迭代次数（3000-5000）
- [ ] 检查显存占用
- [ ] 关闭其他GPU程序

### 问题：导入错误
- [ ] 检查 `dust3r/` 目录位置
- [ ] 确认Python环境正确
- [ ] 重新安装依赖

### 问题：训练不收敛
- [ ] 检查输入图片质量
- [ ] 增加训练迭代次数
- [ ] 调整学习率参数
- [ ] 查看训练日志

### 问题：点云数量异常
- [ ] 检查置信度阈值设置
- [ ] 调整密集化参数
- [ ] 查看DUST3R输出质量

## 📊 性能基准检查

### 6GB显存设备
- [ ] 图片数量: 10-20张
- [ ] 迭代次数: 3000-5000
- [ ] 预期点云: 50k-100k
- [ ] 训练时间: 10-15分钟

### 8-12GB显存设备
- [ ] 图片数量: 20-50张
- [ ] 迭代次数: 7000-10000
- [ ] 预期点云: 100k-200k
- [ ] 训练时间: 20-30分钟

### 16GB+显存设备
- [ ] 图片数量: 50-100张
- [ ] 迭代次数: 15000+
- [ ] 预期点云: 200k-500k
- [ ] 训练时间: 40-60分钟

## 📝 文档检查

### 已创建文档
- [x] `DUST3R_B3DGS_INTEGRATION.md` - 使用指南
- [x] `INTEGRATION_SUMMARY.md` - 整合总结
- [x] `CHECKLIST.md` - 本检查清单
- [x] `README.md` - 项目总览（已更新）
- [x] `gaussian-splatting/README_INTEGRATION.md` - 快速参考

### 已创建代码
- [x] `train_dust3r_b3dgs.py` - 主训练脚本
- [x] `test_integration.py` - 测试脚本
- [x] `example_config.py` - 配置示例
- [x] `run_dust3r_b3dgs.bat` - Windows脚本
- [x] `run_dust3r_b3dgs.sh` - Linux/Mac脚本

## 🚀 准备就绪确认

完成以下所有项目后，系统即可用于论文实验：

- [ ] 所有测试通过
- [ ] 快速测试成功运行
- [ ] 输出结果正常
- [ ] 理解参数配置
- [ ] 阅读使用文档

## 📞 需要帮助？

1. **运行测试**: `python test_integration.py`
2. **查看文档**: `DUST3R_B3DGS_INTEGRATION.md`
3. **检查配置**: `example_config.py`
4. **查看示例**: `README_INTEGRATION.md`

---

**版本**: V1.0  
**更新**: 2025-01-15  
**状态**: ✅ 系统就绪
