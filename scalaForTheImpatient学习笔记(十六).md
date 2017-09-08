## XML处理

### XML字面量
scala对xml有内建支持.可直接定义xml字面量:
```scala
val doc = <html><head><title>Fred's Memoirs</title></head><body>...</body></html>
```

这样,doc就成为类型为scala.xml.Elem的值,表示一个xml元素.
xml字面量也可以是一系列节点,比如:
```scala
val items = <li>Fred</li><li>Wilma</li>
```

上述代码将产出scala.xml.NodeSeq

注意: 有时候,编译器会错误的识别出xml字面量,比如:
```scala
val (x, y) = (1, 2)
x < y // OK
x <y // 会被错误的认为是个未结束的xml字面量.因此需要在<后面加上一个空格
```

### XML节点
Node类是所有xml节点类型的祖先.它有两个最重要的子类:Text和Elem.
Elem类描述的是xml元素,其label属性产出标签名称,child属性对应后代的序列:
```scala
//elem.label为"a",child属性为两个Text节点和一个Elem节点
val elem = <a href="http://scala-lang.org">The <em>Scala</em> language</a>
```

节点序列的类型为NodeSeq,其为Seq[Node]的子类型,加入了对类XPath操作的支持.

![xml节点类型](attachment/img/16/xml-node-type.png)

### 元素属性
要处理某个元素的属性键和值,可以用attributes属性.它将产出一个类型为MetaData的对象,该对象几乎就是但又不完全等同于一个从属性键到属性值的映射.你可以使用`()`操作符来访问给定键的值
```scala
val image = <img alt="San José State University Logo"
src="http://www.sjsu.edu/publicaffairs/pics/sjsu_logo_color_web.jpg"/>
val alt = image.attributes("alt")
```

注意: 这样调用产出的是一个节点序列,而不是字符串,因为xml的属性可以包含实现引用

### 内嵌表达式
你可以在xml字面量中包含scala代码块,动态的计算出元素的内容.
```scala
<ul><li>{items(0)}</li><li>{items(1)}</li></ul>
```

你不但可以在xml字面量中包含scala代码,被内嵌的scala代码还可以继续包含xml字面量.
```scala
<ul>{for (i <- items) yield <li>{i}</li>}</ul>
```

### 在属性中使用表达式
你可以用scala表达式来计算属性值.比如
```scala
<img src={makeURL(fileName)}/>
```

在上述代码中, makeURL函数将返回一个字符串,而该字符串将成为属性值.注意,被引用的字符串总的花括号不会被解析和求值.比如:
```scala
<img src="{makeURL(fileName)}"/>
```

### 特殊化节点类型
有时候, 你需要将非xml文本包含到xml文档中.典型的例子为XHTML页面中的JS代码, 你可以在xml字面量中使用CDATA标记:
```scala
val js = <script><![CDATA[if (temp < 0) alert("Cold!")]]></script>
```

不过,解析器并不会记住这段文本实际上被标记为CDATA,你得到的是一个带有Text后代的节点.可以使用PCData节点:
```scala
val code = """if (temp < 0) alert("Cold!")"""
val js = <script>{PCData(code)}</script>
```

### 类XPath表达式
NodeSeq类提供了类型XPath中的`/`和`//`操作符的方法.但由于`//`在scala中表示注释,不是合法的操作符,因此使用`\`和`\\`替代.例如:
```scala
val list = <dl><dt>Java</dt><dd>Gosling</dd><dt>Scala</dt><dd>Odersky</dd></dl>
//language为包含<dt>Java</dt><dt>Scala</dt>的节点序列
val languages = list \ "dt"
```

`\\`操作符用于定位任何深度的后代.比如
```scala
doc \\ "img"
```

将定位doc中任何位置的所有img元素.
以`@`开头的字符串用于定位属性.比如:
```scala
img \ "@alt"
```

### 模式匹配
你可以在模式匹配表达式中使用xml字面量.比如
```scala
node match {
	case <img/> => ...
	...
}
```

将匹配带有任何属性但没有后代的img元素.如果要处理后代元素,可以:
```scala
//匹配单个后代
case <li>{_}</li> => ...

//匹配多个后代
case <li>{_*}</li> => ...
```

### 修改元素和属性
在scala中, xml节点和节点序列是不可变的. 因此如果想要编辑一个节点, 则必须创建一个拷贝,给出需要做的修改,然后拷贝未被显式修改的部分.
```scala
val list = <ul><li>Fred</li><li>Wilma</li></ul>
val list2 = list.copy(label = "ol")
```

上述代码会创建一个list的拷贝,将标签从ul修改为ol.新旧两个列表的后代是共享的

### xml变换
有时候,你需要重写所有满足某个特定条件的后代.xml类库提供了一个RuleTransformer类,该类可以将一个或多个RewriteRule实例应用到某个节点及其后代.
举例来说, 假定你想要把某个文档中所有的ul节点都修改为ol,则需要定义一个RewriteRule并重写transform方法
```scala
val rule1 = new RewriteRule {
	override def transform(n: Node) = n match {
		case e @ <ul>{_*}</ul> => e.asInstanceOf[Elem].copy(label = "ol")
		case e @ <ul>{_*}</ul> => e.asInstanceOf[Elem].copy(label = "ol")
		case _ => n
	}
}

//然后,你可以用以下命令来对某课xml树进行变换
val transformed = new RuleTransformer(rule1).transform(root)
```

你可以在RuleTransformer的构造器中给出多个规则:
```scala
val transformer = new RuleTransformer(rule1, rule2, rule3);
```

### 加载和保存
要从文件中加载xml文档, 调用xml对象的loadFile方法:
```scala
import scala.xml.XML
val root = XML.loadFile("myfile.xml")
```

也可以从`java.io.InputStream`,`java.io.Reader`或`URL`加载
```scala
val root2 = XML.load(new FileInputStream("myfile.xml"))
val root3 = XML.load(new InputStreamReader(
new FileInputStream("myfile.xml"), "UTF-8"))
val root4 = XML.load(new URL("http://horstmann.com/index.html"))
```

要保存xml到文件当中, 可以使用save方法:
```scala
XML.save("myfile.xml", root)
```

这个方法有以下三个可选参数:
- enc: 指定支付编码.缺省为`ISO-8859-1`
- xmlDecl: 指定输出中最开始是否要生成xml声明(`<?xml...?>`),缺省为false
- doctype: 样例类`scala.xml.dtd.DocType`的对象.缺省为null

```scala
XML.save("myfile.xhtml", root,
enc = "UTF-8",
xmlDecl = true,
doctype = DocType("html",
PublicID("-//W3C//DTD XHTML 1.0 Strict//EN",
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd"),
Nil))
```

### 命名空间
在xml中,命名空间用来避免名称冲突,类似java或scala中包的概念.不过, xml命名空间是一个URI.xmlns可以声明一个命名空间:
```scala
<html xmlns="http://www.w3.org/1999/xhtml">
	<head>...</head>
	<body>...</body>
</html>
```

html元素及其后代(head,body)将被放置在这个命名空间中.
后代也可以引入自己的命名空间,比如:
```scala
<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100">
<rect x="25" y="25" width="50" height="50" fill="#ff0000"/>
</svg>
```

scala中, 每个元素都有个scope属性,类型为`NamespaceBinding`.该类的uri属性将输出命名空间的URL

如果想混用多个命名空间的元素,一种做法为使用命名空间前缀:
```scala
<html xmlns="http://www.w3.org/1999/xhtml"
xmlns:svg="http://www.w3.org/2000/svg">

<svg:svg width="100" height="100">
<svg:rect x="25" y="25" width="50" height="50" fill="#ff0000"/>
</svg:svg>
```