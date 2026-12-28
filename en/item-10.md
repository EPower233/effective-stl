# Item 10: Be aware of allocator conventions and restrictions.

Allocators are weird. They were originally developed as an abstraction for memory models that would allow library developers to ignore the distinction between `near` and `far` pointers in certain 16-bit operating systems (i.e., DOS and its pernicious spawn), but that effort failed. Allocators were also designed to facilitate the development of memory managers that are full-fledged objects, but it turned out that that approach led to efficiency degradations in some parts of the STL. To avoid the efficiency hits, the C++ Standardization Committee added wording to the Standard that emasculated allocators as objects, yet simultaneously expressed the hope that they would suffer no loss of potency from the operation.

There’s more. Like `operator new` and `operator new[]`, STL allocators are responsible for allocating (and deallocating) raw memory, but an allocator’s client interface bears little resemblance to that of `operator new`, `operator new[]`, or even `malloc`. Finally (and perhaps most remarkable), most of the standard containers <em>never ask</em> their associated allocator for memory. Never. The end result is that allocators are, well, allocators are weird.

That’s not their fault, of course, and at any rate, it doesn’t mean they’re useless. However, before I explain what allocators are good for (that’s the topic of [Item 11](./item-11.md)), I need to explain what they’re not good for. There are a number of things that allocators <em>seem</em> to be able to do, but can’t, and it’s important that you know the boundaries of the field before you try to start playing. If you don’t, you’ll get injured for sure. Besides, the truth about allocators is so peculiar, the mere act of summarizing it is both enlightening and entertaining. At least I hope it is.

The list of restrictions on allocators begins with their vestigial typedefs for pointers and references. As I mentioned, allocators were originally conceived of as abstractions for memory models, and as such it made sense for allocators to provide typedefs for pointers and references in the memory model they defined. In the C++ standard, the default allocator for objects of type `T` (cunningly known as `allocator<T>`) offers the typedefs `allocator<T>::pointer` and `allocator<T>::reference`, and it is expected that user-defined allocators will provide these typedefs, too.

Old C++ hands immediately recognize that this is suspect, because there’s no way to fake a reference in C++. Doing so would require the ability to overload `operator.` (“operator dot”), and that’s not permitted. In addition, creating objects that act like references is an example of the use of <em>proxy objects</em>, and proxy objects lead to a number of problems. (One such problem motivates [Item 18](./item-18.md). For a comprehensive discussion of proxy objects, turn to [Item 30](./item-30.md) of <em>More Effective C++</em>, where you can read about when they work as well as when they do not.)

In the case of allocators in the STL, it’s not any technical shortcomings of proxy objects that render the pointer and reference typedefs impotent, it’s the fact that the Standard explicitly allows library implementers to assume that every allocator’s `pointer` typedef is a synonym for `T*` and every allocator’s `reference` typedef is the same as `T&`. That’s right, library implementers may ignore the typedefs and use raw pointers and references directly! So even if you could somehow find a way to write an allocator that successfully provided new pointer and reference types, it wouldn’t do any good, because the STL implementations you were using would be free to ignore your typedefs. Neat, huh?

While you’re admiring that quirk of standardization, I’ll introduce another. Allocators are objects, and that means they may have member functions, nested types and typedefs (such as `pointer` and `reference`), etc., but the Standard says that an implementation of the STL is permitted to assume that all allocator objects of the same type are equivalent and always compare equal. Offhand, that doesn’t sound so awful, and there’s certainly good motivation for it. Consider this code:

```cpp
template<typename T>                             // a user-defined allocator
class SpecialAllocator { ... };                  // template

typedef SpecialAllocator<Widget> SAW;            // SAW = "SpecialAllocator
                                                 // for Widgets"

list<Widget, SAW> L1;
list<Widget, SAW> L2;

...

L1.splice(L1.begin(), L2);                       // move L2's nodes to the
                                                 // front of L1
```

Recall that when `list` elements are spliced from one `list` to another, nothing is copied. Instead, a few pointers are adjusted, and the list nodes that used to be in one `list` find themselves in another. This makes splicing operations both fast and exception-safe. In the example above, the nodes that were in `L2` prior to the splice are in `L1` after the splice.

When `L1` is destroyed, of course, it must destroy all its nodes (and deallocate their memory), and because it now contains nodes that were originally part of `L2`, `L1`’s allocator must deallocate the nodes that were originally allocated by `L2`’s allocator. Now it should be clear why the Standard permits implementers of the STL to assume that allocators of the same type are equivalent. It’s so memory allocated by one allocator object (such as `L2`’s) may be safely deallocated by another allocator object (such as `L1`’s). Without being able to make such an assumption, splicing operations would be more difficult to implement. Certainly they wouldn’t be as efficient as they can be now. (The existence of splicing operations affects other parts of the STL, too. For another example, see [Item 4](./item-04.md).)

That’s all well and good, but the more you think about it, the more you’ll realize just how draconian a restriction it is that STL implementations may assume that allocators of the same type are equivalent. It means that portable allocator objects — allocators that will function correctly under different STL implementations — may not have state. Let’s be explicit about this: it means that <em>portable allocators may not have any nonstatic data members</em>, at least not any that affect their behavior. None. Nada. That means, for example, you can’t have one `SpecialAllocator<int>` that allocates from one heap and a different `SpecialAllocator<int>` that allocates from a different heap. Such allocators wouldn’t be equivalent, and STL implementations exist where attempts to use both allocators could lead to corrupt runtime data structures.

Notice that this is a <em>runtime</em> issue. Allocators with state will compile just fine. They just may not run the way you expect them to. The responsibility for ensuring that all allocators of a given type are equivalent is yours. Don’t expect compilers to issue a warning if you violate this constraint.

In fairness to the Standardization Committee, I should point out that it included the following statement immediately after the text that permits STL implementers to assume that allocators of the same type are equivalent:

Implementors are encouraged to supply libraries that ... support non-equal instances. In such implementations, ... the semantics of containers and algorithms when allocator instances compare non-equal are implementation-defined.

This is a lovely sentiment, but as a user of the STL who is considering the development of a custom allocator with state, it offers you next to nothing. You can take advantage of this statement only if (1) you know that the STL implementations you are using support inequivalent allocators, (2) you are willing to delve into their documentation to determine whether the implementation-defined behavior of “non-equal” allocators is acceptable to you, and (3) you’re not concerned about porting your code to STL implementations that may take advantage of the latitude expressly extended to them by the Standard. In short, this paragraph — paragraph 5 of section 20.1.5, for those who insist on knowing — is the Standard’s “I have a dream” speech for allocators. Until that dream becomes common reality, programmers concerned about portability will limit themselves to custom allocators with no state.

I remarked earlier that allocators are like `operator new` in that they allocate raw memory, but their interface is different. This becomes apparent if you look at the declaration of the most common forms of `operator new` and `allocator<T>::allocate`:

```cpp
void* operator new(size_t bytes);

pointer allocator<T>::allocate(size_type numObjects);
                                // recall that "pointer" is a typedef
                                // that's virtually always T*
```

Both take a parameter specifying how much memory to allocate, but in the case of `operator new`, this parameter specifies a certain number of bytes, while in the case of `allocator<T>::allocate`, it specifies how many `T` objects are to fit in the memory. On a platform where `sizeof(int) == 4`, for example, you’d pass 4 to `operator new` if you wanted enough memory to hold an `int`, but you’d pass 1 to `allocator<int>::allocate`. (The type of this parameter is `size_t` in the case of `operator new`, while it’s `allocator<T>::size_type` in the case of `allocate`. In both cases, it’s an unsigned integral type, and typically `allocator<T>::size_type` is a typedef for `size_t`, anyway.) There’s nothing “wrong” about this discrepancy, but the inconsistent conventions between `operator new` and `allocator<T>::allocate` complicate the process of applying experience with custom versions of `operator new` to the development of custom allocators.

`operator new` and `allocator<T>::allocate` differ in return types, too. `operator new` returns a `void*`, which is the traditional C++ way of representing a pointer to uninitialized memory. `allocator<T>::allocate` returns a `T*` (via the `pointer` typedef), which is not only untraditional, it’s premeditated fraud. The pointer returned from `allocator<T>::allocate` doesn’t point to a `T` object, because no `T` has yet been constructed! Implicit in the STL is the expectation that `allocator<T>::allocate`’s caller will eventually construct one or more `T` objects in the memory it returns (possibly via `allocator<T>::construct`, via `uninitialized_fill`, or via some application of `raw_storage_iterator`s), though in the case of `vector::reserve` or `string::reserve`, that may never happen (see [Item 14](./item-14.md)). The difference in return type between `operator new` and `allocator<T>::allocate` indicates a change in the conceptual model for uninitialized memory, and it again makes it harder to apply knowledge about implementing `operator new` to the development of custom allocators.

That brings us to the final curiosity of STL allocators, that most of the standard containers never make a single call to the allocators with which they are instantiated. Here are two examples:

```cpp
list<int> L;                       // same as list<int, allocator<int> >;
                                   // allocator<int> is never asked to
                                   // allocate memory!

set<Widget, SAW> s;                // recall that SAW is a typedef for
                                   // SpecialAllocator<Widget>; no
                                   // SAW will ever allocate memory!
```

This oddity is true for `list` and all the standard associative containers (`set`, `multiset`, `map`, and `multimap`). That’s because these are <em>node-based</em> containers, i.e., containers based on data structures in which a new node is dynamically allocated each time a value is to be stored. In the case of `list`, the nodes are list nodes. In the case of the standard associative containers, the nodes are usually tree nodes, because the standard associative containers are typically implemented as balanced binary search trees.

Think for a moment about how a `list<T>` is likely to be implemented. The list itself will be made up of nodes, each of which holds a `T` object as well as pointers to the next and previous nodes in the list:

```cpp
template<typename T,                                // possible list
          typename Allocator = allocator<T> >       // implementation
class list {
private:

  Allocator alloc;                                  // allocator for objects of type T

  struct ListNode {                                 // nodes in the linked list
    T data;
    ListNode *prev;
    ListNode *next;
  };

  ...

};
```

When a new node is added to the list, we need to get memory for it from an allocator, but we don’t need memory for a `T`, we need memory for a `ListNode` that contains a `T`. That makes our `Allocator` object all but useless, because it doesn’t allocate memory for `ListNode`s, it allocates memory for `T`s. Now you understand why `list` never asks its `Allocator` to do any allocation: the allocator can’t provide what `list` needs.

What `list` needs is a way to get from the allocator type it has to the corresponding allocator for `ListNode`s. This would be tough were it not that, by convention, allocators provide a typedef that does the job. The typedef is called `other`, but it’s not quite that simple, because `other` is a typedef nested inside a struct called `rebind`, which itself is a template nested inside the allocator — which itself is a template!

Please don’t try to think about that last sentence. Instead, look at the code below, then proceed directly to the explanation that follows.

```cpp
template<typename T>                // the standard allocator is declared
class allocator {                   // like this, but this could be a user-
public:                             // written allocator template, too

  template<typename U>
  struct rebind {
    typedef allocator<U> other;
  };

  ...
};
```

In the code implementing `list<T>`, there is a need to determine the type of the allocator for `ListNode`s that corresponds to the allocator we have for `T`s. The type of the allocator we have for `T`s is the template parameter `Allocator`. That being the case, the type of the corresponding allocator for `ListNode`s is this:

```cpp
                   Allocator::rebind<ListNode>::other
```

Stay with me here. Every allocator template `A` (e.g., `std::allocator`, `SpecialAllocator`, etc.) is expected to have a nested struct template called `rebind`. `rebind` takes a single type parameter, `U`, and defines nothing but a typedef, `other`. `other` is simply a name for `A<U>`. As a result, `list<T>` can get from its allocator for `T` objects (called `Allocator`) to the corresponding allocator for `ListNode` objects by referring to `Allocator::rebind<ListNode>::other`.

Maybe this makes sense to you, maybe it doesn’t. (If you stare at it long enough, it will, but you may have to stare a while. I know I had to.) As a user of the STL who may want to write a custom allocator, you don’t really need to know how it works. What you do need to know is that if you choose to write allocators and use them with the standard containers, your allocators must provide the `rebind` template, because standard containers assume it will be there. (For debugging purposes, it’s also helpful to know why node-based containers of `T` objects never ask for memory from the allocators for `T` objects.)

Hallelujah! We are finally done examining the idiosyncrasies of allocators. Let us therefore summarize the things you need to remember if you ever want to write a custom allocator.

- Make your allocator a template, with the template parameter `T` representing the type of objects for which you are allocating memory.

- Provide the typedefs `pointer` and `reference`, but always have `pointer` be `T*` and `reference` be `T&`.

- Never give your allocators per-object state. In general, allocators should have no nonstatic data members.

- Remember that an allocator’s `allocate` member functions are passed the number of <em>objects</em> for which memory is required, not the number of bytes needed. Also remember that these functions return `T*` pointers (via the `pointer` typedef), even though no `T` objects have yet been constructed.

- Be sure to provide the nested `rebind` template on which standard containers depend.

Most of what you have to do to write your own allocator is reproduce a fair amount of boilerplate code, then tinker with a few member functions, notably `allocate` and `deallocate`. Rather than writing the boilerplate from scratch, I suggest you begin with the code at Josuttis’ sample allocator web page &#91;23&#93; or in Austern’s article, “What Are Allocators Good For?” &#91;24&#93;.

Once you’ve digested the information in this Item, you’ll know a lot about what allocators <em>cannot</em> do, but that’s probably not what you want to know. Instead, you’d probably like to know what allocators <em>can</em> do. That’s a rich topic in its own right, a topic I call “[Item 11](./item-11.md).”
