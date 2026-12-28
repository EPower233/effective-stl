# Item 18: Avoid using vector&lt;bool&gt;.

As an STL container, there are really only two things wrong with `vector<bool>`. First, it’s not an STL container. Second, it doesn’t hold `bool`s. Other than that, there’s not much to object to.

An object doesn’t become an STL container just because somebody says it’s one. An object becomes an STL container only if it fulfills all the container requirements laid down in section 23.1 of the Standard for C++. Among the requirements is that if `c` is a container of objects of type `T` and `c` supports `operator[]`, the following must compile:

```cpp
T *p = &c[0];                        // initialize a T* with the address
                                     // of whatever operator[] returns
```

In other words, if you use `operator[]` to get at one of the `T` objects in a `Container<T>`, you can get a pointer to that object by taking its address. (This assumes that `T` hasn’t perversely overloaded `operator&`.) If `vector<bool>` is to be a container, then, this code must compile:

```cpp
vector<bool> v;

bool *pb = &v[0];               // initialize a bool* with the address of
                                // what vector<bool>::operator[] returns
```

But it won’t compile. It won’t, because `vector<bool>` is a pseudo-container that contains not actual `bool`s, but a packed representation of `bool`s that is designed to save space. In a typical implementation, each “`bool`” stored in the “`vector`” occupies a single bit, and an eight-bit byte holds eight “`bool`s.” Internally, `vector<bool>` uses the moral equivalent of bitfields to represent the `bool`s it pretends to be holding.

Like `bool`s, bitfields represent only two possible values, but there is an important difference between true `bool`s and bitfields masquerading as `bool`s. You may create a pointer to a real `bool`, but pointers to individual bits are forbidden.

References to individual bits are forbidden, too, and this posed a problem for the design of `vector<bool>`’s interface, because the return type of `vector<T>::operator[]` is supposed to be `T&`. That wouldn’t be a problem if `vector<bool>` really held `bool`s, but because it doesn’t, `vector<bool>::operator[]` would need somehow to return a reference to a bit, and there’s no such thing.

To deal with this difficulty, `vector<bool>::operator[]` returns an object that <em>acts like</em> a reference to a bit, a so-called <em>proxy object</em>. (You don’t need to understand proxy objects to use the STL, but they’re a C++ technique worth knowing about. For information about them, consult [Item 30](./item-30.md) of <em>More Effective C++</em> as well as the “Proxy” chapter in Gamma <em>et al.</em>’s <em>Design Patterns</em> &#91;6&#93;.) Stripped down to the bare essentials, `vector<bool>` looks like this:

```cpp
template <typename Allocator>
vector<bool, Allocator> {
public:

  class reference { ... };               // class to generate proxies for
                                         // references to individual bits

  reference operator[](size_type n);     // operator[] returns a proxy

  ...

};
```

Now it’s clear why this code won’t compile:

```cpp
vector<bool> v;

bool *pb = &v[0];                  // error! the expression on the right is
                                   // of type vector<bool>::reference*,
                                   // not bool*
```

Because it won’t compile, `vector<bool>` fails to satisfy the requirements for STL containers. Yes, `vector<bool>` is in the Standard, and yes, it <em>almost</em> satisfies the requirements for STL containers, but almost just isn’t good enough. The more you write your own templates designed to work with the STL, the more you’ll appreciate that. The day will come, I assure you, when you’ll write a template that will work only if taking the address of a container element yields a pointer to the contained type, and when that day comes, you’ll suddenly understand the difference between being a container and <em>almost</em> being a container.

You may wonder why `vector<bool>` is in the Standard, given that it’s not a container and all. The answer has to do with a noble experiment that failed, but let me defer that discussion for a moment while I address a more pressing question. To wit, if `vector<bool>` should be avoided because it’s not a container, what should you use when you <em>need</em> a `vector<bool>`?

The standard library provides two alternatives that suffice almost all the time. The first is `deque<bool>`. A `deque` offers almost everything a `vector` does (the only notable omissions are `reserve` and `capacity`), and a `deque<bool>` is an STL container that really contains `bool`s. Of course, the underlying memory for a `deque` isn’t contiguous, so you can’t pass the data behind a `deque<bool>` to a C API† that expects an array of `bool` (see [Item 16](./item-16.md)), but you couldn’t do that with a `vector<bool>` anyway because there’s no portable way to get at the data for a `vector<bool>`. (The techniques that work for `vector`s in [Item 16](./item-16.md) fail to compile for `vector<bool>`, because they depend on being able to get a pointer to the type of element contained in the `vector`. Have I mentioned that a `vector<bool>` doesn’t contain `bool`s?)

The second alternative to `vector<bool>` is `bitset`. `bitset` isn’t an STL container, but it is part of the standard C++ library. Unlike STL containers, its size (number of elements) is fixed during compilation, so there is no support for inserting or erasing elements. Furthermore, because it’s not an STL container, it offers no support for iterators. Like `vector<bool>`, however, it uses a compact representation that devotes only a single bit to each value it contains. It offers `vector<bool>`’s special `flip` member function, as well as a number of other special member functions that make sense for collections of bits. If you can live without iterators and dynamic changes in size, you’ll probably find that a `bitset` will serve you well.

And now let me discuss the noble experiment that failed, the one that left behind as its residue the STL non-container `vector<bool>`. I mentioned earlier that proxy objects are often useful in C++ software development. The members of the C++ Standardization Committee were well aware of this, so they decided to develop `vector<bool>` as a demonstration of how the STL could support containers whose elements are accessed via proxies. With this example in the Standard, they reasoned, practitioners would have a ready reference for implementing their own proxy-based containers.

Alas, what they discovered was that it was <em>not</em> possible to create proxy-based containers that satisfy all the requirements of STL containers. For one reason or another, however, their failed attempt at developing one remained in the Standard. One can speculate on why `vector<bool>` was retained, but practically speaking, it doesn’t matter. What does matter is this: `vector<bool>` doesn’t satisfy the requirements of an STL container; you’re best off not using it; and `deque<bool>` and `bitset` are alternative data structures that will almost certainly satisfy your need for the capabilities promised by `vector<bool>`.

> † This would presumably be a C99 API, because `bool` was added to C only as of that version of the language.
