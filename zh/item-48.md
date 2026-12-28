# 第48条：总是包含（#include）正确的头文件。

STL编程中一件极其令人沮丧的事情是，在一个STL平台上能够顺利通过编译的软件，在另一个STL平台上可能需要一些额外的#include指令才能通过编译。这是因为，C++标准与C的标准有所不同，它没有规定标准库中的头文件之间的相互包含关系。既然有了这样的灵活性，于是，不同的C++实现就选择了不同的实现方式。

为了更深入地理解这种包含关系在实践中的影响，我在5个不同的STL平台（姑且称它们为A、B、C、D和E）上检查了一些小程序，以便看看哪些标准头文件可以省略，而且在省略之后不会影响程序的编译。这样我就能间接地知道哪些头文件中又包含了其他的头文件。下面是我发现的结果：

- 对于A和C，&lt;`vector`&gt;包含了&lt;`string`&gt;。
- 对于C，&lt;algorithm&gt;包含了&lt;`string`&gt;。
- 对于C和D，&lt;iostream&gt;包含了&lt;`iterator`&gt;。
- 对于D，&lt;iostream&gt;包含了&lt;`string`&gt;和&lt;`vector`&gt;。
- 对于D和E，&lt;`string`&gt;包含了&lt;algorithm&gt;。
- 对于所有这5个实现，&lt;`set`&gt;包含了&lt;functional&gt;。

除了&lt;`set`&gt;中包含&lt;functional&gt;这种情形以外，我没有发现实现B中的头文件之间还存在其他的包含关系。根据墨菲法则（见[第22条](item-22.md)中的脚注），你总是有可能要在A、C、D或者E这样的平台下开发软件，然后又要移植到像B这样的平台下，甚至于这种移植的压力非常大，而留给你做移植的时间又非常少。这是很自然的。

但是，你不能将移植的困难归咎于编译器或者类库实现。如果你漏掉了必要的头文件，那么这就是你的错误。任何时候只要你引用了std名字空间中的元素，你就有责任包含（#include）正确的头文件。如果省略了这些头文件，也许在特定的STL平台上你的代码照样可以通过编译，但是你毕竟漏掉了必要的头文件，所以，其他的STL平台完全有可能拒绝你的代码。

为了帮助你记住什么时候需要包含哪些头文件，下面总结了每个与STL有关的标准头文件中所包含的内容：

- 几乎所有的标准STL容器都被声明在与之同名的头文件中，比如`vector`被声明在&lt;`vector`&gt;中，`list`被声明在&lt;`list`&gt;中，等等。但是&lt;`set`&gt;和&lt;`map`&gt;是个例外，&lt;`set`&gt;中声明了`set`和`multiset`，&lt;`map`&gt;中声明了`map`和`multimap`。
- 除了4个STL算法以外，其他所有的算法都被声明在&lt;algorithm&gt;中，这4个算法是accumulate（参见[第37条](item-37.md)）、`inner_product`、`adjacent_difference`和`partial_sum`，它们被声明在头文件&lt;numeric&gt;中。
- 特殊类型的迭代器，包括`istream_iterator`和`istreambuf_iterator`（见[第29条](item-29.md)），被声明在&lt;`iterator`&gt;中。
- 标准的函数子（比如`less<T>`）和函数子配接器（比如`not1`、`bind2nd`）被声明在头文件&lt;functional&gt;中。

任何时候如果你使用了某个头文件中的一个STL组件，那么你就一定要提供对应的#include指令，即使你正在使用的STL平台允许你省略#include指令，你也要将它们包含到你的代码中。当你需要将代码移植到其他平台上的时候，你的勤奋就会得到回报，移植的压力就会减轻。
