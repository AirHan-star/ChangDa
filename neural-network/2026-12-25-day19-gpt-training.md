# 实际 Day 19 — GPT 训练原理与损失计算

学习时间：2026-12-25。补归档：2026-12-28。

## 1. 训练数据与自监督学习

自监督学习（Self-Supervised Learning）能够从文本本身构造输入和标签。对连续 Token ID 序列：

```python
import torch

tokens = torch.tensor([3, 7, 2, 9, 6, 4])  # 原始Token ID序列
X = tokens[:-1]  # 输入：除最后一个元素
y = tokens[1:]   # 标签：除第一个元素，向后错开一位
```

X = [3, 7, 2, 9, 6]，y = [7, 2, 9, 6, 4]。每个位置的训练目标是下一个 Token，因果掩码阻止模型看到未来目标。在训练阶段可以一次前向传播并行计算所有位置的预测。

语法复习：Python 切片 start:end 左闭右开；-1 表示倒数第一个元素；torch.tensor 创建张量。

## 2. Logits、维度与交叉熵

设 B = Batch Size，T = Sequence Length，V = Vocabulary Size，D = d_model。

| 变量 | 形状 | 含义 |
|---|---|---|
| X | [B,T] | 输入 Token ID |
| 隐藏表示 | [B,T,D] | 每个位置的特征 |
| Logits | [B,T,V] | 每个位置对所有类别的未归一化分数 |
| y | [B,T] | 每个位置的真实目标 ID |

GPT 最后一层将 D 维特征映射到 V 个词表类别。用 CrossEntropyLoss 计算 Token 多分类损失时可将 [B,T,V] 展为 [B*T,V]，标签展为 [B*T]；标签为整数类别 ID（torch.long），不需要 one-hot 或预先 Softmax。默认交叉熵取有效位置平均值。单目标损失 L = -log(p_true)，真类概率越高，损失越低。

教学示例（手工构造 logits，未确认用户实际运行）：

```python
import torch
import torch.nn as nn

logits = torch.tensor([[[0., 3., 1., 0.],
                        [0., 1., 3., 0.],
                        [3., 0., 0., 1.]]])  # [1,3,4]
y = torch.tensor([[1, 2, 3]])               # [1,3]
vocab_size = 4
criterion = nn.CrossEntropyLoss()
loss = criterion(logits.reshape(-1, vocab_size), y.reshape(-1))
print(loss.item())
```

复习：reshape(-1, V) 固定末维 V 并自动计算前维；reshape(-1) 展平；criterion 是损失函数对象；vocab 是 vocabulary 缩写；item() 提取单元素张量中的 Python 数值。

## 3. 参数共享与计算量：重点错题

标准输出层 nn.Linear(D, V) 对每个位置使用同一套权重 W（形状 [V,D]）和偏置 b（形状 [V]，如启用 bias）。

- 带偏置的输出层参数量为 D*V+V。
- D=128，V=5000 时为 645,000；V 增为 10000 时为 1,290,000。
- B、T 增大时，预测次数与输出层计算量增加，输出层参数数量不变。
- T 从 64 增到 128，固定 B、D、V 时，输出元素数和这个 Linear 的主要运算量翻倍；全局 Self-Attention 的 T×T 分数矩阵元素数变为四倍。
- 注意讨论的是固定结构的输出层；若同时扩大可学习位置嵌入的最大容量，整个模型的参数量也可能随结构改变。

## 4. 测验反馈

- 数据切片、自监督学习均正确；理解因果掩码作用，但需要复习英文名称 Causal Mask。
- B=16,T=64,V=5000 时，正确回答 Logits [16,64,5000]，展平后 [1024,5000]，标签 [1024]。
- 交叉熵随真类概率增加而减小，回答正确。
- 易错点一：词表翻倍时误以为答案数量固定所以参数不变。已经纠正：单位置仍有一个真标签，但每个位置的候选类别增多，Linear 输出维度和参数量增加。
- 易错点二：序列长度从 64 增至 128 时误以为输出层会新增 64 个参数。已经解释各位置共享参数；用户表示记下，尚需后续独立做题确认掌握。

## 5. 实践与下一步

实际 Day 19 理论及问答完成；没有确认本机 GPT 代码已运行、训练成功或上传。下一步先复习参数共享、参数量与计算量，再进入 Day 20：用 PyTorch 逐步搭建简化版 GPT（Embedding、因果注意力、FFN、输出层、损失与训练循环）。

回到 [计划表](./计划表.md)。
