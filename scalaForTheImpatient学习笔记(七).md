## 包和引入
scala的包定义和Java中不同:
- scala中, 一个包可以定义在多个源文件中,或一个源文件可以有多个包定义
- scala包名称并不要求和目录对应,而Java中则需要

```scala
package com {
	package horstmann {
		package impatient {
			class Employee
			...
		}
	}
}

package org {
	package bigjava {
		class Counter
		...
	}
}
```

### 作用域规则
在scala的包中, 可以访问上层作用域的名称
```scala
package com {
	package horstmann {
		object Utils {
		def percentOf(value: Double, rate: Double) = value * rate / 100
		...
		}

		package impatient {
			class Employee {
				...
				def giveRaise(rate: scala.Double) {
				salary += Utils.percentOf(salary, rate)
				}
			}
		}
	}
}
```

注意在上面的例子中, Employee可以直接访问`Utils`包,而不需要写成`com.horstmann.Utils`(当然, 如果你愿意, 也可以这么写), 这是由于`Utils`对象和`impatient`包同级. 

不过, 需要注意的是上述这种写法有时候会有问题. 让我们看下面的例子:
```scala
package com {
	package horstmann {
		package impatient {
			class Manager {
				val subordinates = new collection.mutable.ArrayBuffer[Employee]
				...
			}
		}
	}
}
```

此时访问的`ArrayBuffer`为`scala.collection.mutable.ArrayBuffer`(以scala开头的包scala可以省略), 如果此时我们定义如下的包(可能在其他源文件中)
```scala
package com {
	package horstmann {
		package collection {
			...
		}
	}
}
```

则ArrayBuffer就会由于我们在自定义的collection包中没有定义而报编译错误.要解决此方法, 可使用绝对包名, 以`_root_`开头(也可以省略`_root_`),比如`_root_.scala.collection.mutable.ArrayBuffer`

### 串联式包语句
包语句也可以包含一个串, 在这种情况下, 其所有父包成员均不可见
```scala
package com.horstmann.impatient {
	// Members of com and com.horstmann are not visible here
	package people {
		class Person
		...
	}
}
```

### 文件顶部标记法
除了目前我们所看到的嵌套标记法外, 我们也可以在文件顶部使用package, 不带花括号
```scala
package com.horstmann.impatient
package people
class Person
...

//等价于
package com.horstmann.impatient {
	package people {
		class Person
		...
		// Until the end of the file
	}
}
```

### 包对象
包可以包含类, 对象和特质,但不能有函数或变量的定义, 这是Java虚拟机的局限. 为解决这个问题, scala引入了包对象.
每个包都可以有个包对象, 其在父包中定义,且名称和子包一样
```scala
package com.horstmann.impatient

package object people {
	val defaultName = "John Q. Public"
}

package people {
	class Person {
	var name = defaultName // A constant from the package
	}
...
}
```

上例中. defaultName如果在同一个包中使用,不需要加包名; 否则,需要引用全限定名`com.horstmann.impatient.people.defaultName`
在幕后, 包对象被编译为带有静态方法和字段的JVM类,名为package.class, 位于相应的包下. 如上例中,包对象people被编译为`com.horstmann.impatient.people.package`,里面有个静态字段defaultName

### 包可见性
```scala
package com.horstmann.impatient.people
	class Person {
		//在自己的包中可见
		private[people] def description = "A person with name " + name
	...
}

//在上层包中可见
private[impatient] def description = "A person with name " + name
```

### 引入
引入语句`import`可以让你使用更短的名称而不是长名称
```scala
import java.awt.Color

//引入包中所有成员. 注意不是Java中的*
import java.awt._
```

### 任何地方都可以声明引入
这点和python一致, import语句的效果一直延伸到包含此语句的块末尾.

### 重命名和隐藏方法
如果你只想引入包中的几个成员, 可以使用选择器
```scala
//注意是大括号
import java.awt.{Color, Font}
```

选择器还允许你重命名选择的成员
```scala
import java.util.{HashMap => JavaHashMap}
import scala.collection.mutable._

// 这样JavaHashMap对应java.util.HashMap, 而HashMap对应scala.collection.mutable.HashMap
```

选择器`{HashMap =>_`将隐藏某个成员, 而不是重命名它. 
```scala
import java.util.{HashMap => _, _}
import scala.collection.mutable._

//现在HashMap只能是scala.collection.mutable.HashMap, 因为java.util.HashMap被隐藏起来了
```

### 隐式引入
每个scala程序都隐式的引入如下包(就像Java隐式引入java.lang包一样)
```scala
import java.lang._
import scala._
import Predef._
```

需要注意的是, scala包会覆盖java.lang包, 因此,`scala.StringBuilder`(如果存在的话)会覆盖`java.lang.StringBuilder`,而不是报冲突

由于scala包的隐式引入, 我们对于如下引入
```scala
scala.collection.mutable.HashMap

//只需要写成
collection.mutable.HashMap
```