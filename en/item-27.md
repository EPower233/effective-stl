# Item 27: Use distance and advance to convert a container’s const&#95;iterators to iterators.

[Item 26](./item-26.md) points out that some container member functions that take iterators as parameters insist on `iterator`<em>s</em>; `const_iterator`s won’t do. So what do you do if you have a `const_iterator` in hand and you want to, say, insert a new value into a container at the position indicated by the iterator? Somehow you’ve got to turn your `const_iterator` into an `iterator`, and you have to take an active role in doing it, because, as [Item 26](./item-26.md) explains, there is no implicit conversion from `const_iterator` to `iterator`.

I know what you’re thinking. You’re thinking, “When all else fails, get a bigger hammer.” In the world of C++, that can mean only one thing: casting. Shame on you for such thoughts. Where do you get these ideas?

Let us confront this cast obsession of yours head on. Look what happens when you try to cast a `const_iterator` to an `iterator`:

```cpp
typedef deque<int> IntDeque;                 // convenience typedefs
typedef IntDeque::iterator Iter;
typedef IntDeque::const_iterator ConstIter;

ConstIter ci;                                // ci is a const_iterator

...

Iter i(ci);                                  // error! no implicit conversion from
                                             // const_iterator to iterator

Iter i(const_cast<Iter>(ci));                // still an error! can't cast a
                                             // const_iterator to an iterator
```

This example happens to use `deque`, but the outcome would be the same for `list`, `set`, `multiset`, `map`, `multimap`, and the hashed containers described in [Item 25](./item-25.md). The line using the cast <em>might</em> compile in the case of `vector` or `string`, but those are special cases we’ll consider in a moment.

The reason the cast won’t compile is that for these container types, `iterator` and `const_iterator` are different classes, barely more closely related to one another than `string` and `complex<double>`. Trying to cast one type to the other is nonsensical, and that’s why the `const_cast` is rejected. `static_cast`, `reinterpret_cast`, and a C-style cast would lead to the same end.

Alas, the cast that won’t compile might compile if the iterators’ container were a `vector` or a `string`. That’s because it is common for implementations of these containers to use pointers as iterators. For such implementations, `vector<T>::iterator` is a typedef for `T*`, `vector<T>::const_iterator` is a typedef for `const T*`, `string::iterator` is a typedef for `char*`, and `string::const_iterator` is a typedef for `const char*`. With such implementations, the `const_cast` from a `const_iterator` to an `iterator` will compile and do the right thing, because the cast is converting a `const T*` into a `T*`. Even under such implementations, however, `reverse_iterator`s and `const_reverse_iterator`s are true classes, so you can’t `const_cast` a `const_reverse_iterator` to a `reverse_iterator`. Also, as [Item 50](./item-50.md) explains, even implementations where `vector` and `string` iterators are pointers might use that representation only when compiling in release mode. All these factors lead to the conclusion that casting `const` iterators to iterators is ill-advised even for `vector` and `string`, because its portability is doubtful.

If you have access to the container a `const_iterator` came from, there is a safe, portable way to get its corresponding `iterator`,† and it involves no circumvention of the type system. Here’s the essence of the solution, though it must be modified slightly before it will compile:

```cpp
typedef deque<int> IntDeque;               // as before
typedef IntDeque::iterator Iter;
typedef IntDeque::const_iterator ConstIter;

IntDeque d;

ConstIter ci;
...                                        // make ci point into d

Iter i(d.begin());                         // initialize i to d.begin()

advance(i, distance(i, ci));               // move i up to where ci is
                                           // (but see below for why this must
                                           // be tweaked before it will compile)
```

This approach is so simple and direct, it’s startling. To get an `iterator` pointing to the same container element as a `const_iterator`, create a new `iterator` at the beginning of the container, then move it forward until it’s as far from the beginning of the container as the `const_iterator` is! This task is facilitated by the function templates `advance` and `distance`, both of which are declared in `<iterator>`. `distance` reports how far apart two iterators into the same container are, and `advance` moves an iterator a specified distance. When `i` and `ci` point into the same container, the expression `advance(i, distance(i, ci))` makes `i` and `ci` point to the same place in the container.

Well, it would if it would compile, but it won’t. To see why, look at the declaration for `distance`:

```cpp
template <typename InputIterator>
typename iterator_traits<InputIterator>::difference_type
distance(InputIterator first, InputIterator last);
```

Don’t get hung up on the fact that the return type of the function is 56 characters long and mentions dependent types like `difference_type`. Instead, focus your attention on the uses of the type parameter `InputIterator`:

```cpp
template <typename InputIterator>
typename iterator_traits<InputIterator>::difference_type
distance(InputIterator first, InputIterator last);
```

When faced with a call to `distance,` your compilers must deduce the type represented by `InputIterator` by examining the arguments used in the call. Look again at the call to `distance` in the code I said wasn’t quite right:

```cpp
advance(i, distance(i, ci));              // move i up to where ci is
```

Two parameters are passed to `distance`, `i` and `ci`. `i` is of type `Iter`, which is a typedef for `deque<int>::iterator`. To compilers, that implies that `InputIterator` in the call to `distance` is `deque<int>::iterator`. `ci`, however, is of type `ConstIter`, which is a typedef for `deque<int>::const_iterator`. <em>That</em> implies that `InputIterator` is of type `deque<int>::const_iterator`. It’s not possible for `InputIterator` to be two different types at the same time, so the call to `distance` fails, typically yielding some long-winded error message that may or may not indicate that the compiler couldn’t figure out what type `InputIterator` is supposed to be.

To get the call to compile, you must eliminate the ambiguity. The easiest way to do that is to explicitly specify the type parameter to be used by `distance`, thus obviating the need for your compilers to figure it out for themselves:

```cpp
advance(i, distance<ConstIter>(i, ci));    // figure the distance between
                                           // i and ci (as const_iterators),
                                           // then move i that distance
```

We now know how to use `advance` and `distance` to get an `iterator` corresponding to a `const_iterator`, but we have so far sidestepped a question of considerable practical interest: How efficient is this technique? The answer is simple. It’s as efficient as the iterators allow it to be. For random access iterators (such as those sported by `vector`, `string`, and `deque`), it’s a constant-time operation. For bidirectional iterators (i.e., those for all other standard containers and for some implementations of the hashed containers (see [Item 25](./item-25.md))), it’s a linear-time operation.

Because it may take linear time to produce an `iterator` equivalent to a `const_iterator`, you may wish to rethink designs that require producing `iterator`s from `const_iterator`s. Such a consideration, in fact, helps motivate [Item 26](./item-26.md), which advises you to prefer `iterator`s over `const` and reverse iterators when dealing with containers.

> † I have since discovered that the approach described here may fail for `string` implementations that use reference counting. For details, consult jep’s 8/22/01 comment regarding page 121 of this book at `http://www.aristeia.com/BookErrata/estl1e-errata.html`.
