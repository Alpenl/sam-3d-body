# EgoHumans 数据集准备

按照以下步骤为 **[SAM-3D-Body 数据](https://huggingface.co/datasets/facebook/sam-3d-body-dataset)** 准备 **[EgoHumans 数据集](https://rawalkhirodkar.github.io/egohumans/)**。

---

## 📋 数据集简介

**EgoHumans** 是一个专注于第一人称视角下多人交互的数据集，包含高质量的 3D 人体标注。

- **特点**: 第一人称视角、多人交互、多相机捕获
- **用途**: 训练集，提供第一人称多人交互数据
- **数据量**: ~125,000 帧

---

## 🔧 准备步骤

### 1. 设置环境变量

设置以下环境变量以简化目录引用：

```bash
export EGOHUMANS_DATA_DIR=/path/to/egohumans/dataset
export EGOHUMANS_IMG_DIR=/path/to/egohumans/undistorted/images
```

**说明**:
- `EGOHUMANS_DATA_DIR`: 存储原始 EgoHumans 数据（包含畸变图像）
- `EGOHUMANS_IMG_DIR`: 存储未畸变处理后的图像

### 2. 下载数据集

从 🔗 [EgoHumans 数据集](https://drive.google.com/drive/folders/1JD963urzuzV_R_6FOVOtlx8UupwUuknR) 下载所有文件。

**下载步骤**:
1. 访问 Google Drive 链接
2. 下载所有活动序列的压缩包
3. 解压到 `$EGOHUMANS_DATA_DIR`

**下载大小**: 约 ~100GB

### 3. 验证原始数据目录结构

解压后，`$EGOHUMANS_DATA_DIR` 应遵循以下结构：

```plaintext
$EGOHUMANS_DATA_DIR
├── 01_tagging
│   ├── 001_tagging
│   │   ├── aria01
│   │   │   ├── rgb
│   │   │   └── calibration.json
│   │   ├── aria02
│   │   └── ...
│   ├── 002_tagging
│   └── ...
├── 02_lego
│   ├── 001_legoassemble
│   │   ├── aria01
│   │   ├── aria02
│   │   └── ...
│   ├── 002_legoassemble
│   └── ...
├── 03_tennis
├── 04_basketball
└── ...
```

**目录说明**:
- 第一层: 活动类型（01_tagging, 02_lego 等）
- 第二层: 具体活动实例
- 第三层: Aria 眼镜设备（aria01, aria02 等）
- `rgb/`: 包含原始畸变图像
- `calibration.json`: 相机标定参数

### 4. 运行未畸变脚本

使用提供的脚本对 EgoHumans 图像进行未畸变处理：

```bash
python scripts/egohumans/undistort_egohumans.py \
    --src_dir $EGOHUMANS_DATA_DIR \
    --dst_dir $EGOHUMANS_IMG_DIR
```

**脚本功能**:
- 读取相机标定参数
- 对所有图像进行未畸变处理
- 保存处理后的图像到目标目录

**处理时间**: 取决于 CPU 性能，可能需要几小时

**进度监控**:
```bash
# 查看处理进度
watch -n 5 "find $EGOHUMANS_IMG_DIR -name '*.jpg' | wc -l"
```

### 5. 验证未畸变图像目录结构

`$EGOHUMANS_IMG_DIR` 应遵循以下目录结构：

```plaintext
$EGOHUMANS_IMG_DIR
├── 01_tagging
│   ├── 001_tagging
│   │   ├── aria01
│   │   │   ├── frame_00000.jpg
│   │   │   ├── frame_00001.jpg
│   │   │   └── ...
│   │   ├── aria02
│   │   └── ...
│   ├── 002_tagging
│   └── ...
├── 02_lego
│   ├── 001_legoassemble
│   │   ├── aria01
│   │   ├── aria02
│   │   └── ...
│   ├── 002_legoassemble
│   └── ...
└── ...
```

---

## ✅ 验证安装

检查数据准备是否成功：

```bash
# 查看活动类型
ls $EGOHUMANS_IMG_DIR

# 查看某个活动的实例
ls $EGOHUMANS_IMG_DIR/01_tagging

# 统计总图像数
find $EGOHUMANS_IMG_DIR -name "*.jpg" | wc -l

# 查看某个序列
ls $EGOHUMANS_IMG_DIR/01_tagging/001_tagging/aria01 | head -10
```

应该看到：
- 多个活动类型目录
- 总计约 125,000 张未畸变图像

---

## 📊 数据统计

- **活动类型**: 8 种（tagging, lego, tennis, basketball 等）
- **总序列数**: ~50+
- **总帧数**: ~125,000
- **图像分辨率**: 1408×1408（未畸变后）
- **相机数**: 每个场景 2-4 个 Aria 设备
- **交互类型**: 双人/多人协作和竞技活动

---

## 🎯 活动类型

EgoHumans 包含以下活动：

1. **01_tagging**: 抓人游戏
2. **02_lego**: 乐高组装
3. **03_tennis**: 网球
4. **04_basketball**: 篮球
5. **05_volleyball**: 排球
6. **06_badminton**: 羽毛球
7. **07_fencing**: 击剑
8. **08_wrestling**: 摔跤

---

## ⚙️ 未畸变处理说明

**为什么需要未畸变**:
- Aria 眼镜使用鱼眼镜头，原始图像有明显畸变
- 未畸变处理可以获得更标准的图像
- 有助于模型训练和评估

**标定参数**:
- 存储在每个序列的 `calibration.json` 文件中
- 包含相机内参、畸变系数等

---

## 🔄 下一步

准备好图像后，可以：

1. **下载标注**: 按照 [主 README](../README_zh.md) 下载 EgoHumans 标注
2. **创建 WebDataset**: 使用 `create_webdataset.py` 创建训练数据

```bash
# 下载 EgoHumans 训练集标注
python scripts/download.py \
    --save_dir $SAM3D_BODY_ANN_DIR \
    --splits egohumans_train

# 创建 WebDataset
python scripts/create_webdataset.py \
    --annotation_dir $SAM3D_BODY_ANN_DIR/egohumans_train \
    --image_dir $EGOHUMANS_IMG_DIR \
    --webdataset_dir $SAM3D_BODY_WDS_DIR/egohumans_train
```

---

## 🔗 相关链接

- **官方网站**: https://rawalkhirodkar.github.io/egohumans/
- **Google Drive**: https://drive.google.com/drive/folders/1JD963urzuzV_R_6FOVOtlx8UupwUuknR
- **论文**: [EgoHumans: An Egocentric 3D Multi-Human Benchmark](https://arxiv.org/abs/2305.16487)
- **许可证**: 学术研究使用

---

## 💡 提示

- **存储空间**: 需要约 200GB（原始数据 + 未畸变图像）
- **处理时间**: 未畸变处理可能需要几小时，建议后台运行
- **依赖**: 确保安装了 OpenCV 和相关依赖
- **质量检查**: 处理后可以随机查看几张图像，确保未畸变效果良好
