## 继承

### 扩展类
和Java一致, scala中的继承也使用`extends`关键词, 如果一个类或方法有`final`关键词, 表明该类或方法不能被继承或覆写.
和Java不同, scala中字段声明`final`,不表示该字段为常量(scala中常量使用`val`关键词),而是表明该字段不能被覆写

### 重写方法
scala中, 覆写一个非抽象方法必须使用`@override`关键词.
```scala
class Person {
	...
	override def toString = getClass.getName + "[name=" + name + "]"
}
```

override可以在多个常见情况下给出错误提示
- 拼错了要覆写的方法名
- 不小心在新方法中使用了错误的参数类型
- 超类中新增了新的方法, 而此方法和子类方法抵触等等

scala中, 对超类方法的调用和Java相同, 也使用`super`关键词

### 类型检查和转换
scala中, 要测试某个对象是否为某类或其子类的实例, 使用`isInstanceOf`;要测试某个对象就为某类的实例, 使用`classOf`;要将某个对象转换为某类的实例, 使用`asInstanceOf`
```scala
//如果p是Employee实例, 转换为Employee对象
//如果p为null, isInstanceOf返回false.且 p.asInstanceOf[Employee]返回null
//如果p不是Employee实例, 抛出异常
if (p.isInstanceOf[Employee]) {
	val s = p.asInstanceOf[Employee] // s has type Employee
	...
}

//仅判断p为Employee实例
if (p.getClass == classOf[Employee])
```

`classOf`方法定义在`scala.PreDef`包中, 会被自动引入.

![type-check-casting](attachment/img/8/type-check-casting.png)

不过, 使用模式匹配也是种不错的选择
```scala
p match {
	case s: Employee => ... // Process s as an Employee
	case _ => ... // p wasn't an Employee
}
```

### 受保护的方法和字段
和Java一致, 将字段或方法声明为protected,这样只能被子类访问. 
但protected成员对于类所属的包而言, 是不可见的

### 超类的构造
让我们回顾下, scala中类有一个主和若干个辅助构造器, 辅助构造器只能调用主或其他辅助构造器.
这样, 子类辅助构造器永远不能调用超类的构造器(包括主和辅助构造器)

scala中, 只有主构造器可以调用超类构造器
```scala
//调用超类Person(name,age)主构造器
class Employee(name: String, age: Int, val salary : Double) extends
Person(name, age)
```

如果扩展的是个Java类, 则必须调用Java超类的一个构造方法
```scala
class Square(x: Int, y: Int, width: Int) extends
java.awt.Rectangle(x, y, width, width)
```

### 重写字段
如前所述, scala的字段包含一个私有字段和getter/setter方法. 在子类中, 可以使用另一个同名的val重写一个val或不带参数的def方法. 
```scala
class Person(val name: String) {
	override def toString = getClass.getName + "[name=" + name + "]"
}

class SecretAgent(codename: String) extends Person(codename) {
	override val name = "secret" // Don't want to reveal name . . .
	override val toString = "secret" // . . . or class name
}
```

更常见的做法是用val重写抽象的def方法
```scala
abstract class Person { 
	def id: Int // Each person has an ID that is computed in some way
	...
}

class Student(override val id: Int) extends Person
	// A student ID is simply provided in the constructor
```

用val来重写def时, 需要注意:
- def只能重写另一个def
- val只能重写另一个val或不带参数的def
- var只能重写另一个抽象的var

![override-val-def-var](attachment/img/8/override-val-def-var.png)

### 匿名子类
和Java一样, scala可以通过带有定义或重写的代码块来创建一个抽象类的匿名子类
```scala
val alien = new Person("Fred") {
	def greeting = "Greetings, Earthling! My name is Fred."
}
```

从技术上说, 这会创建出一个结构类型对象, 该类型标记为`Persion(def greeting:String)`,我们可以使用此类型作为参数类型定义
```scala
def meet(p: Person{def greeting: String}) {
	println(p.name + " says: " + p.greeting)
}
```

### 抽象类
和Java一致, scala也使用`abstract`关键词来表明抽象类, 抽象类中包含一个或多个抽象方法, 且不能被实例化
和Java不一致, 抽象方法不需要添加`abstract`关键词

子类中实现抽象方法, 不必须使用`override`关键词

```scala
abstract class Person(val name: String) {
	def id: Int // No method body—this is an abstract method
}

class Employee(name: String) extends Person(name) {
	def id = name.hashCode // override keyword not required
}
```

### 抽象方法
scala除了有抽象方法, 还有抽象字段, 即未被初始化的字段. 子类需要提供具体的字段, 且`override`不必须
```scala
abstract class Person {
	// No initializer—this is an abstract field with an abstract getter method
	val id: Int

	// Another abstract field, with abstract getter and setter methods
	var name: String
}

class Employee(val id: Int) extends Person { // Subclass has concrete id property
	var name = "" // and concrete name property
}
```

### 构造顺序和提前定义
先看个例子
```scala
class Creature {
	val range: Int = 10

	//env的长度是多少? 
	val env: Array[Int] = new Array[Int](range)
}

class Ant extends Creature {
	override val range = 2
}
```

上例中Creature.env长度最终是多少. 10? 2?  实际上其最终的长度为0.这是由于:
1. Ant构造器在构造前,先调用Creature的构造器
2. Creature构造器将range设置为10
3. Creature构造器初始化env数组,但需要注意的是这里数组的长度为调用了range的取值器(getter)方法
4. 由于子类Ant重写了(override)range字段,但此时子类中的range还未被初始化,因此返回了0,这样env数组长度就为0
5. 子类ant初始化,range设置为2,但父类env的长度却是0. 

出现这个问题的关键原因在于构造器内不应该依赖会被覆写的val的值

可以有以下几种方案解决:
- 声明range为final字段,防止被覆写
- 超类中将val声明为lazy, 这样很安全但不高效
- 使用提前语法定义.
	```scala
	class Bug extends {
	override val range = 2
	} with Creature
	```

### scala继承层级
![scala-class-hierarchy](attachment/img/8/scala-class-hierarchy.png)

- 和Java中基本类型相应的类以及Unit类型, 扩展自AnyVal
- 所有其他类扩展自AnyRef,AnyRef可看做Java中的Object
- AnyVal和AnyRef扩展自Any, 这是所有类的根类
- Any定义了`isInstanceOf`和`asInstanceOf`方法
- AnyVal没有任何追加方法, 它是所有值类型的标记
- AnyRef追加了来自Java Object的wait/notify/notifyAll方法. 同时, 提供了一个带参数的方法`synchronized`,等同于Java中的synchronized块
- 所有scala类都实现了ScalaObject接口, 这是个标记接口
- Null类型的唯一实例为null值, 可以将null值赋给任何引用,但不能赋值给值类型的对象. 比如, 不能将null赋值给Int类型
- Nothing类型没有实例,它对于泛型类型时常有用.比如, 空列表Nil的类型为List[Nothing], 它是List[T]的值类型, T可以是任何类型

注意: Nothing和Java中的void不是一个类型. Java中的void在scala中表示为Unit类型, 该类型有一个值, 即`()`

### 对象相等性
scala中,AnyRef的eq方法用于检查两个引用是否为同一个对象.AnyRef的equals方法调用eq.当你试下类的时候, 应该考虑重写equals方法

当定义equals方法时, 记得同时也定义hashCode