---
title: "逻辑回归"
date: 2026-09-05
tags: [ML, 逻辑回归, AI]
---

# 逻辑回归 Logistic Regression

多分类逻辑回归又称softmax回归

分类问题

在[[线性回归]]的基础之上增加一个softmax函数（二分类退化为sigmoid），并换用交叉熵作为损失函数

从神经网络的视角来看，逻辑回归就是一个无隐藏层的网络，输出层的神经元数量和类别数相等

<figure>
  <img src="/assets/images/machine_learning/NN_softmax_pic.webp" alt="NN_softmax_pic" />
</figure>

## 输出

对于其中的一个类别来说，就相当于线性回归，原始输出 $z$ 的范围是任意的，称为logits；要将得到分类的概率，我们必须保证输出非负的且总和为1，这就需要把原始输出 $z$ 映射到概率的区间 $[0,1]$ 上，这一步使用softmax

对于**一条样本** $\mathbf{x}\in\mathbb{R}^{1\times d}$，多分类逻辑回归先计算所有类别的 logits

$$\mathbf{z}=\mathbf{x}\mathbf{W}+\mathbf{b}$$

- 权重矩阵 $\mathbf{W}\in\mathbb{R}^{d\times K}$（理解为从特征到类别的线性变换）
- 每个输出神经元都有自己的偏置，故**偏置是向量** $\mathbf{b}\in\mathbb{R}^{1\times K}$
- 因此 $\mathbf{z}\in\mathbb{R}^{1\times K}$，第 $k$ 个元素 $z_k$ 就是第 $k$ 类的 logit

经过 softmax 后，第 $k$ 类的概率为

$$\hat y_k=\frac{e^{z_k}}{\sum_{j=1}^K e^{z_j}}$$

如果写成矩阵形式，那么**一个 batch** 组成的样本 $\mathbf{X} \in \mathbb{R}^{n \times d}$

$$\mathbf{Z} = \mathbf{X}\mathbf{W} + \mathbf{b}$$

$$\hat{\mathbf{Y}} = \text{softmax}(\mathbf{Z})$$

- 因为 $\mathbf{X}\mathbf{W} \in \mathbb{R}^{n \times K}$，这里会在维度0上对 $\mathbf{b}$ 进行广播
- $\hat{\mathbf{Y}} \in \mathbb{R}^{n \times K}$，每一行是一条样本的各个类别的概率，故 softmax 是逐行进行计算的

## 损失

逻辑回归中使用的是交叉熵损失/CrossEntropyLoss

设第 $i$ 个样本的真实标签为 one-hot 向量 $\mathbf{y}_i$，模型输出的概率向量为 $\hat{\mathbf{y}}_i$，则该样本的损失为

$$J_i=-\sum_{k=1}^K y_{ik}\log(\hat y_{ik})$$

- $y_{ik}$ 是第 $i$ 个样本是否属于第 $k$ 类
- $\hat y_{ik}$ 是模型预测第 $i$ 个样本属于第 $k$ 类的概率

对包含 $n$ 个样本的**batch**，取平均，得到总体损失

$$J = \frac{1}{n} \sum_{i=1}^n J_i$$

## 多分类的梯度

二分类的推导很简单，这里略去

其实最重要的结论是，这和线性回归里是相似的

$$\frac{\partial J_i}{\partial z_{ik}} = \hat y_{ik}-y_{ik}$$

### 逐元素形式

逐元素形式的推导要先对原始公式化简，会方便很多。核心思路是，one-hot标签只有真实类别对应的元素为1，其余元素为0；以及softmax的指数和交叉熵的对数可以抵消。先从交叉熵的原始公式出发

$$J_i=-\sum_{k=1}^K y_{ik}\log(\hat y_{ik})$$

假设第 $i$ 个样本属于第 $c$ 类，由于one-hot向量 $\mathbf{y}_i$ 只有 $y_{ic} = 1$ 其余元素为0，上面的求和式只剩下一项

$$J_i=-\log(\hat y_{ic})$$

然后 $\hat{y_{ic}}$ 代入softmax，得到**最后的表达式**（该式在后面的计算优化、最大似然估计部分会反复出现），这时候就没有y项了

$$J_i =-\log\left( \frac{e^{z_{ic}}} {\sum_{j=1}^K e^{z_{ij}}} \right) =-z_{ic}+\log\left(\sum_{j=1}^K e^{z_{ij}}\right)$$

接下来推导 $\nabla_{\mathbf{w}_k} J$，其中 $\mathbf{w}_k\in\mathbb{R}^{d\times 1}$ 是 $\mathbf{W}$ 的第 $k$ 列（被用于计算 $\hat{y_{ik}}$）。对单个样本 $(\mathbf{x}_i, \mathbf{y}_i)$，设其真实类别为 $c$，用链式法则

$$\frac{\partial J_i}{\partial \mathbf{w}_k} = \frac{\partial J_i}{\partial z_{ik}} \frac{\partial z_{ik}}{\partial \mathbf{w}_k}$$

第一项

$$\frac{\partial J_i}{\partial z_{ik}} = -\mathbb{1}[k=c] + \frac{e^{z_{ik}}}{\sum_{j=1}^K e^{z_{ij}}} = \hat y_{ik}-y_{ik}$$

第二部分正好就是softmax的形式；第一项首先分类讨论  $\frac{\partial{z_{ic}}}{\partial{z_{ik}}}$，如果 $c=k$ 结果是1，如果不是则相当于常数求导，结果是0，写成指示函数的形式，然后one-hot性质 $\mathbb{1}[k=c]=y_{ik}$

第二项，由

$$z_{ik}=\mathbf{x}_i\mathbf{w}_k+b_k$$

$$\frac{\partial z_{ik}}{\partial \mathbf{w}_k}=\mathbf{x}_i^T$$

从而

$$\nabla_{\mathbf{w}_k} J_i = (\hat y_{ik}-y_{ik})\,\mathbf{x}_i^T$$

对所有样本取平均，得到

$$\nabla_{\mathbf{w}_k} J = \frac{1}{n} \sum_{i=1}^n (\hat y_{ik} - y_{ik})\, \mathbf{x}_i^T$$

同理，由 $\frac{\partial z_{ik}}{\partial b_k}=1$ 可得偏置的梯度：

$$\nabla_{b_k} J = \frac{1}{n} \sum_{i=1}^n (\hat y_{ik} - y_{ik})$$

和二分类的形式完全一样

### 矩阵形式

下面的内容改编自[知乎-矩阵求导术](https://zhuanlan.zhihu.com/p/24709748)，非常值得一看；或者笔记[[矩阵微积分]]中也要大致摘要

$J_i = -\mathbf{y}_i^T\log\text{softmax}(\mathbf{W}^T\mathbf{x}_i+\mathbf{b})$，求 $\frac{\partial J_i}{\partial \mathbf{W}}$

其中，令 $\mathbf{x}_i=x_i^T\in\mathbb{R}^{d\times 1}$，$\mathbf{y}_i=y_i^T\in\mathbb{R}^{K\times 1}$，它们分别是第 $i$ 个样本和标签的列向量；$\mathbf{W}\in\mathbb{R}^{d\times K}$，$\mathbf{b}=b^T\in\mathbb{R}^{K\times 1}$ 是偏置列向量，$J_i$ 是标量。这里 $\text{softmax}(\mathbf{a}) = \frac{\exp(\mathbf{a})}{\mathbf{1}^T\exp(\mathbf{a})}$，其中 $\exp(\mathbf{a})$ 表示逐元素求指数，$\mathbf{1}$ 代表全1向量

代入softmax

$$J_i = -\mathbf{y}_i^T \left(\log (\exp(\mathbf{W}^T\mathbf{x}_i+\mathbf{b}))-\mathbf{1}\log(\mathbf{1}^T\exp(\mathbf{W}^T\mathbf{x}_i+\mathbf{b}))\right) = -\mathbf{y}_i^T(\mathbf{W}^T\mathbf{x}_i+\mathbf{b}) + \log(\mathbf{1}^T\exp(\mathbf{W}^T\mathbf{x}_i+\mathbf{b}))$$

注意逐元素log满足等式 $\log(\mathbf{u}/c) = \log(\mathbf{u}) - \mathbf{1}\log(c)$，以及 $\mathbf{y}_i$ 满足 $\mathbf{y}_i^T \mathbf{1} = 1$

对 $\mathbf{W}$ 求微分，并将 $\mathbf{b}$ 视为常量：

$$dJ_i =- \mathbf{y}_i^Td\mathbf{W}^T\mathbf{x}_i+\frac{\mathbf{1}^T\left(\exp(\mathbf{W}^T\mathbf{x}_i+\mathbf{b})\odot(d\mathbf{W}^T\mathbf{x}_i)\right)}{\mathbf{1}^T\exp(\mathbf{W}^T\mathbf{x}_i+\mathbf{b})}$$

再套上迹并做交换，注意可化简 $\mathbf{1}^T\left(\exp(\mathbf{W}^T\mathbf{x}_i+\mathbf{b})\odot(d\mathbf{W}^T\mathbf{x}_i)\right) = \exp(\mathbf{W}^T\mathbf{x}_i+\mathbf{b})^Td\mathbf{W}^T\mathbf{x}_i$，这是根据等式 $\mathbf{1}^T (\mathbf{u}\odot \mathbf{v}) = \mathbf{u}^T \mathbf{v}$

$$dJ_i = \text{tr}\left(-\mathbf{y}_i^Td\mathbf{W}^T\mathbf{x}_i+\frac{\exp(\mathbf{W}^T\mathbf{x}_i+\mathbf{b})^Td\mathbf{W}^T\mathbf{x}_i}{\mathbf{1}^T\exp(\mathbf{W}^T\mathbf{x}_i+\mathbf{b})}\right) =\text{tr}(-\mathbf{y}_i^Td\mathbf{W}^T\mathbf{x}_i+\text{softmax}(\mathbf{W}^T\mathbf{x}_i+\mathbf{b})^Td\mathbf{W}^T\mathbf{x}_i) = \text{tr}(\mathbf{x}_i(\text{softmax}(\mathbf{W}^T\mathbf{x}_i+\mathbf{b})-\mathbf{y}_i)^Td\mathbf{W}^T)$$

所以 $\frac{\partial J_i}{\partial \mathbf{W}}=\mathbf{x}_i(\text{softmax}(\mathbf{W}^T\mathbf{x}_i+\mathbf{b})-\mathbf{y}_i)^T = \mathbf{x}_i(\hat{\mathbf{y}}_i - \mathbf{y}_i)^T$，这一公式符合上面的逐元素推导

## 计算优化

前面为了推导梯度，已经对单样本损失做了一定的化简

$$J_i=-z_{ic}+\log\left(\sum_j e^{z_{ij}}\right)$$

$$\frac{\partial J_i}{\partial z_{ik}}=\hat y_{ik}-y_{ik}$$

数学推导上用这个形式比较方便，但是实际中如果直接按这个公式计算，损失函数要计算 $e^{z_{ij}}$，反向传播时的梯度还是需要softmax的概率值

这存在数值稳定性上的问题，较大的 logits 可能使指数上溢，很小的概率可能下溢为0，再取对数就会得到 $-\infty$

所以实际中会做这样的优化，对第 $i$ 个样本令 $m_i=\max_k z_{ik}$，从每个 logit 中减去同一个常数 $m_i$ 不会改变 softmax 的结果，这称为softmax的平移不变性

$$\hat y_{ij}=\frac{e^{z_{ij}}}{\sum_{k=1}^K e^{z_{ik}}}=\frac{e^{z_{ij}-m_i}}{\sum_{k=1}^K e^{z_{ik}-m_i}}$$

这样所有 $z_{ij}-m_i\leq 0$，指数不会上溢。不过，较小的指数仍可能下溢为0，因此不应先显式计算概率 $\hat y_{ic}$ 再取对数，而应将 log-softmax 与交叉熵合并计算。若真实类别为 $c$，则

$$\log(\hat y_{ic})=z_{ic}-m_i-\log\left(\sum_{j=1}^K e^{z_{ij}-m_i}\right)$$

$$J_i=-\log(\hat y_{ic})=-z_{ic}+m_i+\log\left(\sum_{j=1}^K e^{z_{ij}-m_i}\right)$$

虽然求和中的极小指数仍可能下溢为0，但其中至少有一项为 $e^0=1$，所以求和不会变成0，从而避免了对下溢为0取对数

> 这就是 PyTorch 中不需要在模型最后添加 `nn.Softmax(dim=-1)` 的原因，PyTorch的 `nn.CrossEntropyLoss()` 需要直接代入 logits，用这个数值稳定的方式计算

## 交叉熵与最大似然估计

逻辑回归中，**最小化交叉熵损失**和执行**最大似然估计**是等价的

在逻辑回归的假设里，我们用这样的模型去拟合一条 one-hot 标签 $\mathbf{y}_i$

$$\qquad \hat{\mathbf{y}}_i = \text{softmax}(\mathbf{x}_i\mathbf{W}+\mathbf{b})$$

则根据该模型，实际观测到 $\mathbf{y}_i$ 的概率是正确类的预测概率（第二个式子利用 one-hot 性质，只有 $k=c$ 时指数为1）

$$p(\mathbf{y}_i \mid \mathbf{x}_i) = \hat{y}_{ic} = \prod_{k=1}^K \hat y_{ik}^{y_{ik}}$$

整个数据集的似然函数为

$$L(\mathbf{W},\mathbf{b})=\prod_{i=1}^n p(\mathbf{y}_i\mid \mathbf{x}_i)=\prod_{i=1}^n\prod_{k=1}^K \hat y_{ik}^{y_{ik}}$$

取对数之后即为

$$\log L(\mathbf{W},\mathbf{b})=\sum_{i=1}^n \sum_{k=1}^K y_{ik}\log(\hat y_{ik})=-\sum_{i=1}^n J_i$$

可以看出，最大化似然只需要最小化 $\sum_{i=1}^n J_i$，也就是最小化所有样本交叉熵损失之和（差一个样本量 $n$，不影响参数的选择）

## 思考

1. Q：逻辑回归为什么要加softmax？直接取logits最大的类别作为预测类别不就行了，映射到概率的意义是什么
A：通过argmax确定类别可行，但是无法训练，因为结果是离散的

## 扩展阅读

1. [动手学深度学习 softmax回归](https://zh-v2.d2l.ai/chapter_linear-networks/softmax-regression.html)
2. 实际工程对softmax的优化：[动手学深度学习 softmax回归的简洁实现](https://zh-v2.d2l.ai/chapter_linear-networks/softmax-regression-concise.html#subsec-softmax-implementation-revisited)

## 代码实现

参考d2l的softmax-regression-scratch写的，不过loss一律返回avg而不是total；注意这里的softmax没有做改进，用的就是原始公式，CEloss传入的也是概率而不是logits

如果用pytorch框架，写这个毫无难度，故略去

```py
w = torch.normal(0, 0.01, (784, 10), requires_grad=True)
b = torch.zeros(10, requires_grad=True)

def softmax(X):
    X = torch.exp(X)
    sum = torch.sum(X, dim=1, keepdim=True)  # shape:(X.dim0,1)
    return X / sum  # 广播


def net(X: torch.Tensor):
    """
    X: (batch_size,1,28,28) tensor
    return y_pred: (batch_size,10)
    """
    X = X.reshape(-1, 784)  # (batch_size,784)
    Z = X @ w + b
    return softmax(Z)


def CE_loss(y_pred: torch.Tensor, y: torch.Tensor):
    """
    没有做优化，直接输入softmax之后的概率值，按照原始公式计算。
    约定criterion 返回 batch avg loss
    y: (batch_size,)
    y_pred: (batch_size, 10)
    return batch avg CE-loss, 0-dim tensor
    """
    n = len(y)
    y_pred = y_pred[range(n), y]
    y_pred = torch.log(y_pred)
    return -torch.sum(y_pred) / n


def correct_num(y_pred: torch.Tensor, y: torch.Tensor):
    """
    y: (batch_size, 1)
    y_pred: (batch_size, 10)
    return total correct num
    """
    y_pred = torch.argmax(y_pred, dim=1)
    return ((y == y_pred).sum()).item()


def evaluate_accuracy(net, data_iter: data.DataLoader):  # @save
    """计算在指定数据集上模型的精度"""
    if isinstance(net, torch.nn.Module):
        net.eval()  # 将模型设置为评估模式
    correct = 0
    total = 0
    with torch.no_grad():
        for X, y in data_iter:
            correct += correct_num(net(X), y)
            total += y.numel()
    return correct / total


def train_one_epoch(net, data_iter: data.DataLoader, criterion, optimizer):
    """
    约定 criterion 返回 batch avg loss
    return avg_loss, acc in this epoch
    """
    if isinstance(net, torch.nn.Module):
        net.train()

    correct = 0
    total = 0
    total_loss = 0.0
    for X, y in data_iter:
        y_pred = net(X)
        loss = criterion(y_pred, y)

        optimizer.zero_grad()
        loss.backward()
        optimizer.step()

        correct += correct_num(y_pred, y)
        total += len(X)
        # loss 是平均值，乘回 len(X) 才是这个 batch 的 loss 总和；
        # 最后统一除 total，得到整个 epoch 按样本数加权的平均 loss
        total_loss += loss.item() * len(X)
    return total_loss / total, correct / total
```
