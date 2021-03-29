Welcome to the Python_Tianchi_Practice wiki!

Python基础练习：

Python入门(上)


# 变量、运算符与数据类型
## 1. 注释
单行注释 #

多行注释''' '''

## 2. 运算符
###  算术运算符：
加 1 + 1

减 1 - 1

乘 1 * 1

除 1/4


整除 13 // 3 = 4

求余 10 % 3 = 1

求幂 2 ** 3 = 8

### 比较运算符

`>
`>=
<
<=
==等于
!=不等于


### 逻辑运算符：
and与

or或

not非

### 位运算符：
~ 按位取反

& 按位与

` 按位或

^ 按位异或

<< 左移

`>> 右移

### 例子：
`print(bin(4))  # 0b100
print(bin(5))  # 0b101
print(bin(~4), ~4)  # -0b101 -5
print(bin(4 & 5), 4 & 5)  # 0b100 4
print(bin(4 | 5), 4 | 5)  # 0b101 5
print(bin(4 ^ 5), 4 ^ 5)  # 0b1 1
print(bin(4 << 2), 4 << 2)  # 0b10000 16
print(bin(4 >> 2), 4 >> 2)  # 0b1 1`

###三元运算符：

例子：

`x, y = 4, 5`
`if x < y:`
    `small = x`
`else:`
    `small = y`

`print(small)  `


上述可以简化为：

`x, y = 4, 5`
`**small = x if x < y else y**`
`print(small) ` 

备注：三元运算符：if组合

### 其他运算符：
in 存在

not in 不存在

is 是

not is 不是


例子：
`if 'A' in letters`

`'A' in ['A','B','C']`

`"hello" is "hello"`

`"hello" not is "hello"`

例子：比较的两个变量均指向不可变类型

`a="hello"`

`b="hello"`

`print (a is b,a==b)#T T`

`print (a is not b,a!=b) #F F`

### 重要
例子：比较的两个变量均指向可变类型

`a = ["hello"]`

`b = ["hello"]`

`print(a is b, a == b)  # F T`

`print(a is not b, a != b)  # T F`

### 注意：

> 1. * is, is not 对比的是两个变量的内存地址

> 1. * ==, != 对比的是两个变量的值

> 1. * 比较的两个变量，指向的都是地址不可变的类型（str等），那么is，is not 和 ==，！= 是完全等价的。

> 1. * 对比的两个变量，指向的是地址可变的类型（list，dict，tuple等），则两者是有区别的。


###优先级：

> 运算符	描述

> **	指数（最高优先级）
> ~+-	按位翻转，一元加号和减号
> * / % //	乘，除，取模和取整除）
> + -	加法减法
> >> <<	右移，左移运算符
> &	位‘AND’
> ^|	位运算符
> <=<>>=	比较运算符
> <>==!=	等于运算符
> =%=/=//=-=+==*=	赋值运算符
> is is not	身份运算符
> in not in	成员运算符
> not and or	逻辑运算符





## 3. 变量和赋值
### 注意： 
在使用变量之前，需要对其先赋值。

变量名可以包括字母、数字、下划线、但变量名不能以**数字**开头。

Python 变量名是大小写敏感的，foo != Foo。

例子：
`teacher = 'hello taichi'`
`first = 2

second = 3

third = first + second

myteacher = 'hello taichi'


yourteacher = 'yagami'

ourteacher = myteacher + ',' + yourteacher

print (ourteacher)
`



`set_1 = {"1","2","3"}
print(set_1.pop())`


## 4. 数据类型与转换

int
float
bool

### 整型

例子：展示一个变量的类型
a=1031
print(a,type(a))
#class 'int'

### 特别：Python 里面万物皆对象（object），整型也不例外，只要是对象，就有相应的属性 （attributes） 和方法（methods）。

例子：
b = dir(int)
print(b)

结果：['__abs__', '__add__', '__and__', '__bool__', '__ceil__', '__class__', '__delattr__', '__dir__', '__divmod__', '__doc__', '__eq__', '__float__', '__floor__', '__floordiv__', '__format__', '__ge__', '__getattribute__', '__getnewargs__', '__gt__', '__hash__', '__index__', '__init__', '__init_subclass__', '__int__', '__invert__', '__le__', '__lshift__', '__lt__', '__mod__', '__mul__', '__ne__', '__neg__', '__new__', '__or__', '__pos__', '__pow__', '__radd__', '__rand__', '__rdivmod__', '__reduce__', '__reduce_ex__', '__repr__', '__rfloordiv__', '__rlshift__', '__rmod__', '__rmul__', '__ror__', '__round__', '__rpow__', '__rrshift__', '__rshift__', '__rsub__', '__rtruediv__', '__rxor__', '__setattr__', '__sizeof__', '__str__', '__sub__', '__subclasshook__', '__truediv__', '__trunc__', '__xor__', '**bit_length**', 'conjugate', 'denominator', 'from_bytes', 'imag', 'numerator', 'real', 'to_bytes']

bit_length()用法举例：

a = 1031

print(bin(a))#0b10000000111

print(a.bit_length())#11

### 浮点数

print(1, type(1))
# 1 <class 'int'>

print(1., type(1.))
# 1.0 <class 'float'>

a = 0.00000023
b = 2.3e-7

print(a)  # 2.3e-07
print(b)  # 2.3e-07

### 浮点数的小数点后n位：可以用 decimal 包里的 Decimal 对象和 getcontext() 方法来实现。

import decimal

from decimal import Decimal

【例子】getcontext() 显示了 Decimal 对象的默认精度值是 28 位 (prec=28)。

a = decimal.getcontext()

print(a)



5. print()函数
###格式

print(*objects, sep=' ', end='\n', file=sys.stdout, flush=False)
将对象以字符串表示的方式格式化输出到流文件对象file里。其中所有非关键字参数都按str()方式进行转换为字符串输出；
关键字参数sep是实现分隔符，比如多个参数输出时想要输出中间的分隔字符；
关键字参数end是输出结束时的字符，默认是换行符\n；
关键字参数file是定义流输出的文件，可以是标准的系统输出sys.stdout，也可以重定义为别的文件；
关键字参数flush是立即把内容输出到流文件，不作缓存。



# 位运算
## 1. 原码、反码和补码
计算机组成原理知识:

**原码：二进制表示。（有一个符号）**
 3:00 00 00 11

-3:10 00 00 11

**反码：正数的反码还是原码。而负数的反码是符号位不变（1还是1），其余位取反（1变成0）。**

 3：00 00 00 11

-3：11 11 11 00


**补码：正数的补码还是原码。负数的补码是上面的反码+1**

 3：00 00 00 11

-3：11 11 11 01 


## 2. 按位运算


按位非操作 ~
按位与操作 &
按位或操作 |
按位异或操作 ^
异或操作的性质：满足交换律和结合律
按位左移操作 <<
按位右移操作 >>



## 3. 利用位运算实现快速计算

通过 <<，>> 快速计算2的倍数问题。

n << 1 -> 计算 n*2
n >> 1 -> 计算 n/2，负奇数的运算不可用
n << m -> 计算 n*(2^m)，即乘以 2 的 m 次方
n >> m -> 计算 n/(2^m)，即除以 2 的 m 次方
1 << n -> 2^n




## 4. 利用位运算实现整数集合

一个数的二进制表示可以看作是一个集合（0 表示不在集合中，1 表示在集合中）。



###注意：
Python中bin一个负数（十进制表示），输出的是它的原码的二进制表示加上个负号，巨坑。
Python中的整型是补码形式存储的。
Python中整型是不限制长度的不会超范围溢出。



# 条件语句
## 1. if 语句

## 2. if - else 语句

## 3. if - elif - else 语句

## 4. assert 关键词

# 循环语句
## 1. while 循环
## 2. while - else 循环
## 3. for 循环
## 4. for - else 循环
## 5. range() 函数
## 6. enumerate()函数
## 7. break 语句
## 8. continue 语句
## 9. pass 语句
## 10. 推导式

# 异常处理
## 1. Python 标准异常总结
## 2. Python 标准警告总结
## 3. try - except 语句
## 4. try - except - finally 语句
## 5. try - except - else 语句
## 6. raise语句

