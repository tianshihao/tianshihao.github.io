+++
date = '2026-12-25T11:37:00+08:00'
draft = false
title = '第 4 讲　反向传播到底在传什么'
description = '前向算出损失，反向算出梯度，优化器更新参数。'
series = ['大模型训练入门']
series_weight = 40
tags = ['神经网络', 'LLM']
toc = true

[[resources]]
src = 'backward.png'
params.density = 3
+++

**反向传播（Backpropagation）从损失出发，沿前向计算的相反顺序，逐步算出损失对各个参数的偏导数。** 在单输入模型中，这条路径从损失经过误差、预测值，最后分到权重和偏置。到达变量 $z$ 时，传来的是 $\partial L/\partial z$，表示损失 $L$ 对 $z$ 的变化率。反向传播结束时，参数的梯度已经算出，参数本身还没有更新。

## 1. 为什么叫反向传播

模型为 $\hat y=wx+b$，损失为 $L=(\hat y-y)^2$。样本是 $x=3$、$y=10$，初始权重 $w=2$、偏置 $b=1$。

把带符号的预测误差记作 $u=\hat y-y$。前向传播（Forward Propagation）依次计算预测、误差和损失。这些量之间的依赖关系构成计算图（Computational Graph）。

$$
(w,b)\longrightarrow\hat y\longrightarrow u\longrightarrow L \tag{1}
$$

求梯度时先看式（1）的最后一步。损失由误差算出，误差由预测值算出，预测值又依赖权重和偏置。因此计算导数时沿同一组依赖关系反向走。

$$
L\longrightarrow u\longrightarrow\hat y\longrightarrow(w,b) \tag{2}
$$

下表的前向列按式（1）从上往下读，反向列按式（2）从下往上读。$x$ 和 $y$ 是给定的样本数据，这里只求两个可训练参数的梯度。

| 变量 | 前向数值 ↓ | 反向导数 ↑ |
|---|---|---|
| 权重、偏置 | $w=2$、$b=1$ | $-18$、$-6$ |
| 预测值 | $\hat y=2\times3+1=7$ | $\partial L/\partial\hat y=-6$ |
| 误差 | $u=7-10=-3$ | $\partial L/\partial u=-6$ |
| 损失 | $L=(-3)^2=9$ | $\partial L/\partial L=1$ |

**从下往上算一遍表格的右列。** 每往上走一步，就把刚算出的梯度乘以这一步的局部导数（Local Derivative），也就是前向运算的输出对输入的导数。

1. **从损失 $L$ 开始。** 表格最下面一行有两个数。左边的 $9$ 是损失值，右边的 $1$ 是损失对自身的导数 $\partial L/\partial L=1$。反向传的是梯度，所以从 $1$ 开始，不把 $9$ 往上传。
2. **从 $L$ 回到误差 $u$。** 前向做了平方 $L=u^2$。把误差那一行的 $u=-3$ 代入，得到局部导数 $\partial L/\partial u=2u=2\times(-3)=-6$。乘上传来的 $1$，这一行填 $1\times(-6)=-6$。
3. **从 $u$ 回到预测值 $\hat y$。** 前向做了减法 $u=\hat y-10$。减去常数不改变斜率，所以 $\partial u/\partial\hat y=1$。用误差那一行传来的 $-6$ 乘以 $1$，得到 $\partial L/\partial\hat y=(-6)\times1=-6$。
4. **从 $\hat y$ 分别回到 $w$ 和 $b$。** 把 $x=3$ 代入 $\hat y=wx+b$，得到 $\hat y=3w+b$。两条路都从预测值处的 $-6$ 出发。
   - 固定 $b$，权重 $w$ 的系数是 $3$，所以 $\partial\hat y/\partial w=3$，得到 $\partial L/\partial w=(-6)\times3=-18$。
   - 固定 $w$，偏置 $b$ 的系数是 $1$，所以 $\partial\hat y/\partial b=1$，得到 $\partial L/\partial b=(-6)\times1=-6$。

表格最上面一行的 $-18$ 和 $-6$ 分别属于两个参数。只有多条路径回到同一个变量时，才把它们对这个变量的梯度贡献相加。

## 2. 从损失传回预测值

假设前向一步由 $a$ 算出 $z$。反向时已经知道损失对 $z$ 的导数，再乘上这一步的局部导数（Local Derivative），就得到损失对 $a$ 的导数。这是链式法则（Chain Rule）在一条路径上的用法。

$$
\frac{\partial L}{\partial a}
=\frac{\partial L}{\partial z}\cdot\frac{\partial z}{\partial a} \tag{3}
$$

### 2.1 起点在损失

$L=9$ 是前向算出的损失值。反向从 $\partial L/\partial L=1$ 开始，因为 $L$ 每增加一点，它自身就增加同样的量。这个 1 和损失值是 9 还是 5.76 无关。

### 2.2 经过平方，回到误差

前向最后一步是 $L=u^2$。平方在 $u=-3$ 处的局部导数为 $2u=-6$。按式（3），从起点传来的 1 乘以这个局部导数，得到

$$
\frac{\partial L}{\partial u}=1\times2\times(-3)=-6 \tag{4}
$$

### 2.3 经过减法，回到预测值

前向这一步是 $u=\hat y-y$。目标 $y=10$ 固定，预测值增加多少，误差就增加多少，所以 $\partial u/\partial\hat y=1$。把损失对预测值的偏导数记作 $g$，由式（3）得到

$$
g=\frac{\partial L}{\partial\hat y}
=\frac{\partial L}{\partial u}\cdot\frac{\partial u}{\partial\hat y} \tag{5}
$$

将式（4）算出的 $-6$ 和局部导数 $1$ 代入式（5），得到 $g=(-6)\times1=-6$。

这个 $-6$ 怎么理解？预测值在 7 附近增加 $0.01$，损失大约会改变 $-6\times0.01=-0.06$。直接验算，预测值为 $7.01$ 时损失为 $8.9401$，比原来少了 $0.0599$。

**只知道损失为 9，能倒推出梯度吗？** 目标同样是 10，若预测为 13，损失也等于 9，但 $g=2(13-10)=+6$。反向计算要用到前向过程中的信息，保留带符号的误差 $u$ 就能分清这两种情况。

## 3. 为什么权重和偏置收到不同的梯度

在 $\hat y=wx+b$ 这一步，预测值同时依赖 $w$ 和 $b$。两条路径都用式（5）算出的 $g=-6$，再乘以各自的局部导数。

![损失处从 1 开始，经平方得到误差处的负 6，经减法得到预测值处的负 6，分别乘以 3 和 1 得到两个参数的梯度](backward.png)

**权重这一路**　保持 $b$ 不动，$w$ 增加 $0.01$，预测值就增加 $3\times0.01$，因为 $x=3$。

$$
\begin{aligned}
\frac{\partial L}{\partial w}
&=g\cdot\frac{\partial\hat y}{\partial w}=g\cdot x \\\\
&=(-6)\times3=-18
\end{aligned} \tag{6}
$$

**偏置这一路**　保持 $w$ 不动，$b$ 增加 $0.01$，预测值也增加 $0.01$。

$$
\begin{aligned}
\frac{\partial L}{\partial b}
&=g\cdot\frac{\partial\hat y}{\partial b}=g\cdot 1 \\\\
&=(-6)\times1=-6
\end{aligned} \tag{7}
$$

式（6）和式（7）算出的两个偏导数就是梯度（Gradient）的两个分量。权重对应的分量是偏置的 3 倍，原因是输入值为 3。若输入变成 0，权重这一路的梯度就为 0，偏置仍可能有梯度。

到这里，反向传播结束，参数仍是 $w=2$、$b=1$。如果同一个参数通过多条路径影响损失，还要把各条路径对该参数的梯度贡献相加。

## 4. 检查损失、重算梯度和更新参数

在常见的 PyTorch 训练循环中，假设模型只有一个带偏置的线性层，输入和目标都是单元素 tensor，损失也是标量。

```python
optimizer.zero_grad()
prediction = model(x)
loss = (prediction - y).square().mean()
loss.backward()
optimizer.step()
```

| 操作 | 完成后能读到什么 |
|---|---|
| `optimizer.zero_grad()` | 清除上一次累积的参数梯度 |
| `model(x)` 和损失计算 | 当前参数对应的预测和损失 |
| `loss.backward()` | 梯度累积到参与求导的参数的 `.grad` 中 |
| `optimizer.step()` | 优化器根据梯度更新参数 |

**只想知道新损失**　用新参数再算一次预测和损失即可。更新参数后，刚才保存的 `loss` 仍是更新前的 9，读取它不会触发重新计算。

**想知道新梯度**　需要新参数处的导数。小模型可以直接代入已经推导好的公式 $g=2(\hat y-y)$、$\nabla L=(gx,g)^{\mathsf T}$。多层网络通常用反向传播高效计算各层梯度，共享中间结果。

**想改变参数**　普通梯度下降使用学习率和梯度计算更新量。仅调用 `loss.backward()` 不会把 $-18$ 和 $-6$ 写进权重和偏置。

## 5. 自测

样本仍为 $x=3$、$y=10$，模型为 $\hat y=wx+b$，损失为 $L=(\hat y-y)^2$。更新后 $w=2.18$、$b=1.06$。只算了一遍新损失，能否说参数中的 `.grad` 已经变成了新梯度？

<details>
<summary>展开答案</summary>

不能。新预测为 $7.6$，新损失为 $5.76$。前向计算没有把新梯度写入 `.grad` 。若上一步的梯度仍然保留，读到的可能还是 $(-18,-6)^{\mathsf T}$。

用新预测计算 $g=2(7.6-10)=-4.8$。这时权重的偏导数是 $-4.8\times3=-14.4$，偏置的偏导数是 $-4.8$。在独立的下一次训练迭代里，先清掉旧梯度，再对新损失做反向传播，就会得到这两个值。

</details>
