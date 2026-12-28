# 第11条：理解自定义分配子的合理用法。

你已经做过性能测试和性能分析，用你自己的方式做过试验并得出结论说，STL默认的内存管理器（即`allocator<T>`）太慢，或者浪费内存，或者在你使用STL的情形下导致了太多的内存碎片。你相信你自己可以做得更好。或者你发现`allocator<T>`是线程安全的，而你所感兴趣的是在单线程环境下执行，因而不愿为线程同步付出不必要的开销。或者你知道某些容器中的对象通常是一起使用的，所以你想把它们放在一个特殊堆中的相邻位置上，以便尽可能地做到引用局部化。或者你想建立一个与共享内存相对应的特殊的堆，然后在这块内存中存放一个或多个容器，以便使其他进程可以共享这些容器。恭喜你！这些情形中的每一个都对应了自定义分配子所适合解决的一个问题。

例如，假定你有一些特殊过程，它们采用malloc和free内存模型来管理一个位于共享内存的堆：

```cpp
void* mallocShared(size_t bytesNeeded);
void freeShared(void* ptr);
```

而你想把STL容器的内容放到这块共享内存中去。没问题：

```cpp{5,6,7,8,9,10,11,12}
template<typename T>
class SharedMemoryAllocator {
public:
    ...
    pointer allocate(size_type numObjects, const void *localityHint = 0)
    {
        return static_cast<pointer>(mallocShared(numObjects * sizeof(T)));
    }
    void deallocate(pointer ptrToMemory, size_type numObjects)
    {
        freeShared(ptrToMemory);
    }
    ...
};
```

关于pointer类型和allocate中的类型转换及乘法运算，请参见[第10条](item-10.md)。你可以这样来使用SharedMemoryAllocator：

```cpp{3}
// 方便的typedef
typedef
    vector<double, SharedMemoryAllocator<double> > SharedDoubleVec;
...
{                                  // 开始某个代码块
    ...
    SharedDoubleVec v;             // 创建一个vector，其元素位于共享内存中
    ...
}                                  // 结束代码块
```

紧接在v的定义后面的注释文字很重要。v在使用SharedMemoryAllocator，所以，v所分配的用来容纳其元素的内存将来自共享内存。而v自己——包括它所有的数据成员——几乎肯定不会位于共享内存中。v只是普通的基于栈（`stack`）的对象，所以，像所有基于栈的对象一样，它将会被运行时系统放在任意可能的位置上。这个位置几乎肯定不是共享内存。为了把v的内容和v自身都放到共享内存中，你得这样做：

```cpp
void *pVectorMemory =                        // 为SharedDoubleVec对象分配
    mallocShared(sizeof(SharedDoubleVec));   // 足够的内存
SharedDoubleVec *pv =                        // 使用“placement new”在内存
    new (pVectorMemory) SharedDoubleVec;     // 中创建一个SharedDoubleVec
                                             // 对象；见下文
...                                          // 使用对象（通过pv）
pv->~SharedDoubleVec();                      // 析构共享内存中的对象
freeShared(pVectorMemory);                   // 释放最初分配的那一块共享内存
```

但愿上面的注释能解释清楚这是如何工作的。大致是这样：先获取一块共享内存，然后在其中构造一个将共享内存作为自己内部内存使用的`vector`。当用完了该`vector`之后，调用它的析构函数，然后释放它所占用的内存。这段代码并不复杂，但它比前面的仅声明一个局部变量的做法要复杂一些。除非你确实需要一个位于共享内存中的容器（而不是仅把它的元素放到共享内存中），否则，我的建议是避免这种手工的“分配／构造／析构／释放”（allocate/construct/destroy/deallocate）四步曲。

你肯定会注意到上面例子中的代码忽略了mallocShared可能返回空指针的可能性。显然，实际的代码应该考虑这种可能性。此外，在共享内存中创建`vector`使用了“placement `new`”（定位`new`）。如果你对placement `new`不熟悉，那么你应该可以在自己最喜欢的C++书籍中找到有关的介绍。如果这本书碰巧是More Effective C++，那么你会在第8条中找到有关的介绍。

作为分配子用法的第二个例子，假设你有两个堆，分别为类Heap1和类Heap2。每个堆都有相应的静态成员函数来执行内存分配和释放操作：

```cpp
class Heap1 {
public:
    ...
    static void *alloc(size_t numBytes, const void *memoryBlockToBeNear);
    static void dealloc(void *ptr);
    ...
};
class Heap2 { ... };                          // 有同样的alloc/dealloc接口
```

再假设你想把一些STL容器的内容放在不同的堆中。同样地，这没有任何问题。首先你编写一个分配子，它可以使用像Heap1和Heap2这样的类来完成实际的内存管理：

```cpp{1,7,12}
template<typename T, typename Heap>
class SpecificHeapAllocator {
public:
    ...
    pointer allocate(size_type numObjects, const void *localityHint = 0)
    {
        return static_cast<pointer>(Heap::alloc(numObjects * sizeof(T),
                                                localityHint));
    }
    void deallocate(pointer ptrToMemory, size_type numObjects)
    {
        Heap::dealloc(ptrToMemory);
    }
    ...
};
```

然后你使用SpecificHeapAllocator把容器的元素聚集到一起来：

```cpp{1,2,4,6,7}
vector<int, SpecificHeapAllocator<int, Heap1> > v;     // v和s的元素都放
set<int, SpecificHeapAllocator<int, Heap1> > s;        // 在Heap1 中
list<Widget,
     SpecificHeapAllocator<Widget, Heap2> > L;         // L和m的元素都放
map<int, string, less<int>,                            // 在Heap2 中
    SpecificHeapAllocator<pair<const int, string>,
                          Heap2> > m;
```

在这个例子中，很重要的一点是，Heap1和Heap2都是类型而不是对象。STL提供了使用同一类型的不同分配子对象来初始化不同STL容器的语法形式，但我不想解释具体形式是什么。这是因为，如果Heap1和Heap2是对象而不是类型，那么它们将不会是等价的分配子，而这会违反在[第10条](item-10.md)中所详细讨论过的对分配子的等价性限制。

正如这些例子所显示的，分配子在许多场合下都非常有用。只要你遵守了同一类型的分配子必须是等价的这一限制要求，那么，当你使用自定义的分配子来控制通用的内存管理策略的时候，或者在聚集成员关系的时候，或者在使用共享内存和其他特殊堆的时候，就不会陷入麻烦。
