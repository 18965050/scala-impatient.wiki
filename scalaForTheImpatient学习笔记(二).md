## 控制结构和函数

### 条件表达式
在scala中, 你可以这么写(类似python写法)
```scala
if (x > 0) 1 else -1
```

甚至于, if/else的返回值可以不是相同类型
```scala
if (x > 0) "positive" else -1	//此时, 返回值的类型为String和Int的超类,即Any
```

如果else部分缺失, 应该写成
```scala
if (x > 0) 1 else ()	// ()表示Unit类型, 代表java中的void
```

scala中没有switch语句, 但有个很强大的模式匹配机制

REPL控制台存在短视问题.比如下面代码
```scala
val x=1
if (x > 0) 1
else if (x == 0) 0 else -1	
```

当执行if语句块时, 就会输出, 而对于else部分则报错了. 解决此问题有两个方法:
1. 使用`{}`. 比如写成:
	```scala
	if (x > 0) {1
	} else if (x == 0) 0 else -1	
	```
2. REPL进入paste模式(REPL输入`:paste`即可)

scala语句结束不需要写`;`(分号只有在一行多条语句中才使用). 当然, 写也没有什么问题(这点和python不同)

### 语句块
和Java或C++不同, scala语句块是有返回值的. 返回值即为最后一个语句的值. 但赋值语句的返回值为Unit(即Java中的void)
```scala
val distance = { val dx = x - x0; val dy = y - y0; sqrt(dx * dx + dy * dy) }	//distance值为sqrt输出

{ r = r * n; n -= 1 }	//此语句块的返回值为(),是个Unit类型, 因为n-=1是个赋值语句
```

千万不要向python一样,这样赋值
```scala
x=y=1	//y的值为1, x的值为(), 是个Unit类型
```

### 循环
#### while
scala中的while和Java中的相同
```scala
while (n > 0) {
	r = r * n
	n -= 1
}
```

#### for
scala中的for语句要写出`for (i <- expr)`这种格式, 注意`i`前面不需要`var`关键字.`i`生命周期为for语句块的生命周期
```scala
for (i <- 1 to n)	// 注意取的是[1,n]的区间
	r = r * i

for (i <- 1 until n)	// 取的是[1,n)的区间
	r = r * i
```

for语句有些高级用法:
1. 多个生成器
	```scala
	for (i <- 1 to 3; j <- 1 to 3) print((10 * i + j) + " ")	// Prints 11 12 13 21 22 23 31 32 33
	```

2. 守卫, 即以if开头的Boolean表达式. 注意if前没有分号
	```scala
	for (i <- 1 to 3; j <- 1 to 3 if i != j) print((10 * i + j) + " ")	// Prints 12 13 21 23 31 32	
	```

3. 使用任意多的定义, 供循环变量使用
	```scala
	for (i <- 1 to 3; from = 4 - i; j <- from to 3) print((10 * i + j) + " ")	// Prints 13 22 23 31 32 33
	```	

4. 用`yield`关键词构造for推导式(类似python中的comprehension)
	```scala
	for (i <- 1 to 10) yield i % 3	// Yields Vector(1, 2, 0, 1, 2, 0, 1, 2, 0, 1)
	```

5. 可以在for语句中通过换行来替换分号
	```scala
	for { i <- 1 to 3
	from = 4 - i
	j <- from to 3 }
	```


#### break,continue
scala中没有break或continue语句,要完成相同功能, 可以
1. 使用Boolean型变量
2. 使用嵌套函数, 从函数中return
3. 使用Breaks对象的break方法
	```scala
	import scala.util.control.Breaks._
	breakable {
		for (...) {
		if (...) break; // Exits the breakable block
		...
		}
	}
	```

### 函数
scala中函数的一般定义只需要函数名, 参数和函数体. 注意,并不需要返回值(除了递归函数). 这是由于函数返回值可以由函数体语句块推导出来(语句块的最后一个语句即为返回值)

```scala
def abs(x: Double) = if (x >= 0) x else -x

def fac(n : Int) = {
	var r = 1
	for (i <- 1 to n) r = r * i
	r		//这句不写则函数返回(),表示空类型
}

def fac(n: Int): Int = if (n <= 0) 1 else n * fac(n - 1)
```

scala函数返回可以不写return, 当然写也没什么问题

#### 默认参数
函数的参数可以设置默认值. 和python不同, 默认值并不要求从最后一个参数开始往前设置
```scala
def decorate(str: String, left: String = "[", right: String = "]") =left + str + right

decorate("Hello")	//输出[Hello]

def decorate1(left: String = "[", str: String, right: String = "]") =left + str + right	//这样写也是可以的, 但调用只能

decorate1(str="Hello")
```

函数调用是参数支持位置传参和名称传参.
如果调用传参时, 参数个数不够, 则默认值从最后一个参数往前开始替换
```scala
decorate("Hello",  "[") // 输出[Hello[
```

#### 变长参数
```scala
def sum(args: Int*) = {
	var result = 0
	for (arg <- args) result += arg
	result
}

val s = sum(1, 4, 9, 16, 25)

val s = sum(1 to 5) //不能这么调用.1 to 5返回的是一个Seq, 不是Int类型

val s = sum(1 to 5: _*)	//ok
```

#### 过程
如果函数定义不使用`=`, 表示返回类型为Unit, 即返回空值, 这就是过程
```scala
def box(s : String) { 	// 注意: 没有等号(=)
	val border = "-" * s.length + "--\n"
	println(border + "|" + s + "|\n" + border)
}
```

很多人不建议这么写, 而是写成如下的形式
```scala
def box(s : String):Unit = { 	// 加入等号, 但明确指明返回类型为Unit
	val border = "-" * s.length + "--\n"
	println(border + "|" + s + "|\n" + border)
}
```

### 懒值
scala使用`lazy`关键词来声明懒值, 懒值只有在被调用的情况下才会被初始化. 我们可以认为懒值(`lazy`)是介于`val`和`def`中间状态
```scala
val words = scala.io.Source.fromFile("/usr/share/dict/words").mkString	// 在words定义的时候即被取值
lazy val words = scala.io.Source.fromFile("/usr/share/dict/words").mkString	// words被首次使用是取值
def words = scala.io.Source.fromFile("/usr/share/dict/words").mkString	// words每次调用时取值
```

### 异常
scala中的异常和Java中的异常处理类似, 但没有异常检测(及方法声明时的throws语句)

throw表达式有个特殊的类型:Nothing, 这在if/else条件分支中很有用. 如果一个分支的类型是Nothing, 则if/else的返回类型就是另一个分支的类型.
```scala
if (x >= 0) { sqrt(x)
} else throw new IllegalArgumentException("x should not be negative")	//else抛出的异常类型为Nothing, 因此整个语句返回类型为Double
```

scala异常捕获的方法采用模式匹配的方式(类似Java):
```scala
val url = new URL("http://horstmann.com/fred-tiny.gif")
try {
	process(url)
} catch {
	case _: MalformedURLException => println("Bad URL: " + url)	//不需要关心的异常对象使用'_'表示, 这点和Python一致
	case ex: IOException => ex.printStackTrace()
}
```