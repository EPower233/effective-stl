# 第40条：若一个类是函数子，则应使它可配接。

假设有一个包含`Widget`对象指针的`list`容器，另有一个函数可用来判断某个`Widget`指针所指的对象是否足够“有趣”：

```cpp
list<Widget*> widgetPtrs;
bool isInteresting(const Widget* pw);
```

现在想找到该`list`中第一个满足`isInteresting()`条件的`Widget`指针，这不难做到：

```cpp
list<Widget*>::iterator i = find_if(widgetPtrs.begin(), widgetPtrs.end(),
                                    isInteresting);
if (i != widgetPtrs.end()) {
    ...                                       // 处理第一个指向“有趣”
}                                             // 的Widget的指针
```

反之，如果想找到第一个不满足`isInteresting()`条件的`Widget`指针，以下这种显而易见的实现方法却不能通过编译：

```cpp{3}
list<Widget*>::iterator i =
    find_if(widgetPtrs.begin(), widgetPtrs.end(),
            not1(isInteresting));             // 错误！不能编译
```

正确的做法是，在应用`not1`之前，必须先将`ptr_fun`应用在isInteresting上：

```cpp{3}
list<Widget*>::iterator i =
    find_if(widgetPtrs.begin(), widgetPtrs.end(),
            not1(ptr_fun(isInteresting)));    // 这样才对
if (i != widgetPtrs.end()) {
    ...                                       // 处理第一个指向“无趣”
}                                             // Widget的指针
```

这就引出了一些问题。为什么在应用`not1`之前必须要先在isInteresting之前应用`ptr_fun`？`ptr_fun`起到了什么作用？它又是如何实现上面的功能的？

问题的答案也许有些出乎意料，`ptr_fun`只不过完成了一些类型定义的工作，仅此而已。这些类型定义是`not1`所必需的，这就是为什么要应用了`ptr_fun`之后再应用`not1`才可以工作，而直接将`not1`应用在isInteresting上却不能工作。IsInteresting作为一个基本的函数指针，它缺少`not1`所需要的类型定义。

在STL中并非只有`not1`才会有这样的要求。4个标准的函数配接器（`not1`、`not2`、`bind1st`和`bind2nd`）都要求一些特殊的类型定义，那些非标准的、与STL兼容的配接器通常也是如此（例如，SGI和Boost提供的STL中就包含了这样的组件，参见[第50条](item-50.md)）。提供了这些必要的类型定义的函数对象被称为可配接的（adaptable）函数对象，反之，如果函数对象缺少这些类型定义，则称为不可配接的。可配接的函数对象能够与其他STL组件更为默契地协同工作，它们能够应用于更多的上下文环境中，因此你应当尽可能地使你编写的函数对象可以配接。这并不需要你付出多少代价，却可以为函数子类的客户带来诸多便利。

我知道，我有些故作神秘了，刚才一直没有告诉你“这些特殊的类型定义”究竟是什么。它们是：`argument_type`、`first_argument_type`、`second_argument_type`以及`result_type`。不过，实际情况还没有这么简单，因为不同种类的函数子类所需提供的类型定义也不尽相同，它们是这些名字的不同子集。事实上，除非你要编写自定义的配接器（不属于本书的讨论范围），否则你并不需要知道有关这些类型定义的细节。这是因为，提供这些类型定义最简便的办法是让函数子从特定的基类继承，或者更准确地说，从一个基结构继承。如果函数子类的`operator()`只有一个实参，那么它应该从`std::unary_function`继承；如果函数子类的`operator()`有两个实参，那么它应该从`std::binary_function`继承。

不过由于`unary_function`和`binary_function`是STL提供的模板，所以你不能直接继承它们。相反，你必须继承它们所产生的结构，这就要求你指定某些类型实参。对于`unary_function`，你必须指定函数子类`operator()`所带的参数的类型，以及返回类型；而对于`binary_function`，你必须指定三个类型：`operator()`的第一个和第二个参数的类型，以及`operator()`的返回类型。

以下是两个例子：

```cpp{2,12}
template<typename T>
class MeetsThreshold: public std::unary_function<Widget, bool> {
private:
    const T threshold;
public:
    MeetsThreshold(const T& threshold);
    bool operator()(const Widget&) const;
    ...
};

struct WidgetNameCompare:
    public std::binary_function<Widget, Widget, bool> {
    bool operator()(const Widget& lhs, const Widget& rhs) const;
};
```

请注意，在上面的两个例子中，传递给`unary_function`和`binary_function`的模板参数正是函数子类的`operator()`的参数类型和返回类型，唯一有点怪异的是，`operator()`的返回类型是`unary_` function或`binary_function`的最后一个实参。

你可能已经注意到MeetsThreshold是一个类（`class`），而WidgetNameCompare是一个结构（struct）。这是因为MeetsThreshold包含了状态信息（数据成员threshold），而类是封装状态信息的一种逻辑方式；与此相反，WidgetNameCompare并不包含状态信息，因而不需要任何私有成员。如果一个函数子的所有成员都是公有的，那么通常会将其声明为结构而不是类。也许这样做的目的只是为了避免在基类和`operator()`函数之前输入“`public`”关键字而已。究竟是选择结构还是类来定义函数子纯属个人编码风格，但是如果你正在改进自己的编码风格，并且希望自己的风格更加专业一点的话，你就应该注意到，STL中所有的无状态函数子类（如`less<T>`、`plus<T>`等）一般都被定义成结构。

我们再看一下WidgetNameCompare：

```cpp
struct WidgetNameCompare:
    public std::binary_function<Widget, Widget, bool> {
    bool operator()(const Widget& lhs, const Widget& rhs) const;
};
```

虽然`operator()`的参数类型都是`const` `Widget`&amp;，但我们传递给`binary_function`的类型却是`Widget`。一般情况下，传递给`unary_function`或`binary_function`的非指针类型需要去掉`const`和引用（&amp;）部分。（不要问其中的原因，因为那既不很好又很无趣。如果执意要刨根问底的话，可以尝试编写几个不去掉`const`和&amp;的测试程序，然后分析编译器的出错信息。如果做完了这些试验之后你仍然很有兴趣，那么可以访问boost.org（参见[第50条](item-50.md)），看看它们在调用特性（trait）和函数对象配接器方面的工作。）

如果`operator()`带有指针参数，则规则又有所不同了。下面是WidgetNameCompare函数子的另一个版本，所不同的是，这次以`Widget*`指针作为参数：

```cpp
struct PtrWidgetNameCompare:
    public std::binary_function<const Widget*, const Widget*, bool> {
    bool operator()(const Widget* lhs, const Widget* rhs) const;
};
```

这里，传给`binary_function`的类型与`operator()`所带的参数类型完全一致。对于以指针作为参数或返回类型的函数子类，一般的规则是，传给`unary_function`或`binary_function`的类型与`operator()`的参数和返回类型完全相同。

言归正传，还记得为什么要以`unary_function`和`binary_function`作为函数子的基类吗？因为它们提供了函数对象配接器所需要的类型定义，这样通过简单的继承，我们就产生了可配接的函数对象，例如：

```cpp{5,9}
list<Widget> widgets;
...
list<Widget>::reverse_iterator i1 =            // 找到最后一个不符合
    find_if(widgets.rbegin(), widgets.rend(),  // 阈值10的Widget
            not1(MeetsThreshold<int>(10)));
Widget w(...);
list<Widget>::iterator i2 =                    // 找到按WidgetNameCompare
    find_if(widgets.begin(), widgets.end(),    // 定义的规则排序时，在w之前
            bind2nd(WidgetNameCompare(),w));   // 的第一个Widget对象
```

如果我们的函数子类并不是从`unary_function`或者`binary_function`继承而来的，那么上面的例子就无法通过编译，因为`not1`和`bind2nd`只能用于可配接的函数对象。

STL函数对象是C++函数的一种抽象和建模形式，而每个C++函数只有一组确定的参数类型和一个返回类型。所以，STL总是假设每个函数子类只有一个`operator()`成员函数，并且其参数和返回类型应该吻合`unary_function`或`binary_function`的模板参数（当然，必须遵循我们讨论过的关于引用和指针类型的规则）。这也就意味着，虽然只要创建一个包含两个`operator()`函数的结构，就可以把WidgetNameCompare和PtrWidgetNameCompare的功能合并到一个函数s子结构（functor struct）中，但最好不要这样做。如果这样做了，那么这样的函数子至多只有一种调用形式是可配接的（取决于`binary_function`接受的模板参数与哪个是一致的）。一个只有一半配接能力的函数子恐怕并不比完全不可配接的函数子强多少。

但有时确实需要函数子类具有多种不同的调用形式（也就意味着放弃了其可配接能力），[第7条](item-07.md)、[第20条](item-20.md)、[第23条](item-23.md)和[第25条](item-25.md)中给出了这种函数子可能出现的一些场合。然而，这样的函数子类是例外，不是标准。配接能力是很重要的，每当你编写函数子类的时候，你都应该坚持让你的函数子类具有可配接能力。
