# LeNet

最早的卷积网络，LeNet。

## 使用LeNet做手写数字识别

用LeNet做手写数字识别，该网络图如下所示：
![[Pasted image 20220602172540.png]]

### LeNet的结构

#### LeNet的PyTorch实现

```python
net = nn.Sequential(
    nn.Conv2d(1, 6, kernel_size=5, padding=2), nn.Sigmoid(),
    nn.AvgPool2d(kernel_size=2, stride=2),
    nn.Conv2d(6, 16, kernel_size=5), nn.Sigmoid(),
    nn.AvgPool2d(kernel_size=2, stride=2),
    nn.Flatten(),
    nn.Linear(16 * 5 * 5, 120), nn.Sigmoid(),
    nn.Linear(120, 84), nn.Sigmoid(),
    nn.Linear(84, 10))
```

#### LeNet的简化结构

<center>
	<img src="D:\我的坚果云\我的坚果云\workspace_cloud\obnotes\atta\Pasted image 20220606151048.png"/>
</center>

#### LeNet的详细执行流程

![[1654500062582.jpg]]


## ut

1. LeNet与LetNe-5的关系？目前的理解：LeNet与LeNet-5是同一个东西

---
更多：[[AlexNet]]