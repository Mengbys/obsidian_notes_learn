# Python Learn Note

### 1. Bulit-in `help()` function

When you want to know something in Python, you can use the bulit-in `help()` function. For example, say you want to know the usage of `len()`, you may use `help('len')`. You can type `q` to exit help page.

### 2. When should I use comment? (can extend to other languages)

From the book:

> Use as many useful comments as you can in your program to:
> 
> -   explain assumptions
> -   explain important decisions
> -   explain important details
> -   explain problems you're trying to solve
> -   explain problems you're trying to overcome in your program, etc.
> 
> [_Code tells you how, comments should tell you why_](http://www.codinghorror.com/blog/2006/12/code-tells-you-how-comments-tell-you-why.html)
> 
> This is useful for readers of your program so that they can easily understand what the program is doing. Remember, that person can be yourself after six months!

### 3. Triple quotes

You can specify multi-line strings using triple quotes - (`"""` or `'''`). You can use single quotes and double quotes freely within the triple quotes. An example is:

```python
'''This is a multi-line string. This is the first line.
This is the second line.
"What's your name?," I asked.
He said "Bond, James Bond."
'''
```

PS: Triple quotes can also treat as block comment.

### 4. String operation

#### 4.1 String formation

```python
name = lxh
age = 25

print('{0} is {1} years old.'.format(name, age))
print(f'{name} is {age} years old')  # the same
```

Other usage of `format()` function:

```python
# decimal (.) precision of 3 for float '0.333'
print('{0:.3f}'.format(1.0/3))
# fill with underscores (_) with the text centered
# (^) to 11 width '___hello___'
print('{0:_^11}'.format('hello'))
# keyword-based 'Swaroop wrote A Byte of Python'
print('{name} wrote {book}'.format(name='Swaroop', book='A Byte of Python'))
```

Output:

```text
0.333
___hello___
Swaroop wrote A Byte of Python
```

#### 4.2 Raw string

Sometime, especially when you need to use regular expression, you should use raw string, like:

```python
r'Newline are indicated by \n'
r'%s/old/new/gc'
```

#### 4.3 Other skills

1. `'a' + 'b' = 'ab`
2. `'ab' * 3 = 'ababab'`

### 5. Operators

-  `//` (divide and floor)
	- Divide x by y and round the answer _down_ to the nearest integer value. Note that if one of the values is a float, you'll get back a float.
	- `13 // 3` gives `4`
	- `-13 // 3` gives `-5`
	- `9//1.81` gives `4.0`
- `and` (boolean AND)
- `or` (boolean OR)
- `not` (boolean NOT)
- `~` (bit-wise invert)
	- The bit-wise inversion of x is -(x+1)

### 6. Local variable

Python在if里面定义的变量，if外面还能用。C/C++不可以。C/C++在if中定义的变量只能在if中使用。

在函数中定义的变量都是局部变量。Python和C/C++相同。

### 7. Mutability

在Python中，number、string、tuple是不可变的（immutable），list、dictionary是可变的（mutable）。

为什么number不可变？你以为：

```python
var = 10
var = var + 1
```

这样number就变了吗？其实不然，如果你用`id()`函数查看var的地址，你会发现var的地址也变了，从10这个number的地址变成了11这个number的地址。这从侧面说明了number的值是不能变的。

那什么样是可变的？看下面这个例子：

```python
array = [1,2,3,4,5]
array[0] = 6
```

分别修改`array[0]`前后用`id()`查看array的地址，发现没变。这样就说明list类型的数据是可变的，因为实例的地址没有发生变化，而实例却已经发生了改变。但是`array[0]`的地址是变了的（因为`array[0]`是number类型，值不可变）。

### 8. Function parameters

#### 8.1 Change the value of parameter

Python中，如果函数的参数是可变的，那么可以在函数中对其进行改动。如果是不可变的，那么就不行。不同于C/C++用指针/引用对参数进行改动。

#### 8.2 Default argument values

```python
def foo(a, b=5)  # valid
def foo(a=5, b)  # invalid
```

因为实参是按顺序赋值给形参的，所以在定义函数时，带有默认值的参数需要定义在后面。

#### 8.3 VarArgs parameters

```python
# definition
def foo(a, *numbers, **phonebook)

# reference
foo(10, 1, 2, 3, Jack=1123, John=2231, Inge=1560)
# get a number 10
# get a tuple (1, 2, 3)
# get a dictionary {Jack=1123, John=2231, Inge=1560}
```

When we declare a starred parameter such as `*param`, then all the positional arguments from that point till the end are collected as a tuple called 'param'.

Similarly, when we declare a double-starred parameter such as `**param`, then all the keyword arguments from that point till the end are collected as a dictionary called 'param'.

### 9. DocString

Use `print(FUNCTION_NAME.__doc__)` to get documentation of a function.

#### 9.1 How to writing DocString of a function?

>The convention followed for a docstring is a multi-line string where the first line starts with a capital letter and ends with a dot. Then the second line is blank followed by any detailed explanation starting from the third line. You are _strongly advised_ to follow this convention for all your docstrings for all your non-trivial functions.

### 10. Modules

#### 10.1 `From XXX import *`

This will only import public contents of module XXX. Attributes like `__version__` will not be imported.

#### 10.2 Built-in function `dir()`

The built-in `dir()` function returns the list of names defined by an object. If the object is a module, this list includes functions, classes and variables, defined inside that module.

This function can accept arguments. If the argument is the name of a module, the function returns the list of names from that specified module. If there is no argument, the function returns the list of names from the current module.

```python
Python 3.8.10 (default, Mar 15 2022, 12:22:08)
[GCC 9.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import sys
>>> import os
>>> print(dir(sys))
['__breakpointhook__', '__displayhook__', '__doc__', '__excepthook__', '__interactivehook__', '__loader__', '__name__', '__package__', '__spec__', '__stderr__', '__stdin__', '__stdout__', '__unraisablehook__', '_base_executable', '_clear_type_cache', '_current_frames', '_debugmallocstats', '_framework', '_getframe', '_git', '_home', '_xoptions', 'abiflags', 'addaudithook', 'api_version', 'argv', 'audit', 
......]
>>> print(dir())
['__annotations__', '__builtins__', '__doc__', '__loader__', '__name__', '__package__', '__spec__', 'os', 'sys']
>>> a=10
>>> b='hi'
>>> print(dir())
['__annotations__', '__builtins__', '__doc__', '__loader__', '__name__', '__package__', '__spec__', 'a', 'b', 'os', 'sys']
>>>
```

Note that the `dir()` function works on _any_ object. For example, run `dir(str)` for the attributes of the `str` (string) class.

### 11. Packages

>By now, you must have started observing the hierarchy of organizing your programs. Variables usually go inside functions. Functions and global variables usually go inside modules. What if you wanted to organize modules? That's where packages come into the picture.

### 12. Tuple

If you want to define a tuple with only one element, you need to do like:

```python
array = (1,)  # correct, comma is necessary
# array = (1)  # wrong
```

### 13. Slicing

We can also provide a third argument for the slice, which is the _step_ for the slicing (by default, the step size is 1).

```python
>>> shoplist = ['apple', 'mango', 'carrot', 'banana']
>>> shoplist[::1]
['apple', 'mango', 'carrot', 'banana']
>>> shoplist[::2]
['apple', 'carrot']
>>> shoplist[::3]
['apple', 'banana']
>>> shoplist[::-1]
['banana', 'carrot', 'mango', 'apple']
```

Paticularly, if _step_ is set to "-1", the sequence will be reversed. So if we want to reverse a string `str`, we can use `str[::-1]`.

Slicing can be used for lists, tuples, strings, because they all use number for indexing.

### 14. Set

Basic set usage:

```python
>>> bri = set(['brazil', 'russia', 'india'])  # method 1
>>> # bri = {'brazil', 'russia', 'india'}  # method 2
>>> 'india' in bri
True
>>> 'usa' in bri
False
>>> bric = bri.copy()
>>> bric.add('china')
>>> bric.issuperset(bri)
True
>>> bri.remove('russia')
>>> bri & bric # OR bri.intersection(bric)
{'brazil', 'india'}
```

### 15. References

When you create an object and assign it to a variable, the variable only _refers_ to the object and does not represent the object itself! That is, the variable name _points_ to that part of your computer's memory where the object is stored. This is called _binding_ the name to the object.

Remember that if you want to make a copy of a list or such kinds of sequences or complex objects (not simple _objects_ such as integers), then you have to use the _slicing operation to make a copy_. If you just assign the variable name to another name, both of them will ''refer'' to the same object and this could be trouble if you are not careful.

__In a word: __

```python
shoplist = ['apple', 'mango', 'carrot', 'banana']

mylist = shoplist  # Changing mylist will also change shoplist

mylist = shoplist[:]  # mylist is just a copy of shoplist
```

### 16. Some methods of object `string`

```python
# This is a string object
name = 'Swaroop'

if name.startswith('Swa'):
    print('Yes, the string starts with "Swa"')

if 'a' in name:
    print('Yes, it contains the string "a"')

if name.find('war') != -1:
    print('Yes, it contains the string "war"')

delimiter = '_*_'
mylist = ['Brazil', 'Russia', 'India', 'China']
print(delimiter.join(mylist))
# output: Brazil_*_Russia_*_India_*_China
```

 The `startswith` method is used to find out whether the string starts with the given string.  The `in` operator is used to check if a given string is a part of the string. 
 
 The `find` method is used to locate the position of the given substring within the string; `find` returns -1 if it is unsuccessful in finding the substring. The `str` class also has a neat method to `join` the items of a sequence with the string acting as a delimiter between each item of the sequence and returns a bigger string generated from this.

### 17. Class and object

#### 17.1 Method and field

Functions belong to object or class are called 'methods'. Variables belong to object or class are called 'fields'.

#### 17.1 `self`

When you define a class method, the parameter `self` is necessary. This also means that if you have a method which takes no arguments, then you still have to have one argument - the `self`.

But when you call the class method, you do not need to give a value for the `self` parameter. Python will handle this. For example: 

Say you have a class called `MyClass` and an instance of this class called `myobject`. When you call a method of this object as `myobject.method(arg1, arg2)`, this is automatically converted by Python into `MyClass.method(myobject, arg1, arg2)` - this is all the special `self` is about.

#### 17.2 Public or private

All members start with `__` like `__password` are private. And the other members are public. 

#### 17.3 Inheritance

Python不会自动调用父类的`__init__`函数，你需要手动去调用它，并给它参数。而且这个参数列表的第一个需要是`self`。也就是说，调用父类`__init__`函数时，需要给定`self`参数，而在类的定义之外调用构造函数则不需要。

但是，如果子类中没有定义`__init__`函数，Python会自动调用父类的`__init__`函数。

```python
class Student(SchoolMember):
    '''Represents a student.'''
    def __init__(self, name, age, marks):
        SchoolMember.__init__(self, name, age)
        self.marks = marks
        print('(Initialized Student: {})'.format(self.name))

s = Student('lxh', 25, 75)
```

#### 17.4 Special methods of class

-   `__init__(self, ...)`
    This method is called just before the newly created object is returned for usage.
-   `__del__(self)`
    Called just before the object is destroyed (which has unpredictable timing, so avoid using this)
-   `__str__(self)`
    Called when we use the `print` function or when `str()` is used.
-   `__lt__(self, other)`
    Called when the _less than_ operator (<) is used. Similarly, there are special methods for all the operators (+, >, etc.)
-   `__getitem__(self, key)`
    Called when `x[key]` indexing operation is used.
-   `__len__(self)`
    Called when the built-in `len()` function is used for the sequence object.

### 18. File I/O

#### 18.1 Open/Close a file

```python
f = open('t.txt', 'w')
f.close()
```

`'r'`       open for reading (default)
`'w'`       open for writing, truncating the file first
`'x'`       create a new file and open it for writing
`'a'`       open for writing, appending to the end of the file if it exists
`'b'`       binary mode
`'t'`       text mode (default)
`'+'`       open a disk file for updating (reading and writing)
`'U'`       universal newline mode (deprecated)

You can combine them like `'wb'`. It means write binary infomation to a file. The default mode is `'rt'` i.e. read a file in text mode.

#### 18.2 Write/Read a file

Example:

```python
str = '''some words here.
other words.
end of file.
'''

f = open('t.txt', 'w')
f.write(str)
f.close()

f = open('t.txt')
while 1:
    line = f.readline()
    if(len(line) == 0):
        break;
    print(line, end='')

f.close()
```

#### 18.3 Use pickle module

Save object into a file. This is kind of like serialization tenique.

Example:

```python
import pickle

class Person:
    def __init__(self, name):
        self.name = name

    def tell(self):
        print('I am', self.name)

me = Person('lxh')

f = open('b.data', 'wb')
pickle.dump(me, f)
f.close()

del me

f = open('b.data', 'rb')
i = pickle.load(f)
f.close()

i.tell()
```

### 19. Exceptions

1. If no names of errors or exceptions are supplied, it will handle all errors and exceptions.
2. Custom error or exception should be a class which directly or indirectly must be a derived class of the `Exception` class. And use `raise` to raise it.
3. The codes in `finally` block will be excecuted after `try...except...`. We usually do the resource release job in the `finally` block.
4. `with` statement. The example below using `with` will automatically close the file. Then we don't have to close the file in `finally` block.
	```python
	with open("poem.txt") as f:
    for line in f:
        print(line, end='')
	```

