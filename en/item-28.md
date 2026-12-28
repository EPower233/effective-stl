# Item 28: Understand how to use a reverse&#95;iterator’s base iterator.

Invoking the `base` member function on a `reverse_iterator` yields the “corresponding” `iterator`, but it’s not really clear what that means. As an example, take a look at this code, which puts the numbers 1-5 in a vector, sets a `reverse_iterator` to point to the 3, and initializes an `iterator` to the `reverse_iterator`’s base:

```cpp
vector<int> v;
v.reserve(5);                              // see Item 14

for (int i = 1; i <= 5; ++i) {             // put 1-5 in the vector
  v.push_back(i);
}

vector<int>::reverse_iterator ri =         // make ri point to the 3
  find(v.rbegin(), v.rend(), 3);

vector<int>::iterator i(ri.base());        // make i the same as ri's base
```

After executing this code, things can be thought of as looking like this:

<div id="fig-en-item-28-p797-1" class="book-figure">

![1 · 2 · 3 · 4 · 5 · begin() · end() · rbegin() · rend() · ri · i](/figures/effective-stl/en/p797-1.svg)

</div>

This picture is nice, displaying the characteristic offset of a `reverse_iterator` and its corresponding base `iterator` that mimics the offset of `rbegin()` and `rend()` with respect to `begin()` and `end()`, but it doesn’t tell you everything you need to know. In particular, it doesn’t explain how to use `i` to perform operations you’d like to perform on `ri`.

As [Item 26](./item-26.md) explains, some container member functions accept only `iterator`s as iterator parameters, so if you want to, say, insert a new element at the location identified by `ri`, you can’t do it directly; `vector`’s `insert` function won’t take `reverse_iterator`s. You’d have a similar problem if you wanted to erase the element pointed to by `ri`. The `erase` member functions reject `reverse_iterator`s, insisting instead on `iterator`s. To perform insertions or erasures, you must convert `reverse_iterator`s into `iterator`s via `base`, then use the `iterator`s to get the jobs done.

So let’s suppose you <em>do</em> want to insert a new element into `v` at the position indicated by `ri`. In particular, let’s assume you want to insert the value 99. Bearing in mind that `ri` is part of a traversal from right to left in the picture above and that insertion takes place in <em>front</em> of the element indicated by the iterator used to specify the insertion position, we’d expect the 99 to end up in front of the 3 with respect to a reverse traversal. After the insertion, then, `v` would look like this:

<div id="fig-en-item-28-p798-1" class="book-figure">

![1 · 2 · 3 · 99 · 4 · 5](/figures/effective-stl/en/p798-1.svg)

</div>

Of course, we can’t use `ri` to indicate where to insert something, because it’s not an `iterator`. We must use `i` instead. As noted above, when `ri` points at 3, `i` (which is `ri.base()`) points at 4. That’s exactly where `i` needs to point for an insertion if the inserted value is to end up where it would have had we been able to use `ri` to specify the insertion location. Conclusion?

- To emulate insertion at a position specified by a `reverse_iterator` `ri`, insert at the position `ri.base()` instead. For purposes of insertion, `ri` and `ri.base()` are equivalent, and `ri.base()` is truly the `iterator` <em>corresponding</em> to `ri`.

Let us now consider erasing an element. Look again at the relationship between `ri` and `i` in the original vector (i.e., prior to the insertion of 99):

<div id="fig-en-item-28-p798-2" class="book-figure">

![1 · 2 · 3 · 4 · 5 · ri · i](/figures/effective-stl/en/p798-2.svg)

</div>

If we want to erase the element pointed to by `ri`, we can’t just use `i`, because `i` doesn’t point to the same element as `ri`. Instead, we must erase the element <em>preceding</em> `i`. Hence,

- To emulate erasure at a position specified by a `reverse_iterator` `ri`, erase at the position <em>preceding</em> `ri.base()` instead. For purposes of erasure, `ri` and `ri.base()` are <em>not</em> equivalent, and `ri.base()` is <em>not</em> the `iterator` corresponding to `ri`.

It’s worth looking at the code to perform such an erasure, because it holds a surprise.

```cpp
vector<int> v;

...                                     // as above, put 1-5 in v

vector<int>::reverse_iterator ri =      // as above, make ri point to the 3
  find(v.rbegin(), v.rend(), 3);

v.erase(--ri.base());                   // attempt to erase at the position
                                        // preceding ri.base(); for a vector,
                                        // this will typically not compile
```

There’s nothing wrong with this design. The expression `--ri.base()` correctly specifies the element we’d like to erase. Furthermore, this code will work with every standard container except `vector` and `string`. It might work with `vector` and `string`, too, but for many `vector` and `string` implementations, it won’t compile. In such implementations, `iterator`s (and `const_iterator`s) are implemented as built-in pointers, so the result of `ri.base()` is a pointer.

Both C and C++ dictate that pointers returned from functions shall not be modified, so for STL platforms where `string` and `vector` `iterator`s are pointers, expressions like `--ri.base()` won’t compile. To portably erase something at a position specified by a `reverse_iterator`, then, you must take pains to avoid modifying `base`’s return value. No problem. If you can’t decrement the result of calling `base`, just increment the `reverse_iterator` and <em>then</em> call `base`!

```cpp
...                                    // as above

v.erase((++ri).base());                // erase the element pointed to by
                                       // ri; this should always compile
```

Because this approach works with every standard container, it is the preferred technique for erasing an element pointed to by a `reverse_iterator`.

It should now be clear that it’s not accurate to say that a `reverse_iterator`’s `base` member function returns the “corresponding” `iterator`. For insertion purposes, it does, but for erasure purposes, it does not. When converting `reverse_iterator`s to `iterator`s, it’s important that you know what you plan to do with the resulting `iterator`, because only then can you determine whether the `iterator` you have is the one you need.
