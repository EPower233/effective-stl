# 第33条：对包含指针的容器使用`remove`这一类算法时要特别小心。

假设你现在获得了一些动态分配的`Widget`，其中每一个`Widget`可能已经被验证过了，然后把结果指针存放在一个矢量中：

```cpp
class Widget {
public:
    ...
    bool isCertified() const;        // 该Widget是否已被验证过
    ...
};
vector<Widget*> v;                   // 创建一个vector，并用一些
...                                  // 指向动态分配的Widget对象
v.push_back(new Widget);             // 的指针来填充该vector
...
```

在对v做了一些工作之后，你决定剔除那些没有被验证过的`Widget`，因为你不再需要这些`Widget`了。[第43条](item-43.md)给出了一条警告——应该尽量使用算法而不是编写显式的循环，[第32条](item-32.md)讨论了`remove`和`erase`之间的关系，基于这样的认识，你会很自然地使用`erase`-`remove`习惯用法。在本例的情形中，当然应该使用`remove_if`：

```cpp
v.erase(remove_if(v.begin(), v.end(),                // 删除那些指向
                  not1(mem_fun(&Widget::isCertified))), // 未被验证过的
        v.end());                                    // Widget对象的
                                                     // 指针；关于
                                                     // mem_fun请参
                                                     // 阅第41条
```

突然，你开始担心这里的`erase`调用，因为你隐约记起了[第7条](item-07.md)中关于“删除容器中的指针并不能删除该指针所指的对象”的讨论。这的确值得担心。但对于本例来讲，这种担心为时已晚。在`erase`被调用之前，你很可能已经造成资源泄漏了。担心`erase`调用是正确的，但是你首先要担心的是`remove_if`调用。

假设在调用`remove_if`之前v的布局如下图所示，在图中我已经标出了那些未被验证过的`Widget`。

<div id="fig-zh-item-33-fig-231" class="book-figure">

![删除前指向 Widget 的指针](/figures/effective-stl/zh/fig-231.svg)

</div>

在调用了`remove_if`以后，v往往应该如下图所示（图中也指明了`remove_if`返回的迭代器）。

<div id="fig-zh-item-33-fig-232" class="book-figure">

![remove_if 之后指向 Widget 的指针](/figures/effective-stl/zh/fig-232.svg)

</div>

如果你不能理解为什么会有这种变化，请阅读[第32条](item-32.md)，它详细解释了在调用`remove`（本例中为`remove_if`）时到底发生了什么事情。

资源泄漏的原因应该很明显了。“要被删除”的指针（即指向未被验证的`Widget` B和`Widget` C的指针）已经被那些“不会被删除”的指针覆盖了。没有任何指针再指向`Widget` B和`Widget` C，所以，它们永远不会被删除了，它们所占用的内存和其他资源永远不会被释放。

一旦`remove_if`和`erase`都返回之后，则情形如下：

<div id="fig-zh-item-33-fig-233" class="book-figure">

![erase 之后失去指针的对象 B 和 C](/figures/effective-stl/zh/fig-233.svg)

</div>

这使得资源泄露的情况更加明显，现在你应该明白，当容器中存放的是指向动态分配的对象的指针的时候，应该避免使用`remove`和类似的算法（`remove_if`和unique）。很多情况下，你会发现partition算法（见[第31条](item-31.md)）是个不错的选择。

如果无法避免对这种容器使用`remove`，那么一种可以消除该问题的做法是，在进行`erase`-`remove`习惯用法之前，先把那些指向未被验证过的`Widget`的指针删除并置成空，然后清除该容器中所有的空指针。

```cpp
void delAndNullifyUncertified(Widget*& pWidget)   // 如果*pWidget是一个
{                                                 // 未被验证的Widget，
    if (!pWidget->isCertified()) {                // 则删除该指针，
        delete pWidget;                           // 并把它置成空
        pWidget = 0;
    }
}
for_each(v.begin(), v.end(),                      // 将所有指向未被验证的
         delAndNullifyUncertified);               // Widget对象的指针删除
                                                  // 并置成空
v.erase(remove(v.begin(), v.end(),                // 删除v中的空指针；必须将
               static_cast<Widget*>(0)),          // 0 转换成一个指针，这样C++
        v.end());                                 // 才能正确推断出remove的
                                                  // 第3个参数的类型
```

当然，这种做法的前提是，你不希望该矢量中保留任何空指针。如果你希望它保留空指针的话，你可能只好自己写循环来删除那些满足条件的指针了。当你遍历一个容器并从该容器中删除元素的时候，有一些微妙的细节值得注意，所以，如果你要采取这种办法的话，最好先阅读一下[第9条](item-09.md)的内容。

如果容器中存放的不是普通指针，而是具有引用计数功能的智能指针，那么与`remove`相关的困难就不再存在了。你可以直接使用`erase`-`remove`习惯用法：

```cpp{1,2,3,4,6}
template<typename T>                        // RCSP = “Reference Counting
class RCSP { ... };                         // Smart Pointer”
typedef RCSP<Widget> RCSPW;                 // RCSPW = “RCSP to Widget”
vector<RCSPW> v;                            // 创建一个vector，并将一些智能指针
...                                         // 加入到vector中；这些智能指针指向
v.push_back(RCSPW(new Widget));             // 动态分配的Widget
...
v.erase(remove_if(v.begin(), v.end(),                // 删除那些指向未
                  not1(mem_fun(&Widget::isCertified))), // 被验证的Widget
        v.end());                                    // 的指针；没有资源
                                                     // 泄漏
```

为了使以上的代码能够工作，编译器必须能够把智能指针类型（即`RCSP<Widget>`）隐式地转换为对应的内置指针类型（即`Widget*`）。这是因为，容器中存放的是智能指针，而被调用的成员函数（如`Widget::isCertified`）必须通过内置指针才能进行。如果不存在隐式转换的话，编译器会提出抗议。

如果你的编程工具箱中还没有支持引用计数功能的智能指针模板，那你可以在Boost库中找到一个`shared_ptr`模板。请参阅[第50条](item-50.md)中关于Boost的介绍。

无论你如何处理那些存放动态分配的指针的容器，你总是可以这样来进行：或者通过引用计数的智能指针，或者在调用`remove`类算法之前先手工删除指针并将它们置为空，或者用你自己发明的其他某项技术。本条款的指导原则是一致的：对包含指针的容器使用`remove`类算法时需要特别警惕。如果你不留意这条警告的话，其后果就是资源泄漏。
