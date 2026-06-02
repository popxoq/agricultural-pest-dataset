# 102类农业害虫数据集

> 链接: https://pan.baidu.com/s/1DZIAYJqoTomT9WJEsIrX7Q?pwd=sede 提取码: sede

![效果图](https://i-blog.csdnimg.cn/direct/ec578894a87846a1aa930e6d26ffee46.png)

## 数据集概述

该数据集共包含 **102类农业害虫**，共计 **20000张图像**，已按标准流程划分为 train、val、test 三部分，每张图像均带有对应的 YOLO 格式标注文件，可直接应用于深度学习模型的训练和测试。

### 主要特征

- **类别数量**：共102类，涵盖鳞翅目、鞘翅目、半翅目等不同类群
- **图像数量**：20000张，每类平均约200张，数据分布较均衡
- **数据划分**：训练集 / 验证集 / 测试集
- **标注格式**：YOLO 标准格式（`<class_id> <x_center> <y_center> <width> <height>`）

### 数据集结构

```
├── train
│   ├── images
│   └── labels
├── val
│   ├── images
│   └── labels
├── test
│   ├── images
│   └── labels
```

### 适用场景

1. **智能害虫检测**：利用 YOLOv8、Faster R-CNN 等模型进行实时检测和定位
2. **图像分类研究**：训练 ResNet、ViT、EfficientNet 等分类模型
3. **小目标检测**：害虫通常占比较小，适合研究小目标检测算法
4. **领域迁移学习**：可作为基础数据进行迁移学习或预训练
5. **农业自动化应用**：结合无人机、物联网构建智能监测平台
