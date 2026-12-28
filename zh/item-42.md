# 第42条：确保`less<T>`与`operator<`具有相同的语义。

假设所有了解`Widget`的人都知道，`Widget`包含了一个重量值和一个最大速度值：

```cpp
class Widget {
public:
    ...
    size_t weight() const;
    size_t maxSpeed() const;
    ...
};
```

通常情况下，按重量对`Widget`进行排序是最自然的方式。`Widget`的`operator<`反映了这一点：

```cpp
bool operator<(const Widget& lhs, const Widget& rhs)
{
    return lhs.weight() < rhs.weight();
}
```

但是在某种特殊情况下，我们需要创建一个按照最大速度进行排序的`multiset<Widget>`容器。我们知道，`multiset<Widget>`的默认比较函数是`less<Widget>`，而`less<Widget>`在默认情况下会调用`operator<`来完成它自己的工作。既然这样，为了让`multiset<Widget>`按最大速度进行排序，一种显而易见的实现方式是：特化`less<Widget>`，切断`less<Widget>`和`operator<`之间的关系，让它只考虑`Widget`的最大速度：

```cpp
template<>                                      // 这是std::less针对Widget
struct std::less<Widget>:                       // 的特化版本；
    public                                      // 这也是一种很不好的做法
    std::binary_function<Widget,
                         Widget,                // 关于基类binary_function
                         bool> {                // 的信息，请参阅第40条
    bool operator()(const Widget& lhs, const Widget& rhs) const
    {
        return lhs.maxSpeed() < rhs.maxSpeed();
    }
};
```

这段代码看上去非常不妥，而且也确实有些问题。但是，相对于你所考虑的理由而言，也许它是合理的。这段代码可以通过编译，你会感到惊讶吗？许多程序员指出，这段代码并不仅仅是一个模板的特化而已，它特化的是一个位于std名字空间中的模板！“std名字空间不是应该保留给标准库使用而非程序员该触及的吗？”他们会这样问。“难道编译器不应该拒绝这种篡改C++标准库的做法吗？”他们会感到疑惑。

作为一般性的规则，对std名字空间的组件进行修改确实是被禁止的（通常这样做将会导致未定义的行为）。但是在某些特定的情况下，有些对std名字空间的修补工作仍然是允许的，特别是，程序员可以针对用户定义的类型，特化std中的模板。大多数情况下你应该有比特化std模板更好的选择，但是在偶尔的情形下，这样做也是合理的。例如，智能指针类的作者通常希望他们的类能够像C++内置指针一样进行排序，所以，针对智能指针类的`std::less`特化版本并不少见。例如，下面的例子就是在[第7条](item-07.md)和[第50条](item-50.md)中提到的Boost库的智能指针`shared_ptr`的部分实现：

```cpp
namespace std{
    template<typename T>                            // 针对boost::shared_
    struct less<boost::shared_ptr<T> >:             // ptr<T>的std::less特
        public                                      // 化(boost是名字空间)
        binary_function<boost::shared_ptr<T>,
                        boost::shared_ptr<T>,       // 这是一个很常用的基类
                        bool>{                      // （见第40条）
        bool operator()(const boost::shared_ptr<T>& a,
                        const boost::shared_ptr<T>& b) const
        {
            return less<T*>()(a.get(), b.get());    // shared_ptr::get返回
        }                                           // shared_ptr对象的内置
    };                                              // 指针
}
```

这没有什么不合理的，也不值得惊讶，因为上面的`less`特化只是确保智能指针的排序行为与它们的内置指针的排序行为相同。然而，前面提到的针对`Widget`而特化`std::less`的做法却未必是个合理的选择。

C++允许程序员做出一些合理的假设，比如说，他们可以假设，复制构造函数总是完成复制的任务。（正如[第8条](item-08.md)所述，若不遵从这种约定将会导致怪异的行为。）他们可以假设，取一个对象的地址总是会得到一个指向该对象的指针。（[第18条](item-18.md)中提到了违反这种约定的后果。）他们可以假设，像`bind1st`和`not2`这样的配接器可以被应用到函数对象上。（[第40条](item-40.md)解释了如果不是这样的话会有什么样的后果。）他们可以假设，`operator`+用于完成加法运算（`string`除外，但是用“+”来表达字符串的拼接操作已经有很长的历史了），`operator`-用于减法运算，operato==用于比较两个对象。而且，他们可以假设使用`less`总是等价于使用`operator<`。

`operator<`不仅仅是`less`的默认实现方式，它也是程序员期望`less`所做的事情。让`less`不调用`operator<`而去做别的事情，这会无端地违背程序员的意愿，这与“少带给人惊奇”的原则（the principle of least astonishment）完全背道而驰。这是很不好的，你应该尽量避免这样做。

而且，我们也没有理由这样做。在STL中，凡是使用了`less`的地方你都可以指定另外一个不同的比较类型。回到本条款开始时那个按照最大速度对`multiset<Widget>`容器进行排序的例子上来，你只需创建一个函数子类（它的名字叫什么都无所谓，只要不是`less`就行），然后让这个函数子类完成你所期望的比较操作：

```cpp
struct MaxSpeedCompare:
    public binary_function<Widget, Widget, bool> {
    bool operator()(const Widget& lhs, const Widget& rhs) const
    {
        return lhs.maxSpeed() < rhs.maxSpeed();
    }
};
```

为了创建我们的`multiset`，我们使用MaxSpeedCompare作为比较类型，这样就避免了使用默认的比较类型（这里的默认比较类型是`less<Widget>`）：

```cpp
multiset<Widget, MaxSpeedCompare> widgets;
```

这行代码正好表达了我们的期望，它创建了一个存放`Widget`的`multiset`容器，其排序规则由函数子类MaxSpeedCompare来定义。

相比之下，下面的代码：

```cpp
multiset<Widget> widgets;
```

只是说明了widgets是一个采用默认排序方式的、存放`Widget`对象的`multiset`容器。从技术上讲，这意味着它使用`less<Widget>`进行排序，但事实上所有人都会假设它是通过`operator<`来排序的。

应该尽量避免修改`less`的行为，因为这样做很可能会误导其他的程序员。如果你使用了`less`，无论是显式地或是隐式地，你都需要确保它与`operator<`具有相同的意义。如果你希望以一种特殊的方式来排序对象，那么最好创建一个特殊的函数子类，它的名字不能是`less`。这样做其实是很简单的。
