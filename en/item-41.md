# Item 41: Understand the reasons for ptr&#95;fun, mem&#95;fun, and mem&#95;fun&#95;ref.

What <em>is</em> it with this `ptr_fun`/`mem_fun`/`mem_fun_ref` stuff? Sometimes you have to use these functions, sometimes you don’t, and what do they do, anyway? They just seem to sit there, pointlessly hanging around function names like ill-fitting garments. They’re unpleasant to type, annoying to read, and resistant to comprehension. Are these things additional examples of STL artifacts (such as the ones described in Items 10 and 18), or just some syntactic joke foisted on us by members of a Standardization Committee with too much free time and a twisted sense of humor?

Calm yourself. The names are less than inspired, but `ptr_fun`, `mem_fun`, and `mem_fun_ref` do important jobs, and as far as syntactic jokes go, one of the primary tasks of these functions is to paper over one of C++’s inherent syntactic inconsistencies.

If I have a function `f` and an object `x`, I wish to invoke `f` on `x`, and I’m outside `x`’s member functions, C++ gives me three different syntaxes for making the call:

```cpp
f(x);                                // Syntax #1: When f is a
                                     // non-member function

x.f();                               // Syntax #2: When f is a member
                                     // function and x is an object or
                                     // a reference to an object

p->f();                              // Syntax #3: When f is a member
                                     // function and p is a pointer to x
```

Now, suppose I have a function that can test `Widget`s,

```cpp
void test(Widget& w);               // test w and mark it as "failed" if
                                    // it doesn't pass the test
```

and I have a container of `Widget`s:

```cpp
vector<Widget> vw;                // vw holds widgets
```

To test every `Widget` in `vw`, I can use `for_each` in the obvious manner:

```cpp
for_each(vw.begin(), vw.end(), test);   // Call #1 (compiles)
```

But imagine that `test` is a member function of `Widget` instead of a non-member function, i.e., that `Widget` supports self-testing:

```cpp
class Widget {
public:
  ...
  void test();                       // perform a self-test; mark *this
  ...                                // as "failed" if it doesn't pass
};
```

In a perfect world, I’d also be able to use `for_each` to invoke `Widget::test` on each object in `vw`:

```cpp
for_each(vw.begin(), vw.end(),
         &Widget::test);             // Call #2 (won't compile)
```

In fact, if the world were really perfect, I’d be able to use `for_each` to invoke `Widget::test` on a container of `Widget*` pointers, too:

```cpp
list<Widget*> lpw;                    // lpw holds pointers to widgets

for_each( lpw.begin(), lpw.end(),
          &Widget::test);             // Call #3 (also won't compile)
```

But think of what would have to happen in this perfect world. Inside the `for_each` function in Call &#35;1, we’d be calling a non-member function with an object, so we’d have to use Syntax &#35;1. Inside the `for_each` function in Call &#35;2, we’d have to use Syntax &#35;2, because we’d have an object and a member function. And inside the `for_each` function in Call &#35;3, we’d need to use Syntax &#35;3, because we’d be dealing with a member function and a pointer to an object. We’d therefore need three different versions of `for_each`, and how perfect would that world be?

In the world we do have, we possess only one version of `for_each`. It’s not hard to envision an implementation:

```cpp
template<typename InputIterator, typename Function>
Function for_each(InputIterator begin, InputIterator end, Function f)
{
  while (begin != end) f(*begin++);
}
```

Here I’ve highlighted the fact that `for_each` uses Syntax &#35;1 when making the call. This is a universal convention in the STL: functions and function objects are always invoked using the syntactic form for non-member functions. This explains why Call &#35;1 compiles while Calls &#35;2 and &#35;3 don’t. It’s because STL algorithms (including `for_each`) hardwire in Syntax &#35;1, and only Call &#35;1 is compatible with that syntax.

Perhaps it’s now clear why `mem_fun` and `mem_fun_ref` exist. They arrange for member functions (which must ordinarily be called using Syntax &#35;2 or &#35;3) to be called using Syntax &#35;1.

The way `mem_fun` and `mem_fun_ref` do this is simple, though it’s a little clearer if you take a look at a declaration for one of these functions. They’re really function templates, and several variants of the `mem_fun` and `mem_fun_ref` templates exist, corresponding to different numbers of parameters and the `const`ness (or lack thereof) of the member functions they adapt. Seeing one declaration is enough to understand how things are put together:

```cpp
template<typename R, typename C>      // declaration for mem_fun for
mem_fun_t<R,C>                        // non-const member functions
mem_fun(R (C::*pmf)());               // taking no parameters. C is the
                                      // class, R is the return type of the
                                      // pointed-to member function
```

`mem_fun` takes a pointer to a member function, `pmf`, and returns an object of type `mem_fun_t`. This is a functor class that holds the member function pointer and offers an `operator()` that invokes the pointed-to member function on the object passed to `operator()`. For example, in this code,

```cpp
list<Widget*> lpw;                      // same as above

...

for_each(lpw.begin(), lpw.end(),
         mem_fun(&Widget::test));       // this will now compile
```

`for_each` receives an object of type `mem_fun_t` holding a pointer to `Widget::test`. For each `Widget*` pointer in `lpw`, `for_each` “calls” the `mem_fun_t` object using Syntax &#35;1, and that object immediately invokes `Widget::test` on the `Widget*` pointer using Syntax &#35;3.

Overall, `mem_fun` adapts Syntax &#35;3, which is what `Widget::test` requires when used with a `Widget*` pointer, to Syntax &#35;1, which is what `for_each` uses. It’s thus no wonder that classes like `mem_fun_t` are known as <em>function object adapters</em>. It should not surprise you to learn that, completely analogously with the above, the `mem_fun_ref` functions adapt Syntax &#35;2 to Syntax &#35;1 and generate adapter objects of type `mem_fun_ref_t`.

The objects produced by `mem_fun` and `mem_fun_ref` do more than allow STL components to assume that all functions are called using a single syntax. They also provide important typedefs, just like the objects produced by `ptr_fun`. The story behind these typedefs is told in [Item 40](./item-40.md), so I won’t repeat it here. However, this puts us in a position to understand why this call compiles,

```cpp
for_each(vw.begin(), vw.end(), test);              // as above, Call #1;
                                                   // this compiles
```

while these do not:

```cpp
for_each(vw.begin(), vw.end(), &Widget::test);      // as above, Call #2;
                                                    // doesn't compile

for_each(lpw.begin(), lpw.end(), &Widget::test);    // as above, Call #3;
                                                    // doesn't compile
```

The first call (Call &#35;1) passes a real function, so there’s no need to adapt its calling syntax for use by `for_each`; the algorithm will inherently call it using the proper syntax. Furthermore, `for_each` makes no use of the typedefs that `ptr_fun` adds, so it’s not necessary to use `ptr_fun` when passing `test` to `for_each`. On the other hand, adding the typedefs can’t hurt anything, so this will do the same thing as the call above:

```cpp
for_each(vw.begin(), vw.end(), ptr_fun(test));    // compiles and behaves
                                                  // like Call #1 above
```

If you get confused about when to use `ptr_fun` and when not to, consider using it every time you pass a function to an STL component. The STL won’t care, and there is no runtime penalty. About the worst that can be said is that some people reading your code might raise an eyebrow when they see an unnecessary use of `ptr_fun`. How much that bothers you depends, I suppose, on your sensitivity to raised eyebrows.

An alternative strategy with respect to `ptr_fun` is to use it only when you’re forced to. If you omit it when the typedefs are necessary, your compilers will balk at your code. Then you’ll have to go back and add it.

The situation with `mem_fun` and `mem_fun_ref` is fundamentally different. You must employ them whenever you pass a member function to an STL component, because, in addition to adding typedefs (which may or may not be necessary), they adapt the calling syntaxes from the ones normally used with member functions to the one used everywhere in the STL. If you don’t use them when passing member function pointers, your code will never compile.

Which leaves just the names of the member function adapters, and here, finally, we have a genuine historical STL artifact. When the need for these kinds of adapters first became apparent, the people working on the STL focused on containers of pointers. (Given the drawbacks of such containers described in Items 7, 20, and 33, this might seem surprising, but remember that containers of pointers support polymorphism, while containers of objects do not.) They needed an adapter for member functions, so they chose `mem_fun`. Only later did they realize that they needed a different adapter for containers of objects, so they hacked up the name `mem_fun_ref` for that. No, it’s not very elegant, but these things happen. Tell me <em>you’ve</em> never given any of your components a name that you later realized was, er, difficult to generalize... .
