XML在WS充当了信息交换的载体

## SAX Parser 与 DOM Parser
SAX | DOM
---- | ----
依序读入文件并产生相对应事件,可以处理任何大小的XML文件。 | 在内存中建立文件树,不适于处理大型的XML文件。
只能对文件按顺序剖析一遍，不支持对文件的随意存取 | 可以随意存取文件树的任何部分，没有次数限制
只能读取XML文件内容，而不能修改 | 可以随意修改文件树，从而修改了XML文件
开发上比较复杂，需要自己来制作事件处理器 | 易于理解，易于开发
对工作人员更灵活，可以用SAX建立自己的XML对象模型 | 已经在DOM基础之上建立了文件树

## XSL 可扩展样式表语言
CSS = HTML 样式表
XSL = XML 样式表，可描述如何来显示 XML 文档

包括三部分：
XSLT - 一种用于转换 XML 文档的语言。
XPath - 一种用于在 XML 文档中导航的语言。
XSL-FO - 一种用于格式化 XML 文档的语言。

## XPath
/.../.../.../...
.../axis::nodetest[predicate]/... （.../和当前上下文节点的关系::节点[过滤条件]/...）
.../*/... 代表任意节点
.../text() 取文本节点
.../node[1]/... 下标从1开始
last() 最后一个元素
contains(str1,str2) 返回str1是否包含str2
.. = parent::node()
. = self::node()
空 = child::
@ = attribute::
// = /descendant-of-self::node()/
following-siblings::node() 后一个节点的子节点

路径表达式 | 结果
---- | ----
bookstore | 选取 bookstore 元素的所有子节点。
/bookstore | 选取根元素 bookstore。(注释：假如路径起始于正斜杠( / )，则此路径始终代表到某元素的绝对路径！)
bookstore/book | 选取属于 bookstore 的子元素的所有 book 元素。
//book | 选取所有 book 子元素，而不管它们在文档中的位置。
bookstore//book | 选择属于 bookstore 元素的后代的所有 book 元素，而不管它们位于 bookstore 之下的什么位置。
//@lang | 选取名为 lang 的所有属性。

路径表达式 | 结果
---- | ----
/bookstore/book[1] | 选取属于 bookstore 子元素的第一个 book 元素。
/bookstore/book[last()] | 选取属于 bookstore 子元素的最后一个 book 元素。
/bookstore/book[last()-1] | 选取属于 bookstore 子元素的倒数第二个 book 元素。
/bookstore/book[position()<3] | 选取最前面的两个属于 bookstore 元素的子元素的 book 元素。
//title[@lang] | 选取所有拥有名为 lang 的属性的 title 元素。
//title[@lang='eng'] | 选取所有 title 元素，且这些元素拥有值为 eng 的 lang 属性。
/bookstore/book[price>35.00] | 选取 bookstore 元素的所有 book 元素，且其中的 price 元素的值须大于 35.00。
/bookstore/book[price>35.00]/title | 选取 bookstore 元素中的 book 元素的所有 title 元素，且其中的 price 元素的值须大于 35.00。

通配符 | 描述
---- | ----
* | 匹配任何元素节点。
@* | 匹配任何属性节点。
node() | 匹配任何类型的节点。

通过在路径表达式中使用“|”运算符，可以选取若干个路径。


### 节点关系
self ancestor preceding descendant（后代） following

## XSLT

### 处理过程
读取 -> 模式匹配 -> 转换

### 实例
    <?xml version="1.0" encoding="iso-8859-1"?>  
    <xsl:stylesheet xmlns:xsl="http://www.w3.org/TR/WD-xsl">  
        <xsl:template match="/">  
            <html>  
            <head>  
                <title>First XSLT example</title>  
            </head>  
            <body>  
                <p><xsl:value-of select="greeting"/></p>  
            </body>  
            </html>  
        </xsl:template>  
    </xsl:stylesheet>  

### 常见节点
apply-templates：在templates中使用，对这个templates中match的所有节点应用模板转换，如果有规则就按照规则，没有规则就保留文字
call-template：可以直观理解为把另一个模板的内容加在此处，需要提供另一个模板的name
for-each：提供一个select规则，对select到的所有元素应用如下规则
if：提供test条件，等于判断使用单等号
choose（when when otherwise）：在when中使用test条件判断，相当于switch
value-of：select元素进行取值
element：生成xml元素可套element或attribute