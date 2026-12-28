# Item 32: Follow remove-like algorithms by erase if you really want to remove something.

I begin this Item with a review of `remove`, because `remove` is the most confusing algorithm in the STL. Misunderstanding `remove` is easy, and it’s important to dispel all doubt about what `remove` does, why it does it, and how it goes about doing it.

Here is the declaration for `remove`:

```cpp
template<class ForwardIterator, class T>
ForwardIterator remove(ForwardIterator first, ForwardIterator last,
                        const T& value);
```

Like all algorithms, `remove` receives a pair of iterators identifying the range of elements over which it should operate. It does not receive a container, so `remove` doesn’t know which container holds the elements it’s looking at. Furthermore, it’s not possible for `remove` to discover that container, because there is no way to go from an iterator to the container corresponding to that iterator.

Think for a moment about how one eliminates elements from a container. The only way to do it is to call a member function on that container, almost always some form of `erase`. (`list` has a couple of member functions that eliminate elements and are not named `erase`, but they’re still member functions.) Because the only way to eliminate an element from a container is to invoke a member function on that container, and because `remove` cannot know the container holding the elements on which it is operating, <em>it is not possible for</em> `remove` <em>to eliminate elements from a container</em>. That explains the otherwise baffling observation that `remove`ing elements from a container never changes the number of elements in the container:

```cpp
vector<int> v;                         // create a vector<int> and fill it with
v.reserve(10);                         // the values 1-10. (See Item 14 for an
for (int i = 1; i <= 10; ++i) {        // explanation of the reserve call.)
  v.push_back(i);
}

cout << v.size();                      // prints 10

v[3] = v[5] = v[9] = 99;               // set 3 elements to 99

remove(v.begin(), v.end(), 99);        // remove all elements with value 99

cout << v.size();                      // still prints 10!
```

To make sense of this example, memorize the following:

`remove` doesn’t “really” remove anything, because it can’t.

Repetition is good for you:

`remove` doesn’t “really” remove anything, <em>because it can’t</em>.

`remove` doesn’t know the container it’s supposed to remove things from, and without that container, there’s no way for it to call the member functions that are necessary if one is to “really” remove something.

That explains what `remove` doesn’t do, and it explains why it doesn’t do it. What we need to review now is what remove <em>does</em> do.

Very briefly, `remove` moves elements in the range it’s given until all the “unremoved” elements are at the front of the range (in the same relative order they were in originally). It returns an iterator pointing one past the last “unremoved” element. This return value is the “new logical end” of the range.

In terms of our example, this is what `v` looks like prior to calling `remove`,

<div id="fig-en-item-32-p814-1" class="book-figure">

![1 · 2 · 3 · 99 · 5 · 7 · 8 · 9 · v.begin() · v.end()](/figures/effective-stl/en/p814-1.svg)

</div>

and if we store `remove`’s return value in a new iterator called `newEnd`,

```cpp
vector<int>::iterator newEnd(remove(v.begin(), v.end(), 99));
```

this is what `v` looks like after the call:

<div id="fig-en-item-32-p814-2" class="book-figure">

![v.begin() · v.end() · newEnd · 1 · 2 · 3 · 5 · 7 · 8 · 9 · ?](/figures/effective-stl/en/p814-2.svg)

</div>

Here I’ve used question marks to indicate the values of elements that have been conceptually removed from `v` but continue to exist.

It seems logical that if the “unremoved” elements are in `v` between `v.begin()` and `newEnd`, the “removed” elements must be between `newEnd` and `v.end()`. <em>This is not the case!</em> The “removed” values aren’t necessarily in `v` any longer at all. `remove` doesn’t change the order of the elements in a range so that all the “removed” ones are at the end, it arranges for all the “unremoved” values to be at the beginning. Though the Standard doesn’t require it, the elements beyond the new logical end of the range typically <em>retain their old values</em>. After calling `remove`, `v looks` like this in every implementation I know:

<div id="fig-en-item-32-p815-1" class="book-figure">

![v.begin() · v.end() · newEnd · 1 · 2 · 3 · 5 · 7 · 8 · 9 · 99](/figures/effective-stl/en/p815-1.svg)

</div>

As you can see, two of the “99” values that used to exist in `v` are no longer there, while one “99” remains. In general, after calling `remove`, the values removed from the range may or may not continue to exist in the range. Most people find this surprising, but why? You asked `remove` to get rid of some values, so it did. You didn’t ask it to put the removed values in a special place where you could get at them later, so it didn’t. What’s the problem? (If you don’t want to lose any values, you should probably be calling `partition` or `stable_partition` instead of `remove`. `partition` and `stable_partition` are described in [Item 31](./item-31.md).)

`remove`’s behavior sounds spiteful, but it’s simply a fallout of the way the algorithm operates. Internally, `remove` walks down the range, overwriting values that are to be “removed” with later values that are to be retained. The overwriting is accomplished by making assignments to the elements holding the values to be overwritten.

You can think of `remove` as performing a kind of compaction, where the values to be removed play the role of holes that are filled during compaction. For our vector `v`, it plays out as follows.

1. `remove` examines `v[0]`, sees that its value isn’t supposed to be removed, and moves on to `v[1]`. It does the same for `v[1]` and `v[2]`.

2. It sees that `v[3]` should be removed, so it notes that `v[3]`’s value may be overwritten, and it moves on to `v[4]`. This is akin to noting that `v[3]` is a “hole” that needs to be filled.

3. It sees that `v[4]`’s value should be retained, so it assigns `v[4]` to `v[3]`, notes that `v[4]` may now be overwritten, and moves on to `v[5]`. Continuing the compaction analogy, it “fills” `v[3]` with `v[4]` and notes that `v[4]` is now a hole.

4. It finds that `v[5]` should be removed, so it ignores it and moves on to `v[6]`. It continues to remember that `v[4]` is a hole waiting to be filled.

5. It sees that `v[6]` is a value that should be kept, so it assigns `v[6]` to `v[4]`, remembers that `v[5]` is now the next hole to be filled, and moves on to `v[7]`.

6. In a manner analogous to the above, it examines `v[7]`, `v[8]` and `v[9]`. It assigns `v[7]` to `v[5]` and `v[8]` to `v[6]`, ignoring `v[9]`, because the value at `v[9]` is to be removed.

7. It returns an iterator indicating the next element to be overwritten, in this case the element at `v[7]`.

You can envision the values moving around in `v` as follows:

<div id="fig-en-item-32-p816-1" class="book-figure">

![1 · 2 · 3 · 99 · 5 · 7 · 8 · 9](/figures/effective-stl/en/p816-1.svg)

</div>

As [Item 33](./item-33.md) explains, the fact that `remove` overwrites some of the values it is removing has important repercussions when those values are pointers. For this Item, however, it’s enough to understand that `remove` doesn’t eliminate any elements from a container, because it can’t. Only container member functions can eliminate container elements, and that’s the whole point of this Item: You should follow `remove` by `erase` if you really want to remove something.

The elements you want to erase are easy to identify. They’re the elements of the original range that start at the “new logical end” of the range and continue until the real end of the range. To get rid of these elements, all you need to do is call the range form of erase (see [Item 5](./item-05.md)) with these two iterators. Because `remove` itself conveniently returns the iterator for the new logical end of the range, the call is straightforward:

```cpp
vector<int> v;                                      // as before
...

v.erase(remove(v.begin(), v.end(), 99), v.end());   // really remove all
                                                    // elements with value 99

cout << v.size();                                   // now returns 7
```

Passing `remove`’s return value as the first argument to the range form of `erase` is so common, it’s idiomatic. In fact, `remove` and `erase` are so closely allied, the two are merged in the `list` member function `remove`. This is the only function in the STL named `remove` that eliminates elements from a container:

```cpp
list<int> li;                     // create a list

...                               // put some values into it

li.remove(99);                    // eliminate all elements with value 99;
                                  // this really removes elements, so li's
                                  // size may change
```

Frankly, calling this function `remove` is an inconsistency in the STL. The analogous function in the associative containers is called `erase`, and `list`’s `remove` should be called `erase`, too. It’s not, however, so we all have to get used to it. The world in which we frolic may not be the best of all possible worlds, but it is the one we’ve got. (On the plus side, [Item 44](./item-44.md) points out that, for lists, calling the `remove` member function is more efficient than applying the `erase-remove` idiom.)

Once you understand that `remove` can’t “really” remove things from a container, using it in conjunction with `erase` becomes second nature. The only other thing you need to bear in mind is that `remove` isn’t the only algorithm for which this is the case. There are two other “`remove`-like” algorithms: `remove_if` and `unique`.

The similarity between `remove` and `remove_if` is so straightforward, I won’t dwell on it, but `unique` also behaves like `remove`. It is asked to remove things (adjacent repeated values) from a range without having access to the container holding the range’s elements. As a result, you must also pair calls to `unique` with calls to `erase` if you really want to remove elements from a container. `unique` is also analogous to `remove` in its interaction with `list`. Just as `list::remove` really removes things (and does so more efficiently than the `erase-remove` idiom), `list::unique` really removes adjacent duplicates (also with greater efficiency than would `erase-unique`).
