## 1. 内存分配相关的函数

### malloc, calloc, realloc, reallocarray, free

#### malloc

- 头文件：`stdlib.h`
- 函数原型：`void *malloc(size_t size)`
- 函数作用：分配指定大小字节的一块连续内存，并返回这块内存的头指针。 *注：分配的内存没有被初始化。*
- 使用例子：
```c
char *s = (char *)malloc(100);
// char *s = (char *)malloc(100*sizeof(char));
free(s);
```

#### calloc

- 头文件：`stdlib.h`
- 函数原型：`void *calloc(size_t nmemb, size_t size)`
- 函数作用：分配指定数量个指定大小字节的一块连续内存，并返回这块内存的头指针。 *分配的内存会被初始化为零。*
- 使用例子：
```c
char *s = (char *)calloc(100, sizeof(char));
free(s);
```

#### realloc, reallocarray

- 头文件：`stdlib.h`
- 函数原型
    - `void *realloc(void *ptr, size_t size)`
    - `void *reallocarray(void *ptr, size_t nmemb, size_t size)`
- 函数作用：
    - `realloc`：对ptr指向的已分配的内存块，重新分配指定大小字节的内存区域，并返回新内存区域的头指针。原来内存区域中的内容将被复制过去。  
    *注：1. ptr必须是malloc、calloc、realloc、reallocarray的返回值；2. realloc成功执行后，ptr将被系统回收，不用进行free操作；3. 返回的新指针可能与ptr一样（原空间可扩充）也可能不一样（原空间不可扩充）。*
    - `reallocarray`：对ptr指向的已分配的内存块，重新分配指定数量\*指定大小字节的内存区域，并返回新内存区域的头指针。原来内存区域中的内容将被复制过去。类似于`realloc(ptr, nmemb * size)`。 *注：同上。*
- 使用例子：
```c
char *s = (char *)malloc(10);
char *s_ex = (char *)realloc(s, 100);
char *s_exx = (char *)reallocarray(s_ex, 10, 100);

free(s_exx);
```

#### free

- 头文件：`stdlib.h`
- 函数原型：`void free(void *ptr)`
- 函数作用：释放之前malloc、calloc、realloc、reallocarray分配的空间。

### memset, memcpy

#### memset

- 头文件：`string.h`
- 函数原型：`void *memset(void *s, int c, int n)`
- 函数作用：用c填充s指向的内存区域的前n个字节。可以用来初始化数组。返回值是s。
- 使用例子：
```c
char str[100];
memset(str, 65, 5);
// memset(str, 'A', 5);
str[6] = '\0';
printf("%s\n", str); // output: AAAAA
```

#### memcpy

- 头文件：`string.h`
- 函数原型：`void *memcpy(void *dest, const void *src, size_t n)`
- 函数作用：从src指向的内存区域复制n个字节到dest指向的内存区域。返回值是dest。
- 使用例子：
```c
char str1[10]={0};
char str2[10]={0};
memset(str1, 'A', 10);
memcpy(str2, str1, 5);

printf("%s\n", str2); // output: AAAAA
```

## 2. 函数指针

假设有一个函数`int add(int a, int b);`，那么定义一个指针指向这个函数`int (*p)(int, int) = &add`，通过该指针调用这个函数`(*p)(1, 2);`。其实有挺多指得说的事情，具体就在下面的例子里说吧。

```c
int add(int a, int b) { return a+b; }

/* 定义一个函数指针 */*
int (*p)(int, int) = &add;
void(*p_1)(int, int) = (void *)&add;  // 也可进行类型转换
int (*p_2)(int, int) = add;  // 不用`&`也可以，因为函数名可以直接返回函数地址

/* 通过函数指针调用该函数 */
int res = (*p)(1, 2);
(*p_1)(1, 2);  // 由于是void类型，没有返回值
int res_2 = p_2(1, 2);  // 不用`(*p_2)`这样也可以
```

由于形式的多样性，又由于我还无法分清它们造成的影响有什么不同，因此我决定以后使用函数指针均采用第一种方式，也就是：`int (*p)(int, int) = &add;`和`(*p)(1, 2)`。细看发现函数指针和普通指针还是有挺大不同的，最大的不同就是声明、使用都得加`*`和`()`，声明时还得加参数类型，没有参数也需要括号。

## 3. 小端和大端，及小数据截取大数据

首先要理解以下概念：数据高位、数据低位、高地址、低地址。在`0x12345678`中`12`是数据高位，`78`是数据低位。假设`0x40009088`是一个地址，那么可以说`0x40009089`是高地址，`0x40009088`是低地址（一个字节对应一个地址）。

如果数据高位字节放在低地址，数据低位字节放在高地址，那么称之为大端存储；  
反之如果数据低位字节放在低地址，数据高位字节放在高地址，那么称之为小端存储（采用小端存储的机器多）。

[知乎](https://zhuanlan.zhihu.com/p/316347205)

## 4. struct

当你定义了一个struct并想声明一个对象时，必须在类型名前加`struct`关键字。在定义struct时加上`typedef`可以免去这一步。你产生疑惑的原因是如果你是在cpp中用struct，你并不需要在声明变量时加`struct`关键字，但如果你写的是C，你就必须遵循这个规范。具体看下面例子。

```c
/* in C language*/
struct Apple {
	int a;
};

struct Apple a0; // valid
Apple a0; // invalid

typedef struct Pear {
	int a;
}Pear;

Pear p0; // valid

/* in CPP language */
struct Apple {
	int a;
}

Apple a0; // valid
```

## 5. typedef

下面介绍`typedef`关键字的两种用法，具体解释见注释的内容。

```c
typedef unsigned char BYTE;  // 为类型取一个新名字
typedef void (*FP)();  // 方便函数指针的声明

void foo() { ... }

BYTE a = 0xFF;

FP fp = &foo;
fp();
```

`#define`与`typedef`进行比较：
- typedef 仅限于为类型定义符号名称，#define 不仅可以为类型定义别名，也能为数值定义别名，比如您可以定义 1 为 ONE
- typedef 是由编译器执行解释的，#define 语句是由预编译器进行处理的

---

# ut

1.
```c
#include <stdio.h>

int main ()
{
    printf("12345");
    while(1)
    {

    }

    return 0;
}
```
为什么 12345 无法显示？

2.
```c
char str[100];
str="hello."; // error! str无法无法分配！

char *str;
str="hello"; // 可以！
```

3.
```c
extern global_variable_0 = 0; // error! 会导致重复定义

extern global_variable_0; // yes!
```

4.
结构体里放函数、函数指针，linux内核源码中看到过，请总结。
ps：我记得我好像在pc1上的linux子系统中写了demo？

5.
string的find操作，请总结。
