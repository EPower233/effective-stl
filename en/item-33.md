# Item 33: Be wary of remove-like algorithms on containers of pointers.

So you conjure up a bunch of dynamically allocated `Widget`s, each of which may be certified, and you store the resulting pointers in a vector:

```cpp
class Widget {
public:
  ...
  bool isCertified() const;            // whether the Widget is certified
  ...
};

vector<Widget*> v;                     // create a vector and fill it with
...                                    // pointers to dynamically
v.push_back(new Widget);               // allocated Widgets
...
```

After working with `v` for a while, you decide to get rid of the uncertified Widgets, because you don’t need them any longer. Bearing in mind [Item 43](./item-43.md)’s admonition to prefer algorithm calls to explicit loops and having read [Item 32](./item-32.md)’s discourse on the relationship between `remove` and `erase`, your thoughts naturally turn to the `erase-remove` idiom, though in this case it’s `remove_if` you employ:

```cpp
v.erase(remove_if(v.begin(), v.end(),                    // erase ptrs to
                  not1(mem_fun(&Widget::isCertified))),  // uncertified
        v.end());                                        // Widgets; see
                                                         // Item 41 for
                                                         // info on
                                                         // mem_fun
```

Suddenly you begin to worry about the call to `erase`, because you dimly recall [Item 7](./item-07.md)’s discussion of how destroying a pointer in a container fails to delete what the pointer points to. This is a legitimate worry, but in this case, it comes too late. By the time `erase` is called, there’s an excellent chance you have already leaked resources. Worry about `erase`, yes, but first, worry about `remove_if`.

Let’s assume that prior to the `remove_if` call, `v` looks like this, where I’ve indicated the uncertified Widgets.

<div id="fig-en-item-33-p818-1" class="book-figure">

![Widget A · Widget D · Widget E · Widget B · Widget C · uncertified · v.begin() · v.end()](/figures/effective-stl/en/p818-1.svg)

</div>

After the call to `remove_if`, `v` will typically look like this (including the iterator returned from `remove_if`):

<div id="fig-en-item-33-p818-2" class="book-figure">

![v.begin() · v.end() · Widget A · Widget D · Widget E · Widget B · Widget C · remove_if · ’s · return value](/figures/effective-stl/en/p818-2.svg)

</div>

If this transformation makes no sense, kindly turn to [Item 32](./item-32.md), because it explains exactly what happens when `remove` — or, in this case, `remove_if` — is called.

The reason for the resource leak should now be apparent. The “removed” pointers to Widgets B and C have been overwritten by later “unremoved” pointers in the vector. Nothing points to the two uncertified Widgets, they can never be deleted, and their memory and other resources are leaked.

Once both `remove_if` and `erase` have returned, the situations looks as follows:

<div id="fig-en-item-33-p819-1" class="book-figure">

![Widget A · Widget D · Widget B · Widget C · Widget E · v.begin() · v.end()](/figures/effective-stl/en/p819-1.svg)

</div>

This makes the resource leak especially obvious, and it should now be clear why you should try to avoid using `remove` and similar algorithms (i.e., `remove_if` and `unique`) on containers of dynamically allocated pointers. In many cases, you’ll find that the `partition` algorithm (see [Item 31](./item-31.md)) is a reasonable alternative.

If you can’t avoid using `remove` on such containers, one way to eliminate this problem is to delete the pointers and set them to null prior to applying the `erase-remove` idiom, then eliminate all the null pointers in the container:

```cpp
void delAndNullifyUncertified(Widget*& pWidget)      // if *pWidget is an
{                                                    // uncertified Widget,
  if (!pWidget->isCertified()) {                     // delete the pointer
    delete pWidget;                                  // and set it to null
    pWidget = 0;
  }

}

for_each(v.begin(), v.end(),                         // delete and set to
         delAndNullifyUncertified);                  // null all ptrs to
                                                     // uncertified widgets

v.erase(remove(v.begin(), v.end(),                   // eliminate null ptrs
                static_cast<Widget*>(0)),            // from v; 0 must be
        v.end());                                    // cast to a ptr so C++
                                                     // correctly deduces
                                                     // the type of
                                                     // remove's 3rd param
```

Of course, this assumes that the vector doesn’t hold any null pointers you’d like to retain. If it does, you’ll probably have to write your own loop that erases pointers as you go. Erasing elements from a container as you traverse that container has some subtle aspects to it, so be sure to read [Item 9](./item-09.md) before considering that approach.

If you’re willing to replace the container of pointers with a container of <em>smart</em> pointers that perform reference counting, the `remove`-related difficulties wash away, and you can use the `erase-remove` idiom directly:

```cpp
template<typename T>                                     // RCSP = "Reference Counting
class RCSP { ... };                                      // Smart Pointer"

typedef RCSP<Widget> RCSPW;                              // RCSPW = "RCSP to Widget"

vector<RCSPW> v;                                         // create a vector and fill it with
...                                                      // smart pointers to dynamically
v.push_back(RCSPW(new Widget));                          // allocated Widgets
...

v.erase(remove_if(v.begin(), v.end(),                    // erase the ptrs
                  not1(mem_fun(&Widget::isCertified))),  // to uncertified
        v.end());                                        // Widgets; no
                                                         // resources are
                                                         // leaked
```

For this to work, it must be possible to implicitly convert your smart pointer type (e.g., `RCSP<Widget>`) to the corresponding built-in pointer type (e.g., `Widget*`). That’s because the container holds smart pointers, but the member function being called (e.g., `Widget::isCertified`) insists on built-in pointers. If no implicit conversion exists, your compilers will squawk.

If you don’t happen to have a reference counting smart pointer template in your programming toolbox, you owe it to yourself to check out the `shared_ptr` template in the Boost library. For an introduction to Boost, take a look at [Item 50](./item-50.md).

Regardless of how you choose to deal with containers of dynamically allocated pointers, be it by reference counting smart pointers, manual deletion and nullification of pointers prior to invoking a `remove`-like algorithm, or some technique of your own invention, the guidance of this Item remains the same: Be wary of `remove`-like algorithms on containers of pointers. Failure to heed this advice is just <em>asking</em> for resource leaks.
