# 第2条：不要试图编写独立于容器类型的代码。

STL是以泛化（generalization）原则为基础的：数组被泛化为“以其包含的对象的类型为参数”的容器；函数被泛化为“以其使用的迭代器的类型为参数”的算法；指针被泛化为“以其指向的对象的类型为参数”的迭代器。

这仅仅是开始。容器类型被泛化为序列和关联容器，类似的容器被赋予相似的功能。标准的连续内存容器（见[第1条](item-01.md)）提供了随机访问迭代器，而标准的基于节点的容器（也参见[第1条](item-01.md)）提供了双向迭代器。序列容器支持`push_front`和／或`push_back`操作，而关联容器则不然。关联容器提供了对数时间的`lower_bound`、`upper_bound`和`equal_range`成员函数，但序列容器却没有提供。

随着这样的泛化的不断进行，你自然也想加入到这场运动中来。这种想法是值得赞赏的。当你编写自己的容器、迭代器和算法时，你当然想这么做。可是，很多程序员却以一种不同的方式做泛化。他们在自己的软件中不是针对某种具体的容器，而是想把容器的概念泛化，这样他们就能使用，比如说`vector`，而仍保留以后将其换成`deque`或`list`的选择——但不必改变使用该容器的代码。也就是说，他们试图编写独立于容器的代码（container-independent code）。这类泛化，尽管出发点是好的，却几乎总是误入歧途。

即便是最热心地倡导独立于容器类型的代码的人也很快会意识到，试图编写对序列容器和关联容器都适用的代码几乎是毫无意义的。很多成员函数仅当其容器为某一种类型时才存在，例如，只有序列容器才支持`push_front`或`push_back`，只有关联容器才支持`count`和`lower_bound`，等等。即使是`insert`和`erase`这样的基本操作，也会随容器类型的不同而表现出不同的原型和语义。比如，当你向序列容器中插入对象时，该对象位于被插入的位置处；而当你向关联容器中插入对象时，容器会按照其排序规则，将该对象移动到适当的位置上。又如，当带有一个迭代器参数的`erase`作用于序列容器时，会返回一个新的迭代器，但当它作用于关联容器时则没有返回值。（[第9条](item-09.md)给出了一个例子，说明这将如何影响你的代码。）

假设你想编写对于大多数通用的序列容器（即`vector`、`deque`和`list`）都适用的代码，那么很显然，你的程序只能使用它们的功能的交集，这意味着你不能使用`reserve`或`capacity`（见[第14条](item-14.md)），因为`deque`和`list`中没有这样的操作。由于`list`的存在，意味着你也要放弃`operator[]`，而且你要把操作限制在双向迭代器的能力范围之内。进一步，这意味着你要放弃那些要求随机访问迭代器的操作，包括`sort`、`stable_sort`、`partial_sort`和`nth_element`（见[第31条](item-31.md)）。

另一方面，为了要支持`vector`，你就不能使用`push_front`和`pop_front`；但是对于`vector`和`deque`而言，splice和成员函数形式的`sort`又是被禁用的。结合以上这些限制条件，最后的这一限制意味着你的“泛化的序列容器”将没有任何形式的`sort`可供使用。

这是显而易见的。如果违背了上述任何限制，那么你的代码对某一种你想使用的容器将无法编译通过。而能够编译通过的代码则更加危险。

这些限制的根源在于，对不同类型的序列容器，使迭代器、指针和引用无效（invalidate）的规则是不同的。要想使你的代码对`vector`、`deque`和`list`都能工作，你必须要假定，对任何一种容器，使迭代器、指针和引用无效的任何操作将在你所使用的容器上使它们无效。所以，你必须假定每个`insert`调用都使所有迭代器、指针和引用无效，因为`deque::insert`使所有迭代器无效。而且，由于不能调用`capacity`，因此`vector::insert`必须保证使所有的指针和引用也无效。（[第1条](item-01.md)说明了`deque`比较独特，它有时候可以使迭代器无效而不必使指针和引用也无效。）类似的推理可得出结论，对`erase`的每次调用都要假定使一切变为无效。

还想听到更多吗？你不能把容器中的数据传递到C接口中，因为只有`vector`支持这一点（见[第16条](item-16.md)）。你不能使用`bool`作为要存储的对象类型来实例化（instantiate）你的容器，因为，如[第18条](item-18.md)所述，`vector<bool>`并不总是表现得像一个`vector`，它实际上并没有存储`bool`类型的对象。你不能假定`list`的常数时间的插入和删除操作，因为`vector`和`deque`进行此类操作耗费的是线性时间。

当所有这些限制都被遵守之后，你的“泛化的序列容器”将不能使用`reserve`、`capacity`、`operator[]`、`push_front`、`pop_front`、splice，以及任何要求随机访问迭代器的操作；每次对该容器执行`insert`和`erase`操作将耗费线性时间，并将所有的迭代器、指针和引用变为无效；该容器内部的布局将和C不兼容，不能存储`bool`类型的数据。这样的容器真的是你想在应用中使用的容器吗？我认为不会是这样的。

如果你没有这么野心勃勃，决定不支持`list`，那么你依然不能使用`reserve`、`capacity`、`push_front`和`pop_front`；你依然要假定对`insert`和`erase`的每次调用都耗费线性时间，并使一切（迭代器、指针和引用）变为无效。你依然失去了和C的布局兼容性；你依然不能存储`bool`类型的数据。

如果你放弃序列容器，转而寻求对于不同的关联容器都能工作的代码，情况并不会好到哪里去。要想编写对于`set`和`map`都适用的代码几乎是不可能的，因为`set`存储单个对象，而`map`存储“一对”对象。即便是编写对于`set`和`multiset`（或`map`和`multimap`）都适用的代码也不是一件容易的事情。以单个值为参数的`insert`成员函数对于`set`/`map`和与之对应的multi类型有不同的返回类型，同时你必须十分小心，不要对容器中同一个值有多少副本做任何假定。如果使用`map`和`multimap`，那么你要避免使用`operator[]`，因为这个成员函数只对`map`存在。

面对现实吧：这么做不值得。不同的容器是不同的，它们有非常明显的优缺点。

它们并不是被设计来交换使用的，你无法掩盖这一点。如果你试图这样做，你只是在碰运气，而这种运气却是碰不到的。

但是，依然可能会有这么一天，你意识到自己所选择的容器类型不是最佳的，所以你想使用另一种容器类型。你已经知道，当改变容器类型时，不仅需要改正编译器诊断出的问题，还要检查使用该容器的所有代码，以便发现按照新类型的性能特点和它使迭代器、指针及引用无效的规则，代码要做出何种改动。如果你想从`vector`转到其他类型，你要确保你不再依赖于`vector`与C的布局兼容性；如果是从其他类型转到`vector`，你要确保你没有用它来存储`bool`类型的数据。

考虑到有时候不可避免地要从一种容器类型转到另一种，你可以使用常规的方式来实现这种转变：使用封装（encapsulation）技术。最简单的方式是通过对容器类型和其迭代器类型使用类型定义（`typedef`）。因此，不要这样写：

```cpp
class Widget { ... };
vector<Widget> vw;
Widget bestWidget;
...                                           // 为bestWidget赋一个值
vector<Widget>::iterator i =                  // 找到一个与bestWidget具
    find(vw.begin(), vw.end(), bestWidget);   // 有同样的值的Widget
```

而要这样写：

```cpp{2,4,7}
class Widget { ... };
typedef vector<Widget> WidgetContainer;
typedef WidgetContainer::iterator WCIterator;
WidgetContainer cw;
Widget bestWidget;
...
WCIterator i = find(cw.begin(), cw.end(), bestWidget);
```

这样就使得改变容器类型要容易得多，尤其当这种改变仅仅是增加一个自定义的分配子时，就显得更为方便。（这一改变不影响使迭代器／指针／引用无效的规则。）

```cpp{2,3,4}
class Widget { ... };
template<typename T>
SpecialAllocator { ... };                     // 为什么要声明成模板？见第10条
typedef vector<Widget, SpecialAllocator<Widget> > WidgetContainer;
typedef WidgetContainer::iterator WCIterator;
WidgetContainer cw;                           // 仍可工作
Widget bestWidget;
...
WCIterator i = find(cw.begin(), cw.end(), bestWidget);  // 仍可工作
```

即使你没有意识到这些类型定义所带来的封装效果，你可能也会很欣赏它们所节省的工作。比如你有对象

```cpp
map<string,
    vector<Widget>::iterator,
    CIStringCompare>                 // CIStringCompare是“不区分大小写的串比较”，
                                     // 见第19条
```

而你想用`const_iterator`来遍历此`map`，你真的想把

```cpp
map<string, vector<Widget>::iterator, CIStringCompare>::const_iterator
```

敲入很多遍吗？当你使用STL有少许经验后，你会发现类型定义可以帮你的忙。

类型定义只不过是其他类型的别名，所以它带来的封装纯粹是词法（lexical）上的。类型定义并不能阻止一个客户去做（或依赖）它们原本无法做到（或依赖）的事情。如果你不想把自己选择的容器暴露给客户（client），就得多费点劲儿。你需要使用类（`class`）。

要想减少在替换容器类型时所需要修改的代码，你可以把容器隐藏到一个类中，并尽量减少那些通过类接口（而使外部）可见的、与容器相关的信息。比如，当你想创建一个顾客列表时，不要直接使用`list`。相反，创建一个CustomerList类，并把`list`隐藏在其私有部分：

```cpp
class CustomerList {
private:
    typedef list<Customer> CustomerContainer;
    typedef CustomerContainer::iterator CCIterator;

    CustomerContainer customers;
public:
    ...                                   // 尽量减少那些通过该接口可见的、
                                          // 并且与list相关的信息
};
```

乍一看来，这显得很傻。毕竟顾客列表也是链表，不是吗？喔，或许是。到后来，你可能发现并不需要像先前预计的那样要频繁地在列表的中间插入或删除顾客，但是你需要快速确定最前面的20％的顾客——这一任务适合用`nth_element`算法完成(见[第31条](item-31.md)）。可是`nth_element`要求随机访问迭代器。对于`list`，它无法工作。在这种情况下，你的顾客“列表”（`list`）最好用`vector`或`deque`来实现。

在考虑这种改变时，你仍需检查CustomerList的每个成员函数和友元（friend），看看它们如何受到影响（根据性能和使迭代器／指针／引用无效的规则，等等）。但如果你在封装CustomerList的实现细节方面做得很好的话，CustomerList的客户所受的影响应该可以减至最小。你无法编写独立于容器类型的代码，但是，它们（指客户代码）可能可以。
