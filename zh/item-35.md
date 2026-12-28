# 第35条：通过`mismatch`或`lexicographical_compare`实现简单的忽略大小写的字符串比较。

STL新手最经常问到的问题之一是，如何用STL实现忽略大小写的字符串比较。这看起来是一个简单的问题。忽略大小写的字符串比较说容易也容易，说困难也困难，具体取决于你所要求的通用性到底怎么样。如果你并不打算考虑国际化的问题，只要实现像strcmp这样的功能，那就非常容易。但是如果你想支持strcmp所不能处理的多种语言的字符串（例如，字符串中含有除英语之外的任何一种语言的文字），或者程序使用了一种地域语言而不是默认语言，则这项任务就很困难了。

在本条款中，我将讨论容易的版本，因为它已经足以证明用STL可以完成这样的任务。（困难的版本其实与STL关系并不大，相反，它涉及许多与地域有关的问题，关于这些地域问题请参阅附录A。）为了使这个容易的任务更具挑战性，我将处理它两次。当程序员需要忽略大小写的字符串比较功能的时候，他们往往需要两个不同的调用接口：一个与strcmp很类似（将返回一个负数、零或者正数），另一个与`operator<`很类似（将返回`true`或者`false`）。因此，我将演示如何用STL来实现这两个接口。

首先，我们需要一种办法来判断两个字符是否相同，而不去管它们的大小写。如果考虑国际化的问题，这就相当复杂。下面的字符比较函数是一个简化了的方案，它与strcmp的字符串比较方法很相似。由于我在本条款中只考虑strcmp方法所适用的字符串，并不考虑国际化的问题，所以这个函数也就足够了。

```cpp
int ciCharCompare(char c1, char c2)      // 忽略大小写地比较字符c1和c2。
{                                        // 如果c1<c2，返回−1；如果c1>c2，
                                         // 返回1；如果c1==c2，返回0
    int lc1 = tolower(static_cast<unsigned char>(c1));  // 看下面关于这两
    int lc2 = tolower(static_cast<unsigned char>(c2));  // 条语句的说明
    if (lc1 < lc2) return -1;
    if (lc1 > lc2) return 1;
    return 0;
}
```

这个函数会像strcmp那样，根据c1和c2之间的关系返回一个负数、零或者正数。但与strcmp不同的是，ciCharCompare在比较之前把两个参数都转换为小写形式。这就使得该函数成为忽略大小写的比较函数。

如同&lt;cctype&gt;（或&lt;ctype.h&gt;）中的很多函数一样，tolower的参数和返回值都是`int`，但是，除非该`int`值是EOF，否则它的值必须可以用`unsigned` `char`来表示。在C和C++中，`char`可能是有符号的，也可能是无符号的（取决于具体的编译器实现）。当`char`有符号时，确保它的值可以用`unsigned` `char`来表达的唯一办法是，在调用tolower之前将它强制转换成一个`unsigned` `char`。这也正解释了上述代码中`static_cast`的作用（如果`char`已经是无符号的了，那么`static_cast`没有什么作用），同时也解释了为什么用`int`而不是`char`来保存tolower的返回值。

有了ciCharCompare之后，我们很容易就可以写出接口（即两个忽略大小写的字符串比较函数）中的第一个函数。这个函数不妨称为ciStringCompare，它根据两个字符串之间的关系返回一个负数、零或者正数。它建立在`mismatch`算法的基础上，因为`mismatch`将标识出两个区间中第一个对应值不相同的位置。

在调用`mismatch`之前，我们必须先要满足它的前提条件。特别是，如果两个字符串的长度不一样，那么我们必须把短的字符串作为第一个区间传入。因此，我们把实际的比较工作放到一个名为ciStringCompareImpl的函数中，并且让ciStringCompare只是简单地确保传入的实参有正确的顺序；如果两个实参必须要交换顺序的话，则需要调整ciStringCompareImpl的返回值。

```cpp
int ciStringCompareImpl(const string& s1,     // 该函数的实现见下面
                        const string& s2);
int ciStringCompare(const string& s1, const string& s2)
{
    if (s1.size() <= s2.size()) return ciStringCompareImpl(s1, s2);
    else return -ciStringCompareImpl(s2, s1);
}
```

在ciStringCompareImpl中，最繁重的工作是由`mismatch`完成的。它返回一对迭代器，指示了这两个区间中对应字符第一次比较失败的位置：

```cpp{6}
int ciStringCompareImpl(const string& s1, const string& s2)
{
    typedef pair<string::const_iterator,    // PSCI=“pair of
                 string::const_iterator> PSCI; // string::const_iterator”

    PSCI p = mismatch(                      // 关于为什么用not2 的
        s1.begin(), s1.end(),               // 解释请看下文，关于
        s2.begin(),                         // ptr_fun请参阅第41条
        not2(ptr_fun(ciCharCompare)));

    if (p.first == s1.end()) {              // 如果为true，要么s1和s2
        if (p.second == s2.end()) return 0; // 相等，或者s1比s2短
        else return -1;
    }
    return ciCharCompare(*p.first, *p.second); // 字符串之间的关系和这两个
}                                              // 不匹配的字符之间的关系相同
```

这里的代码注释很清楚地说明了每一步在做什么。可以这么说，一旦你知道了字符串之间第一个不同字符的位置，你就很容易判断哪个字符串在另一个的前面。唯一看起来有点古怪的是传给`mismatch`的判别式`not2`(`ptr_fun`(ciCharCompare))。这个判别式负责在两个字符匹配时返回`true`，因为当判别式返回`false`时`mismatch`会停下。我们不能直接使用ciCharCompare，因为它返回-1、1或者0，而且当两个字符匹配的时候它返回0。如果我们使用ciCharCompare作为`mismatch`的判别式，那么C++将会把它的返回类型转换成`bool`。当然，0转换成`bool`的等价值是`false`，这和我们想要的结果完全相反。同样，如果ciCharCompare返回-1或者1，则将被转换成`true`，因为在C中，所有的非零整数值都被认为是`true`。而这也和我们想要的结果完全相反。为了修正这个语义颠倒的错误，我们把`not2`放在ciCharCompare的前面，这样就可以得到我们想要的结果了。

ciStringCompare的第二种实现方法将产生一个很常用的STL判别式；像这样的函数可以被用作关联容器中的比较函数。这种实现短小精悍，因为我们所需要做的只是修改ciCharCompare，使它成为一个具有判别式接口的字符比较函数，然后把执行字符串比较的工作交给STL中名字第二长的算法`lexicographical_compare`：

```cpp{9}
bool ciCharLess(char c1, char c2)        // 返回在忽略大小写的情况下，c1
{                                       // 是否在c2之前；第46条将说
    return                              // 明为什么用函数对象更适合
        tolower(static_cast<unsigned char>(c1)) <
        tolower(static_cast<unsigned char>(c2));
}
bool ciStringCompare(const string& s1, const string& s2)
{
    return lexicographical_compare(s1.begin(), s1.end(),  // 关于此算法的
                                   s2.begin(), s2.end(),  // 讨论见下文
                                   ciCharLess);
}
```

这里我就不卖关子了，还是明白告诉你为好：STL中名称最长的算法是`set_symmetric_difference`。

如果你熟悉`lexicographical_compare`的行为，那么上面的代码再清楚不过了。如果你不熟悉，那么你看它可能就像看混凝土一样。不过没关系，把混凝土变成玻璃并不难。

`lexicographical_compare`是strcmp的一个泛化版本。不过，strcmp只能与字符数组一起工作，而`lexicographical_compare`则可以与任何类型的值的区间一起工作。而且，strcmp总是通过比较两个字符来判断它们的关系是相等、小于还是大于，而`lexicographical_compare`则可以接受一个判别式，由该判别式来决定两个值是否满足一个用户自定义的准则。

在上面的调用中，`lexicographical_compare`根据ciCharLess的结果，找出s1和s2中字符不相同的第一个位置。如果在某个位置上，ciCharLess返回`true`，则`lexicographical_compare`就得出结论：如果在这个位置上，第一个字符串中的字符比第二个字符串中相应的字符更靠前，则第一个字符串比第二个字符串靠前，即在它的前面。就如同strcmp一样，`lexicographical_compare`认为等值的区间是相等的，因此对于这样的两个区间，它会返回`false`——第一个区间并不在第二个区间的前面。同样地，如果在找到不同的值之前，第一个区间就已经结束了，那么`lexicographical_compare`将返回`true`：一个前缀比任何一个以它为前缀的区间更靠前。

关于`mismatch`和`lexicographical_compare`已经讲得够多了。虽然我在本书中把焦点集中在可移植性上，但是，忽略大小写的字符串比较函数也普遍存在于标准C库的非标准扩展中，如果我不提及这一点的话，就显得有点不负责任了。这些忽略大小写的字符串比较函数往往具有像strcmp或者strcmpi这样的名字，而且它们在国际化支持方面也不会比本条款中的函数更好。如果你愿意牺牲一点移植性，并且你知道你的字符串中不会包含内嵌的空字符，而且你不考虑国际化支持，那么你可能会发现，实现一个忽略大小写的字符串比较函数最容易的方法根本就不需要使用STL。相反，你可以把两个`string`转化成`const` `char*`指针（见[第16条](item-16.md)），然后调用strcmp或strcmpi：

```cpp{3}
int ciStringCompare(const string& s1, const string& s2)
{
    return stricmp(s1.c_str(), s2.c_str());   // 在你的系统中，这个函数
}                                            // 的名字不一定是stricmp
```

有人可能会把这认为是一种取巧，但是，strcmp/strcmpi通常是被优化过的，它们在长字符串的处理上一般要比通用算法`mismatch`和`lexicographical_compare`快得多。如果对你来说这很重要，那么，你也许并不在意用非标准的C函数来代替标准的STL算法。有时候，最有效使用STL的途径是认识到其他的途径更加有效。
