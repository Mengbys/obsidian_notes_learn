# STD Library `cctype`

有一些字符类型相关的便捷函数可以使用。

## 常用API

| function name | statement                    |
| ------------- | ---------------------------- |
| isalnum       | 检查一个字符是不是数字或字母 |
| isalpha       | 检查一个字符是不是字母       |
| isdigit       | 检查一个字符是不是数字       |
| islower       | 检查一个字符是不是小写字母   |
| isupper       | 检查一个字符是不是大写字母   |
| isspace       | 检查一个字符是不是空格       |
| tolower       | 将一个字母转化为小写字母     |
| toupper       | 将一个字母转化为大写字母     |

```cpp
char x = 'a';
if(islower(x))
	char res = toupper(x);
```
