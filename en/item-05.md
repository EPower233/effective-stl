# Item 5: Prefer range member functions to their single-element counterparts.

Quick! Given two vectors, `v1` and `v2`, what’s the easiest way to make `v1`’s contents be the same as the second half of `v2`’s? Don’t agonize over the definition of “half” when `v2` has an odd number of elements, just do something reasonable.

Time’s up! If your answer was

```cpp
v1.assign(v2.begin() + v2.size() / 2, v2.end());
```

or something quite similar, you get full credit and a gold star. If your answer involved more than one statement, but didn’t use any kind of loop, you get nearly full credit, but no gold star. If your answer involved a loop, you’ve got some room for improvement, and if your answer involved multiple loops, well, let’s just say that you really need this book.

By the way, if your response to the <em>answer</em> to the question included “Huh?”, pay close attention, because you’re going to learn something really useful.

This quiz is designed to do two things. First, it affords me an opportunity to remind you of the existence of the `assign` member function, a convenient beast that too many programmers overlook. It’s available for all the standard sequence containers (`vector`, `string`, `deque`, and `list`). Whenever you have to completely replace the contents of a container, you should think of assignment. If you’re just copying one container to another of the same type, `operator=` is the assignment function of choice, but as this example demonstrates, `assign` is available for the times when you want to give a container a completely new set of values, but `operator=` won’t do what you want.

The second reason for the quiz is to demonstrate why range member functions are superior to their single-element alternatives. A <em>range member function</em> is a member function that, like STL algorithms, uses two iterator parameters to specify a range of elements over which something should be done. Without using a range member function to solve this Item’s opening problem, you’d have to write an explicit loop, probably something like this:

```cpp
vector<Widget> v1, v2;              // assume v1 and v2 are vectors
                                    // of Widgets
...

v1.clear();
for (vector<Widget>::const_iterator ci = v2.begin() + v2.size() / 2;
    ci != v2.end();
    ++ci)
  v1.push_back(*ci);
```

[Item 43](./item-43.md) examines in detail why you should try to avoid writing explicit loops, but you don’t need to read that Item to recognize that writing this code is a lot more work than is writing the call to `assign`. As we’ll see shortly, the loop also happens to impose an efficiency penalty, but we’ll deal with that in a moment.

One way to avoid the loop is to follow the advice of [Item 43](./item-43.md) and employ an algorithm instead:

```cpp
v1.clear();
copy(v2.begin() + v2.size() / 2, v2.end(), back_inserter(v1));
```

Writing this is still more work than writing the call to `assign`. Furthermore, though no loop is present in this code, one certainly exists inside `copy` (see [Item 43](./item-43.md)). As a result, the efficiency penalty remains. Again, I’ll discuss that below. At this point, I want to digress briefly to observe that almost all uses of `copy` where the destination range is specified using an insert iterator (i.e., via `inserter`, `back_inserter`, or `front_inserter`) can be — <em>should</em> be — replaced with calls to range member functions. Here, for example, the call to `copy` can be replaced with a range version of `insert`:

```cpp
v1.insert(v1.end(), v2.begin() + v2.size() / 2, v2.end());
```

This involves slightly less typing than the call to `copy`, but it also says more directly what is happening: data is being inserted into `v1`. The call to `copy` expresses that, too, but less directly. It puts the emphasis in the wrong place. The interesting aspect of what is happening is not that elements are being copied, it’s that `v1` is having new data added to it. The `insert` member function makes that clear. The use of `copy` obscures it. There’s nothing interesting about the fact that things are being copied, because the STL is <em>built</em> on the assumption that things will be copied. Copying is so fundamental to the STL, it’s the topic of [Item 3](./item-03.md) in this book!

Too many STL programmers overuse `copy`, so the advice I just gave bears repeating: Almost all uses of `copy` where the destination range is specified using an insert iterator should be replaced with calls to range member functions.

Returning to our `assign` example, we’ve already identified two reasons to prefer range member functions to their single-element counterparts:

- It’s generally less work to write the code using the range member functions.

- Range member functions tend to lead to code that is clearer and more straightforward.

In short, range member functions yield code that is easier to write and easier to understand. What’s not to like?

Alas, some will dismiss these arguments as matters of programming style, and developers enjoy arguing about style issues almost as much as they enjoy arguing about which is the One True Editor. (As if there’s any doubt. It’s Emacs.) It would be helpful to have a more universally agreed-upon criterion for establishing the superiority of range member functions to their single-element counterparts. For the standard sequence containers, we have one: efficiency. When dealing with the standard sequence containers, application of single-element member functions makes more demands on memory allocators, copies objects more frequently, and/or performs redundant operations compared to range member functions that achieve the same end.

For example, suppose you’d like to copy an array of `int`s into the front of a `vector`. (The data might be in an array instead of a `vector` in the first place, because the data came from a legacy C API. For a discussion of the issues that arise when mixing STL containers and C APIs, see [Item 16](./item-16.md).) Using the `vector` range `insert` function, it’s honestly trivial:

```cpp
int data[numValues];                              // assume numValues is
                                                  // defined elsewhere
vector<int> v;

...

v.insert(v.begin(), data, data + numValues);      // insert the ints in data
                                                  // into v at the front
```

Using iterative calls to `insert` in an explicit loop, it would probably look more or less like this:

```cpp
vector<int>::iterator insertLoc(v.begin());
for (int i = 0; i < numValues; ++i) {
  insertLoc = v.insert(insertLoc, data[i]);
  ++insertLoc;
}
```

Notice how we have to be careful to save the return value of `insert` for the next loop iteration, then increment the returned iterator. If we didn’t update `insertLoc` after each insertion, we’d have two problems. First, all loop iterations after the first would yield undefined behavior, because each `insert` call would invalidate `insertLoc`. Second, even if `insertLoc` remained valid, we’d always insert at the front of the vector (i.e., at `v.begin()`), and the result would be that the `int`s copied into `v` would end up in reverse order.

If we follow the lead of [Item 43](./item-43.md) and replace the loop with a call to `copy`, we get something like this:

```cpp
copy(data, data + numValues, inserter(v, v.begin()));
```

By the time the `copy` template has been instantiated, the code based on `copy` and the code using the explicit loop will be almost identical, so for purposes of an efficiency analysis, we’ll focus on the explicit loop, keeping in mind that the analysis is equally valid for the code employing `copy`. Looking at the explicit loop just makes it easier to understand where the efficiency hits come from. Yes, that’s “hits,” plural, because the code using the single-element version of `insert` levies up to three different performance taxes on you, none of which you pay if you use the range version of `insert`.

The first tax consists of unnecessary function calls. Inserting `numValues` elements into `v` one at a time naturally costs you `numValues` calls to `insert`. Using the range form of `insert`, you pay for only one function call, a savings of `numValues-1` calls. Of course, it’s possible that inlining will save you from this tax, but then again, it’s possible that it won’t. Only one thing is sure. With the range form of `insert`, you definitely won’t pay it.

Inlining won’t save you from the second tax, which is the cost of inefficiently moving the existing elements in `v` to their final post-insertion positions. Each time `insert` is called to add a new value to `v`, every element above the insertion point must be moved up one position to make room for the new element. So the element at position <em>p</em> must be moved up to position <em>p+1</em>, etc. In our example, we’re inserting `numValues` elements at the front of `v`. That means that each element in `v` prior to the insertions will have to be shifted up a total of `numValues` positions. But each will be shifted up only one position each time `insert` is called, so each element will be moved a total of `numValues` times. If `v` has <em>n</em> elements prior to the insertions, a total of <em>n</em>&#42;`numValues` moves will take place. In this example, `v` holds `int`s, so each move will probably boil down to an invocation of `memmove`, but if `v` held a user-defined type like `Widget`, each move would incur a call to that type’s assignment operator or copy constructor. (Most calls would be to the assignment operator, but each time the last element in the vector was moved, that move would be accomplished by calling the element’s copy constructor.) In the general case, then, inserting `numValues` new objects one at a time into the front of a `vector<Widget>` holding <em>n</em> elements exacts a cost of <em>n</em>&#42;`numValues` function calls: (<em>n</em>-1)&#42;`numValues` calls to the `Widget` assignment operator and `numValues` calls to the `Widget` copy constructor. Even if these calls are inlined, you’re still doing the work to move the elements in `v` `numValues` times.

In contrast, the Standard requires that range `insert` functions move existing container elements directly into their final positions, i.e., at a cost of one move per element. The total cost is <em>n</em> moves, `numValues` to the copy constructor for the type of objects in the container, the remainder to that type’s assignment operator. Compared to the single-element `insert` strategy, the range `insert` performs <em>n</em>&#42;(`numValues`-1) fewer moves. Think about that for a minute. It means that if `numValues` is 100, the range form of `insert` would do 99% fewer moves than the code making repeated calls to the single-element form of `insert`!

Before I move on to the third efficiency cost of single-element member functions vis-à-vis their range counterparts, I have a minor correction. What I wrote in the previous paragraph is the truth and nothing but the truth, but it’s not quite the whole truth. A range `insert` function can move an element into its final position in a single move only if it can determine the distance between two iterators without losing its place. This is almost always possible, because all forward iterators offer this functionality, and forward iterators are nearly ubiquitous. All iterators for the standard containers offer forward iterator functionality. So do the iterators for the nonstandard hashed containers (see [Item 25](./item-25.md)). Pointers acting as iterators into arrays offer such functionality, too. In fact, the only standard iterators that don’t offer forward iterator capabilities are input and output iterators. Thus, everything I wrote above is true except when the iterators passed to the range form of `insert` are input iterators (e.g. `istream_iterator`s — see [Item 6](./item-06.md)). In that case only, range `insert` is allowed to move elements into their final positions one place at a time, and if it’s implemented that way, its advantage as regards number of element movements ceases to exist. (For output iterators, this issue fails to arise, because output iterators can’t be used to specify a range for `insert`.)

The final performance tax levied on those so foolish as to use repeated single-element insertions instead of a single range insertion has to do with memory allocation, though it has a nasty copying side to it, too. As [Item 14](./item-14.md) explains, when you try to insert an element into a vector whose memory is full, the vector allocates new memory with more capacity, copies its elements from the old memory to the new memory, destroys the elements in the old memory, and deallocates the old memory. Then it adds the element that is being inserted. [Item 14](./item-14.md) also explains that vector implementations increase their capacity by some multiplicative factor each time they run out of memory, so inserting `numValues` new elements often results in new memory being allocated a number of times proportional to the logarithm of `numValues`. Inserting 1000 elements one at a time into a vector with a growth rate of 1.5 could thus result in 18 new allocations† (including their incumbent copying of elements). In contrast (and, by now, predictably), a range insertion can figure out how much new memory it needs before it starts inserting things (assuming it is given forward iterators), so it need not reallocate a `vector`’s underlying memory more than once. As you can imagine, the savings can be considerable.

The analysis I’ve just performed is for `vector`s, but the same reasoning applies to `string`s, too. For `deque`s, the reasoning is similar, but `deque`s manage their memory differently from `vector`s and `string`s, so the argument about repeated memory allocations doesn’t apply. The argument about moving elements an unnecessarily large number of times, however, generally does apply (though the details are different), as does the observation about the number of function calls.

Among the standard sequence containers, that leaves only `list`, but here, too, there is a performance advantage to using a range form of `insert` instead of a single-element form. The argument about repeated function calls continues to be valid, of course, but, because of the way linked lists work, the copying and memory allocation issues fail to arise. Instead, there is a new problem: repeated superfluous assignments to the `next` and `prev` pointers of some nodes in the list.

Each time an element is added to a linked list, the list node holding that element must have its `next` and `prev` pointers set, and of course the node preceding the new node (let’s call it B, for “before”) must set its `next` pointer and the node following the new node (we’ll call it A, for “after”) must set its `prev` pointer:

<div id="fig-en-item-05-p704-1" class="book-figure">

![next · prev · data · Node B · Node A · Node being · inserted · Additional · nodes will be · inserted here](/figures/effective-stl/en/p704-1.svg)

</div>

When a series of new nodes is added one by one by calling `list`’s single-element `insert`, all but the last new node will set its `next` pointer <em>twice</em>, once to point to A, a second time to point to the element inserted after it. A will set its `prev` pointer to point to a new node each time one is inserted in front of it. If `numValues` nodes are inserted in front of A, `numValues`-1 superfluous assignments will be made to the inserted nodes’ `next` pointers, and `numValues`-1 superfluous assignments will be made to A’s `prev` pointer. All told, that’s 2&#42;(`numValues`-1) unnecessary pointer assignments. Pointer assignments are cheap, of course, but why pay for them if you don’t have to?

By now it should be clear that you don’t have to, and the key to evading the cost is to use `list`’s range form of `insert`. Because that function knows how many nodes will ultimately be inserted, it can avoid the superfluous pointer assignments, using only a single assignment to each pointer to set it to its proper post-insertion value.

For the standard sequence containers, then, a lot more than programming style is on the line when choosing between single-element insertions and range insertions. For the associative containers, the efficiency case is harder to make, though the issue of extra function call overhead for repeated calls to single-element `insert` continues to apply. Furthermore, certain special kinds of range insertions may lead to optimization possibilities in associative containers, too, but as far as I can tell, such optimizations currently exist only in theory. By the time you read this, of course, theory may have become practice, so range insertions into associative containers may indeed be more efficient than repeated single-element insertions. Certainly they are never <em>less</em> efficient, so you have nothing to lose by preferring them.

Even without the efficiency argument, the fact remains that using range member functions requires less typing as you write the code, and it also yields code that is easier to understand, thus enhancing your software’s long-term maintainability. Those two characteristics alone should convince you to prefer range member functions. The efficiency edge is really just a bonus.

Having droned on this long about the wonder of range member functions, it seems only appropriate that I summarize them for you. Knowing which member functions support ranges makes it a lot easier to recognize opportunities to use them. In the signatures below, the parameter type `iterator` literally means the iterator type for the container, i.e, <em>container</em>::`iterator`. The parameter type `InputIterator`, on the other hand, means that any input iterator is acceptable.

- <strong>Range construction</strong>. All standard containers offer a constructor of this form:

```cpp
  container::container(InputIterator begin,   // beginning of range
                      InputIterator end);     // end of range
```

When the iterators passed to this constructor are `istream_iterator`s or `istreambuf_iterator`s (see [Item 29](./item-29.md)), you may encounter C++’s most astonishing parse, one that causes your compilers to interpret this construct as a function declaration instead of as the definition of a new container object. [Item 6](./item-06.md) tells you everything you need to know about that parse, including how to defeat it.

- <strong>Range insertion</strong>. All standard sequence containers offer this form of `insert`:

```cpp
  void container::insert(iterator position,     // where to insert the range
                       InputIterator begin,     // start of range to insert
                       InputIterator end);      // end of range to insert
```

Associative containers use their comparison function to determine where elements go, so they offer a signature that omits the position parameter:

```cpp
  void container::insert(InputIterator begin, InputIterator end);
```

When looking for ways to replace single-element `insert`s with range versions, don’t forget that some single-element variants camouflage themselves by adopting different function names. For example, `push_front` and `push_back` both insert single elements into containers, even though they’re not called `insert`. If you see a loop calling `push_front` or `push_back`, or if you see an algorithm such as `copy` being passed `front_inserter` or `back_inserter` as a parameter, you’ve discovered a place where a range form of `insert` is likely to be a superior strategy.

- <strong>Range erasure</strong>. Every standard container offers a range form of `erase`, but the return types differ for sequence and associative containers. Sequence containers provide this,

```cpp
  iterator container::erase(iterator begin, iterator end);
```

while associative containers offer this:

```cpp
  void container::erase(iterator begin, iterator end);
```

Why the difference? The claim is that having the associative container version of `erase` return an iterator (to the element following the one that was erased) would incur an unacceptable performance penalty. I’m one of many who find this claim specious, but the Standard says what the Standard says, and what the Standard says is that sequence and associative container versions of `erase` have different return types.

Most of this Item’s efficiency analysis for `insert` has analogues for `erase`. The number of function calls is still greater for repeated calls to single-element `erase` than for a single call to range `erase.` Element values must still be shifted one position at a time towards their final destination when using single-element `erase`, while range `erase` can move them into their final positions in a single move.

One argument about `vector`’s and `string`’s `insert` that fails to apply to `erase` has to do with repeated allocations. (For `erase`, of course, it would concern repeated <em>de</em>allocations.) That’s because the memory for `vector`s and `string`s automatically grows to accommodate new elements, but it doesn’t automatically shrink when the number of elements is reduced. ([Item 17](./item-17.md) describes how you may reduce the unnecessary memory held by a `vector` or `string`.)

One particularly important manifestation of range `erase` is the `erase-remove` idiom. You can read all about it in [Item 32](./item-32.md).

- <strong>Range assignment</strong>. As I noted at the beginning of this Item, all standard sequence containers offer a range form of `assign`:

```cpp
  void container::assign(InputIterator begin, InputIterator end);
```

So there you have it, three solid arguments for preferring range member functions to their single-element counterparts. Range member functions are easier to write, they express your intent more clearly, and they exhibit higher performance. That’s a troika that’s hard to beat.

> † Because $\log_{1.5} 1000 = 18$ (rounding up to an integer).
