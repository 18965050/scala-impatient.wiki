## 类

### 简单类和无参方法
```scala
class Counter {
	private var value = 0 // 字段必须初始化
	def increment() { value += 1 } // 方法默认为public
	def current() = value
}

val myCounter = new Counter // Or new Counter()
myCounter.increment()
println(myCounter.current)
```

scala中, 对无参方法的调用可以加`()`, 也可以不加. 一种推荐方法为: 如果此无参方法是改值操作, 则加`()`,否则不加
```scala
myCounter.increment() // Use () with mutator
println(myCounter.current) // Don't use () with accessor
```

同时,我们也可以修改方法定义, 强制对无参方法调用是不需要加`()`
```scala
class Counter {
	...
	def current = value // No () in definition
}

//只能使用counter.current来调用
```


### getter额setter属性(python中为@property和@field.setter)
scala对于类中的每个字段,默认都会生成getter(`field()`)和setter(`field_=()`)方法. 默认情况下, 生成的getter和setter方法可见性为public. 但如果声明字段为private时, 生成的getter和setter方法可见性为private. 比如如下的类
```scala
class Person {
	var age = 0
}

println(fred.age) // Calls the method fred.age()
fred.age = 21 // Calls fred.age_=(21)
```

我们可以修改getter和setter实现
```scala
class Person {
	private var privateAge = 0 // Make private and rename
	def age = privateAge
	def age_=(newValue: Int) {
		if (newValue > privateAge) privateAge = newValue; // Can't get younger
	}
}

val fred = new Person
fred.age = 30
fred.age = 21
println(fred.age) // 30
```

对于getter和setter,我们需要注意:
- 如果字段是private的, 则默认生成的getter和setter方法也是private的. 但我们可以修改其可见域
- 如果字段是val, 则只有getter方法生成
- 如果你不需要任何getter和setter方法, 可以将字段声明为`private[this]`

### 只带getter属性
scala中, 如果类字段定义为`val`, 则只会有getter属性, 但不会有setter属性. 但有时候,我们希望可以通过其他的方式来修改字段的值, 这时候, 我们就不能对字段定义为`val`(`val`编译为class后, 相当于常量). 可以通过如下的方式
```scala
class Counter {
	private var value = 0	//不能定义为val
	def increment() { value += 1 }
	def current = value // 注意: 没有()
}

val n = myCounter.current // Calling myCounter.current() is a syntax error
```

### 对象私有字段
scala中, 方法可以访问对象的私有字段, 甚至是不同的本类对象
```scala
class Counter {
	private var value = 0
	def increment() { value += 1 }
	def isLess(other : Counter) = value < other.value	// Can access private field of other object
}
```

上述例子中, 之所以能访问other.value, 是由于other也是Counter对象
如果不允许访问其他对象私有字段,可将此字段定义为对象私有字段, 定义如下:
```scala
private[this] var value = 0 // Accessing someObject .value is not allowed
```

对于私有的字段, scala生成私有的getter和setter方法; 对于对象私有字段,scala根本不会生成getter和setter方法

### Bean属性
上述scala对于字段生成getter和setter方法名并不符合Java的`getXXX`和`setXXX`命名规范. 我们可以使用`@BeanProperty`来实现
```scala
import scala.reflect.BeanProperty
class Person {
	@BeanProperty var name: String = _
}
``` 

这会生成如下四个方法
1. name: String
2. name_=(newValue: String): Unit
3. getName(): String
4. setName(newValue: String): Unit

### 辅助构造器
和Java不同(Java构造器名称为类名), scala辅助构造器名称为this. 
和Java相同, scala构造器也有一个主构造器和若干个辅助构造器. 如果没定义主构造器, 则默认生成一个无参的主构造器

```scala
class Person {
	private var name = ""
	private var age = 0
	def this(name: String) { // An auxiliary constructor
		this() // Calls primary constructor
		this.name = name
	}

	def this(name: String, age: Int) { // Another auxiliary constructor
		this(name) // Calls previous auxiliary constructor
		this.age = age
	}
}

val p1 = new Person // Primary constructor
val p2 = new Person("Fred") // First auxiliary constructor
val p3 = new Person("Fred", 42) // Second auxiliary constructor
```

scala辅助构造器要求:
1. 构造器名称为this
2. 辅助构造器开头必须调用主构造器或其他辅助构造器


### 主构造器
scala中的主构造器可以认为是类定义的一部分
```scala
class Person(val name: String, val age: Int) {
	// Parameters of primary constructor in (...)
	...
}
```

主构造器中的参数会被编译为字段, 其值被初始化为传入的参数.主构造器中定义的语句将在创建对象的时候被执行. 

如果主构造器没有参数, 则为无参主构造器, 也不影响对象创建时执行构造体.
主构造器也支持默认参数
```scala
class Person(val name: String = "", val age: Int = 0)
```

构造器参数也可以是普通的方法参数(即不带`val/var`), 对于这些参数如何处理取决它们在类中如何使用
- 如果不带`val/var`的普通参数被至少一个方法调用,则其被提升为类字段
	```scala
	//name和age被提升为private[this]字段
	class Person(name: String, age: Int) {
		def description = name + " is " + age + " years old"
	}
	```

- 否则, 该参数不被提升为字段

![primary-constructor-param-generate](attachment/img/5/primary-constructor-param-generate.png)

### 嵌套类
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
```

和Java不同,`chatter.Member`和`myFace.Member`是两个不同的类
```scala
val fred = chatter.join("Fred")
val wilma = chatter.join("Wilma")
fred.contacts += wilma // OK
val barney = myFace.join("Barney") // Has type myFace.Member
fred.contacts += barney	// 不被允许.fred.Member和myFace.Member不是相同类型
```

