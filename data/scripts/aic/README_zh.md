# AI Challenger 数据集准备

按照以下步骤为 **[SAM-3D-Body 数据](https://huggingface.co/datasets/facebook/sam-3d-body-dataset)** 准备 **[AI Challenger 关键点数据集](https://github.com/AIChallenger/AI_Challenger_2017)**。

---

## 📋 数据集简介

**AI Challenger Keypoint Dataset** 是一个大规模的 2D 人体关键点检测数据集，包含丰富的姿态标注。

- **特点**: 大规模、多样化场景、详细的 2D 关键点标注
- **用途**: 训练集，提供丰富的 2D 关键点监督信号
- **数据量**: ~210,000 图像

---

## 🔧 准备步骤

### 1. 设置环境变量

设置以下环境变量以简化目录引用：

```bash
export AIC_IMG_DIR=/path/to/ai/challenger/images
```

**说明**: `AIC_IMG_DIR` 是存储 AI Challenger 图像的目录。

### 2. 下载数据

从 🔗 [AI Challenger 官方仓库](https://github.com/AIChallenger/AI_Challenger_2017) 下载关键点检测数据集的图像。

**下载链接**:
- 训练集: [ai_challenger_keypoint_train_20170902.zip](https://challenger.ai/)
- 测试集: [ai_challenger_keypoint_test_a_20170923.zip](https://challenger.ai/)

**注意**:
- 需要注册 AI Challenger 账号
- 总下载大小约 ~15GB

### 3. 解压图像

将图像解压到 `$AIC_IMG_DIR`：

```bash
# 创建目录
mkdir -p $AIC_IMG_DIR/train $AIC_IMG_DIR/test

# 解压训练集
unzip ai_challenger_keypoint_train_20170902.zip -d $AIC_IMG_DIR/train/

# 解压测试集
unzip ai_challenger_keypoint_test_a_20170923.zip -d $AIC_IMG_DIR/test/
```

### 4. 验证目录结构

`$AIC_IMG_DIR` 应遵循以下目录结构：

```plaintext
$AIC_IMG_DIR
├── test
│   └── images
│       ├── 0a0005b88c9dcbcc34133c33e39f2048a45e800e.jpg
│       ├── 0a00d1eb96e13d35d3a6797f153f03ab86ca4ba1.jpg
│       └── ...
└── train
    └── images
        ├── 0a0005d9bf57e6e01ea5cb78f30e6b35f4c7a2dd.jpg
        ├── 0a000f6c4df3c796e95acb3d7eebda5d6ec0ae5a.jpg
        └── ...
```

**目录说明**:
- `train/images/`: 训练集图像（~210,000 张）
- `test/images/`: 测试集图像（~30,000 张）
- 文件名为 SHA-1 哈希值

---

## ✅ 验证安装

检查目录结构：

```bash
# 查看目录结构
tree -L 2 $AIC_IMG_DIR

# 统计训练集图像数
ls $AIC_IMG_DIR/train/images | wc -l

# 统计测试集图像数
ls $AIC_IMG_DIR/test/images | wc -l

# 查看示例文件名
ls $AIC_IMG_DIR/train/images | head -5
```

应该看到：
- 训练集约 210,000 张图像
- 测试集约 30,000 张图像

---

## 📊 数据统计

- **训练集图像数**: ~210,000
- **测试集图像数**: ~30,000
- **图像分辨率**: 不固定（通常 500-2000 像素）
- **场景类型**: 日常生活、运动、室内外等
- **标注**: 14 个身体关键点

---

## 🎯 关键点定义

AI Challenger 使用 14 个关键点：

1. 头顶
2. 颈部
3-4. 左/右肩
5-6. 左/右肘
7-8. 左/右腕
9-10. 左/右髋
11-12. 左/右膝
13-14. 左/右踝

---

## 🔄 下一步

准备好图像后，可以：

1. **下载标注**: 按照 [主 README](../README_zh.md) 下载 AI Challenger 标注
2. **创建 WebDataset**: 使用 `create_webdataset.py` 创建训练数据

```bash
# 下载 AIC 训练集标注
python scripts/download.py \
    --save_dir $SAM3D_BODY_ANN_DIR \
    --splits aic_train

# 创建 WebDataset
python scripts/create_webdataset.py \
    --annotation_dir $SAM3D_BODY_ANN_DIR/aic_train \
    --image_dir $AIC_IMG_DIR \
    --webdataset_dir $SAM3D_BODY_WDS_DIR/aic_train
```

---

## 🔗 相关链接

- **官方网站**: https://challenger.ai/
- **GitHub**: https://github.com/AIChallenger/AI_Challenger_2017
- **论文**: AI Challenger 2017 技术报告
- **许可证**: AI Challenger 许可协议
