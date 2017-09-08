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

