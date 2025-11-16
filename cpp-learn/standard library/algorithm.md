# STD Library `algorithm`

丰富的常用函数。

## 常用API

### `sort` 排序函数

```cpp
bool cmp(const int x1, const int x2)
{
	return x1>x2;
}

vector<int> arr={3,6,1,23,6,12,9};
sort(arr.begin(),arr.end()); // 默认是升序
sort(arr.begin(),arr.end(),cmp); // 使用自定义的比较函数
```

### `reverse` 反转函数

```cpp
vector<int> arr={3,6,1,23,6,12,9};
reverse(arr.begin(),arr.end());
```

### `find` 搜索函数

```cpp
vector<int> arr={3,6,1,23,6,12,9};
vector<int>::iterator it;
it=find(arr.begin(),arr.end(),23);  // 找得到则返回该位置的it，找不到则返回arr.end()

// 普通数组也可以使用
int myints[] = { 10, 20, 30, 40 };
int *p;
p = find (myints, myints+4, 30); // begin end target
```

### `count` 计数函数

```cpp
vector<int> arr={3,6,1,23,6,12,9};
int cnt=count(arr.begin(), arr.end(), 6); // 返回值等于6的元素个数
```

### `unique` 去除掉多余元素

需要配合`sort`函数使用。

```cpp
vector<int> arr={3,6,3,23,6,3,23};
sort(arr.begin(),arr.end());
vector<int>::iterator it;
it = unique(arr.begin(), arr.end());  // 无法修改arr.size()和arr.end()

// 若要修改，额外执行如下语句
arr.resize(distance(arr.begin(), it));
// 或者
arr.assign(arr.begin(), it);
```

### `min` `max` 求两个元素中更小/更大的一个

```cpp
int ret = min(1,2);
char ret = min('a','z');
float ret = min(3.14,2.73);

int ret = max(1,2);
char ret = max('a','z');
float ret = max(3.14,2.73);
```

### `min_element` `max_element` 求一个数组或容器中最小/最大的元素

```cpp
bool cmp(const int x1, const int x2)
{
	return x1<x2;
}

int myints[] = {3,7,2,5,6,4,9};
int min=*min_element(myints,myints+7);
int max=*max_element(myints,myints+7);

// 也可以使用自定义的比较函数
int min=*min_element(myints,myints+7,cmp);
int max=*max_element(myints,myints+7,cmp);
```