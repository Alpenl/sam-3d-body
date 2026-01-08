# SAM-3D-Body 数据集准备指南

本仓库提供用于准备和处理 SAM-3D-Body 所需数据集的设置说明和工具，包括下载标注和创建 WebDataset 归档。

⚠️ **重要提示：** 您需要在 SAM 3D Body [Hugging Face 仓库](https://huggingface.co/datasets/facebook/sam-3d-body-dataset)上**请求访问权限**。获得批准后，您需要通过身份验证才能下载检查点。

⚠️ SAM 3D Body 数据通过 HuggingFace 在全球范围内提供，**但全面制裁的司法管辖区除外**。来自受制裁司法管辖区的请求将被**拒绝**。

## 🧩 环境设置

创建并配置用于数据集准备的 conda 环境：

```bash
conda create --name sam_3d_body_data python=3.9 -y
conda activate sam_3d_body_data
conda install pytorch=2.4.0 torchvision torchaudio pytorch-cuda=11.8 -c pytorch -c nvidia -y
pip install hdbscan pyntcloud==0.3.1 pykalman torchgeometry colour==0.1.5 flask==3.1.1 trimesh==4.7.3
pip install pandas==2.0.3 numpy==1.26 pycolmap==0.3.0 yacs==0.1.8 projectaria-tools==1.3.3 opencv-python==4.7.0.72
pip install datasets huggingface_hub webdataset pycocotools
```

**依赖说明：**
- `pytorch`: 深度学习框架
- `hdbscan`: 聚类算法
- `pyntcloud`: 点云处理
- `pycolmap`: 多视图几何
- `projectaria-tools`: Aria 设备数据处理
- `webdataset`: 高效数据加载
- `huggingface_hub`: 数据集下载

## 📂 图像准备

按照下面链接的各数据集设置指南准备 SAM-3D-Body 所需的数据集图像：

- [3DPW](scripts/3dpw/README_zh.md)
- [AI Challenger](scripts/aic/README_zh.md)
- [COCO](scripts/coco/README_zh.md)
- [EgoExo4D](scripts/egoexo4d/README_zh.md)
- [EgoHumans](scripts/egohumans/README_zh.md)
- [Harmony4D](scripts/harmony4d/README_zh.md)
- [MPII](scripts/mpii/README_zh.md)
- [SA1B](scripts/sa1b/README_zh.md)

每个数据集指南描述了如何下载、解压和组织原始数据以创建 WebDataset。

## ⚙️ 环境变量

设置用于标注下载和 WebDataset 输出目录的环境变量：

```bash
export SAM3D_BODY_ANN_DIR=/path/to/sam3d/body/annotations
export SAM3D_BODY_WDS_DIR=/path/to/sam3d/body/webdatasets
```

**说明：**
- `SAM3D_BODY_ANN_DIR`: 存储从 Hugging Face 下载的标注文件
- `SAM3D_BODY_WDS_DIR`: 存储生成的 WebDataset 文件

## ⬇️ 下载标注

您可以下载 SAM-3D-Body 的所有标注分割或仅下载特定分割。

### 下载所有分割

```bash
python scripts/download.py \
  --save_dir $SAM3D_BODY_ANN_DIR
```

### 下载特定分割

将 `DATA_SPLIT` 替换为所需的分割名称（例如 `coco_train`、`sa1b_train`、`harmony4d_test` 等）：

```bash
python scripts/download.py \
  --save_dir $SAM3D_BODY_ANN_DIR \
  --splits DATA_SPLIT
```

**可用的数据分割：**
- 训练集: `coco_train`, `sa1b_train`, `aic_train`, `mpii_train`, `egohumans_train`, `harmony4d_train`, `egoexo4d_train`
- 验证集: `coco_val`, `3dpw_val`
- 测试集: `3dpw_test`, `harmony4d_test`

## 🗜️ 创建 WebDatasets

将数据集分割转换为 WebDataset 格式，以实现高效的分布式训练和评估。

```bash
python scripts/create_webdataset.py \
    --annotation_dir $SAM3D_BODY_ANN_DIR/DATA_SPLIT \
    --webdataset_dir $SAM3D_BODY_WDS_DIR/DATA_SPLIT \
    --image_dir DATASET_IMG_DIR
```

**参数说明：**

- `--annotation_dir`: 目标分割的标注目录路径（例如 `$SAM3D_BODY_ANN_DIR/coco_train`）
- `--webdataset_dir`: 生成的 WebDataset 文件的输出目录（例如 `$SAM3D_BODY_WDS_DIR/coco_train`）
- `--image_dir`: 数据集对应的图像目录路径（例如 `$COCO_IMG_DIR`）

**示例：**

```bash
# 创建 COCO 训练集 WebDataset
python scripts/create_webdataset.py \
    --annotation_dir $SAM3D_BODY_ANN_DIR/coco_train \
    --webdataset_dir $SAM3D_BODY_WDS_DIR/coco_train \
    --image_dir $COCO_IMG_DIR

# 创建 3DPW 测试集 WebDataset
python scripts/create_webdataset.py \
    --annotation_dir $SAM3D_BODY_ANN_DIR/3dpw_test \
    --webdataset_dir $SAM3D_BODY_WDS_DIR/3dpw_test \
    --image_dir $ThreeDPW_IMG_DIR
```

## 📊 数据集概览

SAM-3D-Body 数据集包含多个公开数据集的高质量 3D 人体标注：

| 数据集 | 类型 | 图像数 | 特点 |
|--------|------|--------|------|
| **COCO** | 通用场景 | ~100K | 多样化的日常场景 |
| **SA1B** | 大规模 | ~1M | 极其多样的姿态和场景 |
| **3DPW** | 室外 | ~50K | 真实室外环境，带 3D GT |
| **EgoExo4D** | 第一人称 | ~200K | 第一人称视角 |
| **EgoHumans** | 第一人称 | ~125K | 多人第一人称交互 |
| **Harmony4D** | 多人交互 | ~40K | 密切的人体交互 |
| **AI Challenger** | 关键点 | ~210K | 丰富的 2D 关键点 |
| **MPII** | 关键点 | ~25K | 经典姿态数据集 |

## 🔍 数据格式

每个标注文件包含以下信息：

- **图像信息**: 文件名、尺寸
- **边界框**: 人体检测框
- **MHR 参数**:
  - `identity_coeffs`: 身份参数（45 维）
  - `model_parameters`: 姿态参数（204 维）
  - `face_expr_coeffs`: 表情参数（72 维）
- **2D 关键点**: 133 个身体关键点
- **相机参数**: 内参和外参

## 💾 存储需求

完整数据集的存储需求估算：

| 组件 | 大小 |
|------|------|
| 所有原始图像 | ~500GB |
| 所有标注文件 | ~10GB |
| 所有 WebDataset | ~600GB |
| **总计** | **~1.1TB** |

## ⚡ 性能优化建议

1. **使用 SSD**: WebDataset 创建过程涉及大量随机读写，SSD 可大幅提升速度
2. **并行处理**: 可以同时创建多个数据集分割
3. **分批下载**: 如果存储空间有限，可以分批下载和处理数据集

## 📝 常见问题

### 1. Hugging Face 认证失败

**问题**: 无法下载标注文件。

**解决方案**:
```bash
huggingface-cli login
# 输入您的 HF token
```

### 2. WebDataset 创建失败

**问题**: 找不到图像文件。

**解决方案**: 检查环境变量和目录结构是否正确：
```bash
echo $COCO_IMG_DIR
ls $COCO_IMG_DIR
```

### 3. 磁盘空间不足

**问题**: 存储空间不够。

**解决方案**:
- 只下载需要的数据集分割
- 处理完成后删除原始压缩包
- 使用外部硬盘

## 🔗 相关资源

- **SAM 3D Body 论文**: [Meta AI Research](https://ai.meta.com/research/publications/sam-3d-body-robust-full-body-human-mesh-recovery/)
- **Hugging Face 数据集**: [facebook/sam-3d-body-dataset](https://huggingface.co/datasets/facebook/sam-3d-body-dataset)
- **MHR 模型**: [facebookresearch/MHR](https://github.com/facebookresearch/MHR)
- **项目主页**: [SAM 3D Blog](https://ai.meta.com/blog/sam-3d/)
