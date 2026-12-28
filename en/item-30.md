# Item 30: Make sure destination ranges are big enough.

STL containers automatically expand themselves to hold new objects as they are added (via `insert`, `push_front`, `push_back`, etc.). This works so well, some programmers lull themselves into the belief that they never have to worry about making room for objects in containers, because the containers themselves take care of things. If only it were so!

The problems arise when programmers <em>think</em> about inserting objects into containers, but don’t tell the STL what they’re thinking. Here’s a common way this can manifest itself:

```cpp
int transmogrify(int x);                      // this function produces
                                              // some new value from x

vector<int> values;

...                                           // put data into values

vector<int> results;                          // apply transmogrify to
transform(values.begin(), values.end(),       // each object in values,
          results.end(),                      // appending the return
          transmogrify);                      // values to results; this
                                              // code has a bug!
```

In this example, `transform` is told that the beginning of its destination range is `results.end()`, so that’s where it starts writing the results of invoking `transmogrify` on every element of `values`. Like every algorithm that uses a destination range, `transform` writes its results by making assignments to the elements in the destination range. `transform` will thus apply `transmogrify` to `values[0]` and assign the result to `*results.end()`. It will then apply `transmogrify` to `values[1]` and assign the result to `*(results.end()+1)`. This can lead only to disaster, because <em>there is no object</em> at `*results.end()`, much less at `*(results.end()+1)`! The call to `transform` is wrong, because it’s asking for assignments to be made to objects that don’t exist. ([Item 50](./item-50.md) explains how a debugging implementation of the STL can detect this problem at runtime.)

Programmers who make this kind of mistake almost always intend for the results of the algorithm they’re calling to be `insert`ed into the destination container. If that’s what you want to happen, you have to say so. The STL is a library, not a psychic. In this example, the way to say “please put `transform`’s results at the end of the container called `results`” is to call `back_inserter` to generate the iterator specifying the beginning of the destination range:

```cpp
vector<int> results;                          // apply transmogrify to
transform(values.begin(), values.end(),       // each object in values,
          back_inserter(results),             // inserting the return
          transmogrify);                      // values at the end of
                                              // results
```

Internally, the iterator returned by `back_inserter` causes `push_back` to be called, so you may use `back_inserter` with any container offering `push_back` (i.e., any of the standard sequence containers: `vector`, `string`, `deque`, and `list`). If you’d prefer to have an algorithm insert things at the front of a container you can use `front_inserter`. Internally, `front_inserter` makes use of `push_front`, so `front_inserter` works only for the containers offering that member function (i.e, `deque` and `list`):

```cpp
...                                            // same as before

list<int> results;                             // results is now a list

transform(values.begin(), values.end(),        // insert transform's
          front_inserter(results),             // results at the front of
          transmogrify);                       // results in reverse order
```

Because `front_inserter` causes each object added to `results` to be `push_front`ed, the order of the objects in `results` will be the <em>reverse</em> of the order of the corresponding objects in `values`. This is one reason why `front_inserter` isn’t used as often as `back_inserter`. Another reason is that `vector` doesn’t offer `push_front`, so `front_inserter` can’t be used with `vector`s.

If you want `transform` to put its output at the front of `results`, but you also want the output to be in the same order as the corresponding objects in `values`, just iterate over `values` in reverse order:

```cpp
list<int> results;                             // same as before

transform(values.rbegin(), values.rend(),      // insert transform's
          front_inserter(results),             // results at the front of
          transmogrify);                       // results; preserve the
                                               // relative object ordering
```

Given that `front_inserter` lets you force algorithms to insert their results at the front of a container and `back_inserter` lets you tell them to put their results at the back of a container, it’s little surprise that `inserter` allows you to force algorithms to insert their results into containers at arbitrary locations:

```cpp
vector<int> values;                                                // as before
...
vector<int> results;                                               // as before, except now
...                                                                // results has some data
                                                                   // in it prior to the call to
                                                                   // transform

transform(values.begin(), values.end(),                            // insert the
          inserter(results, results.begin() + results.size() / 2), // results of
          transmogrify);                                           // the trans-
                                                                   // mogrifica-
                                                                   // tions at
                                                                   // the middle
                                                                   // of results
```

Regardless of whether you use `back_inserter`, `front_inserter`, or `inserter`,† each insertion into the destination range is done one object at a time. [Item 5](./item-05.md) explains that this can be expensive for contiguous-memory containers (`vector`, `string`, and `deque`), but [Item 5](./item-05.md)’s suggested solution (using range member functions) can’t be applied when it’s an algorithm doing the inserting. In this example, `transform` will write to its destination range one value at a time, and there’s nothing you can do to change that.

When the container into which you’re inserting is a `vector` or a `string`, you can minimize the expense by following the advice of [Item 14](./item-14.md) and calling `reserve` in advance. You’ll still have to absorb the cost of shifting elements up each time an insertion takes place, but at least you’ll avoid the need to reallocate the container’s underlying memory:

```cpp
vector<int> values;                                                // as above
vector<int> results;
...

results.reserve(results.size() + values.size());                   // ensure that results has
                                                                   // the capacity for at least
                                                                   // values.size() more
                                                                   // elements

transform(values.begin(), values.end(),                            // as above,
          inserter(results, results.begin() + results.size() / 2), // but results
          transmogrify);                                           // won't do
                                                                   // any reallo-
                                                                   // cations
```

When using `reserve` to improve the efficiency of a series of insertions, always remember that `reserve` increases only a container’s <em>capacity</em>; the container’s size remains unchanged. Even after calling `reserve`, you must use an insert iterator (e.g., one of the iterators returned from `back_inserter`, `front_inserter`, or `inserter`) with an algorithm when you want that algorithm to add new elements to a `vector` or `string`.

To make this absolutely clear, here is the <em>wrong</em> way to improve the efficiency of the example at the beginning of this Item (the one where we append to `results` the outcome of `transmogrify`ing the data in `values`):

```cpp
vector<int> values;                                 // as above
vector<int> results;
...

results.reserve(results.size() + values.size());    // as above

transform(values.begin(), values.end(),             // write the results of
          results.end(),                            // the transmogrifications
          transmogrify);                            // to uninitialized memory;
                                                    // behavior is undefined!
```

In this code, `transform` blithely attempts to make assignments to the raw, uninitialized memory at the end of `results`. In general, this will fail at runtime, because assignment is an operation that makes sense only between two objects, not between one object and a chunk of primordial bits. Even if this code happens to do what you want it to, `results` won’t know about the new “objects” `transform` “created” in its unused capacity. As far as `results` would be aware, its size would be the same after the call to `transform` as it was before. Similarly, its end iterator would point to the same place it did prior to the call to `transform`. Conclusion? Using `reserve` without also using an insert iterator leads to undefined behavior inside algorithms as well as to corrupted containers.

The correct way to code this example uses both `reserve` <em>and</em> an insert iterator:

```cpp
vector<int> values;                                 // as above
vector<int> results;
...

results.reserve(results.size() + values.size());    // as above

transform(values.begin(), values.end(),             // write the results of
          back_inserter(results),                   // the transmogrifications
          transmogrify);                            // to the end of results,
                                                    // avoiding reallocations
                                                    // during the process
```

So far, I’ve assumed that you want algorithms like `transform` to insert their results as new elements into a container. This is a common desire, but sometimes you want to overwrite the values of existing container elements instead of inserting new ones. When that’s the case, you don’t need an insert iterator, but you still need to follow the advice of this Item and make sure your destination range is big enough.

For example, suppose you want `transform` to overwrite `results`’ elements. As long as `results` has at least as many elements as `values` does, that’s easy. If it doesn’t, you must either use `resize` to make sure it does,

```cpp
vector<int> values;
vector<int> results;
...

if (results.size() < values.size()) {              // make sure results is at
  results.resize(values.size());                   // least as big as values is
}

transform(values.begin(), values.end(),            // overwrite the first
          results.begin(),                         // values.size() elements of
          transmogrify);                           // results
```

or you can `clear` `results` and then use an insert iterator in the usual fashion:

```cpp
...

results.clear();                                // destroy all elements in
                                                // results

results.reserve(values.size());                 // reserve enough space

transform(values.begin(), values.end(),         // put transform's return
          back_inserter(results),               // values into results
          transmogrify);
```

This Item has demonstrated a number of variations on a theme, but I hope the underlying melody is what sticks in your mind. Whenever you use an algorithm requiring specification of a destination range, ensure that the destination range is big enough already or is increased in size as the algorithm runs. To increase the size as you go, use insert iterators, such as `ostream_iterator`s or those returned by `back_inserter`, `front_inserter`, or `inserter`. That’s all you need to remember.

> † Unlike `back_inserter` and `front_inserter`, which just call `push_back` and `push_front`, respectively, `inserter` returns an iterator that keeps track of its most recent insertion location. Subsequent insertions take place following the most recently inserted element.
