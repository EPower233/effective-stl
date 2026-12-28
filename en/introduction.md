# Introduction

You’re already familiar with the STL. You know how to create containers, iterate over their contents, add and remove elements, and apply common algorithms, such as `find` and `sort`. But you’re not satisfied. You can’t shake the sensation that the STL offers more than you’re taking advantage of. Tasks that should be simple aren’t. Operations that should be straightforward leak resources or behave erratically. Procedures that should be efficient demand more time or memory than you’re willing to give them. Yes, you know how to use the STL, but you’re not sure you’re using it <em>effectively</em>.

I wrote this book for you.

In <em>Effective STL</em>, I explain how to combine STL components to take full advantage of the library’s design. Such information allows you to develop simple, straightforward solutions to simple, straightforward problems, and it also helps you design elegant approaches to more complicated problems. I describe common STL usage errors, and I show you how to avoid them. That helps you dodge resource leaks, code that won’t port, and behavior that is undefined. I discuss ways to optimize your code, so you can make the STL perform like the fast, sleek machine it is intended to be.

The information in this book will make you a better STL programmer. It will make you a more productive programmer. And it will make you a happier programmer. Using the STL is fun, but using it effectively is outrageous fun, the kind of fun where they have to drag you away from the keyboard, because you just can’t believe the good time you’re having. Even a cursory glance at the STL reveals that it is a wondrously cool library, but the coolness runs broader and deeper than you probably imagine. One of my primary goals in this book is to convey to you just how amazing the library is, because in the nearly 30 years I’ve been programming, I’ve never seen anything like the STL. You probably haven’t either.

## Defining, Using, and Extending the STL

There is no official definition of “the STL,” and different people mean different things when they use the term. In this book, “the STL” means the parts of C++’s Standard Library that work with iterators. That includes the standard containers (including `string`), parts of the iostream library, function objects, and algorithms. It excludes the standard container adapters (`stack`, `queue`, and `priority_queue`) as well as the containers `bitset` and `valarray`, because they lack iterator support. It doesn’t include arrays, either. True, arrays support iterators in the form of pointers, but arrays are part of the C++ <em>language</em>, not the library.

Technically, my definition of the STL excludes extensions of the standard C++ library, notably hashed containers, singly linked lists, ropes, and a variety of nonstandard function objects. Even so, an effective STL programmer needs to be aware of such extensions, so I mention them where it’s appropriate. Indeed, [Item 25](./item-25.md) is devoted to an overview of nonstandard hashed containers. They’re not in the STL now, but something similar to them is almost certain to make it into the next version of the standard C++ library, and there’s value in glimpsing the future.

One of the reasons for the existence of STL extensions is that the STL is a library designed to be extended. In this book, however, I focus on <em>using</em> the STL, not on adding new components to it. You’ll find, for example, that I have little to say about writing your own algorithms, and I offer no guidance at all on writing new containers and iterators. I believe that it’s important to master what the STL already provides before you embark on increasing its capabilities, so that’s what I focus on in <em>Effective STL</em>. When you decide to create your own STLesque components, you’ll find advice on how to do it in books like Josuttis’ <em>The C++ Standard Library</em> &#91;3&#93; and Austern’s <em>Generic Programming and the STL</em> &#91;4&#93;. One aspect of STL extension I <em>do</em> discuss in this book is writing your own function objects. You can’t use the STL effectively without knowing how to do that, so I’ve devoted an entire chapter to the topic (Chapter 6).

## Citations

The references to the books by Josuttis and Austern in the preceding paragraph demonstrate how I handle bibliographic citations. In general, I try to mention enough of a cited work to identify it for people who are already familiar with it. If you already know about these authors’ books, for example, you don’t have to turn to the Bibliography to find out that &#91;3&#93; and &#91;4&#93; refer to books you already know. If you’re not familiar with a publication, of course, the Bibliography (which begins on page 225) gives you a full citation.

I cite three works often enough that I generally leave off the citation number. The first of these is the International Standard for C++ &#91;5&#93;, which I usually refer to as simply “the Standard.” The other two are my earlier books on C++, <em>Effective C++</em> &#91;1&#93; and <em>More Effective C++</em> &#91;2&#93;.

## The STL and Standards

I refer to the C++ Standard frequently, because <em>Effective STL</em> focuses on portable, standard-conformant C++. In theory, everything I show in this book will work with every C++ implementation. In practice, that isn’t true. Shortcomings in compiler and STL implementations conspire to prevent some valid code from compiling or from behaving the way it’s supposed to. Where that is commonly the case, I describe the problems, and I explain how you can work around them.

Sometimes, the easiest workaround is to use a different STL implementation. Appendix B gives an example of when this is the case. In fact, the more you work with the STL, the more important it becomes to distinguish between your <em>compilers</em> and your <em>library implementations</em>. When programmers run into difficulties trying to get legitimate code to compile, it’s customary for them to blame their compilers, but with the STL, compilers can be fine, while STL implementations are faulty. To emphasize the fact that you are dependent on both your compilers and your library implementations, I refer to your <em>STL platforms</em>. An STL platform is the combination of a particular compiler and a particular STL implementation. In this book, if I mention a compiler problem, you can be sure that I mean it’s the compiler that’s the culprit. However, if I refer to a problem with your STL platform, you should interpret that as “maybe a compiler bug, maybe a library bug, possibly both.”

I generally refer to your “compilers” — <em>plural</em>. That’s an outgrowth of my longstanding belief that you improve the quality (especially the portability) of your code if you ensure that it works with more than one compiler. Furthermore, using multiple compilers generally makes it easier to unravel the Gordian nature of error messages arising from improper use of the STL. ([Item 49](./item-49.md) is devoted to approaches to decoding such messages.)

Another aspect of my emphasis on standard-conforming code is my concern that you avoid constructs with undefined behavior. Such constructs may do anything at runtime. Unfortunately, this means they may do precisely what you want them to, and that can lead to a false sense of security. Too many programmers assume that undefined behavior always leads to an obvious problem, e.g., a segmentation fault or other catastrophic failure. The results of undefined behavior can actually be much more subtle, e.g., corruption of rarely-referenced data. They can also vary across program runs. I find that a good working definition of undefined behavior is “works for me, works for you, works during development and QA, but blows up in your most important customer’s face.” It’s important to avoid undefined behavior, so I point out common situations where it can arise. You should train yourself to be alert for such situations.

## Reference Counting

It’s close to impossible to discuss the STL without mentioning reference counting. As you’ll see in Items 7 and 33, designs based on containers of pointers almost invariably lead to reference counting. In addition, many `string` implementations are internally reference counted, and, as [Item 15](./item-15.md) explains, this may be an implementation detail you can’t afford to ignore. In this book, I assume that you are familiar with the basics of reference counting. If you’re not, most intermediate and advanced C++ texts cover the topic. In <em>More Effective C++</em>, for example, the relevant material is in Items 28 and 29. If you don’t know what reference counting is and you have no inclination to learn, don’t worry. You’ll get through this book just fine, though there may be a few sentences here and there that won’t make as much sense as they otherwise would.

## `string` and `wstring`

Whatever I say about `string` applies equally well to its wide-character counterpart, `wstring`. Similarly, any time I refer to the relationship between `string` and `char` or `char*`, the same is true of the relationship between `wstring` and `wchar_t` or `wchar_t*`. In other words, just because I don’t explicitly mention wide-character strings in this book, don’t assume that the STL fails to support them. It supports them as well as `char`-based strings. It has to. Both `string` and `wstring` are instantiations of the same template, `basic_string`.

## Terms, Terms, Terms

This is not an introductory book on the STL, so I assume you know the fundamentals. Still, the following terms are sufficiently important that I feel compelled to review them:

- `vector`, `string`, `deque`, and `list` are known as the <em>standard sequence containers</em>. The <em>standard associative containers</em> are `set`, `multiset`, `map`, and `multimap`.

- Iterators are divided into five categories, based on the operations they support. Very briefly, <em>input iterators</em> are read-only iterators where each iterated location may be read only once. <em>Output iterators</em> are write-only iterators where each iterated location may be written only once. Input and output iterators are modeled on reading and writing input and output streams (e.g., files). It’s thus unsurprising that the most common manifestations of input and output iterators are `istream_iterator`s and `ostream_iterator`s, respectively.

<em>Forward iterators</em> have the capabilities of both input and output iterators, but they can read or write a single location repeatedly. They don’t support `operator--`, so they can move only forward with any degree of efficiency. All standard STL containers support iterators that are more powerful than forward iterators, but, as you’ll see in [Item 25](./item-25.md), one design for hashed containers yields forward iterators. Containers for singly linked lists (considered in [Item 50](./item-50.md)) also offer forward iterators.

<em>Bidirectional iterators</em> are just like forward iterators, except they can go backward as easily as they go forward. The standard associative containers all offer bidirectional iterators. So does `list`.

<em>Random access iterators</em> do everything bidirectional iterators do, but they also offer “iterator arithmetic,” i.e., the ability to jump forward or backward in a single step. `vector`, `string`, and `deque` each provide random access iterators. Pointers into arrays act as random access iterators for the arrays.

- Any class that overloads the function call operator (i.e., `operator()`) is a <em>functor class</em>. Objects created from such classes are known as <em>function objects</em> or <em>functors</em>. Most places in the STL that work with function objects work equally well with real functions, so I often use the term “function objects” to mean both C++ functions as well as true function objects.

- The functions `bind1st` and `bind2nd` are known as <em>binders</em>.

A revolutionary aspect of the STL is its complexity guarantees. These guarantees bound the amount of work any STL operation is allowed to perform. This is wonderful, because it can help you determine the relative efficiency of different approaches to the same problem, regardless of the STL platform you’re using. Unfortunately, the terminology behind the complexity guarantees can be confusing if you haven’t been formally introduced to the jargon of computer science. Here’s a quick primer on the complexity terms I use in this book. Each refers to how long it takes to do something as a function of <em>n</em>, the number of elements in a container or range.

- An operation that runs in <em>constant time</em> has performance that is unaffected by changes in <em>n</em>. For example, inserting an element into a `list` is a constant-time operation. Regardless of whether the list has one element or one million, the insertion takes about the same amount of time.

Don’t take the term “constant time” too literally. It doesn’t mean that the amount of time it takes to do something is literally constant, it just means that it’s unaffected by <em>n</em>. For example, two STL platforms might take dramatically different amounts of time to perform the same “constant-time” operation. This could happen if one library has a much more sophisticated implementation than another or if one compiler performs substantially more aggressive optimization.

A variant of constant time complexity is <em>amortized constant time</em>. Operations that run in amortized constant time are usually constant-time operations, but occasionally they take time that depends on <em>n</em>. Amortized constant time operations <em>typically</em> run in constant time.

- An operation that runs in <em>logarithmic time</em> needs more time to run as <em>n</em> gets larger, but the time it requires grows at a rate proportional to the logarithm of <em>n</em>. For example, an operation on a million items would be expected to take only about three times as long as on a hundred items, because $\log n^3 = 3 \log n$. Most search operations on associative containers (e.g., `set::find`) are logarithmic-time operations.

- The time needed to perform an operation that runs in <em>linear time</em> increases at a rate proportional to increases in <em>n</em>. The standard algorithm `count` runs in linear time, because it has to look at every element of the range it’s given. If the range triples in size, it has to do three times as much work, and we’d expect it to take about three times as long to do it.

As a general rule, a constant-time operation runs faster than one requiring logarithmic time, and a logarithmic-time operation runs faster than one whose performance is linear. This is always true when <em>n</em> gets big enough, but for relatively small values of <em>n</em>, it’s sometimes possible for an operation with a worse theoretical complexity to outperform an operation with a better theoretical complexity. If you’d like to know more about STL complexity guarantees, turn to Josuttis’ <em>The C++ Standard Library</em> &#91;3&#93;.

As a final note on terminology, recall that each element in a `map` or `multimap` has two components. I generally call the first component the <em>key</em> and the second component the <em>value</em>. Given

```cpp
map<string, double> m;
```

for example, the `string` is the key and the `double` is the value.

## Code Examples

This book is filled with example code, and I explain each example when I introduce it. Still, it’s worth knowing a few things in advance.

You can see from the `map` example above that I routinely omit `#include`s and ignore the fact that STL components are in namespace `std`. When defining the map `m`, I could have written this,

```cpp
#include <map>
#include <string>

using std::map;
using std::string;

map<string, double> m;
```

but I prefer to save us both the noise.

When I declare a formal type parameter for a template, I use `typename` instead of `class`. That is, instead of writing this,

```cpp
template<class T>
class Widget { ... };
```

I write this:

```cpp
template<typename T>
class Widget { ... };
```

In this context, `class` and `typename` mean exactly the same thing, but I find that `typename` more clearly expresses what I usually want to say: that <em>any</em> type will do; `T` need not be a class. If you prefer to use `class` to declare type parameters, go right ahead. Whether to use `typename` or `class` in this context is purely a matter of style.

It is not a matter of style in a different context. To avoid potential parsing ambiguities (the details of which I’ll spare you), you are required to use `typename` to precede type names that are dependent on formal type parameters. Such types are known as <em>dependent types</em>, and an example will help clarify what I’m talking about. Suppose you’d like to write a template for a function that, given an STL container, returns whether the last element in the container is greater than the first element. Here’s one way to do it:

```cpp
template<typename C>
bool lastGreaterThanFirst(const C& container)
{
  if (container.empty()) return false;

  typename C::const_iterator begin(container.begin());
  typename C::const_iterator end(container.end());

  return *--end > *begin;
}
```

In this example, the local variables `begin` and `end` are of type `C::const_iterator`. `const_iterator` is a type that is dependent on the formal type parameter `C`. Because `C::const_iterator` is a dependent type, you are required to precede it with the word `typename`. (Some compilers incorrectly accept the code without the `typename`s, but such code isn’t portable.)

I hope you’ve noticed my use of color in the examples above. It’s there to focus your attention on parts of the code that are particularly important. Often, I highlight the differences between related examples, such as when I showed the two possible ways to declare the parameter `T` in the `Widget` example. This use of color to call out especially noteworthy parts of examples carries over to diagrams, too. For instance, this diagram from [Item 5](./item-05.md) uses color to identify the two pointers that are affected when a new element is inserted into a `list`:

<div id="fig-en-introduction-p682-1" class="book-figure">

![next · prev · data · Node being · inserted · Additional · nodes will be · inserted here](/figures/effective-stl/en/p682-1.svg)

</div>

I also use color for chapter numbers, but such use is purely gratuitous. This being my first two-color book, I hope you’ll forgive me a little chromatic exuberance.

Two of my favorite parameter names are `lhs` and `rhs`. They stand for “left-hand side” and “right-hand side,” respectively, and I find them especially useful when declaring operators. Here’s an example from [Item 19](./item-19.md):

```cpp
class Widget { ... };

bool operator==(const Widget& lhs, const Widget& rhs);
```

When this function is called in a context like this,

```cpp
if (x == y) ...                        // assume x and y are Widgets
```

`x`, which is on the left-hand side of the “`==`”, is known as `lhs` inside `operator==`, and `y` is known as `rhs`.

As for the class name `Widget`, that has nothing to do with GUIs or toolkits. It’s just the name I use for “some class that does something.” Sometimes, as on page 7, `Widget` is a class template instead of a class. In such cases, you may find that I still refer to `Widget` as a class, even though it’s really a template. Such sloppiness about the difference between classes and class templates, structs and struct templates, and functions and function templates hurts no one as long as there is no ambiguity about what is being discussed. In cases where it could be confusing, I do distinguish between templates and the classes, structs, and functions they generate.

## Efficiency Items

I considered including a chapter on efficiency in <em>Effective STL</em>, but I ultimately decided that the current organization was preferable. Still, a number of Items focus on minimizing space and runtime demands. For your performance-enhancing convenience, here is the table of contents for the virtual chapter on efficiency:

[Item 4](./item-04.md): Call `empty` instead of checking `size()` against zero. 23

[Item 5](./item-05.md): Prefer range member functions to their single-element counterparts. 24

[Item 14](./item-14.md): Use `reserve` to avoid unnecessary reallocations. 66

[Item 15](./item-15.md): Be aware of variations in `string` implementations. 68

[Item 23](./item-23.md): Consider replacing associative containers with sorted `vector`s. 100

[Item 24](./item-24.md): Choose carefully between `map::operator[]` and `map::insert` when efficiency is important. 106

[Item 25](./item-25.md): Familiarize yourself with the nonstandard hashed containers. 111

[Item 29](./item-29.md): Consider `istreambuf_iterator`s for character-by-character input. 126

[Item 31](./item-31.md): Know your sorting options. 133

[Item 44](./item-44.md): Prefer member functions to algorithms with the same names. 190

[Item 46](./item-46.md): Consider function objects instead of functions as algorithm parameters. 201

## The Guidelines in Effective STL

The guidelines that make up the 50 Items in this book are based on the insights and advice of the world’s most experienced STL programmers. These guidelines summarize things you should almost always do — or almost always avoid doing — to get the most out of the Standard Template Library. At the same time, they’re just guidelines. Under some conditions, it makes sense to violate them. For example, the title of [Item 7](./item-07.md) tells you to invoke `delete` on `new`ed pointers in a container before the container is destroyed, but the text of that Item makes clear that this applies only when the objects pointed to by those pointers should go away when the container does. This is often the case, but it’s not universally true. Similarly, the title of [Item 35](./item-35.md) beseeches you to use STL algorithms to perform simple case-insensitive string comparisons, but the text of the Item points out that in some cases, you’ll be better off using a function that’s not only outside the STL, it’s not even part of standard C++!

Only you know enough about the software you’re writing, the environment in which it will run, and the context in which it’s being created to determine whether it’s reasonable to violate the guidelines I present. Most of the time, it won’t be, and the discussions that accompany each Item explain why. In a few cases, it will. Slavish devotion to the guidelines isn’t appropriate, but neither is cavalier disregard. Before venturing off on your own, you should make sure you have a good reason.
