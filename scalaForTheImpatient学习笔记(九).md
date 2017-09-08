## 文件和正则

### 读取行
使用scala.io.Source
```scala
import scala.io.Source

//第一个参数可以是字符串, 或是java.io.File对象
val source = Source.fromFile("myfile.txt", "UTF-8")

//结果是个迭代器.可使用for(l <- lineIterator)来处理
val lineIterator = source.getLines

//放到数组中
val lines = source.getLines.toArray

//将整个文件读成一个字符串
val contents = source.mkString
```

### 读取字符
由于scala.io.Source扩展自Iterator[Char], 因此可以直接使用
```scala
for (c <- source) process c
```

如果想查看某个字符, 但又不处理它(类似Java中的peek),可调用source对象的buffered方法.这样可以用head方法查看下一个字符, 但同时并不把它当做是已处理的字符
```scala
val source = Source.fromFile("myfile.txt", "UTF-8")
val iter = source.buffered
while (iter.hasNext) {
	if (iter.head is nice)
		process iter.next
	else
		...
}
source.close()
```

### 从URL或其他源读取
```scala
val source1 = Source.fromURL("http://horstmann.com", "UTF-8")
val source2 = Source.fromString("Hello, World!")
// Reads from the given string—useful for debugging
val source3 = Source.stdin
// Reads from standard input
```

### 读取二进制文件
scala并没有提供读取二进制文件的方法, 需要使用Java类库
```scala
val file = new File(filename)
val in = new FileInputStream(file)
val bytes = new Array[Byte](file.length.toInt)
in.read(bytes)
in.close()
```

### 写入文本文件
scala没有内建的对写入文件的支持. 要写入文本文件, 可使用java.io.PrintWriter.例如:
```scala
val out = new PrintWriter("numbers.txt")
for (i <- 1 to 100) out.println(i)
out.close()
```

### 访问目录
```scala
import java.io.File
def subdirs(dir: File): Iterator[File] = {
	val children = dir.listFiles.filter(_.isDirectory)
	children.toIterator ++ children.toIterator.flatMap(subdirs _)
}

for (d <- subdirs(dir)) process d
```

### 序列化
Java中序列化是实现一个`Serializable`接口,并提供`serialVersionUID`字段.而在scala中, 则使用Serializable特质,由于此特质在scala包中, 因此不需要显示的引入
```scala
//java
public class Person implements java.io.Serializable {
	private static final long serialVersionUID = 42L;
	...
}

//scala
@SerialVersionUID(42L) class Person extends Serializable
```

scala类都是可序列化的, 因此可作为序列化类的成员

### 进程控制
scala.sys.process包提供了于shell交互的工具
```scala
import sys.process._
//ls-al命令被执行, 执行结果打印到标准输出
"ls -al .." !
```

sys.process包包含一个从字符串到ProcessBuilder对象的隐式转换.`!`操作符执行的就是这个ProcessBuilder对象.
`!`操作符返回的结果是被执行程序的返回值.成功的话就是0, 否则为非0

如果使用`!!`,输出会以字符串的形式返回.`#|`操作符用于管道连接. `#>`进行输出重定向. `#>>`进行输出追加. `#<`进行输入重定向
```scala
val result = "ls -al .." !!

"ls -al .." #| "grep sec" !

"ls -al .." #> new File("output.txt") !

"ls -al .." #>> new File("output.txt") !

"grep sec" #< new File("output.txt") !

//逻辑运算符&&. p成功则执行q
p #&& q 

//逻辑运算符||. p失败则执行q
p #|| q
```

如果你需要在不同的目录下运行进程,或者使用不同的环境变量, 用Process对象的apply方法来构造ProcessBuilder,给出命令和起始目录,以及(名称,值)对偶来设置环境变量
```scala
val p = Process(cmd, new File(dirName), ("LANG", "en_US"))

"echo 42" #| p !
```

### 正则表达式
scala.util.matching.Regex
String类的r方法即可构造一个RegEx对象
```scala
val numPattern = "[0-9]+".r

// 使用""", 比 "\\s+[0-9]+\\s+".r来的要直观
val wsnumwsPattern = """\s+[0-9]+\s+""".r

//findAllIn方法返回所有匹配项的迭代器
for (matchString <- numPattern.findAllIn("99 bottles, 98 bottles"))
	process matchString

//通过toArray返回数组 Array(99, 98)
val matches = numPattern.findAllIn("99 bottles, 98 bottles").toArray
```

### 正则表达式组
对正则表达式中的子表达式使用`()`, 可进行分组
```scala
val numitemPattern = "([0-9]+) ([a-z]+)".r

// Sets num to "99", item to "bottles"
val numitemPattern(num, item) = "99 bottles"

//从多个匹配项中提取分组内容
for (numitemPattern(num, item) <- numitemPattern.findAllIn("99 bottles, 98 bottles"))
	process num and item
```