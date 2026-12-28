# 第9条：慎重选择删除元素的方法。

假定你有一个标准的STL容器c，它包含`int`类型的整数：

```cpp
Container<int> c;
```

而你想删除c中所有值为1963的元素。令人惊讶的是，完成这一任务的方式随容器类型而异；没有对所有容器类型都适用的方式。

如果你有一个连续内存的容器（`vector`、`deque`或`string`——见[第1条](item-01.md)），那么最好的办法是使用`erase`-`remove`习惯用法（见[第32条](item-32.md)）：

```cpp{1}
c.erase(remove(c.begin(), c.end(), 1963),   // 当c是vector、string或deque
        c.end());                           // 时，erase-remove习惯用法是删除
                                            // 特定值的元素的最好办法
```

对`list`，这一办法同样适用。但正如[第44条](item-44.md)所指出的，`list`的成员函数`remove`更加有效：

```cpp{1}
c.remove(1963);                   // 当c是list时，remove成员函数
                                  // 是删除特定值的元素的最好办法。
```

当c是标准关联容器（例如`set`、`multiset`、`map`或`multimap`）时，使用任何名为`remove`的操作都是完全错误的。这样的容器没有名为`remove`的成员函数，使用`remove`算法可能会覆盖容器的值（见[第32条](item-32.md)），同时可能会破坏容器。（细节请参考[第22条](item-22.md)，那里解释了为什么试图对`map`和`multimap`使用`remove`不能编译，而试图对`set`和`multiset`使用`remove`时可能编译通不过。）

对于关联容器，解决问题的正确方法是调用`erase`：

```cpp{1}
c.erase(1963);                    // 当c是标准关联容器时，erase成员
                                  // 函数是删除特定值元素的最好办法。
```

这样做不仅是正确的，而且是高效的，只需要对数时间开销。（对序列容器的基于`remove`的技术需要线性时间。）而且，关联容器的`erase`成员函数还有另外一个优点，即它是基于等价（equivalence）而不是相等（equality）的，这一区别的重要性将在[第19条](item-19.md)中解释。

现在让我们把问题稍稍改变一下。我们不再从c中删除所有等于特定值的元素，而是删除使下面的判别式（predicate）（见[第39条](item-39.md)）返回`true`的每一个对象：

```cpp
bool badValue(int x);             // 返回x是否为“坏值”
```

对于序列容器（`vector`、`string`、`deque`和`list`），我们把每个对`remove`的调用换成调用`remove_if`就可以了：

```cpp{1,4}
c.erase(remove_if(c.begin(), c.end(),    // 当c是vector、string或deque
                  badValue), c.end());   // 时，这是删除使badValue返回true
                                         // 的对象的最好办法。
c.remove_if(badValue);                   // 当c是list时，这是删除使
                                         // badValue返回true的对象
                                         // 的最好办法。
```

对于标准关联容器，则没有这么直截了当。解决这一问题有两种办法，一种易于编码，另一种则效率更高。简单但效率稍低的办法是，利用`remove_copy_if`把我们需要的值复制到一个新容器中，然后把原来容器的内容和新容器的内容相互交换：

```cpp{4,8}
AssocContainer<int> c;                   // c现在是一个标准关联容器
...
AssocContainer<int> goodValues;          // 保存不被删除的值的临时容器
remove_copy_if(c.begin(), c.end(),       // 把不被删除的值从c复制到
               inserter(goodValues,      // goodValues中
                        goodValues.end()),
               badValue);
c.swap(goodValues);                      // 交换c和goodValues的内容
```

这种办法的缺点是需要复制所有不被删除的元素，而我们可能并不希望付出这么多的复制代价。

我们也可以直接从原始的容器中删除元素，从而降低代价。但是，因为关联容器没有提供类似`remove_if`的成员函数，所以，我们必须写一个循环来遍历c中的元素，并在遍历过程中删除元素。

从概念上讲，任务很简单。实际上，代码也很简单。不幸的是，所能立刻想到的代码很少恰好是能工作的代码。比如，下面是很多程序员首先能想到的：

```cpp
AssocContainer<int> c;
...
for (AssocContainer<int>::iterator i = c.begin();   // 清晰、直接，但有bug的
     i != c.end();                                 // 代码，用来删除使
     ++i) {                                        // badValue返回true的
    if (badValue(*i)) c.erase(i);                  // 元素。别这么做！
}
```

可惜，这会导致不确定的行为。当容器中的一个元素被删除时，指向该元素的所有迭代器都将变得无效。一旦c.`erase`(i)返回，i就成为无效值。对于这个循环，这可是一个坏消息。因为在`erase`返回后，i还要通过for循环的++i部分被递增。

为了避免这个问题，我们要确保在调用`erase`之前，有一个迭代器指向c中的下一个元素。这样做的最简单的办法是，当调用时对i使用后缀递增：

```cpp{5,6,7}
AssocContainer<int> c;
...
for (AssocContainer<int>::iterator i = c.begin();   // for循环的第三部分是
     i != c.end();                                 // 空的，i在下面递增。
     /*什么也不做*/) {
    if (badValue(*i)) c.erase(i++);                // 对坏值，把当前的i传给
    else ++i;                                      // erase，递增i是副作用；
}                                                  // 对好值，则简单地递增i
```

对`erase`的这种调用方式可以工作，因为表达式i++的值是i的旧值，而作为副作用，i被递增。这样，我们把旧的i（未递增过的）传给`erase`，但在`erase`开始执行前我们也递增了i。这正是我们想做的。正如我所说的，这段代码很简单，只不过它不是多数程序员一下子就能想得到的。

让我们再进一步把问题改一下。现在我们不仅要删除使badValue返回`true`的元素，我们还想在每次元素被删除时，都向一个日志（log）文件中写一条信息。

对于关联容器，这非常简单，因为它仅需要对刚才的循环做简单的修改：

```cpp{6,7,9}
ofstream logFile;                                  // 要写入的日志文件
AssocContainer<int> c;
...
for (AssocContainer<int>::iterator i = c.begin();   // 循环条件同上
     i != c.end();) {
    if (badValue(*i)) {
        logFile << "Erasing" << *i << '\n';        // 写日志文件
        c.erase(i++);                              // 删除元素
    }
    else ++i;
}
```

现在给我们带来麻烦的是`vector`、`string`和`deque`。我们不能再使用`erase`-`remove`习惯用法了，因为没办法使`erase`或`remove`向日志文件中写信息。而且我们不能使用刚才为关联容器设计的循环，因为对`vector`、`string`和`deque`，它会导致不确定的行为！记住，对这类容器，调用`erase`不仅会使指向被删除元素的迭代器无效，也会使被删除元素之后的所有迭代器都无效。在我们的例子中，这包括i之后的所有迭代器。采用i++、++i或你所能想象得出的其他形式都无济于事，因为它们都会导致迭代器无效。

对`vector`、`string`和`deque`，我们必须采取不同的策略，尤其要利用`erase`的返回值。返回值正是我们所需要的：一旦`erase`完成，它是指向紧随被删除元素的下一个元素的有效迭代器。或者说，我们可以这样写：

```cpp{1,5}
for (SeqContainer<int>::iterator i = c.begin();
     i != c.end();) {
    if (badValue(*i)) {
        logFile << "Erasing" << *i << '\n';
        i = c.erase(i);                            // 把erase的返回值赋给i，
    }                                              // 使i的值保持有效
    else ++i;
}
```

这工作得很好，但仅对标准序列容器才如此。由于一个值得怀疑的理由（参见[第5条](item-05.md)关于区间删除的说明），对于标准关联容器，`erase`的返回类型是`void`。对于这类容器，你得使用将传给`erase`的迭代器进行后缀递增的技术。（恰好，这种序列和关联容器代码之间的区别又一次证明了为什么试图编写与容器无关的代码是不明智的做法——见[第2条](item-02.md)。）

或许你想知道对`list`应采取何种方式。就遍历和删除来说，你可以把`list`当作`vector`/`string`/`deque`来对待，也可以把它当作关联容器来对待。两种方式对`list`都适用，一般的惯例是对`list`采取和`vector`、`string`和`deque`相同的方式。一个对STL经验丰富的人遇到对`list`采用关联容器的技术做遍历或删除的代码时，会觉得有点古怪。

总结本条款中所讲的，我们有以下结论。

- 要删除容器中有特定值的所有对象：

如果容器是`vector`、`string`或`deque`，则使用`erase`-`remove`习惯用法。

- 如果容器是`list`，则使用`list::remove`。
- 如果容器是一个标准关联容器，则使用它的`erase`成员函数。
- 要删除容器中满足特定判别式（条件）的所有对象：

如果容器是`vector`、`string`或`deque`，则使用`erase`-`remove_if`习惯用法。

如果容器是`list`，则使用`list::remove_if`。

如果容器是一个标准关联容器，则使用`remove_copy_if`和`swap`，或者写一个循环来遍历容器中的元素，记住当把迭代器传给`erase`时，要对它进行后缀递增。

- 要在循环内部做某些（除了删除对象之外的）操作：

如果容器是一个标准序列容器，则写一个循环来遍历容器中的元素，记住每次调用`erase`时，要用它的返回值更新迭代器。

如果容器是一个标准关联容器，则写一个循环来遍历容器中的元素，记住当把迭代器传给`erase`时，要对迭代器做后缀递增。

正如你所看到的，要有效地删除容器中的元素，除了调用`erase`之外还要做很多工作。解决问题的最佳方法取决于你如何识别要删除的对象、存储元素的容器类型，以及当删除时你想做什么（如果需要做点什么的话）。只要你小心，并遵从本条款中所给的建议，你就不会遇到麻烦。如果你不小心，你就要冒风险，就可能会写出低效的或产生不确定行为的代码，而这本来是可以避免的。
