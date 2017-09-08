## 注解
scala中注解的语法和Java中的一样
```scala
@Test(timeout = 100) def testSomeFeature() { ... }

@Entity class Credentials {
	@Id @BeanProperty var username : String = _
	@BeanProperty var password : String = _
}
```

可以对scala类使用java的注解
需要注意的是:Java的注解并不影响编译器如何将源码翻译为字节码,其仅仅是往字节码中添加数据, 便于外部工具利用.而Scala注解则可能影响编译过程,比如之前看到的`@BeanProperty`注解将触发getter和setter方法的生成

### 用在哪里
和Java一样, scala注解可以用在类, 方法, 字段, 局部参数和参数上.
```scala
@Entity class Credentials
@Test def testSomeFeature() {}
@BeanProperty var username = _
def doSomething(@NotNull message: String) {}
```

和Java一样,也可以同时添加多个注解, 注解的次序没有影响.
给主构造器添加注解时,需要将注解放置在构造器之前,并加上一对圆括号(如果注解不带参数的话)
```scala
class Credentials @Inject() (var username: String, var password: String)
```

还可以为表达式添加权限.你需要在表达式后加冒号,然后是注解本身
```scala
(myMap.get(key): @unchecked) match { ... }
```

同时, 还可以为类型参数添加注解
```scala
class MyContainer[@specialized T]
```

针对实际类型的注解应放置在类型名称之后
```scala
String @cps[Unit] // The @cps has a type parameter
```

### 注解参数
相比于Java注解, scala注解参数可以是任何类型

### 注解实现
注解必须扩展Annotation特质.比如, unchecked注解定义为:
```scala
class unchecked extends annotation.Annotation
```

注解类可以选择扩展`StaticAnnotation`或`ClassfileAnnotation`.`StaticAnnotation`在编译单元中可见(其将放置Scala特有的元数据到类文件中),而`ClassfileAnnotation`的本意是在类文件中生成Java注解元数据

如果想要实现一个新的Java注解,则需要用Java来编写改注解.但可以在Scala中使用

### 针对Java特性的注解
对于一些不是很常用的java的特性, scala使用注解而不是修饰符关键词
- `@volatile`: 针对Java `volatile`关键词
- `@transient`: 针对Java `transient`关键词
- `@strictfp`: 针对Java `strictfp`关键词,用于IEEE的double值进行浮点运算
- `@native`: 针对Java `native`关键词

#### 标记接口
scala使用注解`@clonable`和`remote`,而不是`Clonable`和`java.rmi.Remote`标记接口来标记可被clone和远程对象
```scala
@cloneable class Employee
```

注意的是: `@serializable`注解已经过时, 请使用`scala.Serializable`特质取代.
对于可序列化类, 可以使用`@SerialVersionUID`来指定序列化版本
```scala
@SerialVersionUID(6157032470129070425L)
class Employee extends Person with Serializable
```

#### 受检异常
从java代码中调用scala方法, 其方法签名需要包含哪些可能抛出的受检异常,否则java代码将不能捕获此异常
```scala
class Book {
	@throws(classOf[IOException]) def read(filename: String) { ... }
...
```

其相当于java中的throws关键词. 

#### 变长参数
`@varargs`注解让你可以从java调用scala的带有变长参数的方法. 默认情况下,如下的方法
```scala
def process(args: String*)
```

会被scala编译器翻译为
```scala
def process(args: Seq[String])
```

这样的方法签名在Java中使用起来很费劲.如果加上`@varargs`
```scala
@varargs def process(args: String*)
```

则会被翻译为
```scala
void process(String... args) // Java bridge method
```

#### JavaBeans
前面说过,`@BeanProperty`会生成java分隔的getter/setter方法.`BooleanBeanProperty`生成带有is前缀的getter方法, 用于Boolean

### 用于优化的注解

#### 尾递归
考虑下面的递归计算
```scala
object Util {
	def sum(xs: Seq[Int]): BigInt =
	if (xs.isEmpty) 0 else xs.head + sum(xs.tail)
	...
}
```

这个方法无法被优化, 这是由于计算的最后一步为加法,而不是递归调用.因此在计算`sum(1 to 1000000)`时会抛出栈溢出的异常.
我们可以变通一下
```scala
def sum2(xs: Seq[Int], partial: BigInt): BigInt =
	if (xs.isEmpty) partial else sum2(xs.tail, xs.head + partial)
```

这样, 由于计算的最后一步变成了从方法顶部开始的递归调用,会让scala编译器进行"尾递归"优化.`sum2(1 to 1000000)`就不会抛出栈溢出异常而计算成功.

虽然scala编译器会尝试使用尾递归优化, 但有时候有些不太明显的原因会造成其无法这么做. 我们可以使用`@tailtree`注解,让编译器如果不能进行尾递归优化则抛出异常

#### 跳转表生成和内联
在C++或java中switch语句通常被编译为跳转表,这比一系列的`if/else`表达式要更加高效. scala也会尝试对匹配的语句生成跳转表,`@switch`注解可以让你检测scala的match语句是否真的被编译为跳转表.
```scala
(n: @switch) match {
case 0 => "Zero"
case 1 => "One"
case _ => "?"
}
```

另一个常见的优化是方法内联,即方法调用语句替换为被调用的方法体.可以使用`@inline`或`@noinline`来告诉scala编译器要不要内联

#### 可省略方法
`@elidable`注解可给那些在生产代码中移除的方法打上标记.比如
```scala
@elidable(500) def dump(props: Map[String, String]) { ... }

//如果进行如下编译,则上述代码不会被生成
scalac -Xelide-below 800 myprog.scala
```

`@elidable`对象定义了如下数值常亮:
- MAXIMUM or OFF = Int.MaxValue
- ASSERTION = 2000
- SEVERE = 1000
- WARNING = 900
- INFO = 800
- CONFIG = 700
- FINE = 500
- FINER = 400
- FINEST = 300
- MINIMUM or ALL = Int.MinValue

可在注解中或命令中使用
```scala
import scala.annotation.elidable._
@elidable(FINE) def dump(props: Map[String, String]) { ... }

scalac -Xelide-below INFO myprog.scala
```

上述命令中如果不指定`-Xelide-below`,则注解值低于1000的方法会被省略,剩下SEVERE方法和断言,但会去掉所有警告

注意: ALL和OFF级别会让人感到困惑.注解`@elide(ALL)`表示方法总被省略,而`@elide(OFF)`表示方法永不被省略.但`-Xelide-below OFF`的意思却为省略所有方法,而`-Xelide-below ALL`表示什么都不要省略.这就是后来又增加了MAXIMUM和MINIMUM的原因.

#### 基本类型的特殊化
打包和解包基本类型的值是不高效的,但这在泛型代码中却很常见.比如如下的例子
```scala
def allDifferent[T](x: T, y: T, z: T) = x != y && x != z && y != z
```

如果你调用`allDifferent(3,4,5)`,则在方法被调用前,每个整数都会被转换为Integer.
当然, 我们可以给出一个重载版本
```scala
def allDifferent(x: Int, y: Int, z: Int) = ...
```

这样, 可防止基本类型被打包.通过使用`@specialized`注解, 可以让scala编译器自动生成这些方法,而不需要手动去写.
```scala
def allDifferent[@specialized T](x: T, y: T, z: T) = ...
```

也可以将特殊化限定在所有可选类型的子集中:
```scala
def allDifferent[@specialized(Long, Double) T](x: T, y: T, z: T) = ...
```

在注解构造器中, 你可以指定如下类型的任意子集:
```scala
Unit, Boolean, Byte, Short, Char, Int, Long, Float, Double
```

### 用于错误和告警的注解
scala的`@deprecated`注解不同于Java中的`@deprecated`注解, 其拥有两个选填参数:message和since.此外, 还有如下注解:
- `@deprecatedName`: 可被用于参数上,并给出一个改参数之前使用过的名称
	```scala
	//注意注解构造器参数是一个单引号开头的名称,其比字符串效率更高
	def draw(@deprecatedName('sz) size: Int, style: Int = NORMAL)
	```
- `@implicitNotFound`:用于在某个隐式参数不存在的时候生成有意义的错误提示
- `@unchecked`
- `@uncheckedVariance`: 取消与类型相关的错误提示

