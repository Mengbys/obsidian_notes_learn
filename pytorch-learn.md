1.
print(M[:,0:1])
取一个矩阵中的一个列作为一个新的矩阵

2.
nn.CrossEntropyLoss(y_hat, y)
参数1：预测的类别预测向量
参数2：真实的类别向量，如[0,0,0,0,1,0,0,0,0,0]
输出：损失值
计算过程：先对y_hat进行softmax操作，在将结果向量与y计算交叉熵

3.
nn.Flatten()
作用：将一批张量中的所有张量展平成一维张量
例子：
```python
net_flat = nn.Sequential(nn.Flatten())
X = torch.rand(256, 3, 3)
X_flat = net_flat(X)
X.shape, X_flat.shape
# output:
# (torch.Size([256, 3, 3]), torch.Size([256, 9]))