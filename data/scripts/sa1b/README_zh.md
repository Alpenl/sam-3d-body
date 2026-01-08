# SA1B 数据集准备

按照以下步骤为 **[SAM-3D-Body 数据](https://huggingface.co/datasets/facebook/sam-3d-body-dataset)** 准备 **[SA1B 数据集](https://ai.meta.com/datasets/segment-anything/)**。

---

## 📋 数据集简介

**SA1B (Segment Anything 1 Billion)** 是 Meta AI 发布的大规模图像分割数据集，包含 10 亿个分割掩码。SAM 3D Body 使用其中包含人体的图像子集。

- **特点**: 超大规模、极度多样化、真实世界场景
- **用途**: 训练集，提供最多样化的人体姿态和场景
- **数据量**: SAM 3D Body 使用约 ~1M 图像（含人体）

---

## 🔧 准备步骤

### 1. 设置环境变量

设置以下环境变量以简化目录引用：

```bash
export SA1B_IMG_DIR=/path/to/sa1b/images
```

**说明**: `SA1B_IMG_DIR` 是存储 SA1B 图像的目录。

### 2. 下载 SA1B 数据集

**重要**: SA1B 是一个超大规模数据集（约 11TB 完整数据）。SAM 3D Body 只使用包含人体的图像子集。

#### 方法 1: 下载完整 SA1B（不推荐）

```bash
# 完整 SA1B 数据集非常大（~11TB）
# 只有在需要完整数据集时才使用此方法
```

访问 [SA1B 官网](https://ai.meta.com/datasets/segment-anything/) 下载完整数据集。

#### 方法 2: 仅下载 SAM 3D Body 所需图像（推荐）

**步骤**:
1. 首先下载 SAM 3D Body 的 SA1B 标注
2. 根据标注中的图像列表下载对应图像

```bash
# 1. 下载 SAM 3D Body 的 SA1B 标注
python scripts/download.py \
    --save_dir $SAM3D_BODY_ANN_DIR \
    --splits sa1b_train

# 2. 使用提供的脚本下载对应图像（如果有）
# python scripts/sa1b/download_images.py \
#     --annotation_dir $SAM3D_BODY_ANN_DIR/sa1b_train \
#     --output_dir $SA1B_IMG_DIR
```

**下载大小**: 约 ~100GB（仅 SAM 3D Body 使用的图像）

### 3. 验证目录结构

`$SA1B_IMG_DIR` 应遵循以下目录结构：

```plaintext
$SA1B_IMG_DIR
├── sa_1000000.jpg
├── sa_1000001.jpg
├── sa_1000002.jpg
├── sa_1000003.jpg
└── ...
```

**目录说明**:
- 所有图像在同一个目录下
- 文件名格式: `sa_xxxxxxx.jpg`
- 7 位数字编号
- 总计约 100 万张图像（SAM 3D Body 子集）

---

## ✅ 验证安装

检查下载是否成功：

```bash
# 查看目录
ls $SA1B_IMG_DIR | head -20

# 统计图像数量
ls $SA1B_IMG_DIR/*.jpg | wc -l

# 检查文件命名格式
ls $SA1B_IMG_DIR | grep -E 'sa_[0-9]{7}\.jpg' | head -10

# 查看总大小
du -sh $SA1B_IMG_DIR
```

应该看到：
- 约 100 万张 JPG 图像
- 文件名格式正确
- 总大小约 100GB

---

## 📊 数据统计

- **SAM 3D Body 使用的图像数**: ~1,000,000
- **图像分辨率**: 不固定（通常 500-2000 像素）
- **场景类型**: 极度多样化（几乎涵盖所有日常场景）
- **姿态多样性**: 最高（包含罕见姿态和视角）

---

## 🌟 SA1B 特点

**极度多样性**:
- 覆盖全球各地的场景
- 包含罕见的姿态和视角
- 各种年龄、性别、体型
- 不同的服装、遮挡情况

**场景类型**:
- 室内/室外
- 日常生活/运动/工作
- 单人/多人
- 各种光照条件

**对 SAM 3D Body 的价值**:
- 提供最多样化的训练数据
- 提高模型泛化能力
- 覆盖长尾分布（罕见姿态）

---

## 🔄 下一步

准备好图像后，可以：

1. **下载标注**: 按照 [主 README](../README_zh.md) 下载 SA1B 标注
2. **创建 WebDataset**: 使用 `create_webdataset.py` 创建训练数据

```bash
# 下载 SA1B 训练集标注（如果还没下载）
python scripts/download.py \
    --save_dir $SAM3D_BODY_ANN_DIR \
    --splits sa1b_train

# 创建 WebDataset
python scripts/create_webdataset.py \
    --annotation_dir $SAM3D_BODY_ANN_DIR/sa1b_train \
    --image_dir $SA1B_IMG_DIR \
    --webdataset_dir $SAM3D_BODY_WDS_DIR/sa1b_train
```

---

## 💾 存储优化建议

由于 SA1B 数据量大，建议：

1. **分批处理**: 可以分批下载和处理图像
2. **压缩存储**: 处理完成后可以压缩原始图像
3. **使用 SSD**: WebDataset 创建过程会快很多
4. **清理**: 创建 WebDataset 后可以删除原始图像（保留备份）

---

## 🔗 相关链接

- **官方网站**: https://ai.meta.com/datasets/segment-anything/
- **博客**: https://ai.meta.com/blog/segment-anything-foundation-model-image-segmentation/
- **论文**: [Segment Anything](https://arxiv.org/abs/2304.02643)
- **GitHub**: https://github.com/facebookresearch/segment-anything
- **许可证**: Apache 2.0（图像部分可能有不同许可）

---

## ⚠️ 注意事项

**许可证**:
- SA1B 数据集有特定的使用许可
- 图像来自多个来源，可能有不同的版权
- 请仔细阅读并遵守许可协议

**下载建议**:
- 完整 SA1B 非常大（11TB），确保有足够存储空间
- SAM 3D Body 只需要约 1M 图像子集（100GB）
- 优先下载 SAM 3D Body 需要的图像

**质量**:
- SA1B 图像来源广泛，质量参差不齐
- 包含各种分辨率和质量的图像
- SAM 3D Body 的标注已过滤低质量样本

---

## 💡 提示

- **增量下载**: 如果存储空间有限，可以分批下载和处理
- **并行处理**: WebDataset 创建可以并行处理多个分片
- **验证**: 定期验证下载的图像完整性
- **备份**: 处理完成后备份 WebDataset，原始图像可以删除
