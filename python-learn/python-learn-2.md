# Python Learn Note Part 2

作为[[python-learn]]的补充，主要记录一些模块、函数的使用方法。

#### 1. What are functions?

Functions are reusable piece of codes.

Extend:
- Module: Reusable functions.
- Package: Reusable modules.

#### 2. Parameters and arguments

The names given in the function definition are called _parameters_ whereas the values you supply in the function call are called _arguments_.

#### 3. `sys.stdout.flush()`

When use `sys.stdout.flush()` after a `print`, Python will print all informaton stored in the _buffer_ immediatelly. Compare the examples below:

```python
import sys
import time
  
for i in range(10):
    print(i, end =' ')
    time.sleep(1)
```

It prints `0 1 2 3 4 5 6 7 8 9` simultaneously after 10 seconds.

```python
import sys
import time
  
for i in range(10):
    print(i, end =' ')
    sys.stdout.flush()
    time.sleep(1)
```

It print a number from `0` to `9` per second.

#### 4. 检查你当前使用的Python是Python3还是Python2

```python
>>> import sys
>>> sys.version_info
sys.version_info(major=3, minor=6, micro=0, releaselevel='final', serial=0)
>>> sys.version_info.major
3
```

#### 5. 输出log到文件中

使用`logging`模块。

```python
import logging

logging_file = 'ut.log'
print("Logging to", logging_file)

logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s : %(levelname)s : %(message)s',
    filename=logging_file,
    filemode='w',
)

logging.debug("Start of the program")
logging.info("Doing something")
logging.warning("Dying now")
```

输出：

```text
$ python stdlib_logging.py
Logging to ut.log

$ cat ut.log
2014-03-29 09:27:36,660 : DEBUG : Start of the program
2014-03-29 09:27:36,660 : INFO : Doing something
2014-03-29 09:27:36,660 : WARNING : Dying now
```

#### 5. 输出当前使用的计算机平台

```python
>>> import platform                                                                                                                      >>> platform.platform()                                                                                                                  'Linux-5.4.0-109-generic-x86_64-with-glibc2.29'                                                                                          >>> 
```

```python
>>> import platform
>>> platform.platform()
'Windows-10-10.0.19044-SP0'
>>>
```

#### 6. `os.getenv()`

`os.getenv()`可以获取当前系统的环境变量，比如：

```python
>>> os.getenv('HOME')
'/home/mengbys'
```

#### 7. `os.path.join`

`os.path.join()`可以把传过来的各个参数组装成一个路径字符串，路径的分隔符根据系统自适应。

```python
>>> str = os.path.join('~', 'ut.log')
>>> str
'~/ut.log'
```

```python
>>> str = os.path.join(os.getenv('HOMEDRIVE'),  os.getenv('HOMEPATH'), 'ut.log')
>>> str
'C:\\Users\\12048\\ut.log'
>>>
```

#### 8. Fastest way to swap two variables in Python

```python
>>> a = 5; b = 8
>>> a, b
(5, 8)
>>> a, b = b, a
>>> a, b
(8, 5)
```

#### 9. When only one statement in a block

可以直接写在一行，就像下面这样（但不建议这么做）。

```python
flag = True
if flag == True: print('Yes')

cnt = 10
while cnt > 0: cnt -= 1
```

#### 10. `lambda` statement

简而言之，`lambda`就是一句话的函数，我称它为“小函数”。下面是它的一个用例。

```python
>>> f = lambda a, b: a * b
>>> f(2, 3)
6
>>>
```

在`lambda`后，`:`前的是函数的参数，`:`后的是函数的执行块，只包含一条语句。函数的名字由`=`号前面定义。

下面是另一个用例。

```python
>>> pairs = [(1, 'one'), (2, 'two'), (3, 'three'), (4, 'four')]
>>> pairs.sort(key=lambda pair: pair[1])
>>> pairs
[(4, 'four'), (1, 'one'), (3, 'three'), (2, 'two')]
```

首先说明一下list的`sort`函数。顾名思义就是对list进行排序。而其中的`key`参数是一个排序函数，它告诉`sort`具体如何进行排序。比如下面就是一个简单的`key`排序函数的应用。

```python
def foo(i):
	return i[0]

pairs = [(3, 'three'), (1, 'one'), (4, 'four'), (2, 'two')]
pairs.sort(key=foo)
print(pairs)

# output: [(1, 'one'), (2, 'two'), (3, 'three'), (4, 'four')]
```

在这里我们根据list中的每个tuple的第一个元素的大小进行排序（默认是升序）。

以上这个过程可以使用`lambda`小函数，因为`foo`函数只有一句话。具体实现如下所示。

```python
f = lambda i: i[0]

pairs = [(3, 'three'), (1, 'one'), (4, 'four'), (2, 'two')]

pairs.sort(key=f)
# 也可以更直接，写成：
# pairs.sort(key=lambda i: i[0])

print(pairs)

# output: [(1, 'one'), (2, 'two'), (3, 'three'), (4, 'four')]
```

#### 11. List Comprehension

List Comprehension，列表填充，用来从一个已存在的list生成另一个list。下面是一个用例。

```python
listone = [2, 3, 4]
listtwo = [2*i for i in listone if i>2]
print(listtwo)

# output: [6, 8]
```

在`[2*i for i in listone if i > 2]`中，可以看成是3部分内容。第一部分是`2*i`，也就是从旧元素衍生新元素的具体操作；第二部分是`for i in listone`，这是我们在学习for-loop时的老朋友，用于迭代旧元素；第三部分是`if i>2`，这是对旧元素进行取舍的条件。

注意，如果单独使用`2*i for i in listone if i > 2`会报语法错误，必须放在方括号之中。毕竟是“列表”填充。

什么时候用`lambda`呢？当函数很简单并且很少被调用的时候可以使用。

#### 12. `assert` statement

`assert`用于检查一个表达式是否为真，当不为真是，抛出一个`AssertionError`的错误。

```python
>>> mylist = ['item']
>>> assert len(mylist) >= 1
>>> mylist.pop()
'item'
>>> assert len(mylist) >= 1
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AssertionError
```

#### 13. Decorators

修饰符`@XXX`的作用就是按照`XXX`对应的函数对修饰符`@XXX`下面的函数进行扩展（就像是“wrap”一样）。扩展的内容基本上是做一些检查工作。

下面是修饰符的一个用例，程序的目的是对两个数做除法，但要确保被除数不为0。

未使用修饰符的情况：

```python
def check(func):
    def inside(a, b):
        if b == 0:
            print('Can\'t divide by zero.')
            return
        func(a, b)

    return inside

def div(a, b):
    return a / b

div = check(div)
div(10, 0)

# output: Can't divide by zero.
```

使用修饰符来达到一样的效果：

```python
def check(func):
    def inside(a, b):
        if b == 0:
            print('Can\'t divide by zero.')
            return
        func(a, b)

    return inside

@check
def div(a, b):
    return a / b

div(10, 0)

# output: Can't divide by zero.
```

#### 14. Python执行系统命令

```python
command = 'ls'
os.system(command)
```