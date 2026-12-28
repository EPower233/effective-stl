# Item 19: Understand the difference between equality and equivalence.

The STL is awash in comparisons of objects to see if they have the same value. For example, when you ask `find` to locate the first object in a range with a particular value, `find` has to be able to compare two objects to see if the value of one is the same as the value of the other. Similarly, when you attempt to `insert` a new element into a `set`, `set::insert` has to be able to determine whether that element’s value is already in the `set`.

The `find` algorithm and `set`’s `insert` member function are representative of many functions that must determine whether two values are the same. Yet they do it in different ways. `find`’s definition of “the same” is <em>equality</em>, which is based on `operator==`. `set::insert`’s definition of “the same” is <em>equivalence</em>, which is usually based on `operator<`. Because these are different definitions, it’s possible for one definition to dictate that two objects have the same value while the other definition decrees that they do not. As a result, you must understand the difference between equality and equivalence if you are to make effective use of the STL.

Operationally, the notion of equality is based on `operator==`. If the expression “`x == y`” returns true, `x` and `y` have equal values, otherwise they don’t. That’s pretty straightforward, though it’s useful to bear in mind that just because `x` and `y` have equal values does not necessarily imply that all of their data members have equal values. For example, we might have a `Widget` class that internally keeps track of its last time of access,

```cpp
class Widget {
public:
  ...

private:
  TimeStamp lastAccessed;
  ...

};
```

and we might have an `operator==` for `Widget`s that ignores this field:

```cpp
bool operator==(const Widget& lhs, const Widget& rhs)
{
  // code that ignores the lastAccessed field
}
```

In that case, two `Widget`s would have equal values even if their `lastAccessed` fields were different.

Equivalence is based on the relative ordering of object values in a sorted range. Equivalence makes the most sense if you think about it in terms of the sort order that is part of every standard associative container (i.e., `set`, `multiset`, `map`, and `multimap`). Two objects `x` and `y` have equivalent values with respect to the sort order used by an associative container `c` if neither precedes the other in `c`’s sort order. That sounds complicated, but in practice, it’s not. Consider, as an example, a `set<Widget> s`. Two `Widget`s `w1` and `w2` have equivalent values with respect to `s` if neither precedes the other in `s`’s sort order. The default comparison function for a `set<Widget>` is `less<Widget>`, and by default `less<Widget>` simply calls `operator<` for `Widget`s, so `w1` and `w2` have equivalent values with respect to `operator<` if the following expression is true:

```cpp
!(w1 < w2)                         // it's not true that w1 < w2
&&                                 // and
!(w2 < w1)                         // it's not true that w2 < w1
```

This makes sense: two values are equivalent (with respect to some ordering criterion) if neither precedes the other (according to that criterion).

In the general case, the comparison function for an associative container isn’t `operator<` or even `less`, it’s a user-defined predicate. (See [Item 39](./item-39.md) for more information on predicates.) Every standard associative container makes its sorting predicate available through its `key_comp` member function, so two objects `x` and `y` have equivalent values with respect to an associative container `c`’s sorting criterion if the following evaluates to `true`:

```cpp
!c.key_comp()(x, y) && !c.key_comp()(y, x)  // it's not true that x precedes
                                            // y in c's sort order and it's
                                            // also not true that y precedes
                                            // x in c's sort order
```

The expression `!c.key_comp()(x, y)` looks nasty, but once you understand that `c.key_comp()` is returning a function (or a function object), the nastiness dissipates. `!c.key_comp()(x, y)` is just calling the function (or function object) returned by `key_comp`, and it’s passing `x` and `y` as arguments. Then it negates the result. `c.key_comp()(x, y)` returns true only when `x` precedes `y` in `c`’s sort order, so `!c.key_comp()(x, y)` is true only when `x` <em>doesn’t</em> precede `y` in `c`’s sort order.

To fully grasp the implications of equality versus equivalence, consider a case-insensitive `set<string>`, i.e., a `set<string>` where the set’s comparison function ignores the case of the characters in the strings. Such a comparison function would consider “STL” and “stL” to be equivalent. [Item 35](./item-35.md) shows how to implement a function, `ciStringCompare`, that performs a case-insensitive comparison, but `set` wants a comparison function <em>type</em>, not an actual function. To bridge this gap, we write a functor class whose `operator()` calls `ciStringCompare`:

```cpp
struct CIStringCompare:                        // class for case-insensitive
  public                                       // string comparisons;
  binary_function<string, string, bool> {      // see Item 40 for info on
                                               // this base class
  bool operator()(const string& lhs,
                 const string& rhs) const
  {
    return ciStringCompare(lhs, rhs);          // see Item 35 for how
  }                                            // ciStringCompare is
                                               // implemented
};
```

Given `CIStringCompare`, it’s easy to create a case-insensitive `set<string>`:

```cpp
set<string, CIStringCompare> ciss; // ciss = "case-insensitive
                                   // string set"
```

If we insert `"Persephone"` and `"persephone"` into the set, only the first string is added, because the second one is equivalent to the first:

```cpp
ciss.insert("Persephone");          // a new element is added to the set

ciss.insert("persephone");          // no new element is added to the set
```

If we now search for the string `"persephone"` using `set`’s `find` member function, the search will succeed,

```cpp
if (ciss.find("persephone") != ciss.end()) ...      // this test will succeed
```

but if we use the non-member `find` algorithm, the search will fail:

```cpp
if (find( ciss.begin(), ciss.end(),
       "persephone") != ciss.end()) ...         // this test will fail
```

That’s because `"persephone"` is <em>equivalent</em> to `"Persephone"` (with respect to the comparison functor `CIStringCompare`), but it’s not <em>equal</em> to it (because `string("persephone") != string("Persephone")`). This example demonstrates one reason why you should follow the advice in [Item 44](./item-44.md) and prefer member functions (like `set::find`) to their non-member counterparts (like `find`).

You might wonder why the standard associative containers are based on equivalence instead of equality. After all, most programmers have an intuition about equality that they lack for equivalence. (Were that not the case, there’d be no need for this Item.) The answer is simple at first glance, but the more closely you look, the more subtle it becomes.

The standard associative containers are kept in sorted order, so each container must have a comparison function (`less`, by default) that defines how to keep things sorted. Equivalence is defined in terms of this comparison function, so clients of a standard associative container need to specify only one comparison function (the one determining the sort order) for any container they use. If the associative containers used equality to determine when two objects have the same value, each associative container would need, in addition to its comparison function for sorting, a second comparison function for determining when two values are equal. (By default, this comparison function would presumably be `equal_to`, but it’s interesting to note that `equal_to` is never used as a default comparison function in the STL. When equality is needed in the STL, the convention is to simply call `operator==` directly. For example, this is what the non-member `find` algorithm does.)

Let’s suppose we had a `set`-like STL container called `set2CF`, “set with two comparison functions.” The first comparison function would be used to determine the sort order of the set, the second would be used to determine whether two objects had the same value. Now consider this `set2CF`:

```cpp
set2CF<string, CIStringCompare, equal_to<string> > s;
```

Here, `s` sorts its strings internally without regard to case, and the equality criterion is the intuitive one: two strings have the same value if they are equal to one another. Let’s insert our two spellings of Hades’ reluctant bride (Persephone) into s:

```cpp
s.insert("Persephone");
s.insert("persephone");
```

What should this do? If we observe that “`Persephone" != "persephone"` and insert them both into `s`, what order should they go in? Remember that the sorting function can’t tell them apart. Do we insert them in some arbitrary order, thus giving up the ability to traverse the contents of the set in deterministic order? (This inability to traverse associative container elements in a deterministic order already afflicts `multiset`s and `multimap`s, because the Standard places no constraints on the relative ordering of equivalent values (for `multiset`s) or keys (for `multimap`s).) Or do we insist on a deterministic ordering of `s`’s contents and ignore the second attempted insertion (the one for “persephone”)? If we do that, what happens here?

```cpp
if (s.find("persephone") != s.end()) ...      // does this test succeed or fail?
```

Presumably `find` employs the equality check, but if we ignored the second call to `insert` in order to maintain a deterministic ordering of the elements in `s`, this `find` will fail, even though the insertion of `"persephone"` was ignored on the basis of its being a duplicate value!

The long and short of it is that by using only a single comparison function and by employing equivalence as the arbiter of what it means for two values to be “the same,” the standard associative containers sidestep a whole host of difficulties that would arise if two comparison functions were allowed. Their behavior may seem a little odd at first (especially when one realizes that member and non-member `find` may return different results), but in the long run, it avoids the kind of confusion that would arise from mixing uses of equality and equivalence within standard associative containers.

Interestingly, once you leave the realm of <em>sorted</em> associative containers, the situation changes, and the issue of equality versus equivalence can be — and has been — revisited. There are two common designs for nonstandard (but widely available) associative containers based on hash tables. One design is based on equality, while the other is based on equivalence. I encourage you to turn to [Item 25](./item-25.md) to learn more about these containers and the design decisions they’ve adopted.
