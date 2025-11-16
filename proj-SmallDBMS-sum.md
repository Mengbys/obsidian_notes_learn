# 项目：SmallDBMS技术总结

关键技术：bison、flex、boost串行化。

## bison和flex的作用

flex的源文件为`.l`文件，负责将输入的各个字符串映射为token。bison的源文件为`.yy`文件，负责定义token，并定义不同的token组合所触发的函数。

flex会将`.l`文件转换为`.c`文件，而bison则会将`.yy`文件转换为`.c`文件。

## boost串行化

```cpp
#include <fstream>
#include <boost/archive/text_iarchive.hpp>
#include <boost/archive/text_oarchive.hpp>

// 假设有一个类叫做Apple，它有两个对象apple1和apple2
Apple apple1, apple2;
// 往一个文件中写apple1的数据
ofstream ofile("apple1.txt");
text_oarchive oa(ofile);
oa<<apple1;
// 从一个文件中读取一个Apple对象的数据，并将其赋给apple2
ifstream ifile("apple2.txt");
stringstream ss;
string strr;
getline(ifile, strr);
ss<<strr;
text_iarchive ia(ss);
ia>>apple2;
```

---

## 项目难点

1. 从0开始学习bison、flex和boost串行化功能的用法
2. 在bison源文件中定义符合SQL语法的语法树
3. 如何将“数据库”、“表单”、“记录”这些概念封装成C++中的类