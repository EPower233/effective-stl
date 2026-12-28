# Item 7: When using containers of newed pointers, remember to delete the pointers before the container is destroyed.

Containers in the STL are remarkably smart. They serve up iterators for both forward and reverse traversals (via `begin`, `end`, `rbegin`, etc.); they tell you what type of objects they contain (via their `value_type` typedef); during insertions and erasures, they take care of any necessary memory management; they report both how many objects they hold and the most they may contain (via `size` and `max_size`, respectively); and of course they automatically destroy each object they hold when they (the containers) are themselves destroyed.

Given such brainy containers, many programmers stop worrying about cleaning up after themselves. Heck, they figure, their containers will do the worrying for them. In many cases, they’re right, but when the containers hold <em>pointers</em> to objects allocated with `new`, they’re not right enough. Sure, a container of pointers will destroy each element it contains when it (the container) is destroyed, but the “destructor” for a pointer is a no-op! It certainly doesn’t call `delete`.

As a result, the following code leads straight to a resource leak:

```cpp
void doSomething()
{
  vector<Widget*> vwp;

  for (int i = 0; i < SOME_MAGIC_NUMBER; ++i)
    vwp.push_back(new Widget);

  ...                               // use vwp

}                                   // Widgets are leaked here!
```

Each of `vwp`’s elements is destroyed when `vwp` goes out of scope, but that doesn’t change the fact that `delete` was never used for the objects conjured up with `new`. Such deletion is your responsibility, not that of your vector. This is a feature. Only you know whether the pointers <em>should</em> be deleted.

Usually, you want them to be. When that’s the case, making it happen seems easy enough:

```cpp
void doSomething()
{
  vector<Widget*> vwp;

  ...                               // as before
  for( vector<Widget*>::iterator i = vwp.begin();
      i != vwp.end();
      ++i)
    delete *i;
}
```

This works, but only if you’re not terribly picky about what you mean by “works”. One problem is that the new `for` loop does pretty much what `for_each` does, but it’s not as clear as using `for_each` (see [Item 43](./item-43.md)). Another is that the code isn’t exception safe. If an exception is thrown between the time `vwp` is filled with pointers and the time you get around to `delete`ing them, you’ve leaked resources again. Fortunately, both problems can be overcome.

To turn your `for_each`-like loop into an actual use of `for_each`, you need to turn `delete` into a function object. That’s child’s play, assuming you have a child who likes to play with the STL:

```cpp
template<typename T>
struct DeleteObject:                            // Item 40 describes why
  public unary_function<const T*, void> {       // this inheritance is here

  void operator()(const T* ptr) const
  {
    delete ptr;
  }

};
```

Now you can do this:

```cpp
void doSomething()
{
  ...                                     // as before

  for_each(vwp.begin(), vwp.end(), DeleteObject<Widget>());
}
```

Unfortunately, this makes you specify the type of objects that `DeleteObject` will be deleting (in this case, `Widget`). That’s annoying. `vwp` is a `vector<Widget*>`, so <em>of course</em> `DeleteObject` will be deleting `Widget*` pointers! Duh! This kind of redundancy is more than just annoying, because it can lead to bugs that are difficult to track down. Suppose, for example, somebody ill-advisedly decides to inherit from `string`:

```cpp
class SpecialString: public string { ... };
```

This is risky from the get-go, because `string`, like all the standard STL containers, lacks a virtual destructor, and publicly inheriting from classes without virtual destructors is a major C++ no-no. (For details, consult any good book on C++. In <em>Effective C++</em>, the place to look is [Item 14](./item-14.md).) Still, some people do this kind of thing, so let’s consider how the following code would behave:

```cpp
void doSomething()
{
  deque<SpecialString*> dssp;

  ...

  for_each( dssp.begin(), dssp.end(),     // undefined behavior! Deletion
            DeleteObject<string>());      // of a derived object via a base
}                                         // class pointer where there is
                                          // no virtual destructor
```

Note how `dssp` is declared to hold `SpecialString*` pointers, but the author of the `for_each` loop has told `DeleteObject` that it will be deleting `string*` pointers. It’s easy to understand how such an error could arise. `SpecialString` undoubtedly acts a lot like a `string`, so one can forgive its clients if they occasionally forget that they are using `SpecialString`s instead of `string`s.

We can eliminate the error (as well as reduce the number of keystrokes required of `DeleteObject`’s clients) by having compilers deduce the type of pointer being passed to `DeleteObject::operator()`. All we need to do is move the templatization from `DeleteObject` to its `operator()`:

```cpp
struct DeleteObject {                     // templatization and base
                                          // class removed here

  template<typename T>                    // templatization added here
  void operator()(const T* ptr) const
  {
    delete ptr;
  }

};
```

Compilers know the type of pointer being passed to `DeleteObject::operator()`, so we have them automatically instantiate an `operator()` taking that type of pointer. The downside to this type deduction is that we give up the ability to make `DeleteObject` adaptable (see [Item 40](./item-40.md)). Considering how `DeleteObject` is designed to be used, it’s difficult to imagine how that could be a problem.

With this new version of `DeleteObject`, the code for `SpecialString` clients looks like this:

```cpp
void doSomething()
{
  deque<SpecialString*> dssp;

  ...
  for_each( dssp.begin(), dssp.end(),
            DeleteObject());               // ah! well-defined behavior!
}
```

Straightforward and type-safe, just the way we like it.

But still not exception-safe. If an exception is thrown after the `SpecialString`s are `new`ed but before invocation of the call to `for_each`, it’s Leakapalooza. That problem can be addressed in a variety of ways, but the simplest is probably to replace the container of pointers with a container of <em>smart pointers</em>, typically reference-counted pointers. (If you’re unfamiliar with the notion of smart pointers, you should be able to find a description in any intermediate or advanced C++ book. In <em>More Effective C++</em>, the material is in [Item 28](./item-28.md).)

The STL itself contains no reference-counting smart pointer, and writing a good one — one that works correctly all the time — is tricky enough that you don’t want to do it unless you have to. I published the code for a reference-counting smart pointer in <em>More Effective C++</em> in 1996, and despite basing it on established smart pointer implementations and submitting it to extensive pre-publication reviewing by experienced developers, a small parade of valid bug reports has trickled in for years. The number of subtle ways in which reference-counting smart pointers can fail is remarkable. (For details, consult the <em>More Effective C++</em> errata list &#91;28&#93;.)

Fortunately, there’s rarely a need to write your own, because proven implementations are not difficult to find. One such smart pointer is `shared_ptr` in the Boost library (see [Item 50](./item-50.md)). With Boost’s `shared_ptr`, this Item’s original example can be rewritten as follows:

```cpp
void doSomething()
{

  typedef boost::shared_ptr<Widget> SPW;     // SPW = "shared_ptr
                                             // to Widget"
  vector<SPW> vwp;

  for (int i = 0; i < SOME_MAGIC_NUMBER; ++i)
    vwp.push_back(SPW(new Widget));          // create an SPW from a
                                             // Widget*, then do a
                                             // push_back on it

  ...                                        // use vwp

}                                            // no Widgets are leaked here, not
                                             // even if an exception is thrown
                                             // in the code above
```

One thing you must <em>never</em> be fooled into thinking is that you can arrange for pointers to be deleted automatically by creating containers of `auto_ptr`s. That’s a horrible thought, one so perilous, I’ve devoted [Item 8](./item-08.md) to why you should avoid it.

All you really need to remember is that STL containers are smart, but they’re not smart enough to know whether to delete the pointers they contain. To avoid resource leaks when you have containers of pointers that should be deleted, you must either replace the pointers with smart reference-counting pointer objects (such as Boost’s `shared_ptr`) or you must manually delete each pointer in the container before the container is destroyed.

Finally, it may have crossed your mind that if a struct like `DeleteObject` can make it easier to avoid resource leaks for containers holding pointers to objects, it should be possible to create a similar `DeleteArray` struct to make it easier to avoid resource leaks for containers holding pointers to arrays. Certainly it is <em>possible</em>, but whether it is advisable is a different matter. [Item 13](./item-13.md) explains why dynamically allocated arrays are almost always inferior to `vector` and `string` objects, so before you sit down to write `DeleteArray`, please review [Item 13](./item-13.md) first. With luck, you’ll decide that `DeleteArray` is a struct whose time will never come.
