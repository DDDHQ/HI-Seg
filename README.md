markdown
# HI-Seg

这是一个整合了SAM和手动分割的数据标注工具。可以实现HI-Seg文章中的交互界面的所有功能。

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub Issues](https://img.shields.io/github/issues/DDDHQ/HI-Seg.svg)](https://github.com/DDDHQ/HI-Seg/issues)


## ✨ 功能

-   **1**: 利用SAM进行交互式分割
-   **2**: 检查、修改SAM或其他AI分割模型的输出结果
-   **3**: 手动分割
-   **4**: 为了众包标注的需要，标注者可以提供每个标注的信心指数，供领域内专家参考

![Fig. 1](figs/Fig1.png)

## 🚀 快速开始
codes文件夹提供了分割工具的代码;
annotation-tool文件夹是打包后的可执行文件.

在运行程序前，确保：
    1. 将您的数据放在data文件夹下，其中image下放入待分割的原始图像(.png), image_embedding下放入SAM的   image encoder输出的原始图像编码(.pt), 如果需要检查/调整/在其他传统深度学习分割工具的辅助下分割，可以将其他模型的输出放入ai_output中。
    2. 图像命名为X.Y格式，X=0, 1, 2, ..., 为图像序号; Y = 0 / 8 / 16分别代表横断、冠状、矢状位图像
    3. 将SAM模型放入SAMckpt中

点击menu.exe启动程序，进入分割方法选择界面
![分割方法选择](figs/menu.png)
![UI主界面](figs/ui-sam.png)
SAM/检查/手动分割的结果分别被储存到 与.exe文件同级的sam_segmentation, refine_segmentation, manual_segmentation文件夹下。其中SAM的分割结果中的prompt.txt还记录了每次提示的提示点坐标和标签。

