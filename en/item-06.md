# Item 6: Be alert for C++’s most vexing parse.

Suppose you have a file of `int`s and you’d like to copy those ints into a `list`. This seems like a reasonable way to do it:

```cpp
ifstream dataFile("ints.dat");

list<int> data(istream_iterator<int>(dataFile),  // warning! this doesn't do
              istream_iterator<int>());          // what you think it does
```

The idea here is to pass a pair of `istream_iterator`s to `list`’s range constructor (see [Item 5](./item-05.md)), thus copying the ints in the file into the list.

This code will compile, but at runtime, it won’t do anything. It won’t read any data out of a file. It won’t even create a `list`. That’s because the second statement doesn’t declare a `list` and it doesn’t call a constructor. What it does is ... well, what it does is so strange, I dare not tell you straight out, because you won’t believe me. Instead, I have to develop the explanation, bit by bit. Are you sitting down? If not, you might want to look around for a chair...

We’ll start with the basics. This line declares a function `f` taking a `double` and returning an `int`:

```cpp
int f(double d);
```

This next line does the same thing. The parentheses around the parameter name `d` are superfluous and are ignored:

```cpp
int f(double (d));         // same as above; parens around d are ignored
```

The line below declares the same function. It simply omits the parameter name:

```cpp
int f(double);            // same as above; parameter name is omitted
```

Those three declaration forms should be familiar to you, though the ability to put parentheses around a parameter name may have been new. (It wasn’t long ago that it was new to me.)

Let’s now look at three more function declarations. The first one declares a function `g` taking a parameter that’s a pointer to a function taking nothing and returning a `double`:

```cpp
int g(double (*pf)());      // g takes a pointer to a function as a parameter
```

Here’s another way to say the same thing. The only difference is that `pf` is declared using non-pointer syntax (a syntax that’s valid in both C and C++):

```cpp
int g(double pf());        // same as above; pf is implicitly a pointer
```

As usual, parameter names may be omitted, so here’s a third declaration for `g`, one where the name `pf` has been eliminated:

```cpp
int g(double ());          // same as above; parameter name is omitted
```

Notice the difference between parentheses <em>around a parameter name</em> (such as `d` in the second declaration for `f`) and <em>standing by themselves</em> (as in this example). Parentheses around a parameter name are ignored, but parentheses standing by themselves indicate the existence of a parameter list; they announce the presence of a parameter that is itself a pointer to a function.

Having warmed ourselves up with these declarations for `f` and `g`, we are ready to examine the code that began this Item. Here it is again:

```cpp
list<int> data(istream_iterator<int>(dataFile),
              istream_iterator<int>());
```

Brace yourself. This declares a <em>function</em>, `data`, whose return type is `list<int>`. The function `data` takes two parameters:

- The first parameter is named `dataFile`. Its type is `istream_iterator<int>`. The parentheses around `dataFile` are superfluous and are ignored.

- The second parameter has no name. Its type is pointer to function taking nothing and returning an `istream_iterator<int>`.

Amazing, huh? But it’s consistent with a universal rule in C++, which says that pretty much anything that can be parsed as a function declaration will be. If you’ve been programming in C++ for a while, you’ve almost certainly encountered another manifestation of this rule. How many times have you seen this mistake?

```cpp
class Widget { ... };            // assume Widget has a default constructor

Widget w();                      // uh oh...
```

This doesn’t declare a `Widget` named `w`, it declares a function named `w` that takes nothing and returns a `Widget`. Learning to recognize this <em>faux pas</em> is a veritable rite of passage for C++ programmers.

All of which is interesting (in its own twisted way), but it doesn’t help us say what we want to say, which is that a `list<int>` object should be initialized with the contents of a file. Now that we know what parse we have to defeat, that’s easy to express. It’s not legal to surround a formal parameter declaration with parentheses, but it is legal to surround an argument to a function call with parentheses, so by adding a pair of parentheses, we force compilers to see things our way:

```cpp
list<int> data((istream_iterator<int>(dataFile)),  // note new parens
              istream_iterator<int>());            // around first argument
                                                   // to list's constructor
```

This is the proper way to declare `data`, and given the utility of `istream_iterator`s and range constructors (again, see [Item 5](./item-05.md)), it’s worth knowing how to do it.

Unfortunately, not all compilers currently know it themselves. Of the several I tested, almost half refused to accept `data`’s declaration unless it was <em>incorrectly</em> declared without the additional parentheses! To placate such compilers, you could roll your eyes and use the declaration for `data` that I’ve painstakingly explained is incorrect, but that would be both unportable and short-sighted. After all, compilers that currently get the parse wrong will surely correct it in the future, right? (Surely!)

A better solution is to step back from the trendy use of anonymous `istream_iterator` objects in `data`’s declaration and simply give those iterators names. The following code should work everywhere:

```cpp
ifstream dataFile("ints.dat");

istream_iterator<int> dataBegin(dataFile);
istream_iterator<int> dataEnd;

list<int> data(dataBegin, dataEnd);
```

This use of named iterator objects runs contrary to common STL programming style, but you may decide that’s a price worth paying for code that’s unambiguous to both compilers and the humans who have to work with them.
