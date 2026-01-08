# EgoExo4D 数据集准备

按照以下步骤为 **[SAM-3D-Body 数据](https://huggingface.co/datasets/facebook/sam-3d-body-dataset)** 准备 **[EgoExo4D 数据集](https://ego-exo4d-data.org)**。

---

## 📋 数据集简介

**EgoExo4D** 是一个大规模的第一人称和第三人称视角数据集，同时包含自我中心（Ego）和外部中心（Exo）视角。

- **特点**: 多视角、第一人称 + 第三人称、高质量标注
- **用途**: 训练集，提供独特的第一人称视角数据
- **数据量**: ~200,000 帧

---

## 🔧 准备步骤

### 1. 签署许可协议

**重要**: 在下载之前必须签署许可协议。

1. 访问 [Ego-Exo4D 许可页面](https://ego4ddataset.com/egoexo-license/)
2. 填写并提交许可协议申请
3. 等待审批（**通常需要 2 个工作日**）
4. 审批通过后，您将收到包含下载凭证的邮件

**注意**: 未经授权无法下载数据集。

### 2. 设置 CLI 下载器

安装和配置 EgoExo4D 命令行下载工具：

1. **安装下载器**:
   ```bash
   pip install ego-exo4d
   ```

2. **配置凭证**:
   参考 [官方文档](https://docs.ego-exo4d-data.org/download/) 配置您的下载凭证。

   ```bash
   # 设置凭证（使用邮件中收到的信息）
   egoexo --config
   ```

### 3. 设置环境变量

设置以下环境变量以简化目录引用：

```bash
export EE4D_IMG_DIR=/path/to/egoexo4d/images
```

**说明**: `EE4D_IMG_DIR` 是存储 EgoExo4D 未畸变图像的目录。

### 4. 下载 EgoExo4D 未畸变图像

使用 CLI 工具下载 SAM 3D Body 所需的图像：

```bash
egoexo -o $EE4D_IMG_DIR --parts sam_3d_body
```

**下载说明**:
- `--parts sam_3d_body`: 只下载 SAM 3D Body 需要的图像子集
- 下载大小约 ~50GB（仅包含相关帧）
- 下载时间取决于网络速度（可能需要几小时）

**进度监控**:
```bash
# 下载过程中可以查看进度
ls -lh $EE4D_IMG_DIR
du -sh $EE4D_IMG_DIR
```

### 5. 验证目录结构

`$EE4D_IMG_DIR` 应遵循以下目录结构：

```plaintext
$EE4D_IMG_DIR
├── cmu_bike01_2
│   ├── frame_00000001.jpg
│   ├── frame_00000002.jpg
│   └── ...
├── cmu_bike01_7
│   ├── frame_00000001.jpg
│   └── ...
├── cmu_bike02_1
├── cmu_bike03_5
└── ...
```

**目录说明**:
- 每个子目录对应一个活动序列
- 目录名格式: `{机构}_{活动}_{相机ID}`
- 包含未畸变的 RGB 图像帧

---

## ✅ 验证安装

检查下载是否成功：

```bash
# 查看顶层目录
ls $EE4D_IMG_DIR

# 统计序列数
ls $EE4D_IMG_DIR | wc -l

# 查看某个序列
ls $EE4D_IMG_DIR/cmu_bike01_2 | head -10

# 检查总图像数
find $EE4D_IMG_DIR -name "*.jpg" | wc -l
```

应该看到：
- 多个活动序列目录
- 总计约 200,000 帧图像

---

## 📊 数据统计

- **序列数**: ~100+
- **总帧数**: ~200,000
- **图像分辨率**: 1408×1408（未畸变后）
- **视角类型**: 第一人称（Ego）+ 第三人称（Exo）
- **活动类型**: 骑车、烹饪、运动等

---

## 🎥 视角说明

EgoExo4D 包含两种视角：

1. **Ego（自我中心）**: 佩戴在头部的相机，第一人称视角
2. **Exo（外部中心）**: 固定或手持相机，第三人称视角

SAM 3D Body 使用两种视角的数据进行训练。

---

## ⚙️ 未畸变处理

**注意**: 下载的图像已经过未畸变处理（`--parts sam_3d_body` 自动包含）。

如果您需要原始图像，请参考 [EgoExo4D 文档](https://docs.ego-exo4d-data.org/) 了解如何下载和处理。

---

## 🔄 下一步

准备好图像后，可以：

1. **下载标注**: 按照 [主 README](../README_zh.md) 下载 EgoExo4D 标注
2. **创建 WebDataset**: 使用 `create_webdataset.py` 创建训练数据

```bash
# 下载 EgoExo4D 训练集标注
python scripts/download.py \
    --save_dir $SAM3D_BODY_ANN_DIR \
    --splits egoexo4d_train

# 创建 WebDataset
python scripts/create_webdataset.py \
    --annotation_dir $SAM3D_BODY_ANN_DIR/egoexo4d_train \
    --image_dir $EE4D_IMG_DIR \
    --webdataset_dir $SAM3D_BODY_WDS_DIR/egoexo4d_train
```

---

## 🔗 相关链接

- **官方网站**: https://ego-exo4d-data.org
- **文档**: https://docs.ego-exo4d-data.org/
- **许可协议**: https://ego4ddataset.com/egoexo-license/
- **论文**: [Ego-Exo4D: Understanding Skilled Human Activity from First- and Third-Person Perspectives](https://arxiv.org/abs/2311.18259)

---

## 💡 提示

- **存储空间**: 确保有足够的磁盘空间（至少 100GB）
- **网络**: 使用稳定的网络连接，下载支持断点续传
- **许可证**: 仅用于学术研究，请遵守数据使用协议
