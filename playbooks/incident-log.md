# 论文复现事故日志

> 每次复现结束后追加一条记录。新记录追加到文件末尾。

---

## [2026-02-10] Poly-TwinsNet 多任务息肉分析框架

### 环境
- 服务器: AutoDL RTX 4090D 24GB, Ubuntu 18.04
- PyTorch: 2.4.1+cu124, timm: 1.0.24, CUDA driver: 13.0
- Python: 3.8.10 (miniconda3)

### 遇到的问题

1. **问题描述**: ResNet 系模型 (UNet/PraNet/SANet/UACANet/AblationA1) 的 `out_indices=(0,1,2,3)` 错误
   **根因**: timm 的 `features_only=True` 模式下 index 0 是 stem (stride 2, 64ch)，不是 layer1。要拿 stride 4/8/16/32 需要 `out_indices=(1,2,3,4)`
   **修复**: 改为 `out_indices=(1,2,3,4)`
   **影响范围**: unet.py, pranet.py, sanet.py, uacanet.py, ablation_variants.py (A1)
   **预防**: validator 必须检查每层输出的 spatial size 是否为输入的 1/4, 1/8, 1/16, 1/32

2. **问题描述**: SSFormer 使用的 `mit_b2` 在 timm 1.0.24 中不存在
   **根因**: SegFormer 的 MiT backbone 在新版 timm 中被移除或改名
   **修复**: 替换为 `pvt_v2_b2`（同为层级 Transformer，通道数 [64,128,320,512] 一致）
   **影响范围**: ssformer.py
   **预防**: coder 写代码前必须 `timm.list_models('*mit*')` 确认存在；如果不存在应从 SegFormer 官方 repo 移植而非随意替换

3. **问题描述**: ViT-Small 分类模型不接受 512x512 输入
   **根因**: `vit_small_patch16_224` 默认 img_size=224，positional embedding 尺寸固定
   **修复**: 创建时传入 `img_size=512`：`timm.create_model('vit_small_patch16_224', img_size=512, ...)`
   **影响范围**: train_cls.py 中的 vit_small 模型创建
   **预防**: 所有 ViT 系模型创建时必须显式指定 img_size

4. **问题描述** (早期): MSCG 模块在 pool_size=1, batch_size=1 时 BatchNorm 报错
   **根因**: AdaptiveAvgPool 输出 1x1 spatial，BN 需要 >1 个值
   **修复**: pool 分支用 `nn.Conv2d(..., bias=True)` 替代 Conv+BN
   **影响范围**: mscg.py
   **预防**: 验证时 batch_size=2；含 adaptive pooling 的路径避免接 BN

5. **问题描述** (早期): HuggingFace 预训练权重下载失败
   **根因**: 中国服务器无法访问 huggingface.co
   **修复**: `export HF_ENDPOINT=https://hf-mirror.com`
   **影响范围**: 所有使用 timm pretrained 的模型
   **预防**: run_all.sh 脚本开头必须设置此环境变量

6. **问题描述** (早期): macOS tar 打包包含 ._ 隐藏文件
   **根因**: macOS 的 extended attributes 被打包进 tar
   **修复**: `find . -name '._*' -delete` 或打包时 `COPYFILE_DISABLE=1 tar czf`
   **影响范围**: 数据集文件，PIL 无法识别 ._ 文件
   **预防**: 所有 macOS→Linux 的文件传输需注意

### 耗时
- 代码编写: ~4h (含 agent team 并行)
- Bug 发现: 睡了一觉才发现（没有 validator 角色）
- Bug 修复: 待完成

### 改进建议
- **必须增加 validator 角色**，在全量实验前逐模型验证
- validator prompt 中明确要求检查 timm out_indices 的含义
- validator 必须在服务器上验证，不能只在本地
- coder prompt 中强调 1:1 复现，不允许"等价替换"
