## 数组

### 定长数组
scala中,定长数组使用Array,数组元素访问使用`()`,而不是`[]`
```scala
val nums = new Array[Int](10)	// 10个Int型,初始值为0
val a = new Array[String](10)	// 10个String型,初始值为null
val s = Array("Hello", "World")	// 长度为2的String类型, 推导出, 不需要new
s(0) = "Goodbye"	// Array("Goodbye", "World"), 注意使用的是()而不是[]
```

### 变长数组
scala中, 变长数组使用ArrayBuffer(类似java中的集合类ArrayList)
```scala
import scala.collection.mutable.ArrayBuffer
val b = ArrayBuffer[Int]()
// Or new ArrayBuffer[Int], new调用()操作符
// An empty array buffer, ready to hold integers
b += 1
// ArrayBuffer(1)
// Add an element at the end with +=
b += (1, 2, 3, 5)
// ArrayBuffer(1, 1, 2, 3, 5)
// Add multiple elements at the end by enclosing them in parentheses
b ++= Array(8, 13, 21)
// ArrayBuffer(1, 1, 2, 3, 5, 8, 13, 21)
// You can append any collection with the ++= operator, ++=运算符用于Array操作
b.trimEnd(5)
// ArrayBuffer(1, 1, 2)
// Removes the last five elements
```

在ArrayBuffer尾端进行添加删除操作是非常高效的. ArrayBuffer也支持任何位置的插入删除操作
```scala
b.insert(2, 6)
// ArrayBuffer(1, 1, 6, 2)
// Insert before index 2
b.insert(2, 7, 8, 9)
// ArrayBuffer(1, 1, 7, 8, 9, 6, 2)
// You can insert as many elements as you like
b.remove(2)
// ArrayBuffer(1, 1, 8, 9, 6, 2)
b.remove(2, 3)
// ArrayBuffer(1, 1, 2)
// The second parameter tells how many elements to remove
```

要将ArrayBuffer转换为Array, 只需调用其`toArray`方法即可

### 遍历数组
一般来说, 我们使用for语句来遍历
```scala
for (i <- 0 until a.length)
	println(i + ": " + a(i))
```

until是RichInt的一个方法, 返回[下限,上限)的数据
```scala
0 until (a.length, 2)	// Range(0, 2, 4, ...)
(0 until a.length).reverse	// Range(..., 2, 1, 0)
```

### 数组转换
我们可以使用推导式(`for(...)yield`)来进行数组转换,类似python中的comprehension或generator. 转换后的数组并不影响原有数组
```scala
val a = Array(2, 3, 5, 7, 11)
val result = for (elem <- a) yield 2 * elem	// result is Array(4, 6, 10, 14, 22)

for (elem <- a if elem % 2 == 0) yield 2 * elem
```

或者, 可以使用filter()结合map()来实现
```scala
a.filter(_ % 2 == 0).map(2 * _)
```

### 常用方法
```scala
Array(1, 7, 2, 9).sum	// 19.Works for ArrayBuffer too
ArrayBuffer("Mary", "had", "a", "little", "lamb").max	// "little"
val b = ArrayBuffer(1, 7, 2, 9)
val bSorted = b.sorted(_ < _)	// b is unchanged; bSorted is ArrayBuffer(1, 2, 7, 9)
```
需要注意, 上述方法要求数组元素支持+,比较(`<,>`)等运算符

Array的很多操作都转换为对ArrayOps的操作

### 多维数组
scala中,使用ofDim来创建多维数组
```scala
val matrix = Array.ofDim[Double](3, 4) // Three rows, four columns
matrix(row)(column) = 42
```

甚至, 可以创建不规则的数组, 每行长度不同
```scala
val triangle = new Array[Array[Int]](10)
for (i <- 0 until triangle.length)
	triangle(i) = new Array[Int](i + 1)
```

### 与Java操作
scala的`scala.collection.JavaConversions`包中含有很多scala->Java或Java->Scala的隐式转换类

