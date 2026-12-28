# 第26条：`iterator`优先于`const_iterator`、`reverse_iterator`以及`const_reverse_iterator`。

正如你所知，STL中的所有标准容器都提供了4种迭代器类型。对容器类`container<T>`而言，`iterator`类型的功效相当于`T*`，而`const_iterator`则相当于`const` `T*`（可能你也见过T `const*`这样的写法，它们具有相同的语义）。对一个`iterator`或者`const_iterator`进行递增则可以移动到容器中的下一个元素，通过这种方式可以从容器的头部一直遍历到尾部。`reverse_iterator`与`const_reverse_iterator`同样分别对应于`T*`和`const` `T*`，所不同的是，对这两个迭代器进行递增的效果是由容器的尾部反向遍历到容器头部。

让我们来看两点。首先看一下`vector<T>`容器中`insert`和`erase`函数的原型：

```cpp{1,2,3}
iterator insert(iterator position, const T& x);
iterator erase(iterator position);
iterator erase(iterator rangeBegin, iterator rangeEnd);
```

每个标准容器都提供了类似的函数，只不过对于不同的容器类型，返回值有所不同。需要注意的是：这些函数仅接受`iterator`类型的参数，而不是`const_iterator`、`reverse_iterator`或者`const_reverse_iterator`。总是`iterator`！虽然容器类支持4种不同的迭代器类型，但其中有一种迭代器有着特殊的地位。这就是`iterator`。所以，`iterator`与其他的迭代器有所不同。

我想给你看的第二点是下面这个图，它清晰地表明了不同类型的迭代器之间的转换关系：

<div id="fig-zh-item-26-fig-185" class="book-figure">

![四类迭代器之间的转换关系](/figures/effective-stl/zh/fig-185.svg)

</div>

如图所示，从`iterator`到`const_iterator`之间，或者从`iterator`到`reverse_iterator`之间，或者从`reverse_iterator`到`const_reverse_iterator`之间都存在隐式转换。并且，通过调用`reverse_iterator`的`base`成员函数，你可以将`reverse_iterator`转换为`iterator`。类似地，`const_reverse_iterator`也可以通过`base`成员函数被转换为`const_iterator`。然而，这个图中没有显示出来的事实是：通过`base()`得到的迭代器也许并非你所期待的迭代器，我们将在[第28条](item-28.md)中详细讨论这一点。

从图中还可以看出，我们没有办法从`const_iterator`转换得到`iterator`，也无法从`const_reverse_iterator`得到`reverse_iterator`。这一点非常重要，因为这意味着，如果你得到了一个`const_iterator`或者`const_reverse_iterator`，你就会发现很难将这些迭代器与容器的某些成员函数一起使用。这些成员函数要求`iterator`作为参数，却无法从常量类型的迭代器中直接得到`iterator`。如果你需要利用迭代器来指定插入或者删除元素的位置，则常量类型的迭代器往往是没有用处的。

不过也不要错误地认为这就意味着常量类型的迭代器总是一无是处。不是这样的，它们仍然可以用于许多算法，因为这些算法并不关心它们所面对的是什么类型的迭代器，它们通常只关心这些迭代器属于何种类别（category）。容器类的很多成员函数也都可以接受常量类型的迭代器，只有`insert`和`erase`的某些形式显得有些吹毛求疵。

我前面写道，在需要利用迭代器来指定插入或者删除元素的位置的时候，常量类型的迭代器“往往”是没有用处的。这暗示着它们并非完全没有用处。确实是这样的。如果你能够找到一种办法可以将`const_iterator`或者`const_reverse_iterator`转换为一个`iterator`，那么它们就有用处了。通常情况下，这是可能的。然而，这也并不总是可能的，甚至即使在可行的时候，其做法也不会非常显然，同时可能还会非常低效。这个话题足够需要一个专门的条款来介绍，所以，如果你对细节有兴趣的话，可以转到[第27条](item-27.md)。现在，我们已经有足够的信息来理解为什么应该尽可能使用`iterator`，而避免使用`const`或者reverse型的迭代器：

- 有些版本的`insert`和`erase`函数要求使用`iterator`。如果你需要调用这些函数，那你就必须使用`iterator`。`const`和reverse型的迭代器不能满足这些函数的要求。
- 要想隐式地将一个`const_iterator`转换成`iterator`是不可能的，[第27条](item-27.md)中讨论的将`const_iterator`转换成`iterator`的技术并不普遍适用，而且效率也不能保证。
- 从`reverse_iterator`转换而来的`iterator`在使用之前可能需要相应的调整，[第28条](item-28.md)讨论了为什么需要调整以及何时进行调整。

由此可见，尽量使用`iterator`而不是`const`或reverse型的迭代器，可以使容器的使用更为简单而有效，并且可以避免潜在的问题。

在实践中，你可能会更多地面临`iterator`与`const_iterator`之间的选择，因为`iterator`与`reverse_iterator`之间的选择结果是显而易见的——看你需要的是从头至尾的遍历，还是从尾至头的遍历，这就足够了。你根据需要选择其一，如果你选择了`reverse_iterator`，那么当你调用那些需要`iterator`的容器成员函数的时候，你可以通过`base`函数将`reverse_iterator`转换为一个`iterator`（可能会需要做一个偏移量调整，参见[第28条](item-28.md)）。

当在`iterator`和`const_iterator`之间做选择的时候，你有足够的理由来选择`iterator`，即便`const_iterator`同样可行，即便你并不需要使用迭代器作为参数来调用容器类的任何成员函数。其中一个最繁杂的理由涉及了`iterator`与`const_iterator`之间的比较，我希望我们都能够同意下面的代码是相当合理的：

```cpp{7}
typedef deque<int> IntDeque;                   // typedef可以极大地简化STL容器类
typedef IntDeque::iterator Iter;               // 和iterator类型的用法
typedef IntDeque::const_iterator ConstIter;
Iter i;
ConstIter ci;
...                                            // 使ci和i指向同一容器
if (i == ci) ...                               // 比较一个iterator和
                                               // 一个const_iterator
```

我们这里所做的只是对同一个容器中的两个迭代器进行比较而已，这是STL中最为简单而常见的一种比较。唯一不寻常的地方是，一个对象的类型是`iterator`，而另一个对象的类型是`const_iterator`。这应该不成问题，因为`iterator`在比较之前应该被隐式转换成了`const_iterator`，真正的比较应该在两个`const_iterator`之间进行。

对于设计良好的STL实现而言，情况确实如此。但对于其他一些实现，这段代码甚至无法通过编译。原因在于，这些STL实现将`const_iterator`的等于操作符（`operator==`）作为一个成员函数而不是一个非成员函数。而问题的解决办法却非常有意思：只要交换两个`iterator`的位置，就万事大吉了：

```cpp{1}
if (ci == i) ...          // 当上面的比较不能编译的时候，这是解决方法
```

不仅在进行相等比较的时候会发生这样的问题，只要在同一个表达式中混用`iterator`和`const_iterator`（或者`reverse_iterator`和`const_reverse_iterator`），这样的问题就会出现。例如，当试图在两个随机访问迭代器之间进行减法操作时：

```cpp
if (i - ci >= 3) ...      // 如果i与ci之间至少有3个元素
```

如果迭代器的类型不同，你（完全正确）的代码也可能会被（无理地）拒绝。你期望的解决办法是交换i和ci的位置，但这一次，你要考虑的就不仅仅是用ci-i来代替i-ci了：

```cpp
if (ci + 3 <= i) ...      // 当上面的if语句不能编译的时候，这是解决方法
```

而且，这样的变换并不总是正确的，ci+3也许不是一个有效的迭代器，它可能会超出容器的有效范围。而变换前的表达式中则不存在这样的问题。

避免这种问题的最简单办法是减少混用不同类型的迭代器的机会，尽量使用`iterator`来代替`const_iterator`。从`const`正确性的角度（这确实是一个很值得考虑的角度）来看，仅仅为了避免一些可能存在的STL实现缺陷（而且，这些缺陷都有较为直接的解决途径）而放弃`const_iterator`显得有欠公允。但考虑到在容器类的某些成员函数中指定使用`iterator`的现状，得出`iterator`较之`const_iterator`更为实用的结论也就不足为奇了。更何况，从实践的角度来看，并不总是值得卷入`const_iterator`的麻烦中。
