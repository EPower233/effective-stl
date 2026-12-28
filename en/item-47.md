# Item 47: Avoid producing write-only code.

Suppose you have a `vector<int>`, and you’d like to get rid of all the elements in the vector whose value is less than `x` and that occur after the last value at least as big as `y`. Does the following instantly spring to mind?

```cpp
vector<int> v;
int x, y;

...

v.erase(
  remove_if(find_if(v.rbegin(), v.rend(),
                    bind2nd(greater_equal<int>(), y)).base(),
             v.end(),
             bind2nd(less<int>(), x)),
  v.end());
```

One statement, and the job is done. Clear and straightforward. No problem. Right?

Well, let’s step back for a moment. Does this strike you as reasonable, maintainable code? “No!” shriek most C++ programmers, fear and loathing in their voices. “Yes!” squeal a few, delight evident in theirs. And therein lies the problem. One programmer’s vision of expressive purity is another programmer’s demonic missive from Hell.

As I see it, there are two causes for concern in the code above. First, it’s a rat’s nest of function calls. To see what I mean, here is the same statement, but with all the function names replaced by f<em>n</em>, each <em>n</em> corresponding to one of the functions:

```cpp
v.f1(f2(f3(v.f4(), v.f5(), f6(f7(), y)).f8(), v.f9(), f6(f10(), x)), v.f9());
```

This looks unnaturally complicated, because I’ve removed the indentation present in the original example, but I think it’s safe to say that any statement involving twelve function calls to ten different functions would be considered excessive by most C++ software developers. Programmers weaned on functional languages such as Scheme might feel differently, however, and my experience has been that the majority of programmers who view the original code without raising an eyebrow have a strong functional programming background. Most C++ programmers lack this background, so unless your colleagues are versed in the ways of deeply nested function calls, code like the `erase` call above is almost sure to confound the next person who is forced to make sense of what you have written.

The second drawback of the code is the significant STL background needed to understand it. It uses the less common `_if` forms of `find` and `remove`, it uses reverse iterators (see [Item 26](./item-26.md)), it converts `reverse_iterator`s to `iterator`s (see [Item 28](./item-28.md)), it uses `bind2nd`, it creates anonymous function objects, and it employs the `erase-remove` idiom (see [Item 32](./item-32.md)). Experienced STL programmers can swallow that combination without difficulty, but far more C++ developers will have their eyes glaze over before they’ve taken so much as a bite. If your colleagues are well-steeped in the ways of the STL, using `erase`, `remove_if`, `find_if`, `base`, and `bind2nd` in a single statement may be fine, but if you want your code to be comprehensible by C++ programmers with a more mainstream background, I encourage you to break it down into more easily digestible chunks.

Here’s one way you could do it. (The comments aren’t just for this book. I’d put them in the code, too.)

```cpp
typedef vector<int>::iterator VecIntIter;

// Initialize rangeBegin to point to the element following the last
// occurrence of a value greater than or equal to y.  If there is no such
// value, initialize rangeBegin to v.begin().  If the last occurrence of the
// value is the last element in v, initialize rangeBegin to v.end().
VecIntIter rangeBegin = find_if(v.rbegin(), v.rend(),
                               bind2nd(greater_equal<int>(), y)).base();

// from rangeBegin to v.end(), erase everything with a value less than x
v.erase(remove_if(rangeBegin, v.end(), bind2nd(less<int>(), x)), v.end());
```

This is still likely to confuse some people, because it relies on an understanding of the `erase-remove` idiom, but between the comments in the code and a good STL reference (e.g., Josuttis’ <em>The C++ Standard Library</em> &#91;3&#93; or SGI’s STL web site &#91;21&#93;), every C++ programmer should be able to figure out what’s going on without too much difficulty.

When transforming the code, it’s important to note that I didn’t abandon algorithms and try to write my own loops. [Item 43](./item-43.md) explains why that’s generally an inferior option, and its arguments apply here. When writing source code, the goal is to come up with code that is meaningful to both compilers and humans and that offers acceptable performance. Algorithms are almost always the best way to achieve that goal. However, [Item 43](./item-43.md) also explains how the increased use of algorithms naturally leads to an increased tendency to nest function calls and to throw in binders and other functor adapters. Look again at the problem specification that opened this Item:

Suppose you have a `vector<int>`, and you’d like to get rid of all the elements in the vector whose value is less than `x` and that occur after the last value at least as big as `y`.

The outline of a solution <em>does</em> spring to mind:

- Finding the last occurrence of a value in a vector calls for some application of `find` or `find_if` with reverse iterators.

- Getting rid of elements calls for either `erase` or the `erase-remove` idiom.

Put those two ideas together, and you get this pseudocode, where “something” indicates a placeholder for code that hasn’t yet been fleshed out:

```cpp
v.erase(remove_if(find_if(v.rbegin(), v.rend(), something).base(),
                  v.end(),
                  something)),
       v.end());
```

Once you’ve got that, figuring out the `something`s isn’t terribly difficult, and the next thing you know, you have the code in the original example. That’s why this kind of statement is often known as “write-only” code. As you write the code, it seems straightforward, because it’s a natural outgrowth of some basic ideas (e.g., the `erase-remove` idiom plus the notion of using `find` with reverse iterators). <em>Readers</em>, however, have great difficulty in decomposing the final product back into the ideas on which it is based. That’s the calling card of write-only code: it’s easy to write, but it’s hard to read and understand.

Whether code is write-only depends on who’s reading it. As I noted, some C++ programmers think nothing of the code in this Item. If that’s typical in the environment in which you work and you expect it to be typical in the future, feel free to unleash your most advanced STL programming inclinations. However, if your colleagues are less comfortable with a functional programming style and are less experienced with the STL, scale back your ambitions and write something more along the lines of the two-statement alternative I showed earlier.

It’s a software engineering truism that code is read more often than it is written. Equally well established is that software spends far more time in maintenance than it does in development. Software that cannot be read and understood cannot be maintained, and software that cannot be maintained is hardly worth having. The more you work with the STL, the more comfortable you’ll become with it, and the more you’ll feel the pull to nest function calls and create function objects on the fly. There’s nothing wrong with that, but always bear in mind that the code you write today will be read by somebody — possibly you — someday in the future. Prepare for that day.

Use the STL, yes. Use it well. Use it effectively. But avoid producing write-only code. In the long run, such code is anything <em>but</em> effective.
