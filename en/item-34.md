# Item 34: Note which algorithms expect sorted ranges.

Not all algorithms are applicable to all ranges. For example, `remove` (see Items 32 and 33) requires forward iterators and the ability to make assignments through those iterators. As a result, it can’t be applied to ranges demarcated by input iterators, nor to `map`s or `multimap`s, nor to some implementations of `set` and `multiset` (see [Item 22](./item-22.md)). Similarly, many of the sorting algorithms (see [Item 31](./item-31.md)) demand random access iterators, so it’s not possible to invoke these algorithms on the elements of a `list`.

If you violate these kinds of rules, your code won’t compile, an event likely to be heralded by lengthy and incomprehensible error messages (see [Item 49](./item-49.md)). Other algorithm preconditions, however, are more subtle. Among these, perhaps the most common is that some algorithms require ranges of <em>sorted</em> values. It’s important that you adhere to this requirement whenever it applies, because violating it leads not to compiler diagnostics, but to undefined runtime behavior.

A few algorithms can work with sorted or unsorted ranges, but they are most useful when they operate on sorted ranges. You should understand how these algorithms work, because that will explain why sorted ranges suit them best.

Some of you, I know, are into brute-force memorization, so here’s a list of the algorithms that require the data on which they operate to be sorted:

```cpp
           binary_search            lower_bound
           upper_bound            equal_range

           set_union               set_intersection
           set_difference            set_symmetric_difference

           merge                  inplace_merge

           includes
```

In addition, the following algorithms are typically used with sorted ranges, though they don’t require them:

```cpp
           unique                  unique_copy
```

We’ll see shortly that the definition of “sorted” has an important constraint, but first, let me try to make sense of this collection of algorithms. It’s easier to remember which algorithms work with sorted ranges if you understand why such ranges are needed.

The search algorithms `binary_search`, `lower_bound`, `upper_bound`, and `equal_range` (see [Item 45](./item-45.md)) require sorted ranges, because they look for values using binary search. Like the C library’s `bsearch`, these algorithms promise logarithmic-time lookups, but in exchange, you must give them values that have already been put into order.

Actually, it’s not quite true that these algorithms promise logarithmic-time lookup. They guarantee such performance only when they are passed random access iterators. If they’re given less powerful iterators (such as bidirectional iterators), they still perform only a logarithmic number of comparisons, but they run in linear time. That’s because, lacking the ability to perform “iterator arithmetic,” they need linear time to move from place to place in the range being searched.

The quartet of algorithms `set_union`, `set_intersection`, `set_difference`, and `set_symmetric_difference` offer linear-time performance of the set-theoretical operations their names suggest. Why do they demand sorted ranges? Because without them, they couldn’t do their work in linear time. If you’re beginning to detect a trend suggesting that algorithms requiring sorted ranges do so in order to offer better performance than they’d be able to guarantee for ranges that might not be sorted, you’re right. Stay tuned. The trend will continue.

`merge` and `inplace_merge` perform what is in effect a single pass of the mergesort algorithm: they read two sorted ranges and produce a new sorted range containing all the elements from both source ranges. They run in linear time, something they couldn’t do if they didn’t know that the source ranges were already sorted.

The final algorithm that requires sorted source ranges is `includes`. It’s used to determine whether all the objects in one range are also in another range. Because `includes` may assume that both its ranges are sorted, it promises linear-time performance. Without that guarantee, it would generally run slower.

Unlike the algorithms we’ve just discussed, `unique` and `unique_copy` offer well-defined behavior even on unsorted ranges. But look at how the Standard describes `unique`’s behavior (the italics are mine):

Eliminates all but the first element from every <em>consecutive</em> group of equal elements.

In other words, if you want `unique` to eliminate all duplicates from a range (i.e., to make all values in the range “unique”), you must first make sure that all duplicate values are next to one another. And guess what? That’s one of the things sorting does. In practice, `unique` is usually employed to eliminate all duplicate values from a range, so you’ll almost always want to make sure that the range you pass `unique` (or `unique_copy`) is sorted. (Unix developers will recognize a striking similarity between STL’s `unique` and Unix’s `uniq`, a similarity I suspect is anything but coincidental.)

Incidentally, `unique` eliminates elements from a range the same way `remove` does, which is to say that it only “sort of” eliminates them. If you aren’t sure what this means, please turn to Items 32 and 33 immediately. It is not possible to overemphasize the importance of understanding what `remove` and `remove`-like algorithms (including `unique`) do. Having a basic comprehension is not sufficient. If you don’t <em>know</em> what they do, you will get into trouble.

Which brings me to the fine print regarding what it means for a range to be sorted. Because the STL allows you to specify comparison functions to be used during sorting, different ranges may be sorted in different ways. Given two ranges of `int`s, for example, one might be sorted the default way (i.e., in ascending order) while the other is sorted using `greater<int>`, hence in descending order. Given two ranges of `Widget`s, one might be sorted by price and another might be sorted by age. With so many different ways to sort things, it’s critical that you give the STL consistent sorting-related information to work with. If you pass a sorted range to an algorithm that also takes a comparison function, be sure that the comparison function you pass behaves the same as the one you used to sort the range.

Here’s an example of what you do <em>not</em> want to do:

```cpp
vector<int> v;                                // create a vector, put some
...                                           // data into it, sort it into
sort(v.begin(), v.end(), greater<int>());     // descending order

...                                           // work with the vector
                                              // (without changing it)

bool a5Exists =                               // search for a 5 in the vector,
  binary_search(v.begin(), v.end(), 5);       // assuming it's sorted in
                                              // ascending order!
```

By default, `binary_search` assumes that the range it’s searching is sorted by “`<`“ (i.e., the values are in ascending order), but in this example, the vector is sorted in <em>descending</em> order. You should not be surprised to learn that you get undefined results when you invoke `binary_search` (or `lower_bound`, etc.) on a range of values that is sorted in a different order from what the algorithm expects.

To get the code to behave correctly, you must tell `binary_search` to use the same comparison function that `sort` did:

```cpp
bool a5Exists =                                           // search for a 5
  binary_search(v.begin(), v.end(), 5, greater<int>());   // using greater as
                                                          // the comparison
                                                          // function
```

All the algorithms that require sorted ranges (i.e., all the algorithms in this Item except `unique` and `unique_copy`) determine whether two values are “the same” by using equivalence, just like the standard associative containers (which are themselves sorted). In contrast, the default way in which `unique` and `unique_copy` determine whether two objects are “the same” is by using equality, though you can override this default by passing these algorithms a predicate defining an alternative definition of “the same.” For a detailed discussion of the difference between equivalence and equality, consult [Item 19](./item-19.md).

The eleven algorithms that require sorted ranges do so in order to offer greater efficiency than would otherwise be possible. As long as you remember to pass them only sorted ranges, and as long as you make sure that the comparison function used by the algorithms is consistent with the one used to do the sorting, you’ll revel in trouble-free search, set, and merge operations, plus you’ll find that `unique` and `unique_copy` eliminate <em>all</em> duplicate values, as you almost certainly want them to.
