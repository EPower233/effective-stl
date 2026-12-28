# Item 24: Choose carefully between map::operator&#91;&#93; and map::insert when efficiency is important.

Let’s suppose we have a `Widget` class that supports default construction as well as construction and assignment from a `double`:

```cpp
class Widget {
public:
  Widget();
  Widget(double weight);

  Widget& operator=(double weight);
  ...
};
```

Let’s now suppose we’d like to create a `map` from `int`s to `Widget`s, and we’d like to initialize the map with particular values. ’Tis simplicity itself:

```cpp
map<int, Widget> m;

m[1] = 1.50;
m[2] = 3.67;
m[3] = 10.5;
m[4] = 45.8;
m[5] = 0.0003;
```

In fact, the only thing simpler is forgetting what’s really going on. That’s too bad, because what’s going on could incur a considerable performance hit.

The `operator[]` function for `map`s is a novel creature, unrelated to the `operator[]` functions for `vector`s, `deque`s, and `string`s and equally unrelated to the built-in `operator[]` that works with arrays. Instead, `map::operator[]` is designed to facilitate “add or update” functionality. That is, given

```cpp
map<K, V> m;
```

the expression

```cpp
m[k] = v;
```

checks to see if the key `k` is already in the map. If not, it’s added, along with `v` as its corresponding value. If `k` is already in the map, its associated value is updated to `v`.

The way this works is that `operator[]` returns a reference to the value object associated with `k`. `v` is then assigned to the object to which the reference (the one returned from `operator[]`) refers. This is straightforward when an existing key’s associated value is being updated, because there’s already a value object to which `operator[]` can return a reference. But if `k` isn’t yet in the map, there’s no value object for `operator[]` to refer to. In that case, it creates one from scratch by using the value type’s default constructor. `operator[]` then returns a reference to this newly-created object.

Let’s look again at the first part of our original example:

```cpp
map<int, Widget> m;

m[1] = 1.50;
```

The expression `m[1]` is shorthand for `m.operator[](1)`, so this is a call to `map::operator[]`. That function must return a reference to a `Widget`, because `m`’s mapped type is `Widget`. In this case, `m` doesn’t yet have anything in it, so there is no entry in the map for the key `1`. `operator[]` therefore default-constructs a `Widget` to act as the value associated with `1`, then returns a reference to that Widget. Finally, the Widget becomes the target of an assignment; the assigned value is `1.50`.

In other words, the statement

```cpp
m[1] = 1.50;
```

is functionally equivalent to this:

```cpp
typedef map<int, Widget> IntWidgetMap;             // convenience
                                                   // typedef

pair<IntWidgetMap::iterator, bool> result =        // create new map
  m.insert(IntWidgetMap::value_type(1, Widget())); // entry with key 1
                                                   // and a default-
                                                   // constructed value
                                                   // object; see below
                                                   // for a comment on
                                                   // value_type

result.first->second = 1.50;                       // assign to the
                                                   // newly-constructed
                                                   // value object
```

Now it should be clear why this approach may degrade performance. We first default-construct a `Widget`, then we immediately assign it a new value. If it’s measurably more efficient to construct a `Widget` with the value we want instead of default-constructing the `Widget` and then doing the assignment, we’d be better off replacing our use of `operator[]` (including its attendant construction plus assignment) with a straightforward call to `insert`:

```cpp
m.insert(IntWidgetMap::value_type(1, 1.50));
```

This has precisely the same ultimate effect as the code above, except it replaces construction (and later destruction) of a temporary <em>plus an assignment</em> with construction of a temporary from a pair of values (followed by later destruction of that temporary); there’s no assignment. The more expensive the cost of assignment of the value part of the pair, the more you save by using `map::insert` instead of `map::operator[]`.

The code above takes advantage of the `value_type` typedef that’s provided by every standard container. There’s nothing particularly significant about this typedef, but it’s important to remember that for `map` and `multimap` (as well as the nonstandard containers `hash_map` and `hash_multimap` — see [Item 25](./item-25.md)), the type of the contained elements will always be some kind of `pair`.

I remarked earlier that `operator[]` is designed to facilitate “add or update” functionality, and we now understand that when an “add” is performed, `insert` is more efficient than `operator[]`. The situation is reversed when we do an update, i.e., when an equivalent key (see [Item 19](./item-19.md)) is already in the map. To see why that is the case, look at our update options:

```cpp
m[k] = v;                                                   // use operator[]
                                                            // to update k's
                                                            // value to be v

m.insert(IntWidgetMap::value_type(k, v)).first->second = v; // use insert to
                                                            // update k's
                                                            // value to be v
```

The syntax alone is probably enough to convince you to favor `operator[]`, but we’re focusing on efficiency here, so we’ll overlook that.

The call to `insert` requires an argument of type `IntWidgetMap::value_type` (i.e., `pair<int, Widget>`), so when we call `insert`, we must construct and destruct an object of that type. That costs us a `pair` constructor and destructor. That, in turn, entails a `Widget` construction and destruction, because a `pair<int, Widget>` itself contains a `Widget` object. `operator[]` uses no `pair` object, so it constructs and destructs no pair and no `Widget`.

Efficiency considerations thus lead us to conclude that `insert` is preferable to `operator[]` when adding an element to a map, and both efficiency and aesthetics dictate that `operator[]` is preferable when updating the value of an element that’s already in the map.

It would be nice if the STL provided a function that offered the best of both worlds, i.e., efficient add-or-update functionality in a syntactically attractive package. For example, it’s not hard to envision a calling interface such as this:

```cpp
iterator affectedPair =               // if key k isn't in map m, efficiently
  efficientAddOrUpdate(m, k, v);      // add pair (k,v) to m; otherwise
                                      // efficiently update to v the value
                                      // associated with k. Return an
                                      // iterator to the added or
                                      // modified pair
```

There’s no function like this in the STL, but, as the code below demonstrates, it’s not terribly hard to write yourself. The comments summarize what’s going on, and the paragraphs that follow provide some additional explanation.

```cpp
template< typename MapType,                     // type of map
           typename KeyArgType,                 // see below for why
           typename ValueArgType>               // KeyArgType and
                                                // ValueArgType are type
typename MapType::iterator                      // parameters
efficientAddOrUpdate(MapType& m,
                      const KeyArgType& k,
                      const ValueArgType& v)
{
  typename MapType::iterator lb =               // find where k is or should
    m.lower_bound(k);                           // be; see page 7B for why
                                                // "typename" is needed
                                                // here

  if (lb != m.end() &&                          // if lb points to a pair
     !(m.key_comp()(k, lb->first))) {           // whose key is equiv to k...

    lb->second = v;                             // update the pair's value
    return lb;                                  // and return an iterator
  }                                             // to that pair

  else {
    typedef typename MapType::value_type MVT;
    return m.insert(lb, MVT(k, v));             // add pair(k, v) to m and
  }                                             // return an iterator to the
}                                               // new map element
```

To perform an efficient add or update, we need to be able to find out if `k`’s value is in the map; if so, where it is; and if not, where it should be inserted. That job is tailor-made for `lower_bound` (see [Item 45](./item-45.md)), so that’s the function we call. To determine whether `lower_bound` found an element with the key we were looking for, we perform the second half of an equivalence test (see [Item 19](./item-19.md)), being sure to use the correct comparison function for the map; that comparison function is available via `map::key_comp`. The result of the equivalence test tells us whether we’re performing an add or an update.

If it’s an update, the code is straightforward. The insert branch is more interesting, because it uses the “hint” form of `insert`. The construct `m.insert(lb, MVT(k, v))` “hints” that `lb` identifies the correct insertion location for a new element with key equivalent to `k`, and the Standard guarantees that if the hint is correct, the `insert`ion will occur in amortized constant, rather than logarithmic, time. In `efficientAddOrUpdate`, we know that `lb` identifies the proper insertion location, so the call to `insert` is guaranteed to be an amortized constant-time operation.

An interesting aspect of this implementation is that `KeyArgType` and `ValueArgType` need not be the types stored in the map. They need only be <em>convertible</em> to the types stored in the map. The alternative would be to eliminate the type parameters `KeyArgType` and `ValueArgType`, using instead `MapType::key_type` and `MapType::mapped_type`. However, if we did that, we might force unnecessary type conversions to occur at the point of call. For instance, look again at the definition of the map we’ve been using in this Item’s examples:

```cpp
map<int, Widget> m;                         // as before
```

And recall that `Widget` accepts assignment from a `double`:

```cpp
class Widget {                               // also as before
public:
  ...
  Widget& operator=(double weight);
  ...
};
```

Now consider this call to `efficientAddOrUpdate`:

```cpp
efficientAddOrUpdate(m, 10, 1.5);
```

Suppose that it’s an update operation, i.e., `m` already contains an element whose key is 10. In that case, the template above deduces that `ValueArgType` is `double`, and the body of the function directly assigns 1.5 as a `double` to the `Widget` associated with the key 10. That’s accomplished by an invocation of `Widget::operator=(double)`. If we had used `MapType::mapped_type` as the type of `efficientAddOrUpdate`’s third parameter, we’d have converted 1.5 to a `Widget` at the point of call, and we’d thus have paid for a `Widget` construction (and subsequent destruction) we didn’t need.

Subtleties in the implementation of `efficientAddOrUpdate` may be interesting, but they’re not as important as the main point of this Item, which is that you should choose carefully between `map::operator[]` and `map::insert` when efficiency is important. If you’re updating an existing `map` element, `operator[]` is preferable, but if you’re adding a new element, `insert` has the edge.
