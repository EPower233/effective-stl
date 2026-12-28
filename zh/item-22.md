# 第22条：切勿直接修改`set`或`multiset`中的键。

本条款的意图很容易理解。像所有的标准关联容器一样，`set`和`multiset`按照一定的顺序来存放自己的元素，而这些容器的正确行为也是建立在其元素保持有序的基础之上的。如果你把关联容器中一个元素的值改变了（比如把10改为1000），那么，新的值可能不在正确的位置上，这将会打破容器的有序性。很简单，对吧？

对于`map`和`multimap`尤其简单，因为如果有程序试图改变这些容器中的键，它将不能通过编译：

```cpp
map<int, string> m;
...
m.begin()->first = 10;                            // 错！map的键不能修改
multimap<int, string> mm;
...
mm.begin()->first = 20;                           // 错！multimap的键同样不能修改
```

这是因为，对于一个`map<K,V>`或`multimap<K,V>`类型的对象，其中的元素类型是`pair<const K,V>`。因为键的类型是`const` K，所以它不能被修改。（喔，如果利用`const_cast`，你或许可以修改它，后面我们将会看到。不管你是否相信，有时你可能希望这样做。）

但请注意，本条款的标题中并没有提到`map`或`multimap`。这是有原因的。正如上面的例子所演示的，直接修改键的值对`map`或`multimap`是行不通的（除非使用强制类型转换），但对`set`和`multiset`是可能的。对于`set<T>`或`multiset<T>`类型的对象，容器中元素的类型是T，而不是`const` T。因此，只要你愿意，你随时可以改变`set`或`multiset`中的元素，而无须任何强制类型转换。（实际上，事情并不是这么简单，但我们稍后再讨论这一点。没理由太着急。我们先爬行一段，然后再在碎玻璃上爬行。）

让我们先来了解为什么`set`或`multiset`中的元素不能是`const`的。假定有一个针对雇员的Employee类：

```cpp
class Employee {
public:
    ...
    const string& name() const;                       // 获取雇员的名字
    void setName(const string& name);                 // 设置雇员的名字
    const string& title() const;                      // 获取雇员的头衔
    void setTitle(const string& title);               // 设置雇员的头衔
    int idNumber() const;                             // 获取雇员的ID号
    ...
};
```

正如你所见，从Employee中我们可以得到各种信息。然而，让我们做一个合理的假设，即每一个雇员有一个唯一的ID号，这个ID号是由idNumber函数返回的。为了创建一个存放雇员信息的`set`容器，只用这个ID号来对集合进行排序是合理的，就像这样：

```cpp
struct IDNumberLess:
    public binary_function<Employee, Employee, bool> {                 // 见第 40 条
    bool operator()(const Employee& lhs,
                    const Employee& rhs) const
    {
        return lhs.idNumber() < rhs.idNumber();
    }
};
typedef set<Employee, IDNumberLess> EmpIDSet;
EmpIDSet se;                                // se是按照ID号进行排序的雇员集合
```

实际上，雇员的ID号是这个`set`中的元素的键（key），其他的雇员数据只不过跟这个键绑在一起而已。既然如此，我们就没有理由不可以把个别雇员的头衔改为某个有特定含义的值，就像下面这样：

```cpp
Employee selectedID;                              // 存储有特定ID号的Employee变量
...
EmpIDSet::iterator i = se.find(selectedID);
if (i != se.end()) {
    i->setTitle("Corporate Deity");               // 给雇员赋以新的头衔
}
```

因为我们在这里所做的是修改雇员中与集合的排序方式无关的部分（雇员记录中不属于键的部分），所以这段代码不会破坏该集合。因此它是合法的。但使它合法就意味着`set`/`multiset`的元素不能为`const`。这解释了它们为什么不是`const`的原因。

那么，你可能会纳闷，为什么同样的逻辑不能用于`map`和`multimap`中的键呢？难道创建一个从雇员到（比如说）他们居住的地区的映射表（`map`），并像前面的例子中一样用IDNumberLess做比较函数是不合理的吗？如果是这样的一个映射表，那么，像前面的例子中一样修改雇员的头衔而不影响雇员的ID号，难道这是不合理的吗？

说实话，我认为这是可以的。然而，同样坦率地说，我是怎么认为的无关紧要。重要的是标准委员会是怎么想的。他们认为，`map`/`multimap`的键应该是`const`，而`set`/`multiset`的值应该不是。

因为`set`或`multiset`中的值不是`const`，所以，对这些值进行修改的代码可以通过编译。本条款的目的是提醒你，如果你改变了`set`或`multiset`中的元素，请记住，一定不要改变键部分（key part）——元素的这部分信息会影响容器的排序性。如果改变了这部分内容，那么你可能会破坏该容器，再使用该容器将导致不确定的结果，而错误的责任在于你。另一方面，这项限制只适用于被包含对象的键部分。对于被包含元素的其他部分，则完全是开放的；尽管修改吧！

当然是除了那些碎玻璃以外。还记得我先前提到过的碎玻璃吗？现在我们到这里了。拿好绷带，跟我来吧。

尽管`set`和`multiset`的元素不是`const`，STL实现也有办法防止它们被修改。比如，某个实现可能会使`set<T>::iterator`的`operator*`返回一个`const` T&amp;。也就是说，解除了`set`迭代器的引用之后的结果是一个指向该集合中元素的`const`引用。在这样的实现下，没办法修改`set`或`multiset`的元素，因为所有访问元素的途径都在你得到的元素前面增加了一个`const`。

这样的实现是合法的吗？可能是，也可能不是。C++标准在这一点上没有一个统一的说法，而按照墨菲法则[^3]，不同的实现者以不同的方式做了诠释。结果是，很可能会发现在有的STL实现中，我先前说的应该能编译的下面这段代码却不能被编译：

```cpp
EmpIDSet se;                           // 如前，se是按照ID号排序的雇员集合
Employee selectedID;                   // 如前，selectedID是存储有特定ID号
                                       // 的Employee变量
...
EmpIDSet::iterator i = se.find(selectedID);
if (i != se.end()) {
    i->setTitle("Corporate Deity");    // 有些STL实现将认为这一行不合法
}
```

因为标准的模棱两可，以及由此产生的不同理解，所以，试图修改`set`或`multiset`中元素的代码将是不可移植的。

那么我们应该怎样做呢？令人鼓舞的是，事情并不那么复杂：

- 如果你不关心可移植性，而你想改变`set`或`multiset`中元素的值，并且你的STL实现允许你这么做，则请继续做下去。只是注意不要改变元素中的键部分，即元素中能够影响容器有序性的部分。
- 如果你重视可移植性，就要确保`set`和`multiset`中的元素不能被修改。至少不能未经过强制类型转换（cast）就修改。

啊哈，强制类型转换。我们已经看到，改变`set`或`multiset`中元素的非键部分是合理的，所以我觉得有必要向你演示一下如何做到这一点。也就是说，怎样正确地修改元素的非键部分，并且是可移植的做法。这并不难，但是需要一个常常被许多程序员所忽略的技巧：你必须首先强制转换到一个引用类型。作为一个例子，再来看看setTitle调用，我们已经知道在有些实现下它不能通过编译：

```cpp
EmpIDSet::iterator i = se.find(selectedID);
if (i != se.end()) {
    i->setTitle("Corporate Deity");        // 有些STL实现将认为这一行不合法，
}                                          // 因为*i为const
```

为了使它能够编译和正确执行，我们必须把\*i的常量性质（constness）转换掉。下面是正确的做法：

```cpp{2}
if (i != se.end()) {
    const_cast<Employee&>(*i).setTitle("Corporate Deity");
}                                          // 转换掉*i的const性质
```

它将取得i所指的对象，并告诉编译器把类型转换的结果当作一个指向（非`const`的）Employee的引用，然后对该引用调用setTitle。我暂时不解释为什么这样做是可以的，而是先来解释为什么另一种方式不能像人们所期望的那样工作。

很多人写出这样的代码：

```cpp{2}
if (i != se.end()) {
    static_cast<Employee>(*i).setTitle("Corporate Deity");
}                                          // 把*i转换成Employee
```

它与下面的方式是等价的：

```cpp{2}
if (i != se.end()) {
    ((Employee)(*i)).setTitle("Corporate Deity");
}                                          // 同上。只是使用了C方式的类型转换
```

这两种方式都能通过编译。因为它们是等价的，所以它们出错的原因也相同。在运行时，它们不会修改\*i！在这两种情况下，类型转换的结果是一个临时的匿名对象，它是\*i的一个副本，setTitle被作用在这个临时对象上，而不是\*i上！\*i没有改变，因为setTitle从来没有被作用于该对象，相反，它是在该对象的副本上被调用的。这两种语法形式都等价于：

```cpp{2,3}
if (i != se.end()) {
    Employee tempCopy(*i);                 // 把*i复制到tempCopy
    tempCopy.setTitle("Corporate Deity");  // 修改tempCopy
}
```

现在，强制转换到引用的重要性应该很清楚了。通过强制转换到引用类型，我们避免了创建新的对象。这样，类型转换的结果将会指向已有的对象，即i所指的那个对象。当setTitle被作用在该引用所指的对象上时，我们是在对\*i调用setTitle，而这正是我们所期望的。

我刚才所说的对于`set`和`multiset`没有任何问题，但对于`map`和`multimap`，情况就有些复杂了。前面提到过，`map<K,V>`或`multimap<K,V>`包含的是`pair<const K,V>`类型的元素。这里的`const`意味着pair的第一个部分被定义成`const`，而这又意味着如果试图把它的`const`属性强制转换掉，则结果将可能会改变键部分。理论上，一个STL实现可以把这样的值写在一个只读的内存区域中（比如一个虚拟内存页面，一旦被写入后，将由一个系统调用进行写保护），这时若试图修改它，则最好的结果将是没有效果。我从来没有听说过有这样的STL实现，但如果你坚持要遵从C++标准所制定的规则，那就永远都不要试图修改在`map`或`multimap`中作为键的对象。

你肯定已经听说过强制类型转换是危险的，我希望本书能使这一点更加清楚。我也相信，只要你能避免使用它，你就不应该使用。执行一次强制类型转换就意味着临时关掉了类型系统的安全性，而我们刚才讨论过的隐患指出了当你放弃安全网的时候将会发生什么事情。

大多数强制类型转换都可以避免，包括我们刚刚考虑过的那个转换。如果你想以一种总是可行而且安全的方式来修改`set`、`multiset`、`map`和`multimap`中的元素，则可以分5个简单步骤来进行：

①　找到你想修改的容器的元素。如果你不能肯定最好的做法，[第45条](item-45.md)介绍了如何执行一次恰当的搜索来找到特定的元素。

②　为将要被修改的元素做一份副本。在`map`或`multimap`的情况下，请记住，不要把该副本的第一个部分声明为`const`。毕竟，你想要改变它。

③　修改该副本，使它具有你期望它在容器中的值。

④　把该元素从容器中删除，通常是通过调用`erase`来进行的（见[第9条](item-09.md)）。

⑤　把新的值插入到容器中。如果按照容器的排列顺序，新元素的位置可能与被删除元素的位置相同或紧邻，则使用“提示”（hint）形式的`insert`，以便把插入的效率从对数时间提高到常数时间。把你从第1步得来的迭代器作为提示信息。

下面是同样的Employee例子，这次是用安全的、可移植的方式来编写的：

```cpp
EmpIDSet se;                       // 如前，se 是按照ID号排序的雇员集合
Employee selectedID;               // 如前，selectedID是存储有特定
                                   // ID号的Employee变量
...
EmpIDSet::iterator i =
    se.find(selectedID);           // 第1步：找到待修改的元素
if (i != se.end()) {
    Employee e(*i);                // 第2步：复制该元素
    e.setTitle("Corporate Deity"); // 第3步：修改副本
    se.erase(i++);                 // 第4步：删除该元素；
                                   // 递增迭代器以保持它的有效性（见第9条）
    se.insert(i, e);               // 第5步：插入新元素；提示它的位置
                                   // 和原来的相同
}
```

你要原谅我这么做，但关键是要记住，对`set`和`multiset`，如果你直接对容器中的元素做了修改，那么你要保证该容器仍然是排序的。

[^3]: 译者注：一句幽默的格言，即如果有两种或者多种选择，其中一种将导致错误，则必定有人会做出这种选择。
