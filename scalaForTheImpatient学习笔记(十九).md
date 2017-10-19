## 解析

## Actor

## 隐式转换和隐式参数

### 隐式转换
所谓的隐式转换函数, 指的是那种以`implicit`关键字声明的带有单个参数的函数.其会将值从一种类型转换为另一种类型
```scala
implicit def int2Fraction(n: Int) = Fraction(n, 1)	//隐式转换函数, 将int转换为Fraction
val result = 3 * Fraction(4, 5) // Calls int2Fraction(3)
```

### 利用隐式转换丰富现有类库的功能
对于Java程序员, 我们可能希望`java.io.File`能提供个`read`方法来读取文件, 这可以通过scala的隐式转换来实现
```scala
class RichFile(val from: File) {
	def read = Source.fromFile(from.getPath).mkString
}

// File对象将自动的被转换为RichFile对象,并可调用read方法
implicit def file2RichFile(from: File) = new RichFile(from)
```

### 引入隐式转换
scala会考虑如下的隐式转换函数:
- 位于源或目标类型的伴生对象中的隐式函数
- 位于当前作用域可以以单个标识符指代的隐式函数

如果我们把上面的`int2Fraction`隐式转换函数放入`com.horstmann.impatient.FractionConversions`包中, 要引入隐式转换函数需要:
```scala
import com.horstmann.impatient.FractionConversions._

//注意: 不能这样引入
import com.horstmann.impatient.FractionConversions
//这样对转换函数的实际使用是FractionConversions.int2Fraction, 起不到自动转换的目的
```

可以引入局部化来避免不想要的转换发生
```scala
object Main extends App {
	import com.horstmann.impatient.FractionConversions._
	val result = 3 * Fraction(4, 5) // Uses imported conversion
	println(result)
}
```

如果要排除特定的隐式转换, 可以
```scala
import com.horstmann.impatient.FractionConversions.{fraction2Double => _, _}
// Imports everything but fraction2Double
```

### 隐式转换规则
隐式转换用于如下三种情况:
- 当表达式的类型和预期的类型不同时
	```scala
	// Calls fraction2Double since sqrt expects a Double
	sqrt(Fraction(1, 4))
	```

- 当对象访问一个不存在的成员时
	```scala
	// Calls file2RichFile since File has no read method
	new File("README").read
	```

- 当对象调用某个方法, 而该方法的参数声明和传回参数不匹配时
	```scala
	// Calls int2Fraction since the * method of Int doesn't accept a Fraction
	3 * Fraction(4, 5)
	```

另外, 如下三种情况下编译器不会尝试隐式转换:
- 代码能够在不使用隐式转换的前提下通过编译
- 编译器不会尝试同时执行多个转换
- 存在二义性的转换,编译器会执行报错

### 隐式参数
函数或方法可以带有一个标记为`implicit`的参数列表. 这种情况下, 编译器会查找缺省值,提供给该函数或方法.
```scala
case class Delimiters(left: String, right: String)

def quote(what: String)(implicit delims: Delimiters) =
delims.left + what + delims.right
```

你可以用一个显式的Delimiters对象来调用quote方法
```scala
quote("Bonjour le monde")(Delimiters("«", "»")) // Returns «Bonjour le monde»
```

注意这里有两个参数列表, 这个函数是科里化的.
你可以可以省略隐式参数列表
```scala
quote("Bonjour le monde")
```

这种情况下, 编译器会查找一个类型为Delimiters的隐式值.这必须是一个被声明为implicit的值.编译器将会在如下两个地方查找这样的一个对象:
- 当前作用域所有可用用单个标识指代的满足要求的val或def
- 与所要求类型相关联的类型的伴生对象

### 利用隐式参数进行隐式转换
隐式的函数参数也可以被用作隐式转换.先看如下的例子:
```scala
def smaller[T](a: T, b: T) = if (a < b) a else b 
```

这实际上是不行的,因为编译器不知道a和b属于一个带有`<`操作符的类型(我们可以通过前面介绍过的泛型类型界定上限来解决此问题), 我们可以提供一个转换函数来达到此目的
```scala
def smaller[T](a: T, b: T)(implicit order: T => Ordered[T])
= if (order(a) < b) a else b
```

上例中, 由于order是一个带有单个参数的函数,被打上了implicit标签, 并且有一个以单个标识符出现的名称.所有, 它不仅是一个隐式参数, 还是一个隐式转换. 正因为这样, 我们可以在函数体中略去对order的显示调用
```scala
def smaller[T](a: T, b: T)(implicit order: T => Ordered[T])
= if (a < b) a else b // Calls order(a) < b if a doesn't have a < operator
```

### 上下文界定
类型参数可以用一个形式为`T:M`的上下文界定, 其中M是另一个泛型类型,它要求作用域中存在一个类型为`M[T]`的隐式值.例如
```scala
class Pair[T : Ordering]
```

要求存在一个类型为`Ordering[T]`的隐式值.该隐式值可以被用在该类的方法中, 考虑如下示例:
```scala
class Pair[T : Ordering](val first: T, val second: T) {
	def smaller(implicit ord: Ordering[T]) =
	if (ord.compare(first, second) < 0) first else second
}
```

如果我们new一个Pair(40,2),编译器将推导出我们需要`Pair[Int]`. 由于Predef作用域中有一个类型为`Ordering[Int]`的隐式值,因此Int满足上下文界定.

或者, 你可以可以利用Ordered特质中定义的从Ordering到Ordered的隐式转换.
```scala
class Pair[T : Ordering](val first: T, val second: T) {
	def smaller = {
		import Ordered._;
		if (first < second) first else second
	}
}
```

### 类型证明

### @implicitNotFound注解
`@implicitNotFound`注解告诉编译器在不能构造出带有该注解的类型的参数是给出错误提示.目的是为了给程序员有意义的错误提示

### CanBuildFrom解读

## 定界和延续

