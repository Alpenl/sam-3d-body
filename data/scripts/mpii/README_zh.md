# MPII 数据集准备

按照以下步骤为 **[SAM-3D-Body 数据](https://huggingface.co/datasets/facebook/sam-3d-body-dataset)** 准备 **[MPII 数据集](https://www.mpi-inf.mpg.de/departments/computer-vision-and-machine-learning/software-and-datasets/mpii-human-pose-dataset)**。

---

## 📋 数据集简介

**MPII Human Pose Dataset** 是一个经典的 2D 人体姿态估计数据集，广泛用于姿态估计研究。

- **特点**: 经典基准、多样化姿态、详细的 2D 关键点标注
- **用途**: 训练集，提供丰富的 2D 姿态标注
- **数据量**: ~25,000 图像

---

## 🔧 准备步骤

### 1. 设置环境变量

设置以下环境变量以简化目录引用：

```bash
export MPII_IMG_DIR=/path/to/mpii/images
```

**说明**: `MPII_IMG_DIR` 是存储 MPII 图像的目录。

### 2. 下载并解压 MPII 数据集

运行以下命令自动下载和解压：

```bash
# 创建目录
mkdir -p $MPII_IMG_DIR

# 下载数据集
wget https://datasets.d2.mpi-inf.mpg.de/andriluka14cvpr/mpii_human_pose_v1.tar.gz

# 解压到目标目录
tar zxvf mpii_human_pose_v1.tar.gz -C $MPII_IMG_DIR

# 删除压缩包（可选）
rm mpii_human_pose_v1.tar.gz
```

**下载大小**: 约 ~12GB

**注意**:
- 下载可能需要一些时间
- 如果下载中断，可以使用 `wget -c` 断点续传

### 3. 验证目录结构

`$MPII_IMG_DIR` 应遵循以下目录结构：

```plaintext
$MPII_IMG_DIR
└── images
    ├── 000001163.jpg
    ├── 000003072.jpg
    ├── 000004812.jpg
    └── ...
```

**目录说明**:
- `images/`: 包含所有图像文件
- 文件名为 9 位数字编号（例如 `000001163.jpg`）
- 总计约 25,000 张图像

---

## ✅ 验证安装

检查下载和解压是否成功：

```bash
# 查看目录结构
ls $MPII_IMG_DIR

# 查看 images 目录
ls $MPII_IMG_DIR/images | head -10

# 统计图像数量
ls $MPII_IMG_DIR/images/*.jpg | wc -l

# 查看文件大小
du -sh $MPII_IMG_DIR
```

应该看到：
- `images/` 目录包含约 25,000 张 JPG 图像
- 总大小约 12GB

---

## 📊 数据统计

- **图像数**: ~25,000
- **人体实例**: ~40,000
- **图像分辨率**: 不固定（通常 300-800 像素）
- **场景类型**: 日常活动、运动、娱乐等
- **标注**: 16 个身体关键点

---

## 🎯 MPII 关键点定义

MPII 使用 16 个身体关键点：

1-2. 左/右脚踝
3-4. 左/右膝
5-6. 左/右髋
7-8. 左/右腕
9-10. 左/右肘
11-12. 左/右肩
13. 颈部
14. 头顶
15-16. 左/右骨盆

**关键点编号**:
```
      14(头顶)
         |
      13(颈部)
      /    \
  11,12(肩)
    /  \
  9,10(肘)
    /  \
  7,8(腕)
    |  |
  5,6(髋)
    |  |
  3,4(膝)
    |  |
  1,2(踝)
```

---

## 🔍 数据集特点

**优势**:
- 经典基准数据集，广泛使用
- 高质量的 2D 关键点标注
- 包含多样化的日常活动和姿态

**活动类型**:
- 运动: 足球、网球、滑板等
- 日常: 走路、坐、站等
- 娱乐: 跳舞、玩耍等

---

## 🔄 下一步

准备好图像后，可以：

1. **下载标注**: 按照 [主 README](../README_zh.md) 下载 MPII 标注
2. **创建 WebDataset**: 使用 `create_webdataset.py` 创建训练数据

```bash
# 下载 MPII 训练集标注
python scripts/download.py \
    --save_dir $SAM3D_BODY_ANN_DIR \
    --splits mpii_train

# 创建 WebDataset
python scripts/create_webdataset.py \
    --annotation_dir $SAM3D_BODY_ANN_DIR/mpii_train \
    --image_dir $MPII_IMG_DIR \
    --webdataset_dir $SAM3D_BODY_WDS_DIR/mpii_train
```

---

## 🚀 快速下载（可选）

如果官方服务器速度慢，可以尝试其他镜像：

```bash
# 使用 wget 的镜像功能
wget --mirror https://datasets.d2.mpi-inf.mpg.de/andriluka14cvpr/mpii_human_pose_v1.tar.gz

# 或使用 aria2c 多线程下载（更快）
aria2c -x 16 https://datasets.d2.mpi-inf.mpg.de/andriluka14cvpr/mpii_human_pose_v1.tar.gz
```

---

## 📄 原始标注格式

MPII 原始数据集还包含标注文件：

- `mpii_human_pose_v1_u12_1.mat`: MATLAB 格式标注
- 包含关键点坐标、可见性、边界框等信息

**注意**: SAM 3D Body 使用自己的标注格式，您不需要单独处理原始标注文件。

---

## 🔗 相关链接

- **官方网站**: https://human-pose.mpi-inf.mpg.de/
- **下载页面**: https://www.mpi-inf.mpg.de/departments/computer-vision-and-machine-learning/software-and-datasets/mpii-human-pose-dataset
- **论文**: [2D Human Pose Estimation: New Benchmark and State of the Art Analysis](https://arxiv.org/abs/1312.5729)
- **评估服务器**: https://human-pose.mpi-inf.mpg.de/#evaluation

---

## 💡 提示

- **许可证**: 仅用于学术研究
- **引用**: 使用数据集请引用原始论文
- **基准**: MPII 是 2D 姿态估计的重要基准，结果可与其他方法比较
- **兼容性**: 该数据集与许多现代姿态估计框架兼容
