## 对象
scala中没有静态方法或字段， 但可以通过object这个语法结构来达到相同的目的
```scala
object Accounts {
	private var lastNumber = 0
	def newUniqueNumber() = { lastNumber += 1; lastNumber }
}

Accounts.newUniqueNumber()
```

对象的构造器在对象第一次被调用时调用.如果一个对象从未被使用 其构造器也不会被执行

对象不能拥有带参数的构造器

### 伴生对象
和类名相同的对象称之为此类的伴生对象. 类和伴生对象可以相互访问私有特性, 且他们必须存在同一个源文件中

### 扩展类或特质的对象
一个object可以扩展(extend)类以及一个或多个特质(trait),其结果为此对象同时拥有类及特质的所有特性, 一个有用的场景就是提供默认对象
```scala
abstract class UndoableAction(val description: String) {
	def undo(): Unit
	def redo(): Unit
}

//提供默认实现
object DoNothingAction extends UndoableAction("Do nothing") {
	override def undo() {}
	override def redo() {}
}

// Open and save not yet implemented
val actions = Map("open" -> DoNothingAction, "save" -> DoNothingAction, ...)	
```

### apply方法
apply方法对应的是`()`操作符调用
```scala
class Account private (val id: Int, initialBalance: Double) {
	private var balance = initialBalance
	...
}

object Account { // The companion object
	def apply(initialBalance: Double) =
	new Account(newUniqueNumber(), initialBalance)
	...
}

//构造Account
val acct = Account(1000.0)
```

注意`Array(100)`和`new Array(100)`的区别:前者表示`Array.apply(100)`, 输出一个单元素的`Array[Int]`,后者表示调用`this(100)`,结果是`Array[Nothing]`,包含100个null元素

### 应用程序对象
每个scala程序都必须从一个对象的`main`方法开始,这个方法的类型为`Array[String]=>Unit`
```scala
object Hello {
	def main(args: Array[String]) {
		println("Hello, World!")
	}
}
```

或者可以扩展App,
```scala
object Hello extends App {
	println("Hello, World!")
}

//如果需要命令行参数,则可以从args属性获取
object Hello extends App {
	if (args.length > 0)
		println("Hello, " + args(0))
	else
		println("Hello, World!")
}
```

### 枚举
和Java不同, scala没有枚举类型, 但提供了`Enumeration`助手类
```scala
object TrafficLightColor extends Enumeration {
	val Red, Yellow, Green = Value
}

//也可以传入ID,名称等
object TrafficLightColor extends Enumeration {
	val Red = Value(0, "Stop")
	val Yellow = Value(10) // Name "Yellow"
	val Green = Value("Go") // ID 11
}
```

上述定义完成后, 可以使用`TrafficLightColor.Red`等来引用枚举值. 如果感觉冗长, 可以使用import语句
```scala
import TrafficLightColor._
```

枚举值的ID通过`id`方法返回, 名称通过`toString`方法返回. 要获取上述TrafficLightColor的所有枚举值, 可以通过`TrafficLightColor.values`获取
```scala
for (c <- TrafficLightColor.values) println(c.id + ": " + c)
```



