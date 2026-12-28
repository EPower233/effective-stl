# Item 4: Call empty instead of checking size() against zero.

For any container `c`, writing

```cpp
if (c.size() == 0) ...
```

is essentially equivalent to writing

```cpp
if (c.empty()) ...
```

That being the case, you might wonder why one construct should be preferred to the other, especially in view of the fact that `empty` is typically implemented as an inline function that simply returns whether `size` returns 0.

You should prefer the construct using `empty`, and the reason is simple: `empty` is a constant-time operation for all standard containers, but for some `list` implementations, `size` may take linear time.

But what makes `list` so troublesome? Why can’t it, too, offer a constant-time `size`? The answer has much to do with the range form of `list`’s unique splicing functions. Consider this code:

```cpp
list<int> list1;
list<int> list2;

...

list1.splice(                                     // move all nodes in list2
  list1.end(), list2,                             // from the first occurrence
  find(list2.begin(), list2.end(), 5),            // of 5 through the last
  find(list2.rbegin(), list2.rend(), 10).base()   // occurrence of 10 to the
);                                                // end of list1. See Item 28
                                                  // for info on the "base()" call
```

This code won’t work unless `list2` contains a 10 somewhere beyond a 5, but let’s assume that’s not a problem. Instead, let’s focus on this question: how many elements are in `list1` after the splice? Clearly, `list1` after the splice has as many elements as it did before the splice plus however many elements were spliced into it. But how many elements were spliced into it? As many as were in the range defined by `find(list2.begin(), list2.end(), 5)` and `find(list2.rbegin(), list2.rend(), 10).base()`. Okay, how many is that? Without traversing the range and counting them, there’s no way to know. And therein lies the problem.

Suppose you’re responsible for implementing `list`. `list` isn’t just any container, it’s a <em>standard</em> container, so you know your class will be widely used. You naturally want your implementation to be as efficient as possible. You figure that clients will commonly want to find out how many elements are in a `list`, so you’d like to make `size` a constant-time operation. You’d thus like to design `list` so it always knows how many elements it contains.

At the same time, you know that of all the standard containers, only `list` offers the ability to splice elements from one place to another without copying any data. You reason that many `list` clients will choose `list` specifically because it offers high-efficiency splicing. They know that splicing a range from one list to another can be accomplished in constant time, and you know that they know it, so you certainly want to meet their expectation that `splice` is a constant-time member function.

This puts you in a quandary. If `size` is to be a constant-time operation, each `list` member function must update the sizes of the lists on which it operates. That includes `splice`. But the only way for the range version of `splice` to update the sizes of the lists it modifies is for it to count the number of elements being spliced, and doing that would prevent it from achieving the constant-time performance you want for <em>it</em>. If you eliminate the requirement that the range form of `splice` update the sizes of the lists it’s modifying, `splice` can be made constant-time, but then `size` becomes a linear-time operation. In general, it will have to traverse its entire data structure to see how many elements it contains. No matter how you look at it, something — `size` or the range form of `splice` — has to give. One or the other can be a constant-time operation, but not both.

Different list implementations resolve this conflict in different ways, depending on whether their authors choose to maximize the efficiency of `size` or the range form of `splice`. If you happen to be using a `list` implementation where a constant-time range form of `splice` was given higher priority than a constant-time `size`, you’ll be better off calling `empty` than `size`, because `empty` is always a constant-time operation. Even if you’re not using such an implementation, you might find yourself using such an implementation in the future. For example, you might port your code to a different platform where a different implementation of the STL is available, or you might just decide to switch to a different STL implementation for your current platform.

No matter what happens, you can’t go wrong if you call `empty` instead of checking to see if `size() == 0`. So call `empty` whenever you need to know whether a container has zero elements.
