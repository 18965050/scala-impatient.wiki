## 高阶函数
scala中, 函数已经变成了一等公民

### 作为值的函数
```scala
import scala.math._
val num = 3.14

//将ceil函数赋值给fun, _表示ceil确实是个函数,而不是忘记给它送参数.从技术上说,_将ceil方法转换为函数.在scala中, 你无法直接操作方法, 只能直接操作函数
val fun = ceil _
```

### 匿名函数
```scala
(x: Double) => 3 * x

val triple = (x: Double) => 3 * x
//等价于
def triple(x: Double) = 3 * x
```

函数参数也可以放在花括号(`{}`)而不是圆括号(`()`)中
```scala
Array(3.14, 1.42, 2.0).map((x: Double) => 3 * x)
Array(3.14, 1.42, 2.0).map{ (x: Double) => 3 * x }
//使用中置表达式,可以省略句点
Array(3.14, 1.42, 2.0) map { (x: Double) => 3 * x }
```

### 带有函数参数的函数
```scala
def valueAtOneQuarter(f: (Double) => Double) = f(0.25)
valueAtOneQuarter(ceil _) // 1.0
valueAtOneQuarter(sqrt _) // 0.5 (because 0.5 × 0.5 = 0.25)
```

valueAtOneQuarter的类型为`((Double) => Double) => Double`.其中, `(Double) => Double)`表示参数为函数. 注意,这是函数类型的表达方式, 即`(参数类型集合)=>返回值类型`

带有函数参数的函数又被称为高阶函数.高阶函数也可以生成另一个函数
```scala
def mulBy(factor : Double) = (x : Double) => factor * x
```

### 参数类型推断
```scala
valueAtOneQuarter((x: Double) => 3 * x) 
//推断出
valueAtOneQuarter((x) => 3 * x)
//如果只有一个参数, ()也不需要了
valueAtOneQuarter(x => 3 * x)
//如果参数再=>右侧只出现一次,可使用_
valueAtOneQuarter(3 * _)
```

请注意最后一种写法只有在参数类型已知的情况下有效
```scala
val fun = 3 * _ // Error: Can't infer types
val fun = 3 * (_: Double) // OK
val fun: (Double) => Double = 3 * _ // OK because we specified the type for fun
```

### 一些有用的高阶函数
```scala
(1 to 9).map(0.1 * _)
(1 to 9).map("*" * _).foreach(println _)
(1 to 9).filter(_ % 2 == 0) // 2, 4, 6, 8
(1 to 9).reduceLeft(_ * _)	//等同于 (...((1 * 2) * 3) * ... * 9)
```

### 闭包
scala中, 你可以在任何作用域内定义函数:包,类甚至是函数或方法内.在函数体内,你可以访问到相应作用域内的任何变量. 函数可以在变量不再处于作用域内时被调用

### SAM转换
Java中, 如果我们想要在点击按钮时递增计数器.代码会这么写
```scala
var counter = 0
val button = new JButton("Increment")
button.addActionListener(new ActionListener {
	override def actionPerformed(event: ActionEvent) {
	counter += 1
	}
})
```

类似上面的ActionListener,只要单抽象方法的接口被称为SAM类型.
上述的代码写的太繁琐了,如果能这么写
```scala
button.addActionListener((event: ActionEvent) => counter += 1)
```

就好了. 但这需要将一个匿名函数转换为ActionListener对象.我们可以提供一个隐式转换
```scala
implicit def makeAction(action: (ActionEvent) => Unit) =
	new ActionListener {
	override def actionPerformed(event: ActionEvent) { action(event) }
}
```

### 柯里化(Carrying)
柯里化指的是将原来接收两个参数的函数变成新的接收一个参数的函数的过程.新函数返回一个以原有第二个参数作为返回类型.
```scala
def mul(x: Int, y: Int) = x * y

def mulOneAtATime(x: Int) = (y: Int) => x * y
mulOneAtATime(6)(7)	//42

//上述mulOneAtATime在scala中也可以简写为
def mulOneAtATime(x: Int)(y: Int) = x * y
```

### 控制抽象
scala中,我们可以将一系列语句归为不带参数也没有返回值的函数.比如
```scala
def runInThread(block: () => Unit) {
	new Thread {
	override def run() { block() }
	}.start()
}

//调用的时候却不这么美观,需要加上()=>
runInThread { () => println("Hi"); Thread.sleep(10000); println("Bye") }
```

要想在调用中省略`()=>`,可以使用换名调用表示法: 即在参数声明和调用函数参数的地方去掉`()`,只保留`=>`
```scala
def runInThread(block: => Unit) {
	new Thread {
	override def run() { block }
	}.start()
}

runInThread { println("Hi"); Thread.sleep(10000); println("Bye") }
```

### return表达式