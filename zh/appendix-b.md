# 附录B 对Microsoft的STL平台的说明

在本书开篇的时候，我把术语“STL平台”定义为特定的编译器和特定的STL实现的组合。如果你正在使用的是Microsoft Visual C++编译器的第6版或者更早的版本（即随着Microsoft Visual Studio 6或者更早版本一起发行的编译器），那么了解编译器和STL库之间的区别就显得尤为重要，原因在于，有时候一个编译器超过了它随带的STL实现所需要的编译能力。在本附录中，我介绍了老版本的Microsoft STL平台的一个重要缺点，同时也提供了相应的解决方案，通过这个方案可以进一步提高你的STL经验。

下面的信息主要针对那些使用Microsoft Visual C++(MSVC) version 4～6的开发人员。如果你正在使用Visual C++ .NET，那么你的STL平台不存在下文所讲述的问题，所以你可以忽略本附录。

## STL中的成员函数模板

假设有两个存放`Widget`的`vector`，并且希望把一个`vector`中的`Widget`复制到另一个`vector`的尾部。这项任务非常简单，只需使用区间形式的`vector`成员函数`insert`即可（见[第5条](item-05.md)）：

```cpp
vector<Widget> vw1, vw2;
...
vw1.insert(vw1.end(), vw2.begin(), vw2.end());  // 把vw2中的Widget复制到vw1的尾部
```

如果是一个`vector`和一个`deque`，则可以使用同样的做法：

```cpp
vector<Widget> vw;
deque<Widget> dw;
...
vw.insert(vw.end(), dw.begin(), dw.end());      // 把dw中的Widget复制到vw的尾部
```

实际上，不管被复制的对象位于哪种类型的容器中，你都可以这样做。即使是自定义的容器，也不例外：

```cpp
vector<Widget> vw;
...
list<Widget> lw;
...
vw.insert(vw.begin(), lw.begin(), lw.end());    // 把lw中的Widget复制到vw的前部
set<Widget> sw;
...
vw.insert(vw.begin(), sw.begin(), sw.end());    // 把sw中的Widget复制到vw的前部
template<typename T,                            // 与STL兼容的自定义
         typename Allocator = allocator<T> >    // 容器模板
class SpecialContainer {...};
SpecialContainer<Widget> scw;
...
vw.insert(vw.end(), scw.begin(), scw.end());    // 把scw中的Widget复制到vw的尾部
```

因为`vector`的区间成员函数`insert`本身并不是一个函数，所以这种灵活性是可能的。事实上，`insert`是一个成员函数模板，因此针对任何一种迭代器类型，它都可以被实例化，从而生成一个特殊的区间函数`insert`。对于`vector`，C++标准声明`insert`模板如下：

```cpp
template<class T, class Allocator = allocator<T> >
class vector {
public:
    ...
    template <class InputIterator>
    void insert(iterator position, InputIterator first, InputIterator last);
    ...
};
```

每一个标准容器都必须提供这样的模板化成员函数`insert`。对于区间形式的容器构造函数和区间形式的`assign`成员（都曾在[第5条](item-05.md)中讨论过），C++标准也要求类似的成员函数模板。

## MSVC version 4～6

不幸的是，随着MSVC version 4～6一起发行的STL库并没有声明这些成员函数模板。该库最初是为MSVC version 4开发的，而该版本的编译器缺乏对成员函数模板的支持，当然，那个时候几乎所有的C++编译器都没有这样的特性。而在从MSVC4到MSVC6的发展过程中，编译器加入了对成员函数模板的支持，但由于在这个过程中一直没有直接涉及这些模板，所以Microsoft的STL库并没有实质性的变化。

因为随MSVC4～6一起发行的STL实现是专门为这种缺少成员函数模板支持的编译器而设计的，所以，STL库的作者用一个特殊的函数来替代每一个模板，以此来近似地模仿模板的功能。这个特殊的函数只接受来自同一个容器类型的迭代器。例如，对于`insert`来说，成员函数模板被下面的函数所取代：

```cpp
void insert(iterator position,               // “iterator”是容器的
            iterator first, iterator last);  // 迭代器类型
```

有了这种限制形式的区间成员函数以后，从一个`vector<Widget>`到另一个`vector<Widget>`，或者从一个`list<int>`到另一个`list<int>`执行区间形式的`insert`都是允许的，但是从一个`vector<Widget>`到一个`list<Widget>`，或者从一个`set<int>`到一个`deque<int>`则是不可能的。甚至从一个`vector<long>`到一个`vector<int>`要想执行区间形式的`insert`（或者`assign`，或者构造过程）都是不可能的，这是因为，`vector<long>::iterator`与`vector<int>::iterator`不是同一种类型。所以，最终的结果是，下面本来完全合法的代码在MSVC4～6上将无法通过编译：

```cpp
istream_iterator<Widget> begin(cin), end;  // 创建两个迭代器begin和end，
                                           // 用于从cin中读入Widget（见第6条）
vector<Widget> vw(begin, end);             // 将cin的Widget读入vw中（同样参见第6条），
                                           // 在MSVC4~6上不能编译
list<Widget> lw;
...
lw.assign(vw.rbegin(), vw.rend());         // 将vw的内容赋给lw，但顺序相反；
                                           // 在MSVC4~6上不能编译
SpecialContainer<Widget> scw;
...
scw.insert(scw.end(), lw.begin(), lw.end());  // 将lw中的Widget插入到scw的尾部；
                                              // 在MSVC4~6上不能编译
```

现在，如果你必须使用MSVC4～6，那该怎么办呢？这要取决于你正在使用的MSVC的版本，以及你是否一定要使用编译器随带的那个STL实现。

## 针对MSVC4～5的解决方案

再看一看下面这段无法在MSVC4～6中通过编译的例子代码：

```cpp{1,4,7}
vector<Widget> vw(begin, end);               // 在MSVC4~6的STL实现中，被拒绝
list<Widget> lw;
...
lw.assign(vw.rbegin(), vw.rend());           // 也被拒绝
SpecialContainer<Widget> scw;
...
scw.insert(scw.end(), lw.begin(), lw.end()); // 同样
```

虽然这些调用看起来迥然各异，但它们失败的理由却是一样的：由于STL实现中没有提供成员函数模板。对于这些调用，有一个很简单的解决方案：使用`copy`算法以及插入迭代器（见[第30条](item-30.md)）。例如，针对上面的例子，可以改正如下：

```cpp{3,7,10,11}
istream_iterator<Widget> begin(cin), end;
vector<Widget> vw;                            // 使用默认构造的vw，
copy(begin, end, back_inserter(vw));          // 然后将cin中的Widget复制到vw中
list<Widget> lw;
...
lw.clear();                                   // 清空原来的Widget；
copy(vw.rbegin(), vw.rend(), back_inserter(lw)); // 将vw的Widget按相反的顺序复制到lw中
SpecialContainer<Widget> scw;
...
copy(lw.begin(), lw.end(),                    // 将lw的Widget复制
     inserter(scw, scw.end()));               // 到scw的尾部
```

对于MSVC4～5所带的STL库，我鼓励你使用这种基于`copy`和插入迭代器的方案，但是要小心！请不要掉入这个方案本身的陷阱，别忘了，它们只不过是解决问题的一个方案。正如[第5条](item-05.md)所述，使用`copy`算法几乎总是不如使用一个区间成员函数，所以，一旦你有机会将你的STL平台升级到一个支持成员函数模板的STL平台上，那么就不要再使用`copy`了，使用区间成员函数才是正确的途径。

## 针对MSVC6的另一种解决方案

你当然也可以在MSVC6中使用针对MSVC4～5的解决方案，但是，对于MSVC6，还有另一种方案可供选择。MSVC4～5的编译器并不支持成员函数模板，所以，缺少成员函数模板的STL实现实在是无奈之举。而MSVC6的情形则有所不同，因为MSVC6的编译器支持成员函数模板。因此，合理的做法是，用一个提供了C++标准所要求的那些成员函数模板的STL实现，来代替MSVC6本身所带的STL。

[第50条](item-50.md)提到了SGI和STLport都提供了可以免费下载的STL实现，而且，这两个STL实现都将MSVC6作为它们的一个目标编译器。你也可以从Dinkumware购买最新的与MSVC兼容的STL实现。每一种选择都各有优缺点。

SGI和STLport的STL实现都是免费的，我不清楚你是否知道，这意味着这样的软件将没有任何官方的技术支持。而且，因为SGI和STLport在设计STL库的时候，其目标是要兼容于各种编译器，所以你可能需要手工配置STL实现才能在MSVC6下工作。特别是，你可能需要显式地打开支持成员函数模板的选项，这是因为SGI和／或STLport在与许多编译器一起工作的时候，默认情况下该选项可能没有被打开。你可能还要担心是否可以链接其他的MSVC6库（特别是DLL），包括那些涉及线程模型和调试模式的库（它们可能还需要确保正确的编译设置）。

如果这样的工作已经让你不堪忍受了，或者你知道你的工作环境不适合使用免费软件，那么你可能希望进一步看看Dinkumware提供的针对MSVC6的STL库。它可以与MSVC6本身的STL兼容，并且尽可能地利用了MSVC6（作为一个STL平台）与C++标准的一致性。由于MSVC6本身所带的STL也是Dinkumware开发的，所以用Dinkumware最新的STL实现来替换MSVC6的STL自然会有得天独厚的优势，替换过程可以做到非常温和。读者要想了解有关Dinkumware STL实现的更多信息，请访问该公司的Web站点：`http://www.dinkumware.com/`。

无论你选择了SGI的STL，还是STLport的STL，或者Dinkumware的STL实现来替换MSVC6本身的STL，你所得到的都不仅仅是成员函数模板。你还可以绕过原来库中的其他一些问题，比如`string`没有声明`push_back`。而且，你还得到了一些很有用的STL扩展，包括散列容器（见[第25条](item-25.md)）和单向链表（`slist`）。SGI和STLport的STL实现还提供了许多非标准的函数子类，比如select1st和select2nd（见[第50条](item-50.md)）。

即使你已经受制于MSVC6本身随带的STL实现了，访问一下Dinkumware的Web站点仍然是值得的。该站点列出了MSVC6的库实现中所有已知的错误，并且解释了如何修改你的库代码以便减少它的缺点。当然，无须我多说，你也一定很清楚，编辑STL库的头文件是很冒险的；如果你陷入了这样的麻烦中，请不要怪罪我。
