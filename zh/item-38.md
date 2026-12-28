# 第38条：遵循按值传递的原则来设计函数子类。

无论是C还是C++，都不允许将一个函数作为参数传递给另一个函数，相反，你必须传递函数指针。标准库中的qsort函数就是这样一个例子，其函数声明如下：

```cpp{2}
void qsort(void* base, size_t nmemb, size_t size,
           int(*cmpfcn)(const void*, const void*));
```

[第46条](item-46.md)将会解释为什么在通常情况下`sort`算法是比qsort函数更好的一种选择。现在我们关注的是qsort的cmpfcn参数声明。一旦你弄清楚了声明中的星号之后，你就会明白，通过cmpfcn传递的实参是一个函数指针，它的值被从调用者一端复制到qsort函数中；换言之，cmpfcn采用了按值传递的方式。C和C++的标准库函数都遵循这一规则：函数指针是按值传递的。

STL函数对象是函数指针的一种抽象和建模形式，所以，按照惯例，在STL中，函数对象在函数之间来回传递的时候也是按值传递（即被复制）的。标准库中一个最好的证明是`for_each`算法，它需要一个函数对象作为参数，同时其返回值也是一个函数对象，而且都是按值传递的，其声明如下：

```cpp{3,6}
template<class InputIterator,
         class Function>
Function                                      // 按值返回（return-by-value）
for_each(InputIterator first,
         InputIterator last,
         Function f);                         // 按值传递（pass-by-value）
```

其实，按值传递的行为并非是铁定不可改变的，因为`for_each`的调用者在调用点上可以显式地指明其模板参数的类型。例如，以下代码就能够迫使`for_each`按引用方式传递参数和返回值：

```cpp{13,14}
class DoSomething:
    public unary_function<int, void> {        // 第40条解释了基类的含义
public:
    void operator()(int x){...}
    ...
};

typedef deque<int>::iterator DequeIntIter;    // 为简便起见使用类型定义
deque<int> di;
...
DoSomething d;                                // 创建一个函数对象
...
for_each<DequeIntIter,                        // 用类型参数DequeIntIter
         DoSomething&>(di.begin(),            // 和DoSomething&来调用
                       di.end(),              // for_each，这将强制d按
                       d);                    // 引用传递并返回
```

然而，STL的使用者几乎从来不会做这样的事情，而且，如果将函数对象按引用来传递的话，有些STL算法的某些实现甚至根本不能通过编译[^1]。因而，接下来的讨论将假设函数对象总是按值方式来传递的。在实践中，这种假设几乎总是成立的。

由于函数对象往往会按值传递和返回，所以，你必须确保你编写的函数对象在经过了传递之后还能正常工作。这意味着两件事：首先，你的函数对象必须尽可能地小，否则复制的开销会非常昂贵；其次，函数对象必须是单态的（不是多态的），也就是说，它们不得使用虚函数。这是因为，如果参数的类型是基类类型，而实参是派生类对象，那么在传递过程中会产生剥离问题（slicing problem）：在对象复制过程中，派生部分可能会被去掉，而仅保留了基类部分。（关于剥离问题对STL使用的影响，可参阅[第3条](item-03.md)，那里另有一个示例。）

当然，效率是很重要的，而避免剥离问题同样也很重要，但是，并不是所有的函数子都非常小巧，而且，也不是所有的函数子都是单态的。与普通的函数相比，函数对象的一大优点是，函数子可以包含你所需要的状态信息。有些函数对象生来就显得非常赘重，所以很重要的一点是，要能够像传递普通的函数指针那样方便地将这样的函数子传递给STL算法。

试图禁止多态的函数子同样也是不切实际的。C++所支持的类继承体系以及动态绑定机制对于设计函数子类非常有用。没有继承关系的函数子类就如同没有了“++”的C++一样。所以必须找到一种两全其美的办法，既允许函数对象可以很大并且／或者保留多态性，又可以与STL所采用的按值传递函数子的习惯保持一致。

有这样的办法，那就是：将所需的数据和虚函数从函数子类中分离出来，放到一个新的类中；然后在函数子类中包含一个指针，指向这个新类的对象。例如，如果你希望创建一个包含大量数据并且使用了多态性的函数子类：

```cpp
template<typename T>
class BPFC:                                   // BPFC = “Big Polymorphic
    public                                    // Functor Class”
        unary_function<T, void> {             // 关于该基类，请参阅第40条
private:
    Widget w;                                 // 该类包含大量数据，所以
    int x;                                    // 按值传递的效率非常低
    ...
public:
    virtual void operator()(const T& val) const;  // 这是一个虚函数，
    ...                                           // 所以存在剥离问题
};
```

那么就应该创建一个小巧的、单态的类，其中包含一个指针，指向另一个实现类，并且将所有的数据和虚函数都放在实现类中：

```cpp{1,2,3,4,5,6,7,8,9,11,12,17,19,20,21,22}
template<typename T>                          // 针对修改后的BPFC
class BPFCImpl:                               // 的新的实现类
    public unary_function<T, void> {
private:
    Widget w;                                 // 原来BPFC中所有数据
    int x;                                    // 现在都放在这里
    ...
    virtual ~BPFCImpl();                      // 多态类需要虚析构函数
    virtual void operator()(const T& val) const;

    friend class BPFC<T>;                     // 允许BPFC访问内部数据
};
template<typename T>
class BPFC:                                   // 新的BPFC类：
    public unary_function<T, void> {          // 短小、单态
private:
    BPFCImpl<T> *pImpl;                       // BPFC唯一的数据成员
public:
    void operator()(const T& val) const       // 现在这是一个非虚函数，
    {                                         // 将调用转到BPFCImpl中
        pImpl->operator()(val);
    }
    ...
};
```

`BPFC::operator()`的实现展示了那些本应是虚函数的函数在BPFC类中是如何实现的：它们只是简单地调用了BPFCImpl中相应的虚函数。这样，函数子类（BPFC）本身变得小巧而且是单态的，但却可以访问大量状态信息且行为上具备多态特性。鱼与熊掌兼得，何乐而不为呢？

上面的介绍中忽略了许多细节的解释，因为我这里所讲述的这项基本技术在C++领域中是很知名的；许多C++著作中均有介绍，如Effective C++中的第34条。在Gamma等人所著的Design Patterns<sup>[［6］](references.md#ref-6)</sup>一书中，它被称为“Bridge Pattern”；而Sutter则在他的Exceptional C++<sup>[［8］](references.md#ref-8)</sup>一书中称之为“Pimpl Idiom”。

从STL的角度看，需要牢记在心的一点是，如果函数子类用到了这项技术，那么它必须以某种合理的方式来支持复制动作。如果你是上述BPFC类的作者，那么你必须确保BPFC的复制构造函数正确地处理了它所指向的BPFCImpl对象。也许最简单而合理的做法是使用引用计数，可以采用类似于Boost的`shared_ptr`这样的辅助类（有关`shared_ptr`请参阅[第50条](item-50.md)）。

事实上，从本条款的意图来看，唯一需要谨慎处理的就是BPFC的复制构造函数，因为函数对象在STL中作为参数传递或者返回的时候总是按值方式被复制的。这意味着两件事情：第一，使它们小巧；第二，使它们成为单态的。

[^1]: 译者注：出于性能考虑，有些STL配接器和算法在接受函数对象作为参数时使用了其引用形式，如配接器`not1`声明为：

    ```cpp
    template <class Predicate>
    unary_negate<Predicate>
    not1(const Predicate& pred);
    ```

    这时如果`not1`的模板参数再声明成引用形式，则由于C++不支持“引用的引用”类型，因此会引起编译错误。
