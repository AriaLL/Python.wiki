# Python Notes:
## 1. 标识符(标示符是自己定义的,如变量名,函数名等)：
### a. 标识符由字母、数字和下划线组成,且数字不能开头
b. 标识符对大小写敏感
2. 注释
 a. 单行注释以 # 开头
 b. 多行注释可以用多个 # 号，还有 ''' 和 """
3. Python 通常是一行写完一条语句，但如果语句很长，我们可以使用反斜杠(\)来实现多行语句
 e.g.:total = item_one + \
        item_two + \
        item_three
 在 [], {}, 或 () 中的多行语句，不需要使用反斜杠(\)
 e.g.:total = ['item_one', 'item_two', 'item_three',
               'item_four', 'item_five']
4. Python所有的数据类型：
Number（数字）
String（字符串）
List（列表）
Tuple（元组）
Sets（集合）
Dictionary（字典）
不可变数据（四个）：Number（数字）、String（字符串）、Tuple（元组）、Sets（集合）
可变数据（两个）：List（列表）、Dictionary（字典）
5. 空行
 a.函数之间或类的方法之间用空行分隔，表示一段新的代码的开始。类和函数入口之间也用一行空行分隔，以突出函数入口的开始。
 b.空行与代码缩进不同，空行并不是Python语法的一部分。书写时不插入空行，Python解释器运行也不会出错。但是空行的作用在于分隔两段不同功能或含义的代码，便于日后代码的维护或重构。
Note：空行也是程序代码的一部分。
6. 关键字end可以用于将结果输出到同一行，或者在输出的末尾添加不同的字符
 e.g.:print( x, end=" " )
7. 查询变量所指的对象类型:
 a.type()
 b.a = 1
   isinstance(a, int)
   True
 区别：type()不会认为子类是一种父类类型。
      isinstance()会认为子类是一种父类类型。
      type 是用于求一个未知数据类型对象，而 isinstance 是用于判断一个对象是否是已知类型。
8. Python赋值运算符：
+=	加法赋值运算符	c += a 等效于 c = c + a
-=	减法赋值运算符	c -= a 等效于 c = c - a
*=	乘法赋值运算符	c *= a 等效于 c = c * a
/=	除法赋值运算符	c /= a 等效于 c = c / a
%=	取模赋值运算符	c %= a 等效于 c = c % a
**=	幂赋值运算符	c **= a 等效于 c = c ** a
//=	取整除赋值运算符	c //= a 等效于 c = c // a
9. if语句的关键字为：if – elif – else
Note:a.每个条件后面要使用冒号 :，表示接下来是满足条件后要执行的语句块
     b.使用缩进来划分语句块，相同缩进数的语句在一起组成一个语句块
     c.在Python中没有switch – case语句
10. 我们可以通过设置条件表达式永远不为 false 来实现无限循环，无限循环在服务器上客户端的实时请求非常有用。
11. 如果你需要遍历数字序列，可以使用内置range()函数
12. Python pass是空语句，是为了保持程序结构的完整性
    pass 不做任何事情，一般用做占位语句
13. 格式化字符串的函数 str.format()，它增强了字符串格式化的功能, 基本语法是通过 {} 和 : 来代替以前的 % 。
format 函数可以接受不限个参数，位置可以不按顺序。
e.g.:
 >>>"{} {}".format("hello", "world")    # 不设置指定位置，按默认顺序
   'hello world'
 >>> "{0} {1}".format("hello", "world")  # 设置指定位置
    'hello world'
 >>> "{1} {0} {1}".format("hello", "world")  # 设置指定位置
    'world hello world'