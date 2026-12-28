# Item 31: Know your sorting options.

<em>How can I sort thee? Let me count the ways.</em>

When many programmers think of ordering objects, only a single algorithm comes to mind: `sort`. (Some programmers think of `qsort`, but once they’ve read [Item 46](./item-46.md), they recant and replace thoughts of `qsort` with those of `sort`.)

Now, `sort` is a wonderful algorithm, but there’s no point in squandering wonder where you don’t need it. Sometimes you don’t need a full sort. For example, if you have a vector of `Widget`s and you’d like to select the 20 highest-quality `Widget`s to send to your most loyal customers, you need to do only enough sorting to identify the 20 best `Widget`s; the remainder can remain unsorted. What you need is a partial sort, and there’s an algorithm called `partial_sort` that does exactly what the name suggests:

```cpp
bool qualityCompare(const Widget& lhs, const Widget& rhs)
{
  // return whether lhs's quality is greater than rhs's quality
}

...

partial_sort(widgets.begin(),                // put the best 20 elements
            widgets.begin() + 20,            // (in order) at the front of
            widgets.end(),                   // widgets
            qualityCompare);

...                                          // use widgets...
```

After the call to `partial_sort`, the first 20 elements of `widgets` are the best in the container and are in order, i.e., the highest-quality `Widget` is `widgets[0]`, the next highest is `widgets[1]`, etc. That makes it easy to send your best `Widget` to your best customer, the next best `Widget` to your next best customer, etc.

If all you care about is that the 20 best `Widget`s go to your 20 best customers, but you don’t care which `Widget` goes to which customer, `partial_sort` gives you more than you need. In that case, all you need is the 20 best `Widget`s in <em>any</em> order. The STL has an algorithm that does exactly what you want, though the name isn’t likely to spring to mind. It’s called `nth_element`.

`nth_element` sorts a range so that the element at position <em>n</em> (which you specify) is the one that would be there if the range had been fully sorted. In addition, when `nth_element` returns, none of the elements in the positions up to <em>n</em> follow the element at position <em>n</em> in the sort order, and none of the elements in positions following <em>n</em> precede the element at position <em>n</em> in the sort order. If that sounds complicated, it’s only because I have to select my words carefully. I’ll explain why in a moment, but first let’s look at how to use `nth_element` to make sure the best 20 `Widget`s are at the front of the `widgets` vector:

```cpp
nth_element(widgets.begin(),                // put the best 20 elements
             widgets.begin() + 19,          // at the front of widgets,
             widgets.end(),                 // but don't worry about
             qualityCompare);               // their order
```

As you can see, the call to `nth_element` is essentially identical to the call to `partial_sort`. The only difference in their effect is that `partial_sort` sorts the elements in positions 1-20, while `nth_element` doesn’t. Both algorithms, however, move the 20 highest-quality `Widget`s to the front of the vector.

That gives rise to an important question. What do these algorithms do when there are elements with the same level of quality? Suppose, for example, there are 12 elements with a quality rating of 1 (the best possible) and 15 elements with a quality rating of 2 (the next best). In that case, choosing the 20 best `Widget`s involves choosing the 12 with a rating of 1 and 8 of the 15 with a rating of 2. How should `partial_sort` and `nth_element` determine which of the 15 to put in the top 20? For that matter, how should `sort` figure out which order to put elements in when multiple elements have equivalent values?

`partial_sort` and `nth_element` order elements with equivalent values any way they want to, and you can’t control this aspect of their behavior. (See [Item 19](./item-19.md) for what it means for two values to be equivalent.) In our example, when faced with the need to choose `Widget`s with a quality rating of 2 to put into the last 8 spots in the vector’s top 20, they’d choose whichever ones they wanted. That’s not unreasonable. If you ask for the 20 best `Widget`s and some `Widget`s are equally good, you’re in no position to complain as long as the 20 you get back are at least as good as the ones you didn’t.

For a full sort, you have slightly more control. Some sorting algorithms are <em>stable</em>. In a stable sort, if two elements in a range have equivalent values, their relative positions are unchanged after sorting. Hence, if `Widget` A precedes `Widget` B in the (unsorted) `widgets` vector and both have the same quality rating, a stable sorting algorithm will guarantee that after the vector is sorted, `Widget` A still precedes `Widget` B. An algorithm that is not stable would not make this guarantee.

`partial_sort` is not stable. Neither is `nth_element`. `sort`, too, fails to offer stability, but there is an algorithm, `stable_sort`, that does what its name suggests. If you need stability when you sort, you’ll probably want to use `stable_sort`. The STL does not contain stable versions of `partial_sort` or `nth_element`.

Speaking of `nth_element`, this curiously named algorithm is remarkably versatile. In addition to letting you find the top <em>n</em> elements of a range, it can also be used to find the median value in a range or to find the value at a particular percentile:

```cpp
vector<Widget>::iterator begin(widgets.begin());   // convenience vars
vector<Widget>::iterator end(widgets.end());       // for widgets' begin
                                                   // and end iterators

vector<Widget>::iterator goalPosition;             // iter indicating where
                                                   // the widget of interest
                                                   // is located

// The following code finds the Widget with
// the median level of quality

goalPosition = begin + widgets.size() / 2;         // the widget of interest
                                                   // would be in the middle
                                                   // of the sorted vector

nth_element(begin, goalPosition, end,              // find the median quality
             qualityCompare);                      // value in widgets

...                                                // goalPosition now points
                                                   // to the Widget with a
                                                   // median level of quality

// The following code finds the Widget with
// a level of quality at the 75th percentile

vector<Widget>::size_type goalOffset =             // figure out how far from
  0.25 * widgets.size();                           // the beginning the
                                                   // Widget of interest is

nth_element(begin, begin + goalOffset, end,        // find the quality value at
             qualityCompare);                      // the 75th percentile

...                                                // begin+goalOffset now
                                                   // points to the Widget
                                                   // with the 75th percentile
                                                   // level of quality
```

`sort`, `stable_sort`, and `partial_sort` are great if you really need to put things in order, and `nth_element` fills the bill when you need to identify the top <em>n</em> elements or the element at a particular position, but sometimes you need something similar to `nth_element`, but not quite the same. Suppose, for example, you didn’t need to identify the 20 highest-quality `Widget`s. Instead, you needed to identify all the `Widget`s with a quality rating of 1 or 2. You could, of course, sort the vector by quality and then search for the first one with a quality rating worse than 2. That would identify the beginning of a range of poor-quality `Widget`s.

A full sort can be a lot of work, however, and that much work is not necessary for this job. A better strategy is to use the `partition` algorithm, which reorders elements in a range so that all elements satisfying a particular criterion are at the beginning of the range.

For example, to move all the `Widget`s with a quality rating of 2 or better to the front of `widgets`, we define a function that identifies which `Widget`s make the grade,

```cpp
bool hasAcceptableQuality(const Widget& w)
{
  // return whether w has a quality rating of 2 or better;
}
```

then pass that function to `partition`:

```cpp
vector<Widget>::iterator goodEnd =        // move all widgets satisfying
  partition( widgets.begin(),             // hasAcceptableQuality to
            widgets.end(),                // the front of widgets, and
            hasAcceptableQuality);        // return an iterator to the first
                                          // widget that isn't satisfactory
```

After this call, the range from `widgets.begin()` to `goodEnd` holds all the `Widget`s with a quality of 1 or 2, and the range from `goodEnd` to `widgets.end()` contains all the `Widget`s with lower quality ratings. If it were important to maintain the relative positions of `Widget`s with equivalent quality levels during the partitioning, we’d naturally reach for `stable_partition` instead of `partition`.

The algorithms `sort`, `stable_sort`, `partial_sort`, and `nth_element` require random access iterators, so they may be applied only to `vector`s, `string`s, `deque`s, and arrays. It makes no sense to sort elements in standard associative containers, because such containers use their comparison functions to remain sorted at all times. The only container where we might like to use `sort`, `stable_sort`, `partial_sort`, or `nth_element`, but can’t, is `list`, and `list` compensates somewhat by offering its `sort` member function. (Interestingly, `list::sort` performs a stable sort.) If you want to sort a `list`, then, you can, but if you want to use `partial_sort`, or `nth_element` on the objects in a `list`, you have to do it indirectly. One indirect approach is to copy the elements into a container with random access iterators, then apply the desired algorithm to that. Another is to create a container of `list::iterator`s, use the algorithm on that container, then access the list elements via the iterators. A third is to use the information in an ordered container of iterators to iteratively `splice` the list’s elements into the positions you’d like them to be in. As you can see, there are lots of options.

`partition` and `stable_partition` differ from `sort`, `stable_sort`, `partial_sort`, and `nth_element` in requiring only bidirectional iterators. You can therefore use `partition` and `stable_partition` with any of the standard sequence containers.

Let’s summarize your sorting options.

- If you need to perform a full sort on a `vector`, `string`, `deque`, or array, you can use `sort` or `stable_sort`.

- If you have a `vector`, `string`, `deque`, or array and you need to put only the top <em>n</em> elements in order, `partial_sort` is available.

- If you have a `vector`, `string`, `deque`, or array and you need to identify the element at position <em>n</em> or you need to identify the top <em>n</em> elements without putting them in order, `nth_element` is at your beck and call.

- If you need to separate the elements of a standard sequence container or an array into those that do and do not satisfy some criterion, you’re probably looking for `partition` or `stable_partition`.

- If your data is in a `list`, you can use `partition` and `stable_partition` directly, and you can use `list::sort` in place of `sort` and `stable_sort`. If you need the effects offered by `partial_sort` or `nth_element`, you’ll have to approach the task indirectly, but there are a number of options, as I sketched above.

In addition, you can keep things sorted at all times by storing your data in a standard associative container. You might also consider the standard non-STL container `priority_queue`, which also keeps its elements ordered all the time. (`priority_queue` is traditionally considered part of the STL, but, as I noted in the Introduction, my definition of “the STL” requires that STL containers support iterators, and `priority_queue` doesn’t do iterators.)

“But what about performance?”, you wonder. Excellent question. Broadly speaking, algorithms that do more work take longer to do it, and algorithms that must sort stably take longer than algorithms that can ignore stability. We can order the algorithms we’ve discussed in this Item as follows, with algorithms that tend to use fewer resources (time and space) listed before those that require more:

```cpp
          1. partition               4. partial_sort
          2. stable_partition         5. sort
          3. nth_element           6. stable_sort
```

My advice on choosing among the sorting algorithms is to make your selection based on what you need to accomplish, not on performance considerations. If you choose an algorithm that does only what you need to do (e.g., a `partition` instead of a full `sort`), you’re likely to end up with code that’s not only the clearest expression of what you want to do, it’s also the most efficient way to accomplish it using the STL.
