---
title: "MLP"
date: 2026-09-14
tags: [AI, DL, MLP]
---

# 多层感知器 MLP

单层神经网络的线性是一个很强的假设。在多层神经网络里，会通过数据同时学习对特征的表征和利用特征的分类器（把网络视作输出层-分类器，和其他部分-特征提取器）

<figure>
  <img src="/assets/images/deep_learning_basic/MLP_pic.webp" alt="mlp" />
</figure>

上面是一个2层的MLP（输入层不做计算所以不计入）

根据万能逼近定理，一个含有足够多神经元的单隐藏层MLP，可以以任意精度逼近任意连续函数。但事实上，通过使用更深（而不是更广）的网络，我们可以更容易地逼近许多函数
粗略的说，层之间的复合使得函数起到了相乘的效果，而宽度扩大是线性的，比如一层网络的函数是

$$h(x) = 2\text{relu}(x) - 4\text{relu}(x-\frac{1}{2}) + 2\text{relu}(x-1)$$

这个函数的图像是一个折线，依次连接(0,0) (0.5,1) (1,0)，其他取值都为0；复合n次，折线数量变成了2^(n-1)。但是如果单纯扩大神经元的数量，n个神经元只能给出n+1个折线

TODO 说清楚

## 输出

下面一律使用矩阵的写法，不再用逐元素写法

对于数据 $\mathbf{X} \in \mathbf{R}^{n\times d}$，假设一个两层（神经元个数n->h->k）的MLP，则隐藏层权重是 $\mathbf{W}^{(1)} \in \mathbf{R}^{d\times h}, \mathbf{W}^{(2)} \in \mathbf{R}^{h\times k}$，偏置是 $\mathbf{b}^{(1)} \in \mathbf{R}^{1\times h},\mathbf{b}^{(2)} \in \mathbf{R}^{1\times k}$

$$\mathbf{H} = \sigma(\mathbf{X}\mathbf{W}^{(1)} + \mathbf{b}^{(1)})$$

$$\mathbf{O} = \mathbf{H}\mathbf{W}^{(2)} + \mathbf{b}^{(2)}$$

其中的 $\mathbf{H} \in \mathbf{R}^{n\times h}$，$\sigma$ 是[[激活函数]]。结合矩阵的维度映射作用和偏置的广播来理解

## 更新参数

d2l反向传播

## 历史

> **1957**：Frank Rosenblatt 发明感知器（Perceptron），能通过简单学习规则调整权重，引发第一次神经网络热潮
> **1969**：Minsky 和 Papert 出版《Perceptrons》，严格证明了单层感知器无法解决 XOR 等线性不可分问题 → 第一次 AI 寒冬
> **1986**：Rumelhart、Hinton 和 Williams 等人发表反向传播算法（Backpropagation），使多层网络的训练成为可能 —— 但受限于当时的算力和数据规模，深层网络难以训练
> **1990s–2000s**：SVM 等浅层方法在性能和理论上均占优，神经网络进入第二次寒冬
> **2006**：Hinton 提出深度信念网络（DBN）和逐层贪心预训练，标志着"深度学习"复兴的开始
> **2012**：AlexNet 在 ImageNet 上大胜传统方法，GPU 并行计算、大规模数据集（ImageNet）和 ReLU/Dropout 等技巧共同开启了现代深度学习时代
