## 模式匹配和样例类

### 更好的switch
scala提供的模式匹配比Java中的switch语句更好
```scala
val ch: Char = ...
ch match {
	case '+' => sign = 1
	case '-' => sign = -1
	case _ => sign = 0
}

//也可以写成
sign = ch match {
	case '+' => 1
	case '-' => -1
	case _ => 0
}
```

- `case _`相当于default语句
- 如果没有匹配到的模式, 会抛出MatchError异常
- 不再需要break语句跳出了
- match表达式可以使用任意类型, 而不仅仅为数字
	```scala
	color match {
		case Color.RED => ...
		case Color.BLACK => ...
		...
	}
	```

### 守卫
可以在case条件中添加守卫,守卫可以是任何Boolean条件
```scala
ch match {
	case '+' => sign = 1
	case '-' => sign = -1
	case _ if Character.isDigit(ch) => digit = Character.digit(ch, 10)
	case _ => sign = 0
}
```

### 模式中的变量
如果case关键词后面跟一个变量名, 那么匹配的表达式会被赋值给那个变量.
```scala
str(i) match {
	case '+' => sign = 1
	case '-' => sign = -1
	case ch => digit = Character.digit(ch, 10)
}
```

我们可可以将上面的`case _`中的`_`看成一个特殊的情况, 变量名为`_`

可以在守卫中使用变量
```scala
str(i) match {
	case ch if Character.isDigit(ch) => digit = Character.digit(ch, 10)
	...
}
```

注意case语句是如何区分变量和常量的. 看下面的例子
```scala
import scala.math._
x match {
	case Pi => ...
	...
}
```

scala认为, 变量必须以小写字母开头.因此上面的`Pi`被认为是常量. 如果有一个小写字母开头的常量, 则需要将其包在反引号中
```scala
import java.io.File._
str match {
	case `pathSeparator` => ...
	...
}
```

### 类型模式
你可以对表达式的类型进行匹配.
```scala
obj match {
	case x: Int => x
	case s: String => Integer.parseInt(s)
	case _: BigInt => Int.MaxValue
	case _ => 0
}
```

在scala中, 更倾向于使用这样的模式匹配, 而不是isInstanceOf操作符.
在匹配类型时, 必须要给出变量名.上述例子中第一个匹配项,匹配到的值被当作Int绑定到x,第二个匹配项, 值被当作String绑定到s. 如果不给变量名, 则会拿对象本身来进行匹配
```scala
obj match {
	case _: BigInt => Int.MaxValue //匹配任何为BigInt类型的对象
	case BigInt => -1 //匹配类型为Class的BigInt对象
}
```

注意, 泛型由于在运行期间会被擦掉, 因此不能在Map中使用泛型匹配, 但是对于数组元素则可以使用类似Array[Int]
```scala
case m: Map[String, Int] => ... // Don't

//应该使用通用的映射
case m: Map[_, _] => ... 
```

### 匹配数组, 列表和元组
```scala
//匹配数组
arr match {
	case Array(0) => "0"
	case Array(x, y) => x + " " + y
	case Array(0, _*) => "0 ..."
	case _ => "something else"
}

//匹配列表
lst match {
	case 0 :: Nil => "0"
	case x :: y :: Nil => x + " " + y
	case 0 :: tail => "0 ..."
	case _ => "something else"
}

//匹配元组
pair match {
	case (0, _) => "0 ..."
	case (y, 0) => y + " 0"
	case _ => "neither is 0"
}
```

### 提取器
模式匹配的背后是提取器(`unapply,unapplySeq`)机制, 其将对象转换为构造参数. 如下的匹配模式
```scala
arr match {
	case Array(0, x) => ...
	...
}
```

将调用`Array.unapplySeq`方法生成一个序列的值.

正则表达式是另一个适合使用提取器的场景. 可以使用提取器来匹配正则中的每个分组
```scala
val pattern = "([0-9]+) ([a-z]+)".r
"99 bottles" match {
	case pattern(num, item) => ...
	// Sets num to "99", item to "bottles"
}
```

### 样例类(Case Class)
样例类是一种特殊的类,它们经过优化以被用于模式匹配. 
```scala
abstract class Amount
case class Dollar(value: Double) extends Amount
case class Currency(value: Double, unit: String) extends Amount
```

这样当我们有一个类型为Amount的对象时,可进行模式匹配, 并将属性值绑定到对象
```scala
amt match {
	case Dollar(v) => "$" + v
	case Currency(_, u) => "Oh noes, I got " + u
	case Nothing => ""
}
```

当声明样例类是, 如下几件事自动发生:
- 构造器中的每一个参数都变成val, 除非它被显示的声明为var
- 伴生对象中提供了apply方法, 不用new关键词构造出相应的对象
- 提供了unapply方法让模式匹配可以工作
- 将生成toString,equals,hashCode和copy方法,除非显式的给出这些方法的定义

也可以有针对单例的样例对象
```scala
case object Nothing extends Amount
```

### copy方法和带名参数
如上所述, 样例类的copy方法会创建出和现有对象值相同的新对象.
```scala
val amt = Currency(29.95, "EUR")
val price = amt.copy()
```

我们还可以使用带名参数来修改某些参数
```scala
val price = amt.copy(value = 19.95) // Currency(19.95, "EUR")
val price = amt.copy(unit = "CHF") // Currency(29.95, "CHF")
```

### case语句中的中置表示法
如果unapply方法产生一个对偶, 则你可以在case语句中使用中置表示法.
```scala
amt match { case a Currency u => ... } //等同于Currency(a, u). 将会调用Currency.unapply(amt),返回a和u
```

### 匹配嵌套结构
样例类经常被用于嵌套结构.比如
```scala
abstract class Item
case class Article(description: String, price: Double) extends Item
case class Bundle(description: String, discount: Double, items: Item*) extends Item
```

因为不需要使用new, 因此可以很容易的给出嵌套对象定义
```scala
Bundle("Father's day special", 20.0,
Article("Scala for the Impatient", 39.95),
Bundle("Anchor Distillery Sampler", 10.0,
Article("Old Potrero Straight Rye Whiskey", 79.95),
Article("Junípero Gin", 32.95)))
```

通过模式匹配到特定的嵌套
```scala
//将descr绑定到Bundle的第一个Article的描述
case Bundle(_, _, Article(descr, _), _*) => ...

//也可以使用@表示法将嵌套的值绑定到变量
//art即为Bundle中的第一个Article, 而rest则是剩余Item序列
case Bundle(_, _, art @ Article(_, _), rest @ _*) => ...
```

### 样例类适用场景
和类继承比较, 样例类比较适用于那些标记不会改变的结构. 比如, scala中的List就是用样例类实现的. 简化来看
```scala
abstract class List
case object Nil extends List
case class ::(head: Any, tail: List) extends List
```

列表要么是空的, 要么有一头一尾(尾部可能是空的, 也可能非空).没人会增加一个新的样例.

使用样例类, 有些便捷的地方:
- 模式匹配通常比继承更容易把我们引向更精简的代码
- 构造是不需要使用new,更加易读
- 免费得到toString,equals,hashCode和copy方法

注意: 对于扩展其他样例类的样例类来说, toString,equals,hashCode和copy方法不会被生成. 因此, 如果你有个样例类继承自其他样例类, scala会给你个编译警告. 未来版本可能完全禁止这样的继承关系.

### 密封类(Sealed Class)
当使用样例类来做模式匹配时, 想让编译器帮你确保你已经列出了所有可能的选择,可将样例类的超类声明为`sealed`, 且密封类的所有子类必须与该密封类在相同的文件中定义
```scala
sealed abstract class Amount
case class Dollar(value: Double) extends Amount
case class Currency(value: Double, unit: String) extends Amount
``` 

### 模拟枚举
样例类让你可以在scala中模拟出枚举
```scala
sealed abstract class TrafficLightColor
case object Red extends TrafficLightColor
case object Yellow extends TrafficLightColor
case object Green extends TrafficLightColor

color match {
	case Red => "stop"
	case Yellow => "hurry up"
	case Green => "go"
}
```

如果你觉得这样的实现方式有些重, 可以使用Enumeration助手类

### Option类型
scala标准类库中的Option类型用样例类来表示那种可能存在, 也可能不存在的值. 其样例子类Some包装了某个值,比如Some("Fred").而样例子对象None则表示没有值. 这比使用空字符串的意图更加清晰, 比使用null更加的安全. 

Option支持泛型, Some("Fred")的类型为Option[String]
Map的get方法返回一个Option对象.因此如果对于给定的key没有值,返回None;否则返回值包装在Some中. 我们可以用模式匹配来分析这个值
```scala
scores.get("Alice") match {
	case Some(score) => println(score)
	case None => println("No score")
}
```

不过, 一般我们不这么做, 直接使用getOrElse方法更好
```scala
println(alicesScore.getOrElse("No score"))
```

### 偏函数
被包在花括号内的一组case语句实际上是个偏函数(一个并非对所有输入值都有意义的函数). 它是PartianFunciton[A,B]类的一个实例(A是参数类型, B是返回类型). 该类有两个方法: apply方法从匹配到的模式计算函数值, 而isDefinedAt方法在输入至少匹配其中一个模式时返回true
```scala
val f: PartialFunction[Char, Int] = { case '+' => 1 ; case '-' => -1 }
f('-') // Calls f.apply('-'), returns -1
f.isDefinedAt('0') // false
f('0') // Throws MatchError
```

有一些方法接收PartialFunction作为参数. 比如
```scala
"-3+4".collect { case '+' => 1 ; case '-' => -1 } // Vector(-1, 1)
```

偏函数表达式必须位于编译器可以推断出返回类型的上下文中. 当你把它赋值给一个带有类型声明的变量或者将它作为参数传递是,都符合这个要求