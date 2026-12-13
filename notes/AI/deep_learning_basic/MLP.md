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

## 历史

> **1957**：Frank Rosenblatt 发明感知器（Perceptron），能通过简单学习规则调整权重，引发第一次神经网络热潮
> **1969**：Minsky 和 Papert 出版《Perceptrons》，严格证明了单层感知器无法解决 XOR 等线性不可分问题 → 第一次 AI 寒冬
> **1986**：Rumelhart、Hinton 和 Williams 等人发表反向传播算法（Backpropagation），使多层网络的训练成为可能 —— 但受限于当时的算力和数据规模，深层网络难以训练
> **1990s–2000s**：SVM 等浅层方法在性能和理论上均占优，神经网络进入第二次寒冬
> **2006**：Hinton 提出深度信念网络（DBN）和逐层贪心预训练，标志着"深度学习"复兴的开始
> **2012**：AlexNet 在 ImageNet 上大胜传统方法，GPU 并行计算、大规模数据集（ImageNet）和 ReLU/Dropout 等技巧共同开启了现代深度学习时代

## 实例

下面是我写的基于CIFAR10数据集的简单MLP，测试集准确率差不多40%

本来是使用SGD，不添加Dropout和正则化的，但是这样过拟合特别严重，训练集acc到90%多了，测试集还是40%

MLP不适合图像识别任务，就算是对于CIFAR10这样简单的数据集，3\*32\*32的图像意味着输入层需要有3072个神经元，加上隐藏层，参数量会很大，不仅训练慢，在训练数据有限的情况下还会导致过拟合

而且输入图像是把图像拉长为一个一维向量，这样破坏了图像的局部特性

还是得上[[CNN概念]]

```py
"""
一个简单的MLP
"""

import os

# 解决 matplotlib 与 PyTorch 的 OpenMP 运行时冲突
os.environ["KMP_DUPLICATE_LIB_OK"] = "TRUE"

import matplotlib.pyplot as plt
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import DataLoader
from torchvision import datasets, transforms

# 固定种子、设备
torch.manual_seed(42)
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

# 超参数
BATCH_SIZE = 128
LEARNING_RATE = 0.001
EPOCHS = 50

# CIFAR-10 数据集的均值和标准差
CIFAR10_MEAN = (0.4914, 0.4822, 0.4465)
CIFAR10_STD = (0.2023, 0.1994, 0.2010)

# 类别名称
CLASSES = (
    "airplane",
    "automobile",
    "bird",
    "cat",
    "deer",
    "dog",
    "frog",
    "horse",
    "ship",
    "truck",
)

# 测试集和训练集的数据增强需要分开
train_transforms = transforms.Compose(
    [
        transforms.RandomCrop(32, padding=4),
        transforms.RandomHorizontalFlip(),
        transforms.ColorJitter(brightness=0.2, contrast=0.2, saturation=0.2, hue=0.1),
        transforms.ToTensor(),  # tensor shape (3,32,32) CHW
        transforms.Normalize(CIFAR10_MEAN, CIFAR10_STD),
        transforms.Lambda(lambda x: x.flatten()),
    ]
)
test_transforms = transforms.Compose(
    [
        transforms.ToTensor(),
        transforms.Normalize(CIFAR10_MEAN, CIFAR10_STD),  # 这个均值和标准差是全局的
        transforms.Lambda(lambda x: x.flatten()),
    ]
)
# 数据集和加载器
trainset = datasets.CIFAR10(
    "D:\\dataset", train=True, transform=train_transforms, download=False
)
testset = datasets.CIFAR10(
    "D:\\dataset", train=False, transform=test_transforms, download=False
)
trainloader = DataLoader(
    trainset, batch_size=BATCH_SIZE, shuffle=True, num_workers=0, pin_memory=True
)
# 测试集没必要shuffle
testloader = DataLoader(
    testset, batch_size=BATCH_SIZE * 2, shuffle=False, num_workers=0, pin_memory=True
)


# 模型
class EasyMLP(nn.Module):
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

    def forward(self, x):
        x = self.model(x)
        return x


def train_epoch(model, trainloader, criterion, optimizer):
    """训练一个epoch，返回avg loss和acc"""
    current_loss = 0.0
    correct = 0
    total = 0

    model.train()
    for data, label in trainloader:
        data, label = data.to(device), label.to(device)
        optimizer.zero_grad()
        output = model(data)  # output tensor shape (N,10)
        loss = criterion(output, label)
        loss.backward()
        optimizer.step()

        batch_size = label.size(0)
        total += batch_size
        # loss.item() 是 batch 内平均 loss，乘 batch_size 恢复总和
        current_loss += loss.item() * batch_size

        # predicted tensor shape (N)
        # label tensor shape (N)
        _, predicted = output.max(1)  # 按照dim=1取max，输出(value,indices)

        # bool tensor -> tensor shape (1) -> int
        correct += predicted.eq(label).sum().item()

    return current_loss / total, correct / total


def test(model, testloader, criterion):
    """测试整个测试集，返回avg loss和acc"""
    current_loss = 0.0
    correct = 0
    total = 0

    model.eval()
    with torch.no_grad():
        for data, label in testloader:
            data, label = data.to(device), label.to(device)
            batch_size = label.size(0)
            total += batch_size
            output = model(data)
            # loss.item() 是 batch 内平均 loss，乘 batch_size 恢复总和
            current_loss += criterion(output, label).item() * batch_size
            _, predicted = output.max(1)
            correct += predicted.eq(label).sum().item()

    return current_loss / total, correct / total


def main():
    print(f"设备：{device}")

    print(f"训练集数量：{trainset.__len__()}")
    print(f"测试集数量：{testset.__len__()}")

    model = EasyMLP().to(device)
    criterion = nn.CrossEntropyLoss()
    optimizer = optim.AdamW(model.parameters(), lr=LEARNING_RATE, weight_decay=1e-4)
    scheduler = optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=EPOCHS)
    print("模型结构：")
    print(model)

    # 训练
    train_loss, train_acc = [], []
    for epoch in range(1, EPOCHS + 1):
        loss, acc = train_epoch(model, trainloader, criterion, optimizer)
        train_loss.append(loss)
        train_acc.append(acc)

        # 每个 epoch 结束后步进 scheduler
        scheduler.step()

        print(
            f"Epoch:{epoch:3d}/{EPOCHS} | Loss:{loss:.4f} | Acc:{acc:.4f} | LR:{scheduler.get_last_lr()[0]:.6f}"
        )

    # 测试
    test_loss, test_acc = test(model, testloader, criterion)
    print(f"\n测试集  Loss:{test_loss:.4f}  Acc:{test_acc:.4f}")

    # 绘图并保存
    fig, (ax_loss, ax_acc) = plt.subplots(1, 2, figsize=(14, 5))
    epochs_range = range(1, EPOCHS + 1)

    # 左图：Loss
    ax_loss.plot(epochs_range, train_loss, color="tab:red")
    ax_loss.set_xlabel("Epoch")
    ax_loss.set_ylabel("Loss")
    ax_loss.set_title("Training Loss")
    ax_loss.grid(True, alpha=0.3)
    # 右图：Accuracy
    ax_acc.plot(epochs_range, train_acc, color="tab:blue")
    ax_acc.set_xlabel("Epoch")
    ax_acc.set_ylabel("Accuracy")
    ax_acc.set_title("Training Accuracy")
    ax_acc.grid(True, alpha=0.3)

    fig.suptitle("CIFAR-10 MLP Training")
    fig.tight_layout()
    plt.savefig("CIFAR10_MLP_training.png", dpi=150)


if __name__ == "__main__":
    main()
```