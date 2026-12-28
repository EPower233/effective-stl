# 第24条：当效率至关重要时，请在`map::operator[]`与`map::insert`之间谨慎做出选择。

假定我们有一个`Widget`类，它支持默认构造函数，并根据一个`double`值来构造和赋值：

```cpp
class Widget {
public:
    Widget();
    Widget(double weight);
    Widget& operator=(double weight);
    ...
};
```

现在假定我们要创建一个从`int`到`Widget`的`map`，并想用一组特定的值对该映射表进行初始化。代码本身很简单：

```cpp
map<int, Widget> m;
m[1] = 1.50;
m[2] = 3.67;
m[3] = 10.5;
m[4] = 45.8;
m[5] = 0.0003;
```

事实上，最简单的事情莫过于“对将要发生的事情不闻不问”了。但这可不好，因为将要发生的事情可能对效率有很严重的影响。

`map`的`operator[]`函数与众不同。它与`vector`、`deque`和`string`的`operator[]`函数无关，与用于数组的内置`operator[]`也没有关系。相反，`map::operator[]`的设计目的是为了提供“添加和更新”（add or update）的功能。也就是说，对于

```cpp
map<K, V> m;
```

表达式

```cpp
m[k] = v;
```

检查键k是否已经在`map`中了。如果没有，它就被加入，并以v作为相应的值。如果k已经在映射表中了，则与之关联的值被更新为v。

具体的工作方式是这样的，`operator[]`返回一个引用，它指向与k相关联的值对象。然后v被赋给该引用（`operator[]`返回的那个引用）所指向的对象。如果键k已经有了相关联的值，则该值被更新，这很直截了当，因为`operator[]`可以返回一个指向该已有的值对象的引用。但如果k还没有在映射表中，那就没有`operator[]`可以指向的值对象。在这种情况下，它使用值类型的默认构造函数创建一个新的对象，然后`operator[]`就能返回一个指向该新对象的引用了。

让我们再看一下前面例子的第一部分：

```cpp
map<int, Widget> m;
m[1] = 1.50;
```

表达式m\[1\]是m.`operator[]`（1）的缩写形式，所以这是对`map::operator[]`的调用。该函数必须返回一个指向`Widget`的引用，因为m所映射的值类型是`Widget`。这时，m中什么都没有，所以键1没有对应的值对象。因此，`operator[]`默认构造了一个`Widget`，作为与1相关联的值，然后返回一个指向该`Widget`的引用。最后，这个`Widget`成了赋值的目标；被赋予的值是1.50。

换句话说，语句

```cpp
m[1] = 1.50;
```

在功能上等同于：

```cpp
typedef map<int, Widget> IntWidgetMap;             // typedef是为了
                                                  // 方便而使用的
pair<IntWidgetMap::iterator, bool> result =        // 用键值1和默认构造
    m.insert(IntWidgetMap::value_type(1, Widget())); // 的值对象创建一个新
                                                  // 的map条目；对
                                                  // value_type的解释
                                                  // 见下文
result.first->second = 1.50;                       // 为新构造的值对象
                                                  // 赋值
```

现在应该明白为什么这种方式会降低性能了。我们先默认构造了一个`Widget`，然后立刻赋给它新的值。如果“直接使用我们所需要的值构造一个`Widget`”比“先默认构造一个`Widget`再赋值”效率更高，那么，我们最好把对`operator[]`的使用（包括与之相伴的构造和赋值）换成对`insert`的直接调用：

```cpp{1}
m.insert(IntWidgetMap::value_type(1, 1.50));
```

这里的最终效果和前面的代码相同，只是它通常会节省3个函数调用：一个用于创建默认构造的临时`Widget`对象，一个用于析构该临时对象，另一个是调用`Widget`的赋值操作符。这些函数调用的代价越高，使用`map::insert`代替`map::operator[]`节省的开销就越大。

上面的代码利用了每个标准容器都会提供的`value_type`类型定义。这个类型定义没有什么特殊的，但要记住，对于`map`和`multimap`（以及非标准的容器`hash_map`和`hash_multimap`——见[第25条](item-25.md)），它们所包含的元素的类型总是某一种pair。

我前面已经提到过，`operator[]`的设计目的是为了提供“添加和更新”的功能，现在我们已经知道，当作为“添加”操作时，`insert`比`operator[]`效率更高。当我们做更新操作时，即，当一个等价的键（见[第19条](item-19.md)）已经在映射表中时，形势恰好反过来了。为了看清楚为什么会这样，请看一下做更新操作时我们的选择：

```cpp
m[k] = v;                                   // 使用operator[]把
                                            // k的值更新为v
m.insert(IntWidgetMap::value_type(k, v)).first->second = v;
                                            // 使用insert把k的值
                                            // 更新为v
```

仅仅从语法形式本身来考虑，或许已经会促使你选择`operator[]`了，但现在我们要讲的是效率问题，所以我们将忽略这个因素。

`insert`调用需要一个`IntWidgetMap::value_type`类型的参数（即`pair<int,Widget>`），所以当我们调用`insert`时，我们必须构造和析构一个该类型的对象。这要付出一个pair构造函数和一个pair析构函数的代价。而这又会导致对`Widget`的构造和析构动作，因为`pair<int,Widget>`本身又包含了一个`Widget`对象。而`operator[]`不使用pair对象，所以它不会构造和析构任何pair或`Widget`。

对效率的考虑使我们得出结论：当向映射表中添加元素时，要优先选用`insert`，而不是`operator[]`；而从效率和美学的观点考虑，结论是：当更新已经在映射表中的元素的值时，要优先选择`operator[]`。

最好STL能提供一个函数，它兼具以上两种操作的优点，即在一个语法包内提供高效的添加和更新功能。比如，不难想象类似下面的调用接口：

```cpp{2}
iterator affectedPair =              // 如果k不在map m中，则高效地把
    efficientAddOrUpdate(m, k, v);   // pair(k, v)添加到m中；不然就高效地
                                     // 把与k相关联的值更新为v。返回一个迭代
                                     // 器，指向刚刚添加的或更新的pair
```

尽管STL中没有这样的函数，但是，正如下面的代码所示，自己写一个这样的函数并不太困难。代码中的注释总结了每一行所做的事情，而代码之后的段落又提供了进一步的解释。

```cpp
template<typename MapType,                 // map的类型
         typename KeyArgType,              // KeyArgType和ValueArgType
         typename ValueArgType>            // 为什么是类型参数，请参见下文
typename MapType::iterator
efficientAddOrUpdate(MapType& m,
                     const KeyArgType& k,
                     const ValueArgType& v)
{
    typename MapType::iterator lb =        // 确定k在什么位置或应在什么位置；
        m.lower_bound(k);                  // 此处为何需要“typename”，请参见
                                           // 本书“引言”的“代码例子”部分
    if (lb != m.end() &&                   // 如果lb指向的pair的键与k等价，
        !(m.key_comp()(k, lb->first))) {
        lb->second = v;                    // 则更新pair的值并返回指向该
        return lb;                         // pair的迭代器
    }
    else {
        typedef typename MapType::value_type MVT;
        return m.insert(lb, MVT(k, v));    // 把pair<k, v>添加到m中，并
    }                                      // 返回一个指向该新元素的迭代器
}
```

为了执行有效的添加或更新操作，我们需要确定k的值是否在映射表中；如果在，则它在什么位置；如果不在，则它应该被插入何处。lower bound最适合做这样的工作（见[第45条](item-45.md)），所以我们调用了这个函数。为了确定`lower_bound`是否找到了一个其键值与我们给出的键相同的元素，我们做等价测试（即if条件）的第二部分（见[第19条](item-19.md)），注意要确保使用映射表中正确的比较函数；这个比较函数是`map::key_comp`。等价测试的结果告诉我们应该做添加还是更新。

如果是做更新，则代码非常简单明了。而`insert`的分支则更加有趣一些，因为它使用了“提示”（hint）形式的`insert`。m.`insert`(lb,MVT(k,v))“提示”lb标识了新元素（其键与k等价）的正确插入位置。C++标准保证，如果“提示”是正确的，则插入操作将耗费常数时间，而不是对数时间。在efficientAddOrUpdate中，我们知道lb已经标识了正确的插入位置，所以`insert`调用肯定是常数时间的操作。

关于这一实现，有趣的一点是，KeyArgType和ValueArgType不必是存储在映射表中的类型。只要它们能够转换成存储在映射表中的类型就可以了。另一种选择是去掉类型参数KeyArgType和ValueArgType，而用`MapType::key_type`和`MapType::mapped_type`来代替。然而，如果这样做的话，在函数被调用时可能会导致不必要的类型转换。比如，再看一下本条款的例子中所用的映射表定义：

```cpp
map<int, Widget> m;              // 同前
```

前面说过，`Widget`接受来自`double`的赋值：

```cpp
class Widget {                   // 同前
public:
    ...
    Widget& operator=(double weight);
    ...
};
```

现在考虑对efficientAddOrUpdate的调用：

```cpp
efficientAddOrUpdate(m, 10, 1.5);
```

假设这是一个更新操作，即m已经包含了一个键为10的元素。在这种情况下，上面的模板推断出ValueArgType是`double`，因而函数体直接把1.5作为`double`赋给与键10相关联的`Widget`。这是通过对`Widget::operator`=(`double`)的调用实现的。而如果使用`MapType::mapped_type`作为efficientAddOrUpdate第三个参数的类型，那么，我们已经在调用时把1.5转换成了一个`Widget`，这样我们就为`Widget`的构造（以及随后的析构）付出了代价，而这本来是不必要的。

efficientAddOrUpdate实现中的细节可能很有意思，但更重要的是本条款的要点，那就是，当效率至关重要时，你应该在`map::operator[]`和`map::insert`之间仔细做出选择。如果要更新一个已有的映射表元素，则应该优先选择`operator[]`；但如果要添加一个新的元素，那么最好还是选择`insert`。
