# 第20条：为包含指针的关联容器指定比较类型。

假定你有一个包含`string*`指针的`set`，你把一些动物的名字插入到该集合中：

```cpp
set<string*> ssp;                                        // ssp=“set of string ptrs”
ssp.insert(new string("Anteater"));
ssp.insert(new string("Wombat"));
ssp.insert(new string("Lemur"));
ssp.insert(new string("Penguin"));
```

然后写了下面的代码以打印该集合的内容，期望这些字符串是以字母顺序排列的。毕竟，`set`会使自己的内容保持顺序。

```cpp
for (set<string*>::const_iterator i = ssp.begin();       // 你期望看到：
     i != ssp.end();                                     // “Anteater”，
     ++i)                                                // “Lemur”，
    cout << *i << endl;                                  // “Penguin”，
                                                         // “Wombat”
```

注释中指出了你所期望看到的结果，但是你压根儿就看不到。相反，你看到的将是4个十六进制数——它们是指针的值。因为集合中包含的是指针，所以，\*i不是一个`string`，而是一个指向`string`的指针。把这作为一个教训，你提醒自己遵从[第43条](item-43.md)的建议，避免编写自己的循环。如果换一种方式，使用`copy`算法：

```cpp
copy(ssp.begin(), ssp.end(),                      // 把ssp中的字符串复制到cout
     ostream_iterator<string>(cout, "\n"));       // （但这不能通过编译）
```

那么你不仅是少敲了一些字符，你很快还会发现自己的错误，因为这里的`copy`调用根本就不能编译。ostream `iterator`需要知道将要被打印的对象的类型，当你告诉它是一个`string`时（作为一个模板参数传入），编译器检测到该类型和ssp所存储的类型不一致（那里是`string*`），从而拒绝编译这段代码。类型安全在这里又得了一分。

如果你生气地把显式循环中的\*i改为\*\*i，那么你可能会得到想要的输出，但更大的可能是得不到。没错，动物的名称将会被打印出来，但它们以字母顺序出现的概率仅为1/24。ssp会按顺序保存它的内容，但因为它包含的是指针，所以会按照指针的值进行排序，而不是按字符串的值。4个指针的值共有24种可能的排列方式，所以对要存储的指针会有24种可能的排列。这样，你看到这些字符串以字母顺序排列的可能性为1/24。[^2]

为了解决这个问题，请记住

```cpp
set<string*> ssp;
```

是下面代码的缩写

```cpp{1}
set<string*, less<string*> > ssp;
```

最精确地说，它是下面代码的缩写

```cpp{1}
set<string*, less<string*>, allocator<string*> > ssp;
```

但是分配子与我们在本条款中讨论的问题无关，所以我们将不考虑它。

如果你想让`string*`指针在集合中按字符串的值排序，那么你不能使用默认的比较函数子类(functor `class`)`less<string*>`。你必须自己编写比较函数子类，该类的对象以`string*`指针为参数，并按照它们所指向的`string`的值进行排序。就像这样：

```cpp
struct StringPtrLess:
    public binary_function<const string*,             // 采用该基类的原因见第 40 条
                           const string*,
                           bool> {
    bool operator()(const string *ps1, const string *ps2) const
    {
        return *ps1 < *ps2;
    }
};
```

然后可以用StringPtrLess作为ssp的比较类型：

```cpp{1,2}
typedef set<string*, StringPtrLess> StringPtrSet;
StringPtrSet ssp;                        // 创建一个包含字符串的集合，并把它
                                         // 用StringPtrLess定义的规则排序
...                                      // 同先前一样插入 4 个字符串
```

现在你的循环终于可以做到你所希望的事情了（前提是，你已经改正了使用\*i而不是\*\*i的错误）：

```cpp{1,4}
for (StringPtrSet::const_iterator i = ssp.begin();
     i != ssp.end();                      // 打印出的是“Anteater”，“Lemur”，
     ++i)                                 // “Penguin”和“Wombat”
    cout << **i <<endl;
```

如果你想使用一个算法，那么你需要写一个函数，它在打印`string*`指针之前知道怎样才能解除指针引用（dereference），然后与`for_each`一起使用这个函数：

```cpp
void print(const string *ps)             // 把ps指向的对象打印到cout
{
    cout << *ps <<endl;
}
for_each(ssp.begin(), ssp.end(), print); // 对ssp中的每个对象调用print
```

或者更进一步，写一个通用的解除指针引用的函数子类，然后与`transform`和`ostream_iterator`一起使用：

```cpp
// 当向该类型的函数子传入T*时，它们返回const T&
struct Dereference {
    template<typename T>
    const T& operator()(const T *ptr) const
    {
        return *ptr;
    }
};
transform(ssp.begin(), ssp.end(),                      // 通过解除指针引用，“转
          ostream_iterator<string>(cout,"\n"),         // 换”ssp中的每个元素，
          Dereference());                              // 并把结果写到cout
```

然而，用算法代替循环不是我们现在要讨论的话题，至少不是本条款中的话题。（它是[第43条](item-43.md)要讨论的要点。）这里要讲的是，每当你要创建包含指针的关联容器时，一定要记住，容器将会按照指针的值进行排序。绝大多数情况下，这不会是你所希望的，所以你几乎肯定要创建自己的函数子类作为该容器的比较类型（comparison type）。

注意，我在这里称其为“比较类型”。你可能会纳闷为什么要不厌其烦地创建一个函数子类，而不是简单地为集合写一个比较函数。比如，你可能想尝试：

```cpp
bool stringPtrLess(const string* ps1,       // 将作为一个比较函数，用于按照
     const string* ps2)                     // 字符串的值对string*指针进行排序
{
    return *ps1 < *ps2;
}
set<string*, stringPtrLess> ssp;             // 试图使用stringPtrLess作为ssp的
                                            // 比较函数；这不能通过编译
```

这里的问题是，`set`模板的三个参数每个都是一个类型。不幸的是，stringPtrLess不是一个类型，它是一个函数。这就是为什么试图用stringPtrLess作为`set`的比较函数无法通过编译的原因。`set`不需要一个函数，它需要的是一个类型，并在内部用它创建一个函数。

每当创建包含指针的关联容器时，请记住，你可能同时也要指定容器的比较类型。大多数情况下，这个比较类型只是解除指针的引用，并对所指向的对象进行比较（就像上面的StringPtrLess那样）。考虑到这种情况，你最好手头上为这样的比较函数子准备一个模板。就像这样：

```cpp
struct DereferenceLess {
    template<typename PtrType>
    bool operator()(PtrType pT1,                  // 参数是按值传入的，因为我们期望
                    PtrType pT2) const            // 它们是（或表现得像）指针
    {
        return *pT1 < *pT2;
    }
};
```

这样的模板使我们不必编写像StringPtrLess这样的类，因为我们可以使用DereferenceLess来代替：

```cpp{1}
set<string*, DereferenceLess> ssp;                 // 与set<string*, StringPtrLess>
                                                   // 的行为相同
```

哦，还有一件事情。本条款是关于包含指针的关联容器的，但它同样也适用于其他一些容器，这些容器中包含的对象与指针的行为相似，比如智能指针和迭代器。如果你有一个包含智能指针或迭代器的容器，那么你也要考虑为它指定一个比较类型。幸运的是，对指针的解决方案同样也适用于那些类似指针的对象。就像DereferenceLess适合作为包含`T*`的关联容器的比较类型一样，对于容器中包含了指向T对象的迭代器或智能指针的情形，DereferenceLess也同样可用作比较类型。

[^2]: 实际上，24种排列出现的概率是不同的，所以“1/24”的论断有点令人误解。但是，确实有24种不同的顺序，你可能得到其中的任何一种。
