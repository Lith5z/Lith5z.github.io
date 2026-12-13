---
title: "正则化"
date: 2026-09-14
tags: [深度学习, AI, DL]
---

# 正则化

## 过拟合

出现

- 训练集上的准确率远大于测试集
- 训练集loss下降，但是某个时刻之后验证集的loss开始上升

即为过拟合，一般是由于训练集的数据不足而模型参数量太大，使得模型倾向于记忆训练集（优化的目标是训练集上的loss，一个极端的例子就是模型直接对训练集打表，训练集上loss为0，但是无泛化能力），泛化能力差

广义的正则化regularization就是解决模型过拟合的方法，让模型学习更简单的模式。模型的权重分布和激活值都会更加的平均，极端值变少

## L1/L2正则化

在损失函数中添加与参数 $w$ 的大小相关的惩罚项，从而尽量得到简单的模型。分别指衡量参数向量 $w$ 大小的L1/L2范数（见[[矩阵理论]]）

下面的 $\lambda$ 是影响正则化强度的参数

### L1

$$L_1(w) = L(w) + \lambda ||w||_1 = L(w) + \lambda \sum_i |w_i|$$

参数更新规则是

$$w \leftarrow w - \eta \nabla L(w) - \eta \lambda \, \text{sign}(w)$$

参数受到一个固定大小的向零方向的量 $\eta \lambda$，L1正则化倾向于把只保留一些参数，其他的清零，这称为特征选择

### L2

$$L_2(w) = L(w) + \frac{\lambda}{2} ||w||^2_2 = L(w) + \frac{\lambda}{2} \sum_i w_i^2$$

新损失函数的梯度是

$$\nabla L_2(w) = \nabla L(w) + \lambda w$$

参数更新规则是

$$w \leftarrow w - \eta \nabla L(w) - \eta \lambda w = (1 - \eta \lambda)w - \eta \nabla L(w)$$

旧参数乘以了小于1的因子 $(1 - \eta \lambda)$ 整体地向0收缩，而且L2项产生的梯度和参数的大小相关，过大的参数受到的惩罚更大，因而L2正则化倾向于产生均匀的参数

> 在一个线性回归模型的训练里，训练loss随着 $\lambda$ 同步增大，直到 $\lambda$ 很大的时候，L2惩罚主导优化过程，训练倾向于得到全0参数；而测试loss随着 $\lambda$ 增大而减小。
> 需要注意的是 $\lambda$ 不能过大，如果 $(1 - \eta \lambda) < -1$ 即 $\eta \lambda > 2$，每次更新都会放大参数，这样训练无法收敛的。

## 权重衰减

在参数更新时，把旧参数乘以一个小于1的因子，让权重自然缩小

$$w \leftarrow (1 - \eta \lambda)w - \eta \nabla L(w)$$

$\lambda$ 为权重衰减系数，通常取1e-4

> 然而 $\lambda$ 的具体取值是和lr相关的，因为每一步权重衰减的系数是 $1 - \eta \lambda$，整个训练期的总收缩比例是 $\exp(-\eta\lambda T)$（$T$ 是总步数）。
> 例如 ImageNet 上 $\eta=0.1,\lambda=10^{-4}$、45 万步，最后的结果约为1%

### 和L2正则化

用标准的梯度下降更新参数（比如不带动量的SGD）时，L2正则化和权重衰减是等价的，两者的参数更新公式都是 $w \leftarrow (1 - \eta \lambda)w - \eta \nabla L(w)$

所以，在PyTorch中，L2正则化和权重衰减的实现方式是一致的。例如在 `torch.optim.SGD` 源码中，`weight_decay` 参数直接在求出原始梯度后修改 `grad = grad + weight_decay * param`（也就是添加L2惩罚项的梯度）

之所以这么做，是因为梯度加法是优化器统一处理所有惩罚项（如L1、L2）的标准接口，代码复用性更好

然而对于不按标准梯度下降更新的优化器，比如动量法、Adam等自适应优化器，两者就不等价了，可见[[优化器-自适应学习率]]

## Dropout

随机让一些神经元在本次前向传播时置0，降低神经元之间的依赖。这也相当于在层之间引入噪声，这是模型简单性的平滑性角度，即函数不应该对其输入的微小变化敏感

dropout方法应当使激活值 $h$ 在传播过程中的期望保持不变，所以对于没有被置0的激活值，要做一定比例的缩放，比如

$$h' = \begin{cases} 0 \qquad \text{概率为p} \\ \frac{h}{1-p} \qquad \text{otherwise} \end{cases}$$

由此可以得到，原始激活值 $h$ 和dropout之后的 $h'$ 的统计量关系

$$E(h') = E(h)$$

$$Var(h') = Var(h) + \frac{p}{1-p} E(h^2)$$

特别的，当 $E(h)=0$ 时（假设通过合理的初始化，训练之后激活值保持着正态分布），有

$$Var(h') = \frac{Var(h)}{1-p}$$

所以dropout起到了一种**添加噪声**的作用

（具体的计算推导是 $h' = \frac{hM}{1-p}$，其中 $M \sim B(1-p)$，假设 $M$ 与 $h$ 独立，然后代入期望和方差的定义即可）

### 代码

Dropout层添加在激活函数之后，参数p是神经元被置零的概率，默认0.5

- 对于MLP，建议取0.5，输入层需要略小以保持原本信息
- 对于transformer，建议~0.1
- CNN不建议使用，因为CNN本身就需要局部相关性

```py
def __init__(self):
    super().__init__()
    self.model = nn.Sequential(
        nn.Linear(3072, 512),
        nn.ReLU(),
        nn.Dropout(0.3),

        nn.Linear(512, 256),
        nn.ReLU(),
        nn.Dropout(0.4),

        nn.Linear(256, 10),
        # 不加softmax，因为交叉熵损失自带
    )
```

或者自己实现（不能直接放到继承nn.Module的网络里，pytorch提供的Dropout层在`.eval()`模式下会自动关闭，自己实现的要自己修改forward）

```py
def dropout_layer(X: torch.Tensor, dropout):
    """dropout != 0 or 1"""
    keep = (torch.rand_like(X) >= dropout).to(X.dtype)
    return X * keep / (1.0 - dropout)
```

通常在测试/推理时，Dropout层不会起作用，变为恒等输出（测试时网络的参数已经确定，再使用dropout就是主动引入噪声；然而如果多次测试取平均，这种dropout噪声会相互抵消，最后的结果和关闭dropout测试应该是相近的）

> 一些研究人员在测试时使用暂退法，用于估计神经网络预测的“不确定性”：如果通过许多不同的暂退法遮盖后得到的预测结果都是一致的，那么我们可以说网络发挥更稳定

### 其他

TODO 这部分的数学推导超出了我目前的能力，暂时是AI完成的

$$E[L(h')]\approx L(h)+\frac{p}{2q}\sum_j h_j^2\,\big[\nabla^2L\big]_{jj}$$

总的来说，dropout可以从多个视角看待

1. dropout引入的噪声产生的额外loss $\frac{p}{2q}\sum_j h_j^2\,\big[\nabla^2L\big]_{jj}$ 正比于激活值的平方 $h_j^2$，所以大的激活值会被惩罚，分布会变得均匀，相当于降低对神经元j的依赖
2. 当dropout添加到输入层的时候，二阶项是 $\frac{p}{q}\sum_i w_i^2 E[x_i^2]$，此时类似L2正则化，不过按照输入数据进行了加权，让权重的分布变得更加均匀（L2是平均的缩小权重）
3. 集成学习的视角，训练时每个mini batch的dropout层会产生一个mask，每个权重都有置0和保留并缩放的可能，相当于从2^n个共享权重的子网络里选一个来更新；测试时不进行dropout，相当于这些网络的平均结果

## 早停

在训练的epoch主循环中评估验证集的loss，如果patience个epoch后还没有改善，就停止训练

没有修改模型本身，但限制了训练步数，可探索的参数空间更小，等价于限制模型复杂度，所以也称作隐式正则化

因为不需要调整超参数，早停是比较有效的手段

## 数据增强

对现有的数据进行变换（翻转，裁切，颜色抖动）相当于扩大了数据量，来解决过拟合问题