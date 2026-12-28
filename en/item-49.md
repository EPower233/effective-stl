# Item 49: Learn to decipher STL-related compiler diagnostics.

It’s perfectly legal to define a `vector` with a particular size,

```cpp
vector<int> v(10);           // create a vector of size 10
```

and `string`s act a lot like `vector`s, so you might expect to be able to do this:

```cpp
string s(10);                 // attempt to create a string of size 10
```

This won’t compile. There is no `string` constructor taking an `int` argument. One of my STL platforms tells me that like this:

```cpp
example.cpp(20) : error C2664: '__thiscall std::basic_string<char,struct
std::char_traits<char>,class std::allocator<char>
>::std::basic_string<char,struct std::char_traits<char>,class
std::allocator<char> >(const class std::allocator<char> &)' : cannot convert
parameter 1 from 'const int' to 'const class std::allocator<char> &'

Reason: cannot convert from 'const int' to 'const class std::allocator<char>'

No constructor could take the source type, or constructor overload
resolution was ambiguous
```

Isn’t that wonderful? The first part of the message looks as if a cat walked across the keyboard, the second part mysteriously refers to an allocator never mentioned in the source code, and the third part says the constructor call is bad. The third part is accurate, of course, but let’s first focus our attention on the result of the purported feline stroll, because it’s representative of diagnostics you’ll frequently see when using `string`s.

`string` isn’t a class, it’s a `typedef`. In particular, it’s a typedef for this:

```cpp
basic_string<char, char_traits<char>, allocator<char> >
```

That’s because the C++ notion of a string has been generalized to mean sequences of arbitrary character types with arbitrary character characteristics (“traits”) and stored in memory allocated by arbitrary allocators. All `string`-like objects in C++ are really instantiations of the template `basic_string`, and that’s why most compilers refer to the type `basic_string` when they issue diagnostics about programs making erroneous use of `string`s. (A few compilers are kind enough to use the name `string` in diagnostics, but most aren’t.) Often, such diagnostics will explicitly note that `basic_string` (and the attendant helper templates `char_traits` and `allocator`) are in the `std` namespace, so it’s not uncommon to see errors involving `string`s yield diagnostics that mention this type:

```cpp
std::basic_string<char, std::char_traits<char>, std::allocator<char> >
```

This is quite close to what’s used in the compiler diagnostic above, but different compilers use variations on the theme. Another STL platform I use refers to `string`s this way,

```cpp
basic_string<char,string_char_traits<char>,__default_alloc_template<false,0> >
```

The names `string_char_traits` and `__default_alloc_template` are nonstandard, but that’s life. Some STL implementations deviate from the standard. If you don’t like the deviations in your current STL implementation, consider replacing it with a different one. [Item 50](./item-50.md) gives examples of places you can go for alternative implementations.

Regardless of how a compiler diagnostic refers to the `string` type, the technique for reducing the diagnostic to something meaningful is the same: globally replace the `basic_string` gobbledegook with the text “`string`”. If you’re using a command-line compiler, it’s usually easy to do this with a program like `sed` or a scripting language like `perl`, `python`, or `ruby`. (You’ll find an example of such a script in Zolman’s article, “An STL Error Message Decryptor for Visual C++” &#91;26&#93;.) In the case of the diagnostic above, we globally replace

```cpp
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> >
```

with `string` and we end up with this:

```cpp
example.cpp(20) : error C2664: '__thiscall string::string(const class
std::allocator<char> &)' : cannot convert parameter 1 from 'const int' to
'const class std::allocator<char> &'
```

This makes clear (or at least clearer) that the problem is in the type of the parameter passed to the `string` constructor, and even though the mysterious reference to `allocator<char>` remains, it should be easy to look up the constructor forms for `string` to see that none exists taking only a size.

By the way, the reason for the mysterious reference to an allocator is that each standard container has a constructor taking only an allocator. In the case of `string`, it’s one of three constructors that can be called with one argument, but for some reason, this compiler figures that the one taking an allocator is the one you’re trying to call. The compiler figures wrong, and the diagnostic is misleading. Oh well.

As for the constructor taking only an allocator, please don’t use it. That constructor makes it easy to end up with containers of the same type but with inequivalent allocators. In general, that’s bad. Very bad. To find out why, turn to [Item 11](./item-11.md).

Now let’s tackle a more challenging diagnostic. Suppose you’re implementing an email program that allows users to refer to people by nicknames instead of by email addresses. For example, such a program would make it possible to use “The Big Cheese” as a synonym for the email address of the President of the United States (which happens to be `president@whitehouse.gov`). Such a program might use a map from nicknames to email addresses, and it might offer a member function `showEmailAddress` that displays the email address associated with a given nickname:

```cpp
class NiftyEmailProgram {
private:
  typedef map<string, string> NicknameMap;

  NicknameMap nicknames;         // map from nicknames to
                                 // email addresses
public:
  ...
  void showEmailAddress(const string& nickname) const;
};
```

Inside `showEmailAddress`, you’ll need to find the map entry associated with a particular nickname, so you might write this:

```cpp
void NiftyEmailProgram::showEmailAddress(const string& nickname) const
{
  ...
  NicknameMap::iterator i = nicknames.find(nickname);
  if (i != nicknames.end()) ...
  ...
}
```

Compilers don’t like this, and with good reason, but the reason isn’t obvious. To help you figure it out, here’s what one STL platform helpfully emits:

```cpp
example.cpp(17) : error C2440: 'initializing' : cannot convert from 'class std::_Tree<class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> >,struct
std::pair<class std::basic_string<char,struct std::char_traits<char>,class
std::allocator<char> > const ,class std::basic_string<char,struct
std::char_traits<char>,class std::allocator<char> > >,struct std::map<class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> >,class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> >,struct
std::less<class std::basic_string<char,struct std::char_traits<char>,class
std::allocator<char> > >,class std::allocator<class std::basic_string<char,struct
std::char_traits<char>,class std::allocator<char> > > >::_Kfn,struct std::less<class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> > >,class
std::allocator<class std::basic_string<char,struct std::char_traits<char>,class
std::allocator<char> > > >::const_iterator' to 'class std::_Tree<class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> >,struct
std::pair<class std::basic_string<char,struct std::char_traits<char>,class
std::allocator<char> > const ,class std::basic_string<char,struct
std::char_traits<char>,class std::allocator<char> > >,struct std::map<class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> >,class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> >,struct
std::less<class std::basic_string<char,struct std::char_traits<char>,class
std::allocator<char> > >,class std::allocator<class std::basic_string<char,struct
std::char_traits<char>,class std::allocator<char> > > >::_Kfn,struct std::less<class
std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> > >,class
std::allocator<class std::basic_string<char,struct std::char_traits<char>,class
std::allocator<char> > > >::iterator'
No constructor could take the source type, or constructor overload resolution was
ambiguous
```

At 2095 characters long, this message looks fairly gruesome, but I’ve seen worse. One of my favorite STL platforms produces a diagnostic of 4812 characters for this example. As you might guess, features other than its error messages are what have engendered my fondness for it.

Let’s reduce this mess to something manageable. We begin with the replacement of the `basic_string` gibberish with `string`. That yields this:

```cpp
example.cpp(17) : error C2440: 'initializing' : cannot convert from 'class
std::_Tree<class string,struct std::pair<class string const ,class string
>,struct std::map<class string,class string,struct std::less<class string
>,class std::allocator<class string > >::_Kfn,struct std::less<class string
>,class std::allocator<class string > >::const_iterator' to 'class
std::_Tree<class string,struct std::pair<class string const ,class string
>,struct std::map<class string,class string,struct std::less<class string
>,class std::allocator<class string > >::_Kfn,struct std::less<class string
>,class std::allocator<class string > >::iterator'

No constructor could take the source type, or constructor overload
resolution was ambiguous
```

Much better. Now a svelte 745 characters long, we can start to actually look at the message. One of the things that is likely to catch our eye is the mention of the template `std::_Tree`. The Standard says nothing about a template called `_Tree`, but the leading underscore in the name followed by a capital letter jogs our memory that such names are reserved for implementers. This is an internal template used to implement some part of the STL.

In fact, almost all STL implementations use some kind of underlying template to implement the standard associative containers (`set`, `multiset`, `map`, and `multimap`). In the same way that source code using `string` typically leads to diagnostics mentioning `basic_string`, source code using a standard associative container often leads to diagnostics mentioning some underlying tree template. In this case, it’s called `_Tree`, but other implementations I know use `__tree` or `__rb_tree`, the latter reflecting the use of red-black trees, the most common type of balanced tree used in STL implementations.

Setting `_Tree` aside for a moment, the message above mentions a type we should recognize: `std::map<class string,class string,struct std::less<class string >,class std::allocator<class string > >.` This is precisely the type of `map` we are using, except that the comparison and allocator types (which we chose not to specify when we defined the map) are shown. The error message will be easier to understand if we replace that type with our typedef for it, `NicknameMap`. That leads to this:

```cpp
example.cpp(17) : error C2440: 'initializing' : cannot convert from 'class
std::_Tree<class string,struct std::pair<class string const ,class string
>,struct NicknameMap::_Kfn,struct std::less<class string >,class
std::allocator<class string > >::const_iterator' to 'class std::_Tree<class
string,struct std::pair<class string const ,class string >,struct
NicknameMap::_Kfn,struct std::less<class string >,class std::allocator<class
string > >::iterator'

No constructor could take the source type, or constructor overload
resolution was ambiguous
```

This message is shorter, but not much clearer. We need to do something with `_Tree`. Because `_Tree` is an implementation-specific template, the only way to know the meaning of its template parameters is to read the source code, and there’s no reason to go rummaging through implementation-specific source code if we don’t have to. Let’s try simply replacing all the stuff passed to `_Tree` with `SOMETHING` to see what we get. This is the result:

```cpp
example.cpp(17) : error C2440: 'initializing' : cannot convert from 'class
std::_Tree<SOMETHING>::const_iterator' to 'class
std::_Tree<SOMETHING>::iterator'

No constructor could take the source type, or constructor overload
resolution was ambiguous
```

<em>This</em> is something we can work with. The compiler is complaining that we’re trying to convert some kind of `const_iterator` into an `iterator`, a clear violation of `const` correctness. Let’s look again at the offending code, where I’ve highlighted the line raising the compiler’s ire:

```cpp
class NiftyEmailProgram {
private:
  typedef map<string, string> NicknameMap;

  NicknameMap nicknames;

public:
  ...
  void showEmailAddress(const string& nickname) const;
};

void NiftyEmailProgram::showEmailAddress(const string& nickname) const
{
  ...
  NicknameMap::iterator i = nicknames.find(nickname);
  if (i != nicknames.end()) ...
  ...
}
```

The only interpretation that makes any sense is that we’re trying to initialize `i` (which is an `iterator`) with a `const_iterator` returned from `map::find`. That seems odd, because we’re calling `find` on `nicknames`, and `nicknames` is a non-`const` object. `find` should thus return a non-`const` iterator.

Look again. Yes, `nicknames` is declared as a non-`const` `map`, but `showEmailAddress` is a `const` member function, and inside a `const` member function, all non-static data members of the class become `const`! Inside `showEmailAddress`, `nicknames` <em>is</em> a `const` `map`. Suddenly the error message makes sense. We’re trying to generate an `iterator` into a map we’ve promised not to modify. To fix the problem, we must either make `i` a `const_iterator` or we must make `showEmailAddress` a non-`const` member function. Both solutions are probably less challenging than ferreting out the meaning of the error message.

In this Item, I’ve shown textual substitutions to reduce the complexity of error messages, but once you’ve practiced a little, you’ll be able to perform the substitutions in your head most of the time. I’m no musician (I have trouble turning on the radio), but I’m told that good musicians can sight-read several bars at a glance; they don’t need to look at individual notes. Experienced STL programmers develop a similar skill. They can internally translate things like `std::basic_string<char,struct std::char_traits<char>,class std::allocator<char> >` into `string` without thinking about it. You, too, will develop this skill, but until you do, remember that you can almost always reduce compiler diagnostics to something comprehensible by replacing lengthy template-based type names with shorter mnemonics. In many cases, all you have to do is replace typedef expansions with typedef names you’re already using. That’s what we did when we replaced `std::map<class string,class string,struct std::less<class string >,class std::allocator<class string > >` with `NicknameMap`.

Here are a few other hints that should help you make sense of STL-related compiler messages:

- For `vector` and `string`, iterators are sometimes pointers, so compiler diagnostics may refer to pointer types if you’ve made a mistake with an `iterator`. For example, if your source code refers to `vector<double>::iterator`s, compiler messages will sometimes mention `double*` pointers. (A noteworthy exception is when you’re using the STL implementation from STLport and you’re running in debug mode. In that case, `vector` and `string` iterators are definitely not pointers. For more on STLport and its debug mode, turn to [Item 50](./item-50.md).)

- Messages mentioning `back_insert_iterator`, `front_insert_iterator`, or `insert_iterator` almost always mean you’ve made a mistake calling `back_inserter`, `front_inserter`, or `inserter`, respectively. (`back_inserter` returns an object of type `back_insert_iterator`, `front_inserter` returns an object of type `front_insert_iterator`, and `inserter` returns an object of type `insert_iterator`. For information on the use of these inserters, consult [Item 30](./item-30.md).) If you didn’t call these functions, some function you called (directly or indirectly) did.

- Similarly, if you get a message mentioning `binder1st` or `binder2nd`, you’ve probably made a mistake using `bind1st` or `bind2nd`. (`bind1st` returns an object of type `binder1st`, and `bind2nd` returns an object of type `binder2nd`.)

- Output iterators (e.g., `ostream_iterator`s, `ostreambuf_iterator`s (see [Item 29](./item-29.md)), and the iterators returned from `back_inserter`, `front_inserter`, and `inserter`) do their outputting or inserting work inside assignment operators, so if you’ve made a mistake with one of these iterator types, you’re likely to get a message complaining about something inside an assignment operator you’ve never heard of. To see what I mean, try compiling this code:

```cpp
  vector<string*> v;                             // try to print a container
  copy(v.begin(), v.end(),                       // of string* pointers as
        ostream_iterator<string>(cout, "\n"));   // string objects
```

- If you get an error message originating from inside the implementation of an STL algorithm (i.e., the source code giving rise to the error is in `<algorithm>`), there’s probably something wrong with the types you’re trying to use with that algorithm. For example, you may be passing iterators of the wrong category. To see how such usage errors are reported, edify (and amuse!) yourself by feeding this to your compilers:

```cpp
  list<int>::iterator i1, i2;             // pass bidirectional iterators to
  sort(i1, i2);                           // an algorithm requiring random
                                          // access iterators
```

- If you’re using a common STL component like `vector`, `string`, or the `for_each` algorithm, and a compiler says it has no idea what you’re talking about, you’ve probably failed to `#include` a required header file. As [Item 48](./item-48.md) explains, this problem can befall code that has been compiling smoothly for quite some time if you port it to a new platform.
