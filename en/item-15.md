# Item 15: Be aware of variations in string implementations.

Bjarne Stroustrup once wrote an article with the curious title, “Sixteen Ways to Stack a Cat” &#91;27&#93;. It turns out that there are almost as many ways to implement `string`s. As experienced and sophisticated software engineers, of course, we’re supposed to pooh-pooh “implementation details,” but if Einstein is right and God is in the details, reality requires that we sometimes get religion. Even when the details don’t matter, having some idea about them puts us in a position to be <em>sure</em> they don’t matter.

For example, what is the size of a `string` object? In other words, what value does `sizeof(string)` return? This could be an important question if you’re keeping a close eye on memory consumption, and you’re thinking of replacing a raw `char*` pointer with a `string` object.

The news about `sizeof(string)` is “interesting,” which is almost certainly what you do not want to hear if you’re concerned about space. While it’s not uncommon to find `string` implementations in which `string`s are the same size as `char*` pointers, it’s also easy to find `string` implementations where each `string` is seven times that size. Why the difference? To understand that, we have to know what data a `string` is likely to store as well as where it might decide to store it.

Virtually every `string` implementation holds the following information:

- The <strong>size</strong> of the string, i.e., the number of characters it contains.

- The <strong>capacity</strong> of the memory holding the string’s characters. (For a review of the difference between a string’s size and its capacity, see [Item 14](./item-14.md).)

- The <strong>value</strong> of the string, i.e., the characters making up the string.

In addition, a `string` may hold

- A copy of its <strong>allocator</strong>. For an explanation of why this field is optional, turn to [Item 10](./item-10.md) and read about the curious rules governing allocators.

`string` implementations that depend on reference counting also contain

- The <strong>reference count</strong> for the value.

Different `string` implementations put these pieces of information together in different ways. To demonstrate what I mean, I’ll show you the data structures used by four different `string` implementations. There’s nothing special about these selections. They all come from STL implementations that are commonly used. They just happen to be the `string` implementations in the first four libraries I checked.

In implementation A, each `string` object contains a copy of its allocator, the string’s size, its capacity, and a pointer to a dynamically allocated buffer containing both the reference count (the “`RefCnt`”) and the string’s value. In this implementation, a `string` object using the default allocator is four times the size of a pointer. With a custom allocator, the `string` object would be bigger by about the size of the allocator object:

<div id="fig-en-item-15-p744-1" class="book-figure">

![Value · Allocator · Size · Capacity · RefCnt · string · object · Implementation A · Pointer](/figures/effective-stl/en/p744-1.svg)

</div>

Implementation B’s `string` objects are the same size as a pointer, because they contain nothing but a pointer to a struct. Again, this assumes that the default allocator is used. As in Implementation A, if a custom allocator is used, the `string` object’s size will increase by about the size of the allocator object. In this implementation, use of the default allocator requires no space, thanks to an optimization present here but not present in Implementation A.

The object pointed to by B’s `string` contains the string’s size, capacity, and reference count, as well as a pointer to a dynamically allocated buffer holding the string’s value. The object also contains some additional data related to concurrency control in multithreaded systems. Such data is outside our purview here, so I’ve just labeled that part of the data structure “Other:”

<div id="fig-en-item-15-p744-2" class="book-figure">

![Pointer · Value · Size · Capacity · RefCnt · Other · string · object · Implementation B](/figures/effective-stl/en/p744-2.svg)

</div>

The box for “Other” is larger than the other boxes, because I’ve drawn the boxes to scale. If one box is twice the size of another, the larger box uses twice as many bytes as the smaller one. In Implementation B, the data for concurrency control is six times the size of a pointer.

`string` objects under Implementation C are always the size of a pointer, but this pointer points to a dynamically allocated buffer containing everything related to the string: its size, capacity, reference count, and value. There is no per-object allocator support. The buffer also holds some data concerning the shareability of the value, a topic we’ll not consider here, so I’ve labeled it “X”. (If you’re interested in why a reference counted value might not be shareable in the first place, consult [Item 29](./item-29.md) of <em>More Effective C++</em>.)

<div id="fig-en-item-15-p745-1" class="book-figure">

![Pointer · Value · Size · Capacity · RefCnt · X · string · object · Implementation C](/figures/effective-stl/en/p745-1.svg)

</div>

Implementation D’s `string` objects are seven times the size of a pointer (still assuming use of the default allocator). This implementation employs no reference counting, but each `string` contains an internal buffer large enough to represent string values of up to 15 characters. Small strings can thus be stored entirely within the `string` object, a feature sometimes known as the “small string optimization.” When a `string`’s capacity exceeds 15, the first part of the buffer is used as a pointer to dynamically allocated memory, and the `string`’s value resides in that memory:

<div id="fig-en-item-15-p745-2" class="book-figure">

![Value · Capacity · Implementation D · Allocator · Size · string · object · Pointer · Unused · Buffer · Space · (capacity · ≤ · 15) · (capacity &gt;](/figures/effective-stl/en/p745-2.svg)

</div>

These diagrams do more than just prove I can read source code and draw pretty pictures. They also allow you to deduce that creation of a `string` in a statement such as this,

```cpp
string s("Perse");          // Our dog is named "Persephone", but we
                            // usually just call her "Perse". Visit her web site
                                // at http://www.aristeia.com/Persephone/
```

will cost you zero dynamic allocations under Implementation D, one under Implementations A and C, and two under Implementation B (one for the object pointed to by the `string` object, one for the character buffer pointed to by that object). If you’re concerned about the number of times you dynamically allocate and deallocate memory, or if you’re concerned about the memory overhead that often accompanies such allocations, you might want to shy away from Implementation B. On the other hand, the fact that Implementation B’s data structure includes specific support for concurrency control in multithreaded systems might mean that it meets your needs better than implementations A or C, the number of dynamic allocations notwithstanding. (Implementation D requires no special support for multithreading, because it doesn’t use reference counting. For more on the interaction of threading and reference counted strings, see [Item 13](./item-13.md). For information on what you may reasonably hope for in the way of threading support in STL containers, consult [Item 12](./item-12.md).)

In a design based on reference counting, everything outside the `string` object can be shared by multiple `string`s (if they have the same value), so something else we can observe from the diagrams is that Implementation A offers less sharing than B or C. In particular, Implementations B and C can share a `string`’s size and capacity, thus potentially reducing the amortized per-object cost of storing that data. Interestingly, the fact that Implementation C fails to support per-object allocators means that it is the only implementation that can share allocators: all `string`s must use the same one! (Again, for details on the rules governing allocators, turn to [Item 10](./item-10.md).) Implementation D shares no data across `string` objects.

An interesting aspect of `string` behavior you can’t fully deduce from the diagrams is the policy regarding memory allocation for small strings. Some implementations refuse to allocate memory for fewer than a certain number of characters, and Implementations A and D are among them. Look again at this statement:

```cpp
string s("Perse");                    // s is a string of size 5
```

Implementation A has a minimum allocation size of 32 characters, so though `s`’s size is 5 under all implementations, its capacity under Implementation A is 31. (The 32nd character is presumably reserved for a trailing null, thus making it easy to implement the `c_str` member function.) Implementation D’s minimum buffer size is 16, including room for a trailing null, so under Implementation D, `s`’s capacity is 15. Of course, what distinguishes Implementation D in this area is that the memory for `string`s with capacity less than 16 is contained within the `string` object itself. Implementation B has no minimum allocation, and under Implementation B, `s`’s capacity is 7. (Why it’s not 6 or 5, I don’t know. I didn’t read the source code that closely, sorry.)

I hope it’s obvious that the various implementations’ policies on minimum allocations might be important to you if you expect to have lots of short strings and either (1) your release environment has very little memory or (2) you are concerned about locality of reference and want to cluster strings on as few pages as possible.

Clearly, `string` implementations have more degrees of freedom than are apparent at first glance, and equally clearly, different implementers have taken advantage of this design flexibility in different ways. Let’s summarize the things that vary:

- `string` values may or may not be reference counted. By default, many implementations do use reference counting, but they usually offer a way to turn it off, often via a preprocessor macro. [Item 13](./item-13.md) gives an example of specific conditions under which you might want to turn it off, but you might want to do so for other reasons, too. For example, reference counting helps only when strings are frequently copied, and some applications just don’t copy strings often enough to justify the overhead.

- `string` objects may range in size from one to at least seven times the size of `char*` pointers.

- Creation of a new string value may require zero, one, or two dynamic allocations.

- `string` objects may or may not share information on the string’s size and capacity.

- `string`s may or may not support per-object allocators.

- Different implementations have different policies regarding minimum allocations for character buffers.

Now, don’t get me wrong. I think `string` is one of the most important components of the standard library, and I encourage you to use it as often as you can. [Item 13](./item-13.md), for example, is devoted to why you should use `string` in place of dynamically allocated character arrays. At the same time, if you’re to make effective use of the STL, you need to be aware of the variability in `string` implementations, especially if you’re writing code that must run on different STL platforms and you face stringent performance requirements.

Besides, `string` seems so conceptually simple. Who’d have thought the implementations could be so interesting?
