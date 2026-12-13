---
title: "线性回归"
date: 2026-09-05
tags: [ML, 线性回归, AI]
---

# 线性回归 Linear Regression

最简单的机器学习模型，用于回归问题，下面以单特征的线性回归为例

从神经网络的视角来看，单特征的线性回归就是一个无隐藏层的网络，输出层只有一个神经元（而[[逻辑回归]]里是多个，这也是为什么线性回归的偏置 $b$ 是标量，而逻辑回归里是向量）

## 输出

对于一条有d个特征的样本 $\mathbf{x} \in \mathbb{R}^d$，对应一个同样d维权重向量

$$\hat y = \mathbf{w}^T \mathbf{x} + b$$

- $\mathbf{w}$ 和 $\mathbf{x}$ 都是向量，做内积，$b$ 为标量
- 结果 $\hat y$ 是标量

如果把n条样本（dataloader里n取batch_size，dataset里是总样本数）并为一个矩阵 $\mathbf{X} \in \R^{n \times d}$，那么其中的每个行向量就是一个样本，合并起来写

$$\hat{\mathbf{y}} = \mathbf{X} \mathbf{w} + b$$

- $b$ 数学上是向量 $\mathbb{R}^n$，但是代码中是一个标量，求和计算通过广播完成
- 结果 $\hat{\mathbf{y}} \in \R^n$ 是向量

## 计算损失

和[[感知器]]中的用于分类的离散的输出不同，线性回归的输出是**连续的**。所以前者我们用正确的比例来衡量模型的准确性，后者需要一个[[损失函数]]

所有的损失函数，都是以模型的权重为自变量，以数据集为参数的函数，输出结果是一个反映准确性的标量

在线性回归中，常用的损失函数是均方误差：

$$MSE = \frac{1}{n} \sum (\hat{\mathbf{y}} - \mathbf{y})^2$$

有时候这里会多出一个常数2，从而去掉求梯度时平方项产生的系数

通过损失函数，而不单纯根据结果来更新参数还有一个好处：如果感知器找到了100%正确的分界线，就直接停止更新，而线性回归（或者说，这里是分类就是逻辑回归）会找到泛化能力最好的边界

<figure>
  <img src="/assets/images/machine_learning/linear_sepre_pic.webp" alt="linear_sepre_pic" />
</figure>

感知器在右图就停止更新，而最优化损失函数会让逻辑回归/线性回归走到左图的位置

## 权重更新

紧接着更新权重就变成了一个**最优化问题**，让损失函数取得最小值的权重正确率最高

$$\arg \min_{\mathbf{w},b} L(\mathbf{w},b)$$

> 对于线性回归，损失函数MSE是凸函数，上式可以直接解出全局最优解
> 
> $$ \mathbf{w} = (\mathbf{X}^T \mathbf{X})^{-1} \mathbf{X}^T \mathbf{y} $$
> 
> 大数据量的情况下，解析方法的开销可能会很大，而优化迭代方法可行性更高。
> 具体推导可见[[Hessian矩阵]]中关于最小二乘的内容，以及[[矩阵微积分]]。

最通用的优化方法是梯度下降，计算损失函数的负梯度得到最小值的方向

$$ \text{GD:}\quad \theta \leftarrow \theta - \eta \nabla_{\theta} L(\theta) $$

$\theta$ 是模型的所有参数，$\eta$ 是学习率 / learning_rate，$L$ 是损失函数。对权重和偏置的梯度分别为

$$\nabla_{\mathbf{w}} L = \frac{2}{n} \sum_{i=1}^{n} (\hat y_i - y_i) \, \mathbf{x}_i$$

$$\nabla_b L = \frac{2}{n} \sum_{i=1}^{n} (\hat y_i - y_i)$$

权重和偏置的具体更新公式是

$$\mathbf{w} \leftarrow \mathbf{w} - \eta \cdot \nabla_{\mathbf{w}} L$$

$$b \leftarrow b - \eta \cdot \nabla_b L$$

### 矩阵的情况

下面求损失对权重的梯度

约定样本矩阵 $\mathbf{X}\in\mathbb{R}^{N\times d}$，标签 $\mathbf{y}\in\mathbb{R}^N$，权重 $\mathbf{w}\in\mathbb{R}^d$
 
$$L = \|\mathbf{X}\mathbf{w} - \mathbf{y}\|^2 = (\mathbf{X}\mathbf{w} - \mathbf{y})^\mathsf{T}(\mathbf{X}\mathbf{w} - \mathbf{y})$$

两边求微分和迹，同时利用微分下转置、迹的转置关系化简得到

$$d L = tr( 2(\mathbf{X}\mathbf{w}-\mathbf{y})^\mathsf{T} \mathbf{X} \, d\mathbf{w})$$

根据微分和导数的关系 $df = \text{tr}\left(\frac{\partial f}{\partial \mathbf{X}}^T d\mathbf{X}\right)$ 得

$$\frac{\partial L}{\partial \mathbf{w}} = 2\mathbf{X}^\mathsf{T}(\mathbf{X}\mathbf{w} - \mathbf{y}) \in \mathbb{R}^d$$

这就是写成矩阵形式的梯度，如果不了解矩阵求导去看参考资料2

## MSE与最大似然估计

线性回归里，**最小化MSE**和在**高斯噪声下执行极大似然估计** 是等价的操作，也就是说使用MSE作为损失函数进行优化，实际上是在进行参数估计中的极大似然估计（下面需要一定概率论与数理统计知识），具体说明如下：

在线性回归的假设里，我们使用这样的模型去拟合一条样本

$$y = \mathbf{w}^T \mathbf{x} + b + \epsilon$$

其中 $\epsilon \sim \mathcal{N}(0,\sigma^2)$ 是我们假设观测中包含的噪声，从而 $y \sim \mathcal{N}(\mathbf{w}^T \mathbf{x} + b, \sigma^2)$

写出整个数据集 $\mathbf{y}$ 的似然函数，下面的 $y_i$ 和 $\mathbf{x}_i$ 分别是第 $i$ 个样本的观测值，和特征向量

$$L(\mathbf{w},b) = \prod_{i=1}^n \frac{1}{\sqrt{2\pi \sigma^2}} \exp(-\frac{(y_i- \mathbf{w}^T \mathbf{x}_i - b)^2}{2\sigma^2})$$

取对数之后即为

$$\log L(\mathbf{w},b) = -\frac{n}{2} \ln(2\pi\sigma^2) - \frac{1}{2\sigma^2} \sum_{i=1}^n (y_i- \mathbf{w}^T \mathbf{x}_i - b)^2$$

可以看出，要最大化似然，只需要最小化 $\sum_{i=1}^n (y_i- \mathbf{w}^T \mathbf{x}_i - b)^2$，也就是最小化MSE（差一个样本量 $n$）

## 参考资料

1. [动手学深度学习 线性回归](https://zh-v2.d2l.ai/chapter_linear-networks/linear-regression.html)
2. [知乎 矩阵求导术](https://zhuanlan.zhihu.com/p/24709748)

## 代码实现

跟着动手学深度学习里写的，对loss的计算做了点改进

```py
def generate_data(w, b, num):
    """
    w: (2,1), b: scalar, num: scalar
    y = Xw + b + eps, which eps ~ N(0,1)
    return (X,y), which X: (num,2), y: (num,1)
    """
    X = torch.randn(num, 2)
    y = X @ w + b
    y += torch.randn(y.shape)
    return X, y.reshape(-1, 1)


true_w = torch.tensor([2, -3.4])
true_b = torch.tensor(4.2)
X, y = generate_data(true_w, true_b, 1000)

BATCH_SIZE = 10

def data_iter(batch_size, features, labels):
    num_examples = len(features)
    indices = list(range(num_examples))
    # 这些样本是随机读取的，没有特定的顺序
    random.shuffle(indices)
    for i in range(0, num_examples, batch_size):
        batch_indices = torch.tensor(indices[i : min(i + batch_size, num_examples)])
        yield features[batch_indices], labels[batch_indices]

w = torch.normal(0, 0.01, size=(2, 1), requires_grad=True)
b = torch.zeros(1, requires_grad=True)

def forward(X, w, b):
    return X @ w + b

def MSE_loss(y, y_pred):
    """both (num,1)"""
    n = len(y)
    return ((y - y_pred) ** 2).sum() / n

def sgd(params, lr, batch_size):
    with torch.no_grad():
        for param in params:
            param -= lr * param.grad
            param.grad.zero_()

num_epochs = 5
lr = 0.01

for i in range(num_epochs):
    for feature, label in data_iter(BATCH_SIZE, X, y):
        y_pred = forward(feature, w, b)
        loss = MSE_loss(label, y_pred)
        loss.backward()
        sgd([w, b], lr, BATCH_SIZE)
    print(f"Epochs:{i}, Loss:{loss.item()}")
```
