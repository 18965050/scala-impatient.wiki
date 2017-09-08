## 集合

### 主要集合特质
![key-traits-in-collection-hierarchy](attachment/img/13/key-traits-in-collection-hierarchy.png)

Iterable用于集合遍历, Seq是有先后次序的值的序列,Set则没有,Map是对偶(key,value)的序列.IndexedSeq是数组的超类型,但不是列表的超类型

每个scala集合特质或类都有一个带有apply方法的伴生对象,用于构建该集合中的实例.
```scala
Iterable(0xFF, 0xFF00, 0xFF0000)
Set(Color.RED, Color.GREEN, Color.BLUE)
Map(Color.RED -> 0xFF0000, Color.GREEN -> 0xFF00, Color.BLUE -> 0xFF)
SortedSet("Hello", "World")
```

这种设计被称为"统一创建原则"

### 可变和不可变集合
scala同时支持可变集合和不可变集合.不可变集合从不修改, 因此可以安全的共享其引用.比如`scala.collection.mutable.Map`和`scala.collection.immutable.Map`,他们有个共同的超类`scala.collection.Map`

scala优先采用不可变集合,即`scala.collection`包中的伴生对象产生不可变集合.举例来说.`scala.collection.Map("Hello"->42)`是个不可变的映射.
另外, 隐式引入的`scala`和`Predef`包中的List,Set和Map都是指向不可变集合,也就是说:`Predef.Map`和`scala.collection.immutable.Map`是一回事.

### 序列
主要的不可变序列有:
![immutable-seq](attachment/img/13/immutable-seq.png)

Vector是ArrayBuffer的不可变版本: 一个带下标的序列, 支持快速的随机访问. 其内部是以树形结构的形式实现的,每个节点可以有不超过32个子节点. 因此对于有100万个元素的Vector而言, 只需要4层节点(10000000约等于`32*32*32*32`).也就是说, 访问这样的列表中某个元素只需要4跳即可,而同样的操作在链表中平均需要500000跳

Range表示整数序列.比如1,2,3,4,5或10,20,30. 当然, Range对象并不存储所有值而只是起始值,结束值和增值.

主要的可变序列有:
![mutable-seq](attachment/img/13/mutable-seq.png)

### 列表
scala中, 列表要么是Nil(空列表),要么是一个head元素加上一个tail,而tail又是一个列表.
```scala
//head是4,tail为List(2)
val digits = List(4, 2)

//::操作符从给定的head和tail创建新列表
9 :: List(4, 2)

//::操作符是右结合的,上面的语句相当于
9 :: (4 :: (2 :: Nil))
```

由于列表的tail又是一个列表,因此用递归来操作也显得很自然
```scala
def sum(lst: List[Int]): Int =
if (lst == Nil) 0 else lst.head + sum(lst.tail)

//也可以使用模式匹配
def sum(lst: List[Int]): Int = lst match {
	case Nil => 0
	case h :: t => h + sum(t) // h is lst.head, t is lst.tail
}
```

### 可变列表
可变列表LinkedList和不可变的List相似, 只不过可通过对elem引用赋值来修改其头部, 对next引用赋值来修改其尾部
```scala
val lst = scala.collection.mutable.LinkedList(1, -2, 7, -9)
var cur = lst
while (cur != Nil) {
	if (cur.elem < 0) cur.elem = 0
	cur = cur.next
}
```

除了LinkedList外, scala还提供了DoubleLinkedList,其多带一个prev引用

### Set
Set是不重复元素的集合. 和列表不同, Set不保留元素插入的顺序(这是由于其内部是Hash实现的). 但链式Hash集(LinkedHashSet)会记住元素被插入的顺序. 这点和Java一致

### 用于添加或删除元素的操作符
![operators-for-add-and-delete](attachment/img/13/operators-for-add-and-delete.png)

一般而言, `+`用于将元素添加到无先后次序的集合;而`+:`和`:+`则是将元素添加到有先后次序的集合开头或结尾
```scala
Vector(1, 2, 3) :+ 5 // Yields Vector(1, 2, 3, 5)
1 +: Vector(1, 2, 3) // Yields Vector(1, 1, 2, 3). 注意+:是右结合
```

对于不可变集合, 可以在var中使用`+=`或`:+=`,其会生成一个新的集合(原有集合不变)并赋值为var变量
```scala
var numbers = Set(1, 2, 3)
numbers += 5 // Sets numbers to the immutable set numbers + 5
var numberVector = Vector(1, 2, 3)
numberVector :+= 5 // += does not work since vectors don't have a + operator
```

要移除元素,使用`-`
```scala
Set(1, 2, 3) - 2 // Yields Set(1, 3)
```

使用`++`来添加多个元素
```scala
coll ++ coll2
```

一些汇总如下:
- 向后(`:+`)或向前(`+:`)追加元素到序列
- 添加(`+`)元素到无序的集合
- 用`-`删除元素
- 用`++`和`--`批量添加和删除元素
- 对于列表, 优先使用`::`和`:::`
- 改值操作有`+=,++=,--=`
- 对于集合, 优先使用`++,&,--`
- 尽量不用`++:,+=:和++=:`

### 常用方法
![iterable-main-methods-1](attachment/img/13/iterable-main-methods-1.png)
![iterable-main-methods-2](attachment/img/13/iterable-main-methods-2.png)

Seq在Iterable基础上,又新增了一些方法
![seq-main-methods-1](attachment/img/13/seq-main-methods-1.png)
![seq-main-methods-2](attachment/img/13/seq-main-methods-2.png)

### 将函数映射到集合
```scala
val names = List("Peter", "Paul", "Mary")
names.map(_.toUpperCase) // List("PETER", "PAUL", "MARY")

//flatMap用于拍平集合

//collect函数

//foreach函数

//((1 - 7) - 2) - 9 = 1 - 7 - 2 - 9 = -17
List(1, 7, 2, 9).reduceLeft(_ - _)

//1 - (7 - (2 - 9)) = 1 - 7 + 2 - 9 = -13
List(1, 7, 2, 9).reduceRight(_ - _)

//0 - 1 - 7 - 2 - 9 = -19
List(1, 7, 2, 9).foldLeft(0)(_ - _)

//上面foldLeft也可以写成
(0 /: List(1, 7, 2, 9))(_ - _)
```

### zip操作
有时候,想将两个集合中的对应元素结合起来
```scala
val prices = List(5.0, 20.0, 9.95)
val quantities = List(10, 2, 1)

prices zip quantities	//得到一个List[(Double,Int)],结果为List((5.0, 10), (20.0, 2), (9.95, 1))

(prices zip quantities) map { p => p._1 * p._2 } //List(50.0, 40.0, 9.95)

//求总价
((prices zip quantities) map { p => p._1 * p._2 }) sum
```

zip返回的结果长度和最短的集合长度相同, 可使用zipAll指定较短列表的缺省值
```scala
List(5.0, 20.0, 9.95).zipAll(List(10, 2), /*thisItem*/0.0, /*thatItem*/1)	//List((5.0, 10), (20.0, 2), (9.95, 1))
```

zipWithIndex返回对偶的列表, 对偶中第二个元素为每个元素的下标
```scala
"Scala".zipWithIndex	//Vector(('S', 0), ('c', 1), ('a', 2), ('l', 3), ('a', 4))
```

### 迭代器
iterator方法可以从集合中返回一个迭代器
```scala
while (iter.hasNext)
	do something w ith iter.next()

for (elem <- iter)
	do something w ith elem
```

迭代器对于访问很大集合中的元素开销很低

### 流(类似Java8中集合流)
上述的迭代器每次调用next方法的时候都会改变迭代器的指向, 而流(stream)则提供了一个不可变的替代.流是一个尾部被懒计算的不可变列表,只有当你需要的时候才会被计算.
```scala
//#::操作符构建出一个流
def numsFrom(n: BigInt): Stream[BigInt] = n #:: numsFrom(n + 1)

//得到的结果是Stream(10, ?)
val tenOrMore = numsFrom(10)

//得到Stream(13, ?)
tenOrMore.tail.tail.tail
```

流的方法是懒执行的.例如:
```scala
val squares = numsFrom(1).map(x => x * x)	//产出Stream(1, ?)
```

你需要调用sequares.tail来强制对下一个元素求值.
如果想得到多个答案, 可以调用take,然后用force
```scala
squares.take(5).force	//Stream(1, 4, 9, 16, 25)
```

千万不要这样
```scala
squares.force	//这将尝试对一个无穷流的所有成员进行求值, 引发OutOfMemoryError
```

### 懒视图
```scala
val powers = (0 until 1000).view.map(pow(10, _))
```

返回一个未被求值的集合.当执行`powers(100)`时才被计算.
和流一样,用force方法可以对懒视图强制求值,得到与原集合相同类型的新集合

### 与Java集合相互交互
`scala.collection.JavaConversion`包提供了很多scala和Java集合相互转换的方法
```scala
import scala.collection.JavaConversions._

//java properties转换为scala map
val props: scala.collection.mutable.Map[String, String] = System.getProperties()

//明确引入某个隐式转换
import scala.collection.JavaConversions.propertiesAsScalaMap
```

![scala-java-collection-conversion](attachment/img/13/scala-java-collection-conversion.png)

### 线程安全的集合
当从多线程访问一个可变集合是, 需要确保自己不会在其他线程访问时对其做修改.scala提供了6个特质, 可将集合操作变成同步的(类似java.util.Collections中的同步方法)

- SynchronizedBuffer
- SynchronizedMap
- SynchronizedPriorityQueue
- SynchronizedQueue
- SynchronizedSet
- SynchronizedStack

### 并行集合
scala集合中提供有par方法可用于并行的执行任务, 提升CPU多核的使用率.
```scala
coll.par.sum
```

注意不要让并行计算修改共享的变量.另外,不是所有的集合方法都可以被并行化
