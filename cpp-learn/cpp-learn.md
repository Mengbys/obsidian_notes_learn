## Todo

1. 重温和强化文件操作
2. 重温和总结Small-DBMS项目
3. 重温C++的继承、多态
4. getline和cout一起使用的问题

- - -

## Notes

### 1. fstream相关

不行
```cpp
ifstream ifile;
ifile.open(file1);
// ...
ifile.open(file2);
// ...
```

而必须
```cpp
ifstream ifile;
ifile.open(file1);
// ...
ifile.close();
ifile.open(file2);
// ...
```

### 2. 递归相关

```cpp
vector<Port> port_array;
// ... build port_array ...

void travel1(vector<Port> port_array)
{
	if(...)
		return;
	travel1(port_array)
}

void travel2(vector<Port> &port_array)
{
	if(...)
		return;
	travel2(port_array)
}

void  main()
{
	// ...
	travel1(port_array);  // very slow
	travel2(port_array);  // normal
}

```

推测的原因是，travel1在递归的过程中会反复复制port_array，影响执行时间，也占用过多内存。

### 3. for初始化相关

```cpp
int cnt = 0;
for(int i = 0, cnt = 0; i < len; i++)
{
	if(i % 7 == 0)
		cnt++;
}
cout << cnt << endl;  // output: 0
```

因为`cnt++`中的cnt是for循环中的局部变量，`cout << cnt << endl`中的cnt是最开始定义的cnt。

### 4. cout控制对齐

```cpp
#include <iomanip>

string name="lxh";
string age="25";
string sex="male";

cout<<left<<setw(10)<<name;
cout<<setw(10)<<age;
cout<<setw(sex)<<male<<endl;
// output:
// lxh       25        male      
```

### 5. 结构体可以使用等号进行复制

```cpp
struct Foo
{
	int a;
	string b;
};

Foo foo = 
{
	.a = 10,
	.b = 'abs',
}

// copy structure
Foo foo_1 = foo; // ok
```

### 6. vector对象可以直接使用等号复制（多维的也同样可以）

```cpp
// 一维
vector<Foo> v(10, foo);
vector<Foo> v_1 = v;  // ok
vector<Foo> v_2(v);  // ok

// 二维
vector<vector<int> > vv;
vv.resize(3);
for(int i = 0; i < vv.size(); i++)
	vv[i].resize(3);
for(int i = 0; i < vv.size(); i++)
	for(int j = 0; j < vv.size(); j++)
		vv[i][j] = 3;

vector<vector<int> > vv_1 = vv;  // ok
vector<vector<int> > vv_2(vv);  // ok
```

### 7. `&`引用只能在C++中使用，在C用不了

```cpp
int a = 10;
int &ref = a;
```

### 8. 当没有写复制构造函数时，编译器会帮你生成默认复制构造函数

默认复制构造函数会完成数据成员的复制工作。

### 9. stack

当stack为空时，`stk.top()`会报错。


---

# new arrangement

需要对本页面进行重新整理。

## 求最大值

1. `int maxx=max(a,b)`，出现于C++98标准。
2. `int maxx=max({a,b,c})`，需要支持C++17标准。
3. `*max_element(vec.begin(),vec.end(),<cmp>)`，出现于C++98标准。