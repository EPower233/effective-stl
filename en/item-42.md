# Item 42: Make sure less&lt;T&gt; means operator&lt;.

As all `Widget`-savvy people are aware, `Widget`s have both a weight and a maximum speed:

```cpp
class Widget {
public:
  ...

  size_t weight() const;
  size_t maxSpeed() const;

  ...
};
```

Also well known is that the natural way to sort `Widget`s is by weight. `operator<` for `Widget`s reflects this:

```cpp
bool operator<(const Widget& lhs, const Widget& rhs)
{
  return lhs.weight() < rhs.weight();
}
```

But suppose we’d like to create a `multiset<Widget>` where the `Widget`s are sorted by maximum speed. We know that the default comparison function for `multiset<Widget>` is `less<Widget>`, and we know that `less<Widget>`, by default, does its work by calling `operator<` for `Widget`s. That being the case, it seems clear that one way to get a `multiset<Widget>` sorted by maximum speed is to sever the tie between `less<Widget>` and `operator<` by specializing `less<Widget>` to look only at a `Widget`’s maximum speed:

```cpp
template<>                                   // This is a specialization
struct std::less<Widget>:                    // of std::less for Widget;
  public                                     // it's also a very bad idea
  std::binary_function<Widget,
                       Widget,               // See Item 40 for info
                       bool> {               // on this base class

  bool operator()(const Widget& lhs, const Widget& rhs) const
  {
    return lhs.maxSpeed() < rhs.maxSpeed();
  }

};
```

This both looks ill-advised and is ill-advised, but it may not be illadvised for the reason you think. Does it surprise you that it compiles at all? Many programmers point out that the above isn’t just a specialization of a template, it’s a specialization of a template in the `std` namespace. “Isn’t `std` supposed to be sacred, reserved for library implementers and beyond the reach of mere programmers?” they ask. “Shouldn’t compilers reject this attempt to tamper with the workings of the C++ immortals?” they wonder.

As a general rule, trying to modify components in `std` is indeed forbidden (and doing so typically transports one to the realm of undefined behavior), but under some circumstances, tinkering is allowed. Specifically, programmers are allowed to specialize templates in `std` for user-defined types. Almost always, there are alternatives that are superior to specializing `std` templates, but on rare occasions, it’s a reasonable thing to do. For instance, authors of smart pointer classes often want their classes to act like built-in pointers for sorting purposes, so it’s not uncommon to see specializations of `std::less` for smart pointer types. The following, for example, is part of the Boost library’s `shared_ptr`, a smart pointer you can read about in Items 7 and 50:

```cpp
namespace std {

  template<typename T>                          // this is a spec. of std::less
  struct less< boost::shared_ptr<T> >:          // for boost::shared_ptr<T>
    public                                      // (boost is a namespace)
    binary_function<boost::shared_ptr<T>,
                     boost::shared_ptr<T>,      // this is the customary
                     bool> {                    // base class (see Item 40)

    bool operator()(const boost::shared_ptr<T>& a,
                    const boost::shared_ptr<T>& b) const
    {
      return less<T*>()(a.get(),b.get());       // shared_ptr::get returns
    }                                           // the built-in pointer that's
                                                // in the shared_ptr object
  };

}
```

This isn’t unreasonable, and it certainly serves up no surprises, because this specialization of `less` merely ensures that sorting smart pointers behaves the same as sorting their built-in brethren. Alas, our tentative specialization of `less` for `Widget` <em>does</em> serve up surprises.

C++ programmers can be forgiven certain assumptions. They assume that copy constructors copy, for example. (As [Item 8](./item-08.md) attests, failure to adhere to this convention can lead to astonishing behavior.) They assume that taking the address of an object yields a pointer to that object. (Turn to [Item 18](./item-18.md) to read about what can happen when this isn’t true.) They assume that adapters like `bind1st` and `not2` may be applied to function objects. ([Item 40](./item-40.md) explains how things break when this isn’t the case.) They assume that `operator+` adds (except for `string`s, but there’s a long history of using “+” to mean string concatenation), that `operator–` subtracts, that `operator==` compares. And they assume that using `less` is tantamount to using `operator<`.

`operator<` is more than just the default way to implement `less`, it’s <em>what programmers expect</em> `less` <em>to do</em>. Having `less` do something other than call `operator<` is a gratuitous violation of programmers’ expectations. It runs contrary to what has been called “the principle of least astonishment.” It’s callous. It’s mean. It’s bad. You shouldn’t do it.

Especially when there’s no reason to. There’s not a place in the STL using `less` where you can’t specify a different comparison type instead. Returning to our original example of a `multiset<Widget>` ordered by maximum speed, all we need to do to get what we want is create a functor class called almost anything <em>except</em> `less` that performs the comparison we’re interested in. Why, here’s one now:

```cpp
struct MaxSpeedCompare:
  public binary_function<Widget, Widget, bool> {

  bool operator()(const Widget& lhs, const Widget& rhs) const
  {
    return lhs.maxSpeed() < rhs.maxSpeed();
  }

};
```

To create our `multiset`, we use `MaxSpeedCompare` as the comparison type, thus avoiding use of the default comparison type (which is, of course, `less<Widget>`):

```cpp
multiset<Widget, MaxSpeedCompare> widgets;
```

This code says exactly what it means. It creates a `multiset` of `Widget`s sorted as defined by the functor class `MaxSpeedCompare`.

Contrast that with this:

```cpp
multiset<Widget> widgets;
```

This says that `widgets` is a `multiset` of `Widget`s sorted in the default manner. Technically, that means it uses `less<Widget>`, but virtually everybody is going to assume that really means it’s sorted by `operator<`.

Don’t mislead all those programmers by playing games with the definition of `less`. If you use `less` (explicitly or implicitly), make sure it means `operator<`. If you want to sort objects using some other criterion, create a special functor class that’s <em>not</em> called `less`. It’s really as simple as that.
