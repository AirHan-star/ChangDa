# 实际 Day 18 — Transformer 架构、位置编码与 GPT

学习时间：2026-12-18 至 2026-12-23（含 12 月 22 日位置编码、12 月 23 日架构测验）。补归档：2026-12-28。

## 1. Transformer Block

- Embedding（词嵌入）：将 Token ID 映射为 d_model 维向量。
- Self-Attention：整合不同位置的信息。
- FFN（Feed-Forward Network，前馈网络）：对各位置的表示分别做非线性变换，通常扩展隐藏维度再投影回 d_model；同一层各位置共享 FFN 参数。
- Residual Connection（残差连接）：y = x + F(x)，提供信息和梯度传播的直接路径，缓解深层网络训练困难。
- Layer Normalization（层归一化）：对每个位置的特征进行归一化，帮助稳定训练。具体排列随模型架构而变化。

用户用“Attention 整合信息，FFN 对整合后的信息加工”总结二者作用，理解正确。残差连接的主要价值与深层网络梯度传播有关；不能只归因于数据量大时训练方便。

## 2. 位置编码（Positional Encoding）

不带位置信息且无掩码的标准双向 Self-Attention 对序列置换等变。对相同词组成的两个顺序不同的句子，在中间词不变的条件下，中间词的 Query 相同，其他 K、V 只交换位置；加权求和结果不变。例如“小明 打 小红”与“小红 打 小明”中间的“打”。

经典 Transformer 将位置向量与词嵌入逐元素相加：X = Embedding + PositionalEncoding。两者维度相同，输入特征宽度不变。固定正弦余弦编码（Sinusoidal Encoding）、可学习位置嵌入（Learned Positional Embedding）、旋转位置编码（RoPE）是不同实现。RoPE 通常作用于 Q、K，并非直接把位置向量加到词向量上。

## 3. 三类架构

| 架构 | 注意力方式（典型） | 示例和用途 |
|---|---|---|
| Encoder-only | 双向自注意力 | BERT；文本分类、理解 |
| Decoder-only | 因果自注意力 | GPT；自回归文本生成 |
| Encoder-Decoder | 编码器双向；解码器因果自注意力及 Cross-Attention | 原始 Transformer、T5；翻译及文本转换 |

- Causal Mask（因果掩码）只允许当前位置访问自己及之前的位置，禁止关注未来位置，防止训练目标泄漏（Information Leakage）。
- Autoregressive Generation（自回归生成）：使用已有 Token 预测下一个 Token，再将新 Token 加入上下文。
- 训练时已获得完整训练序列，可以并行计算各位置的预测；推理生成通常需要逐 Token 依次预测。
- GPT 的典型 Decoder-only Block 不含原始 Encoder-Decoder 解码器的独立交叉注意力层。

## 4. 测验反馈

- 用户正确判断 10 个 Token 每个 128 维，逐元素相加位置向量后形状仍为 [10,128]。
- 用户起初判断无位置编码时上述交换词序的“打”的输出会不同；已经通过权重与 Value 同步换序的示例纠正，仍需主动回忆验证。
- 用户理解 Transformer 可同时处理位置、多头提取信息、缓解 RNN 长程梯度困难；需注意 Transformer 仍可能有梯度问题，标准全局注意力还存在随序列长度增长的二次计算成本。
- 架构检查三题均正确：掩码防止泄漏、情感分类选 Encoder-only、GPT 将新生成的 Token 加入后续上下文。

## 5. 复习重点

- 区分位置信息与因果掩码的职责。
- 画出因果掩码允许访问的位置。
- 从残差连接、注意力、FFN 三个角度解释 Block。
- 理论阶段完成，完整 Transformer/GPT PyTorch 实现待做。

回到 [计划表](./计划表.md)。
