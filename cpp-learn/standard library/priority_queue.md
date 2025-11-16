# STL priority_queue

优先队列，也就是堆。头文件是 `queue`。

**使用例子1：**

```cpp
vector<int> vec={8,1,4,9,6};
priority_queue<int> pq;

for(auto &p:vec) pq.push(p);
while(!pq.empty())
{
	cout<<pq.top()<<endl;
	pq.pop();
}
```

**使用例子2：**

```cpp
priority_queue<int,deque<int>,greater<int>> min_heap;
```

在这个声明语句中，中间的三个参数：

- `int`：堆里面的元素类型。
- `deque<int>`：堆的底层容器，默认是 `vector`。
- `greater<int>`：堆的比较方法，是一个函数对象，默认是 `less`。

如何使用自己写的函数对象？

```cpp
struct CMP1
{
    bool operator()(const int &lhs,const int &rhs)
    {
        return lhs<rhs;
    }
};

struct CMP2
{
    bool operator()(const int &lhs,const int &rhs)
    {
        return lhs>rhs;
    }
};

priority<int,vector<int>,CMP1> max_heap;
priority<int,vector<int>,CMP2> min_heap;
```