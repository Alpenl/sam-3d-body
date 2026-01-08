# Harmony4D 数据集准备

按照以下步骤为 **[SAM-3D-Body 数据](https://huggingface.co/datasets/facebook/sam-3d-body-dataset)** 准备 **[Harmony4D 数据集](https://jyuntins.github.io/harmony4d/)**。

---

## 📋 数据集简介

**Harmony4D** 是一个专注于密切人体交互的 4D（3D + 时间）人体数据集，包含高质量的多人 3D 姿态标注。

- **特点**: 密切交互、多人、4D 捕获、高精度标注
- **用途**: 训练集和测试集
- **数据量**: ~40,000 帧

---

## 🔧 准备步骤

### 1. 设置环境变量

设置以下环境变量以简化目录引用：

```bash
export HARMONY4D_DATA_DIR=/path/to/harmony4d/dataset
export HARMONY4D_IMG_DIR=/path/to/harmony4d/undistorted/images
```

**说明**:
- `HARMONY4D_DATA_DIR`: 存储原始 Harmony4D 数据（包含畸变图像）
- `HARMONY4D_IMG_DIR`: 存储未畸变处理后的图像

### 2. 下载数据集

从 🔗 [Harmony4D Hugging Face](https://huggingface.co/datasets/Jyun-Ting/Harmony4D/tree/main) 下载所有文件。

**下载步骤**:

```bash
# 安装 Hugging Face CLI（如果还没安装）
pip install huggingface_hub

# 下载数据集
huggingface-cli download Jyun-Ting/Harmony4D --repo-type dataset --local-dir $HARMONY4D_DATA_DIR
```

**或手动下载**:
1. 访问 Hugging Face 链接
2. 下载 `train` 和 `test` 目录
3. 解压到 `$HARMONY4D_DATA_DIR`

**下载大小**: 约 ~80GB

### 3. 验证原始数据目录结构

下载后，`$HARMONY4D_DATA_DIR` 应遵循以下结构：

```plaintext
$HARMONY4D_DATA_DIR
├── test
│   ├── 01_hugging
│   │   └── 002_hugging
│   │       ├── aria01
│   │       │   ├── rgb
│   │       │   └── calibration.json
│   │       ├── aria02
│   │       └── ...
│   ├── 03_grappling2
│   │   ├── 025_grappling2
│   │   │   ├── aria01
│   │   │   └── ...
│   │   └── ...
│   └── ...
└── train
    ├── 01_hugging
    │   └── 001_hugging
    │       ├── aria01
    │       ├── aria02
    │       └── ...
    ├── 02_grappling
    │   ├── 001_grappling
    │   └── ...
    └── ...
```

**目录说明**:
- `train/`: 训练集
- `test/`: 测试集
- 第一层: 活动类型
- 第二层: 具体活动实例
- 第三层: Aria 眼镜设备
- `rgb/`: 原始畸变图像
- `calibration.json`: 相机标定参数

### 4. 运行未畸变脚本

使用提供的脚本对 Harmony4D 图像进行未畸变处理：

```bash
python scripts/harmony4d/undistort_harmony4d.py \
    --src_dir $HARMONY4D_DATA_DIR \
    --dst_dir $HARMONY4D_IMG_DIR
```

**脚本功能**:
- 自动处理训练集和测试集
- 读取相机标定参数
- 对所有图像进行未畸变处理
- 保持原有目录结构

**处理时间**: 取决于 CPU 性能，可能需要 1-2 小时

**进度监控**:
```bash
# 查看处理进度
watch -n 5 "find $HARMONY4D_IMG_DIR -name '*.jpg' | wc -l"

# 查看处理日志
tail -f undistort.log  # 如果脚本输出日志
```

### 5. 验证未畸变图像目录结构

`$HARMONY4D_IMG_DIR` 应遵循以下目录结构：

```plaintext
$HARMONY4D_IMG_DIR
├── test
│   ├── 01_hugging
│   │   └── 002_hugging
│   │       ├── aria01
│   │       │   ├── frame_00000.jpg
│   │       │   ├── frame_00001.jpg
│   │       │   └── ...
│   │       ├── aria02
│   │       └── ...
│   ├── 03_grappling2
│   │   ├── 025_grappling2
│   │   └── ...
│   └── ...
└── train
    ├── 01_hugging
    │   └── 001_hugging
    │       ├── aria01
    │       ├── aria02
    │       └── ...
    ├── 02_grappling
    │   ├── 001_grappling
    │   └── ...
    └── ...
```

---

## ✅ 验证安装

检查数据准备是否成功：

```bash
# 查看目录结构
tree -L 3 $HARMONY4D_IMG_DIR

# 统计训练集图像数
find $HARMONY4D_IMG_DIR/train -name "*.jpg" | wc -l

# 统计测试集图像数
find $HARMONY4D_IMG_DIR/test -name "*.jpg" | wc -l

# 查看某个序列
ls $HARMONY4D_IMG_DIR/train/01_hugging/001_hugging/aria01 | head -10
```

应该看到：
- 训练集约 30,000 张图像
- 测试集约 10,000 张图像

---

## 📊 数据统计

- **训练集帧数**: ~30,000
- **测试集帧数**: ~10,000
- **总帧数**: ~40,000
- **图像分辨率**: 1408×1408（未畸变后）
- **相机数**: 每个场景 2-4 个 Aria 设备
- **交互类型**: 拥抱、摔跤、舞蹈等密切接触活动

---

## 🎯 活动类型

Harmony4D 包含以下密切交互活动：

1. **01_hugging**: 拥抱
2. **02_grappling**: 扭打/摔跤
3. **03_grappling2**: 扭打变体
4. **04_dancing**: 舞蹈
5. **05_handshake**: 握手
6. **06_carrying**: 搬运/扶持

每种活动都包含多个实例，捕获不同的交互方式和视角。

---

## ⚙️ 未畸变处理说明

**为什么需要未畸变**:
- Aria 眼镜使用鱼眼镜头，图像边缘有明显畸变
- 未畸变处理提供更标准的透视图像
- 便于模型训练和准确的 3D 重建

**标定信息**:
- 每个序列包含 `calibration.json`
- 包含相机内参矩阵和畸变系数
- 支持多种畸变模型

---

## 🔄 下一步

准备好图像后，可以：

1. **下载标注**: 按照 [主 README](../README_zh.md) 下载 Harmony4D 标注
2. **创建 WebDataset**: 使用 `create_webdataset.py` 创建训练数据

```bash
# 下载 Harmony4D 训练集标注
python scripts/download.py \
    --save_dir $SAM3D_BODY_ANN_DIR \
    --splits harmony4d_train

# 下载 Harmony4D 测试集标注
python scripts/download.py \
    --save_dir $SAM3D_BODY_ANN_DIR \
    --splits harmony4d_test

# 创建训练集 WebDataset
python scripts/create_webdataset.py \
    --annotation_dir $SAM3D_BODY_ANN_DIR/harmony4d_train \
    --image_dir $HARMONY4D_IMG_DIR \
    --webdataset_dir $SAM3D_BODY_WDS_DIR/harmony4d_train

# 创建测试集 WebDataset
python scripts/create_webdataset.py \
    --annotation_dir $SAM3D_BODY_ANN_DIR/harmony4d_test \
    --image_dir $HARMONY4D_IMG_DIR \
    --webdataset_dir $SAM3D_BODY_WDS_DIR/harmony4d_test
```

---

## 🔗 相关链接

- **官方网站**: https://jyuntins.github.io/harmony4d/
- **Hugging Face**: https://huggingface.co/datasets/Jyun-Ting/Harmony4D
- **论文**: [Harmony4D: A Video Dataset for In-The-Wild Close Human Interactions](https://arxiv.org/abs/2312.00820)
- **代码**: https://github.com/jyuntins/harmony4d

---

## 💡 提示

- **存储空间**: 需要约 160GB（原始数据 + 未畸变图像）
- **下载速度**: Hugging Face 中国用户可能需要使用镜像或代理
- **处理优化**: 可以修改未畸变脚本支持多进程加速
- **测试集**: Harmony4D 测试集用于评估密切交互场景的性能
- **特殊性**: 这是唯一专注于密切人体交互的数据集，对多人场景很有价值
