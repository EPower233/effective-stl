# 第31条：了解各种与排序有关的选择。

如何进行排序呢？看看我们有哪些选择。

当大多数程序员需要对一组对象进行排序的时候，首先想到的一个算法是：`sort`。（有些程序员可能会想到qsort，但一旦他们阅读了[第46条](item-46.md)之后，他们应该会放弃以前的念头，不会再想到qsort，而应该是`sort`了。）

嗯，`sort`是一个非常不错的算法，但它也并非在任何场合都是完美无缺的。有时候你并不需要一个完全的排序操作。比如说，如果你有一个存放`Widget`的矢量，而你希望将质量最好的20个`Widget`送给最重要的顾客，那么你只需要排序出前20个最好的`Widget`，其他的`Widget`可以不用排序。在这种情况下，需要的是一种部分排序的功能，而有一个名为`partial_sort`的算法正好可以完成这样的任务：

```cpp{6}
bool qualityCompare(const Widget& lhs, const Widget& rhs)
{
    // 返回lhs的质量是否好于rhs的质量的结果
}
...
partial_sort(widgets.begin(),     // 将质量最好的20个元素
             widgets.begin() + 20, // 顺序放在widgets的前
             widgets.end(),       // 20个位置上
             qualityCompare);
...                               // 使用widgets……
```

在调用了`partial_sort`之后，widgets的前20个位置顺序存放了整个容器中质量最好的20个元素，即widgets\[0\]的质量最佳，widgets\[1\]次之，依此类推。这样你就可以很方便地按照顾客的重要程度送上不同质量的`Widget`，给最重要的顾客送上质量最好的`Widget`，给次重要的顾客送上质量次好的`Widget`，等等。

如果只是要将最好的20个`Widget`送给最重要的20位顾客，而不关心哪个`Widget`送给哪位顾客，那么`partial_sort`就不是最合适的选择了，因为你只需要找到最好的20个`Widget`，这20个`Widget`可以以任意顺序排列。STL中有一个算法可以恰好完成这样的任务，这就是`nth_element`，不过它的名字不太好记。

`nth_element`用于排序一个区间，它使得位置n上的元素正好是全排序情况下的第n个元素（这里的n是由你指定的）。而且，当`nth_element`返回的时候，所有按全排序规则（即`sort`的结果）排在位置n之前的元素也都被排在位置n之前，而所有按全排序规则排在位置n之后的元素则都被排在位置n之后。这段话听起来似乎挺复杂，稍后我将说明为什么必须如此谨慎措辞才能正确描述出`nth_element`的功能，下面首先看一看如何使用`nth_element`来保证最好的20个`Widget`被放到矢量widgets的前部：

```cpp{1}
nth_element(widgets.begin(),      // 将最好的20个元素放在
            widgets.begin() + 19, // widgets的前部，但并不
            widgets.end(),        // 关心它们的具体排列顺序
            qualityCompare);
```

如你所见，对`nth_element`的调用与`partial_sort`基本上完全相同[^1]。在效果上唯一不同之处在于：`partial_sort`对位置1～20中的元素进行了排序，而`nth_element`没有对它们进行排序。然而，这两个算法都将质量最好的20个`Widget`放到了矢量的前部。

这引出了一个重要的问题，那就是：对于同等质量的元素，这些算法会如何处理呢？例如，在上面的例子中，假设有12个一级品（质量最好）和15个二级品（质量次之），于是，质量最好的20个`Widget`应该包括12个一级品和8个二级品。那`partial_sort`和`nth_element`该如何从15个二级品中选出8个来呢？更进一步的问题是，当多个元素具有等价的值的时候，`sort`算法又该如何确定这些元素的排列顺序呢？

`partial_sort`和`nth_element`在排列等价元素的时候，有它们自己的做法，你无法控制它们的行为。（关于两个值“等价”的含义，请参阅[第19条](item-19.md)。）在我们的例子中，当需要从15个二级质量的`Widget`中挑选出8个放到矢量的前20个位置的后8个上的时候，`partial_sort`和`nth_element`会各自选择自己的做法。这并非完全没有道理。因为如果你需要20个最好的`Widget`，但有些`Widget`却一样好时，那么只要你所得到的`Widget`至少和剩下的一样好，你就应该没有什么好抱怨的。

对于完全排序而言，你可以有更多的控制权。有些排序算法是稳定的。在稳定的排序算法中，如果区间中的两个元素有等价的值，那么在排序之后，它们的相对位置不会发生变化。因此，如果在排序之前的widgets矢量中，`Widget` A在`Widget` B之前，并且A和B有同样的质量级别，那么，稳定的排序算法可以保证，在widgets被排序之后，A仍然在B的前面。而非稳定的排序算法并不保证这一点。

`partial_sort`、`nth_element`和`sort`都属于非稳定的排序算法，但是有一个名为`stable_sort`的算法可以提供稳定排序特性，它的名字也暗示了这一点。如果在做排序的时候需要这种稳定性，那么你可能应该使用`stable_sort`。STL中没有与`partial_sort`和`nth_element`功能相同的稳定排序算法。

说到`nth_element`，这个名字怪异的算法具有多种用途。它除了可以用来找到排名在前的n个元素以外，还有其他一些功能。比如，`nth_element`可以用来找到一个区间的中间值，或者找到某个特定百分比上的值：

```cpp{9,17}
vector<Widget>::iterator begin(widgets.begin());   // 两个便捷变量，分别代表
vector<Widget>::iterator end(widgets.end());       // widgets的begin和end
                                                   // 迭代器
vector<Widget>::iterator goalPosition;             // 用于定位感兴趣的元素

// 下面的代码找到具有中间质量级别的Widget
goalPosition = begin + widgets.size() / 2;         // 如果全排序的话，待查找
                                                   // 的Widget应该位于中间
nth_element(begin, goalPosition, end,              // 找到widgets的中间质量值
            qualityCompare);
...                                                // 现在goalPosition所指
                                                   // 的元素具有中间质量
// 下面的代码找到区间中具有75%质量的元素
vector<Widget>::size_type goalOffset =             // 找出如果全排序的话，待查找
    0.25 * widgets.size();                         // 的Widget离起始处有多远

nth_element(begin, begin + goalOffset, end,        // 找到75%处的质量值
            qualityCompare);
...                                                // 现在begin + goalOffset
                                                   // 所指的元素具有75%的质量
```

如果你真的需要将一个区间进行排序，那么`sort`、`stable_sort`和`partial_sort`是非常有用的；如果你需要找到前n个元素，或者找到某个位置上的元素，那么`nth_element`可以满足你的需要。但是，有时候你需要某一种类似于`nth_element`，但又不完全相同的功能。例如，假设你所需要的不是质量最好的20个`Widget`，而是所有的一级品和二级品。当然，你可以先对整个区间进行排序，然后找到第一个质量值比二级还差的元素的位置，于是，从起始处到这个位置之间的元素正是你所需要的。

然而，完全排序意味着需要大量的比较和交换工作，对于上述任务，做这么多工作是不必要的。一种更好的策略是使用partition算法。partition算法可以把所有满足某个特定条件的元素放在区间的前部。例如，为了将所有的二级品以及更好质量的`Widget`放在widgets的前部，我们首先定义一个函数来标识出哪些`Widget`满足要求：

```cpp
bool hasAcceptableQuality(const Widget& w)
{
    // 判断w的质量值是否为2或者更好
}
```

然后，将这个函数传给partition算法：

```cpp
vector<Widget>::iterator goodEnd =      // 将满足hasAcceptableQuality
    partition(widgets.begin(),          // 的所有元素移到前部，然后返回一个
              widgets.end(),            // 迭代器，指向第一个不满足条件
              hasAcceptableQuality);    // 的Widget
```

在partition调用之后，所有的一级品和二级品都被放在了从widgets.`begin()`到goodEnd之间的区间中；其余的低质量`Widget`则被放在从goodEnd到widgets.`end()`之间的区间中。如果对于相同质量级别的`Widget`，保持它们在widgets中的相对位置关系非常重要，那么我们就可以顺理成章地使用`stable_partition`替代partition。

`sort`、`stable_sort`、`partial_sort`和`nth_element`算法都要求随机访问迭代器，所以这些算法只能被应用于`vector`、`string`、`deque`和数组。对标准关联容器中的元素进行排序并没有实际意义，因为这样的容器总是使用比较函数来维护内部元素的有序性。`list`是唯一需要排序却无法使用这些排序算法的容器，为此，`list`特别提供了`sort`成员函数。（有趣的是，`list::sort`执行的是稳定排序。）如果希望对一个`list`进行完全排序，那可以用`sort`成员函数来做到这一点；但是，如果需要对`list`中的对象使用`partial_sort`或者`nth_element`算法的话，你就只能通过间接途径来完成了。一种间接做法是，将`list`中的元素复制到一个提供随机访问迭代器的容器中，然后对该容器执行你所期望的算法；另一种间接做法是，先创建一个`list::iterator`的容器，再对该容器执行相应的算法，然后通过其中的迭代器访问`list`的元素。第三种方法是利用一个包含迭代器的有序容器中的信息，通过反复地调用splice成员函数，将`list`中的元素调整到期望的目标位置。可以看到，你会有很多种选择。

与`sort`、`stable_sort`、`partial_sort`和`nth_element`不同的是，partition和`stable_partition`只要求双向迭代器就能完成工作。所以，对于所有的标准序列容器，你都可以使用partition或者`stable_partition`。

现在我们来总结一下所有这些排序选择：

- 如果需要对`vector`、`string`、`deque`或者数组中的元素执行一次完全排序，那么可以使用`sort`或者`stable_sort`。
- 如果有一个`vector`、`string`、`deque`或者数组，并且只需要对等价性最前面的n个元素进行排序，那么可以使用`partial_sort`。
- 如果有一个`vector`、`string`、`deque`或者数组，并且需要找到第n个位置上的元素，或者，需要找到等价性最前面的n个元素但又不必对这n个元素进行排序，那么，`nth_element`正是你所需要的函数。
- 如果需要将一个标准序列容器中的元素按照是否满足某个特定的条件区分开来，那么，partition和`stable_partition`可能正是你所需要的。
- 如果你的数据在一个`list`中，那么你仍然可以直接调用partition和`stable_partition`算法；你可以用`list::sort`来替代`sort`和`stable_sort`算法。但是，如果你需要获得`partial_sort`或`nth_element`算法的效果，那么，正如前面我所提到的那样，你可以有一些间接的途径来完成这项任务。

除此以外，你可以通过使用标准的关联容器来保证容器中的元素始终保持特定的顺序。你也可以考虑使用标准的非STL容器`priority_queue`，它总是保持其元素的顺序关系。（`priority_queue`往往被认为是STL的一部分，但正如我在“引言”部分所说明的，我对STL容器的定义要求STL容器支持迭代器，而`priority_queue`并不支持迭代器，所以它不能称为STL容器。）

那么，你可能会问“这些算法的性能又怎么样呢？”总的来说，算法所做的工作越多，它需要的时间也越多；稳定的排序算法要比那些忽略稳定性的算法更为耗时。我们可以依照算法的时间、空间效率将本条款中讨论过的算法列出如下，其中消耗资源较少的算法排在前面：

1. `partition`
2. `stable_partition`
3. `nth_element`
4. `partial_sort`
5. `sort`
6. `stable_sort`

我的建议是，对排序算法的选择应该更多地基于你所需要完成的功能，而不是算法的性能。如果你选择的算法恰好能完成你所需要的功能（例如，使用partition而不是`sort`），那么多数情况下，这不仅可以使你的代码更加清晰，而且也是用STL来完成相应功能的最有效途径。

[^1]: 译者注：正如你所见，`partial_sort`和`nth_element`在第2个参数的使用上截然不同：`partial_sort`使用第1个和第2个迭代器参数指明一段需要排序的区间，根据STL中区间的定义，第2个参数应该是目标区间外的第1个元素（如例子中widgets.`begin()`+20实际指向容器中第21个元素）；而`nth_element`则使用第2个参数标识出容器中的某个特定位置（如例子中的widgets.`begin()`+19实际指向容器中的第20个元素）。
