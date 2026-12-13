---
title: "参数初始化"
date: 2026-09-14
tags: [深度学习, AI, DL]
---

# 参数初始化

## 为什么

- 打破对称性：如果一层的所有权重都初始化为某个常数c，则反向传播时该一层的每个权重的梯度也一样，这一层网络相当于退化为一个神经元
- 避免梯度爆炸：多层的神经网络每层的梯度是累乘的，所以数值可能会越来越大（可以用pytorch生成一个方差为1的矩阵，取100次幂后参数的量级都达到了e25）

所以我们希望初始化后的网络，能让数据在传播过程中保持稳定，也就是数据均值和方差稳定；否则可能会造成下列问题

- 饱和，数据都集中在0的附近，导致梯度也过小（假设用 $\mathcal{N}(0,0.01)$ 这样的分布初始化，在训练初期，数据会根据逐层向0压缩）
- 训练不稳定（梯度过大）
- 震荡

有两种常用的初始化手段

## Xavier初始化

约定：

- 考虑一个使用对称激活函数 $f$ 的密集神经网络，且满足 $f'(0)=1$
- 假设在初始化阶段，网络处于线性工作区，即 $f'(s) \approx 1$
- 权重独立采样，均值为0，且输入特征同分布，方差记为 $Var(x)$

具体推导可见[[Xavier初始化]]论文阅读笔记。下面按照《动手学深度学习》的推导，分别考察前向传播和反向传播中的方差

考虑没有激活函数和偏置的全连接层：

$$o_i = \sum_{j=1}^{n_\text{in}} w_{ij}x_j,$$

其中权重 $w_{ij}$ 独立同分布，均值为0、方差为 $\sigma^2$ ；输入 $x_j$ 也独立同分布，均值为0、方差为 $\gamma^2$ ，并且与权重独立。于是

$$
\begin{aligned}
E[o_i] &= \sum_{j=1}^{n_\text{in}} E[w_{ij}x_j]
    = \sum_{j=1}^{n_\text{in}} E[w_{ij}]E[x_j] = 0, \\
\mathrm{Var}[o_i] &= E[o_i^2] - (E[o_i])^2 \\
	&= \sum_{j=1}^{n_\text{in}} E[w_{ij}^2x_j^2] \\
	&= \sum_{j=1}^{n_\text{in}} E[w_{ij}^2]E[x_j^2]
	 = n_\text{in}\sigma^2\gamma^2.
\end{aligned}
$$

因此，若要使前向传播的方差保持稳定，需要 $n_\text{in}\sigma^2=1$ 。对反向传播作相同分析，则希望 $n_\text{out}\sigma^2=1$ ，其中 $n_\text{out}$ 是该层的输出数。除非 $n_\text{in}=n_\text{out}$ ，这两个条件无法同时满足；Xavier初始化在两者之间折中，令

$$\frac{1}{2}(n_\text{in}+n_\text{out})\sigma^2=1,$$

从而得到权重方差

$$\sigma^2=\frac{2}{n_\text{in}+n_\text{out}}.$$

因此，Xavier初始化通常从均值为0、方差为 $\frac{2}{n_\text{in}+n_\text{out}}$ 的高斯分布中采样权重。若改用均匀分布，由于 $U(-a,a)$ 的方差为 $\frac{a^2}{3}$ ，令两者相等可得取值范围

$$U\left(-\sqrt{\frac{6}{n_\text{in}+n_\text{out}}},\sqrt{\frac{6}{n_\text{in}+n_\text{out}}}\right).$$

适用于sigmoid/tanh等激活函数

## Kaiming初始化

ReLU激活函数不再是对称的，在0处不满足线性假设，Xavier初始化推导的约定假设不成立。从直观上看，ReLU在负区间的值为0，相当于减少了一半的方差

所以Kaiming初始化将减少的方差补上，重新推导得到

$$\text{Var}(X) = \frac{2}{\text{fan}_\text{in}} = \frac{2}{\text{fan}_\text{out}}$$

这里无论是采用扇入还是扇出，结果都是一样的，都能使网络收敛。作者在论文中统一使用fan_in

## 关于Pytorch

见pytorch笔记nn.init章节，下面是大概内容

PyTorch 对 `nn.Linear` 和 `nn.Conv2d` 的初始化使用 `kaiming_uniform_(weight, a=√5)`，等价于从均匀分布 $U[-\frac{1}{\text{fan}_\text{in}},\frac{1}{\text{fan}_\text{in}}]$ 中采样

这种默认方式并非针对 ReLU 的标准 Kaiming 初始化——标准的做法需要额外乘上增益因子 √2，而 PyTorch 默认没有这一步，导致权重的标准差只有标准 Kaiming 初始化的 40% 左右

对于浅层网络这个差异影响不大，但在深层网络中可能引发梯度消失问题，需要手动修正

> 具体原因可见[gitub issue](https://github.com/pytorch/pytorch/issues/57109)或者我整理的笔记[[为什么pytorch默认初始化不是标准kaiming_260816]]。

手动初始化时，核心概念是增益因子gain，不同的激活函数需要不同的增益值，可以通过 `calculate_gain(nonlinearity, param)` 来查询推荐数值

## 扩展阅读

1. [Xavier初始化原文](https://proceedings.mlr.press/v9/glorot10a/glorot10a.pdf)
2. [Kaiming初始化原文](https://arxiv.org/abs/1502.01852)
3. [知乎 Xavier初始化论文阅读](https://zhuanlan.zhihu.com/p/1993864135151227307)
4. [知乎 Kaiming初始化论文阅读](https://zhuanlan.zhihu.com/p/1999932426844125029)
5. [PyTorch文档 nn.init](https://docs.pytorch.org/docs/2.13/nn.init.html)