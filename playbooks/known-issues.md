# 已知问题清单（validator 必读）

> 每次复现前 validator 必须逐项检查。发现新问题后追加到此文件。

## timm 相关
- [ ] ResNet/ResNeXt/Res2Net: `features_only=True` 的 `out_indices` 中, 0=stem(stride2, 64ch), 1=layer1(stride4)。要拿 stride 4/8/16/32 的特征需用 `out_indices=(1,2,3,4)`
- [ ] SegFormer 的 `mit_b*` 模型在 timm>=1.0 中可能不存在，需从 SegFormer 官方 repo 移植，或用 `pvt_v2_b*` 替代（需确认通道数一致）
- [ ] ViT 系列默认 `img_size=224`，positional embedding 固定尺寸。非 224 输入必须在创建时显式传 `img_size=目标尺寸`
- [ ] timm 模型名随版本变化，写代码前先用 `timm.list_models('*关键词*')` 确认模型名存在
- [ ] Res2Net50 在 timm 中的正确名称是 `res2net50_26w_4s`，不是 `res2net50`

## PyTorch 相关
- [ ] BatchNorm 在 `batch_size=1` 时 training 模式报 `ValueError: Expected more than 1 value per channel`。验证时用 batch>=2
- [ ] GroupNorm 在 `spatial_size=1` 时也可能有问题（如 AdaptiveAvgPool 输出 1x1 后接 GN）
- [ ] `nn.ConvTranspose2d` 的 `output_padding` 需要和 `stride` 配合，否则输出尺寸不对

## 复现忠实度
- [ ] 不能用"等价"模型替代原文指定的模型（如 ResNet50 替代 Res2Net50）
- [ ] 有官方代码的论文必须从官方 repo 移植，不能"参考后重写"
- [ ] 写完后校验参数量，和论文报告差 >5% 说明实现有误
- [ ] 论文指定的 norm/activation/kernel 不能随意替换

## 服务器环境
- [ ] 中国服务器 HuggingFace 不可达，需在脚本开头 `export HF_ENDPOINT=https://hf-mirror.com`
- [ ] Google Drive 不可达，需本地下载后 SCP 到服务器
- [ ] 本地 macOS 打的 tar 包含 `._` 隐藏文件，Linux 上会导致 `PIL.UnidentifiedImageError`，上传前用 `COPYFILE_DISABLE=1 tar czf` 或上传后 `find . -name '._*' -delete`

## 训练脚本
- [ ] shell 脚本中每个训练命令后加 `|| true` 防止单个失败中断整个流程
- [ ] `nohup` 启动后用 `sleep 2 && ps aux | grep xxx | grep -v grep` 确认进程存活
- [ ] 长时间训练用 `tee` 同时输出到终端和文件：`cmd 2>&1 | tee log.txt`
