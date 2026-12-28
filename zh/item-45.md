# 第45条：正确区分`count`、`find`、`binary_search`、`lower_bound`、`upper_bound`和`equal_range`。

假设你有一个容器，或者有一对迭代器标识了一个区间，现在你希望在容器或者区间中查找一些信息，这样的查找工作应该如何进行呢？你的选择往往是：`count`、`count_if`、`find`、`find_if`、`binary_search`、`lower_bound`、`upper_bound`以及`equal_range`。你究竟该如何选择呢？

其实很容易，你的目标是快速和简单。所以，你希望越快速越简单越好。

现在，我们假定你有了一对迭代器，它们指定了一个被搜索的区间。稍后我们再来考虑在一个容器中进行搜索的情形。

在选择具体的查找策略时，由迭代器指定的区间是否是排序的，这是一个至关重要的决定条件。如果区间是排序的，那么通过`binary_search`、`lower_bound`、`upper_bound`和`equal_range`，你可以获得更快的查找速度（通常是对数时间的效率——见[第34条](item-34.md)）。如果迭代器并没有指定一个排序的区间，那么你的选择范围将局限于`count`、`count_if`、`find`以及`find_if`，而这些算法仅能提供线性时间的效率。在接下来的讨论中，我将忽略`count_if`和`find_if`形式的算法，同样也会忽略`binary_search`、`lower_bound`、`upper_bound`以及`equeal_range`的带有判别式的版本，这是因为，无论你是依赖于默认的搜索判别式，还是自己指定判别式，这都不会影响你选择查找算法的决定。

如果有一个未排序的区间，那么你的选择是`count`或`find`。由于它们回答的问题有些不同，所以值得更仔细地看一看这两个算法。`count`回答的问题是“区间中是否存在某个特定的值？如果存在的话，有多少个副本？”而`find`回答的问题则是“区间中有这样的值吗？如果有的话，它在哪里？”

假设你仅仅想知道一个`list`容器中是否存在某个特定的`Widget`对象值w。如果使用`count`，则代码如下：

```cpp{4}
list<Widget> lw;                                    // list容器
Widget w;                                           // 特定的Widget值
...
if (count(lw.begin(), lw.end(), w)) {
    ...                                             // w在lw中
} else {
    ...                                             // w不在lw中
}
```

这段代码演示了一种很常见的习惯用法：将`count`用作存在性测试。`count`返回零或者一个正整数；在C++中，非零值被转换为`true`，而零被转换为`false`，这是上面代码保证正确性的基础。为了更加明确地表明你的意图，你可以这样改写以上的语句：

```cpp{1}
if (count(lw.begin(), lw.end(), w) != 0) ...
```

有些程序员习惯于用这种方式来编写代码，但是，就像先前的那段代码那样，依赖于隐式转换的做法也是很常见的。

与上面的做法相比，使用`find`的做法要稍微复杂一些，因为你必须测试`find`的返回值是否等于链表的`end`迭代器：

```cpp{1}
if (find(lw.begin(), lw.end(), w) != lw.end()) {
    ...
} else {
    ...
}
```

从存在性测试的角度来看，`count`的习惯用法相对要容易编码一些。但同时，在搜索成功的情况下，它的效率要差一些，因为`find`找到第一个匹配结果后马上就返回了，而`count`必须到达区间的末尾，以便找到所有的匹配。对于大多数程序员来说，`find`在效率上的优势足以弥补它稍嫌复杂的用法。

通常，仅仅知道一个值是否在某个区间中还是不够的。相反，你会希望知道区间中第一个具有该值的对象。比如，你可能想打印这个对象，或者你想在它之前插入某些对象，或者你想删除它（关于在遍历过程中删除对象所需要注意的地方，请参阅[第9条](item-09.md)）。当你不仅仅想知道一个值是否存在，而且也想知道哪一个（或哪一些）对象具有这样的值的时候，你需要`find`：

```cpp{1,2}
list<Widget>::iterator i = find(lw.begin(), lw.end(), w);
if (i != lw.end()) {
    ...                                  // 找到了，i指向第一个满足条件的对象
} else {
    ...                                  // 没有找到
}
```

对于已经排过序的区间，你还有其他的选择途径，而且你肯定会愿意使用那些方法。`count`和`find`以线性时间运行，而对于排序的区间，查找算法（`binary_search`、`lower_bound`、`upper_bound`和`equal_range`）以对数时间运行。

从未排序的区间到排序区间的转变也带来了另一种变化：前者利用相等性来决定两个值是否相同，而后者使用等价性作为判断依据。[第19条](item-19.md)讨论了相等和等价的问题，这里就不重复了。我想说明的是，`count`和`find`使用相等性进行搜索，而`binary_search`、`lower_bound`、`upper_bound`和`equal_range`则使用了等价性。

要想测试一个排序区间中是否存在某一个特定的值，你可以使用`binary_search`。与标准C/C++函数库中的bsearch不同的是，`binary_search`仅仅返回一个`bool`值：是否找到了特定的值。`binary_search`只回答“是否存在”的问题，它的答案不是“是”就是“否”。如果你需要更多的信息，那你就必须使用其他算法。

下面是一个`binary_search`的例子，它被应用在一个排序的矢量上。（关于排序矢量的优势，请参阅[第23条](item-23.md)。）

```cpp{6}
vector<Widget> vw;                       // 创建vector，并加入数据
...
sort(vw.begin(), vw.end());              // 对vector进行排序
Widget w;                                // 待查找的值
...
if (binary_search(vw.begin(), vw.end(), w)) {
    ...                                  // w在vw中
} else {
    ...                                  // w不在vw中
}
```

如果你有一个排序的区间，而你的问题是：“这个值在区间中吗？如果在，那它在哪里？”那么你需要使用`equal_range`，但你可能认为你需要`lower_bound`。我们稍后再讨论`equal_range`，现在先来看一看如何用`lower_bound`来定位区间中的对象。

当使用`lower_bound`来查找某个特定值的时候，它会返回一个迭代器，该迭代器要么指向该值的第一份副本（如果找到了的话），要么指向一个适合于插入该值的位置（如果没有找到的话）。因此，`lower_bound`回答的是这样的问题：“这个值在区间中吗？如果在，它的第一份副本在哪里？如果不在，它该往哪里插入？”与`find`一样的是，你必须测试`lower_bound`的结果，以便判断它是否指向你要找的值。与`find`不一样的是，你不能用`end`迭代器来测试`lower_bound`的返回值。相反，你必须测试`lower_bound`所标识的对象，以便判断该对象是否具有你想要找的值。

许多程序员会按如下方式来使用`lower_bound`：

```cpp{1,2}
vector<Widget>::iterator i = lower_bound(vw.begin(), vw.end(), w);
if (i != vw.end() && *i == w) {          // 确保i指向一个对象；并且确保该
                                         // 对象有正确的值；这里有一个错误！
    ...                                  // 找到了该值，i指向第一个具有
                                         // 该值的对象
} else {
    ...                                  // 没有找到
}
```

以上代码在大多数情况下都能正常工作，但是它并不完全正确。再看一下if语句中用以确定是否找到了期望的值的测试条件：

```cpp{1}
if (i != vw.end() && *i == w) ...
```

这是一个相等性测试，但`lower_bound`是用等价性来搜索的。在大多数情况下，等价性测试和相等性测试的结果是相同的，但是[第19条](item-19.md)说明了相等性和等价性不相同的情形也是不难发现的。在这样的情况下，上述代码是错误的。

所以，正确的做法是，必须检查`lower_bound`返回的迭代器所指的对象是否等价于你要查找的值。你可以手工实现这一点（[第19条](item-19.md)向你显示了其做法，[第24条](item-24.md)有一个例子说明了什么时候值得这样做），但是这样做有一点点风险，因为你必须保证使用与`lower_bound`相同的比较函数。一般来说，它可能是任意一个函数（或函数对象）。如果你给`lower_bound`传递了一个比较函数，那么你必须确保在手工编写的等价性测试代码中也使用同样的比较函数。这意味着如果你改变了传给`lower_bound`的比较函数，那么必须同时也要修改等价性检查的代码。使比较函数保持同步并不是什么尖端科技，但这是需要你时刻记住的事情，我怀疑你已经有了足够多需要时刻记住的东西了。

有一种更容易的办法：使用`equal_range`。`equal_range`返回一对迭代器：第一个迭代器等于`lower_bound`返回的迭代器，第二个迭代器等于`upper_bound`返回的迭代器（即指向该区间中与所查找的值等价的最后一个元素的下一个位置）。所以，`equal_range`返回的这一对迭代器标识了一个子区间，其中的值与你所查找的值等价。这个算法的名字很贴切吧，是不是？（当然，用`equivalent_range`可能更好，但是`equal_range`还是很不错的。）

关于`equal_range`的返回值有两个需要注意的地方。第一，如果返回的两个迭代器相同，则说明查找所得的对象区间为空；即没有找到这样的值。这对于使用`equal_range`来回答“是否存在这样的值”是非常关键的。你可以这样来使用`equal_range`：

```cpp{6,7}
vector<Widget> vw;
...
sort(vw.begin(), vw.end());
typedef vector<Widget>::iterator VWIter;     // 用类型定义提供方便
typedef pair<VWIter, VWIter> VWIterPair;
VWIterPair p = equal_range(vw.begin(), vw.end(), w);
if (p.first != p.second) {                  // 如果equal_range返回非空区间……
    ...                                     // 找到了特定值，p.first指向第一个
                                            // 与w等价的对象，p.second指向最
                                            // 后一个与w等价的对象的下一个位置
} else {
    ...                                     // 没有找到特定值，p.first和
                                            // p.second都指向w的插入位置
}
```

这段代码只使用了等价性，所以它总是正确的。

第二个需要注意的地方是，`equal_range`返回的迭代器之间的距离与这个区间中的对象数目是相等的，也就是原始区间中与被查找的值等价的对象数目。所以，对于排序区间而言，`equal_range`不仅完成了`find`的工作，同时也代替了`count`。例如，如果要在vw中找到与w等价的`Widget`对象的位置，并打印出有多少个这样的对象，则你可以这样做：

```cpp{2}
VWIterPair p = equal_range(vw.begin(), vw.end(), w);
cout << "There are" << distance(p.first, p.second)
     << "elements in vw equivalent to w.";
```

到目前为止，我们的讨论总是假设我们要在一个区间中查找某一个特定的值，但有时我们对于找到区间中的某一个位置更感兴趣。例如，假设我们有一个Timestamp类和一个存放Timestamp的`vector`，并且这个`vector`已经排过序，其中老的时间戳排在前面：

```cpp
class Timestamp { ... };
bool operator<(const Timestamp& lhs,       // 判断lhs是否在rhs之前
               const Timestamp& rhs);
vector<Timestamp> vt;                     // 创建vector
...                                       // 填充数据
sort(vt.begin(), vt.end());               // 按时间先后排序
```

现在假设有一个特殊的时间戳，ageLimit，我们希望从vt中删除所有在ageLimit之前的Timestamp对象。在这种情况下，我们并不想找到该区间中与ageLimit等价的Timestamp对象，因为该区间中可能根本就没有与它等价的对象。我们其实是想在vt中找到一个位置：第一个不比ageLimit老的对象的位置。这是非常容易做到的，因为`lower_bound`会给我们一个精确的答案：

```cpp{3}
Timestamp ageLimit;
...
vt.erase(vt.begin(), lower_bound(vt.begin(),   // 从vt中删除所有
                                 vt.end(),     // 在ageLimit之前
                                 ageLimit));   // 的对象
```

现在假设我们的需求有了一点变化，我们希望删除那些至少与ageLimit一样老的对象，为此，我们需要找到区间中第一个比ageLimit还年轻的对象的位置。这简直就是为`upper_bound`量身定制的工作：

```cpp{1}
vt.erase(vt.begin(), upper_bound(vt.begin(),   // 从vt中删除所有
                                 vt.end(),     // 在ageLimit之前或者
                                 ageLimit));   // 与ageLimit等价的对象
```

如果想在一个排序区间中插入一些对象，并且希望等价的对象仍然保持它们在插入时的顺序，那么`upper_bound`也会非常有用。例如，我们有一个Person对象的排序`list`，其中的对象按照名字排序：

```cpp
class Person {
public:
    ...
    const string& name() const;
    ...
};

struct PersonNameLess:
    public binary_function<Person, Person, bool> {  // 见第40条
    bool operator()(const Person& lhs, const Person& rhs) const
    {
        return lhs.name() < rhs.name();
    }
};

list<Person> lp;
...
lp.sort(PersonNameLess());                         // 用PersonNameLess对lp排序
```

为了让链表保持我们所期望的顺序（按名字排序，如果有名字等价，则按照插入顺序排列），我们可以用`upper_bound`来指定插入位置：

```cpp{3}
Person newPerson;
...
lp.insert(upper_bound(lp.begin(),         // 把newPerson插入到lp中，
                      lp.end(),           // 排在最后一个在newPerson
                      newPerson,          // 之前或者与newPerson等价
                      PersonNameLess()),  // 的对象之后
          newPerson);
```

这段代码执行正确而且非常方便，但是这并不意味着在`list`中使用`upper_bound`来找到插入位置只需要对数时间的开销。不是这样的！我在[第34条](item-34.md)中解释了原因。因为我们在操作一个`list`，所以，尽管它只执行了对数次数的比较操作，但查找过程仍需要线性时间。

到现在为止，我们只考虑了用一对迭代器来指明查找区间的情形。通常情况下，你拥有的是一个容器，而不是一个区间。在这种情况下，你必须区分它是序列容器还是关联容器。对于标准的序列容器（`vector`、`string`、`deque`和`list`），你可以按照本条款中给出的建议，用容器的`begin`和`end`迭代器来指明区间。

但对于标准关联容器（`set`、`multiset`、`map`和`multimap`）情形就不同了，因为它们提供了一些用于查找的成员函数，而且这些成员函数往往比STL算法还要好。[第44条](item-44.md)详细说明了为什么它们比STL算法更好，简而言之，这是因为它们速度更快，而且行为方式更为自然。幸运的是，这些成员函数的名称一般都与对应的算法的名称相同，所以，凡是在前面的讨论中建议你选择算法`count`、`find`、`equal_range`、`lower_bound`、`upper_bound`的地方，针对关联容器的情形，你只需选择同名的成员函数即可。只有`binary_search`是个例外，因为在关联容器中并没有与之对应的成员函数。要在`set`或者`map`中测试一个值是否存在，可以按照成员关系测试的习惯用法来使用`count`：

```cpp{5}
set<Widget> s;                           // 创建一个set，并加入数据
...
Widget w;                                // w是待查找的值
...
if (s.count(w)) {
    ...                                  // 存在与w等价的值
} else {
    ...                                  // 不存在这样的值
}
```

而如果要在`multiset`和`multimap`中测试一个值是否存在，则一般情况下用`find`比用`count`好，因为`find`只要找到第一个期望的值就返回了，而`count`在最坏的情形下必须检查容器中的每一个对象。（对`set`和`map`而已，这不是一个问题，因为`set`不允许有重复的值，而`map`不允许有重复的键。）

不过，如果要在关联容器中统计个数，则使用`count`是非常安全的。特别是，它比先调用`equal_range`，再在结果迭代器上调用`distance`的做法要好得多。第一，它的用法显得非常清晰，`count`的含义就是“计数”。第二，使用`count`更加简单，没有必要先创建一对迭代器，再将first和second两个迭代器传递给`distance`。第三，它的速度可能更快一些。

根据本条款以上所讨论的一切，我们有什么结论呢？下面的表格说明了一切。

<div data-book-records="算法 · 未排序区间|算法 · 已排序区间|成员函数 · set 或 map|成员函数 · multiset 或 multimap">

| 想知道什么 | 使用算法 · 对未排序的区间 | 使用算法 · 对排序的区间 | 使用成员函数 · 对 `set` 或 `map` | 使用成员函数 · 对 `multiset` 或 `multimap` |
| --- | --- | --- | --- | --- |
| 特定的值存在吗 | `find` | `binary_search` | `count` | `find` |
| 特定的值存在吗？如果存在，那第一个有该值的对象在哪里 | `find` | `equal_range` | `find` | `find` 或 `lower_bound`（见下文） |
| 第一个在排序中不先于特定值的对象在哪里 | `find_if` | `lower_bound` | `lower_bound` | `lower_bound` |
| 第一个在某个特定值之后的对象在哪里 | `find_if` | `upper_bound` | `upper_bound` | `upper_bound` |
| 具有特定值的对象有多少个 | `count` | `equal_range`（然后 `distance`） | `count` | `count` |
| 具有特定值的对象都在哪里 | `find`（反复调用） | `equal_range` | `equal_range` | `equal_range` |

</div>

在针对排序区间的一栏中，`equal_range`出现的次数异乎寻常的多。由于在查找过程中使用等价性测试非常重要，所以它的出现频率就很高。使用`lower_bound`和`upper_bound`，会太容易就回退到相等性测试了，而对于`equal_range`，仅仅支持等价性测试则是非常自然的事情。在第二行针对排序区间的表格单元中，之所以选择`equal_range`而不是`find`只有一个理由：`equal_range`按对数时间运行；而`find`按线性时间运行。

对于`multiset`和`multimap`，当想寻找第一个具有特定值的对象时，`find`和`lower_bound`都能胜任（如表中第二行最右列所示）。通常情况下会使用`find`来完成这项工作。你可能也注意到了，对于`set`和`map`，使用的成员函数也是`find`。不过，对于multi容器来说，如果容器中有多个对象具有特定的值，则`find`并不保证一定标识出第一个具有此值的元素，它只是标识出其中的一个元素。如果你真的想找到第一个具有特定值的对象，那么可以使用`lower_bound`，然后你必须手工执行等价性测试（如[第19条](item-19.md)中所述）以确定你已经找到了你想找的值。（通过使用`equal_range`，你可以避免手工的等价性测试，但是调用`equal_range`的开销比调用`lower_bound`的更加昂贵。）

在`count`、`find`、`binary_search`、`lower_bound`、`upper_bound`和`equal_range`中选择合适的算法或者成员函数是很容易的。选择能符合你的行为和性能要求的算法或者成员函数，同时当你调用所选择的算法或者成员函数的时候，所需要做的工作尽可能地最少。遵循以上建议（或者上面这个表格），你就应该不会有问题。
