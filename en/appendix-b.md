# Appendix B: Remarks on Microsoft’s STL Platforms

In the opening pages of this book, I introduced the term <em>STL platform</em> to refer to the combination of a particular compiler and a particular implementation of the Standard Template Library. If you are using version 6 or earlier of a Microsoft Visual C++ compiler (i.e., a compiler that ships with version 6 or earlier of Microsoft’s Visual Studio), the distinction between a compiler and a library is particularly important, because the compiler is sometimes more capable than the accompanying STL implementation suggests. In this appendix, I describe an important shortcoming of older Microsoft STL platforms and I offer workarounds that can significantly improve your STL experience.

The information that follows is for developers using Microsoft Visual C++ (MSVC) versions 4–6. If you’re using Visual C++ .NET, your STL platform doesn’t have the problems described below, and you may ignore this appendix.

## Member Function Templates in the STL

Suppose you have two `vector`s of `Widget`s and you’d like to copy the `Widget`s in one `vector` to the end of `another`. That’s easy. Just use `vector`’s range `insert` function (see [Item 5](./item-05.md)):

```cpp
vector<Widget> vw1, vw2;

...

vw1.insert(vw1.end(), vw2.begin(), vw2.end());   // append to vw1 a copy
                                                 // of the Widgets in vw2
```

If you have a `vector` and a `deque`, you do the same thing:

```cpp
vector<Widget> vw;
deque<Widget> dw;

...

vw.insert(vw.end(), dw.begin(), dw.end());       // append to vw a copy
                                                 // of the Widgets in dw
```

In fact, you can do this no matter what the type of the container holding the objects to be copied. Even custom containers work:

```cpp
vector<Widget> vw;
...

list<Widget> lw;
...

vw.insert(vw.begin(), lw.begin(), lw.end());       // prepend to vw a copy
                                                   // of the Widgets in lw

set<Widget> sw;
...

vw.insert(vw.begin(), sw.begin(), sw.end());       // prepend to vw a copy
                                                   // of the Widgets in sw

template<typename T,                               // template for a custom
          typename Allocator = allocator<T> >      // STL-compatible
class SpecialContainer { ... };                    // container

SpecialContainer<Widget> scw;
...

vw.insert(vw.end(), scw.begin(), scw.end());       // append to vw a copy
                                                   // of the Widgets in scw
```

This flexibility is possible because `vector`’s range `insert` function isn’t a function at all. Rather, it’s a <em>member function template</em> that can be instantiated with <em>any iterator type</em> to generate a specific range `insert` function. For `vector`, the Standard declares the `insert` template like this:

```cpp
template <class T, class Allocator = allocator<T> >
class vector {
public:

  ...

  template <class InputIterator>
  void insert(iterator position, InputIterator first, InputIterator last);

  ...

};
```

Each standard container is required to offer this templatized range `insert`. Similar member function templates are required for the containers’ range constructors and for the range form of `assign` (both of which are discussed in [Item 5](./item-05.md)).

## MSVC Versions 4–6

Unfortunately, the STL implementation that ships with MSVC versions 4–6 declares no member function templates. This library was originally developed for MSVC version 4, and that compiler, like most compilers of its day, lacked member function template capabilities. Between MSVC4 and MSVC6, the compiler added support for these templates, but, due to legal proceedings that affected Microsoft without directly involving them, the library remained essentially frozen.

Because the STL implementation shipping with MSVC4–6 was designed for a compiler lacking member function templates, the library’s authors approximated the functionality of such templates by replacing each template with a specific function, one that accepted only iterators from the same container type. For `insert`, for example, the member function template was replaced with this:

```cpp
void insert( iterator position,                     // "iterator" is the
           iterator first, iterator last);          // container's iterator type
```

This restricted form of range member functions makes it possible to perform a range `insert` from a `vector<Widget>` to a `vector<Widget>` or from a `list<int>` to a `list<int>`, but not from a `vector<Widget>` to a `list<Widget>` or from a `set<int>` to a `deque<int>`. It’s not even possible to do a range `insert` (or `assign` or construction) from a `vector<long>` to a `vector<int>`, because `vector<long>::iterator` is not the same type as a `vector<int>::iterator`. As a result, the following perfectly valid code fails to compile using MSVC4–6:

```cpp
istream_iterator<Widget> begin(cin), end;       // create begin and end
                                                // iterators for reading
                                                // Widgets from cin
                                                // (see Item 6)

vector<Widget> vw(begin, end);                  // read cin's Widgets into vw
                                                // (again, see Item 6); won't
                                                // compile with MSVC4–6

list<Widget> lw;
...
lw.assign(vw.rbegin(), vw.rend());              // assign vw's contents to lw
                                                // (in reverse order); won't
                                                // compile with MSVC4–6
SpecialContainer<Widget> scw;
...
scw.insert(scw.end(), lw.begin(), lw.end());    // insert at the end of scw a
                                                // copy of the Widgets in lw;
                                                // won't compile with
MSVC4–6
```

So what do you do if you must use MSVC4–6? That depends on the MSVC version you are using and whether you are forced to use the STL implementation that comes with the compiler.

## A Workaround for MSVC4–5

Look again at the valid code examples that fail to compile with the STL that accompanies MSVC4–6:

```cpp
vector<Widget> vw(begin, end);                  // rejected by the MSVC4-6
                                                // STL implementation

list<Widget> lw;
...
lw.assign(vw.rbegin(), vw.rend());              //also rejected

SpecialContainer<Widget> scw;
...
scw.insert(scw.end(), lw.begin(), lw.end());    // ditto
```

These calls look rather different, but they all fail for the same reason: missing member function templates in the STL implementation. There’s a single cure for all of them: use `copy` and an insert iterator (see [Item 30](./item-30.md)) instead. Here, for example, are the workarounds for the examples above:

```cpp
istream_iterator<Widget> begin(cin), end;

vector<Widget> vw;                                // default-construct vw;
copy(begin, end, back_inserter(vw));              // then copy the
                                                  // Widgets in cin into it

list<Widget> lw;
...
lw.clear();                                       // eliminate lw's old
copy(vw.rbegin(), vw.rend(), back_inserter(lw));  // Widgets; copy over
                                                  // vw's Widgets (in
                                                  // reverse order)

SpecialContainer<Widget> scw;
...
copy(lw.begin(), lw.end(),                        // copy lw's Widgets to
      inserter(scw, scw.end()));                  // the end of scw
```

I encourage you to use these `copy`-based workarounds with the library that ships with MSVC4–5, but beware! Don’t fall into the trap of becoming so comfortable with the workarounds, you forget that they are <em>workarounds</em>. As [Item 5](./item-05.md) explains, using the `copy` algorithm is almost always inferior to using a range member function, so as soon as you have a chance to upgrade your STL platform to one that supports member function templates, stop using `copy` in places where range member functions are the proper approach.

## An Additional Workaround for MSVC6

You can use the MSVC4–5 workaround with MSVC6, too, but for MSVC6 there is another option. The compilers that are part of MSVC4–5 offer no meaningful support for member function templates, so the fact that the STL implementation lacks them is immaterial. The situation is different with MSVC6, because MSVC6’s compiler does support member function templates. It thus becomes reasonable to consider replacing the STL that ships with MSVC6 with an implementation that provides the member function templates the Standard prescribes.

[Item 50](./item-50.md) explains that both SGI and STLport offer freely downloadable STL implementations, and both of those implementations count the MSVC6 compiler as one with which they’ll work. You can also purchase the latest MSVC-compatible STL implementation from Dinkumware. Each option has advantages and disadvantages.

SGI’s and STLport’s implementations are free, and I suspect you know what that means as regards official support for the software: there isn’t any. Furthermore, because SGI and STLport design their libraries to work with a variety of compilers, you will probably have to manually configure their implementations to get the most out of MSVC6. In particular, you may have to explicitly enable support for member function templates, because, working with many compilers as they do, SGI and/or STLport may not enable that by default. You may also have to worry about linking with other MSVC6 libraries (especially `DLL`s), including things like making sure you use the appropriate builds for threading and debugging, etc.

If that kind of thing scares you, or if you’ve been known to grumble that you can’t afford free software, you may want to look into Dinkumware’s replacement library for MSVC6. It’s designed to be drop-in compatible with the native MSVC6 STL and to maximize MSVC6’s adherence to the Standard as an STL platform. Since Dinkumware authored the STL that ships with MSVC6, there’s a decent chance their latest STL implementation really <em>is</em> a drop-in replacement. To learn more about Dinkumware STL implementations, visit the company’s web site: `http://www.dinkumware.com/`.

Regardless of whether you choose SGI’s, STLport’s, or Dinkumware’s implementation as an STL replacement, you’ll do more than gain an STL with member function templates. You’ll also bypass conformance problems in other areas of the library, such as `string` failing to declare `push_back`. Furthermore, you’ll gain access to useful STL extensions, including hashed containers (see [Item 25](./item-25.md)) and singly linked lists (`slist`s).

SGI’s and STLport’s implementations also offer a variety of nonstandard functor classes, such as `select1st` and `select2nd` (see [Item 50](./item-50.md)).

Even if you’re trapped with the STL implementation that ships with MSVC6, it’s probably worth your while to visit the Dinkumware web site. That site lists known bugs in the MSVC6 library implementation and explains how to modify your copy of the library to reduce its shortcomings. Needless to say, editing your library headers is something you do at your own risk. If you run into trouble, don’t blame me.
