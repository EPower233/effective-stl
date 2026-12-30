# 第46条：考虑使用函数对象而不是函数作为STL算法的参数。

使用高级语言编写程序的一个缺点是，随着抽象程度的提高，所生成的代码的效率却降低了。实际上，Alexander Stepanov（STL的发明者）曾经通过实验比较了C++相对于C的“抽象性代价”（abstraction penalty，指由于抽象性而带来的程序运行效率上的代价）。此外，测试结果表明，几乎在所有情况下，操作一个包含`double`类型成员变量的对象都比直接操作一个`double`类型的数据要低效一些。基于这一结论，你或许会对本条款将要讨论的话题感到惊讶：将函数对象（即可以被伪装成函数的对象）传递给STL算法往往比传递实际的函数更加高效。

例如，假定需要将一个包含`double`类型数据的矢量按降序排列，那么在STL中最直截了当的方法是调用`sort`算法，并且传递一个类型为`greater<double>`的函数对象作为参数：

```cpp
vector<double> v;
...
sort(v.begin(), v.end(), greater<double>());
```

如果你担心函数对象的抽象性代价，那么你可能会避开使用函数对象，而代之以一个实际的函数。当然，为了提高性能，它可能不是一个真正的函数，而是一个内联（`inline`）函数：

```cpp{1,2,3,4,5,7}
inline
bool doubleGreater(double d1, double d2)
{
    return d1 > d2;
}
...
sort(v.begin(), v.end(), doubleGreater);
```

有趣的是，如果比较一下两次`sort`调用（一次使用`greater<double>`，另一次使用doubleGreater）的性能，你就会发现，使用`greater<double>`的`sort`调用比使用doubleGreater的`sort`调用快得多。例如，我在4个不同的STL平台上，针对一个包含100万个`double`数据的`vector`对象测试了这两个调用，并且都设置了速度优化的编译选项，结果每次的测试都表明了使用`greater<double>`的版本要更快一些。在最差的情况下，使用`greater<double>`的版本快了50％，最好情况下则快了160％！难道这就是所谓的抽象性代价？

对这种行为的解释也非常简单：函数内联。如果一个函数对象的`operator()`函数已经被声明为内联的（或者通过`inline`显式地声明，或者被定义在类定义的内部，即隐式内联），那么它的函数体将可以直接被编译器使用，而大多数编译器都乐于在被调算法的模板实例化过程中将该函数内联进去。在上面的例子中，函数`greater<double>::operator()`是一个内联函数，所以编译器在`sort`的实例化过程中将其内联展开。最终结果是，`sort`中不包含函数调用，编译器就可以对这段不包含函数调用的代码进行优化，而这种优化在正常情况下是很难获得的。（关于内联函数与编译器优化之间相互作用的更多讨论，请参阅Effective C++的第33条以及Bulka与Mayhew合著的Efficient C++<sup>[［10］](references.md#ref-10)</sup>的第8章～第10章。）

如果使用doubleGreater作为参数来调用`sort`算法，则情形有所不同。为了看清楚两种情形的不同之处，我们必须要清楚，在C/C++中并不能真正地将一个函数作为参数传递给另一个函数。如果我们试图将一个函数作为参数进行传递，则编译器会隐式地将它转换成一个指向该函数的指针，并将该指针传递过去。因此，例子中下面的调用：

```cpp
sort(v.begin(), v.end(), doubleGreater);
```

并不是将doubleGreater传递给`sort`，相反，它传递的是一个指向doubleGreater的指针。当`sort`模板被实例化的时候，编译器生成的函数声明如下所示：

```cpp{3}
void sort(vector<double>::iterator first,  // 区间的开始
          vector<double>::iterator last,   // 区间的末尾
          bool (*comp)(double, double));   // 比较函数
```

由于参数comp只是一个指向函数的指针，所以在`sort`内部每次comp被用到的时候，编译器都会产生一个间接的函数调用，即通过指针发出的调用。大多数编译器不会试图对通过函数指针执行的函数调用进行内联优化，即使像本例中那样，函数已经被声明为`inline`并且优化看起来也是直截了当的。为什么不试图对它们进行优化呢？可能是编译器厂商觉得这种优化不值得去做。设身处地地为编译器厂商想一想，他们有许多需求要完成，他们不可能什么事情都做。你要能这样想的话就不会苛求他们了。

函数指针参数抑制了内联机制，这个事实正好解释了一个长期以来C程序员们都不愿正视的现实：C++的`sort`算法就性能而言总是优于C的qsort。诚然，C++必须先实例化函数模板和类模板，然后再调用相应的`operator()`函数，相比之下，C只是进行了一次简单的函数调用。但是，C++的所有这些“额外负担”都在编译期间消化殆尽。在运行时，`sort`算法以内联方式调用它的比较函数（假设比较函数已经被声明为`inline`并且它的函数体在编译过程中是可用的），而qsort则通过一个指针来调用它的比较函数。所以最终的结果是，`sort`算法运行得更快一些。当我用一个包含一百万个`double`值的`vector`来进行测试的时候，`sort`比qsort快了670％！你可能不相信我说的话，那你可以自己试一试。不难验证，当函数对象和实际的函数分别作为算法参数来比较的时候，其中存在有抽象性利益（abstraction bonus）。

此外，还有另一个与效率完全无关的理由使得函数对象在作为STL算法的参数时优先于普通函数。这就是，必须让你的程序正确地通过编译。由于种种原因，STL平台可能会拒绝一些完全合法的代码，这样的情形并不罕见。其中的原因可能是因为编译器的缺陷，也可能是由于STL库的原因，或者两者兼而有之。举例来说，下面的代码将一个集合中每个字符串对象的长度输出到cout中，代码是完全合法的，但是在一个被广泛使用的STL平台上却无法通过编译：

```cpp
set<string> s;
...
transform(s.begin(),
          s.end(),
          ostream_iterator<string::size_type>(cout, "\n"),
          mem_fun_ref(&string::size));
```

问题的原因在于，这个特定的STL平台在处理`const`成员函数（如`string::size`）的时候有一个错误。一种解决办法是用函数对象来取代相应的函数：

```cpp{1,2,3,4,5,6,7,11}
struct StringSize:
    public unary_function<string, string::size_type> {     // 见第40条
    string::size_type operator()(const string& s) const
    {
        return s.size();
    }
};

transform(s.begin(), s.end(),
          ostream_iterator<string::size_type>(cout, "\n"),
          StringSize());
```

除此以外还有其他一些解决办法，但是以上的办法不仅能够在我所知的所有STL平台上通过编译，而且还使得编译器对`string::size`调用进行了内联优化。而在原来的代码中，在`mem_fun_ref`(&amp;`string::size`)被传递给`transform`算法的地方，这种优化根本不可能发生。换言之，由于创建了函数子类StringSize，不仅避开了编译器的缺陷，而且还提高了程序的性能。

函数对象优先于函数的第三个理由是，这样做有助于避免一些微妙的、语言本身的缺陷。在偶然的情况下，有些看似合理的代码会被编译器以一些合法但又含糊不清的理由而拒绝。例如，当一个函数模板的实例化名称并不完全等同于一个函数的名称时，就可能会出现这样的问题。下面是一个例子：

```cpp{17}
template<typename FPType>                       // 返回两个浮点数的
FPType average(FPType val1, FPType val2)         // 平均值
{
    return (val1 + val2) / 2;
}

template<typename InputIter1,
         typename InputIter2>
void writeAverages(InputIter1 begin1,            // 将两个序列的值按顺序
                   InputIter1 end1,              // 对应取平均，然后写到
                   InputIter2 begin2,            // 一个流中
                   ostream& s)
{
    transform(
        begin1, end1, begin2,
        ostream_iterator<typename iterator_traits<InputIter1>::value_type>(s, "\n"),
        average<typename iterator_traits<InputIter1>::value_type>    // 错误？
    );
}
```

许多编译器都可以接受这段代码，但是C++标准却不认同这样的代码。原因在于，在理论上可能存在另一个名为average的函数模板，它也只带一个类型参数。如果这样的话，表达式average&lt;`typename` `iterator_traits` &lt;InputIter1&gt;::`value_type`&gt;就会有二义性，因为编译器无法分辨到底应该实例化哪一个模板。在上面这个特殊的例子中并不存在二义性，但有些编译器会拒绝这段代码，而且C++标准也允许编译器这样做。没关系，问题的解决方案很简单，你只需使用一个函数对象来代替函数即可：

```cpp{1,2,3,4,5,6,7,8,17}
template<typename FPType>
struct Average:
    public binary_function<FPType, FPType, FPType> {        // 见第40条
    FPType operator()(FPType val1, FPType val2) const
    {
        return average(val1, val2);
    }
};

template<typename InputIter1, typename InputIter2>
void writeAverages(InputIter1 begin1, InputIter1 end1,
                   InputIter2 begin2, ostream& s)
{
    transform(
        begin1, end1, begin2,
        ostream_iterator<typename iterator_traits<InputIter1>::value_type>(s, "\n"),
        Average<typename iterator_traits<InputIter1>::value_type>()
    );
}
```

所有的C++编译器都应该接受这段修正过的代码。而且，`transform`内部的`Average::operator()`调用也符合内联优化的条件，而前面代码中的average实例却无法内联优化，因为average是一个函数模板，不是函数对象。

因此，以函数对象作为STL算法的参数，这种做法提供了包括效率在内的多种优势。从代码被编译器接受的程度而言，它们更加稳定可靠。当然，普通函数在C++中也是非常实用的，但是就有效使用STL而言，函数对象通常更加实用一些。
