# 第36条：理解`copy_if`算法的正确实现。

STL中一个很有趣的现象是，虽然其中有11个名字中包含“`copy`”的算法：

- `copy`　`copy_backward`
- `replace_copy`　`reverse_copy`
- `replace_copy_if`　`unique_copy`
- `remove_copy`　`rotate_copy`
- `remove_copy_if`　`partial_sort_copy`
- `uninitialized_copy`

但`copy_if`却偏偏不在其中。这意味着你可以使用`replace_copy_if`，也可以使用`remove_copy_if`，还可以使用`copy_backward`和`reverse_copy`，但是，如果你想简单地复制区间中满足某个判别式的所有元素，那就需要自己来实现。

举例来说，假定你有一个函数可用来判断一个`Widget`是否有所破损：

```cpp
bool isDefective(const Widget& w);
```

然后你打算把一个矢量中所有破损的`Widget`对象写到cerr中去。如果存在`copy_if`算法的话，你很容易就能做到这一点：

```cpp
vector<Widget> widgets;
...
copy_if(widgets.begin(),
        widgets.end(),                         // 这不能通过编译
        ostream_iterator<Widget>(cerr, "\n"),  // STL中没有copy_if
        isDefective);
```

具有讽刺意味的是，`copy_if`最初的Hewlett Packard STL的一部分，而Hewlett Packard STL又是现在的C++标准库STL的基础。正是由于存在这样的事情，历史才变得如此有意思。在从Hewlett Packard STL中吸取精华，并缩减其大小以便于管理的标准化过程中，`copy_if`被丢弃了。

在The C++ Programming Language<sup>[［7］](references.md#ref-7)</sup>中，Stroustrup提到写`copy_if`的价值不大。他是正确的，但这并不意味着要正确地实现这个价值不大的算法是非常容易的。举例来说，下面的这段代码是大多数人（包括我在内）都认为合理的`copy_if`：

```cpp
template <typename InputIterator,   // 一个并不是非常正确的
          typename OutputIterator,  // copy_if实现
          typename Predicate>
OutputIterator copy_if(InputIterator  begin,
                       InputIterator  end,
                       OutputIterator destBegin,
                       Predicate      p) {
  return remove_copy_if(begin, end, destBegin, not1(p));
}
```

上面的做法是以这样的事实为基础的：虽然STL不允许“复制所有使判别式条件为真的元素”，但是它允许“复制所有使判别式条件不为真的元素”。因此，为了实现`copy_if`，我们只需在`copy_if`的判别式的前面加上`not1`，然后把结果所得的判别式传递给`remove_copy_if`。这样做的结果就是上面的代码。

如果上面的实现是有效的，那么我们就可以用以下方法写出所有破损的`Widget`：

```cpp
copy_if(widgets.begin(),
        widgets.end(),                         // 目的很好但
        ostream_iterator<Widget>(cerr, "\n"),  // 通不过编译
        isDefective);
```

但你的STL平台不会理解这样的代码，因为它会试图把`not1`应用到isDefective上。（这发生在`copy_if`的内部。）[第41条](item-41.md)试图阐述清楚为什么`not1`不能被直接应用到一个函数指针上，函指针必须首先用`ptr_fun`进行转换。为了调用`copy_if`的这个实现，你传入的不仅是一个函数对象，而且还应该是一个可配接（adaptable）的函数对象。虽然这很容易做到，但是要想成为STL算法，它不能给客户这样的负担。标准的STL算法从不要求它们的函数子（functor）必须是可配接的，所以`copy_if`也不应该例外。上面的`copy_if`已经很好了，但还不够完美。

下面是`copy_if`的正确实现：

```cpp{9,10,11,12,13}
template<typename InputIterator,        // copy_if的一个正确实现
         typename OutputIterator,
         typename Predicate>
OutputIterator copy_if(InputIterator begin,
                       InputIterator end,
                       OutputIterator destBegin,
                       Predicate p)
{
    while (begin != end) {
        if (p(*begin)) *destBegin++ = *begin;
        ++begin;
    }
    return destBegin;
}
```

其实`copy_if`是很有用的，很多STL程序员都希望有这个算法。你可以把这个正确的`copy_if`放到你本地的STL相关的工具库中，然后在适当的地方使用这个算法。
