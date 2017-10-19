## 高级类型

### 单例类型
给定任何引用的v,你可以得到类型`v.type`.它有两个可能的值:v或者null.这有什么用呢?看下面的例子:
```scala
class Document {
	def setTitle(title: String) = { ...; this }
	def setAuthor(author: String) = { ...; this }
	...
}

# 可以这么调用了
article.setTitle("Whatever Floats Your Boat").setAuthor("Cay Horstmann")
```

但如果是这样, 问题就来了:
```scala
class Book extends Document {
	def addChapter(chapter: String) = { ...; this }
	...
}

val book = new Book()
book.setTitle("Scala for the Impatient").addChapter(chapter1) // Error
```

这是由于setTitle返回的this被scala推导为Document,而Document没有addChapter方法.要解决此问题, 我们必须将setTitle的返回类型修改为`this.type`:
```scala
def setTitle(title: String): this.type = { ...; this }
```

### 类型投影
在前面, 我们知道scala中的嵌套类从属于包含他的外部对象, 比如:
```scala
import scala.collection.mutable.ArrayBuffer
class Network {
	class Member(val name: String) {
		val contacts = new ArrayBuffer[Member]
	}

	private val members = new ArrayBuffer[Member]

	def join(name: String) = {
		val m = new Member(name)
		members += m
		m
	}
}

val chatter = new Network
val myFace = new Network

val fred = chatter.join("Fred") // Has type chatter.Member
val barney = myFace.join("Barney") // Has type myFace.Member

# 错误,不能将一个对象的嵌套类对象添加到另一个对象相同的嵌套类中
fred.contacts += barney // Error
```

要解决这个问题, 我们可以使用类型投影,比如`Network#Member`
```scala
class Network {
	class Member(val name: String) {
		val contacts = new ArrayBuffer[Network#Member]
	}
	...
}
```

### 路径
如下的类型:
```scala
com.horstmann.impatient.chatter.Member
```

被称之为路径. 在最后的类型之前, 路径的所有组成部分都必须是"稳定的".也就是说, 它必须绑定到单个, 有穷的范围.组成部分必须是如下当中的一种:
- 包
- 对象
- val
- this, super, super[S], C.this, C.super, or C.super[S]

路径的组成部分不能是类,因为比如嵌套的内部类并不是单个类型.另外,类型也不能是var
```scala
var chatter = new Network
...
val fred = new chatter.Member // Error—chatter is not stable
```

### 类型别名
对于复杂类型, 可以用type关键字创建一个简单的别名.
```scala
class Book {
	import scala.collection.mutable._
	type Index = HashMap[String, (Int, Int)]
	...
}
```

这样,就可以使用`Book.Index`而不是`scala.collection.mutable.HashMap[String, (Int, Int)]`
类型别名必须被嵌套在类或对象中,不能出现在scala文件的顶层. 但在scala交互界面(REPL)中则可以在顶层声明type, 这是由于REPL中所有内容都隐式的包含在一个顶层对象当中. 

同时, type关键字还可被用在在子类中被具体化的抽象类型. 
```scala
abstract class Reader {
	type Contents
	def read(fileName: String): Contents
}
```

### 结构类型
所谓的"结构类型"指的是一组关于抽象方法, 字段和类型的规格说明, 这些抽象方法, 字段和类型是满足该规格的类型必须具备的.比如:
```scala
def appendLines(target: { def append(str: String): Any },
lines: Iterable[String]) {
	for (l <- lines) { target.append(l); target.append("\n") }
}
```

这样, 可以对任何拥有append方法的类的实例调用appendLines方法. 这点类似于python的在"鸭子类型"

### 复合类型
复合类型定义如下:
```scala
T1 with T2 with T3 ...
```

要想成为该复合类型的实例, 某个值必须满足每个类型的要求,即复合类型也被称为交集类型.
你可以用复合类型来操纵那些必须提供多个特质的值:
```scala
val image = new ArrayBuffer[java.awt.Shape with java.io.Serializable]
```

可以将结构类型的声明添加到简单类型或复合类型中. 比如
```scala
Shape with Serializable { def contains(p: Point): Boolean }
```

上述类型的实例必须是Shape的子类型也是Serializable的子类型, 并且必须有个带Point参数的contains方法. 从技术上说,
```scala
{ def append(str: String): Any }

//是如下代码的简写
AnyRef { def append(str: String): Any }

//复合类型
Shape with Serializable

//是如下代码的简写
Shape with Serializable {}
```

### 中置类型
中置类型是一个带有两个类型参数的类型,以中置的语法表示.比如:
```scala
String Map Int

//等价于
Map[String, Int]
```

所有的中置类型操作符都拥有相同的优先级.且是左结合的(除非他们的名称以`:`结尾)

### 存在类型
存在类型被加入Scala中是为了和java的类型通配符兼容.存在类型的定义方式是在类型表达式之后跟上`forSome{...}`,花括号中包含了type和val的声明.比如:
```scala
Array[T] forSome { type T <: JComponent }

//等价于
Array[_ <:JComponent]
```

scala的类型通配符只不过是存在类型的语法糖.比如:
```scala
Array[_]	//等价于 Array[T] forSome { type T }
Map[_, _]	//等价于 Map[T, U] forSome { type T; type U }
```

### scala类型系统
![scala类型系统](attachment/img/18/scala-types.png)

### 自身类型
自身类型可以让特质只能被混入给定类型的子类中.比如如下代码,LoggedException特质只能被混入扩展自Exception的类:
```scala
trait Logged {
 def log(msg: String)
}

trait LoggedException extends Logged {
	this: Exception =>
	def log() { log(getMessage()) }
	// OK to call getMessage because this is an Exception
}
```

### 依赖注入

### 抽象类型
类或特质可以定义一个在子类中被具体化的抽象类型(abstract type). 比如:
```scala
trait Reader {
	type Contents
	def read(fileName: String): Contents
}

class StringReader extends Reader {
	type Contents = String
	def read(fileName: String) = Source.fromFile(fileName, "UTF-8").mkString
}

class ImageReader extends Reader {
	type Contents = BufferedImage
	def read(fileName: String) = ImageIO.read(new File(fileName))
}
```

当然, 我们可以可以通过类型参数来实现
```scala
trait Reader[C] {
	def read(fileName: String): C
}

class StringReader extends Reader[String] {
	def read(fileName: String) = Source.fromFile(fileName, "UTF-8").mkString
}

class ImageReader extends Reader[BufferedImage] {
	def read(fileName: String) = ImageIO.read(new File(fileName))
}
```

那种方式更好些呢,scala提供了如下准则:
- 如果类型是在类被实例化时给出, 则使用类型参数.比如构造HashMap[String,Int],你会想要在这个时候控制使用的类型
- 如果类型是在子类中给出, 则使用抽象类型

### 家族多态

