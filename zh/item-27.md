# 第27条：使用`distance`和`advance`将容器的`const_iterator`转换成`iterator`。

[第26条](item-26.md)指出，有些容器类的成员函数仅接受`iterator`作为参数，`const_iterator`不能作为它们的参数。那么，如果你手头有一个`const_iterator`，而你又想在该迭代器所指定的位置上插入一个新的值，那该怎么办呢？你必须得有一种办法可以将`const_iterator`变换成一个`iterator`，而且，你必须想办法显式地做到这一点，因为正如[第26条](item-26.md)所介绍的，从`const_iterator`到`iterator`之间不存在隐式转换。

我知道你在想什么！你在想，“每当无路可走的时候，就举起强制类型转换的大旗！”。在C++的世界里，强制类型转换似乎总是最后的“撒手锏”。老实说，这恐怕算不上什么好主意——真不知道你是从哪儿得来的想法。

让我们看看你想出来的类型转换主意到底怎么样。下面的代码试图把一个`const_iterator`强制转换为`iterator`：

```cpp
typedef deque<int> IntDeque;                  // 类型定义，简化代码
typedef IntDeque::iterator Iter;
typedef IntDeque::const_iterator ConstIter;

ConstIter ci;                                 // ci是一个const_iterator
...
Iter i(ci);                                   // 编译错误！从const_iterator到
                                              // iterator没有隐式转换途径
Iter i(const_cast<Iter>(ci));                 // 仍然是编译错误！不能将
                                              // const_iterator强制转换为iterator
```

这里只是以`deque`为例，但是用其他容器类（`list`、`set`、`multiset`、`map`、`multimap`，甚至[第25条](item-25.md)介绍的散列容器）得到的结果也是一样的。也许在`vector`或`string`类的情形下，强制转换的代码行能够通过编译，但这是非常特殊的情形，我们稍后再考虑。

包含显式类型转换的代码不能通过编译的原因在于，对于这些容器类型，`iterator`和`const_iterator`是完全不同的类。它们之间的关系甚至比`string`和`complex<double>`之间的关系还要远。试图将一种类型转换为另一种类型是毫无意义的，这就是`const_cast`转换被拒绝的原因。`reinterpret_cast`、`static_cast`甚至C语言风格的类型转换也不能胜任。

不过，对于`vector`和`string`容器来说，以上包含`const_cast`的代码也许能够通过编译。因为通常情况下，大多数STL实现都会利用指针作为`vector`和`string`容器的迭代器。对于这样的实现而言，`vector<T>::iterator`和`vector<T>::const_iterator`分别被（通过类型定义）定义为`T*`和`const` `T*`，`string::iterator`和`string::const_iterator`则分别被定义为`char*`和`const` `char*`。因此，对于这样的实现，从`const_iterator`到`iterator`的`const_cast`转换被最终解释成从`const` `T*`到`T*`的转换，因而可以通过编译，而且结果也是正确的。然而，即便在这样的STL实现中，`reverse_iterator`和`const_reverse_iterator`仍然是真正的类，所以你不能直接将`const_reverse_iterator`通过`const_cast`强制转换成`reverse_iterator`。而且，正如[第50条](item-50.md)所指出的，这些STL实现为了便于调试，通常只会在Release模式下才使用指针来表示`vector`和`string`的迭代器。所有这些事实表明，即使对于`vector`和`string`容器，将`const`迭代器强制转换成迭代器也是不可取的，因为这些代码的移植性将是一个问题。

如果你得到了一个`const_iterator`并且可以访问它所在的容器，那么这里有一条安全的、可移植的途径能得到对应的`iterator`[^1]，而且用不着涉及类型系统的强制转换。下面是这种方案的本质，不过，这段代码还需要稍做修改才能通过编译。

```cpp{8}
typedef deque<int> IntDeque;                  // 同前
typedef IntDeque::iterator Iter;
typedef IntDeque::const_iterator ConstIter;
IntDeque d;
ConstIter ci;
...                                           // 使ci指向d
Iter i(d.begin());                            // 使i指向d的起始位置
advance(i, distance(i, ci));                  // 移动i，使它指向ci所指的位置
                                              // （下面说明了为什么需要修改才能编译）
```

这种方法看上去非常简单和直接，也很令人惊奇。为了得到一个与`const_iterator`指向同一位置的`iterator`，首先创建一个新的`iterator`，将它指向容器的起始位置，然后取得`const_iterator`距离容器起始位置的偏移量，并将`iterator`向前移动相同的偏移量即可。这项任务是通过&lt;`iterator`&gt;中声明的两个函数模板来实现的：`distance`用以取得两个迭代器（它们指向同一个容器）之间的距离；`advance`则用于将一个迭代器移动指定的距离。如果i和ci指向同一个容器，则表达式`advance`(i,`distance`(i,ci))会使i和ci指向容器中相同的位置。

好，如果这段代码能够通过编译，那么它就能完成迭代器转换的任务。但它并不能通过编译。为了看清楚这是为什么，先来看`distance`的声明：

```cpp
template<typename InputIterator>
typename iterator_traits<InputIterator>::difference_type
distance(InputIterator first, InputIterator last);
```

不必为长达56个字符的返回类型操心，也不用理会返回类型中的`difference_type`到底是什么。请仔细看看类型参数InputIterator的用法：

```cpp{1,3}
template<typename InputIterator>
typename iterator_traits<InputIterator>::difference_type
distance(InputIterator first, InputIterator last);
```

当编译器看到一个`distance`调用的时候，它必须根据该调用的参数来推断出InputIterator所代表的类型。再来看看前面我说的不能通过编译的代码中的`distance`调用：

```cpp{1}
advance(i, distance(i, ci));     // 移动i，使它指向ci所指的位置
```

i和ci分别是传递给`distance`函数的两个参数。i的类型为Iter，Iter是一个类型定义，代表了`deque<int>::iterator`。对于编译器而言，这意味着`distance`调用中的InputIterator是`deque<int>::iterator`。然而，ci的类型是ConstIter，而ConstIter也是一个类型定义，代表了`deque<int>::const_iterator`，这意味着InputIterator又是`deque<int>::const_iterator`类型。而要让InputIterator同时代表两种不同的类型是不可能的，所以，`distance`调用会失败，通常会产生一条长长的错误消息，可能会告诉你编译器无法推断出InputIterator的类型，也可能不会。

要想让`distance`调用顺利地通过编译，你需要排除这里的二义性。最简单的办法是显式地指明`distance`所使用的类型参数，从而避免让编译器来推断该类型参数。

```cpp{1}
advance(i, distance<ConstIter>(i, ci));   // 将i和ci都当作const_iterator，
                                         // 计算出它们之间的距离，然后将i移动
                                         // 这段距离
```

现在我们知道了如何使用`advance`和`distance`来从`const_iterator`获得`iterator`。但另一个值得认真考虑的问题是，这项技术的效率如何？答案很简单，它的效率取决于你所使用的迭代器。对于随机访问的迭代器（如`vector`、`string`和`deque`产生的迭代器）而言，它是一个常数时间的操作；对于双向迭代器（所有其他标准容器的迭代器，以及某些散列容器实现（见[第25条](item-25.md)）的迭代器）而言，它是一个线性时间的操作。

这种从`const_iterator`获得`iterator`的转换技术可能需要线性时间的代价，并且需要访问`const_iterator`所属的容器，否则可能就无法完成，所以，你或许应该重新审视你的设计：是否真的需要从`const_iterator`到`iterator`的转换呢？实际上，这样的考虑也恰好激发了[第26条](item-26.md)的建议：在使用容器的时候，尽量用`iterator`来代替`const`或reverse型的迭代器。

[^1]: 我曾经发现这里介绍的方法对使用了引用计数的`string`实现可能无效。具体信息可参阅jep在网页`http://www.aristeia.com/BookErrata/estlle-errata.html`上对本书英文原版第121页8/22/01的注释。
