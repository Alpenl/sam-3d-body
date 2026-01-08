# SAM 3D Body 安装指南

## 设置 Python 环境

### 1. 创建并激活环境

```bash
conda create -n sam_3d_body python=3.11 -y
conda activate sam_3d_body
```

### 2. 安装 PyTorch

请按照 [PyTorch 官方说明](https://pytorch.org/get-started/locally/) 安装 PyTorch。

**推荐配置：**
```bash
# CUDA 11.8 示例
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118

# CUDA 12.1 示例
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121

# CPU 版本（仅用于测试，不推荐用于实际使用）
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu
```

### 3. 安装 Python 依赖

```bash
pip install pytorch-lightning pyrender opencv-python yacs scikit-image einops timm dill pandas rich hydra-core hydra-submitit-launcher hydra-colorlog pyrootutils webdataset chump networkx==3.2.1 roma joblib seaborn wandb appdirs appnope ffmpeg cython jsonlines pytest xtcocotools loguru optree fvcore black pycocotools tensorboard huggingface_hub
```

**依赖包说明：**
- `pytorch-lightning`: 深度学习训练框架
- `pyrender`: 3D 渲染库
- `opencv-python`: 图像处理
- `timm`: 视觉模型库
- `hydra-core`: 配置管理
- `webdataset`: 大规模数据集处理
- `huggingface_hub`: 模型下载和管理

### 4. 安装 Detectron2

```bash
pip install 'git+https://github.com/facebookresearch/detectron2.git@a1ce2f9' --no-build-isolation --no-deps
```

**注意事项：**
- Detectron2 用于人体检测
- 需要先安装 PyTorch 才能成功安装
- 使用 `--no-build-isolation --no-deps` 标志以确保兼容性

### 5. 安装 MoGe（可选）

```bash
pip install git+https://github.com/microsoft/MoGe.git
```

**用途：**
MoGe 用于单目几何估计和视场角 (FOV) 估计，可以提高 3D 重建的准确性。

### 6. 安装 SAM3（可选）

```bash
# 这是 SAM3 的最小化安装，仅支持推理
git clone https://github.com/facebookresearch/sam3.git
cd sam3
pip install -e .
pip install decord psutil
```

**用途：**
- SAM3 可作为高质量的人体检测器
- 与 SAM3D 在线演示对齐时需要
- `decord`: 视频解码库
- `psutil`: 系统和进程工具

## 获取模型检查点

我们在 Hugging Face 上托管模型检查点。**可用模型：**
- [`facebook/sam-3d-body-dinov3`](https://huggingface.co/facebook/sam-3d-body-dinov3) - DINOv3-H+ 骨干网络 (840M 参数)
- [`facebook/sam-3d-body-vith`](https://huggingface.co/facebook/sam-3d-body-vith) - ViT-H 骨干网络 (631M 参数)

### 访问权限

⚠️ **重要提示：** 您需要在上述 SAM 3D Body Hugging Face 仓库上**请求访问权限**。获得批准后，您需要通过身份验证才能下载检查点。

⚠️ SAM 3D Body 通过 HuggingFace 在全球范围内提供，**但全面制裁的司法管辖区除外**。来自受制裁司法管辖区的请求将被**拒绝**。

### 下载模型

#### 方法 1：使用 Hugging Face CLI（推荐）

```bash
# 首先登录 Hugging Face（需要访问令牌）
huggingface-cli login

# 下载 DINOv3 模型
huggingface-cli download facebook/sam-3d-body-dinov3 --local-dir checkpoints/sam-3d-body-dinov3

# 或下载 ViT-H 模型
huggingface-cli download facebook/sam-3d-body-vith --local-dir checkpoints/sam-3d-body-vith
```

#### 方法 2：在代码中使用（自动下载）

```python
from notebook.utils import setup_sam_3d_body

# 首次运行时会自动下载模型（需要 HF 认证）
estimator = setup_sam_3d_body(hf_repo_id="facebook/sam-3d-body-dinov3")
```

## 验证安装

运行以下命令验证安装是否成功：

```bash
# 下载模型
huggingface-cli download facebook/sam-3d-body-dinov3 --local-dir checkpoints/sam-3d-body-dinov3

# 运行演示脚本
python demo.py \
    --image_folder assets/qualitative_comparisons/sample1/ \
    --output_folder outputs/ \
    --checkpoint_path checkpoints/sam-3d-body-dinov3/model.ckpt \
    --mhr_path checkpoints/sam-3d-body-dinov3/assets/mhr_model.pt
```

如果一切正常，您应该在 `outputs/` 目录中看到生成的 3D 人体网格可视化结果。

## 常见问题

### 1. PyTorch 版本不兼容

**问题：** 安装 Detectron2 时出现 PyTorch 版本错误。

**解决方案：** 确保先安装 PyTorch，再安装 Detectron2。检查 CUDA 版本是否匹配。

### 2. Hugging Face 认证失败

**问题：** 无法下载模型检查点。

**解决方案：**
```bash
# 使用访问令牌登录（从 https://huggingface.co/settings/tokens 获取）
huggingface-cli login
```

### 3. 内存不足

**问题：** GPU 内存不足。

**解决方案：**
- 使用较小的模型（ViT-H 而非 DINOv3）
- 减小批处理大小
- 使用较低分辨率的输入图像

### 4. pyrender 显示问题

**问题：** 无法显示 3D 渲染结果。

**解决方案（Linux 无头服务器）：**
```bash
# 安装 OSMesa（软件渲染）
conda install -c conda-forge osmesa
export PYOPENGL_PLATFORM=osmesa
```

## 系统要求

**最低要求：**
- Python >= 3.11
- CUDA >= 11.8（用于 GPU 加速）
- GPU 内存 >= 8GB（推荐 16GB+）
- RAM >= 16GB

**推荐配置：**
- Python 3.11
- CUDA 12.1
- GPU: NVIDIA RTX 3090 或更高
- GPU 内存: 24GB
- RAM: 32GB

## 下一步

安装完成后，请参阅：
- [README_zh.md](README_zh.md) - 项目概述和快速开始
- [demo.py](demo.py) - 基础使用示例
- [notebook/demo_human.ipynb](notebook/demo_human.ipynb) - 交互式演示
