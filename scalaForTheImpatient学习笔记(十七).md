## 类型参数

### 泛型类
和Java或C++一样, 类和特质可以带类型参数.在scala中,用方括号来定义类型参数
```scala
class Pair[T, S](val first: T, val second: S)
```

如果把类型参数替换为实际的类型,就得到一个普通的类,比如`Pair[Int, String]`
scala也会从实际参数推导出类型参数, 比如`val p = new Pair(42, "String") // It's a Pair[Int, String]`

### 泛型函数
函数和方法也可以带类型参数,比如:
```scala
def getMiddle[T](a: Array[T]) = a(a.length / 2)
```

和泛型类一样, 需要将类型参数放在方法名后面.scala会从实际参数推导出类型参数
```scala
getMiddle(Array("Mary", "had", "a", "little", "lamb")) // Calls getMiddle[String]
```

如有必要, 也可以指定类型
```scala
val f = getMiddle[String] _ // The function, saved in f
```

### 类型变量界定
有时候, 你需要对类型变量进行界定. 比如
```scala
class Pair[T](val first: T, val second: T)
```

现在你想要添加一个方法, 返回较小的那个数
```scala
class Pair[T](val first: T, val second: T) {
	def smaller = if (first.compareTo(second) < 0) first else second // Error
}
```

但这回编译报错, 因为不能确定类型T拥有`compareTo`方法. 我们需要添加一个界定上界`T <: Comparable[T]`(相当于java中的 `T extends Comparable`)
```scala
class Pair[T <: Comparable[T]](val first: T, val second: T) {
	def smaller = if (first.compareTo(second) < 0) first else second
}
```

我们还可以为一个类型指定界定下限
```scala
# R是T的超类型
def replaceFirst[R >: T](newFirst: R) = new Pair[R](newFirst, second)

# 如果不指定界定限制,将返回Pair[Any]
def replaceFirst[R](newFirst: R) = new Pair(newFirst, second)
```

### 视图界定
对于上面一个带界定上限的例子
```scala
class Pair[T <: Comparable[T]]
```

如果执行`new Pair(4,2)`,则编译不通过. 这是由于4或2对应的类型为`Int`,并没有实现`Comparable`特质. 不过, scala中的`RichInt`实现了`Comparable[Int]`特质, 同时还有个从`Int`到`RichInt`的隐式转换. 因此, 我们可以使用视图界定
```scala
class Pair[T <% Comparable[T]]
```

`<%`意味着`T`可被隐式的转换为`Comparable[T]`

### 上下文界定
视图界定`T<% V`要求存在一个T到V的隐式转换.而上下文界定`T:V`则要求V为另一个泛型类, 并存在一个`V[T]`的隐式值. 比如
```scala
class Pair[T : Ordering]
```

要求必须存在一个类型为`Ordering[T]`的隐式值可被用在类的方法中
```scala
class Pair[T : Ordering](val first: T, val second: T) {
	def smaller(implicit ord: Ordering[T]) =
		if (ord.compare(first, second) < 0) first else second
}
```

上下文界定比视图界定更常用

### Manifest上下文界定
要实例化一个泛型`Array[T]`,我们需要一个`Manifest[T]`对象,让基本类型的数组可以正常工作

### 多重界定
类型变量可以同时拥有上界和下界.比如:
```scala
T <: Lower >: Upper
```

但不能同时拥有多个上界或下界.不过, 你可以要求类型实现多个特质,
```scala
T <: Comparable[T] with Serializable with Cloneable
```

或拥有多个视图界定或上下文界定
```scala
T <% Comparable[T] <% String

T : Ordering : Manifest
```

### 类型约束
类型约束是另一种限定类型的方式.总共有三种关系可以选择:
- `T =:= U`: T是否等于U
- `T <:< U`: T是否为U的子类
- `T <%< U`: T是否能被视图(隐式)转换为U

要使用这样的约束, 你需要添加'隐式类型证明参数':
```scala
class Pair[T](val first: T, val second: T)(implicit ev: T <:< Comparable[T])
```

从上面的例子中看出,使用类型约束并没有带来比类型界定`class Pair[T <: Comparable[T]]`更多的优点. 但其再特定的场景下,会有些作用.比如
```scala
class Pair[T](val first: T, val second: T) {
	def smaller(implicit ev: T <:< Ordered[T]) =
		if (first < second) first else second
}
```

上面的例子可以允许你构造出`Pair[File]`,但不能调用`smaller`方法.

### 型变
如果我们有个函数对`Pair[Person]`做某种处理:
```scala
def makeFriends(p: Pair[Person])
```
如果Student是Person的子类, 可以使用Pair[Student]作为参数调用makeFriends吗?默认情况下, 这是错误的: 尽管Student是Person的子类型, 但`Pair[Student]`和`Pair[Person]`没有任何关系.如果需要这么做, 必须在定义Pair时表明这一点:
```scala
class Pair[+T](val first: T, val second: T)
```

`+`号意味该类型是和T协变的,即和T按相同的方向型变.由于Student是Person的子类型, 那么`Pair[Student]`也就是`Pair[Person]`的子类型了.

和协变相反的是逆变,用`-`号表示,即表示和T按相反的方向型变. 比如:
```scala
trait Friend[-T] {
	def befriend(someone: T)
}

def makeFriendWith(s: Student, f: Friend[Student]) { f.befriend(s) }

class Person extends Friend[Person]
class Student extends Person
val susan = new Student
val fred = new Person
```

上例中, Student是Person的子类, 但`Pair[Student]`却是`Pair[Person]`的父类

在一个泛型声明中, 可以同时使用这两种型变.比如`Function[-A,+R]`

### 对象不能泛型

### 类型通配符
