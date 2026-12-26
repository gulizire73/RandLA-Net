# RandLA-Net for Outdoor Point Cloud Semantic Segmentation | 室外点云语义分割

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.6](https://img.shields.io/badge/Python-3.6-green.svg)](https://www.python.org/)
[![TensorFlow 1.15](https://img.shields.io/badge/TensorFlow-1.15-orange.svg)](https://www.tensorflow.org/)

[中文说明](#中文说明) | [English](#english)

---

<a id="中文说明"></a>

## 中文说明

### 项目简介

本项目基于 **RandLA-Net** 实现大规模室外三维点云数据的语义分割（6 类自定义标注，未使用 RGB 颜色特征），参考并改编自官方仓库 [QingyongHu/RandLA-Net](https://github.com/QingyongHu/RandLA-Net)。

### 目录结构

```text
RandLA-Net/
├── README.md
├── LICENSE
├── requirements.txt
├── RandLANet.py                   # RandLA-Net 网络结构
├── main_Semantic3D.py             # 训练与测试主入口
├── tester_Semantic3D.py           # 测试与评估逻辑
├── helper_ply.py                  # PLY 点云读写工具
├── helper_tf_util.py              # TensorFlow 基础算子封装
├── helper_tool.py                 # 配置与通用工具函数
├── utils/
│   ├── data_prepare_semantic3d.py # 原始点云预处理与下采样
│   ├── cpp_wrappers/              # 网格下采样 C++ 扩展
│   ├── nearest_neighbors/         # KNN NanoFLANN Cython 扩展
│   └── meta/                      # 类别名与标注路径配置
└── data/semantic3d/original_data/ # 原始训练与测试点云目录
```

### 环境配置（Linux）

1. 创建并激活 Conda 虚拟环境：

```bash
conda create -n randlanet python=3.6
conda activate randlanet
```

2. 安装 Python 依赖与 CUDA / cuDNN：

```bash
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple --timeout=120
conda install cudatoolkit=11.2 cudnn=8.1 -c conda-forge
```

3. 编译 KNN 与网格下采样 C++/Cython 扩展：

```bash
cd utils/nearest_neighbors
python setup.py install --home="."
cd ../cpp_wrappers/cpp_subsampling
python setup.py build_ext --inplace
cd ../../..
```

> 环境搭建部分参考了 [知乎教程](https://zhuanlan.zhihu.com/p/670690151) 并结合实际实验环境进行了调整。

### 数据格式说明

将原始点云数据放置在 `data/semantic3d/original_data/` 目录下（含 `.labels` 文件的为训练数据，无 `.labels` 文件的为测试数据）：

![数据格式说明](https://github.com/user-attachments/assets/5c7cc67d-deaa-4f0f-a158-057f7d1a802c)

### 快速运行

```bash
# 1. 数据预处理
python utils/data_prepare_semantic3d.py

# 2. 模型训练
python main_Semantic3D.py --mode train --gpu 0

# 3. 模型测试
python main_Semantic3D.py --mode test --gpu 0
```

### 实验配置与结果

#### 点云标注类别
使用 CloudCompare 对室外点云进行人工标注，共划分为以下 6 类（本次实验未使用 RGB 颜色信息）：

![点云标注类别](https://github.com/user-attachments/assets/06ba9de6-a7d5-4ef9-8ce7-60b582d4ea2d)

#### 参数设置

![参数设置1](https://github.com/user-attachments/assets/4e2d350a-9557-45d5-b8a1-54e033ccc636)

![参数设置2](https://github.com/user-attachments/assets/b2804517-b982-4ad0-b6f3-6e019f1fb496)

![参数设置3](https://github.com/user-attachments/assets/51fe0d57-fb4f-480b-9f29-0c2ef341ffd4)

#### 模型分割精度

![分割精度1](https://github.com/user-attachments/assets/c23ac61e-7f03-46bf-9b7a-1ec763adb047)

![分割精度2](https://github.com/user-attachments/assets/163f38f7-e388-463c-bef9-3aa6b66743a6)

---

<a id="english"></a>

## English

### Overview

Outdoor 3D point cloud semantic segmentation using **RandLA-Net** (TensorFlow 1.15), adapted from [QingyongHu/RandLA-Net](https://github.com/QingyongHu/RandLA-Net) for a custom 6-class CloudCompare-annotated outdoor LiDAR dataset (geometry-only, without RGB features).

### Quick Start (Linux)

```bash
# 1. Create environment & install dependencies
conda create -n randlanet python=3.6 && conda activate randlanet
pip install -r requirements.txt
conda install cudatoolkit=11.2 cudnn=8.1 -c conda-forge

# 2. Compile C++/Cython operators
cd utils/nearest_neighbors && python setup.py install --home="."
cd ../cpp_wrappers/cpp_subsampling && python setup.py build_ext --inplace
cd ../../..

# 3. Prepare data, train, and evaluate
python utils/data_prepare_semantic3d.py
python main_Semantic3D.py --mode train --gpu 0
python main_Semantic3D.py --mode test --gpu 0
```

### Acknowledgements

- Official RandLA-Net implementation: [QingyongHu/RandLA-Net](https://github.com/QingyongHu/RandLA-Net)
- Licensed under the [MIT License](LICENSE).
