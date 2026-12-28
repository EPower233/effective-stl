# 第28条：正确理解由`reverse_iterator`的`base()`成员函数所产生的`iterator`的用法。

调用`reverse_iterator`的`base()`成员函数可以得到“与之相对应的”`iterator`，但是这句话实际上并没有说明其真正的含义。作为一个例子，先来看一下下面这段代码，它把数值1到5放进一个`vector`中，然后将一个`reverse_iterator`指向数值3，并且通过其`base()`函数初始化一个`iterator`：

```cpp
vector<int> v;
v.reserve(5);                         // 见第14条

for (int i = 1; i <= 5; ++i) {        // 插入1到5
    v.push_back(i);
}

vector<int>::reverse_iterator ri =    // 使ri指向3
    find(v.rbegin(), v.rend(), 3);
vector<int>::iterator i(ri.base());   // 使i与ri的基相同
```

在执行了上述代码之后，该`vector`和相应迭代器的状态如下图所示：

<div id="fig-zh-item-28-fig-197" class="book-figure">

![反向迭代器 ri 及其基迭代器 i](/figures/effective-stl/zh/fig-197.svg)

</div>

如图所示，在`reverse_iterator`与对应的由`base()`产生的`iterator`之间存在偏移，这段偏移也正好勾画出了`rbegin()`和`rend()`与对应的`begin()`和`end()`之间的偏移。但仅知道这些还远远不够。特别是，对于希望在ri上所要执行的操作，你如何通过i来执行呢？该图并没有体现出这一点。

[第26条](item-26.md)指出了容器类的有些成员函数仅接受`iterator`作为迭代器参数。所以，对于上面的例子，如果你希望在ri指定的位置上插入一个新的元素，那么你就不能直接这样做，因为`insert`函数不接受`reverse_iterator`作为参数。如果你要删除ri所指的元素，则也存在同样的问题。`erase`成员函数也拒绝接受`reverse_iterator`，但可以接受`iterator`参数。为了执行插入或删除操作，你必须首先通过`base`成员函数将`reverse_iterator`转换成`iterator`，然后用`iterator`来完成插入或删除。

假设你要在ri所指定的位置上插入一个新的元素到v中，并且假设你要插入的值是99。记住，在上图中ri遍历`vector`的顺序是自右向左，而`insert`操作会将新元素插入到其参数所指定位置的元素的前面，我们期望99（按照逆向的遍历顺序）将会出现在3的前面。因此，插入操作之后，v的布局应该如下图所示。

<div id="fig-zh-item-28-fig-198" class="book-figure">

![在元素 3 后插入 99 的结果](/figures/effective-stl/zh/fig-198.svg)

</div>

当然，我们不可能用ri来指示插入的位置，因为ri不是一个`iterator`。相反，我们必须使用i。如上所述，在插入操作之前，ri指向元素3，而通过`base()`得到的i指向元素4。考虑到`insert`与遍历方向的关系，直接使用i进行`insert`操作，其结果与用ri来指定插入位置得到的结果完全相同。那么，结论是什么呢？

- 如果要在一个`reverse_iterator` ri指定的位置上插入新元素，则只需在ri.`base()`位置处插入元素即可。对于插入操作而言，ri和ri.`base()`是等价的，ri.`base()`是真正与ri对应的`iterator`。

现在再来考虑删除元素的情形。首先回顾一下在最初（即插入99之前）的矢量中，ri与i的关系：

<div id="fig-zh-item-28-fig-199" class="book-figure">

![删除元素前 ri 与 i 的位置](/figures/effective-stl/zh/fig-199.svg)

</div>

如果要删除ri所指的元素，那么恐怕不能直接使用i了，因为i与ri分别指向不同的位置。相反，你必须删除i前面的元素。因此，

- 如果要在一个`reverse_iterator` ri指定的位置上删除一个元素，则需要在ri.`base()`前面的位置上执行删除操作。对于删除操作而言，ri和ri.`base()`是不等价的，ri.`base()`不是与ri对应的`iterator`。

我们还是有必要来看一看执行这样一个删除操作的实际代码，其中暗藏着惊奇之处：

```cpp
vector<int> v;
...                                   // 同上，插入1到5
vector<int>::reverse_iterator ri =
    find(v.rbegin(), v.rend(), 3);    // 同上，使ri指向3
v.erase(--ri.base());                 // 试图删除ri.base()前面位置上的元素；
                                      // 对于vector，往往编译通不过
```

这段代码并不存在设计问题，表达式--ri.`base()`确实指出了我们希望删除的元素。而且，对于除了`vector`和`string`之外的所有标准容器，这段代码都能够正常工作。对于`vector`和`string`，这段代码或许也能工作，但对于`vector`和`string`的许多实现，它无法通过编译。这是因为在这样的实现中，`iterator`（和`const_iterator`）是以内置指针的方式来实现的，所以，ri.`base()`的结果是一个指针。

C和C++都规定了从函数返回的指针不应该被修改，所以，如果在你的STL平台上`string`和`vector`的`iterator`是指针的话，那么，类似--ri.`base()`这样的表达式就无法通过编译。因此，出于通用性和可移植性的考虑，要想在一个`reverse_iterator`指定的位置上删除一个元素，你应该避免直接修改`base()`的返回值。这没有问题。既然不能对`base()`的结果做递减操作，那么只要先递增`reverse_iterator`，然后再调用`base()`函数即可！

```cpp{2}
...                       // 同上
v.erase((++ri).base());   // 删除ri所指的元素；这下编译没问题了！
```

因为这种方法对于所有的标准容器都是适用的，所以，当需要删除一个由`reverse_iterator`指定的元素时，应该首选这种技术。

由此可见，通过`base()`函数可以得到一个与`reverse_iterator`“相对应的”`iterator`的说法并不准确。对于插入操作，这种对应关系确实存在；但是对于删除操作，情况却并非如此简单。当你将一个`reverse_iterator`转换成`iterator`的时候，很重要的一点是，你必须很清楚你将要对该`iterator`执行什么样的操作，因为只有在此基础上，你才能够确定这个`iterator`是不是你所需要的`iterator`。
