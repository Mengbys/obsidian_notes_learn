# Standard Library `list`

list就是双向链表。它可以在常数时间内对任意位置完成插入和删除操作。遍历和反向遍历同样也是常数时间。不同于list，[[foward_list]]是单向链表，它的空间开销更小并且效率更高。

和别的序列容器（如：[[vector]]，[[array]]，[[deque]]）相比，list在插入、删除和移动元素上效率更高。list和foward_list的主要缺点是，它们访问特定元素时的开销更大，是线性时间复杂度。除此之外，list还需要用额外的内存存储指针。

## 1. 构造

```cpp
using namespace std;
list<int> first;                               // “空”构造
list<int> second(4, 100);                      // “n个v”构造
list<int> third(second.begin(), second.end()); // “range”构造
list<int> fourth(third);                       // “copy”构造

// 根据数组构造
int myints[] = {16,2,77,29};
list<int> fifth(myints, myints+4);

// 补一个
list<int> sixth(10); // 10个0

// 再补一个
list<int> seventh={1,2,3,4,5}; // 真的对吗？在mac上编译会报错
```

## 2. 遍历

只能用迭代器进行遍历了。

```cpp
int myints[] = {1, 2, 3, 4, 5};
list<int> l(myints, myints + 5);

for(list<int>::iterator it = l.begin(); it != l.end(); it++)
	cout << *it << ' ';
cout << '\n';
```

## 3. 迭代器

`begin` `end` `rbegin` `rend` `cbegin` `cend` `crbegin` `rcend` 与vector中的一样。

## 4. 大小相关

`empty` `size` `max_size` 与vector中的一样。

## 5. 访问元素

只有`front` `back`。作用与vector中的一样。

## 6. 对list对象进行修改

`assign` 重新对list对象进行赋值。
`push_front` `pop_front` 在list的头部进行添加和删除操作。
`push_back` `pop_back` 在list的尾部进行添加和删除操作。
`insert` 对list插入一个或多个元素。
`erase` 对list删除一个或多个元素。
`swap` 交换两个list对象。
`resize` 扩大或缩小list对象。
`clear` 删除list的所有元素。

以上函数的具体使用方法与vector类似。

## 7. list对象的进阶操作

| 名字        | 作用                                 |
| ----------- | ------------------------------------ |
| `splice`    | 在list对象之间转移元素               |
| `remove`    | 删除list中所有值等于参数值的元素     |
| `remove_if` | 用bool函数来定义要删除的list中的元素 |
| `unique`    | 删除值多余的函数                     |
| `merge`     | 合并两个已经排序好的list对象         |
| `sort`      | 对list对象进行排序                   |
| `reverse`   | 反转list中的对象                     | 

#### `splice`函数的调用方法：
`list1.splice(pos, list2)` 在list1的pos位置插入list2。
`list1.splice(pos1, list2, pos2)` 在list1的pos1位置插入list2在pos2的元素。
`list1.splice(pos1, list2, pos2, pos3)` 在list1的pos1位置插入list2从pos2到pos3的所有元素。

注意：`splice`的插入本质是元素的__转移（transfer）__。

#### `remove`函数的调用方法：
`ls.remove(89)` 删除ls中所有值等于89的元素。

#### `remove_if` 函数的调用方法：
```cpp
#include <iostream>
#include <list>

// a predicate implemented as a function:
bool single_digit (const int& value) { return (value<10); }

// a predicate implemented as a class:
struct is_odd {
  bool operator() (const int& value) { return (value%2)==1; }
};

int main ()
{
  int myints[]= {15,36,7,17,20,39,4,1};
  std::list<int> mylist (myints,myints+8);   // 15 36 7 17 20 39 4 1

  mylist.remove_if (single_digit);           // 15 36 17 20 39

  mylist.remove_if (is_odd());               // 36 20

  std::cout << "mylist contains:";
  for (std::list<int>::iterator it=mylist.begin(); it!=mylist.end(); ++it)
    std::cout << ' ' << *it;
  std::cout << '\n';

  return 0;
}
```

现在我只能理解第一种使用方法：`ls.remove_if(bool_func_name)`，其中`bool_func_name`是bool类型函数。对于ls中的所有元素调用这个bool函数，如果返回真，那么删除这个元素，反之则保留。

#### `unique`函数的调用方法

有两种使用方法，一种是带参数的，另一种是不带参数的。
带参数的方法，直接调用就是了：`ls.unique()`。调用之后，会去除掉ls中多余的元素，使得ls中的每个元素都是唯一的。

带参数的方法，传入的参数是一个函数的名字（或者类，这个我不是很懂，同`remove_if`），这个函数（bool类型的）用于定义你自己的`unique`。也就是说，你用这个函数来定义list对象中的两个元素满足什么条件就是相同的。下面是一个具体的用例：

```cpp
bool same_integral_part (double first, double second)
{ return ( int(first)==int(second) ); }

int main ()
{
  double mydoubles[]={ 12.15,  2.72, 73.0,  12.77,  3.14,
                       12.77, 73.35, 72.25, 15.3,  72.25 };
  std::list<double> mylist (mydoubles,mydoubles+10);
  
  mylist.sort();             //  2.72,  3.14, 12.15, 12.77, 12.77,
                             // 15.3,  72.25, 72.25, 73.0,  73.35

  mylist.unique();           //  2.72,  3.14, 12.15, 12.77
                             // 15.3,  72.25, 73.0,  73.35

  mylist.unique (same_integral_part);  //  2.72,  3.14, 12.15
                                       // 15.3,  72.25, 73.0

  return 0;
}
```

#### `sort`函数的调用方法

和`unique`一样`sort`也是两种调用方法，一种带参数，一种不带参数。
不带参数的`sort`调用方法是：`ls.sort()`。由于不带参数的`sort`默认使用`<`作为比较器，所以得到的结果是升序的。

带参数的`sort`就是让你可以自定义排序的方式。那个参数就是一个函数的名字（bool类型的），以下是一个用例。

```cpp
bool my_cmp(const int &v1, const int &v2)
{
    return v1 % 10 <= v2 % 10;
}

int main()
{
    int myints[] = {13, 2, 456, 112, 55, 9};
    list<int> lst(myints, myints + 6);

    display_lst(lst); // 13 2 456 112 55 9
    lst.sort(my_cmp);
    display_lst(lst); // 112 2 13 55 456 9
    
    return 0;
}
```

注意区分：`algorithm`库中也有一个`sort`函数，它的一个使用过程如下所示：

```cpp
int myints[] = {13, 2, 456, 112, 55, 9};
vector<int> vec(myints, myints + 6);

sort(vec.begin(), vec.end());
// or
sort(vec.begin(), vec.end(), cmp); // cmp是一个排序函数
```

注意：`algorithm`中的`sort`函数可用于`vector`对象、`deque`对象，不能用于`list`对象，会报错。关于这个`algorithm`库的知识将在之后的[[algorithm]]进行整理。

#### `merge`函数的调用方法

`merge`同样有两种调用方法，第一种是不带参数的调用，第二种是带一个cmp函数名字作为参数的调用。使用`merge`函数的前提是两个list对象都已经排序好了。

下面是不带参数的调用：

```cpp
list1.sort();
list2.sort();
list1.merge(list2);
// 现在list2为空
```

下面是带参数的调用：

```cpp
bool cmp(int v1, int v2)
{
	return (int(v1)<int(v2));
}

list1.sort(cmp);
list2.sort(cmp);
list1.merge(list2, cmp);
// list2现在为空
```

#### `reverse`函数的调用方法

`lst.reverse()`

## 8. 比较运算符

`==` `!=` `>` `>=` `<` `<=` 与vector一模一样。

### 9. 小结

感觉list最具特色的就是：`remove` `remove_if` `unique` `sort` `merge`这几个函数，应该会很有用。