这章我就天马行空地总结了。。。


## SOAP是什么
* 基于XML的
* 可扩展的
* 支持多种底层协议的
* 独立于编程模型和语义实现的
* 可以在分布的节点之间传递带有结构和内容的信息的
* 消息传递框架

## SOAP的意义和作用
* 状态无关的单路消息交换范式（应用可以组合单路消息，创建更为复杂的信息交换模型例如req-res,res-multiRes）
* 语义无关，平台无关（SOAP只提供框架）
* 无声路由，可靠的数据传输，防火墙穿透（节点获得消息时，提供SOAP节点动作的完整描述）

## SOAP的消息

### 消息格式
* 一个Envelope装一个header（可选）和一个body
* body和header下可以装很多节点
* body中放置主要信息，header中放置说明性扩展信息
* 什么信息放在哪一块是在应用设计时决定的

### 处理模型
* 当节点接收到消息时采取什么样的操作呢？
* 注意时单向交互，可以使用多种协议就好了
* 每到达一个节点，节点会判断header中的内容决定应该采用什么操作，也可以对节点进行增删（改）查
* SOAP本身不关注header里面有什么

### Header
* 子元素使用自己的ns
* 子元素可以加env:role决定谁来处理：none，next，ultimateReceiver（默认），自定义
* env:relay="true"表示没能处理就向下传递
* 子元素可以加env:mustUnderstand决定处理时是否可以忽略，不能处理则报错
* 一般Header会原封不动的传到下一个，或者是应用对其修改后传到下一个节点

### Body
* 包含具体的信息，请求和响应的body一般却完全不同
* env:Fault：code(value,subcode),reason(text),detail(平台相关),node,role

### RPC
* header中包含附属信息
* body的唯一子节点的节点名表示方法名，内部的元素为参数
* response中可以包含多个返回参数

## SOAP绑定
指明SOAP消息在某个协议上应该怎么传输叫做SOAP绑定
SOAP消息传递时需要指明特性：例如是否加密？两个端点之间应该如何交互？这种Feature和协议是密切相关的，因此在每一个hop都要指定独有的Feature叫做MEP(Message exchange pattern(s))，内置的MEP有两种，一种是Req-Res(对应HTTP POST)另一种是纯Res(对应HTTP GET)



