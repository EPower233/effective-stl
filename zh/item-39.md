# 第39条：确保判别式是“纯函数”。

虽然我并不乐于大段地罗列概念术语和名词解释，但这个条款恐怕也只能以此开篇了：

- 一个判别式（predicate）是一个返回值为`bool`类型（或者可以隐式地转换为`bool`类型）的函数。在STL中，判别式有着广泛的用途。标准关联容器的比较函数就是判别式；对于像`find_if`以及各种与排序有关的算法，判别式往往也被作为参数来传递。（关于与排序有关的算法，请参见[第31条](item-31.md)中的介绍。）
- 一个纯函数（pure function）是指返回值仅仅依赖于其参数的函数。例如，假设f是一个纯函数，x和y是两个对象，那么只有当x或者y的值发生变化的时候，f(x,y)的返回值才可能发生变化。

在C++中，纯函数所能访问的数据应该仅局限于参数以及常量（在函数生命期内不会被改变，自然地，这样的常量数据应该被声明为`const`）。如果一个纯函数需要访问那些可能会在两次调用之间发生变化的数据，那么用相同的参数在不同的时刻调用该函数就有可能会得到不同的结果，这将与纯函数的定义相矛盾。

上述两个概念应该已经明确了“确保判别式是‘纯函数’”的意义。但为了更清楚地交待个中缘由，我希望你能原谅我还要引入另外一个概念：

- 判别式类（predicate `class`）是一个函数子类，它的`operator()`函数是一个判别式，也就说是，它的`operator()`返回`true`或者`false`。正如你所料，STL中凡是能接受判别式的地方，就既可以接受一个真正的判别式，也可以接受一个判别式类的对象。

就是这样的。现在我们来学习为什么本条款要提出这样的建议：确保判别式是“纯函数”。

[第38条](item-38.md)中解释了函数对象是按值传递的，所以你应该设计出可被正确复制的函数对象。除此以外，对于用作判别式的函数对象，当它们被复制的时候还有另一个需要特别关注的地方：接受函数子的STL算法可能会先创建函数子的副本，然后存放起来，待以后再使用这些副本，而且，有些STL算法实现也确实利用了这一特性。而这一特性的直接反映就是：要求判别式函数必须是纯函数。

为了深入探究为什么要有这样的要求，我们不妨先看看违反此约束的后果。考虑以下设计拙劣的判别式类，它简单地忽略传入的参数，并在第3次被调用的时候返回`true`，其余的调用均返回`false`：

```cpp
class BadPredicate:                            // 关于基类的信息，
    public unary_function<Widget, bool> {      // 请参阅第40条
public:
    BadPredicate():timesCalled(0) { }          // 将timesCalled初始化为0
    bool operator()(const Widget&)
    {
        return ++timesCalled == 3;
    }
private:
    size_t timesCalled;
};
```

假设我们使用这个判别式来删除`vector<Widget>`中的第3个`Widget`：

```cpp{3,4,5}
vector<Widget> vw;                            // 创建容器，并添加
...                                           // 一些Widget
vw.erase(remove_if(vw.begin(),                // 删除第3个元素，关于
                   vw.end(),                  // 如何使用erase和
                   BadPredicate()),           // remove_if，请参
         vw.end());                           // 阅第32条
```

这段代码看似合理，但是在许多STL实现中，它不仅删除了vw容器中的第3个元素，而且同时还删除了第6个！

了解`remove_if`通常采用的实现方式可能会有助于解释为什么会出现这种情况。当然，`remove_if`并非一定会按如此的方式来实现。

```cpp{2,4,8}
template<typename FwdIterator, typename Predicate>
FwdIterator remove_if(FwdIterator begin, FwdIterator end, Predicate p)
{
    begin = find_if(begin, end, p);
    if (begin == end) return begin;
    else {
        FwdIterator next = begin;
        return remove_copy_if(++next, end, begin, p);
    }
}
```

上述代码的细节在这里并不重要，但是请注意，判别式p首先被传递给`find_if`，然后再传递给`remove_copy_if`。当然，在这两次传递过程中，p都是被按值传递的，也就是说，是被复制到这两个算法中。（从技术上讲，并不一定要这样做，但是在实践中，确实是这样的。细节可参阅[第38条](item-38.md)。）

最初的`remove_if`调用（该调用在前面的客户代码中，即客户希望删除vw中第3个元素的那段代码中）创建了一个匿名的BadPredicate对象，而且该对象内部的timesCalled成员被设置为0。这个对象（在`remove_if`内部该对象即为p）首先被复制到`find_if`中，所以`find_if`也会得到一个BadPredicate对象，而且其内部的timesCalled成员值为0。`find_if`连续“调用”该判别式，直到它返回`true`为止，所以该对象会被连续调用3次。然后从`find_if`返回到`remove_if`。`remove_if`的代码继续执行，最终会调用`remove_copy_if`算法，并且将p的另一份副本作为一个判别式传递给它。但是p的timesCalled成员仍然是0！因为`find_if`从来没有调用过p，它调用的只是p的一份副本。因此，当`remove_copy_if`第3次调用其判别式参数时，它仍然会返回`true`。结果`remove_if`最终会从vw容器中删除两个`Widget`（第3个和第6个），而不仅仅是你所期望的第3个元素。

为了避免在这种语言实现细节上栽跟头，最简单的解决途径就是在判别式类中，将`operator()`函数声明为`const`。这样，如果你还是像刚才那样做的话，编译器不会让你改变任何一个数据成员：

```cpp{4}
class BadPredicate:
    public unary_function<Widget, bool> {
public:
    bool operator()(const Widget&) const
    {
        return ++timesCalled == 3;            // 错误！const成员
    }                                         // 函数不能修改类的
    ...                                       // 成员数据
};
```

因为这种解决问题的方式是如此简单而又直观，以至于我差一点将本条款的标题确定为“确保将判别式类的`operator()`函数声明为`const`”。但是，这样做还远远不够。即使是`const`成员函数，它也可以访问mutable数据成员、非`const`的局部`static`对象、非`const`的类`static`对象、名字空间域中的非`const`对象，以及非`const`的全局对象。一个精心设计的判别式类应该保证其`operator()`函数完全独立于所有这些变量。所以，在判别式类中将`operator()`声明为`const`，这对于判别式的正确行为是必要的，但还不足以完全解决问题。一个行为正常的判别式的`operator()`肯定是`const`的，但是它还有更严格的要求。它还应是一个“纯函数”。

在本条款开始的时候，我提到过，STL中凡是需要判别式函数的地方，就既可以接受一个真正的函数，也可以接受一个判别式类的对象。反之亦然，STL中凡是可以接受一个判别式类对象的地方，也就可以接受一个判别式函数（可能需要通过`ptr_fun`加以修饰——见[第41条](item-41.md)）。现在我们已经理解了判别式类中的`operator()`函数应该是纯函数，所以，这项限制也同样适用于判别式函数。下面展示的函数是前面设计拙劣的函数子类的一个翻版：

```cpp
bool anotherBadPredicate(const Widget&, const Widget&)
{
    static int timesCalled = 0;               // 切记不可如此!!!!
    return ++timesCalled == 3;                // 判别式应该是纯函数，
}                                             // 而纯函数应该没有状态
```

无论你怎么编写自己的判别式，它们都应该是“纯函数”。
