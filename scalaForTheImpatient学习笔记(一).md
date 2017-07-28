## 基础
以`val`关键词定义的是常量,以`var`定义的是变量.
scala中, 声明值或变量但不初始化会报错. 变量的类型在初始化时根据初始值确定. 当然, 我们也可以指定类型. 比如
```scala
val greeting: String = null
val greeting: Any = "Hello"
```

scala中, 每条语句并不需要分号(`;`)结尾, 只有在同一行中多条语句需要使用分号
scala中, 可以将多个值放在一起声明
```scala
val xmax, ymax = 100 // Sets xmax and ymax to 100
var greeting, message: String = null	// greeting and message are both strings, initialized with null
```

字符串在scala中被隐式的转换为StringOps对象

scala重载了算术运算符, 这样使用起来更加的直观. 
```scala
a + b
a.+(b)	//两者是等同的
```

scala中, 并没有提供`++`和`--`运算符

函数在scala中变成了一等公民, 可直接进行调用
在scala中, 通过`import`引入包时, 如果包是以`scala`开头的, 则可被省去. 比如
```scala
import scala.math._  // 等同于 import math._
scala.math.sqrt(2)	 // 等同于 math.sqrt(2)
```

scala中没有静态对象. 不过有个类似的特性, 称为单例对象(singleton object).另外, 一个类通常有个伴生对象(companion object), 可以当做静态对象使用. 比如
```scala
BigInt.probablePrime(100, scala.util.Random)	//scala.util.Random是个单例对象
```

scala中, 不带参数的方法调用是可以省略`()`

apply方法类似于python中的`__call()__`方法, 是对`()`操作符的重载

scalaDoc使用技巧
1. 点击`X`可清空过滤器
2. 类名旁边的`O`或`C`分别表示伴生对象或类
3. 如果想使用数字类型, 查看`RichInt`,`RichDouble`等, 字符串查看`StringOps`
4. 有些比较奇怪的函数, 比如`unary_-`, 表示负操作符
