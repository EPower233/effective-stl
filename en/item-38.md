# Item 38: Design functor classes for pass-by-value.

Neither C nor C++ allows you to truly pass functions as parameters to other functions. Instead, you must pass <em>pointers</em> to functions. For example, here’s a declaration for the standard library function `qsort`:

```cpp
void qsort( void *base, size_t nmemb, size_t size,
           int (*cmpfcn)(const void*, const void*));
```

[Item 46](./item-46.md) explains why the `sort` algorithm is typically a better choice than the `qsort` function, but that’s not at issue here. What is at issue is the declaration for `qsort`’s parameter `cmpfcn`. Once you’ve squinted past all the asterisks, it becomes clear that the argument passed as `cmpfcn`, which is a pointer to a function, is copied (i.e., passed by value) from the call site to `qsort`. This is representative of the rule followed by the standard libraries for both C and C++, namely, that function pointers are passed by value.

STL function objects are modeled after function pointers, so the convention in the STL is that function objects, too, are passed by value (i.e., copied) when passed to and from functions. This is perhaps best demonstrated by the Standard’s declaration of `for_each`, an algorithm which both takes and returns a function object by value:

```cpp
template<class InputIterator,
          class Function>
Function                              // note return-by-value
for_each( InputIterator first,
          InputIterator last,
          Function f);                // note pass-by-value
```

In truth, the pass-by-value case is not quite this iron-clad, because `for_each`’s caller could explicitly specify the parameter types at the point of the call. For example, the following would cause `for_each` to pass and return its functor by reference:

```cpp
class DoSomething:
  public unary_function<int, void> {        // Item 40 explains base class
public:
  void operator()(int x) { ... }

  ...

};

typedef deque<int>::iterator DequeIntIter;  // convenience typedef

deque<int> di;
...

DoSomething d;                              // create a function object
...

for_each<DequeIntIter,                      // call for_each with type
          DoSomething&>(di.begin(),         // parameters of DequeIntIter
                           di.end(),        // and DoSomething&;
                           d);              // this forces d to be
                                            // passed and returned
                                            // by reference
```

Users of the STL almost never do this kind of thing, however, and some implementations of some STL algorithms won’t even compile if function objects are passed by reference. For the remainder of this Item, I’m going to pretend that function objects are always passed by value. In practice, that’s virtually always true.

Because function objects are passed and returned by value, the onus is on you to make sure that your function objects behave well when passed that way (i.e., copied). This implies two things. First, your function objects need to be small. Otherwise they will be too expensive to copy. Second, your function objects must be <em>monomorphic</em> (i.e., not polymorphic) — they must not use virtual functions. That’s because derived class objects passed by value into parameters of base class type suffer from the slicing problem: during the copy, their derived parts are removed. (For another example of how the slicing problem affects your use of the STL, see [Item 3](./item-03.md).)

Efficiency is important, of course, and so is avoiding the slicing problem, but not all functors are small, and not all are monomorphic, either. One of the advantages of function objects over real functions is that functors can contain as much state as you need. Some function objects are naturally hefty, and it’s important to be able to pass such functors to STL algorithms with the same ease as we pass their anorexic counterparts.

The prohibition on polymorphic functors is equally unrealistic. C++ supports inheritance hierarchies and dynamic binding, and these features are as useful when designing functor classes as anyplace else. Functor classes without inheritance would be like, well, like C++ without the “++”. Surely there’s a way to let function objects be big and/or polymorphic, yet still allow them to mesh with the pass-functors-by-value convention that pervades the STL.

There is. Take the data and/or the polymorphism you’d like to put in your functor class, and move it into a different class. Then give your functor class a pointer to this new class. For example, if you’d like to create a polymorphic functor class containing lots of data,

```cpp
template<typename T>
class BPFC:                                      // BPFC = " Big Polymorphic
  public                                         // Functor Class"
    unary_function<T, void> {                    // Item 40 explains this
                                                 // base class

private:
  Widget w;                                      // this class has lots of data,
  int x;                                         // so it would be inefficient
  ...                                            // to pass it by value

public:
   virtual void operator()(const T& val) const;  // this is a virtual function,
  ...                                            // so slicing would be bad
};
```

create a small, monomorphic class that contains a pointer to an implementation class, and put all the data and virtual functions in the implementation class:

```cpp
template<typename T>                          // new implementation class
class BPFCImpl:                               // for modified BPFC
  public unary_function<T, void> {
private:
  Widget w;                                   // all the data that used to
  int x;                                      // be in BPFC are now here
  ...

  virtual ~BPFCImpl();                        // polymorphic classes need
                                              // virtual destructors

  virtual void operator()(const T& val) const;

friend class BPFC<T>;                         // let BPFC access the data
};

template<typename T>
class BPFC:                                   // small, monomorphic
  public unary_function<T, void> {            // version of BPFC
private:
  BPFCImpl<T> *pImpl;                         // this is BPFC's only data

public:
  void operator()(const T& val) const         // this is now nonvirtual;
  {                                           // it forwards to BPFCImpl
    pImpl->operator()(val);
  }
  ...
};
```

The implementation of `BPFC::operator()` exemplifies how all `BPFC` would-be virtual functions are implemented: they call their truly virtual counterparts in `BPFCImpl`. The result is a functor class (`BPFC`) that’s small and monomorphic, yet has access to a large amount of state and acts polymorphically.

I’m glossing over a fair number of details here, because the basic technique I’ve sketched is well known in C++ circles. <em>Effective C++</em> treats it in [Item 34](./item-34.md). In <em>Design Patterns</em> by Gamma <em>et al</em>. &#91;6&#93;, this is called the “Bridge Pattern.” Sutter calls this the “Pimpl Idiom” in his <em>Exceptional C++</em> &#91;8&#93;.

From an STL point of view, the primary thing to keep in mind is that functor classes using this technique must support copying in a reasonable fashion. If you were the author of `BPFC` above, you’d have to make sure that its copy constructor did something reasonable about the `BPFCImpl` object it points to. Perhaps the simplest reasonable thing would be to reference count it, using something like Boost’s `shared_ptr`, which you can read about in [Item 50](./item-50.md).

In fact, for purposes of this Item, the <em>only</em> thing you’d have to worry about would be the behavior of `BPFC`’s copy constructor, because function objects are always copied — passed by value, remember? — when passed to or returned from functions in the STL. That means two things. Make them small, and make them monomorphic.
