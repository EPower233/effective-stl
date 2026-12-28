# Item 36: Understand the proper implementation of copy&#95;if.

One of the more interesting aspects of the STL is that although there are 11 algorithms with “copy” in their names,

```cpp
           copy                    copy_backward
           replace_copy             reverse_copy
           replace_copy_if          unique_copy
           remove_copy            rotate_copy
           remove_copy_if          partial_sort_copy
           uninitialized_copy
```

none of them is `copy_if`. That means you can `replace_copy_if`, you can `remove_copy_if`, you can both `copy_backward` and `reverse_copy`, but if you simply want to copy the elements of a range that satisfy a predicate, you’re on your own.

For example, suppose you have a function to determine whether a `Widget` is defective:

```cpp
bool isDefective(const Widget& w);
```

and you’d like to write all the defective Widgets in a vector to `cerr`. If `copy_if` existed, you could simply do this:

```cpp
vector<Widget> widgets;

...

copy_if(widgets.begin(), widgets.end(),             // this won't compile;
        ostream_iterator<Widget>(cerr, "\n"),       // there is no copy_if
        isDefective);                               // in the STL
```

Ironically, `copy_if` was part of the original Hewlett Packard STL that formed the basis for the STL that is now part of the standard C++ library. In one of those quirks that occasionally makes history interesting, during the process of winnowing the HP STL into something of a size manageable for standardization, `copy_if` was one of the things that got left on the cutting room floor.

In <em>The C++ Programming Language</em> &#91;7&#93;, Stroustrup remarks that it’s trivial to write `copy_if`, and he’s right, but that doesn’t mean that it’s necessarily easy to come up with the correct trivia. For example, here’s a reasonable-looking `copy_if` that many people (including me) have been known to come up with:

```cpp
template< typename InputIterator,             // a not-quite-right
           typename OutputIterator,           // implementation of
           typename Predicate>                // copy_if
OutputIterator copy_if( InputIterator begin,
                       InputIterator end,
                       OutputIterator destBegin,
                       Predicate p)
{
  return remove_copy_if(begin, end, destBegin, not1(p));
}
```

This approach is based on the observation that although the STL doesn’t let you say “copy everything where this predicate is true,” it does let you say “copy everything except where this predicate is <em>not</em> true.” To implement `copy_if`, then, it seems that all we need to do is throw a `not1` in front of the predicate we’d like to pass to `copy_if`, then pass the resulting predicate to `remove_copy_if`. The result is the code above.

If the above reasoning were valid, we could write out our defective `Widget`s this way:

```cpp
copy_if(widgets.begin(), widgets.end(),         // well-intentioned code
        ostream_iterator<Widget>(cerr, "\n"),   // that will not compile
        isDefective);
```

Your STL platforms will take a jaundiced view of this code, because it tries to apply `not1` to `isDefective`. (The application takes place inside `copy_if`). As [Item 41](./item-41.md) tries to make clear, `not1` can’t be applied directly to a function pointer; the function pointer must first be passed through `ptr_fun`. To call this implementation of `copy_if`, you must pass not just a function object, but an <em>adaptable</em> function object. That’s easy enough to do, but clients of a would-be STL algorithm shouldn’t have to. Standard STL algorithms never require that their functors be adaptable, and neither should `copy_if`. The above implementation is decent, but it’s not decent enough.

Here’s the correct trivial implementation of `copy_if`:

```cpp
template< typename InputIterator,             // a correct
           typename OutputIterator,           // implementation of
           typename Predicate>                // copy_if
OutputIterator copy_if( InputIterator begin,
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

Given how useful `copy_if` is, plus the fact that new STL programmers tend to expect it to exist anyway, there’s a good case to be made for putting `copy_if` — the correct one! — into your local STL-related utility library and using it whenever it’s appropriate.
