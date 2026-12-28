# Item 14: Use reserve to avoid unnecessary reallocations.

One of the most marvelous things about STL containers is that they automatically grow to accommodate as much data as you put into them, provided only that you don’t exceed their maximum size. (To discover this maximum, just call the aptly named `max_size` member function.) For `vector` and `string`, growth is handled by doing the moral equivalent of a `realloc` whenever more space is needed. This `realloc`-like operation has four parts:

1. Allocate a new block of memory that is some multiple of the container’s current capacity. In most implementations, `vector` and `string` capacities grow by a factor of between 1.5 and 2 each time.

2. Copy all the elements from the container’s old memory into its new memory.

3. Destroy the objects in the old memory.

4. Deallocate the old memory.

Given all that allocation, deallocation, copying, and destruction, it should not stun you to learn that these steps can be expensive. Naturally, you don’t want to perform them any more frequently than you have to. If that doesn’t strike you as natural, perhaps it will when you consider that each time these steps occur, all iterators, pointers, and references into the `vector` or `string` are invalidated. That means that the simple act of inserting an element into a `vector` or `string` may also require updating other data structures that use iterators, pointers, or references into the `vector` or `string` being expanded.

The `reserve` member function allows you to minimize the number of reallocations that must be performed, thus avoiding the costs of reallocation and iterator/pointer/reference invalidation. Before I explain how `reserve` can do that, however, let me briefly recap four interrelated member functions that are sometimes confused. Among the standard containers, only `vector` and `string` offer all of these functions.

- `size()` tells you how many elements are in the container. It does <em>not</em> tell you how much memory the container has allocated for the elements it holds.

- `capacity()` tells you how many elements the container can hold in the memory it has already allocated. This is how many <em>total elements</em> the container can hold in that memory, not how many <em>more</em> elements it can hold. If you’d like to find out how much unoccupied memory a `vector` or `string` has, you must subtract `size()` from `capacity()`. If `size` and `capacity` return the same value, there is no empty space in the container, and the next insertion (via `insert` or `push_back`, etc.) will trigger the reallocation steps above.

- `resize(Container::size_type n)` forces the container to change to `n` the number of elements it holds. After the call to `resize`, `size` will return `n`. If `n` is smaller than the current size, elements at the end of the container will be destroyed. If `n` is larger than the current size, new elements will be added to the end of the container, either by copying a default-constructed element or by copying an object you provide via an additional parameter. If `n` is larger than the current capacity, a reallocation will take place before elements are added.

- `reserve(Container::size_type n)` forces the container to change its capacity to at least `n`, provided `n` is no less than the current size. This typically forces a reallocation, because the capacity needs to be increased. (If `n` is less than the current capacity, `vector` ignores the call and does nothing. `string` <em>may</em> reduce its capacity to the maximum of `size()` and `n`, but the `string`’s size definitely remains unchanged. In my experience, using `reserve` to trim the excess capacity from a `string` is generally less successful than using “the swap trick,” which is the topic of [Item 17](./item-17.md).) Note that calling `reserve` never changes the number of elements in a container (i.e., its size).

This recap should make it clear that reallocations (including their constituent memory allocations and deallocations, object copying and destruction, and invalidation of iterators, pointers, and references) occur whenever an element needs to be inserted and the container’s capacity is insufficient. The key to avoiding reallocations, then, is to use `reserve` to set a container’s capacity to a sufficiently large value as soon as possible, ideally right after the container is constructed.

For example, suppose you’d like to create a `vector<int>` holding the values 1–1000. Without using `reserve`, you might do it like this:

```cpp
vector<int> v;

for (int i = 1; i <= 1000; ++i) v.push_back(i);
```

This code will typically result in between two and 18 reallocations during the course of the loop.

Modifying the code to use `reserve` gives us this:

```cpp
vector<int> v;
v.reserve(1000);

for (int i = 1; i <= 1000; ++i) v.push_back(i);
```

This should result in zero reallocations during the loop.

The relationship between `size` and `capacity` makes it possible to predict when an insertion will cause a `vector` or `string` to perform a reallocation, and that, in turn, makes it possible to predict when an insertion will invalidate iterators, pointers, and references into a container. For example, given this code,

```cpp
string s;

...

if (s.size() < s.capacity()) {
  s.push_back('x');
}
```

the call to `push_back` can’t invalidate iterators (other than to `s`’s end), pointers, or references into the string, because the string’s capacity is guaranteed to be greater than its size. If, instead of performing a `push_back`, the code did an `insert` into an arbitrary location in the string, we’d still be guaranteed that no reallocation would take place during the insertion, but, in accord with the usual rule for iterator invalidation accompanying a `string` insertion, all iterators/pointers/references from the insertion point to the end of the string would be invalidated.

Getting back to the main point of this Item, there are two common ways to use `reserve` to avoid unneeded reallocations. The first is applicable when you know exactly or approximately how many elements will ultimately end up in your container. In that case, as in the `vector` code above, you simply reserve the appropriate amount of space in advance. The second way is to reserve the maximum space you could ever need, then, once you’ve added all your data, trim off any excess capacity. The trimming part isn’t difficult, but I’m not going to show it here, because there’s a trick to it. To learn the trick, turn to [Item 17](./item-17.md).
