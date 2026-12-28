# 第25条：熟悉非标准的散列容器。

STL程序员用了STL一段时间后就会想，“`vector`、`list`、`map`，很好，但是怎么没有散列容器呢？”。是的，标准C++库中没有任何散列容器。每个人都认为这是一个遗憾，但是C++标准委员会认为，把它们加入到标准中所需的工作会拖延标准完成的时间。已经有决定要在标准的下一个版本中包含散列容器，但到现在为止，STL中没有散列容器。

然而，如果你喜欢散列表，也不必灰心。你不必将就着过没有散列表的日子，也不必自己写一个散列表。与STL兼容的散列关联容器可以从很多渠道获得，它们甚至有事实上的标准名字：`hash_set`、`hash_multiset`、`hash_map`和`hash_multimap`。

在这些共同的名字的背后，其实现却各不相同。它们的接口不同，它们的能力不同，它们的内部数据结构不同，而且，它们所支持的操作的相对效率也不尽相同。然而，编写出使用散列表的具有相当移植性的代码仍然是可能的，当然，如果散列容器是标准化的，则事情要容易得多。（现在你明白了为什么标准化很重要。）

在已有的几种散列容器的实现中，最常见的两个分别来自于SGI（见[第50条](item-50.md)）和Dinkumware（见附录B），所以在下面的讨论中，我只介绍来自这两个提供商的散列容器实现。STLport（同样，见[第50条](item-50.md)）也提供了散列容器，但是STLport的散列容器是以SGI的散列容器为基础的。所以，在本条款中，你可以假设我所写的关于SGI散列容器的内容对于STLport散列容器也同样适用。

散列容器是关联容器，所以你不应该惊讶它们也像关联容器一样，需要知道存储在容器中的对象的类型、用于这种对象的比较函数，以及用于这些对象的分配子。另外，散列容器也要求指定一个散列函数。这意味着，散列容器的声明应该如下：

```cpp{5}
template<typename T,
         typename HashFunction,
         typename CompareFunction,
         typename Allocator = allocator<T> >
class hash_container;
```

这与SGI的散列容器声明很接近，主要的区别是，SGI为HashFunction和CompareFunction提供了默认类型。SGI的`hash_set`的声明看起来基本上像这样（为简明起见，我把它稍微改变了一下）：

```cpp{2,3}
template<typename T,
         typename HashFunction = hash<T>,
         typename CompareFunction = equal_to<T>,
         typename Allocator = allocator<T> >
class hash_set;
```

SGI的设计中值得注意的一点是使用了`equal_to`作为默认的比较函数。这与标准关联容器的惯例不同，标准关联容器的默认比较函数是`less`。这一设计决策并不仅仅意味着默认比较函数有了变化。SGI的散列容器通过测试两个对象是否相等，而不是是否等价来决定容器中的两个对象是否有相同的值。对于散列容器，这个决定不无道理，因为散列关联容器和与之对应的标准容器（通常是以树为基础的）不同，其元素不是以排序方式存放的。

Dinkumware散列容器的设计采用了一种不同的策略。你仍然可以指定对象类型、散列函数类型、比较函数类型和分配子类型，但是它把默认的散列函数和比较函数放在一个单独的类似于traits（特性）的`hash_compare`类中，并把`hash_compare`作为容器模板的HashingInfo参数的默认实参。（如果你对“traits”类的概念不熟悉，则可以打开一本好的STL参考书，比如Josuttis的The C++Standard Library<sup>[［3］](references.md#ref-3)</sup>，学习一下`char_traits`和`iterator_traits`模板的动机和实现。）

比如，下面是Dinkumware的`hash_set`声明（同样地，为了便于讲解略有修改）：

```cpp{1,2,4}
template<typename T, typename CompareFunction>
class hash_compare;
template<typename T,
         typename HashingInfo = hash_compare<T, less<T> >,
         typename Allocator = allocator<T> >
class hash_set;
```

在这个接口的设计中，最有意思的是HashingInfo的用法。HashingInfo类型中存储了容器的散列函数和比较函数，但同时还含有一些枚举值，用于控制散列表中桶的最小数目，以及容器中元素个数与桶个数的最大允许比率。当超过这个比率时，散列表的桶数目将增加，表中的某些元素要被重新做散列计算。（SGI提供了一些成员函数来实现类似的控制功能，通过它们可以控制散列桶的个数，因此也就控制了表中元素个数与桶个数的比率。）

为便于讲解而做过一些修改之后，`hash_compare`（HashingInfo的默认值）看起来多少有点像这样：

```cpp
template<typename T, typename CompareFunction = less<T> >
class hash_compare {
public:
    enum {
        bucket_size = 4,                 // 元素个数与桶个数的最大比率
        min_buckets = 8                  // 最小的桶数目
    };
    size_t operator()(const T&) const;    // 散列函数
    bool operator()(const T&,             // 比较函数
                    const T&) const;
    ...                                  // 省略了其他细节，包括对
};                                       // CompareFunction的使用
```

重载`operator()`的做法（在这种情况下，同时实现了散列函数和比较函数）是一个策略。你可能意想不到，这种策略会经常使用。基于同样思想的另一个应用，见[第23条](item-23.md)。

Dinkumware的设计方案允许你编写自己的类似于`hash_compare`这样的类（或许你可以从`hash_compare`派生出新的类）。只要你的类定义了`bucket_size`、`min_buckets`、两个`operator()`函数（一个带一个参数，另一个带两个参数），以及我所省去的一些东西，你就可以用它来控制Dinkumware的`hash_set`和`hash_multiset`的配置和行为。对`hash_map`和`hash_multimap`的控制也与此类似。

注意，无论是SGI设计方案，还是Dinkumware设计方案，你都可以让散列实现来决定所有的策略。你可以简单地这样写：

```cpp
hash_set<int> intTable;    // 创建一个int类型的散列集合
```

为了能够通过编译，散列表必须包含整数类型（比如`int`），因为默认的散列函数通常局限于整数类型。（SGI的默认散列函数要更为灵活一些。[第50条](item-50.md)将告诉你从哪里可以找到所有这些细节。）

在内部，SGI和Dinkumware的实现采取了各自不同的方式。SGI使用的是传统的开放式散列策略（open hashing scheme），由指向元素的单向链表的指针数组（桶）构成。Dinkumware同样使用了开放式散列策略，但是它的设计基于一种新型的数据结构，即由指向元素的双向链表的迭代器数组（本质上也是桶）组成，相邻的一对迭代器标识了每个桶中的元素的范围。（其细节请参考Plauger的专栏，专栏的标题与内容一致，是“Hash Tables”<sup>[［16］](references.md#ref-16)</sup>。）

作为这些实现的使用者，你实际上可能会关心的是，SGI的实现把表的元素放在一个单向链表中，而Dinkumware的实现则使用了双向链表。这一区别值得注意，因为它影响到两个实现的迭代器类型。SGI的散列容器提供了前向迭代器（forward `iterator`），所以你失去了做逆向遍历的能力；在SGI的散列表实现中没有rbegin和rend成员函数。Dinkumware的散列容器的迭代器是双向的，所以它们同时提供了前向和逆向的遍历功能。从内存使用的角度来说，SGI的设计比Dinkumware的设计要节省一些。

哪种设计对你的应用最适合呢？我不可能知道，只有你才能决定。本条款没有试图给出足够的信息能让你得出适当的结论。相反，本条款的目的是为了让大家明白，尽管STL本身没有散列容器，但是与STL兼容的散列容器（只是其接口、能力和行为各有不同）却不难得到。对于SGI和STLport的实现，你甚至可以免费获得，因为它们提供免费下载。
