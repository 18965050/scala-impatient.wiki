## 特质
scala中的特质(traits)有些像java8中的默认接口.和Java一样, scala也只允许继承一个基类和若干个特质

### 当做接口使用的特质
scala中的特质可以当做接口使用
```scala
trait Logger {
	//不需要将方法声明为abstract,特质中未被实现的方法默认就是abstract
	def log(msg: String) // An abstract method
}

//注意: 使用extends,而不是implements
class ConsoleLogger extends Logger { 
	//不必须override
	def log(msg: String) { println(msg) } 
}

//如果继承不止一个特质, 使用with关键词
class ConsoleLogger extends Logger with Cloneable with Serializable
```

### 带有具体实现的特质
```scala
trait ConsoleLogger {
	def log(msg: String) { println(msg) }
}

class SavingsAccount extends Account with ConsoleLogger {
	def withdraw(amount: Double) {
		if (amount > balance) log("Insufficient funds")
		else balance -= amount
	}
	...
}
```

### 带有特质的对象
```scala
trait Logged {
	//空方法
	def log(msg: String) { }
}

class SavingsAccount extends Account with Logged {
	def withdraw(amount: Double) {
		//声明都不会打印
		if (amount > balance) log("Insufficient funds")
		else ...
	}
	...
}

trait ConsoleLogger extends Logged {
	//打印到标准输出
	override def log(msg: String) { println(msg) }
}

//带有特质的对象.此时调用log会打印的到标准输出
val acct = new SavingsAccount with ConsoleLogger
```

### 叠加在一起的特质
特质通过with关键词叠加在一起, 特质执行的时候是从后往前执行的.需要注意此时在特质中调用`super()`并不是指超类,而是指它前面的一个
```scala
trait TimestampLogger extends Logged {
	override def log(msg: String) {
		super.log(new java.util.Date() + " " + msg)
	}
}

trait ShortLogger extends Logged {
	val maxLength = 15 // See Section 10.8 on fields in traits
	override def log(msg: String) {
		super.log(
		if (msg.length <= maxLength) msg else msg.substring(0, maxLength - 3) + "...")
	}
}

//ShortLogger的super是TimestampLogger
val acct1 = new SavingsAccount with ConsoleLogger with TimestampLogger with ShortLogger
//TimestampLogger的super是ShortLogger
val acct2 = new SavingsAccount with ConsoleLogger with ShortLogger with TimestampLogger
```

如果你需要控制具体哪个特质方法被调用, 则可以在方括号中给出名称:`super[ConsoleLogger].log(...)`.注意, 这里给出的类型必须是直接超类型,不能使用继承层级中更远的特质或类.

### 在特质中重写抽象方法
看下面这个例子
```scala
trait Logger {
	// 这是个抽象方法
	def log(msg: String) 
}

trait TimestampLogger extends Logger {
	//重写抽象方法
	override def log(msg: String) { 
		//这里出现问题了, super.log定义了吗?
		super.log(new java.util.Date() + " " + msg) 
	}
}
```

依据上面所说的, super.log无法确定最终是哪个被调用(因为取决于特质被混入的顺序). 在这种情况下, scala认为TimestampLogger依旧是抽象的,它需要混入一个具体的log方法.因此必须给方法打上abstract关键词以及override关键词
```scala
abstract override def log(msg: String) {
	super.log(new java.util.Date() + " " + msg)
}
```

### 当做富接口使用的特质
特质中可以包含大量的工具方法, 而这些工具方法又可以依赖一些抽象方法
```scala
trait Logger {
	//抽象方法
	def log(msg: String)
	
	//实现方法, 依赖抽象方法
	def info(msg: String) { log("INFO: " + msg) }
	def warn(msg: String) { log("WARN: " + msg) }
	def severe(msg: String) { log("SEVERE: " + msg) }
}


class SavingsAccount extends Account with Logger {
	def withdraw(amount: Double) {
		if (amount > balance) severe("Insufficient funds")
		else ...
	}
	...
	//重写抽象方法
	override def log(msg:String) { println(msg); }
}
```

可以看到这种使用方式比Java要简洁, 在java中, 你需要定义一个接口以及实现此接口的Adapter类

### 特质中的具体字段
特质中的字段可以是抽象的, 也可以是具体的. 如果未被初始化, 则是抽象的.
```scala
trait ShortLogger extends Logged {
	val maxLength = 15 // A concrete field
	...
}
```

对于特质中的每个具体字段,其都被混入使用此特质的类中, 而不是被继承. 
```scala
trait ShortLogger extends Logged {
	val maxLength = 15 // A concrete field
	...
}

class Account {
	var balance = 0.0
}

class SavingsAccount extends Account with ConsoleLogger with ShortLogger {
	var interest = 0.0
	def withdraw(amount: Double) {
		if (amount > balance) log("Insufficient funds")
		else ...
	}
}
```

此时的字段分布为:
![fields-from-trait](attachment/img/10/fields-from-trait.png)

### 特质中的抽象字段
特质中未被初始化的字段在具体的子类中必须被重写
```scala
trait ShortLogger extends Logged {
	val maxLength: Int // An abstract field
		override def log(msg: String) {
		super.log(
		if (msg.length <= maxLength) msg else msg.substring(0, maxLength - 3) + "...")
		// The maxLength field is used in the implementation
	}
	...
}

class SavingsAccount extends Account with ConsoleLogger with ShortLogger {
	val maxLength = 20 // No override necessary
	...
}
```

这种提供特质参数值的方式在临时要构造某个对象时非常方便
```scala
class SavingsAccount extends Account with Logged { ... }

val acct = new SavingsAccount with ConsoleLogger with ShortLogger {
	val maxLength = 20
}
```

### 特质构造顺序
- 首先调用超类的构造器
- 特质构造器在超类构造器之后,类构造器之前执行
- 特质由左往右被构造(注意, 这和特质中调用super()的顺序不同, super()是调用前一个特质构造器)
- 每个特质中, 父特质首先被构造
- 如果多个特质有个共同的父特质, 且父特质已经被构造了, 则其不会再执行
- 所有特质构造完成, 子类再被构造

举例说明
```scala
class SavingsAccount extends Account with FileLogger with ShortLogger
```

构造顺序为:
1. Account (the superclass).
2. Logger (the parent of the first trait).
3. FileLogger (the first trait).
4. ShortLogger (the second trait). Note that its Logger parent has already been constructed.
5. SavingsAccount (the class).

### 初始化特质中的字段
特质不能有构造器参数,每个特质都有个无参数的构造器. 这可以说是特质和类之间唯一的区别(这点和伴生对象有点像). 除此之外, 特质具有类的所有特性, 比如具体和抽象的字段, 以及超类等等.

由此,如下语句是错误的
```scala
//错误, 特质不能有构造器参数
val acct = new SavingsAccount with FileLogger("myapp.log")
```

我们可以使用抽象字段来解决此问题
```scala
trait FileLogger extends Logger {
	val filename: String
	val out = new PrintStream(filename)
	def log(msg: String) { out.println(msg); out.flush() }
}

val acct = new SavingsAccount with FileLogger {
	val filename = "myapp.log" // Does not work
}
```

注意的是,这种方式是行不通的, 根据之前特质的构造顺序可知, FileLogger的构造是先于SavingsAccount的匿名子类的, 因此FileLogger构造时,fileName参数是传不到FileLogger的. 有两种方式可解决此问题
- 提前定义
	```scala
	val acct = new { // Early definition block after new
	val filename = "myapp.log"
	} with SavingsAccount with FileLogger
	```

- 使用懒值
	```scala
	trait FileLogger extends Logger {
		val filename: String
		lazy val out = new PrintStream(filename)
		def log(msg: String) { out.println(msg) } // No override needed
	}
	```

### 扩展类的特质
前面看到的特质都是扩展特质, 特质也可以扩展类, 这样生成的新类型就混入了特质的特性
```scala
trait LoggedException extends Exception with Logged {
	def log() { log(getMessage()) }
}

class UnhappyException extends LoggedException { // This class extends a trait
	override def getMessage() = "arggh!"
}
```

![trait-extends-class](attachment/img/10/trait-extends-class.png)

如果一个类已经扩展了一个超类, 那么只要这个超类是特质的超类的子类,这也是可以的
```scala
//IOException是LoggedException特质超类Exception的子类
class UnhappyException extends IOException with LoggedException
```

### 背后发生了什么
scala的特质将被翻译成JVM的接口或类

只有抽象方法的特质将被翻译成接口
```scala
trait Logger {
	def log(msg: String)
}

//翻译为接口
public interface Logger { // Generated Java interface
	void log(String msg);
}
```

如果特质有具体的方法, scala会帮我们创建出一个伴生类,该伴生类使用静态方法存放特质的方法
```scala
trait ConsoleLogger extends Logger {
	def log(msg: String) { println(msg) }
}

public interface ConsoleLogger extends Logger { // Generated Java interface
	void log(String msg);
}

public class ConsoleLogger$class { // Generated Java companion class
	public static void log(ConsoleLogger self, String msg) {
		println(msg);
	}
```

伴生类中不会有任何字段, 特质中的字段对应到接口中抽象的getter和setter方法.当某个类实现该特质时, 字段被自动加入
```scala
trait ShortLogger extends Logger {
	val maxLength = 15 // A concrete field
	...
}

//被翻译为
public interface ShortLogger extends Logger{
	public abstract int maxLength();
	public abstract void weird_prefix$maxLength_$eq(int);
	...
}

public class ShortLogger$class {
	public void $init$(ShortLogger self) {
		self.weird_prefix$maxLength_$eq(15)
	}
}
```