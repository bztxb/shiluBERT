---
license: apache-2.0
base_model: Jihuai/bert-ancient-chinese
---

# 明实录与清实录多标签分类推理模型

本模型用于对《明实录》和《清实录》文本进行多标签分类推理。基于[Jihuai/bert-ancient-chinese](https://huggingface.co/Jihuai/bert-ancient-chinese)进行任务微调，利用公开语料进行预训练，得到适合实录类型的预训练模型[shiluBERT](https://huggingface.co/bztxb/shiluBERT)。

## 中文说明

### 模型与数据来源

- 训练数据来源：[《朝鲜王朝实录》](https://sillok.history.go.kr)；
- 任务类型：多标签文本分类；
- 训练样本数：约27万。

### 许可与上游署名

本模型采用 [Apache License 2.0](LICENSE)。本项目基于 [Jihuai/bert-ancient-chinese](https://huggingface.co/Jihuai/bert-ancient-chinese)（Apache 2.0）进行进一步预训练及多标签分类微调。上游研究署名：[Pengyu Wang 和 Zhichen Ren（2022）](https://aclanthology.org/2022.lt4hala-1.25/)。

训练数据和其他第三方材料仍适用其各自权利与许可；本次更新不影响此前已有效授予的许可。

### 评估指标

| 指标 | 数值 |
|---|---|
| Sample F1 | 0.7209 |
| Sample Precision | 0.7527 |
| Sample Recall | 0.7306 |
| LRAP | 0.8048 |
| Hamming Loss | 0.0070 |

### 示例使用方法

- 在线体验 Space： [bztxb/shiluInfer](https://huggingface.co/spaces/bztxb/shiluInfer)
![Space 使用示例](用法示例.jpg)

## English Version

This model performs multi-label classification inference on texts of VERITABLE RECORDS of the Ming/Qing DYNASTY. It is fine-tuned from [Jihuai/bert-ancient-chinese](https://huggingface.co/Jihuai/bert-ancient-chinese), and further benefits from pretraining on public corpora to obtain a Shilu-oriented pretrained model, [shiluBERT](https://huggingface.co/bztxb/shiluBERT).

### Model and Data Sources

- Training data source: [VERITABLE RECORDS of the JOSEON DYNASTY](https://sillok.history.go.kr).
- Task type: multi-label text classification.
- Number of training samples: approximately 0.27 million.

### License and Upstream Attribution

This model is released under the [Apache License 2.0](LICENSE). It is further pretrained and fine-tuned for multi-label text classification from [Jihuai/bert-ancient-chinese](https://huggingface.co/Jihuai/bert-ancient-chinese), which is licensed under Apache 2.0. Upstream research credit: [Pengyu Wang and Zhichen Ren (2022)](https://aclanthology.org/2022.lt4hala-1.25/).

Training data and other third-party materials remain subject to their respective rights and licenses. Previously granted licenses are unaffected by this update.

### Evaluation Metrics

| Metric | Value |
|---|---|
| Sample F1 | 0.7209 |
| Sample Precision | 0.7527 |
| Sample Recall | 0.7306 |
| LRAP | 0.8048 |
| Hamming Loss | 0.0070 |

### Example Usage

- Try the online Space: [bztxb/shiluInfer](https://huggingface.co/spaces/bztxb/shiluInfer)
![Space Usage Example](用法示例.jpg)
