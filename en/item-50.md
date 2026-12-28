# Item 50: Familiarize yourself with STL-related web sites.

The Internet is rife with STL information. Ask your favorite search engine to look for “STL”, and it’s sure to return hundreds of links, some of which may actually be relevant. For most STL programmers, however, no searching is necessary. The following sites are likely to rise to the top of almost everybody’s most-frequently-used list:

- <strong>The SGI STL site</strong>, `http://www.sgi.com/tech/stl/`.

- <strong>The STLport site</strong>, `http://www.stlport.org/`.

- <strong>The Boost site</strong>, `http://www.boost.org/`.

What follows are brief descriptions of why these sites are worth bookmarking.

## The SGI STL Web Site

SGI’s STL web site tops the list, and for good reason. It offers comprehensive documentation on every component of the STL. For many programmers, this site is their on-line reference manual, regardless of which STL platform they are using. (The reference documentation was put together by Matt Austern, who later extended and polished it for his <em>Generic Programming and the STL</em> &#91;4&#93;.) The material here covers more than just the STL components themselves. <em>Effective STL</em>’s discussion of thread safety in STL containers (see [Item 12](./item-12.md)), for example, is based on the treatment of the topic at the SGI STL web site.

The SGI site offers something else for STL programmers: a freely downloadable implementation of the STL. This implementation has been ported to only a handful of compilers, but the SGI distribution is also the basis for the widely ported STLport distribution, about which I write more in a moment. Furthermore, the SGI implementation of the STL offers a number of nonstandard components that can make STL programming even more powerful, flexible, and fun. Foremost among these are the following:

- The <strong>hashed associative containers</strong> `hash_set`, `hash_multiset`, `hash_map`, and `hash_multimap`. For more information about these containers, turn to [Item 25](./item-25.md).

- A <strong>singly linked list container</strong>, `slist`. This is implemented as you’d imagine, and iterators point to the list nodes you’d expect them to point to. Unfortunately, this makes it expensive to implement the `insert` and `erase` member functions, because both require adjustment of the `next` pointer of the node <em>preceding</em> the node pointed to by the iterator. In a doubly linked list (such as the standard `list` container), this isn’t a problem, but in a singly linked list, going “back” one node is a linear-time operation. For SGI’s `slist`, `insert` and `erase` take linear instead of constant time, a considerable drawback. SGI addresses the problem through the nonstandard (but constant-time) member functions `insert_after` and `erase_after`. Notes SGI,

If you find that `insert_after` and `erase_after` aren't adequate for your needs and that you often need to use `insert` and `erase` in the middle of the list, you should probably use `list` instead of `slist`.

Dinkumware also offers a singly linked list container called `slist`, but it uses a different iterator implementation that preserves the constant-time performance of `insert` and `erase`. For more information on Dinkumware, consult Appendix B.

- A `string`<strong>-like container for very large strings</strong>. The container is called `rope`, because a rope is a heavy-duty string, don’t you see? SGI describes `rope`s this way:

Ropes are a scalable string implementation: they are designed for efficient operations that involve the string as a whole. Operations such as assignment, concatenation, and substring take time that is nearly independent of the length of the string. Unlike C strings, ropes are a reasonable representation for very long strings, such as edit buffers or mail messages.

Under the hood, `rope`s are implemented as trees of reference-counted substrings, and each substring is stored as a `char` array. One interesting aspect of the `rope` interface is that the `begin` and `end` member functions always return `const_iterator`s. This is to discourage clients from performing operations that change individual characters. Such operations are expensive. `rope`s are optimized for actions that involve entire strings (e.g., assignment, concatenation, and taking substrings, as mentioned above); single-character operations perform poorly.

- A variety of <strong>nonstandard function objects and adapters</strong>. The original HP STL implementation included more functor classes than made it into standard C++. Two of the more widely missed by old-time STL hackers are `select1st` and `select2nd`, because they are so useful for working with `map`s and `multimap`s. Given a `pair`, `select1st` returns its first component and `select2nd` returns its second. These nonstandard functor class templates can be used as follows:

```cpp
  map<int, string> m;

  ...

  // write all the map keys to cout
  transform(m.begin(), m.end(),
            ostream_iterator<int>(cout, "\n"),
            select1st<map<int, string>::value_type>());

  // create a vector and copy all the values in the map into it
  vector<string> v;
  transform(m.begin(), m.end(), back_inserter(v),
            select2nd<map<int, string>::value_type>());
```

As you can see, `select1st` and `select2nd` make it easy to use algorithm calls in places where you might otherwise have to write your own loops (see [Item 43](./item-43.md)), but, if you use these functors, the fact that they are nonstandard leaves you open to the charge that you are writing unportable and unmaintainable code (see [Item 47](./item-47.md)). Diehard STL aficionados don’t care. They consider it an injustice that `select1st` and `select2nd` didn’t make it into the Standard in the first place.

Other nonstandard function objects that are part of the SGI implementation include `identity`, `project1st`, `project2nd`, `compose1` and `compose2`. To find out what these do, you’ll have to visit the web site, though you’ll find an example use of `compose2` on page 187 of this book. By now, I hope it’s clear that visiting the SGI web site will certainly be rewarding.

SGI’s library implementation goes beyond the STL. Their goal is the development of a complete implementation of the standard C++ library, except for the parts inherited from C. (SGI assumes you already have a standard C library at your disposal.) As a result, another noteworthy download available from SGI is an implementation of the C++ iostreams library. As you might expect, this implementation integrates well with SGI’s implementation of the STL, but it also features performance that’s superior to that of many iostream implementations that ship with C++ compilers.

## The STLport Web Site

STLport’s primary selling point is that it offers a modified version of SGI’s STL implementation (including iostreams, etc.) that’s been ported to more than 20 compilers. Like SGI’s library, STLport’s is available for free download. If you’re writing code that has to work on multiple platforms, you may be able to save yourself a wheelbarrow of grief by standardizing on the STLport implementation and using it with all your compilers.

Most of STLport’s modifications to SGI’s code base focus on improved portability, but STLport’s STL is also the only implementation I know that offers a “debug mode” to help detect improper use of the STL — uses that compile but lead to undefined runtime behavior. For example, [Item 30](./item-30.md) uses this example in its discussion of the common mistake of writing beyond the end of a container:

```cpp
int transmogrify(int x);                      // this function produces
                                              // some new value from x

vector<int> values;

...                                           // put data into values

vector<int> results;
transform(values.begin(), values.end(),       // this will attempt to
          results.end(),                      // write beyond the
          transmogrify);                      // end of results!
```

This will compile, but when run, it yields undefined results. If you’re lucky, something horrible will happen inside the call to `transform`, and debugging the problem will be relatively straightforward. If you’re not lucky, the call to `transform` will trash data somewhere in your address space, but you won’t discover that until later. At that point, determining the cause of the memory corruption will be — shall we say? — <em>challenging</em>.

STLport’s debug mode all but eliminates the challenge. When the above call to `transform` is executed, the following message is generated (assuming STLport is installed in the directory `C:\STLport`):

```cpp
C:\STLport\stlport\stl\debug\_iterator.h:265 STL assertion failure :
_Dereferenceable(*this)
```

The program then stops, because STLport debug mode calls `abort` if it encounters a usage error. If you’d prefer to have an exception thrown instead, you can configure STLport to do things your way.

Admittedly, the above error message isn’t as clear as it might be, and it’s unfortunate that the reported file and line correspond to the location of the internal STL assertion instead of the line calling `transform`, but this is still a lot better than running past the call to `transform`, then trying to figure out why your data structures are corrupt. With STLport’s debug mode, all you need to do is fire up your debugger and walk the call stack back into the code you wrote, then determine what you did wrong. Finding the offending source line is generally not a problem.

STLport’s debug mode detects a variety of common errors, including passing invalid ranges to algorithms, attempting to read from an empty container, using an iterator from one container as the argument to a second container’s member function, etc. It accomplishes this magic by having iterators and their containers track one another. Given two iterators, it’s thus possible to check to see if they come from the same container, and when a container is modified, it’s possible to invalidate the appropriate set of iterators.

Because STLport uses special iterator implementations in debug mode, iterators for `vector` and `string` are class objects instead of raw pointers. Hence, using STLport and compiling in debug mode is a good way to make sure that nobody is getting sloppy about the difference between pointers and iterators for these container types. That alone may be reason enough to give STLport’s debug mode a try.

## The Boost Web Site

In 1997, when the closing bell rang on the process that led to the International Standard for C++, some people were disappointed that library features they’d advocated hadn’t made the cut. Some of these people were members of the Committee itself, so they set out to lay the foundation for additions to the standard library during the second round of standardization. The result is Boost, a web site whose mission is to “provide free, peer-reviewed, C++ libraries. The emphasis is on portable libraries which work well with the C++ Standard Library.” Behind the mission is a motive:

To the extent a library becomes “existing practice”, the likelihood increases that someone will propose it for future standardization. Submitting a library to Boost.org is one way to establish existing practice... .

In other words, Boost offers itself as a vetting mechanism to help separate the sheep from the goats when it comes to potential additions to the standard C++ library. This is a worthy service, and we should all be grateful.

Another reason to be grateful is the collection of libraries you’ll find at Boost. I won’t attempt to describe them all here, not least because new ones will doubtless have been added by the time you read these words. For STL users, however, two kinds of libraries are particularly relevant. The first is the smart pointer library featuring `shared_ptr`, the template for reference-counted smart pointers that, unlike the standard library’s `auto_ptr`, may safely be stored in STL containers (see [Item 8](./item-08.md)). Boost’s smart pointer library also offers `shared_array`, a reference-counted smart pointer for dynamically allocated arrays, but [Item 13](./item-13.md) argues that dynamically allocated arrays are inferior to `vector`s and `string`s, and I hope you find its argument persuasive.

Boost’s second attraction for STL fans is its bevy of STL-related function objects and associated facilities. These libraries comprise a fundamental redesign and reimplementation of the ideas behind STL function objects and adapters, and the results eliminate a host of restrictions that artificially limit the utility of the standard functors. As an example of such a restriction, you’ll find that if you try to use `bind2nd` with `mem_fun` or `mem_fun_ref` (see [Item 41](./item-41.md)) to bind an object to a member function’s parameter and that member function takes its parameter by reference, your code is unlikely to compile. You’ll find the same if you try to use `not1` or `not2` with `ptr_fun` and a function declaring a by-reference parameter. The cause in both cases is that during template instantiation, most STL platforms generate a reference to a reference, and references to references are not legal in C++. (The Standardization Committee is mulling over a change in the Standard to address this matter.) Here’s an example of what has become known as “the reference-to-reference problem:”

```cpp
class Widget {
public:
  ...
  int readStream(istream& stream);               // readStream takes
  ...                                            // its parameter by
};                                               // reference

vector<Widget*> vw;

...
for_each(                                        // most STL platforms
  vw.begin(), vw.end(),                          // try to generate a
  bind2nd(mem_fun(&Widget::readStream), cin)     // reference to a
);                                               // reference in this
                                                 // call; such code
                                                 // won't compile
```

Boost’s function objects avoid this and other issues, plus they expand the expressiveness of function objects considerably.

If you’re intrigued by the potential of STL function objects and you want to explore it further, hurry over to Boost right away. If you abhor function objects and think they exist only to pacify a vocal minority of Lisp apologists turned C++ programmers, hurry over to Boost anyway. Boost’s function object libraries are important, but they make up only a small part of what you’ll find at the site.
