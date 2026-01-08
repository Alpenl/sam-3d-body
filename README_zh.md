# SAM 3D

SAM 3D Body 是 SAM 3D 的一部分，这是一对用于物体和人体网格重建的模型。如果您正在寻找 SAM 3D Objects，[请点击这里](https://github.com/facebookresearch/sam-3d-objects)。

# SAM 3D Body：鲁棒的全身人体网格重建

<p align="left">
<a href="https://ai.meta.com/research/publications/sam-3d-body-robust-full-body-human-mesh-recovery/"><img src='https://img.shields.io/badge/Meta_AI-论文-4A90E2?logo=meta&logoColor=white' alt='Paper'></a>
<a href="https://ai.meta.com/blog/sam-3d/"><img src='https://img.shields.io/badge/项目页面-博客-9B72F0?logo=googledocs&logoColor=white' alt='Blog'></a>
<a href="https://huggingface.co/datasets/facebook/sam-3d-body-dataset"><img src='https://img.shields.io/badge/🤗_Hugging_Face-数据集-F59500?logoColor=white' alt='Dataset'></a>
<a href="https://www.aidemos.meta.com/segment-anything/editor/convert-body-to-3d"><img src='https://img.shields.io/badge/🤸_演示-在线体验-E85D5D?logoColor=white' alt='Live Demo'></a>
</p>

[Xitong Yang](https://scholar.google.com/citations?user=k0qC-7AAAAAJ&hl=en)\*, [Devansh Kukreja](https://www.linkedin.com/in/devanshkukreja)\*, [Don Pinkus](https://www.linkedin.com/in/don-pinkus-9140702a)\*, [Anushka Sagar](https://www.linkedin.com/in/anushkasagar), [Taosha Fan](https://scholar.google.com/citations?user=3PJeg1wAAAAJ&hl=en), [Jinhyung Park](https://jindapark.github.io/)⚬, [Soyong Shin](https://yohanshin.github.io/)⚬, [Jinkun Cao](https://www.jinkuncao.com/), [Jiawei Liu](https://jia-wei-liu.github.io/), [Nicolas Ugrinovic](https://www.iri.upc.edu/people/nugrinovic/), [Matt Feiszli](https://scholar.google.com/citations?user=A-wA73gAAAAJ&hl=en&oi=ao)†, [Jitendra Malik](https://people.eecs.berkeley.edu/~malik/)†, [Piotr Dollar](https://pdollar.github.io/)†, [Kris Kitani](https://kriskitani.github.io/)†

***Meta 超级智能实验室***

*核心贡献者，⚬实习生，†项目负责人

## 概述

![SAM 3D Body 模型架构](assets/model_diagram.png?raw=true)

**SAM 3D Body (3DB)** 是一个可提示的单图全身 3D 人体网格重建 (HMR) 模型。我们的方法展示了最先进的性能，在各种真实场景条件下具有强大的泛化能力和稳定的准确性。3DB 基于 [Momentum Human Rig](https://github.com/facebookresearch/MHR) (MHR) 估计人体的身体、脚部和手部姿态，MHR 是一种新的参数化网格表示，将骨骼结构和表面形状解耦，以提高准确性和可解释性。

### 主要特性

- **可提示推理**：支持辅助提示，包括 2D 关键点和掩码，支持类似 SAM 系列模型的用户引导推理
- **全身重建**：精确估计身体、脚部和手部的姿态
- **高质量标注**：基于多阶段标注流程训练，使用可微优化、多视图几何、密集关键点检测和数据引擎
- **强大泛化能力**：在常见和罕见姿态以及各种视角下都能保持准确性
- **MHR 集成**：采用 Momentum Human Rig 参数化表示，提供更好的准确性和可解释性
- **PyTorch 支持**：GPU 加速推理，支持实时应用

3DB 采用编码器-解码器架构，在覆盖常见和罕见姿态的高质量标注数据上进行训练。

## 定性结果

<table>
<thead>
<tr>
<th align="center">输入</th>
<th align="center"><strong>SAM 3D Body</strong></th>
<th align="center">CameraHMR</th>
<th align="center">NLF</th>
<th align="center">HMR2.0b</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center"><img src="assets/qualitative_comparisons/sample1/input_bbox.png" alt="Sample 1 Input" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample1/SAM 3D Body.png" alt="Sample 1 - SAM 3D Body" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample1/camerahmr.png" alt="Sample 1 - CameraHMR" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample1/nlf.png" alt="Sample 1 - NLF" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample1/4dhumans.png" alt="Sample 1 - 4DHumans (HMR2.0b)" width="160"></td>
</tr>
<tr>
<td align="center"><img src="assets/qualitative_comparisons/sample2/input_bbox.png" alt="Sample 2 Input" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample2/SAM 3D Body.png" alt="Sample 2 - SAM 3D Body" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample2/camerahmr.png" alt="Sample 2 - CameraHMR" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample2/nlf.png" alt="Sample 2 - NLF" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample2/4dhumans.png" alt="Sample 2 - 4DHumans (HMR2.0b)" width="160"></td>
</tr>
<tr>
<td align="center"><img src="assets/qualitative_comparisons/sample3/input_bbox.png" alt="Sample 3 Input" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample3/SAM 3D Body.png" alt="Sample 3 - SAM 3D Body" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample3/camerahmr.png" alt="Sample 3 - CameraHMR" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample3/nlf.png" alt="Sample 3 - NLF" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample3/4dhumans.png" alt="Sample 3 - 4DHumans (HMR2.0b)" width="160"></td>
</tr>
<tr>
<td align="center"><img src="assets/qualitative_comparisons/sample4/input_bbox.png" alt="Sample 4 Input" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample4/SAM 3D Body.png" alt="Sample 4 - SAM 3D Body" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample4/camerahmr.png" alt="Sample 4 - CameraHMR" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample4/nlf.png" alt="Sample 4 - NLF" width="160"></td>
<td align="center"><img src="assets/qualitative_comparisons/sample4/4dhumans.png" alt="Sample 4 - 4DHumans (HMR2.0b)" width="160"></td>
</tr>
</tbody>
</table>

*SAM 3D Body 展示了卓越的重建质量，与现有方法相比，具有更准确的姿态估计、更好的形状恢复，以及对遮挡和具有挑战性视角的改进处理能力。*

## 最新更新

**2025/11/19** -- 模型检查点发布，数据集公开，网页演示和论文已发布！

## 安装

详见 [INSTALL.md](INSTALL.md) 了解 Python 环境设置和模型检查点访问说明。

### 快速安装

```bash
# 创建并激活环境
conda create -n sam_3d_body python=3.11 -y
conda activate sam_3d_body

# 安装 PyTorch（请参考官方说明）
# https://pytorch.org/get-started/locally/

# 安装依赖
pip install pytorch-lightning pyrender opencv-python yacs scikit-image einops timm dill pandas rich hydra-core hydra-submitit-launcher hydra-colorlog pyrootutils webdataset chump networkx==3.2.1 roma joblib seaborn wandb appdirs appnope ffmpeg cython jsonlines pytest xtcocotools loguru optree fvcore black pycocotools tensorboard huggingface_hub

# 安装 Detectron2
pip install 'git+https://github.com/facebookresearch/detectron2.git@a1ce2f9' --no-build-isolation --no-deps
```

### 获取模型检查点

我们在 Hugging Face 上托管模型检查点。**可用模型：**
- [`facebook/sam-3d-body-dinov3`](https://huggingface.co/facebook/sam-3d-body-dinov3)
- [`facebook/sam-3d-body-vith`](https://huggingface.co/facebook/sam-3d-body-vith)

⚠️ 请注意，您需要在上述 SAM 3D Body Hugging Face 仓库上**请求访问权限**。获得批准后，您需要通过身份验证才能下载检查点。

## 快速开始

### 运行演示

3DB 可以从单张图像重建 3D 全身人体网格，可选地使用关键点/掩码提示和/或手部解码器的手部细化。

```bash
# 从 HuggingFace 下载模型
hf download facebook/sam-3d-body-dinov3 --local-dir checkpoints/sam-3d-body-dinov3

# 使用默认 ViTdet 检测器和 MoGe2 FOV 模型运行演示脚本
python demo.py \
    --image_folder <图片路径> \
    --output_folder <输出路径> \
    --checkpoint_path ./checkpoints/sam-3d-body-dinov3/model.ckpt \
    --mhr_path ./checkpoints/sam-3d-body-dinov3/assets/mhr_model.pt

# 使用 SAM3 作为检测器，与 SAM3D 在线演示对齐
python demo.py \
    --image_folder <图片路径> \
    --output_folder <输出路径> \
    --checkpoint_path ./checkpoints/sam-3d-body-dinov3/model.ckpt \
    --mhr_path ./checkpoints/sam-3d-body-dinov3/assets/mhr_model.pt \
    --detector_name sam3
```

### 基本用法

您也可以使用以下代码直接从 [Hugging Face](https://huggingface.co/facebook) 加载模型：

```python
import cv2
import numpy as np
from notebook.utils import setup_sam_3d_body
from tools.vis_utils import visualize_sample_together

# 设置估计器
estimator = setup_sam_3d_body(hf_repo_id="facebook/sam-3d-body-dinov3")

# 加载和处理图像
img_bgr = cv2.imread("path/to/image.jpg")
outputs = estimator.process_one_image(cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB))

# 可视化并保存结果
rend_img = visualize_sample_together(img_bgr, outputs, estimator.faces)
cv2.imwrite("output.jpg", rend_img.astype(np.uint8))
```

完整的可视化演示请参见 [notebook/demo_human.ipynb](notebook/demo_human.ipynb)。

## 模型描述

### SAM 3D Body 检查点

下表显示了 2025 年 11 月 19 日发布的 SAM 3D Body 检查点的性能：

|      **骨干网络（大小）**       | **3DPW (MPJPE)** |    **EMDB (MPJPE)**     | **RICH (PVE)** | **COCO (PCK@.05)** |  **LSPET (PCK@.05)** | **Freihand (PA-MPJPE)**
| :------------------: | :----------: | :--------------------: | :-----------------: | :----------------: | :----------------: | :----------------: |
|  DINOv3-H+ (840M) <br /> ([配置](https://huggingface.co/facebook/sam-3d-body-dinov3/blob/main/model_config.yaml), [检查点](https://huggingface.co/facebook/sam-3d-body-dinov3/blob/main/model.ckpt))   |      54.8      |          61.7         |       60.3        |       86.5        | 68.0 | 5.5
|   ViT-H  (631M) <br /> ([配置](https://huggingface.co/facebook/sam-3d-body-vith/blob/main/model_config.yaml), [检查点](https://huggingface.co/facebook/sam-3d-body-vith/blob/main/model.ckpt))    |     54.8   |         62.9         |       61.7        |        86.8       | 68.9 |  5.5

## SAM 3D Body 数据集

SAM 3D Body 数据集在 [Hugging Face](https://huggingface.co/datasets/facebook/sam-3d-body-dataset) 上发布。请按照[说明](./data/README.md)下载和处理数据。

## 项目结构

```
sam-3d-body/
├── assets/                          # 模型资源和示例图片
│   └── model_diagram.png            # 模型架构图
├── checkpoints/                     # 模型检查点（下载后）
├── data/                            # 数据集脚本和处理
│   ├── README.md                    # 数据处理说明
│   └── scripts/                     # 各数据集处理脚本
├── demo.py                          # 基础演示脚本
├── notebook/                        # Jupyter 演示笔记本
│   ├── demo_human.ipynb             # 人体重建演示
│   └── utils.py                     # 笔记本工具函数
├── sam_3d_body/                     # 主要代码包
│   ├── __init__.py
│   ├── build_models.py              # 模型构建
│   └── sam_3d_body_estimator.py     # 估计器实现
├── tools/                           # 辅助工具
│   ├── build_detector.py            # 检测器构建
│   ├── build_fov_estimator.py       # FOV 估计器构建
│   ├── build_sam.py                 # SAM 构建
│   └── vis_utils.py                 # 可视化工具
├── INSTALL.md                       # 安装说明
├── README.md                        # 英文文档
├── README_zh.md                     # 中文文档（本文件）
├── CONTRIBUTING.md                  # 贡献指南
└── CODE_OF_CONDUCT.md               # 行为准则
```

## SAM 3D Objects

[SAM 3D Objects](https://github.com/facebookresearch/sam-3d-objects) 是一个基础模型，可以从单张图像重建完整的 3D 形状几何、纹理和布局。

为了结合 **SAM 3D Objects** 和 **SAM 3D Body** 的优势，我们提供了一个示例笔记本，演示如何组合两个模型的结果，使它们在同一参考框架中对齐。查看[这里](https://github.com/facebookresearch/sam-3d-objects/blob/main/notebook/demo_3db_mesh_alignment.ipynb)。

## 引用

如果您在研究中使用 SAM 3D Body 或 SAM 3D Body 数据集，请使用以下 BibTeX 条目：

```bibtex
@article{yang2025sam3dbody,
  title={SAM 3D Body: Robust Full-Body Human Mesh Recovery},
  author={Yang, Xitong and Kukreja, Devansh and Pinkus, Don and Sagar, Anushka and Fan, Taosha and Park, Jinhyung and Shin, Soyong and Cao, Jinkun and Liu, Jiawei and Ugrinovic, Nicolas and Feiszli, Matt and Malik, Jitendra and Dollar, Piotr and Kitani, Kris},
  journal={arXiv preprint; identifier to be added},
  year={2025}
}
```

## 许可证

SAM 3D Body 模型检查点和代码根据 [SAM 许可证](./LICENSE) 授权。

## 贡献

请参阅[贡献指南](CONTRIBUTING.md)和[行为准则](CODE_OF_CONDUCT.md)。

## 贡献者

SAM 3D Body 项目得益于众多贡献者的帮助：
Vivian Lee, George Orlin, Nikhila Ravi, Andrew Westbury, Jyun-Ting Song, Zejia Weng, Xizi Zhang, Yuting Ye, Federica Bogo, Ronald Mallet, Ahmed Osman, Rawal Khirodkar, Javier Romero, Carsten Stoll, Jean-Charles Bazin, Sofien Bouaziz, Yuan Dong, Su Zhaoen, Fabian Prada, Alexander Richard, Michael Zollhoefer, Roman Rädle, Sasha Mitts, Michelle Chan, Yael Yungster, Azita Shokrpour, Helen Klein, Mallika Malhotra, Ida Cheng, Eva Galper.

## 相关链接

- **MHR (Momentum Human Rig)**: [https://github.com/facebookresearch/MHR](https://github.com/facebookresearch/MHR) - SAM 3D Body 使用的参数化人体模型
- **SAM 3D Objects**: [https://github.com/facebookresearch/sam-3d-objects](https://github.com/facebookresearch/sam-3d-objects) - 物体 3D 重建的配套模型
