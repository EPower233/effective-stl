# 第49条：学会分析与STL相关的编译器诊断信息。

STL允许在定义一个`vector`容器的同时指定它的大小：

```cpp
vector<int> v(10);                       // 创建一个size为10的vector
```

`string`的行为与`vector`非常相似，所以你可能期望写出这样的语句来：

```cpp
string s(10);                            // 试图创建一个size为10的string
```

遗憾的是，它不能通过编译。`string`没有这样的带单个`int`实参的构造函数。下面是我的一个STL平台针对此错误给出的诊断消息：

```text
example.cpp(20): error C2664: '__thiscall std::basic_string<char,struct
std::char_traits<char>,class std::allocator<char>
>::std::basic_string<char,struct std::char_traits<char>,class
std::allocator<char> >(const class std::allocator<char> &)' : cannot convert
parameter 1 from 'const int' to 'const class std::allocator<char> &'

Reason: cannot convert from 'const int' to 'const class std::allocator<char>'

No constructor could take the source type, or constructor overload
resolution was ambiguous
```

够混乱的吧！错误消息的第一部分看起来更像是一只猫爬过键盘时打出来的字符串；第二部分又神秘地引用了一个在源程序中从未提及的分配子；第三部分指出了构造函数的调用是错误的。当然，第三部分是正确的，但我们还是先把注意力集中在猫爬的结果上，因为这是你在使用`string`的过程中经常会看到的诊断信息。

`string`不是一个类，它是一个`typedef`。特别地，它是下面的`basic_string`实例的类型定义：

```cpp
basic_string<char, char_traits<char>, allocator<char> >
```

这是因为在C++中，字符串的概念已经被泛化成一组具有任意字符特征（“traits”）的任意字符类型的序列，而且它的存储空间可以由任意的分配子来分配。C++中所有与`string`类似的类型实际上都是`basic_string`模板的实例，所以大多数C++编译器在输出与`string`被误用有关的诊断信息时往往会引用到`basic_string`类型。（有少数编译器非常友好，它们能够在诊断信息中使用`string`这个名字，但大多数编译器不会这样做。）通常情况下，编译器输出的诊断信息会显式地指明`basic_string`（以及辅助模板`char_traits`和`allocator`）位于std名字空间中，所以我们常常会看到，在与`string`有关的错误诊断信息中提到了这样的类型：

```cpp
std::basic_string<char, std::char_traits<char>, std::allocator<char> >
```

这与前面的编译器诊断信息中用到的类型已经非常接近了，但不同编译器的输出信息可能会有一些变化。我所使用的另外一个STL平台按下面的方式来表示`string`：

```cpp
basic_string<char, string_char_traits<char>, __default_alloc_template<false,0> >
```

名称`string_char_traits`和＿`default_alloc_template`不属于C++标准，但这就是现实。有些STL实现会偏离C++标准。如果你不喜欢自己所使用的STL实现偏离C++标准，那么可以考虑换用其他的STL实现。[第50条](item-50.md)中介绍了一些可供你选择的STL实现。

不管一条诊断信息用什么方式来引用`string`，简化诊断信息的技术都是一样的：用全程替换的办法，将`basic_string`长长的类型名替换为文本“`string`”。如果正在使用的是一个命令行编译器，那么通过像sed这样的程序或者像perl、python或ruby这样的脚本语言，很容易就可以做到这一点。（你可以在Zolman的文章“An STL Error Message Decryptor for Visual C++”<sup>[［26］](references.md#ref-26)</sup>中找到这样的脚本例子。）对于前面提到的编译器诊断信息，我们使用全程替换，将以下字符串替换为`string`：

```cpp
std::basic_string<char, struct std::char_traits<char>, class std::allocator<char> >
```

则最终得到的结果如下：

```text
example.cpp(20): error C2664: '__thiscall string::string(const class
std::allocator<char> &)' : cannot convert parameter 1 from 'const int' to
'const class std::allocator<char> &'
```

这使我们能够很清楚地看到，错误的原因在于传递给`string`构造函数的参数类型。尽管这段信息仍然神秘地引用了`allocator<char>`，但是，通过检查`string`的构造函数，你可以很容易地发现，`string`没有这样一个只带单个`int`参数的构造函数。

顺便提一下，这里的诊断信息之所以神秘地引用了一个分配子，原因在于每个标准容器都包含一个只带一个分配子参数的构造函数。对于`string`的情形，这是其3个构造函数中唯一一个可以接受单个实参的构造函数，因此，编译器认为你试图调用的构造函数就是这个只带一个分配子参数的构造函数。由于编译器作出了错误的判断，于是诊断信息就有可能产生误导。事实就是这样的。

至于那个只带一个分配子作为参数的构造函数，最好不要使用它。因为一旦你使用了这个构造函数，那就很容易会导致同种类型的容器具有不等价的分配子。一般来说，这是很不好的情况。至于其中的原因，请参阅[第11条](item-11.md)。

现在我们来尝试分析一条更具挑战性的诊断信息。假设你正在实现一个电子邮件程序，它允许用户使用昵称而不是邮件地址来引用其他人。举例来说，这样就可以使用“The Big Cheese”（大人物）这个昵称来引用美国总统的邮件地址（可能是president@whitehouse.gov）。这样的程序可能会使用一个映射表来实现从昵称到邮件地址之间的映射关系，并且可能会提供一个成员函数showEmailAddress来显示与给定昵称关联的邮件地址：

```cpp
class NiftyEmailProgram {
private:
    typedef map<string, string> NicknameMap;
    NicknameMap nicknames;                  // 从昵称到邮件地址的映射
public:
    ...
    void showEmailAddress(const string& nickname) const;
};
```

在showEmailAddress函数中，你需要找到与特定昵称相关联的映射表条目，所以你可能会这样编写代码：

```cpp
void NiftyEmailProgram::showEmailAddress(const string& nickname) const
{
    ...
    NicknameMap::iterator i = nicknames.find(nickname);
    if (i != nicknames.end()) ...
    ...
}
```

但是，编译器不接受上面的代码，这一次它有充分的理由，但是这个理由并不那么显而易见。为了帮助你找出错误，一个STL平台给出了以下的诊断信息：

```text
example.cpp(17) : error C2440: 'initializing' : cannot convert from 'class std::_Tree<class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> >,struct
std::pair<class std::basic_string<char,struct std::char_traits<char>,class
std::allocator<char> > const ,class std::basic_string<char,struct
std::char_traits<char>,class std::allocator<char> > >,struct std::map<class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> >,class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> >,struct
std::less<class std::basic_string<char,struct std::char_traits<char>,class
std::allocator<char> > >,class std::allocator<class std::basic_string<char,struct
std::char_traits<char>,class std::allocator<char> > > >::_Kfn,struct std::less<class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> > >,class
std::allocator<class std::basic_string<char,struct std::char_traits<char>,class
std::allocator<char> > > >::const_iterator' to 'class std::_Tree<class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> >,struct
std::pair<class std::basic_string<char,struct std::char_traits<char>,class
std::allocator<char> > const ,class std::basic_string<char,struct
std::char_traits<char>,class std::allocator<char> > >,struct std::map<class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> >,class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> >,struct
std::less<class std::basic_string<char,struct std::char_traits<char>,class
std::allocator<char> > >,class std::allocator<class std::basic_string<char,struct
std::char_traits<char>,class std::allocator<char> > > >::_Kfn,struct std::less<class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> > >,class
std::allocator<class std::basic_string<char,struct std::char_traits<char>,class
std::allocator<char> > > >::iterator'

No constructor could take the source type, or constructor overload resolution was
ambiguous
```

这条诊断信息足有2095个字符长，实在令人望而生畏，但这还不是我所见过的最坏的情形，有一个我非常钟爱的STL平台竟然针对这个例子给出了一条4812个字符的诊断信息！诚如你所猜测，这样的出错消息绝对不会是我喜欢上这个STL平台的理由。

现在我们来简化这条消息，使得它更易于理解。我们已经学会了把与`basic_string`相关的长字符串替换成`string`，结果如下：

```text
example.cpp(17) : error C2440: 'initializing' : cannot convert from 'class
std::_Tree<class string,struct std::pair<class string const ,class string
>,struct std::map<class string,class string,struct std::less<class string
>,class std::allocator<class string > >::_Kfn,struct std::less<class string
>,class std::allocator<class string > >::const_iterator' to 'class
std::_Tree<class string,struct std::pair<class string const ,class string
>,struct std::map<class string,class string,struct std::less<class string
>,class std::allocator<class string > >::_Kfn,struct std::less<class string
>,class std::allocator<class string > >::iterator'

No constructor could take the source type, or constructor overload
resolution was ambiguous
```

这下好多了，只剩下745个字符。现在我们可以真正地分析这条诊断信息了。一个可能引起我们注意的地方是模板`std::_Tree`。C++标准中从未提到过一个名为`_Tree`的模板，但是在我们的记忆中，像这种以下划线开始并紧跟一个大写字母的名称通常是保留给系统实现者使用的，因此，这是一个STL内部使用的模板。

实际上，几乎所有的STL实现都会使用一些内部定义的模板来实现标准的关联容器（`set`、`multiset`、`map`以及`multimap`）。就如同使用`string`的源代码通常会导致在诊断信息中提及`basic_string`一样，使用标准关联容器的源代码通常会导致在诊断信息中提及某个内部使用的树模板。在本例中，这个树模板被称为`_Tree`，其他的一些STL实现可能会使用＿tree或者＿`rb_tree`，后者反映出该STL实现使用了红黑树结构（红黑树是平衡树结构的一种形式，也是STL实现经常使用的一种数据结构）。

我们先把`_Tree`结构放一下，上面的诊断信息中还提到了一种我们应该认识的类型：`std::map`&lt;`class` `string`, `class` `string`, struct `std::less<class string>`, `class` `std::allocator<class string>` &gt;。这恰好是我们正在使用的`map`类型，只不过其中的比较函数类型和分配子类型被显式地表示了出来而已（我们在定义`map`的时候没有指定比较函数类型和分配子类型）。如果我们用NicknameMap来代替上面这个`map`类型的话，那么这条错误消息就会变得更加容易理解了，如下所示：

```text
example.cpp(17) : error C2440: 'initializing' : cannot convert from 'class
std::_Tree<class string,struct std::pair<class string const ,class string
>,struct NicknameMap::_Kfn,struct std::less<class string >,class
std::allocator<class string > >::const_iterator' to 'class std::_Tree<class
string,struct std::pair<class string const,class string >,struct
NicknameMap::_Kfn,struct std::less<class string >,class std::allocator<
class string > >::iterator'

No constructor could take the source type, or constructor overload
resolution was ambiguous
```

错误消息更短了，但仍然不是很清晰。我们需要对`_Tree`结构做专门的处理。因为`_Tree`结构是与特定的STL实现相关的，所以要想了解它的模板参数的含义，唯一的途径就是查看源代码，但是除非万不得已，否则我们不应该去翻出与特定实现相关的源代码。我们不妨先尝试着将所有传递给`_Tree`模板的内容统统替换成SOMETHING，看看会有怎样的效果：

```text
example.cpp(17) : error C2440: 'initializing' : cannot convert from 'class
std::_Tree<SOMETHING >::const_iterator' to 'class
std::_Tree<SOMETHING >::iterator'

No constructor could take the source type, or constructor overload
resolution was ambiguous
```

这是我们完全能够理解的。原来编译器是在抱怨我们试图将一个`const_iterator`转换成一个`iterator`！这显然违背了`const`的正确性。现在我们再回头看一看出错的代码，其中编译器抱怨的那一行语句我特别标出来了：

```cpp{13}
class NiftyEmailProgram {
private:
    typedef map<string, string> NicknameMap;
    NicknameMap nicknames;
public:
    ...
    void showEmailAddress(const string& nickname) const;
};

void NiftyEmailProgram::showEmailAddress(const string& nickname) const
{
    ...
    NicknameMap::iterator i = nicknames.find(nickname);
    if (i != nicknames.end()) ...
    ...
}
```

唯一可能的解释是，我们试图用`map::find`函数返回的`const_iterator`来初始化`iterator`变量i。但这看起来有些怪异，因为我们调用的是nicknames对象的`find`成员函数，而nicknames是一个非`const`的对象，所以，`find`应该返回一个非`const`的`iterator`才对。

再仔细看一下。nicknames确实被声明为一个非`const`的`map`，但showEmailAddress却是一个`const`成员函数；在一个被声明为`const`的成员函数内部，该类的所有非静态数据成员都自动被转变为相应的`const`类型！所以，在showEmailAddress函数内部，nicknames是一个`const`的`map`！于是，上面的诊断信息就变得再清晰不过了：我们企图产生一个指向`map`的`iterator`，同时又承诺不会修改`map`的任何状态。为了修正这个问题，我们或者将i声明为`const_iterator`，或者将showEmailAddress函数声明为一个非`const`的成员函数。这两种解决方案都要比读懂那段冗长晦涩的错误消息容易多了。

在本条款中，我已经介绍了通过文本替换来降低错误消息复杂度的办法，但是，一旦你有了一些实践经验之后，大多数情况下你只需在脑子里执行这种替换即可。我不是一个音乐家（甚至我都不会熟练地调节收音机），但是有人告诉我，好的音乐家通常能够一目十行地阅读五线谱，他们根本不需要盯着单独的音符。与此类似，经验丰富的STL程序员也具备这样的技能。他们能够下意识地将`std::basic_string`&lt;`char`,sturct `std::char_traits<char>`,`class` `std::allocator<char>` &gt;翻译成`string`而不需要特别的思考。你也将会具备这种技能，但在此之前，你要记住，通过将冗长的模板类型名替换成短的名字，你总是可以简化编译器的诊断信息。而且在大多数情况下，只需简单地将类型定义的展开形式替换成你正在使用的类型定义名称就可以了，正如在上面的例子中将`std::map`&lt;`class` `string`, `class` `string`, struct `std::less< class string>`,`class` `std::allocator<class string>` &gt;替换成NicknameMap一样。

这里还有一些其他的技巧，也许对你分析与STL相关的诊断信息会有所帮助：

- `vector`和`string`的迭代器通常就是指针，所以当错误地使用了`iterator`的时候，编译器的诊断信息中可能会引用到指针类型。例如，如果源代码中引用了`vector<double>::iterator`，那么编译器的诊断信息中极有可能就会提及`double*`指针。（如果你使用的是STLport的STL实现并且在调试模式下运行，则情形会有所不同，因为这时候`vector`和`string`的迭代器不是指针。关于STLport及其调试模式的相关信息，请参阅[第50条](item-50.md)。）
- 如果诊断信息中提到了`back_insert_iterator`、`front_insert_iterator`或者`insert_iterator`，则几乎总是意味着你错误地调用了`back_inserter`、`front_inserter`或者inserter。（`back_inserter`返回一个`back_insert_iterator`类型的对象，`front_inserter`返回一个`front_insert_iterator`类型的对象，而inserter返回一个`insert_iterator`类型的对象。关于这些插入迭代器的用法，请参阅[第30条](item-30.md)。）如果你并没有直接调用这些函数，则一定是你所调用的某个函数直接或者间接地调用了这些函数。
- 类似地，如果诊断信息中提到了binder1st或者binder2nd，那么你可能是错误地使用了`bind1st`和`bind2nd`。（`bind1st`返回一个类型为binder1st的对象，而`bind2nd`则返回一个类型为binder2nd的对象。）
- 输出迭代器［如`ostream_iterator`、`ostreambuf_iterator`（见[第29条](item-29.md)），以及那些由`back_inserter`、`front_inserter`和inserter函数返回的迭代器］在赋值操作符内部完成其输出或者插入工作，所以，如果在使用这些迭代器的时候犯了错误，那么你所看到的错误消息中可能会提到与赋值操作符有关的内容。为了直观地看到这种情况，你可以试着编译以下的代码：

```cpp
vector<string*> v;                         // 试图将string *指针的容器
copy(v.begin(), v.end(),                   // 按照string对象进行输出
     ostream_iterator<string>(cout, "\n"));
```

- 如果你得到的错误消息来源于某一个STL算法的内部实现（例如，引起错误的源代码在&lt;algorithm&gt;中），那也许是你在调用算法的时候使用了错误的类型。例如，你可能使用了不恰当的迭代器类型。为了看清楚这样的用法错误是如何被报告的，你可以试着编译以下的代码：

```cpp
list<int>::iterator i1, i2;                // 将一个双向迭代器传递给
sort(i1, i2);                              // 一个需要随机访问迭代器
                                           // 的算法
```

- 如果你正在使用一个很常见的STL组件，比如`vector`、`string`或者`for_each`算法，但是从错误消息来看，编译器好像对此一无所知，那么可能是你没有包含相应的头文件。正如[第48条](item-48.md)中所述，在一个STL平台上能够顺利编译的代码，在移植到一个新的STL平台上时可能会出现这样的问题。
