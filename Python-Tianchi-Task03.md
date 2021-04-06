Python入门(下)
简介

函数
1. 函数的定义
2. 函数的调用
3. 函数文档
4. 函数参数
5. 函数的返回值
6. 变量作用域

Lambda-表达式
1. 匿名函数的定义
2. 匿名函数的应用

类与对象
1. 属性和方法组成对象
2. self是什么？
3. Python的魔法方法
4. 公有和私有
5. 继承
6. 组合
7. 类、类对象和实例对象
8. 什么是绑定？
9. 一些相关的内置函数（BIF）

魔法方法
1. 基本的魔法方法
2. 算术运算符
3. 反算术运算符
4. 增量赋值运算
5. 一元运算符
6. 属性访问
7. 描述符
8. 定制序列
9. 迭代器

简介
Python 是一种通用编程语言，其在科学计算和机器学习领域具有广泛的应用。如果我们打算利用 Python 来执行机器学习，那么对 Python 有一些基本的了解就是至关重要的。本 Python 入门系列体验就是为这样的初学者精心准备的。

本实验包括以下内容：

函数
函数的定义
函数的调用
函数文档
函数参数
函数的返回值
变量作用域
Lambda 表达式
匿名函数的定义
匿名函数的应用
类与对象
对象 = 属性 + 方法
self 是什么？
Python 的魔法方法
公有和私有
继承
组合
类、类对象和实例对象
什么是绑定？
一些相关的内置函数（BIF）
魔法方法
基本的魔法方法
算术运算符
反算术运算符
增量赋值运算符
一元运算符
属性访问
描述符
定制序列
迭代器
函数
函数的定义
还记得 Python 里面“万物皆对象”么？Python 把函数也当成对象，可以从另一个函数中返回出来而去构建高阶函数，比如： 参数是函数、返回值是函数。

我们首先来介绍函数的定义。

函数以def关键词开头，后接函数名和圆括号()。
函数执行的代码以冒号起始，并且缩进。
return [表达式] 结束函数，选择性地返回一个值给调用方。不带表达式的return相当于返回None。
def functionname (parameters):
       "函数文档字符串"
        functionsuite
        return [expression]

函数的调用
【例子】

1
def printme(str):
2
    print(str)
3
​
4
​
5
printme("我要调用用户自定义函数!")  # 我要调用用户自定义函数!
6
printme("再次调用同一函数")  # 再次调用同一函数
7
temp = printme('hello') # hello
8
print(temp)  # None
我要调用用户自定义函数!

再次调用同一函数

hello

None
函数文档
1
def MyFirstFunction(name):
2
    "函数定义过程中name是形参"
3
    # 因为Ta只是一个形式，表示占据一个参数位置
4
    print('传递进来的{0}叫做实参，因为Ta是具体的参数值！'.format(name))
5
​
6
​
7
MyFirstFunction('老马的程序人生')  
8
# 传递进来的老马的程序人生叫做实参，因为Ta是具体的参数值！
9
​
10
print(MyFirstFunction.__doc__)  
11
# 函数定义过程中name是形参
12
​
13
help(MyFirstFunction)
14
# Help on function MyFirstFunction in module __main__:
15
# MyFirstFunction(name)
16
#    函数定义过程中name是形参
传递进来的老马的程序人生叫做实参，因为Ta是具体的参数值！

函数定义过程中name是形参

Help on function MyFirstFunction in module __main__:



MyFirstFunction(name)

    函数定义过程中name是形参


函数参数
Python 的函数具有非常灵活多样的参数形态，既可以实现简单的调用，又可以传入非常复杂的参数。从简到繁的参数形态如下：

位置参数 (positional argument)
默认参数 (default argument)
可变参数 (variable argument)
关键字参数 (keyword argument)
命名关键字参数 (name keyword argument)
参数组合
1. 位置参数

def functionname(arg1):
       "函数文档字符串"
       functionsuite
       return [expression]

arg1 - 位置参数 ，这些参数在调用函数 (call function) 时位置要固定。
2. 默认参数

def functionname(arg1, arg2=v):
       "函数文档字符串"
       functionsuite
       return [expression]

arg2 = v - 默认参数 = 默认值，调用函数时，默认参数的值如果没有传入，则被认为是默认值。
默认参数一定要放在位置参数 后面，不然程序会报错。
【例子】

1
def printinfo(name, age=8):
2
    print('Name:{0},Age:{1}'.format(name, age))
3
​
4
​
5
printinfo('小马')  # Name:小马,Age:8
6
printinfo('小马', 10)  # Name:小马,Age:10
Name:小马,Age:8

Name:小马,Age:10
Python 允许函数调用时参数的顺序与声明时不一致，因为 Python 解释器能够用参数名匹配参数值。
【例子】

1
def printinfo(name, age):
2
    print('Name:{0},Age:{1}'.format(name, age))
3
​
4
​
5
printinfo(age=8, name='小马')  # Name:小马,Age:8
Name:小马,Age:8
3. 可变参数

顾名思义，可变参数就是传入的参数个数是可变的，可以是 0, 1, 2 到任意个，是不定长的参数。

def functionname(arg1, arg2=v, *args):
       "函数文档字符串"
       functionsuite
       return [expression]

*args - 可变参数，可以是从零个到任意个，自动组装成元组。
加了星号（*）的变量名会存放所有未命名的变量参数。
【例子】

1
def printinfo(arg1, *args):
2
    print(arg1)
3
    for var in args:
4
        print(var)
5
​
6
​
7
printinfo(10)  # 10
8
printinfo(70, 60, 50)
9
# 70
10
# 60
11
# 50
10

70

60

50
4. 关键字参数

def functionname(arg1, arg2=v, args, *kw):
       "函数文档字符串"
       functionsuite
       return [expression]

**kw - 关键字参数，可以是从零个到任意个，自动组装成字典。
【例子】

1
def printinfo(arg1, *args, **kwargs):
2
    print(arg1)
3
    print(args)
4
    print(kwargs)
5
​
6
​
7
printinfo(70, 60, 50)
8
# 70
9
# (60, 50)
10
# {}
11
printinfo(70, 60, 50, a=1, b=2)
12
# 70
13
# (60, 50)
14
# {'a': 1, 'b': 2}
70

(60, 50)

{}

70

(60, 50)

{'a': 1, 'b': 2}
「可变参数」和「关键字参数」的同异总结如下：

可变参数允许传入零个到任意个参数，它们在函数调用时自动组装为一个元组 (tuple)。
关键字参数允许传入零个到任意个参数，它们在函数内部自动组装为一个字典 (dict)。
5. 命名关键字参数

def functionname(arg1, arg2=v, args, *, nkw, *kw):
       "函数文档字符串"
       functionsuite
       return [expression]

*, nkw - 命名关键字参数，用户想要输入的关键字参数，定义方式是在nkw 前面加个分隔符 *。
如果要限制关键字参数的名字，就可以用「命名关键字参数」
使用命名关键字参数时，要特别注意不能缺少参数名。
【例子】

1
def printinfo(arg1, *, nkw, **kwargs):
2
    print(arg1)
3
    print(nkw)
4
    print(kwargs)
5
​
6
​
7
printinfo(70, nkw=10, a=1, b=2)
8
# 70
9
# 10
10
# {'a': 1, 'b': 2}
11
​
12
printinfo(70, 10, a=1, b=2)
13
# TypeError: printinfo() takes 1 positional argument but 2 were given
70

10

{'a': 1, 'b': 2}
没有写参数名nwk，因此 10 被当成「位置参数」，而原函数只有 1 个位置函数，现在调用了 2 个，因此程序会报错。
6. 参数组合

在 Python 中定义函数，可以用位置参数、默认参数、可变参数、命名关键字参数和关键字参数，这 5 种参数中的 4 个都可以一起使用，但是注意，参数定义的顺序必须是：

位置参数、默认参数、可变参数和关键字参数。
位置参数、默认参数、命名关键字参数和关键字参数。
要注意定义可变参数和关键字参数的语法：

*args 是可变参数，args 接收的是一个 tuple
**kw 是关键字参数，kw 接收的是一个 dict
命名关键字参数是为了限制调用者可以传入的参数名，同时可以提供默认值。定义命名关键字参数不要忘了写分隔符 *，否则定义的是位置参数。

警告：虽然可以组合多达 5 种参数，但不要同时使用太多的组合，否则函数很难懂。

函数的返回值
【例子】

1
def add(a, b):
2
    return a + b
3
​
4
​
5
print(add(1, 2))  # 3
6
print(add([1, 2, 3], [4, 5, 6]))  # [1, 2, 3, 4, 5, 6]
3

[1, 2, 3, 4, 5, 6]
【例子】

1
def back():
2
    return [1, '小马的程序人生', 3.14]
3
​
4
​
5
print(back())  # [1, '小马的程序人生', 3.14]
[1, '小马的程序人生', 3.14]
【例子】

1
def back():
2
    return 1, '小马的程序人生', 3.14
3
​
4
​
5
print(back())  # (1, '小马的程序人生', 3.14)
(1, '小马的程序人生', 3.14)
【例子】

1
def printme(str):
2
    print(str)
3
​
4
temp = printme('hello') # hello
5
print(temp) # None
6
print(type(temp))  # <class 'NoneType'>
hello

None

<class 'NoneType'>
变量作用域
Python 中，程序的变量并不是在哪个位置都可以访问的，访问权限决定于这个变量是在哪里赋值的。
定义在函数内部的变量拥有局部作用域，该变量称为局部变量。
定义在函数外部的变量拥有全局作用域，该变量称为全局变量。
局部变量只能在其被声明的函数内部访问，而全局变量可以在整个程序范围内访问。
【例子】

1
def discounts(price, rate):
2
    final_price = price * rate
3
    return final_price
4
​
5
​
6
old_price = float(input('请输入原价:'))  # 98
7
rate = float(input('请输入折扣率:'))  # 0.9
8
new_price = discounts(old_price, rate)
9
print('打折后价格是:%.2f' % new_price)  # 88.20
请输入原价:98

请输入折扣率:0.9

打折后价格是:88.20
当内部作用域想修改外部作用域的变量时，就要用到global和nonlocal关键字了。
【例子】

1
num = 1
2
​
3
​
4
def fun1():
5
    global num  # 需要使用 global 关键字声明
6
    print(num)  # 1
7
    num = 123
8
    print(num)  # 123
9
​
10
​
11
fun1()
12
print(num)  # 123
1

123

123
内嵌函数

【例子】

1
def outer():
2
    print('outer函数在这被调用')
3
​
4
    def inner():
5
        print('inner函数在这被调用')
6
​
7
    inner()  # 该函数只能在outer函数内部被调用
8
​
9
​
10
outer()
11
# outer函数在这被调用
12
# inner函数在这被调用
outer函数在这被调用

inner函数在这被调用
闭包

是函数式编程的一个重要的语法结构，是一种特殊的内嵌函数。
如果在一个内部函数里对外层非全局作用域的变量进行引用，那么内部函数就被认为是闭包。
通过闭包可以访问外层非全局作用域的变量，这个作用域称为 闭包作用域。
【例子】

1
def funX(x):
2
    def funY(y):
3
        return x * y
4
​
5
    return funY
6
​
7
​
8
i = funX(8)
9
print(type(i))  # <class 'function'>
10
print(i(5))  # 40
<class 'function'>

40
【例子】闭包的返回值通常是函数。

1
def make_counter(init):
2
    counter = [init]
3
​
4
    def inc(): counter[0] += 1
5
​
6
    def dec(): counter[0] -= 1
7
​
8
    def get(): return counter[0]
9
​
10
    def reset(): counter[0] = init
11
​
12
    return inc, dec, get, reset
13
​
14
​
15
inc, dec, get, reset = make_counter(0)
16
inc()
17
inc()
18
inc()
19
print(get())  # 3
20
dec()
21
print(get())  # 2
22
reset()
23
print(get())  # 0
3

2

0
【例子】 如果要修改闭包作用域中的变量则需要 nonlocal 关键字

1
def outer():
2
    num = 10
3
​
4
    def inner():
5
        nonlocal num  # nonlocal关键字声明
6
        num = 100
7
        print(num)
8
​
9
    inner()
10
    print(num)
11
​
12
​
13
outer()
14
​
15
# 100
16
# 100
100

100
递归

如果一个函数在内部调用自身本身，这个函数就是递归函数。
【例子】n! = 1 x 2 x 3 x ... x n

1
# 利用循环
2
n = 5
3
for k in range(1, 5):
4
    n = n * k
5
print(n)  # 120
6
​
7
# 利用递归
8
def factorial(n):
9
    if n == 1:
10
        return 1
11
    return n * factorial(n - 1)
12
​
13
​
14
print(factorial(5)) # 120
120

120
【例子】斐波那契数列 f(n)=f(n-1)+f(n-2), f(0)=0 f(1)=1

1
# 利用循环
2
i = 0
3
j = 1
4
lst = list([i, j])
5
for k in range(2, 11):
6
    k = i + j
7
    lst.append(k)
8
    i = j
9
    j = k
10
print(lst)  
11
# [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
12
​
13
# 利用递归
14
def recur_fibo(n):
15
    if n <= 1:
16
        return n
17
    return recur_fibo(n - 1) + recur_fibo(n - 2)
18
​
19
​
20
lst = list()
21
for k in range(11):
22
    lst.append(recur_fibo(k))
23
print(lst)  
24
# [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55]

[0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
【例子】设置递归的层数，Python默认递归层数为 100

1
import sys
2
​
3
sys.setrecursionlimit(1000)
Lambda 表达式
匿名函数的定义
在 Python 里有两类函数：

第一类：用 def 关键词定义的正规函数
第二类：用 lambda 关键词定义的匿名函数
Python 使用 lambda 关键词来创建匿名函数，而非def关键词，它没有函数名，其语法结构如下：

lambda argument_list: expression

lambda - 定义匿名函数的关键词。
argument_list - 函数参数，它们可以是位置参数、默认参数、关键字参数，和正规函数里的参数类型一样。
:- 冒号，在函数参数和表达式中间要加个冒号。
expression - 只是一个表达式，输入函数参数，输出一些值。
注意：

expression 中没有 return 语句，因为 lambda 不需要它来返回，表达式本身结果就是返回值。
匿名函数拥有自己的命名空间，且不能访问自己参数列表之外或全局命名空间里的参数。
【例子】

1
def sqr(x):
2
    return x ** 2
3
​
4
​
5
print(sqr)
6
# <function sqr at 0x000000BABD3A4400>
7
​
8
y = [sqr(x) for x in range(10)]
9
print(y)
10
# [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
11
​
12
lbd_sqr = lambda x: x ** 2
13
print(lbd_sqr)
14
# <function <lambda> at 0x000000BABB6AC1E0>
15
​
16
y = [lbd_sqr(x) for x in range(10)]
17
print(y)
18
# [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
19
​
20
​
21
sumary = lambda arg1, arg2: arg1 + arg2
22
print(sumary(10, 20))  # 30
23
​
24
func = lambda *args: sum(args)
25
print(func(1, 2, 3, 4, 5))  # 15
<function sqr at 0x00000220081D9E18>

[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

<function <lambda> at 0x00000220081FF400>

[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

30

15
匿名函数的应用
函数式编程 是指代码中每一块都是不可变的，都由纯函数的形式组成。这里的纯函数，是指函数本身相互独立、互不影响，对于相同的输入，总会有相同的输出，没有任何副作用。

【例子】非函数式编程

1
def f(x):
2
    for i in range(0, len(x)):
3
        x[i] += 10
4
    return x
5
​
6
​
7
x = [1, 2, 3]
8
f(x)
9
print(x)
10
# [11, 12, 13]
[11, 12, 13]
【例子】函数式编程

1
def f(x):
2
    y = []
3
    for item in x:
4
        y.append(item + 10)
5
    return y
6
​
7
​
8
x = [1, 2, 3]
9
f(x)
10
print(x)
11
# [1, 2, 3]
[1, 2, 3]
匿名函数 常常应用于函数式编程的高阶函数 (high-order function)中，主要有两种形式：

参数是函数 (filter, map)
返回值是函数 (closure)
如，在 filter和map函数中的应用：

filter(function, iterable) 过滤序列，过滤掉不符合条件的元素，返回一个迭代器对象，如果要转换为列表，可以使用 list() 来转换。
【例子】

1
odd = lambda x: x % 2 == 1
2
templist = filter(odd, [1, 2, 3, 4, 5, 6, 7, 8, 9])
3
print(list(templist))  # [1, 3, 5, 7, 9]
[1, 3, 5, 7, 9]
map(function, *iterables) 根据提供的函数对指定序列做映射。
【例子】

1
m1 = map(lambda x: x ** 2, [1, 2, 3, 4, 5])
2
print(list(m1))  
3
# [1, 4, 9, 16, 25]
4
​
5
m2 = map(lambda x, y: x + y, [1, 3, 5, 7, 9], [2, 4, 6, 8, 10])
6
print(list(m2))  
7
# [3, 7, 11, 15, 19]
[1, 4, 9, 16, 25]

[3, 7, 11, 15, 19]
除了 Python 这些内置函数，我们也可以自己定义高阶函数。

【例子】

1
def apply_to_list(fun, some_list):
2
    return fun(some_list)
3
​
4
lst = [1, 2, 3, 4, 5]
5
print(apply_to_list(sum, lst))
6
# 15
7
​
8
print(apply_to_list(len, lst))
9
# 5
10
​
11
print(apply_to_list(lambda x: sum(x) / len(x), lst))
12
# 3.0
15

5

3.0
类与对象
对象 = 属性 + 方法
对象是类的实例。换句话说，类主要定义对象的结构，然后我们以类为模板创建对象。类不但包含方法定义，而且还包含所有实例共享的数据。

封装：信息隐蔽技术
我们可以使用关键字 class 定义 Python 类，关键字后面紧跟类的名称、分号和类的实现。

【例子】

1
class Turtle:  # Python中的类名约定以大写字母开头
2
    """关于类的一个简单例子"""
3
    # 属性
4
    color = 'green'
5
    weight = 10
6
    legs = 4
7
    shell = True
8
    mouth = '大嘴'
9
​
10
    # 方法
11
    def climb(self):
12
        print('我正在很努力的向前爬...')
13
​
14
    def run(self):
15
        print('我正在飞快的向前跑...')
16
​
17
    def bite(self):
18
        print('咬死你咬死你!!')
19
​
20
    def eat(self):
21
        print('有得吃，真满足...')
22
​
23
    def sleep(self):
24
        print('困了，睡了，晚安，zzz')
25
​
26
​
27
tt = Turtle()
28
print(tt)
29
# <__main__.Turtle object at 0x0000007C32D67F98>
30
​
31
print(type(tt))
32
# <class '__main__.Turtle'>
33
​
34
print(tt.__class__)
35
# <class '__main__.Turtle'>
36
​
37
print(tt.__class__.__name__)
38
# Turtle
39
​
40
tt.climb()
41
# 我正在很努力的向前爬...
42
​
43
tt.run()
44
# 我正在飞快的向前跑...
45
​
46
tt.bite()
47
# 咬死你咬死你!!
48
​
49
# Python类也是对象。它们是type的实例
50
print(type(Turtle))
51
# <class 'type'>
<__main__.Turtle object at 0x000002200820E898>

<class '__main__.Turtle'>

<class '__main__.Turtle'>

Turtle

我正在很努力的向前爬...

我正在飞快的向前跑...

咬死你咬死你!!

<class 'type'>
继承：子类自动共享父类之间数据和方法的机制
【例子】

1
class MyList(list):
2
    pass
3
​
4
​
5
lst = MyList([1, 5, 2, 7, 8])
6
lst.append(9)
7
lst.sort()
8
print(lst)
9
​
10
# [1, 2, 5, 7, 8, 9]
[1, 2, 5, 7, 8, 9]
多态：不同对象对同一方法响应不同的行动
【例子】

1
class Animal:
2
    def run(self):
3
        raise AttributeError('子类必须实现这个方法')
4
​
5
​
6
class People(Animal):
7
    def run(self):
8
        print('人正在走')
9
​
10
​
11
class Pig(Animal):
12
    def run(self):
13
        print('pig is walking')
14
​
15
​
16
class Dog(Animal):
17
    def run(self):
18
        print('dog is running')
19
​
20
​
21
def func(animal):
22
    animal.run()
23
​
24
​
25
func(Pig())
26
# pig is walking
pig is walking
self 是什么？
Python 的 self 相当于 C++ 的 this 指针。

【例子】

1
class Test:
2
    def prt(self):
3
        print(self)
4
        print(self.__class__)
5
​
6
​
7
t = Test()
8
t.prt()
9
# <__main__.Test object at 0x000000BC5A351208>
10
# <class '__main__.Test'>
<__main__.Test object at 0x000002200820EA20>

<class '__main__.Test'>
类的方法与普通的函数只有一个特别的区别 —— 它们必须有一个额外的第一个参数名称（对应于该实例，即该对象本身），按照惯例它的名称是 self。在调用方法时，我们无需明确提供与参数 self 相对应的参数。

【例子】

1
class Ball:
2
    def setName(self, name):
3
        self.name = name
4
​
5
    def kick(self):
6
        print("我叫%s,该死的，谁踢我..." % self.name)
7
​
8
​
9
a = Ball()
10
a.setName("球A")
11
b = Ball()
12
b.setName("球B")
13
c = Ball()
14
c.setName("球C")
15
a.kick()
16
# 我叫球A,该死的，谁踢我...
17
b.kick()
18
# 我叫球B,该死的，谁踢我...
我叫球A,该死的，谁踢我...

我叫球B,该死的，谁踢我...
Python 的魔法方法
据说，Python 的对象天生拥有一些神奇的方法，它们是面向对象的 Python 的一切...

它们是可以给你的类增加魔力的特殊方法...

如果你的对象实现了这些方法中的某一个，那么这个方法就会在特殊的情况下被 Python 所调用，而这一切都是自动发生的...

类有一个名为__init__(self[, param1, param2...])的魔法方法，该方法在类实例化时会自动调用。

【例子】

1
​
2
class Ball:
3
    def __init__(self, name):
4
        self.name = name
5
​
6
    def kick(self):
7
        print("我叫%s,该死的，谁踢我..." % self.name)
8
​
9
​
10
a = Ball("球A")
11
b = Ball("球B")
12
c = Ball("球C")
13
a.kick()
14
# 我叫球A,该死的，谁踢我...
15
b.kick()
16
# 我叫球B,该死的，谁踢我...
我叫球A,该死的，谁踢我...

我叫球B,该死的，谁踢我...
公有和私有
在 Python 中定义私有变量只需要在变量名或函数名前加上“__”两个下划线，那么这个函数或变量就会为私有的了。

【例子】类的私有属性实例

1
class JustCounter:
2
    __secretCount = 0  # 私有变量
3
    publicCount = 0  # 公开变量
4
​
5
    def count(self):
6
        self.__secretCount += 1
7
        self.publicCount += 1
8
        print(self.__secretCount)
9
​
10
​
11
counter = JustCounter()
12
counter.count()  # 1
13
counter.count()  # 2
14
print(counter.publicCount)  # 2
15
​
16
# Python的私有为伪私有
17
print(counter._JustCounter__secretCount)  # 2 
18
print(counter.__secretCount)  
19
# AttributeError: 'JustCounter' object has no attribute '__secretCount'
1

2

2

2
【例子】类的私有方法实例

1
class Site:
2
    def __init__(self, name, url):
3
        self.name = name  # public
4
        self.__url = url  # private
5
​
6
    def who(self):
7
        print('name  : ', self.name)
8
        print('url : ', self.__url)
9
​
10
    def __foo(self):  # 私有方法
11
        print('这是私有方法')
12
​
13
    def foo(self):  # 公共方法
14
        print('这是公共方法')
15
        self.__foo()
16
​
17
​
18
x = Site('老马的程序人生', 'https://blog.csdn.net/LSGO_MYP')
19
x.who()
20
# name  :  老马的程序人生
21
# url :  https://blog.csdn.net/LSGO_MYP
22
​
23
x.foo()
24
# 这是公共方法
25
# 这是私有方法
26
​
27
x.__foo()
28
# AttributeError: 'Site' object has no attribute '__foo'
name  :  老马的程序人生

url :  https://blog.csdn.net/LSGO_MYP

这是公共方法

这是私有方法
继承
Python 同样支持类的继承，派生类的定义如下所示：

class DerivedClassName(BaseClassName):
       statement-1
              .
              .
              .
       statement-N

BaseClassName（基类名）必须与派生类定义在一个作用域内。除了类，还可以用表达式，基类定义在另一个模块中时这一点非常有用：

class DerivedClassName(modname.BaseClassName):
       statement-1
              .
              .
              .
       statement-N

【例子】如果子类中定义与父类同名的方法或属性，则会自动覆盖父类对应的方法或属性。

1
# 类定义
2
class people:
3
    # 定义基本属性
4
    name = ''
5
    age = 0
6
    # 定义私有属性,私有属性在类外部无法直接进行访问
7
    __weight = 0
8
​
9
    # 定义构造方法
10
    def __init__(self, n, a, w):
11
        self.name = n
12
        self.age = a
13
        self.__weight = w
14
​
15
    def speak(self):
16
        print("%s 说: 我 %d 岁。" % (self.name, self.age))
17
​
18
​
19
# 单继承示例
20
class student(people):
21
    grade = ''
22
​
23
    def __init__(self, n, a, w, g):
24
        # 调用父类的构函
25
        people.__init__(self, n, a, w)
26
        self.grade = g
27
​
28
    # 覆写父类的方法
29
    def speak(self):
30
        print("%s 说: 我 %d 岁了，我在读 %d 年级" % (self.name, self.age, self.grade))
31
​
32
​
33
s = student('小马的程序人生', 10, 60, 3)
34
s.speak()
35
# 小马的程序人生 说: 我 10 岁了，我在读 3 年级
小马的程序人生 说: 我 10 岁了，我在读 3 年级
注意：如果上面的程序去掉：people.__init__(self, n, a, w)，则输出：说: 我 0 岁了，我在读 3 年级，因为子类的构造方法把父类的构造方法覆盖了。

【例子】

1
import random
2
​
3
class Fish:
4
    def __init__(self):
5
        self.x = random.randint(0, 10)
6
        self.y = random.randint(0, 10)
7
​
8
    def move(self):
9
        self.x -= 1
10
        print("我的位置", self.x, self.y)
11
​
12
​
13
class GoldFish(Fish):  # 金鱼
14
    pass
15
​
16
​
17
class Carp(Fish):  # 鲤鱼
18
    pass
19
​
20
​
21
class Salmon(Fish):  # 三文鱼
22
    pass
23
​
24
​
25
class Shark(Fish):  # 鲨鱼
26
    def __init__(self):
27
        self.hungry = True
28
​
29
    def eat(self):
30
        if self.hungry:
31
            print("吃货的梦想就是天天有得吃！")
32
            self.hungry = False
33
        else:
34
            print("太撑了，吃不下了！")
35
            self.hungry = True
36
​
37
​
38
g = GoldFish()
39
g.move()  # 我的位置 9 4
40
s = Shark()
41
s.eat() # 吃货的梦想就是天天有得吃！
42
s.move()  
43
# AttributeError: 'Shark' object has no attribute 'x'
我的位置 3 8

吃货的梦想就是天天有得吃！
解决该问题可用以下两种方式：

调用未绑定的父类方法Fish.__init__(self)
1
class Shark(Fish):  # 鲨鱼
2
    def __init__(self):
3
        Fish.__init__(self)
4
        self.hungry = True
5
​
6
    def eat(self):
7
        if self.hungry:
8
            print("吃货的梦想就是天天有得吃！")
9
            self.hungry = False
10
        else:
11
            print("太撑了，吃不下了！")
12
            self.hungry = True
使用super函数super().__init__()
1
class Shark(Fish):  # 鲨鱼
2
    def __init__(self):
3
        super().__init__()
4
        self.hungry = True
5
​
6
    def eat(self):
7
        if self.hungry:
8
            print("吃货的梦想就是天天有得吃！")
9
            self.hungry = False
10
        else:
11
            print("太撑了，吃不下了！")
12
            self.hungry = True
Python 虽然支持多继承的形式，但我们一般不使用多继承，因为容易引起混乱。

class DerivedClassName(Base1, Base2, Base3):
       statement-1
              .
              .
              .
       statement-N

需要注意圆括号中父类的顺序，若是父类中有相同的方法名，而在子类使用时未指定，Python 从左至右搜索，即方法在子类中未找到时，从左到右查找父类中是否包含方法。

【例子】

1
# 类定义
2
class People:
3
    # 定义基本属性
4
    name = ''
5
    age = 0
6
    # 定义私有属性,私有属性在类外部无法直接进行访问
7
    __weight = 0
8
​
9
    # 定义构造方法
10
    def __init__(self, n, a, w):
11
        self.name = n
12
        self.age = a
13
        self.__weight = w
14
​
15
    def speak(self):
16
        print("%s 说: 我 %d 岁。" % (self.name, self.age))
17
​
18
​
19
# 单继承示例
20
class Student(People):
21
    grade = ''
22
​
23
    def __init__(self, n, a, w, g):
24
        # 调用父类的构函
25
        People.__init__(self, n, a, w)
26
        self.grade = g
27
​
28
    # 覆写父类的方法
29
    def speak(self):
30
        print("%s 说: 我 %d 岁了，我在读 %d 年级" % (self.name, self.age, self.grade))
31
​
32
​
33
# 另一个类，多重继承之前的准备
34
class Speaker:
35
    topic = ''
36
    name = ''
37
​
38
    def __init__(self, n, t):
39
        self.name = n
40
        self.topic = t
41
​
42
    def speak(self):
43
        print("我叫 %s，我是一个演说家，我演讲的主题是 %s" % (self.name, self.topic))
44
​
45
​
46
# 多重继承
47
class Sample01(Speaker, Student):
48
    a = ''
49
​
50
    def __init__(self, n, a, w, g, t):
51
        Student.__init__(self, n, a, w, g)
52
        Speaker.__init__(self, n, t)
53
​
54
# 方法名同，默认调用的是在括号中排前地父类的方法
55
test = Sample01("Tim", 25, 80, 4, "Python")
56
test.speak()  
57
# 我叫 Tim，我是一个演说家，我演讲的主题是 Python
58
​
59
class Sample02(Student, Speaker):
60
    a = ''
61
​
62
    def __init__(self, n, a, w, g, t):
63
        Student.__init__(self, n, a, w, g)
64
        Speaker.__init__(self, n, t)
65
​
66
# 方法名同，默认调用的是在括号中排前地父类的方法
67
test = Sample02("Tim", 25, 80, 4, "Python")
68
test.speak()  
69
# Tim 说: 我 25 岁了，我在读 4 年级
我叫 Tim，我是一个演说家，我演讲的主题是 Python

Tim 说: 我 25 岁了，我在读 4 年级
组合
【例子】

1
class Turtle:
2
    def __init__(self, x):
3
        self.num = x
4
​
5
​
6
class Fish:
7
    def __init__(self, x):
8
        self.num = x
9
​
10
​
11
class Pool:
12
    def __init__(self, x, y):
13
        self.turtle = Turtle(x)
14
        self.fish = Fish(y)
15
​
16
    def print_num(self):
17
        print("水池里面有乌龟%s只，小鱼%s条" % (self.turtle.num, self.fish.num))
18
​
19
​
20
p = Pool(2, 3)
21
p.print_num()
22
# 水池里面有乌龟2只，小鱼3条
水池里面有乌龟2只，小鱼3条
类、类对象和实例对象
类对象和实例对象

类对象：创建一个类，其实也是一个对象也在内存开辟了一块空间，称为类对象，类对象只有一个。

class A(object):
       pass

实例对象：就是通过实例化类创建的对象，称为实例对象，实例对象可以有多个。

【例子】

1
class A(object):
2
    pass
3
​
4
# 实例化对象 a、b、c都属于实例对象。
5
a = A()
6
b = A()
7
c = A()
类属性：类里面方法外面定义的变量称为类属性。类属性所属于类对象并且多个实例对象之间共享同一个类属性，说白了就是类属性所有的通过该类实例化的对象都能共享。

【例子】

1
class A():
2
    a = 0  #类属性
3
    def __init__(self, xx):
4
        A.a = xx  #使用类属性可以通过 （类名.类属性）调用。
实例属性：实例属性和具体的某个实例对象有关系，并且一个实例对象和另外一个实例对象是不共享属性的，说白了实例属性只能在自己的对象里面使用，其他的对象不能直接使用，因为self是谁调用，它的值就属于该对象。

【例子】

1
# 创建类对象
2
class Test(object):
3
    class_attr = 100  # 类属性
4
​
5
    def __init__(self):
6
        self.sl_attr = 100  # 实例属性
7
​
8
    def func(self):
9
        print('类对象.类属性的值:', Test.class_attr)  # 调用类属性
10
        print('self.类属性的值', self.class_attr)  # 相当于把类属性 变成实例属性
11
        print('self.实例属性的值', self.sl_attr)  # 调用实例属性
12
​
13
​
14
a = Test()
15
a.func()
16
​
17
# 类对象.类属性的值: 100
18
# self.类属性的值 100
19
# self.实例属性的值 100
20
​
21
b = Test()
22
b.func()
23
​
24
# 类对象.类属性的值: 100
25
# self.类属性的值 100
26
# self.实例属性的值 100
27
​
28
a.class_attr = 200
29
a.sl_attr = 200
30
a.func()
31
​
32
# 类对象.类属性的值: 100
33
# self.类属性的值 200
34
# self.实例属性的值 200
35
​
36
b.func()
37
​
38
# 类对象.类属性的值: 100
39
# self.类属性的值 100
40
# self.实例属性的值 100
41
​
42
Test.class_attr = 300
43
a.func()
44
​
45
# 类对象.类属性的值: 300
46
# self.类属性的值 200
47
# self.实例属性的值 200
48
​
49
b.func()
50
# 类对象.类属性的值: 300
51
# self.类属性的值 300
52
# self.实例属性的值 100
类对象.类属性的值: 100

self.类属性的值 100

self.实例属性的值 100

类对象.类属性的值: 100

self.类属性的值 100

self.实例属性的值 100

类对象.类属性的值: 100

self.类属性的值 200

self.实例属性的值 200

类对象.类属性的值: 100

self.类属性的值 100

self.实例属性的值 100

类对象.类属性的值: 300

self.类属性的值 200

self.实例属性的值 200

类对象.类属性的值: 300

self.类属性的值 300

self.实例属性的值 100
注意：属性与方法名相同，属性会覆盖方法。

【例子】

1
class A:
2
    def x(self):
3
        print('x_man')
4
​
5
​
6
aa = A()
7
aa.x()  # x_man
8
aa.x = 1
9
print(aa.x)  # 1
10
aa.x()
11
# TypeError: 'int' object is not callable
x_man

1
什么是绑定？
Python 严格要求方法需要有实例才能被调用，这种限制其实就是 Python 所谓的绑定概念。

Python 对象的数据属性通常存储在名为.__ dict__的字典中，我们可以直接访问__dict__，或利用 Python 的内置函数vars()获取.__ dict__。

【例子】

1
class CC:
2
    def setXY(self, x, y):
3
        self.x = x
4
        self.y = y
5
​
6
    def printXY(self):
7
        print(self.x, self.y)
8
​
9
​
10
dd = CC()
11
print(dd.__dict__)
12
# {}
13
​
14
print(vars(dd))
15
# {}
16
​
17
print(CC.__dict__)
18
# {'__module__': '__main__', 'setXY': <function CC.setXY at 0x000000C3473DA048>, 'printXY': <function CC.printXY at 0x000000C3473C4F28>, '__dict__': <attribute '__dict__' of 'CC' objects>, '__weakref__': <attribute '__weakref__' of 'CC' objects>, '__doc__': None}
19
​
20
dd.setXY(4, 5)
21
print(dd.__dict__)
22
# {'x': 4, 'y': 5}
23
​
24
print(vars(CC))
25
# {'__module__': '__main__', 'setXY': <function CC.setXY at 0x000000632CA9B048>, 'printXY': <function CC.printXY at 0x000000632CA83048>, '__dict__': <attribute '__dict__' of 'CC' objects>, '__weakref__': <attribute '__weakref__' of 'CC' objects>, '__doc__': None}
26
​
27
print(CC.__dict__)
28
# {'__module__': '__main__', 'setXY': <function CC.setXY at 0x000000632CA9B048>, 'printXY': <function CC.printXY at 0x000000632CA83048>, '__dict__': <attribute '__dict__' of 'CC' objects>, '__weakref__': <attribute '__weakref__' of 'CC' objects>, '__doc__': None}
{}

{}

{'__module__': '__main__', 'setXY': <function CC.setXY at 0x000002200822BD08>, 'printXY': <function CC.printXY at 0x000002200822BF28>, '__dict__': <attribute '__dict__' of 'CC' objects>, '__weakref__': <attribute '__weakref__' of 'CC' objects>, '__doc__': None}

{'x': 4, 'y': 5}

{'__module__': '__main__', 'setXY': <function CC.setXY at 0x000002200822BD08>, 'printXY': <function CC.printXY at 0x000002200822BF28>, '__dict__': <attribute '__dict__' of 'CC' objects>, '__weakref__': <attribute '__weakref__' of 'CC' objects>, '__doc__': None}

{'__module__': '__main__', 'setXY': <function CC.setXY at 0x000002200822BD08>, 'printXY': <function CC.printXY at 0x000002200822BF28>, '__dict__': <attribute '__dict__' of 'CC' objects>, '__weakref__': <attribute '__weakref__' of 'CC' objects>, '__doc__': None}
一些相关的内置函数（BIF）
issubclass(class, classinfo) 方法用于判断参数 class 是否是类型参数 classinfo 的子类。
一个类被认为是其自身的子类。
classinfo可以是类对象的元组，只要class是其中任何一个候选类的子类，则返回True。
【例子】

1
class A:
2
    pass
3
​
4
​
5
class B(A):
6
    pass
7
​
8
​
9
print(issubclass(B, A))  # True
10
print(issubclass(B, B))  # True
11
print(issubclass(A, B))  # False
12
print(issubclass(B, object))  # True
True

True

False

True
isinstance(object, classinfo) 方法用于判断一个对象是否是一个已知的类型，类似type()。
type()不会认为子类是一种父类类型，不考虑继承关系。
isinstance()会认为子类是一种父类类型，考虑继承关系。
如果第一个参数不是对象，则永远返回False。
如果第二个参数不是类或者由类对象组成的元组，会抛出一个TypeError异常。