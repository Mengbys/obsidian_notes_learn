# Standard Library `vector`

这一类数据结构被称之为容器。vector是最像数组（array）的容器，比如它和数组都可以用方括号来索引自己的元素。但是与数组不同的是，vector的大小是动态分配的，这或许就是它最大的特性吧。

虽然vector和数组用起来很像，但是vector会比数组更耗内存（大小差不多时），这是它的动态内存管理机制所带来的弊端。

比起其他的一些容器，如[[deque]]，[[list]]，[[foward_list]]，vector在访问元素和在末尾添加、去除元素上更有效率，但是在末尾外插入、删除元素时，vector就比不上其他的容器了。

### 1. 构造vector对象

```cpp
std::vector<int> first;                                 // 构造空的vector对象
std::vector<int> second (4,100);                        // 有4个元素，都是100
std::vector<int> third (second.begin(), second.end());  // 根据iter进行构造
std::vector<int> fourth (third);                        // 复制别的vector对象

// 根据数组进行构造
int myints[] = {16,2,77,29};
std::vector<int> fifth (myints, myints + sizeof(myints) / sizeof(int) );

// 补一个
std::vector<int> sixth(10);  // 构造一个有10个元素的vector对象，全是0

// 再补一个
std::vector<int> seventh={1,2,3,4,5};
```

### 2. 遍历vector对象

```cpp
int array[] = {1, 2, 3, 4};
std::vector<int> v(array, array + sizeof(array) / sizeof(int));

// 方法 1
for(std::vector<int>::iterator it = v.begin(); it != v.end(); it++)
	std::cout << *it;
std::cout << '\n';

// 方法 2
for(int i = 0; i < v.size(); i++)
	std::cout << v[i];
std::cout << '\n';

// 反向遍历
for(std::vector<int>::reverse_iterator rit = v.rbegin(); rit!=v.rend(); rit++)
	std::cout << *rit;
std::cout << '\n';

// 方法3，用data
for(int *p = v.data(), i = 0; i < v.size(); i++, p++)
	std::cout << *p;
std::cout << '\n';
```

### 3. iterators

iterator（迭代器）的作用有点像指针，但是又不能和指针完全划等号。

| 名字        | 作用                                                             |
| ----------- | ---------------------------------------------------------------- |
| **`begin`** | 返回指向vector头部元素的迭代器                                   |
| **`end`**   | 返回指向vector尾部再后面一个元素的迭代器                         |
| `rbegin`    | r的意思是reverse。返回指向vector尾部元素的迭代器                 |
| `rend`      | 返回指向vector首部再前一个元素的迭代器，这两个可以类比一下python |
| `cbegin`    | c的意思是const。与`begin`相同，但是不能通过迭代器修改元素的值    |
| `cend`      | 与`end`相同，但是不能通过迭代器修改元素的值                      |
| `crbegin`   | 与`rbegin`相同，但是不能通过迭代器修改元素的值                   | 
| `crend`     | 与`rend`相同，但是不能通过迭代器修改元素的值                     |

具体用例：

```cpp
using namespace std;

int array[]={1,2,3,4};
vector<int> v(array,array+4);

*v.begin();    // 1
*(v.end()-1);  // 4
*v.rbegin();   // 4
*(v.rend()-1); // 1
*v.cbegin();   // 1
*(v.cend()-1); // 4

// 使用rbegin和rend来遍历vector对象
for(vector<int>::reverse_iterator rit=v.rbegin(); rit!=v.rend(); rit++)
	cout<<*rit<<' ';
```

### 4. vector 大小相关

| 名字            | 作用                                 |
| --------------- | ------------------------------------ |
| **`size`**      | vector对象的元素个数                 |
| `max_size`      | vector对象的最大大小                 |
| `capacity`      | vector对象已经分配的空间大小         |
| **`empty`**     | vector对象是否为空                   |
| `resize`        | 更改vector对象的大小                 |
| `reserve`       | 更改vector对象的最小容量（capacity） |
| `shrink_to_fit` | 更改vector的容量使之与大小（size）   |

`resize`其他要注意的点：
1. 调用方式：`resize(n)`或`resize(n,v)`
2. 如果给定的大小n比之前的大小小，那么只保留前n个元素
3. 如果给定的大小n比之前的大小大，那么用0或者v进行扩展

还有，`reserve`的调用方式是`reserve(n)`，其余函数的调用方式均是：`FUNC_NAME()`。

### 5. 访问vector元素

| 名字       | 作用                                               |
| ---------- | -------------------------------------------------- |
| 操作符`[]` | 和数组一样，用来访问某个位置的元素                 |
| `at`       | 同上，但是是函数的形式                             |
| `front`    | 返回vector对象的首位元素                           |
| `back`     | 返回vector对象的末尾元素                           |
| `data`     | 返回一个vector对象类型的，指向vector对象首位元素的 | 

### 6. 对vector对象进行操作

| 名字           | 作用                                   |
| -------------- | -------------------------------------- |
| `assign`       | 重新设置vector对象的内容               |
| `push_back`    | 添加元素到vector对象末尾               |
| `pop_back`     | 删除最后一个元素                       |
| `insert`       | 往vector对象中插入元素                 |
| `erase`        | 删除vector对象中的一个或连续的几个元素 |
| `swap`         | 交换两个vector对象                     |
| `clear`        | 删除vector对象的所有元素               |

`assign`函数的调用方法：
1. `vec.assign(n,v)` vector对象变为n个v
	如果n的大小比原来小，那么size变为n，但是capacity不变；
	如果n的大小比原来大，那么size和capacity均变为n
2. `vec.assign(it_begin,it_end)` vector对象变为`[*it_begin ... *(it_end-1)]`
	`it_begin`和`it_end`可以是迭代器也可以是指针

`insert`函数的调用方法：
1. `vec.insert(pos,v)` 
	pos是迭代器对象，v是值。这里是向vector对象的位置pos上插入值v
2. `vec.insert(pos,n,v)`
	n是数目，v是值。这里是向vector对象的位置pos上插入n个v
3. `vec.insert(pos,it_begin,it_end)`
	向vector对象的位置pos上插入一段序列，插入的序列是`[*it_begin ... *(it_end-1)]`
4. 返回值是指向新插入的第一个元素的迭代器

	“向vector对象的位置pos上插入...”的另一种说法是：“在vector对象的位置pos的元素前插入...”。其实就是为了保证插入后的元素的位置在pos上

`erase`函数的调用方法：
1. `vec.erase(pos)` pos是迭代器。这里是删除vector对象的第pos个元素
2. `vec.erase(it_begin,it_end)`it_begin和it_end是迭代器对象。这里是删除vector对象中从it_begin到it_end-1的元素
3. 返回值是指向被删除元素的后一个元素的迭代器

`swap`函数的调用方法：`vec1.swap(vec2)`

`clear`函数的使用说明：
size会变为0，但是capacity不一定会变为0。如果想确保vector对象的size、capacity均变为0，使用如下方法：`std::vector<T>().swap(vec)`

### 7. 对vector对象使用比较运算符

可用运算符如下所示：
`==` `!=` `>` `>=` `<` `<=`

### 8. vector对象中的元素地址是否连续

是的。需要认清的一点是：vector只存储一个指向一段连续地址空间的指针。设想有一个大小为10的vector，它的每一个元素都是一个包含10个int数据的vector。那么，外部vector只存储一个指针，这个指针指向一段连续的地址空间，这一段连续的地址空间又存储着10个指针。每个指针又分别指向一段连续的地址空间，每一段连续的地址空间上存储着10个int数据。

之前你的疑惑：当一个struct或class中包含vector类型的成员时，如何界定struct、class对象的大小？是否时动态变化的？现在可以解答了。vector成员的大小实际上就是一个指针大小。