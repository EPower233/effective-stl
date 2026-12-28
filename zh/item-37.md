# 第37条：使用accumulate或者`for_each`进行区间统计。

有时候，你需要把整个区间计算一遍以得到某一个数值，或者更普遍的是，得到某一个对象。对于常见的一些信息，STL中有专门的算法来完成这项任务。`count`告诉你一个区间中有多少个元素，而`count_if`则统计出满足某个判别式的元素个数。区间中的最小值和最大值可以由`min_element`、`max_element`来获得。

然而，有时候你需要按照某种自定义的方式对区间进行统计处理，在这种情况下，你需要有比`count`、`count_if`、`min_element`和`max_element`更为灵活的算法。例如，你可能想计算一个容器中的字符串的长度的总和；你可能想计算一个区间中的数值的乘积；你可能要计算一个区间中所有点的平均坐标。在以上每一种情形下，你都需要对一个区间进行统计处理（summarize），你必须能够定义自己的统计方法。没问题，STL为你提供了这样的算法，这就是accumulate。你也许对它并不熟悉，因为它不像其他算法那样存在于&lt;algorithm&gt;中，它和其他3个“数值算法”位于&lt;numeric&gt;中。（另外的3个算法分别是`inner_product`、`adjacent_difference`和`partial_sum`。）

就像很多算法一样，accumulate有两种形式。第一种形式有两个迭代器和一个初始值，它返回该初始值加上由迭代器标识的区间中的值的总和：

```cpp
list<double> ld;                                      // 创建一个list，并加
...                                                   // 入一些double值
double sum = accumulate(ld.begin(), ld.end(), 0.0);   // 计算它们的和，初始
                                                      // 值为0.0
```

在这个例子中，请注意初始值被指定为0.0，而不是简单的0。这非常重要，因为0.0的类型是`double`，所以accumulate的内部使用一个`double`类型的变量来保存它所计算的总和。如果调用是这样写的：

```cpp{1}
double sum = accumulate(ld.begin(), ld.end(), 0);    // 计算它们的和，
                                                     // 初始值为0
```

那么因为这里的初始值为`int` 0，所以accumulate的内部将使用一个`int`变量来保存它所计算的总和。而且这个`int`值最终将成为accumulate的返回值，然后再被用来初始化变量sum。这段代码既能够通过编译，也可以正常运行，但是sum的值不正确。它的结果不是这些`double`值的真正总和，而是把每次加法的结果都转换成整数之后得到的总和。

accumulate只要求输入迭代器，所以你甚至可以使用`istream_iterator`和`istreambuf_iterator`（见[第29条](item-29.md)）：

```cpp
cout << "The sum of the ints on the standard input is"  // 打印出cin
     << accumulate(istream_iterator<int>(cin),          // 中int的和
                   istream_iterator<int>(),
                   0);
```

正是因为accumulate的这种默认行为才使它被归为数值算法（numeric algorithm）一类。但是当accumulate以另一种方式出现（带一个初始值和一个任意的统计函数）的时候，它就变得更加通用了。

举例来说，考虑如何用accumulate来计算一个容器中字符串的长度总和。为了计算这个长度总和，accumulate需要知道两件事。首先，它需要知道起始的总和值。在本例中，该值为0。其次，它需要知道每当碰到一个字符串时，如何更新总和值。为了做到这一点，我们编写一个函数，它接受当前的长度总和值和新的字符串，然后返回更新之后的总和值：

```cpp
string::size_type                               // 关于string::size_type，
stringLengthSum(string::size_type sumSoFar,     // 请见下文
                const string& s)
{
    return sumSoFar + s.size();
}
```

上面的函数体说明了它要做的工作其实很简单。但是当你看到`string::size_type`时，可能会觉得有点不知所措。其实每一个标准的STL容器都有一个名为`size_type`的类型定义，它是容器中用于计数的类型。例如，容器的`size`函数的返回值类型就是它。对于所有的标准容器，`size_type`都必须是`size_t`，但从理论上来说，非标准的STL兼容的容器可以使用其他类型作为`size_type`（尽管我费了很大劲也没想明白它们为什么要这样做）。对于标准的容器，你可以把`Container::size_type`当作是`size_t`的另一种写法。

stringLengthSum是一个典型的统计函数，它将与accumulate一起使用。它有两个参数，一个是到目前为止区间中的元素的统计值，另一个是区间的下一个元素；函数的返回值是新的统计值。一般而言，这意味着该函数将带有不同类型的参数。就本例而言，当前的统计值（已经看到的字符串的长度总和）的类型为`string::size_type`，而元素类型则是`string`。本例也反映了一种典型的情形，即返回值的类型与函数的第一个参数的类型相同，因为它是更新之后的统计值（即考虑了最新的元素之后的统计值）。

我们可以这样来使用accumulate和stringLengthSum：

```cpp{4,5,6}
set<string> ss;                            // 创建一个存放string的
...                                        // 容器，然后加入字符串
string::size_type lengthSum =              // 对ss中的每个元素调用string-
    accumulate(ss.begin(), ss.end(),       // LengthSum，然后把结果赋给
               static_cast<string::size_type>(0), // lengthSum。0作为初始值
               stringLengthSum);
```

很漂亮，是不是？计算一个区间中数值的乘积就更加容易了，因为你根本不用自己写函数。我们可以使用标准的multiplies函数子类（functor `class`）：

```cpp{4,5}
vector<float> vf;                        // 创建一个float容器并
...                                      // 加入一些数据
float product =                          // 对vf中的每个元素调用
    accumulate(vf.begin(), vf.end(),     // multiplies<float>，并把结果
               1.0f, multiplies<float>()); // 赋给product，初始值为1.0f
```

这里唯一需要注意的地方是，初始值不再是0，而是1.0f（注意，不要使用1，因为1是整数，而这里我们需要一个浮点数，所以使用1.0f）。如果我们使用0作为起始值，则最后的结果总是0，因为0乘以任何数都是0，是不是？

我们的最后一个例子有一点挑战性。它要求计算出一个区间中所有点的平均值，其中点的结构如下：

```cpp
struct Point {
    Point(double initX, double initY): x(initX), y(initY) { }
    double x, y;
};
```

统计函数将是一个函数子类的对象，该函数子类的名字为PointAverage。我们在讨论函数子类PointAverage之前，先来看一下它在accumulate调用中的用法：

```cpp{4,5}
list<Point> lp;
...
Point avg =                                // 求出lp中的点的平均值
    accumulate(lp.begin(), lp.end(),
               Point(0, 0), PointAverage());
```

简单而又直接，我们很喜欢这种方式。在本例中，初始统计值是位于原点的Point对象，我们所要记住的是，在计算一个区间的平均值的时候，不要把这个点考虑进去。

PointAverage的工作原理是，记住它所看到的点的个数，并计算出这些点的x、y坐标的总和。每次它被调用的时候，它都会更新这些值，并且返回当前所有看到过的点的平均坐标。因为针对区间中的每一个点，它都会而且只会被调用一次，所以，它会把x和y的总和分别除以区间中点的个数；传给accumulate的初始点值被忽略。PointAverage的代码如下：

```cpp
class PointAverage:
    public binary_function<Point, Point, Point> {    // 请参阅第40条
public:
    PointAverage(): xSum(0), ySum(0), numPoints(0) { }
    const Point operator()(const Point& avgSoFar, const Point& p)
    {
        ++numPoints;
        xSum += p.x;
        ySum += p.y;
        return Point(xSum/numPoints, ySum/numPoints);
    }
private:
    size_t numPoints;
    double xSum;
    double ySum;
};
```

这段代码能够工作，但是，因为我有时候会跟一些狂热分子（他们中很多人是标准委员会的）打交道，所以我练就了一种本领：能够预想出STL的实现中哪里会失败。无论如何，PointAverage和标准中26.4.1节的第二段内容有冲突。我想你也应该知道，那就是，传给accumulate的函数不允许有副作用。而修改numPoints、xSum、ySum的值会带来副作用，所以从技术上说，刚才给出的代码其结果是不可预测的。从实践来说，很难想象它不能工作。但在这里，有很多语言专家们不允许我这么做，所以我没有选择，只好搬出标准来了。

这也很好，因为这给我一个机会来提及`for_each`。`for_each`是另一个可被用来统计区间的算法，而且它不受accumulate的那些限制。如同accumulate一样，`for_each`也带两个参数：一个是区间，另一个是函数（通常是函数对象）——对区间中的每个元素都要调用这个函数，但是，传给`for_each`的这个函数只接收一个实参（即当前的区间元素）；`for_each`执行完毕后会返回它的函数。（实际上，它返回的是这个函数的一份副本，见[第38条](item-38.md)。）重要的是，传给`for_each`的函数（以及后来返回的函数）可以有副作用。

先忽略副作用的问题不谈，`for_each`和accumulate在两个方面有所不同。首先，名字accumulate暗示着这个算法将会计算出一个区间的统计信息。而`for_each`听起来就好像是对一个区间的每个元素做一个操作，当然，这也正是算法的主要应用。用`for_each`来统计一个区间是合法的，但是不如accumulate来得清晰。

其次，accumulate直接返回我们所要的统计结果，而`for_each`却返回一个函数对象，我们必须从这个函数对象中提取出我们所要的统计信息。在C++中，这意味着我们必须在函数子类中加入一个成员函数，以便获得我们想要的统计信息。

下面仍然是刚才的例子，但这次我们用`for_each`而不是accumulate：

```cpp{3,6,12,13,14,15,23}
struct Point { ... };                     // 同前
class PointAverage:
    public unary_function<Point, void> {  // 见第40条
public:
    PointAverage(): xSum(0), ySum(0), numPoints(0) { }
    void operator()(const Point& p)
    {
        ++numPoints;
        xSum += p.x;
        ySum += p.y;
    }
    Point result() const
    {
        return Point(xSum/numPoints, ySum/numPoints);
    }
private:
    size_t numPoints;
    double xSum;
    double ySum;
};
list<Point> lp;
...
Point avg = for_each(lp.begin(), lp.end(), PointAverage()).result();
```

从我个人的观点来看，我宁愿使用accumulate，因为我认为它很清楚地表达了所要做的事情，当然`for_each`也能工作，而且副作用的问题对于`for_each`来说，也没有accumulate那样严重。两个算法都能用于统计区间。你可以从中挑选最适合你的算法。

你也许在想，为什么`for_each`的函数参数允许有副作用，而accumulate的函数参数却不允许呢。这是一个深层次的问题，也是一个涉及STL核心的问题。亲爱的读者，有一些神奇的问题超出了我们的知识领域。为什么`for_each`和accumulate之间存在差别？我曾经听到过一个令人信服的解释。
