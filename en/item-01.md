# Item 1: Choose your containers with care.

You know that C++ puts a variety of containers at your disposal, but do you realize just how varied that variety is? To make sure you haven’t overlooked any of your options, here’s a quick review.

- The <strong>standard STL sequence containers</strong>, `vector`, `string`, `deque`, and `list`.

- The <strong>standard STL associative containers</strong>, `set`, `multiset`, `map`, and `multimap`.

- The <strong>nonstandard sequence containers</strong> `slist` and `rope`. `slist` is a singly linked list, and `rope` is essentially a heavy-duty `string`. (A “rope” is a heavy-duty “string.” Get it?) You’ll find a brief overview of these nonstandard (but commonly available) containers in [Item 50](./item-50.md).

- The <strong>nonstandard associative containers</strong> `hash_set`, `hash_multiset`, `hash_map`, and `hash_multimap`. I examine these widely available hash-table-based variants on the standard associative containers in [Item 25](./item-25.md).

- `vector<char>` <strong>as a replacement for</strong> `string`. [Item 13](./item-13.md) describes the conditions under which such a replacement might make sense.

- `vector` <strong>as a replacement for the standard associative containers</strong>. As [Item 23](./item-23.md) makes clear, there are times when `vector` can outperform the standard associative containers in both time and space.

- Several <strong>standard non-STL containers</strong>, including arrays, `bitset`, `valarray`, `stack`, `queue`, and `priority_queue`. Because these are non-STL containers, I have little to say about them in this book, though [Item 16](./item-16.md) mentions a case where arrays are preferable to STL containers and [Item 18](./item-18.md) explains why `bitset` may be better than `vector<bool>`. It’s also worth bearing in mind that arrays can be used with STL algorithms, because pointers can be used as array iterators.

That’s a panoply of options, and it’s matched in richness by the range of considerations that should go into choosing among them. Unfortunately, most discussions of the STL take a fairly narrow view of the world of containers, ignoring many issues relevant to selecting the one that is most appropriate. Even the Standard gets into this act, offering the following guidance for choosing among `vector`, `deque`, and `list`:

`vector`, `list`, and `deque` offer the programmer different complexity trade-offs and should be used accordingly. `vector` is the type of sequence that should be used by default. `list` should be used when there are frequent insertions and deletions from the middle of the sequence. `deque` is the data structure of choice when most insertions and deletions take place at the beginning or at the end of the sequence.

If your primary concern is algorithmic complexity, I suppose this constitutes reasonable advice, but there is so much more to be concerned with.

In a moment, we’ll examine some of the important container-related issues that complement algorithmic complexity, but first I need to introduce a way of categorizing the STL containers that isn’t discussed as often as it should be. That is the distinction between contiguous-memory containers and node-based containers.

<em>Contiguous-memory containers</em> (also known as <em>array-based containers</em>) store their elements in one or more (dynamically allocated) chunks of memory, each chunk holding more than one container element. If a new element is inserted or an existing element is erased, other elements in the same memory chunk have to be shifted up or down to make room for the new element or to fill the space formerly occupied by the erased element. This kind of movement affects both performance (see Items 5 and 14) and exception safety (as we’ll soon see). The standard contiguous-memory containers are `vector`, `string`, and `deque`. The nonstandard `rope` is also a contiguous-memory container.

<em>Node-based containers</em> store only a single element per chunk of (dynamically allocated) memory. Insertion or erasure of a container element affects only pointers to nodes, not the contents of the nodes themselves, so element values need not be moved when something is inserted or erased. Containers representing linked lists, such as `list` and `slist`, are node-based, as are all the standard associative containers. (They’re typically implemented as balanced trees.) The nonstandard hashed containers use varying node-based implementations, as you’ll see in [Item 25](./item-25.md).

With this terminology out of the way, we’re ready to sketch some of the questions most relevant when choosing among containers. In this discussion, I omit consideration of non-STL-like containers (e.g., arrays, `bitset`s, etc.), because this is, after all, a book on the STL.

- <em>Do you need to be able to insert a new element at an arbitrary position in the container?</em> If so, you need a sequence container; associative containers won’t do.

- <em>Do you care how elements are ordered in the container?</em> If not, a hashed container becomes a viable choice. Otherwise, you’ll want to avoid hashed containers.

- <em>Must the container be part of standard C++?</em> If so, that eliminates hashed containers, `slist`, and `rope`.

- <em>What category of iterators do you require?</em> If they must be random access iterators, you’re technically limited to `vector`, `deque`, and `string`, but you’d probably want to consider `rope`, too. (See [Item 50](./item-50.md) for information on `rope`.) If bidirectional iterators are required, you must avoid `slist` (see [Item 50](./item-50.md)) as well as one common implementation of the hashed containers (see [Item 25](./item-25.md)).

- <em>Is it important to avoid movement of existing container elements when insertions or erasures take place?</em> If so, you’ll need to stay away from contiguous-memory containers (see [Item 5](./item-05.md)).

- <em>Does the data in the container need to be layout-compatible with C?</em> If so, you’re limited to `vector`s (see [Item 16](./item-16.md)).

- <em>Is lookup speed a critical consideration?</em> If so, you’ll want to look at hashed containers (see [Item 25](./item-25.md)), sorted `vector`s (see [Item 23](./item-23.md)), and the standard associative containers — probably in that order.

- <em>Do you mind if the underlying container uses reference counting?</em> If so, you’ll want to steer clear of `string`, because many `string` implementations are reference-counted (see [Item 13](./item-13.md)). You’ll need to avoid `rope`, too, because the definitive `rope` implementation is based on reference counting (see [Item 50](./item-50.md)). You have to represent your strings somehow, of course, so you’ll want to consider `vector<char>`.

- <em>Do you need transactional semantics for insertions and erasures?</em> That is, do you require the ability to reliably roll back insertions and erasures? If so, you’ll want to use a node-based container. If you need transactional semantics for multiple-element insertions (e.g., the range form — see [Item 5](./item-05.md)), you’ll want to choose `list`, because `list` is the only standard container that offers transactional semantics for multiple-element insertions. Transactional semantics are particularly important for programmers interested in writing exception-safe code. (Transactional semantics can be achieved with contiguous-memory containers, too, but there is a performance cost, and the code is not as straightforward. To learn more about this, consult [Item 17](./item-17.md) of Sutter’s <em>Exceptional C++</em> &#91;8&#93;.)

- <em>Do you need to minimize iterator, pointer, and reference invalidation?</em> If so, you’ll want to use node-based containers, because insertions and erasures on such containers never invalidate iterators, pointers, or references (unless they point to an element you are erasing). In general, insertions or erasures on contiguous-memory containers may invalidate all iterators, pointers, and references into the container.

- <em>Do you care if using</em> `swap` <em>on containers invalidates iterators, pointers, or references?</em> If so, you’ll need to avoid `string`, because `string` is alone in the STL in invalidating iterators, pointers, and references during `swap`s.

- <em>Would it be helpful to have a sequence container with random access iterators where pointers and references to the data are not invalidated as long as nothing is erased and insertions take place only at the ends of the container?</em> This is a very special case, but if it’s <em>your</em> case, `deque` is the container of your dreams. (Interestingly, `deque`’s iterators <em>may</em> be invalidated when insertions are made only at the ends of the container. `deque` is the only standard STL container whose iterators may be invalidated without also invalidating its pointers and references.)

These questions are hardly the end of the matter. For example, they don’t take into account the varying memory allocation strategies employed by the different container types. (Items 10 and 14 discuss some aspects of such strategies.) Still, they should be enough to convince you that, unless you have no interest in element ordering, standards conformance, iterator capabilities, layout compatibility with C, lookup speed, behavioral anomalies due to reference counting, the ease of implementing transactional semantics, or the conditions under which iterators are invalidated, you have more to think about than simply the algorithmic complexity of container operations. Such complexity is important, of course, but it’s far from the entire story.

The STL gives you lots of options when it comes to containers. If you look beyond the bounds of the STL, there are even more options. Before choosing a container, be sure to consider <em>all</em> your options. A “default container”? I don’t think so.
