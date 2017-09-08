## 映射和元组

### 映射(python中的dictionary)
```scala
//不可变映射,不能修改其值
val scores = Map("Alice" -> 10, "Bob" -> 3, "Cindy" -> 8)	

//可变映射
val scores = scala.collection.mutable.Map("Alice" -> 10, "Bob" -> 3, "Cindy" -> 8)

//空值映射
val scores = new scala.collection.mutable.HashMap[String, Int]
```

映射中的key,value通过`->`组成一个元组,你也可以如下定义映射
```scala
val scores = Map(("Alice", 10), ("Bob", 3), ("Cindy", 8))
```

#### 获取
```scala
val bobsScore = scores("Bob") 

val bobsScore = if (scores.contains("Bob")) scores("Bob") else 0

//也可以写成
val bobsScore = scores.getOrElse("Bob", 0)
```

#### 更新
```scala
scores("Bob") = 10

//添加一个新值
scores("Fred") = 7

//添加多个值
scores += ("Bob" -> 10, "Fred" -> 7)

//删除一个值
scores -= "Alice"
```

#### 迭代
```scala
for ((k,v)<- map) 处理k,v

//反转k,v关系
for((k,v)<- map) yield(v,k)
```

scala中默认的map使用hash来散列key, 也可以选择TreeMap或LinkedHashMap
```scala
val months = scala.collection.mutable.LinkedHashMap("January" -> 1, "February" -> 2, "March" -> 3, "April" -> 4,
"May" -> 5, ...)
```

#### 和Java之间的转换
如果想要将java中的Map转换为scala中的Map,可以这样
```scala
import scala.collection.JavaConversions.mapAsScalaMap

val scores: scala.collection.mutable.Map[String, Int] = new java.util.TreeMap[String, Int]
```

Java中的Properties要转成scala map,可以
```scala
import scala.collection.JavaConversions.propertiesAsScalaMap

val props: scala.collection.Map[String, String] =System.getProperties()
```

相反, 如果要将scala中的map转换到Java中的Map, 一个例子可以这样
```scala
import scala.collection.JavaConversions.mapAsJavaMap
import java.awt.font.TextAttribute._ // Import keys for map below
val attrs = Map(FAMILY -> "Serif", SIZE -> 12) // A Scala map
val font = new java.awt.Font(attrs) // Expects a Java map
```

### 元组(python中的tuple)
元组是不同类型的值的集合
```scala
(1, 3.14, "Fred")	

//元组类型定义
Tuple3[Int, Double, java.lang.String]

//也可以写成
(Int, Double, java.lang.String)
```

元组中元素可通过`_`下标的形式访问(注意: 元组下标从1开始)
```scala
val t = (1, 3.14, "Fred")
val second = t._2 // Sets second to 3.14

//也可以写成(注意中间有个空格)
val second = t _2
```

使用元组可以一条语句给多个变量赋值, 不需要的变量可使用`_`(和python相同)
```scala
val (first, second, third) = t // Sets first to 1, second to 3.14, third to "Fred"
val (first, second, _) = t
```

##### zip方法(python中也有)
```scala
val symbols = Array("<", "-", ">")
val counts = Array(2, 10, 2)
val pairs = symbols.zip(counts)	//Array(("<", 2), ("-", 10), (">", 2))
for ((s, n) <- pairs) Console.print(s * n) // Prints <<---------->>
```