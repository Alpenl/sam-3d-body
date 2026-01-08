# COCO 数据集准备

按照以下步骤为 **[SAM-3D-Body 数据](https://huggingface.co/datasets/facebook/sam-3d-body-dataset)** 准备 **[COCO 数据集](https://cocodataset.org/#home)**。

---

## 📋 数据集简介

**COCO (Common Objects in Context)** 是最广泛使用的计算机视觉数据集之一，包含丰富的场景和人体标注。

- **特点**: 多样化场景、高质量标注、标准基准
- **用途**: 训练集和验证集
- **数据量**: ~120,000 训练图像，~5,000 验证图像

---

## 🔧 准备步骤

### 1. 设置环境变量

设置以下环境变量以简化目录引用：

```bash
export COCO_IMG_DIR=/path/to/coco/images
```

**说明**: `COCO_IMG_DIR` 是存储 COCO 图像的目录。

### 2. 下载并解压 COCO2014 数据集

运行以下命令自动下载和解压：

```bash
cd $COCO_IMG_DIR
wget http://images.cocodataset.org/zips/train2014.zip
wget http://images.cocodataset.org/zips/val2014.zip
wget http://images.cocodataset.org/zips/test2014.zip
unzip train2014.zip
unzip val2014.zip
unzip test2014.zip
rm train2014.zip val2014.zip test2014.zip
```

**下载大小**:
- `train2014.zip`: ~13GB
- `val2014.zip`: ~6GB
- `test2014.zip`: ~6GB
- **总计**: ~25GB

**注意**: 下载可能需要较长时间，建议使用稳定的网络连接。

### 3. 验证目录结构

`$COCO_IMG_DIR` 应遵循以下目录结构：

```plaintext
$COCO_IMG_DIR
├── test2014
│   ├── COCO_test2014_000000000001.jpg
│   ├── COCO_test2014_000000000016.jpg
│   └── ...
├── train2014
│   ├── COCO_train2014_000000000009.jpg
│   ├── COCO_train2014_000000000025.jpg
│   └── ...
└── val2014
    ├── COCO_val2014_000000000042.jpg
    ├── COCO_val2014_000000000073.jpg
    └── ...
```

**目录说明**:
- `train2014/`: 训练集图像（~82,783 张）
- `val2014/`: 验证集图像（~40,504 张）
- `test2014/`: 测试集图像（~40,775 张，SAM 3D Body 不使用）

---

## ✅ 验证安装

检查下载和解压是否成功：

```bash
# 查看目录结构
ls $COCO_IMG_DIR

# 统计训练集图像数
ls $COCO_IMG_DIR/train2014 | wc -l

# 统计验证集图像数
ls $COCO_IMG_DIR/val2014 | wc -l

# 查看示例文件
ls $COCO_IMG_DIR/train2014 | head -5
```

应该看到：
- `train2014`: 82,783 张图像
- `val2014`: 40,504 张图像

---

## 📊 数据统计

- **训练集图像数**: 82,783
- **验证集图像数**: 40,504
- **图像分辨率**: 不固定（通常 300-600 像素）
- **场景类型**: 日常生活场景
- **人体实例**: 每张图像 0-10+ 个人

---

## 🎯 COCO 关键点格式

COCO 使用 17 个身体关键点：

1. 鼻子
2. 左眼
3. 右眼
4. 左耳
5. 右耳
6. 左肩
7. 右肩
8. 左肘
9. 右肘
10. 左腕
11. 右腕
12. 左髋
13. 右髋
14. 左膝
15. 右膝
16. 左踝
17. 右踝

---

## 🚀 快速下载（可选）

如果官方服务器速度慢，可以使用镜像：

```bash
# 使用清华镜像（中国用户）
cd $COCO_IMG_DIR
wget https://mirrors.tuna.tsinghua.edu.cn/coco/train2014.zip
wget https://mirrors.tuna.tsinghua.edu.cn/coco/val2014.zip
# 然后解压
```

---

## 🔄 下一步

准备好图像后，可以：

1. **下载标注**: 按照 [主 README](../README_zh.md) 下载 COCO 标注
2. **创建 WebDataset**: 使用 `create_webdataset.py` 创建训练数据

```bash
# 下载 COCO 训练集标注
python scripts/download.py \
    --save_dir $SAM3D_BODY_ANN_DIR \
    --splits coco_train

# 下载 COCO 验证集标注
python scripts/download.py \
    --save_dir $SAM3D_BODY_ANN_DIR \
    --splits coco_val

# 创建训练集 WebDataset
python scripts/create_webdataset.py \
    --annotation_dir $SAM3D_BODY_ANN_DIR/coco_train \
    --image_dir $COCO_IMG_DIR \
    --webdataset_dir $SAM3D_BODY_WDS_DIR/coco_train

# 创建验证集 WebDataset
python scripts/create_webdataset.py \
    --annotation_dir $SAM3D_BODY_ANN_DIR/coco_val \
    --image_dir $COCO_IMG_DIR \
    --webdataset_dir $SAM3D_BODY_WDS_DIR/coco_val
```

---

## 🔗 相关链接

- **官方网站**: https://cocodataset.org/
- **下载页面**: https://cocodataset.org/#download
- **论文**: [Microsoft COCO: Common Objects in Context](https://arxiv.org/abs/1405.0312)
- **许可证**: Creative Commons Attribution 4.0
