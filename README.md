# 中文商品评论情感三分类（第十二组）

《人工智能基础》课程项目：面向中文商品评论的负面 / 中性 / 正面三分类，包含四类方法（情感词典规则、TF-IDF + 逻辑回归、TextCNN、BERT 微调）的数据集与训练好的模型参数。

- 组编号：第十二组
- 组成员：艾雨婷 2024110401、黄曼松 2023110312

## 目录

- `数据集/`：原始数据、清洗与 8:1:1 分层划分结果及说明
- `模型/`：训练好的 BERT 微调参数、TextCNN 参数、词表及 `运行环境配置说明.md`

## 克隆

模型权重含超过 100 MB 的文件，使用 Git LFS：

```bash
git lfs install
git clone https://github.com/a-yt/chinese-review-sentiment.git
```
