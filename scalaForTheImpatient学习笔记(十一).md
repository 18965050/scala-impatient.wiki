## 操作符

### 标识符
scala的标识符遵循Java的标识符规范.
可以用反引号(`)来引用scala的保留关键词

### 中置操作符
```scala
a 标识符 b
```

中置操作符拥有两个参数

### 一元操作符
一元操作符只有一个参数. 比如
```scala
-a

//将被翻译并调用为
a.unary_-()
```

### 赋值操作符
```scala
//形式
a operator= b	//等同于 a = a operator b
```

关于赋值操作符, 有些细节需要注意:
- `<=,>=,!=`不是赋值操作符
- 以`=`开头的操作符不是赋值操作符(`==,===,=/=`等)
- 如果a有个以`操作符=`的方法, 那么该方法会被直接调用

### 优先级
scala中操作符优先级和java一致. 注意后置操作符的优先级低于中置操作符
```scala
a infixOp b postfixOp

//等同于
(a infixOp b) postfixOp
```

### 结合性
scala中, 所有操作符都是左结合, 除了
- 以冒号(`:`)结尾的操作符
- 赋值操作符

比如, 由于构造列表的操作符(`::`)是右结合的
```scala
1 :: 2 :: Nil	//等同于 1 :: (2 :: Nil)
```

### apply和update方法
scala允许你将入选的函数调用语法
```scala
f(arg1, arg2, ...)
```

扩展到可以应用于函数之外的值.即如果f不是函数或方法, 则上述表达式等同于
```scala
f.apply(arg1, arg2, ...)
```

如果它出现在赋值语句的左侧,则表达式
```scala
f(arg1, arg2, ...)
```

等同于
```scala
f.update(arg1, arg2, ..., value)
```

举例如下:
```scala
val scores = new scala.collection.mutable.HashMap[String, Int]
scores("Bob") = 100 // Calls scores.update("Bob", 100)
val bobsScore = scores("Bob") // Calls scores.apply("Bob")
```

apply方法同样被经常用于伴生对象中, 用来构造对象而不显示的使用new.
```scala
class Fraction(n: Int, d: Int) {
	...
}

//注意: apply方法用于对象(object)中,在类(class)中定义是没有意义的. 因为类方法需要通过对象调用
object Fraction {
	def apply(n: Int, d: Int) = new Fraction(n, d)
}

//不用显示的使用new了
val result = Fraction(3, 4) * Fraction(2, 5)
```

### 提取器
所谓提取器就是一个带有`unapply`方法的对象,可以认为是伴生对象`apply`方法的反向操作.apply方法接收构造参数, 变成对象.而unapply方法接收对象,返回构造参数

```scala
object Fraction {
	//用于提取返回Option[Int,Int]
	def unapply(input: Fraction) =
	if (input.den == 0) None else Some((input.num, input.den))
}
```

再看个例子
```scala
object Name {
	def unapply(input: String) = {
		val pos = input.indexOf(" ")
		if (pos == -1) None
		else Some((input.substring(0, pos), input.substring(pos + 1)))
	}
}

val author = "Cay Horstmann"
val Name(first, last) = author // Calls Name.unapply(author)
```

每一个样例类都自动具备apply和unapply方法(样例类后面介绍)

### 带单个参数或无参数的提取器
scala中, 并没有只带一个组件的元组.如果unapply方法要提取单值,则它应该返回一个目标类型的Option.
```scala
object Number {
	def unapply(input: String): Option[Int] =
	try {
	Some(Integer.parseInt(input.trim))
	} catch {
	case ex: NumberFormatException => None
	}
}
```

上述提取器中,可以从字符串中提取数字
```scala
val Number(n) = "1729"
```

### unapplySeq方法
要提取任意长度的值的序列, 应该使用`unapplySeq`方法,其返回的是`Option[Seq[A]]`,`A`是被提取的值的类型
```scala
object Name {
	def unapplySeq(input: String): Option[Seq[String]] =
	if (input.trim == "") None else Some(input.trim.split("\\s+"))
}
```

这样,就可以提取到任意数量的变量了
```scala
author match {
	case Name(first, last) => ...
	case Name(first, middle, last) => ...
	case Name(first, "van", "der", last) => ...
	...
}
```