# Item 39: Make predicates pure functions.

I hate to do this to you, but we have to start with a short vocabulary lesson.

- A <em>predicate</em> is a function that returns `bool` (or something that can be implicitly converted to `bool`). Predicates are widely used in the STL. The comparison functions for the standard associative containers are predicates, and predicate functions are commonly passed as parameters to algorithms like `find_if` and the various sorting algorithms. (For an overview of the sorting algorithms, turn to [Item 31](./item-31.md).)

- A <em>pure function</em> is a function whose return value depends only on its parameters. If `f` is a pure function and `x` and `y` are objects, the return value of `f(x, y)` can change only if the value of `x` or `y` changes.

In C++, all data consulted by pure functions are either passed in as parameters or are constant for the life of the function. (Naturally, such constant data should be declared `const`.) If a pure function consulted data that might change between calls, invoking the function at different times with the same parameters might yield different results, and that would be contrary to the definition of a pure function.

That should be enough to make it clear what it means to make predicates pure functions. All I have to do now is convince you that the advice is well founded. To help me do that, I hope you’ll forgive me for burdening you with one more term.

- A <em>predicate class</em> is a functor class whose `operator()` function is a predicate, i.e., its `operator()` returns `true` or `false` (or something that can be implicitly converted to `true` or `false`). As you might expect, any place the STL expects a predicate, it will accept either a real predicate or an object of a predicate class.

That’s it, I promise! Now we’re ready to study why this Item offers guidance worth following.

[Item 38](./item-38.md) explains that function objects are passed by value, so you should design function objects to be copied. For function objects that are predicates, there is another reason to design them to behave well when they are copied. Algorithms may make copies of functors and hold on to them a while before using them, and some algorithm implementations take advantage of this freedom. A critical repercussion of this observation is that <em>predicate functions must be pure functions</em>.

To appreciate why this is the case, let’s suppose you were to violate this constraint. Consider the following (badly designed) predicate class. Regardless of the arguments that are passed, it returns `true` exactly once: the third time it is called. The rest of the time it returns `false`.

```cpp
class BadPredicate:                                // see Item 40 for info
  public unary_function<Widget, bool> {            // on the base class
public:
  BadPredicate(): timesCalled(0) {}                // init timesCalled to 0

  bool operator()(const Widget&)
  {
    return ++timesCalled == 3;
  }

private:
  size_t timesCalled;
};
```

Suppose we use this class to eliminate the third `Widget` from a `vector<Widget>`:

```cpp
vector<Widget> vw;                       // create vector and put some
...                                      // Widgets into it

vw.erase(remove_if( vw.begin(),          // eliminate the third Widget;
                    vw.end(),            // see Item 32 for info on how
                    BadPredicate()),     // erase and remove_if relate
         vw.end());
```

This code looks quite reasonable, but with many STL implementations, it will eliminate not just the third element from `vw`, it will also eliminate the sixth!

To understand how this can happen, it’s helpful to see how `remove_if` is often implemented. Bear in mind that `remove_if` does not <em>have</em> to be implemented this way.

```cpp
template <typename FwdIterator, typename Predicate>
FwdIterator remove_if(FwdIterator begin, FwdIterator end, Predicate p)
{
  begin = find_if(begin, end, p);

  if (begin == end) return begin;
  else {
    FwdIterator next = begin;
    return remove_copy_if(++next, end, begin, p);
  }
}
```

The details of this code are not important, but note that the predicate `p` is passed first to `find_if`, then later to `remove_copy_if`. In both cases, of course, `p` is passed by value — is <em>copied</em> — into those algorithms. (Technically, this need not be true, but practically, it <em>is</em> true. For details, see [Item 38](./item-38.md).)

The initial call to `remove_if` (the one in the client code that wants to eliminate the third element from `vw`) creates an anonymous `BadPredicate` object, one with its internal `timesCalled` member set to zero. This object (known as `p` inside `remove_if`) is then copied into `find_if`, so `find_if` also receives a `BadPredicate` object with a `timesCalled` value of 0. `find_if` “calls” that object until it returns `true`, so it calls it three times. `find_if` then returns control to `remove_if`. `remove_if` continues to execute and ultimately calls `remove_copy_if`, passing as a predicate another copy of `p`. But `p`’s `timesCalled` member is still 0! `find_if` never called `p`, it called only a <em>copy</em> of `p`. As a result, the third time `remove_copy_if` calls its predicate, it, too, will return `true`. And that’s why `remove_if` will ultimately remove two Widgets from `vw` instead of just one.

The easiest way to keep yourself from tumbling into this linguistic crevasse is to declare your `operator()` functions `const` in predicate classes. If you do that, your compilers won’t let you change any class data members:

```cpp
class BadPredicate:
  public unary_function<Widget, bool> {
public:

  bool operator()(const Widget&) const
  {
    return ++timesCalled == 3;          // error! can't change local data
  }                                     // in a const member function

  ...

};
```

Because this is such a straightforward way of preventing the problem we just examined, I very nearly entitled this Item “Make `operator() const` in predicate classes.” But that doesn’t go far enough. Even `const` member functions may access `mutable` data members, non-`const` local `static` objects, non-`const` class `static` objects, non-`const` objects at namespace scope, and non-`const` global objects. A well-designed predicate class ensures that its `operator()` functions are independent of those kinds of objects, too. Declaring `operator() const` in predicate classes is <em>necessary</em> for correct behavior, but it’s not <em>sufficient</em>. A well-behaved `operator()` is certainly `const`, but it’s more than that. It’s also a pure function.

Earlier in this Item, I remarked that any place the STL expects a predicate function, it will accept either a real function or an object of a predicate class. That’s true in both directions. Any place the STL will accept an object of a predicate class, a predicate function (possibly modified by `ptr_fun` — see [Item 41](./item-41.md)) is equally welcome. We now understand that `operator()` functions in predicate classes should be pure functions, so this restriction extends to predicate functions, too. This function is as bad a predicate as the objects generated from the `BadPredicate` class:

```cpp
bool anotherBadPredicate(const Widget&, const Widget&)
{
  static int timesCalled = 0;       // No! No! No! No! No! No! No!
  return ++timesCalled == 3;        // Predicates should be pure functions,
}                                   // and pure functions have no state
```

Regardless of how you write your predicates, they should always be pure functions.
