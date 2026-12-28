# Item 40: Make functor classes adaptable.

Suppose I have a list of `Widget*` pointers and a function to determine whether such a pointer identifies a `Widget` that is interesting:

```cpp
list<Widget*> widgetPtrs;

bool isInteresting(const Widget *pw);
```

If I’d like to find the first pointer to an interesting `Widget` in the list, it’d be easy:

```cpp
list<Widget*>::iterator i = find_if(widgetPtrs.begin(), widgetPtrs.end(),
                                isInteresting);

if (i != widgetPtrs.end()) {
  ...                                          // process the first
}                                              // ptr to an interesting
                                               // Widget
```

If I’d like to find the first pointer to a `Widget` that is <em>not</em> interesting, however, the obvious approach fails to compile:

```cpp
list<Widget*>::iterator i =
  find_if(widgetPtrs.begin(), widgetPtrs.end(),
         not1(isInteresting));                    // error! won't compile
```

Instead, I must apply `ptr_fun` to `isInteresting` before applying `not1`:

```cpp
list<Widget*>::iterator i =
  find_if(widgetPtrs.begin(), widgetPtrs.end(),
         not1(ptr_fun(isInteresting)));            // fine

if (i != widgetPtrs.end()) {
  ...                                              // process the first ptr
}                                                  // to a dull Widget
```

That leads to some questions. <em>Why</em> do I have to apply `ptr_fun` to `isInteresting` before applying `not1`? What does `ptr_fun` do for me, and how does it make the above work?

The answer is somewhat surprising. The only thing `ptr_fun` does is make some typedefs available. That’s it. These typedefs are required by `not1`, and that’s why applying `not1` to `ptr_fun` works, but applying `not1` to `isInteresting` directly doesn’t work. Being a lowly function pointer, `isInteresting` lacks the typedefs that `not1` demands.

`not1` isn’t the only component in the STL making such demands. Each of the four standard function adapters (`not1`, `not2`, `bind1st`, and `bind2nd`) requires the existence of certain typedefs, as do any nonstandard STL-compatible adapters written by others (e.g., those available from SGI and Boost — see [Item 50](./item-50.md)). Function objects that provide the necessary typedefs are said to be <em>adaptable</em>, while function objects lacking these typedefs are not adaptable. Adaptable function objects can be used in more contexts than can function objects that are not adaptable, so you should make your function objects adaptable whenever you can. It costs you nothing, and it may buy clients of your functor classes a world of convenience.

I know, I know, I’m being coy, constantly referring to “certain typedefs” without telling you what they are. The typedefs in question are `argument_type`, `first_argument_type`, `second_argument_type`, and `result_type`, but it’s not quite that straightforward, because different kinds of functor classes are expected to provide different subsets of these names. In all honesty, unless you’re writing your own adapters (a topic not covered in this book), you don’t need to know anything about these typedefs. That’s because the conventional way to provide them is to inherit them from a base class, or, more precisely, a base struct. For functor classes whose `operator()` takes one argument, the struct to inherit from is `std::unary_function`. For functor classes whose `operator()` takes two arguments, the struct to inherit from is `std::binary_function`.

Well, sort of. `unary_function` and `binary_function` are templates, so you can’t inherit from them directly. Instead, you must inherit from structs they generate, and that requires that you specify some type arguments. For `unary_function`, you must specify the type of parameter taken by your functor class’s `operator()`, as well as its return type. For `binary_function`, you specify three types: the types of your `operator()`’s first and second parameters, and your `operator()`’s return type.

Here are a couple of examples:

```cpp
template<typename T>
class MeetsThreshold: public std::unary_function<Widget, bool> {
private:
  const T threshold;

public:
  MeetsThreshold(const T& threshold);

  bool operator()(const Widget&) const;

  ...

};

struct WidgetNameCompare:
  public std::binary_function<Widget, Widget, bool> {

  bool operator()(const Widget& lhs, const Widget& rhs) const;

};
```

In both cases, notice how the types passed to `unary_function` or `binary_function` are the same as the types taken and returned by the functor class’s `operator()`, though it is a bit of an oddity that `operator()`’s return type is passed as the last argument to `unary_function` or `binary_function`.

You may have noticed that `MeetsThreshold` is a class, while `WidgetNameCompare` is a struct. `MeetsThreshold` has internal state (its `threshold` data member), and a class is the logical way to encapsulate such information. `WidgetNameCompare` has no state, hence no need to make anything private. Authors of functor classes where everything is public often declare structs instead of classes, probably for no other reason than to avoid typing “`public`” in front of the base class and the `operator()` function. Whether to declare such functors as classes or structs is purely a matter of personal style. If you’re still refining your personal style and would like to emulate the pros, note that stateless functor classes within the STL itself (e.g., `less<T>`, `plus<T>`, etc.) are generally written as structs.

Look again at `WidgetNameCompare`:

```cpp
struct WidgetNameCompare:
  public std::binary_function<Widget, Widget, bool> {

  bool operator()(const Widget& lhs, const Widget& rhs) const;

};
```

Even though `operator()`’s arguments are of type `const Widget&`, the type passed to `binary_function` is `Widget`. In general, non-pointer types passed to `unary_function` or `binary_function` have `const`s and references stripped off. (Don’t ask why. The reasons are neither terribly good nor terribly interesting. If you’re dying to know anyway, write some programs where you don’t strip them off, then dissect the resulting compiler diagnostics. If, having done that, you’re <em>still</em> interested in the matter, visit `boost.org` (see [Item 50](./item-50.md)) and check out their work on call traits and function object adapters.)

The rules change when `operator()` takes pointer parameters. Here’s a struct analogous to `WidgetNameCompare`, but this one works with `Widget*` pointers:

```cpp
struct PtrWidgetNameCompare:
  public std::binary_function<const Widget*, const Widget*, bool> {

  bool operator()(const Widget* lhs, const Widget* rhs) const;

};
```

Here, the types passed to `binary_function` are the <em>same</em> as the types taken by `operator()`. The general rule for functor classes taking or returning pointers is to pass to `unary_function` or `binary_function` whatever types `operator()` takes or returns.

Let’s not forget the fundamental reason for all this `unary_function` and `binary_function` base class gobbledegook. These classes supply typedefs that are required by function object adapters, so inheritance from those classes yields adaptable function objects. That lets us do things like this:

```cpp
list<Widget> widgets;

...

list<Widget>::reverse_iterator i1 =               // find the last widget
  find_if(widgets.rbegin(), widgets.rend(),       // that fails to meet the
         not1(MeetsThreshold<int>(10)));          // threshold of 10
                                                  // (whatever that means)

Widget w( constructor arguments );

list<Widget>::iterator i2 =                       // find the first widget
  find_if( widgets.begin(), widgets.end(),        // that precedes w in the
         bind2nd(WidgetNameCompare(), w));        // sort order defined by
                                                  // WidgetNameCompare
```

Had we failed to have our functor classes inherit from `unary_function` or `binary_function`, neither of these examples would compile, because `not1` and `bind2nd` both work only with adaptable function objects.

STL function objects are modeled on C++ functions, and a C++ function has only one set of parameter types and one return type. As a result, the STL implicitly assumes that each functor class has only one `operator()` function, and it’s the parameter and return types for this function that should be passed to `unary_function` or `binary_function` (in accord with the rules for reference and pointer types we just discussed). This means that, tempting though it might be, you shouldn’t try to combine the functionality of `WidgetNameCompare` and `PtrWidgetNameCompare` by creating a single struct with two `operator()` functions. If you did, the functor would be adaptable with respect to at most one of its calling forms (whichever one you used when passing parameters to `binary_function`), and a functor that’s adaptable only half the time might just as well not be adaptable at all.

Sometimes it makes sense to give a functor class multiple invocation forms (thereby abandoning adaptability), and Items 7, 20, 23, and 25 give examples of situations where that is the case. Such functor classes are the exception, however, not the rule. Adaptability is important, and you should strive to facilitate it each time you write a functor class.
