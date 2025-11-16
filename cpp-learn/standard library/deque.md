# Standard Library `deque`

deque就是双端队列（double-ended queue）。它也是一种可以动态变化的线性容器，很多用法都和[[vector]]一样。它最大的特性是它的对象在两端都可以插入、删除元素。

vector的对象中的元素在物理空间中是按顺序存储的，deque的对象中的元素则不同，它们是随机存储的。所以，不能使用~~迭代器或者~~指针使用偏移量进行元素的访问。

在性能方面，不同于vector，deque对象在头部和尾部进行插入和删除操作都很高效（vector只在尾部插入、删除元素时表现得好）。在序列很长时，deque对象的增长（grow）会比vector高效得多。但是，当在既不是头部也不是尾部的位置进行插入和删除操作时，deque相比于其他容器如[[list]]和[[foward_list]]表现得就差了。

### 1. 构造deque对象

和vector一模一样。

```cpp
std::deque<int> first;                                 // 默认，构造个空的
std::deque<int> second (4,100);                        // “n个v”构造
std::deque<int> third (second.begin(), second.end());  // “range”构造
std::deque<int> fourth (third);                        // “复制”构造

// 根据数组进行构造
int myints[] = {16,2,77,29};
std::deque<int> fifth (myints, myints + sizeof(myints) / sizeof(int) );

// 补一个
std::deque<int> sixth(10);  // 构造一个有10个元素的vector对象，全是0

//再补一个
std::deque<int> seventh={1,2,3,4,5};
```

### 2. 遍历deque对象 

```cpp
int array[] = {1, 2, 3, 4};
std::deque<int> v(array, array + sizeof(array) / sizeof(int));

// 方法 1
for(std::deque<int>::iterator it = v.begin(); it != v.end(); it++)
	std::cout << *it;
std::cout << '\n';

// 方法 2
for(int i = 0; i < v.size(); i++)
	std::cout << v[i];
std::cout << '\n';

// 反向遍历
for(std::deque<int>::reverse_iterator rit = v.rbegin(); rit!=v.rend(); rit++)
	std::cout << *rit;
std::cout << '\n';
```

### 3. 迭代器

`begin` `end` `rbegin` `rend` `cbegin` `cend` `crbegin` `crend` 和vector一模一样。

### 4. deque大小相关

`size` `max_size` `resize` `empty` `shrink_to_fit` 和vector一样。不一样的是deque没有`capacity`数据成员和`reserve`函数成员。

### 5. 元素访问

`operator []` `at` `front` `begin` 和vector一样。不一样的是deque没有`data`。除此之外还有 `back`，访问最后一个元素。

### 6. 修改deque对象相关

`assign` `push_back` `pop_back` `insert` `erase` `swap` `clear` 和vector一样。不一样的是deque多了：`push_front` `pop_front`。

`push_front` 在deque对象的头部添加元素。
`pop_front` 删除deque对象的头部的元素。___——这就是deque的特点所在吗！___

### 7. 对deque对象使用比较运算符

`==` `!=` `>` `>=` `<` `<=` 与vector一模一样。