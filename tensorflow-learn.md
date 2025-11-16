### 1. 张量不能执行不同类型数据的运算，而ndarray可以
```python
X1 = np.array([13]) / 255.0        # 成功
X2 = tf.constant([13]) / 255.0     # 报错
```