# Shell Script Learn Notes

<br>

### 1. 函数，使用默认参数值

```bash
foo()
{
	local value="$1-'Hello World'"
	echo $value
}

foo              # 输出“Hello World”
foo 'Happy Cat'  # 输出“Happy Cat”
```