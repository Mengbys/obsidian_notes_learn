# STD Library `string`

更好的对字符串进行处理。

## 常用API

### 1. `c_str`

```cpp
string str = "hello world";
char *cstr = str.c_str();
```

### 2. find function

| function            | statement                                |
| ------------------- | ---------------------------------------- |
| `find`              | 找到给定子串第一次出现的位置             |
| `rfind`             | 找到给定子串最后一次出现的位置           |
| `find_first_of`     | 找到第一个在给定字符集中的字符的位置     |
| `find_last_of`      | 找到最后一个在给定字符集中的字符的位置   |
| `find_first_not_of` | 找到第一个不在给定字符集中的字符的位置   |
| `find_last_not_of`  | 找到最后一个不在给定字符集中的字符的位置 |

下面只简单说说`find`和`rfind`的用法：

```cpp
string str ("There are two needles in this haystack with needles.");
string str2 ("needle");
unsigned int pos = str.find(str2);
unsigned int pos2 = str.rfind(str2);
```

### 3. `substr`

```cpp
string str = "abc def ghi";
string subs = str.substr(4, 3);
string subs_1 = str.substr(4);
cout << subs << endl;  // "def"
cout << subs_1 << endl;  // "def ghi"
```

### 4. `replace`

```cpp
string str = ...
string str2 = ...
// use position
str.replace(9,5,str2); // str从第9个字符开始，将连续的5个字符替换成str2
str.replace(19,6,str2,7,6); // str从第19个字符开始，将连续的6个字符替换成：str2从第7个字符开始，连续的6个字符组成的子串
str.replace(8,6,str2,7); // str从第8个字符开始，将连续的6个字符替换成str2从头开始的7个字符
str.replace(22,1,3,'!'); // str从第22个字符开始，将1个字符替换成3个'!'
// use iterator
str.replace(it1,it2,str2);
str.replace(it1,it2,str2,7);
str.replace(it1,it2,3,'!');
str.replace(it1,it2,it3,it4); // it1 it2属于str，it3 it4属于另一个字符串

// 搞这么多干嘛？记住这两种就得了
str.replace(9,5,str2);
str.replace(it1,it2,str2);
```

### 5. 各种转换函数

| function name | statement                                       |
| ------------- | ----------------------------------------------- |
| `stoi`        | 将string转化为int，转化失败会导致程序执行错误   |
| `stof`        | 将string转化为float，转化失败会导致程序执行错误 |
| `to_string`   | 将各种各样的数字值转化为string                  | 

```cpp
string str_int="123";
int a=stoi(str_int);
string str_flo="3.14";
float b=stof(str_flo);

string str=to_string(123)+to_string(3.14)+to_string(3+7);
```