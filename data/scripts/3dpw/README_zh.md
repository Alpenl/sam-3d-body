# 3DPW 数据集准备

按照以下步骤为 **[SAM-3D-Body 数据](https://huggingface.co/datasets/facebook/sam-3d-body-dataset)** 准备 **[3DPW 数据集](https://virtualhumans.mpi-inf.mpg.de/3DPW/evaluation.html)**。

---

## 📋 数据集简介

**3DPW (3D Poses in the Wild)** 是一个在真实室外环境中捕获的 3D 人体姿态数据集，包含准确的 3D 地面真值标注。

- **特点**: 室外场景、自然运动、IMU + 视频捕获
- **用途**: 测试集，用于评估模型在真实场景中的性能
- **数据量**: ~50,000 帧

---

## 🔧 准备步骤

### 1. 设置环境变量

设置以下环境变量以简化目录引用：

```bash
export ThreeDPW_IMG_DIR=/path/to/3dpw/images
```

**说明**: `ThreeDPW_IMG_DIR` 是存储 3DPW 图像的目录。

### 2. 下载数据

从 🔗 [3DPW 数据集官网](https://virtualhumans.mpi-inf.mpg.de/3DPW/license.html) 下载 `imageFiles.zip`。

**注意**:
- 需要接受许可协议
- 下载可能需要一些时间（~30GB）

### 3. 解压图像

将图像解压到 `$ThreeDPW_IMG_DIR`：

```bash
unzip imageFiles.zip -d $ThreeDPW_IMG_DIR
```

### 4. 验证目录结构

`$ThreeDPW_IMG_DIR` 应遵循以下目录结构：

```plaintext
$ThreeDPW_IMG_DIR
├── courtyard_arguing_00
│   ├── image_00000.jpg
│   ├── image_00001.jpg
│   └── ...
├── courtyard_backpack_00
│   ├── image_00000.jpg
│   └── ...
├── courtyard_basketball_00
├── courtyard_bodyScannerMotions_00
└── outdoors_slalom_01
    ├── image_00000.jpg
    └── ...
```

**目录说明**:
- 每个子目录对应一个视频序列
- 序列名称包含场景和动作信息
- 每个序列包含连续编号的图像帧

---

## ✅ 验证安装

检查目录结构：

```bash
# 查看顶层目录
ls $ThreeDPW_IMG_DIR

# 检查某个序列
ls $ThreeDPW_IMG_DIR/courtyard_arguing_00 | head -10

# 统计总序列数
ls $ThreeDPW_IMG_DIR | wc -l
```

应该看到约 60 个视频序列目录。

---

## 📊 数据统计

- **总序列数**: ~60
- **总帧数**: ~51,000
- **图像分辨率**: 1920×1080
- **场景类型**: 室外（庭院、公园等）
- **动作类型**: 走路、跑步、运动等

---

## 🔄 下一步

准备好图像后，可以：

1. **下载标注**: 按照 [主 README](../README_zh.md) 下载 3DPW 标注
2. **创建 WebDataset**: 使用 `create_webdataset.py` 创建训练数据

```bash
# 下载 3DPW 测试集标注
python scripts/download.py \
    --save_dir $SAM3D_BODY_ANN_DIR \
    --splits 3dpw_test

# 创建 WebDataset
python scripts/create_webdataset.py \
    --annotation_dir $SAM3D_BODY_ANN_DIR/3dpw_test \
    --image_dir $ThreeDPW_IMG_DIR \
    --webdataset_dir $SAM3D_BODY_WDS_DIR/3dpw_test
```

---

## 🔗 相关链接

- **官方网站**: https://virtualhumans.mpi-inf.mpg.de/3DPW/
- **论文**: [3D Poses in the Wild Dataset](https://virtualhumans.mpi-inf.mpg.de/3DPW/evaluation.html)
- **许可证**: 学术研究使用
