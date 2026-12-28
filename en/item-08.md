# Item 8: Never create containers of auto&#95;ptrs.

Frankly, this Item shouldn’t need to be in <em>Effective STL</em>. Containers of `auto_ptr` (COAPs) are prohibited. Code attempting to use them shouldn’t compile. The C++ Standardization Committee expended untold effort to arrange for that to be the case.† I shouldn’t have to say anything about COAPs, because your compilers should have plenty to say about such containers, and all of it should be uncomplimentary.

Alas, many programmers use STL platforms that fail to reject COAPs. Alas even more, many programmers see in COAPs the chimera of a simple, straightforward, efficient solution to the resource leaks that often accompany containers of pointers (see Items 7 and 33). As a result, many programmers are tempted to use COAPs, even though it’s not supposed to be possible to create them.

I’ll explain in a moment why the spectre of COAPs was so alarming that the Standardization Committee took specific steps to make them illegal. Right now, I want to focus on a disadvantage that requires no knowledge of `auto_ptr`, or even of containers: COAPs aren’t portable. How could they be? The Standard for C++ forbids them, and better STL platforms already enforce this. It’s reasonable to assume that as time goes by, STL platforms that currently fail to enforce this aspect of the Standard will become more compliant, and when that happens, code that uses COAPs will be even less portable than it is now. If you value portability (and you should), you’ll reject COAPs simply because they fail the portability test.

But maybe you’re not of a portability mind-set. If that’s the case, kindly allow me to remind you of the unique — some would say bizarre — definition of what it means to copy an `auto_ptr`.

When you copy an `auto_ptr`, ownership of the object pointed to by the `auto_ptr` is transferred to the copying `auto_ptr`, and the copied `auto_ptr` is set to `NULL`. You read that right: <em>to copy an</em> `auto_ptr` <em>is to change its value</em>:

```cpp
auto_ptr<Widget> pw1(new Widget);   // pw1 points to a Widget

auto_ptr<Widget> pw2(pw1);          // pw2 points to pw1's Widget;
                                    // pw1 is set to NULL. (Ownership
                                    // of the Widget is transferred
                                    // from pw1 to pw2.)

pw1 = pw2;                          // pw1 now points to the Widget
                                    // again; pw2 is set to NULL
```

This is certainly unusual, and perhaps it’s interesting, but the reason you (as a user of the STL) care is that it leads to some <em>very</em> surprising behavior. For example, consider this innocent-looking code, which creates a vector of `auto_ptr<Widget>` and then sorts it using a function that compares the values of the pointed-to `Widget`s:

```cpp
bool widgetAPCompare(const auto_ptr<Widget>& lhs,
                        const auto_ptr<Widget>& rhs)
{
   return *lhs < *rhs;                  // for this example, assume that
}                                       // operator< exists for Widgets

vector<auto_ptr<Widget> > widgets;      // create a vector and then fill it
...                                     // with auto_ptrs to Widgets;
                                        // remember that this should
                                        // not compile!

sort(widgets.begin(), widgets.end(),    // sort the vector
     widgetAPCompare);
```

Everything here looks reasonable, and conceptually, everything <em>is</em> reasonable, but the results need not be reasonable at all. For example, one or more of the `auto_ptr`s in `widgets` may have been set to `NULL` during the sort. The act of sorting the vector may have changed its contents! It is worthwhile understanding how this can be.

It can be because one approach to implementing `sort` — a common approach, as it turns out — is to use some variation on the quicksort algorithm. The fine points of quicksort need not concern us, but the basic idea is that to sort a container, some element of the container is chosen as the “pivot element,” then a recursive sort is done on the values greater than and less than or equal to the pivot element. Within `sort`, such an approach could look something like this:

```cpp
template<class RandomAccessIterator,          // this declaration for
          class Compare>                      // sort is copied straight
void sort(RandomAccessIterator first,         // out of the Standard
         RandomAccessIterator last,
         Compare comp)
{
  // this typedef is described below
  typedef typename iterator_traits<RandomAccessIterator>::value_type
    ElementType;

  RandomAccessIterator i;

  ...                                         // make i point to the pivot element

  ElementType pivotValue(*i);                 // copy the pivot element into a
                                              // local temporary variable; see
                                              // discussion below

  ...                                         // do the rest of the sorting work
}
```

Unless you’re an experienced reader of STL source code, this may look intimidating, but it’s really not that bad. The only tricky part is the reference to `iterator_traits<RandomAccessIterator>::value_type`, and that’s just the fancy STL way of referring to the type of object pointed to by the iterators passed to `sort`. (When we refer to `iterator_traits<RandomAccessIterator>::value_type`, we must precede it by `typename`, because it’s the name of a type that’s dependent on a template parameter, in this case, `RandomAccessIterator`. For more information about this use of `typename`, turn to page 7.)

The troublesome statement in the code above is this one,

```cpp
ElementType pivotValue(*i);
```

because it copies an element from the range being sorted into a local temporary object. In our case, the element is an `auto_ptr<Widget>`, so this act of copying silently sets the copied `auto_ptr` — the one in the vector — to `NULL.` Furthermore, when `pivotValue` goes out of scope, it will automatically delete the `Widget` it points to. By the time the call to `sort` returns, the contents of the vector will have changed, and at least one `Widget` will have been deleted. It’s possible that several vector elements will have been set to `NULL` and several `Widget`s will have been deleted, because quicksort is a recursive algorithm, so it could well have copied a pivot element at each level of recursion.

This is a nasty trap to fall into, and that’s why the Standardization Committee worked so hard to make sure you’re not supposed to be able to fall into it. Honor its work on your behalf, then, by never creating containers of `auto_ptr`s, even if your STL platforms allow it.

If your goal is a container of smart pointers, this doesn’t mean you’re out of luck. Containers of smart pointers are fine, and [Item 50](./item-50.md) describes where you can find smart pointers that mesh well with STL containers. It’s just that `auto_ptr` is not such a smart pointer. Not at all.

> † If you’re interested in the tortured history of `auto_ptr` standardization, point your web browser to the `auto_ptr` <em>Update page</em> &#91;29&#93; at the <em>More Effective C++</em> web site.
