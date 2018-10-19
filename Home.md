Welcome to the python3-p1 wiki!

* 退出指令
quit（）     /    CTRL-Z (^Z)  /  exit（）
PowerShell  命令行终端程序
Terminal      终端

* 新建目录
new-item（新建目录）
mkdir mystuff
mkdir   建立一个新的子目录（DOS命令）mystuff  我的东西（目录名称）

* 改变目录
cd   有时也写作chdir（change directory，改变目录），是在Unix、Windows和DOS操作系统下用于改变工作目录的命令行命令。
如何在已经进入某一个文件时再退出进入其他目录 输入cd E:\pthw(E必须为大写）

* 其它
path          路径
Type         类型
file            文件
directory   目录
dir （directory，目錄）是一個條列檔案及目錄的命令行界面指令

python代码里包含对  Monty Python's Flying Circus（BBC出品从1969年一直播放到1974年的英国电视喜剧）的引用，Python的作者  Guido van Rossum  是它的粉丝。这就是为什么  Spam  和  eggs  这两个词经常用作  Python  中占位符的原因，而  foo  和  bar  则经常用于其它的编程语言。

程序员世界里最著名的程序是什么？当然是  "Hello world!"  。这个比较悠久的传统，从1972年开始被无数人当作来到编程世界的第一个程序。

Python 3.0+版本已经把print作为一个内置函数，后面的内容都要加上括号吗？

* \# octothorpe）有很多的英文名字，如pound（英镑符）、hash（电话的#键）、mesh（网）等。
* ＃评论，这样你以后就可以阅读你的程序了。
＃＃后面的任何内容都被python忽略了。
* print（“我可以像这样编写代码。”）＃和后面的注释被忽略
 * ＃您还可以使用注释来“禁用”或注释掉代码： #print（“这不会运行。”）
* print("Hi # there.")  #井号处于字符串内部，这时它只是一个普通字符，而不代表注释的意思。
* 逗号，逗号在字符串中作分隔的作用；
* 浮点数，精确的数位表达；
* 百分号，在编程中除法我们用了 / ，而求余数则选择了 % 这个符号；
* 幂乘，幂乘也叫乘方，即求  n  个相同乘数的乘积运算，比如  2**3  ，乘数是2，n  为3，计算方式为  2*2*2，幂乘结果为8。
* // 除后取整运算符来表示商运算。
* 取余运算符用%来表示取余运算。
* 运算优先级：在美国，我们用  PEMDAS  这个简称来辅助记忆，括号（Parentheses）,指数（Exponets）,乘（Multiplication）,除（Division）,加（Addition）,减（Subtraction）,这也是python里的运算优先级，但这也不是绝对的优先次序，所以你可以把  PEMDAS  写成  PE(M&D)(A&S)。
* 变量，用来指代某个东西的名字。
* _  下划线（underscore）字符，这个字符在变量里通常被用作假想的空格，用来隔开单词。
不可以直接用空格吗？
* =单等号是赋值，==双等号是检查两边的值是否相等。
* 一串字符串（String）是字符（Characters）的序列（Sequence），基本上字符串就是一串字符。
字符串是以单引号或双引号括起来的任意文本。
字符串是计算机处理的主要数据。
* 变量名要以字母开头所以  a1  可以，但  1  不行。
* 如何将浮点数四舍五入，你可以使用  round()  函数，如  round(1.7333)
* 格式化字符
要在字符串中嵌入变量，你需要使用{}符号，把变量放在里边，你的字符串还必须以  f   开头，f  是格式化（format）的意思，例如  f"Hello {somevar}"。这种  f 、引号和 {} 的组合相当于告诉  python  ：“嘿，这是一个格式化字符串，把这几个变量放在那几个位置就可以了”

* 格式化字符
format是是python2.6新增的一个格式化字符串的方法，相对于老版的%格式方法；
在 Python 裡頭，目前的最新版本 (3.6.2) 中總共有 3 種不同的方式來達成字串格式化 (String format)。分別是 %-formatting、str.format 以及 f-string。本文將會逐一介紹這些 Python 的字串格式化方式。
http://blog.51cto.com/androidguy/2175680?source=dra
* 格式化字符串的常见形式
.format('snow')

* python中formatter的用法：  https://youngershen.readthedocs.io/en/latest/python-formater-manual-2014-09-14.html
>  ##### 几个重要的概念
>* Logger 记录器，暴露了应用程序代码能直接使用的接口。
>* Handler 处理器，将（记录器产生的）日志记录发送至合适的目的地。
>* Filter 过滤器，提供了更好的粒度控制，它可以决定输出哪些日志记录。
>* Formatter 格式化器，指明了最终输出中日志记录的布局。
https://www.jianshu.com/p/1e08cca7e587
https://www.jianshu.com/p/aaab404ce79d
* 使用三个双引号或单引号创建的字符串将保留原始的输入状态，在里面的回车将被自动转义为  \n 。
* 转义序列（escape sequence）
* 换行字符（new line character）
* 输入
Python3.x 中 input() 函数接受一个标准输入数据，返回为 string 类型。
Python2.x 中 input() 相等于 eval(raw_input(prompt)) ，用来获取控制台的输入。

* pydoc命令,python中pydoc模块可以从python代码中获取docstring，然后生成帮助信息。https://www.cnblogs.com/meitian/p/6704488.html
* python open() 函数用于打开一个文件，创建一个 file 对象，相关的方法才可以调用它进行读写
http://www.runoob.com/python/python-func-open.html
* open( open() 函数用于打开一个文件，创建一个 file 对象，相关的方法才可以调用它进行读写。)  http://www.runoob.com/python/python-func-open.html
* file      http://www.runoob.com/python/os-file-methods.html
* os        (菜鸟教程) http://www.runoob.com/python/os-file-methods.html
* os.path  http://www.cnblogs.com/dkblog/archive/2011/03/25/1995537.html (

os.path模块主要用于文件的属性获取)
* sys       (极客学院) http://wiki.jikexueyuan.com/project/simple-python-course/example-eight-one.html
* import 
* argv（参数变量），这是一个非标准的编程术语，这个变量保存着你运行python脚本时传递给python脚本的参数。
* \*argv  接受函数的参数，然后放到args的列表中，和argv差不多
* sys   sys.argv是获取运行python文件的时候命令行参数  http://wiki.jikexueyuan.com/project/simple-python-course/example-eight-one.html 
 https://www.cnblogs.com/cherishry/p/5725184.html
* agrv和input（）的不用在于用户输入的时机，如果参数实在执行命令的时候就要输入，就用argv，如果实在脚本运行过程中需要用户输入，那就用 input（）
> from  sys import  argv  初学理解：
>* sys 为内置模块，提供了许多函数和变量来处理 Python 运行时环境的不同部分。是固定的用法，不能自己随便写名字代替它，这行的作用就是要把用到的东西（比如需要什么特定函数什么之类的）从这个东西存放的模块中引入程序中。
就好比C语言中的strlen()函数、strcat()函数（、strcmp()函数等等，需要写入头文件#include<string.h>预处理命令。经过预处理后，这几个函数才能用。
>* argv就是列表（参数变量），是编程术语。在解释器启动后, argv 列表包含了传递给脚本的所有参数, 第一个元素为脚本自身的名称。
原文：https://blog.csdn.net/lb812913059/article/details/51881952?utm_source=copy 
* python导入模块的几种方法  http://codingpy.com/article/python-import-101/
* exists 这个命令将文件名字符串作为参数，如果文件存在，他将返回True，否则将返回  False  。

* def  在Python中，定义一个函数要使用def语句，依次写出函数名、括号、括号中的参数和冒号:，然后，在缩进块中编写函数体，
* 如何将浮点数四舍五入？  使用 round（）函数，如 round（1.7333）
* Python 中return用法及意义  https://www.jianshu.com/p/3e42b7c681f9
![微信图片_20181019124840.png](https://upload-images.jianshu.io/upload_images/4225219-6f00818f56344024.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


*