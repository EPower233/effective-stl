# 第7条：如果容器中包含了通过`new`操作创建的指针，切记在容器对象析构前将指针`delete`掉。

STL中的容器相当“聪明”。它们提供了迭代器，以便进行向后和向前的遍历（通过`begin`、`end`、rbegin等）；它们告诉你所包含的元素类型（通过它们的`value_type`类型定义）；在插入和删除的过程中，它们自己进行必要的内存管理；它们报告自己有多少对象，最多能容纳多少对象（分别通过`size`和`max_size`）；当然，当它们自身被析构时，它们自动析构所包含的每个对象。

有了这么“聪明”的容器，许多程序员不再考虑自己做善后清理工作。更糟的是，他们认为，容器会考虑为他们做这些事情。很多情况下，他们是对的。但当容器包含的是通过`new`的方式而分配的指针时，他们这么想就不正确了。没错，指针容器在自己被析构时会析构所包含的每个元素，但指针的“析构函数”不做任何事情！它当然也不会调用`delete`。

结果，下面的代码直接导致资源泄漏：

```cpp
void doSomething()
{
    vector<Widget*> vwp;
    for (int i = 0; i < SOME_MAGIC_NUMBER; ++i)
        vwp.push_back(new Widget);
    ...                                         // 使用vwp
}                                               // 在这里发生了Widget的泄漏
```

当vwp的作用域结束时，它的元素全部被析构，但这并没有改变通过`new`创建的对象没有被删除这一事实。删除这些对象是你的责任，不是`vector`的责任。这是`vector`的特性。只有你才知道这些指针是否应该被释放。

通常，你希望它们会被删除。如果是这样，做法非常简单：

```cpp{5,6,7,8}
void doSomething()
{
    vector<Widget*> vwp;
    ...                                          // 同上
    for (vector<Widget*>::iterator i = vwp.begin();
         i != vwp.end();
         ++i)
        delete *i;
}
```

这样做能行，但只是在你对“能行”不那么挑剔时。一个问题是，新的for循环做的事情和`for_each`相同，但不如使用`for_each`看起来那么清楚（见[第43条](item-43.md)）。另一个问题是，这段代码不是异常安全的。如果在向vwp中填充指针和从中删除指针的两个过程中间有异常抛出的话，同样会有资源泄漏。幸运的是，这两个问题都可以克服。

为了把类似`for_each`的循环变成真的使用`for_each`，你需要把`delete`变成一个函数对象。这就像孩子们的游戏一样简单，假设你有一个喜欢玩STL的小孩：

```cpp
template<typename T>
struct DeleteObject :
    public unary_function<const T*, void> {    // 第40条解释了为什么有这个继承
    void operator()(const T* ptr) const
    {
        delete ptr;
    }
};
```

那么现在你可以这样做：

```cpp{4}
void doSomething()
{
    ...                                           // 同上
    for_each(vwp.begin(), vwp.end(), DeleteObject<Widget>());
}
```

不幸的是，你得指明DeleteObject要删除的对象类型（在这里是`Widget`）。这很烦人。vwp是`vector<Widget*>`，DeleteObject当然是要删除`Widget*`类型的指针。这种多余不仅仅是烦人，它还可能导致很难追踪的错误。例如，假设有人很不明智地决定从`string`继承：

```cpp
class SpecialString : public string { ... };
```

这样做从开始就很危险，因为同标准的STL容器一样，`string`没有虚析构函数，而从没有虚析构函数的类进行公有继承是C++的一项重要禁忌。（细节可参阅任何一本好的C++书籍。在Effective C++中，可参考第14条。）可是有些人仍然这样做。让我们看看下面的代码会怎么样：

```cpp
void doSomething()
{
    deque<SpecialString*> dssp;
    ...
    for_each(dssp.begin(), dssp.end(),     // 不确定的行为！通过基类的指针删除派生
             DeleteObject<string>());      // 类对象，而基类又没有虚析构函数
}
```

请注意dssp是怎样被声明为包含`SpecialString*`指针的，而`for_each`循环的作者却告诉DeleteObject去删除`string*`指针。很容易理解这一错误是如何产生的。`SpecialString`无疑和`string`表现得很相像，所以可以原谅使用它的人偶尔会忘记自己是在使用`SpecialString`而不是`string`。

通过让编译器推断出传给`DeleteObject::operator()`的指针的类型，我们可以消除这个错误（同时也减少了DeleteObject的使用者的击键次数）。我们所要做的只是把模板化从DeleteObject移到它的`operator()`中：

```cpp{2}
struct DeleteObject {                    // 从这里去掉了模板化和基类
    template<typename T>                 // 在这里加入模板化
    void operator()(const T* ptr) const
    {
        delete ptr;
    }
};
```

编译器知道传给`DeleteObject::operator()`的指针类型，这样我们就使其自动实例化了`operator()`，其参数正好是指针的类型。这种类型推断的缺点是我们舍弃了使DeleteObject可配接（adaptable）的能力（见[第40条](item-40.md)）。考虑到DeleteObject的设计初衷（用于`for_each`)，很难想象这是一个问题。

有了新版本的DeleteObject之后，使用`SpecialString`的代码看起来是这样的：

```cpp{5}
void doSomething()
{
    deque<SpecialString*> dssp;
    for_each(dssp.begin(), dssp.end(),
             DeleteObject());              // 哈！确定的行为。
}
```

直接而类型安全，这正是我们所希望的方式。

但它仍然不是异常安全的。如果在`SpecialString`已经被创建而对`for_each`的调用还没有开始时有异常被抛出，则会有资源泄漏发生。可以用多种方式来解决这一问题，但最简单的方式可能是用智能指针容器代替指针容器，这里的智能指针通常是指被引用计数的指针。（如果你对智能指针的概念不熟悉，那么你可以在任何一本中级或高级C++书籍中找到有关叙述。在More Effective C++<sup>[［2］](references.md#ref-2)</sup>中，相关材料在第28条中。）

STL本身并没有引用计数形式的智能指针，而写一个正确的——在任何情况下都能工作的——智能指针则相当复杂，除非是万不得已，你不会希望这么做。我在1996年发布了More Effective C++<sup>[［2］](references.md#ref-2)</sup>中引用计数形式的智能指针的代码，尽管它是建立在已有的智能指针实现的基础上，而且在发布前，也提交给有经验的开发人员进行了广泛的审阅，但几年来仍有一系列的故障报告。有很多微妙的情况可以导致引用计数形式的智能指针失败。（细节可参考More Effective C++的勘误表<sup>[［28］](references.md#ref-28)</sup>。）

幸运的是，你几乎不需要写你自己的版本，因为已经被验证过的实现并不难找到。一个这样的智能指针是Boost库中的`shared_ptr`（见[第50条](item-50.md)）。使用Boost的`shared_ptr`，本条款最初的例子可改写为：

```cpp{3,5,7}
void doSomething()
{
    typedef boost::shared_ptr<Widget> SPW;  // SPW=“指向Widget的
                                            // shared_ptr”
    vector<SPW> vwp;
    for (int i = 0; i < SOME_MAGIC_NUMBER; ++i)
        vwp.push_back(SPW(new Widget));     // 从Widget*创建SPW，然后
                                            // 对它进行一次push_back
    ...                                     // 使用vwp
}   // 这里不会有Widget泄漏，即使在上面的代码中有异常被抛出
```

永远都不要错误地认为：你可以通过创建`auto_ptr`的容器使指针被自动删除。这个想法很可怕，也很危险。我将在[第8条](item-08.md)中解释为什么你应该避免这样做。

你所要记住的是：STL容器很智能，但没有智能到知道是否该删除自己所包含的指针的程度。当你使用指针的容器，而其中的指针应该被删除时，为了避免资源泄漏，你必须或者用引用计数形式的智能指针对象（比如Boost的`shared_ptr`）代替指针，或者当容器被析构时手工删除其中的每个指针。

最后，可能你会想到，既然像DeleteObject这样的结构能使指针容器（其中的指针指向有效的对象）避免资源泄漏更加容易，那么，创建一个类似的DeleteArray结构，对于元素为指向数组的指针的容器，使它们避免资源泄漏也应该是可能的。这当然是可能的，但是否可取则是另一回事。[第13条](item-13.md)解释了为什么动态分配的数组几乎总是不如`vector`和`string`对象。所以在坐下来写DeleteArray前，先看看[第13条](item-13.md)。或许你会发现你永远也不会用到DeleteArray结构。
