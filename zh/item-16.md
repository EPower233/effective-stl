# 第16条：了解如何把`vector`和`string`数据传给旧的API。

自从C++在1998年被标准化以来，C++的精英们就一直试图使程序员们从数组中解放出来，转向使用`vector`。他们同样努力地试图使开发者们从`char*`指针转向`string`对象。确实有足够的理由值得做这种转变，其中包括：可以避免编程中常犯的错误（见[第13条](item-13.md)）和可以充分利用STL算法的威力（参阅[第31条](item-31.md)）。

但障碍仍然存在，最常见的一个障碍是，旧的C API还存在，它们使用数组和`char*`指针来进行数据交换而不是`vector`或`string`对象。这样的API还将存在很长一段时间，如果我们想有效地使用STL，我们就必须与它们和平共处。

幸运的是，这很容易做到。如果你有一个`vector` v，而你需要得到一个指向v中数据的指针，从而可把v中的数据作为数组来对待，那么只需使用&amp;v\[0\]就可以了。对于`string` s，对应的形式是s.`c_str()`。但是，请接着往下读。如同广告中经常用小号字标出真相一样，这里也会有一些限制。

对于

```cpp
vector<int> v;
```

表达式v\[0\]给出了一个引用，它是该矢量中的第一个元素，所以&amp;v\[0\]是指向第一个元素的指针。C++标准要求`vector`中的元素存储在连续的内存中，就像数组一样。所以，如果我们希望把v传给一个如下所示的C API：

```cpp
void doSomething(const int* pInts, size_t numInts);
```

那我们可以这样做：

```cpp
doSomething(&v[0], v.size());
```

这样或许能行。可能不会出错。唯一麻烦的地方在于，v可能是空的。如果是这样，那么v.`size()`会是零，&amp;v\[0\]则试图产生一个指针，而该指针指向的东西并不存在。这可不好。这样的结果是不确定的。安全一点的方式是：

```cpp{1}
if (!v.empty()) {
    doSomething(&v[0], v.size());
}
```

在一个错误的环境中，你可能会遇到一些可疑的人，他们告诉你用v.`begin()`来代替&amp;v\[0\]，因为（这些讨厌的人会告诉你）`begin`返回`vector`的迭代器，而对于`vector`来说，迭代器实际上就是指针。通常这是正确的，但正如[第50条](item-50.md)所指出的那样，事实并不总是这样的，你不应该依赖于这一点。`begin`的返回值是一个迭代器，不是指针；当你需要一个指向`vector`中的数据的指针时，你永远不应该使用`begin`。如果为了某种原因你决定用v.`begin()`，那么请使用&amp;\*v.`begin()`，因为这和&amp;v\[0\]产生同样的指针，只是你要敲入更多的字符，而且别人想理解你的代码会更加困难。坦率地讲，如果你周围的人都告诉你使用v.`begin()`而不是&amp;v\[0\]，那么，你应该重新考虑你周围的环境是否合适了。

这种得到容器中数据指针的方式对于`vector`是适用的，但对于`string`却是不可靠的。因为：（1）`string`中的数据不一定存储在连续的内存中；（2）`string`的内部表示不一定是以空字符结尾的。这也正说明了为什么在`string`中存在成员函数`c_str`。`c_str`函数返回一个指向字符串的值的指针，而且该指针可用于C。因此，我们可以把一个字符串s传给下面的函数：

```cpp
void doSomething(const char* pString);
```

如下所示：

```cpp
doSomething(s.c_str());
```

即使字符串的长度是零，这样做也是可以的。在这种情况下，`c_str`会返回一个指向空字符的指针。对字符串内部有空字符的情况也是可以的。但是，在这种情况下，doSomething会把内部的第一个空字符当作结尾的空字符。`string`对象中包含空字符没关系，但是对基于`char*`的C API则不行。

再看一下doSomething的声明：

```cpp
void doSomething(const int* pInts, size_t numInts);
void doSomething(const char* pString);
```

在这两种情况下，要传入的指针都是指向`const`的指针。`vector`或`string`的数据被传递给一个要读取，而不是改写这些数据的API。到现在为止，这是最安全的方式。对于`string`，这也是唯一所能做的，因为`c_str`所产生的指针并不一定指向字符串数据的内部表示；它返回的指针可能是指向字符串数据的一个不可修改的副本，该副本已经被做了适当的格式化，以满足C API的要求。（如果你脖子后面关心效率的毫毛警觉地竖起来以示报警的话，则请放心，这个警报可能是假的。我还不知道现在有哪个库实现利用了这种自由度。）

对于`vector`，你多了一点灵活性。如果你传递的C API改变了v中元素值的话，通常是没有问题的，但被调用的例程不能试图改变矢量中元素的个数。比如，不能试图在`vector`的未使用的容量中“创建”新元素。不然，v的内部将会变得不一致，因为它从此无法知道自己的正确大小，v.`size()`将产生不正确的结果。而且，如果被调用的例程试图向大小和容量相同（见[第14条](item-14.md)）的矢量中加入数据，那么真正可怕的事情就会发生。我甚至不愿想象会发生什么情况。它们肯定非常可怕。

你注意到上一段我在“通常是没有问题的”当中所用的“通常”这个词了吗？你当然会注意到。有些矢量对它们的数据有额外的限制，如果你把矢量传递给一个将改变该矢量中数据的API，那么，你必须保证这些额外的限制还能被满足。例如，[第23条](item-23.md)解释了用排序的矢量代替关联容器是可行的，但重要的是让这类矢量保持有序。如果要把排序的矢量传递给一个可能改变该矢量中数据的API，那么你就要考虑当调用返回时，该矢量可能不再是排序的了。

如果你想用来自C API中的元素初始化一个`vector`，那么你可以利用`vector`和数组的内存布局兼容性，向API传入该矢量中元素的存储区域：

```cpp
// C API：该函数以一个指向最多有arraySize个double类型数据的数组的指针为参数，并
// 向该数组中写入数据。它返回已被写入的double数据的个数，这个数不会超过arraySize。
size_t fillArray(double* pArray, size_t arraySize);
vector<double> vd(maxNumDoubles);            // 创建大小为maxNumDoubles的vector
vd.resize(fillArray(&vd[0], vd.size()));     // 使用fillArray向vd中写入数据，
                                             // 然后把vd的大小改为fillArray
                                             // 所写入的元素的个数
```

这一技术只对`vector`有效，因为只有`vector`才保证和数组有同样的内存布局。不过，如果你想用来自C API中的数据初始化一个`string`，你也很容易就能做到。只要让API把数据放到一个`vector<char>`中，然后把数据从该矢量复制到相应字符串中：

```cpp
// C API：该函数以一个指向最多有arraySize个char类型数据的数组的指针为参数，并
// 向该数组中写入数据。它返回已被写入的char数据的个数，这个数不会超过arraySize。
size_t fillString(char* pArray, size_t arraySize);
vector<char> vc(maxNumChars);                  // 创建大小为maxNumChars的vector
size_t charsWritten = fillString(&vc[0], vc.size());
                                               // 使用fillString向vc中写入数据
string s(vc.begin(), vc.begin() + charsWritten);
                                               // 通过区间构造函数，把数据从vc
                                               // 复制到s中（见第 5 条）
```

实际上，先让C API把数据写入到一个`vector`中，然后把数据复制到期望最终写入的STL容器中，这一思想总是可行的：

```cpp
size_t fillArray(double *pArray, size_t arraySize);
vector<double> vd(maxNumDoubles);                 // 同上
vd.resize(fillArray(&vd[0], vd.size()));
deque<double> d(vd.begin(), vd.end());            // 把数据复制到deque中
list<double> l(vd.begin(), vd.end());             // 把数据复制到list中
set<double> s(vd.begin(), vd.end());              // 把数据复制到set中
```

而且这意味着，除了`vector`和`string`以外的其他STL容器也能把它们的数据传递给C API。你只需把每个容器的元素复制到一个`vector`中，然后传给该API：

```cpp
void doSomething(const int* pInts, size_t numInts);  // C API（见上）
set<int> intSet;                                     // 存储要传给API的数据的set
...
vector<int> v(intSet.begin(), intSet.end());         // 把set的数据复制到vector
if (!v.empty()) doSomething(&v[0], v.size());        // 把数据传给API
```

你也可以把数据复制到一个数组中，然后把该数组传给C API。但为什么要这样做呢？除非你在编译时知道容器的大小，否则就要动态地分配数组，而[第13条](item-13.md)已经解释了为什么你应该优先选用`vector`而不是动态分配的数组。
