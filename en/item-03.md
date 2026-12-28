# Item 3: Make copying cheap and correct for objects in containers.

Containers hold objects, but not the ones you give them. Instead, when you add an object to a container (via, e.g., `insert` or `push_back`, etc.), what goes into the container is a <em>copy</em> of the object you specify.

Once an object is in a container, it’s not uncommon for it to be copied further. If you `insert` something into or `erase` something from a `vector`, `string`, or `deque`, existing container elements are typically moved (copied) around (see Items 5 and 14). If you use any of the sorting algorithms (see [Item 31](./item-31.md)); `next_permutation` or `previous_permutation`; `remove`, `unique`, or their ilk (see [Item 32](./item-32.md)); `rotate` or `reverse`, etc., objects will be moved (copied) around. Yes, copying objects is the STL way.

It may interest you to know how all this copying is accomplished. That’s easy. An object is copied by using its copying member functions, in particular, its <em>copy</em> constructor and its <em>copy</em> assignment operator. (Clever names, no?) For a user-defined class like `Widget`, these functions are traditionally declared like this:

```cpp
class Widget {
public:
  ...
  Widget(const Widget&);                 // copy constructor
  Widget& operator=(const Widget&);      // copy assignment operator
  ...
};
```

As always, if you don’t declare these functions yourself, your compilers will declare them for you. Also as always, the copying of built-in types (e.g., `int`s, pointers, etc.) is accomplished by simply copying the underlying bits. (For details on copy constructors and assignment operators, consult any introductory book on C++. In <em>Effective C++</em>, Items 11 and 27 focus on the behavior of these functions.)

With all this copying taking place, the motivation for this Item should now be clear. If you fill a container with objects where copying is expensive, the simple act of putting the objects into the container could prove to be a performance bottleneck. The more things get moved around in the container, the more memory and cycles you’ll blow on making copies. Furthermore, if you have objects where “copying” has an unconventional meaning, putting such objects into a container will invariably lead to grief. (For an example of the kind of grief it can lead to, see [Item 8](./item-08.md).)

In the presence of inheritance, of course, copying leads to slicing. That is, if you create a container of base class objects and you try to insert derived class objects into it, the derivedness of the objects will be removed as the objects are copied (via the base class copy constructor) into the container:

```cpp
vector<Widget> vw;

class SpecialWidget:                    // SpecialWidget inherits from
  public Widget { ... };                // Widget above

SpecialWidget sw;

vw.push_back(sw);                       // sw is copied as a base class
                                        // object into vw. Its specialness
                                        // is lost during the copying
```

The slicing problem suggests that inserting a derived class object into a container of base class objects is almost always an error. If you want the resulting object to <em>act</em> like a derived class object, e.g., invoke derived class virtual functions, etc., it <em>is</em> always an error. (For more background on the slicing problem, consult <em>Effective C++</em>, [Item 22](./item-22.md). For another example of where it arises in the STL, see [Item 38](./item-38.md).)

An easy way to make copying efficient, correct, and immune to the slicing problem is to create containers of <em>pointers</em> instead of containers of objects. That is, instead of creating a container of `Widget`, create a container of `Widget*`. Copying pointers is fast, it always does exactly what you expect (it copies the bits making up the pointer), and nothing gets sliced when a pointer is copied. Unfortunately, containers of pointers have their own STL-related headaches. You can read about them in Items 7 and 33. As you seek to avoid those headaches while still dodging efficiency, correctness, and slicing concerns, you’ll probably discover that containers of <em>smart pointers</em> are an attractive option. To learn more about this option, turn to [Item 7](./item-07.md).

If all this makes it sound like the STL is copy-crazy, think again. Yes, the STL makes lots of copies, but it’s generally designed to avoid copying objects <em>unnecessarily</em>. In fact, it’s generally designed to avoid <em>creating</em> objects unnecessarily. Contrast this with the behavior of C’s and C++’s only built-in container, the lowly array:

```cpp
Widget w[maxNumWidgets];  // create an array of maxNumWidgets
                          // Widgets, default-constructing each one
```

This constructs `maxNumWidgets Widget` objects, even if we normally expect to use only a few of them or we expect to immediately overwrite each default-constructed value with values we get from someplace else (e.g., a file). Using the STL instead of an array, we can use a `vector` that grows when it needs to:

```cpp
vector<Widget> vw;             // create a vector with zero Widget
                               // objects that will expand as needed
```

We can also create an empty vector that contains enough space for `maxNumWidgets Widget`s, but where zero `Widget`s have been constructed:

```cpp
vector<Widget> vw;

vw.reserve(maxNumWidgets);    // see Item 14 for details on reserve
```

Compared to arrays, STL containers are much more civilized. They create (by copying) only as many objects as you ask for, they do it only when you direct them to, and they use a default constructor only when you say they should. Yes, STL containers make copies, and yes, you need to understand that, but don’t lose sight of the fact that they’re still a big step up from arrays.
