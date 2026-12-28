# 第8条：切勿创建包含`auto_ptr`的容器对象。

坦率地说，这一条不应该出现在本书中。`auto_ptr`的容器（简称COAP）是被禁止的。试图使用它们的代码不会被编译通过。C++标准委员会做了很多努力使其成为这样[^1]。我不应该就COAP再说什么了，因为你的编译器应该已经说了很多关于这种容器的事情了，不需要再做补充了。

可惜的是，很多程序员使用的STL平台并没有拒绝COAP。更糟的是，很多程序员仍把COAP看作是解决那些伴随着指针容器的资源泄漏问题（见[第7条](item-07.md)和[第33条](item-33.md)）的简单、直接而有效的魔棒。结果是，很多程序员试图使用COAP，尽管它们按理不可能被创建。

稍后我将解释为什么COAP的幽灵是那么令人警惕，以至于标准委员会决定采取一定措施让它成为非法的。现在我先说它的一个缺点。理解这一缺点不需要`auto_ptr`的知识，甚至不需要容器的知识：COAP是不可移植的。它怎么可以移植呢？C++标准都禁止它，好的STL平台已经做到了这一点。有理由相信，随着时间的推进，现在没有在这一点上支持标准的STL平台将会变得更加符合标准，那时，使用COAP的代码将变得比现在更加不可移植。如果你看重可移植性（你应该这样），就应该放弃COAP，因为它们不能通过可移植性测试。

或许你对可移植性不太关心。如果是这样，那我就告诉你复制`auto_ptr`意味着什么，这会很特别——有些人会说很古怪。

当你复制一个`auto_ptr`时，它所指向的对象的所有权被移交到拷入的`auto_ptr`上，而它自身被置为NULL。你理解得对，复制一个`auto_ptr`意味着改变它的值：

```cpp
auto_ptr<Widget> pw1(new Widget);    // pw1 指向一个Widget
auto_ptr<Widget> pw2(pw1);           // pw2 指向pw1 的Widget；pw1 被置为NULL。
                                     // （Widget的所有权从pw1 转移到pw2 上。）
pw1 = pw2;                           // 现在pw1 又指向Widget了；pw2 被置为NULL。
```

这当然不同寻常，或许很有趣。但你（作为STL的使用者）之所以关心这一现象，原因是它会导致一些非常奇怪的行为。比如，考虑下面这段看起来没什么问题的代码，它创建了一个包含`auto_ptr<Widget>`的`vector`，然后用一个比较该`auto_ptr`所指的`Widget`的函数做排序：

```cpp
bool widgetAPCompare(const auto_ptr<Widget>& lhs,
                     const auto_ptr<Widget>& rhs)
{
    return *lhs < *rhs;                   // 对这个例子，假定对Widget
}                                         // 存在operator<操作符。
vector<auto_ptr<Widget> > widgets;        // 创建一个vector并用指向Widget的
                                          // auto_ptr填满它。记住，这不应该通过编译！
...
sort(widgets.begin(), widgets.end(),      // 对vector排序
     widgetAPCompare);
```

一切看起来都很合理，从概念上说，一切都很合理，但结果可未必合理。例如，在排序过程中，widgets中的一个或多个`auto_ptr`可能被置为NULL。对`vector`所做的排序操作可能会改变它的内容！理解为什么会这样是很值得的。

之所以会这样，可能的原因在于一种实现`sort`的方法——一种很常见的方法，它使用了快速排序算法的一个变种。快速排序算法的细节与我们无关，其基本思想是当对容器进行排序时，容器中的某个元素被当作“基准元素”（pivot element），然后对大于和小于等于该元素的其他元素递归调用排序操作。在排序过程中，这种方法看起来像是这样：

```cpp{12}
template<class RandomAccessIterator,         // 对sort的这一声明是直接从标准
         class Compare>                      // 中抄过来的
void sort(RandomAccessIterator first,
          RandomAccessIterator last,
          Compare comp)
{
    // 这一typedef将在后面解释
    typedef typename iterator_traits<RandomAccessIterator>::value_type
        ElementType;
    RandomAccessIterator i;
    ...                                     // 使i指向基准元素
    ElementType pivotValue(*i);             // 把基准元素复制到局部临时变量中；
                                            // 见随后的讨论
    ...                                     // 做其余的排序工作
}
```

除非你读STL源代码比较有经验，否则这看起来会让人发怵，但实际上问题没那么严重。唯一需要技巧的地方是对`iterator_traits<RandomAccessIterator>::value_type`的引用，而这正是STL在引用传递给`sort`的迭代器所指向的对象时所经常采用的方式。（当我们使用`iterator_traits<RandomAccessIterator>::value_type`时，必须在它前面加上`typename`，因为它是由模板参数来决定的类型名，在这个例子中，参数是RandomAccessIterator。有关这样使用`typename`的更多信息，请参阅本书“引言”的“代码例子”部分的说明。）

上面的代码中有问题的语句是：

```cpp
ElementType pivotValue(*i);
```

因为它把一个元素从被排序的区间中复制到一个临时对象中。在我们这个例子中，该元素是一个`auto_ptr<Widget>`，所以这一操作悄悄地把被复制的`auto_ptr`——就是在`vector`中的那个——置为NULL，更严重的是，当pivotValue的作用域结束时，它会自动删除自己所指向的`Widget`。因此，当对`sort`的调用返回时，`vector`中的内容已经被改变了，至少有一个`Widget`已经被删除了。很可能`vector`中的几个元素都被置为NULL，而相应的几个`Widget`都被删除了，这是因为快速排序是递归算法，所以它很可能在每一层递归时都复制了一个基准元素。

这是一个令人讨厌的陷阱，正因为如此，标准委员会才付出这么多的努力以确保你不会陷入其中。尊重他们为你所做的工作，千万别创建包含`auto_ptr`的容器，即使你的STL平台允许你这样做。

如果你的目标是包含智能指针的容器，这并不意味着你要倒霉。包含智能指针的容器是没有问题的，[第50条](item-50.md)中会指出你能找到在STL容器中工作得很好的智能指针。问题的根源只是在于`auto_ptr`不是这样的智能指针。它根本就不是！

[^1]: 如果你对`auto_ptr`标准化的曲折过程感兴趣，可以将你的Web浏览器指向More Effective C++的Web站点中`auto_ptr`的更新页面<sup>[［29］](references.md#ref-29)</sup>。
