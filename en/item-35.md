# Item 35: Implement simple case-insensitive string comparisons via mismatch or lexicographical&#95;compare.

One of the most frequently asked questions by STL newbies is “How do I use the STL to perform case-insensitive string comparisons?” This is a deceptively simple question. Case-insensitive string comparisons are either really easy or really hard, depending on how general you want to be. If you’re willing to ignore internationalization issues and restrict your concern to the kinds of strings `strcmp` is designed for, the task is easy. If you want to be able to handle strings of characters in languages where `strcmp` wouldn’t apply (i.e., strings holding text in just about any language except English) or where programs use a locale other than the default, the task is very hard.

In this Item, I’ll tackle the easy version of the problem, because that suffices to demonstrate how the STL can be brought to bear. (A harder version of the problem involves no more of the STL. Rather, it involves locale-dependent issues you can read about in Appendix A.) To make the easy problem somewhat more challenging, I’ll tackle it twice. Programmers desiring case-insensitive string comparisons often need two different calling interfaces, one similar to `strcmp` (which returns a negative number, zero, or a positive number), the other akin to `operator<` (which returns `true` or `false`). I’ll therefore show how to implement both calling interfaces using STL algorithms.

First, however, we need a way to determine whether two characters are the same, except for their case. When internationalization issues are taken into account, this is a complicated problem. The following character-comparing function is a simplistic solution, but it’s akin to the `strcmp` approach to string comparison, and since in this Item I consider only strings where a `strcmp`-like approach is appropriate, internationalization issues don’t count, and this function will do:

```cpp
int ciCharCompare(char c1, char c2)                      // case-insensitively compare chars
{                                                        // c1 and c2, returning -1 if c1 < c2,
                                                         // 0 if c1==c2, and 1 if c1 > c2

  int lc1 = tolower(static_cast<unsigned char>(c1));     // see below for
  int lc2 = tolower(static_cast<unsigned char>(c2));     // info on these
                                                         // statements

  if (lc1 < lc2) return -1;

  if (lc1 > lc2) return 1;

  return 0;
}
```

This function follows the lead of `strcmp` in returning a negative number, zero, or a positive number, depending on the relationship between `c1` and `c2`. Unlike `strcmp`, `ciCharCompare` converts both parameters to lower case before performing the comparison. That’s what makes it a case-insensitive character comparison.

Like many functions in `<cctype>` (and hence `<ctype.h>`), `tolower`’s parameter and return value is of type `int`, but unless that int is `EOF`, its value must be representable as an `unsigned char`. In both C and C++, `char` may or may not be signed (it’s up to the implementation), and when `char` is signed, the only way to ensure that its value is representable as an `unsigned char` is to cast it to one before calling `tolower`. That explains the casts in the code above. (On implementations where `char` is already unsigned, the casts are no-ops.) It also explains the use of `int` instead of `char` to store `tolower`’s return value.

Given `ciCharCompare`, it’s easy to write the first of our two case-insensitive string comparison functions, the one offering a `strcmp`-like interface. This function, `ciStringCompare`, returns a negative number, zero, or a positive number, depending on the relationship between the strings being compared. It’s built around the `mismatch` algorithm, because `mismatch` identifies the first position in two ranges where the corresponding values are not the same.

Before we can call `mismatch`, we have to satisfy its preconditions. In particular, we have to make sure that if one string is shorter than the other, the shorter string is the first range passed. We’ll therefore farm the real work out to a function called `ciStringCompareImpl` and have `ciStringCompare` simply make sure the arguments are passed in the correct order, adjusting the return value if the arguments have to be swapped:

```cpp
int ciStringCompareImpl(const string& s1,              // see below for
                         const string& s2);            // implementation

int ciStringCompare(const string& s1, const string& s2)
{
  if (s1.size() <= s2.size()) return ciStringCompareImpl(s1, s2);
  else return -ciStringCompareImpl(s2, s1);
}
```

In `ciStringCompareImpl`, the heavy lifting is performed by `mismatch`. It returns a pair of iterators indicating the locations in the ranges where corresponding characters first fail to match:

```cpp
int ciStringCompareImpl(const string& s1, const string& s2)
{
  typedef pair<string::const_iterator,            // PSCI = "pair of
               string::const_iterator> PSCI;      // string::const_iterator"

   PSCI p = mismatch(                             // see below for an
             s1.begin(), s1.end(),                // explanation of why
             s2.begin(),                          // we need not2; see
             not2(ptr_fun(ciCharCompare)));       // Item 41 for why we
                                                  // need ptr_fun

  if (p.first == s1.end()) {                      // if true, either s1 and
    if (p.second == s2.end()) return 0;           // s2 are equal or
    else return -1;                               // s1 is shorter than s2
  }

  return ciCharCompare(*p.first, *p.second);      // the relationship of the
}                                                 // strings is the same as
                                                  // that of the
                                                  // mismatched chars
```

With any luck, the comments make pretty clear what is going on. Fundamentally, once you know the first place where the strings differ, it’s easy to determine which string, if either, precedes the other. The only thing that may seem odd is the predicate passed to `mismatch`, which is `not2(ptr_fun(ciCharCompare))`. This predicate is responsible for returning `true` when the characters match, because `mismatch` will stop when the predicate returns `false`. We can’t use `ciCharCompare` for this purpose, because it returns -1, 1, or 0, and <em>it returns 0 when the characters match</em>, just like `strcmp`. If we passed `ciCharCompare` as the predicate to `mismatch, C++` would convert `ciCharCompare`’s return type to `bool`, and of course the `bool` equivalent of zero is `false`, precisely the opposite of what we want! Similarly, when `ciCharCompare` returned 1 or –1, that would be interpreted as `true`, because, as in C, all nonzero integral values are considered `true`. Again, this would be the opposite of what we want. To fix this semantic inversion, we throw a `not2` and a `ptr_fun` in front of `ciCharCompare`, and we all live happily ever after.

Our second approach to `ciStringCompare` yields a conventional STL predicate; such a function could be used as a comparison function in associative containers. The implementation is short and sweet, because all we have to do is modify `ciCharCompare` to give us a character-comparison function with a predicate interface, then turn the job of performing a string comparison over to the algorithm with the second-longest name in the STL, `lexicographical_compare`:

```cpp
bool ciCharLess(char c1, char c2)                        // return whether c1
{                                                        // precedes c2 in a case-
  return                                                 // insensitive comparison;
    tolower(static_cast<unsigned char>(c1)) <            // Item 46 explains why a
    tolower(static_cast<unsigned char>(c2));             // function object might
}                                                        // be preferable to this
                                                         // function

bool ciStringCompare(const string& s1, const string& s2)
{
  return lexicographical_compare(s1.begin(), s1.end(),   // see below for
                                  s2.begin(), s2.end(),  // a discussion of
                                  ciCharLess);           // this algorithm
}                                                        // call
```

No, I won’t keep you in suspense any longer. The longest algorithm name is `set_symmetric_difference`.

If you’re familiar with the behavior of `lexicographical_compare`, the code above is as clear as clear can be. If you’re not, it’s probably about as clear as concrete. Fortunately, it’s not hard to replace the concrete with glass.

`lexicographical_compare` is a generalized version of `strcmp`. Where `strcmp` works only with character arrays, however, `lexicographical_compare` works with ranges of values of any type. Also, while `strcmp` always compares two characters to see if their relationship is equal, less than, or greater than one another, `lexicographical_compare` may be passed an arbitrary predicate that determines whether two values satisfy a user-defined criterion.

In the call above, `lexicographical_compare` is asked to find the first position where `s1` and `s2` differ, based on the results of calls to `ciCharLess`. If, using the characters at that position, `ciCharLess` returns `true`, so does `lexicographical_compare`: if, at the first position where the characters differ, the character from the first string precedes the corresponding character from the second string, the first string precedes the second one. Like `strcmp`, `lexicographical_compare` considers two ranges of equal values to be equal, hence it returns `false` for such ranges: the first range does <em>not</em> precede the second. Also like `strcmp`, if the first range ends before a difference in corresponding values is found, `lexicographical_compare` returns `true`: a prefix precedes any range for which it is a prefix.

Enough about `mismatch` and `lexicographical_compare`. Though I focus on portability in this book, I would be remiss if I failed to mention that case-insensitive string comparison functions are widely available as nonstandard extensions to the standard C library. They typically have names like `stricmp` or `strcmpi`, and they typically offer no more support for internationalization than the functions we’ve developed in this Item. If you’re willing to sacrifice some portability, you know that your strings never contain embedded nulls, and you don’t care about internationalization, you may find that the easiest way to implement a case-insensitive string comparison doesn’t use the STL at all. Instead, it converts both strings to `const char*` pointers (see [Item 16](./item-16.md)) and then uses `stricmp` or `strcmpi` on the pointers:

```cpp
int ciStringCompare(const string& s1, const string& s2)
{
  return stricmp(s1.c_str(), s2.c_str());           // the function name on
}                                                   // your system might
                                                    // not be stricmp
```

Some may call this a hack, but `stricmp`/`strcmpi`, being optimized to do exactly one thing, typically run <em>much</em> faster on long strings than do the general-purpose algorithms `mismatch` and `lexicographical_compare`. If that’s an important consideration for you, you may not care that you’re trading standard STL algorithms for nonstandard C functions. Sometimes the most effective way to use the STL is to realize that other approaches are superior.
