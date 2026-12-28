# Item 20: Specify comparison types for associative containers of pointers.

Suppose you have a `set` of `string*` pointers and you insert the names of some animals into the set:

```cpp
set<string*> ssp;                           // ssp = "set of string ptrs"

ssp.insert(new string("Anteater"));
ssp.insert(new string("Wombat"));
ssp.insert(new string("Lemur"));
ssp.insert(new string("Penguin"));
```

You then write the following code to print the contents of the set, expecting the strings to come out in alphabetical order. After all, `set`s keep their contents sorted.

```cpp
for (set<string*>::const_iterator i = ssp.begin();    // you expect to see
    i != ssp.end();                                   // this: "Anteater",
    ++i)                                              // "Lemur", "Penguin",
  cout << *i << endl;                                 // "Wombat"
```

The comment describes what you expect to see, but you don’t see that at all. Instead, you see four hexadecimal numbers. They are pointer values. Because the set holds pointers, `*i` isn’t a `string`, it’s a <em>pointer</em> to a `string`. Let this be a lesson that reminds you to adhere to the guidance of [Item 43](./item-43.md) and avoid writing your own loops. If you’d used a call to the `copy` algorithm instead,

```cpp
copy(ssp.begin(), ssp.end(),                       // copy the strings in
     ostream_iterator<string>(cout, "\n"));        // ssp to cout (but this
                                                   // won't compile)
```

you’d not only have typed fewer characters, you’d have found out about your error sooner, because this call to `copy` won’t compile. `ostream_iterator` insists on knowing the type of object being printed, so when you tell it it’s a `string` (by passing that as the template parameter), your compilers detect the mismatch between that and the type of objects stored in `ssp` (which is `string*`), and they refuse to compile the code. Score another one for type safety.

If you exasperatedly change the `*i` in your explicit loop to `**i`, you <em>might</em> get the output you want, but you probably won’t. Yes, the animal names will be printed, but the chances of their coming out in alphabetical order are only 1 in 24. `ssp` keeps its contents in sorted order, but it holds pointers, so it sorts by <em>pointer value</em>, not by string value. There are 24 possible permutations for four pointer values, so there are 24 possible orders for the pointers to be stored in. Hence the odds of 1 in 24 of your seeing the strings in alphabetical order.†

To surmount this problem, it helps to recall that

```cpp
set<string*> ssp;
```

is shorthand for this:

```cpp
set<string*, less<string*> > ssp;
```

Well, to be completely accurate, it’s shorthand for

```cpp
set<string*, less<string*>, allocator<string*> > ssp;
```

but allocators don’t concern us in this Item, so we’ll ignore them.

If you want the `string*` pointers to be stored in the set in an order determined by the string values, you can’t use the default comparison functor class `less<string*>`. You must instead write your own comparison functor class, one whose objects take `string*` pointers and order them by the values of the `string`s they point to. Like this:

```cpp
struct StringPtrLess:
  public binary_function<const string*,          // see Item 40 for the
                          const string*,         // reason for this base
                          bool> {                // class

  bool operator()(const string *ps1, const string *ps2) const
  {
    return *ps1 < *ps2;
  }

};
```

Then you can use `StringPtrLess` as `ssp`’s comparison type:

```cpp
typedef set<string*, StringPtrLess> StringPtrSet;

StringPtrSet ssp;                    // create a set of strings and order
                                     // them as defined by StringPtrLess

...                                  // insert the same four strings as
                                     // before
```

Now your loop will finally do what you want it to do (provided you’ve fixed the earlier problem whereby you used `*i` instead of `**i`):

```cpp
for (StringPtrSet::const_iterator i = ssp.begin();   // prints "Anteater",
    i != ssp.end();                                  // "Lemur",
    ++i)                                             // "Penguin",
  cout << **i << endl;                               // "Wombat"
```

If you want to use an algorithm instead, you could write a function that knows how to dereference `string*` pointers before printing them, then use that function in conjunction with `for_each`:

```cpp
void print(const string *ps)                       // print to cout the
{                                                  // object pointed to
  cout << *ps << endl;                             // by ps
}

for_each(ssp.begin(), ssp.end(), print);           // invoke print on each
                                                   // element in ssp
```

Or you could get fancy and write a generic dereferencing functor class, then use that with `transform` and an `ostream_iterator`:

```cpp
// when functors of this type are passed a T*, they return a const T&
struct Dereference {

  template <typename T>
  const T& operator()(const T *ptr) const
  {
    return *ptr;
  }

};

transform( ssp.begin(), ssp.end(),                // "transform" each
           ostream_iterator<string>(cout, "\n"),  // element in ssp by
           Dereference());                        // dereferencing it,
                                                  // writing the results
                                                  // to cout
```

Replacement of loops with algorithms, however, is not the point, at least not for this Item. (It <em>is</em> the point for [Item 43](./item-43.md).) The point is that anytime you create a standard associative container of pointers, you must bear in mind that the container will be sorted by the values of the pointers. Only rarely will this be what you want, so you’ll almost always want to create your own functor class to serve as a comparison type.

Notice that I wrote “comparison <em>type</em>.” You may wonder why you have to go to the trouble of creating a functor class instead of simply writing a comparison function for the set. For example, you might think to try this:

```cpp
bool stringPtrLess(const string* ps1,      // would-be comparison
                  const string* ps2)       // function for string*
{                                          // pointers to be sorted by
  return *ps1 < *ps2;                      // string value
}

set<string*, stringPtrLess> ssp;           // attempt to use stringPtrLess
                                           // as ssp's comparison function;
                                           // this won't compile
```

The problem here is that each of the `set` template’s three parameters is a <em>type</em>. Unfortunately, `stringPtrLess` isn’t a type, it’s a function. That’s why the attempt to use `stringPtrLess` as `set`’s comparison function won’t compile. `set` doesn’t want a function, it wants a type that it can internally instantiate to <em>create</em> a function.

Anytime you create associative containers of pointers, figure you’re probably going to have to specify the container’s comparison type, too. Most of the time, your comparison type will just dereference the pointers and compare the pointed-to objects (as is done in `StringPtrLess` above). That being the case, you might as well keep a template for such comparison functors close at hand. Like this:

```cpp
struct DereferenceLess {              // see Item 7 for why we're using
                                      // a class containing a templatized
                                      // operator()
  template <typename PtrType>
  bool operator()(PtrType pT1,        // parameters are passed by
                  PtrType pT2) const  // value, because we expect them
  {                                   // to be (or to act like) pointers
    return *pT1 < *pT2;
  }

};
```

Such a template eliminates the need to write classes like `StringPtrLess`, because we can use `DereferenceLess` instead:

```cpp
set<string*, DereferenceLess> ssp;           // behaves the same as
                                             // set<string*, StringPtrLess>
```

Oh, one more thing. This Item is about associative containers of pointers, but it applies equally well to containers of objects that <em>act</em> like pointers, e.g., smart pointers and iterators. If you have an associative container of smart pointers or of iterators, plan on specifying the comparison type for it, too. Fortunately, the solution for pointers tends to work for pointeresque objects, too. Just as `DereferenceLess` is likely to be suitable as the comparison type for an associative container of `T*`, it’s likely to work as the comparison type for containers of iterators and smart pointers to `T` objects, too.

> † Practically speaking, the 24 permutations are not equally likely, so the “1 in 24” statement is a bit misleading. Still, there <em>are</em> 24 different orders, and you <em>could</em> get any one of them.
