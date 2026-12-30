# Item 46: Consider function objects instead of functions as algorithm parameters.

One of the complaints about programming in high-level languages is that as the level of abstraction gets higher, the efficiency of the generated code gets lower. In fact, Alexander Stepanov (the inventor of the STL) once produced a small benchmark suite that tried to measure the “abstraction penalty” of C++ vis-à-vis C. Among other things, the results of that benchmark revealed that it’s nearly universal for the code generated for manipulating a class containing a `double` to be less efficient than the corresponding code for manipulating a `double` directly. It may thus come as a surprise to learn that passing STL function objects — objects masquerading as functions — to algorithms typically yields code that is <em>more</em> efficient than passing real functions.

For example, suppose you need to sort a `vector` of `double`s in descending order. The straightforward STL way to do it is via the `sort` algorithm and a function object of type `greater<double>`:

```cpp
vector<double> v;

...

sort(v.begin(), v.end(), greater<double>());
```

If you’re wary of the abstraction penalty, you might decide to eschew the function object in favor of a real function, a function that’s not only real, it’s `inline`:

```cpp
inline bool doubleGreater(double d1, double d2) {
  return d1 > d2;
}

...

sort(v.begin(), v.end(), doubleGreater);
```

Interestingly, if you were to compare the performance of the two calls to `sort` (one using `greater<double>`, one using `doubleGreater`), you’d almost certainly find that the one using `greater<double>` was faster. For instance, I timed the two calls to `sort` on a `vector` of a million `double`s using four different STL platforms, each set to optimize for speed, and the version using `greater<double>` was faster every time. At worst, it was 50% faster, at best it was 160% faster. So much for the abstraction penalty.

The explanation for this behavior is simple: inlining. If a function object’s `operator()` function has been declared inline (either explicitly via `inline` or implicitly by defining it in its class definition), the body of that function is available to compilers, and most compilers will happily inline that function during template instantiation of the called algorithm. In the example above, `greater<double>::operator()` is an inline function, so compilers inline-expand it during instantiation of `sort`. As a result, `sort` contains zero function calls, and compilers are able to perform optimizations on this call-free code that are otherwise not usually attempted. (For a discussion of the interaction between inlining and compiler optimization, see [Item 33](./item-33.md) of <em>Effective C++</em> and chapters 8–10 of Bulka and Mayhew’s <em>Efficient C++</em> &#91;10&#93;.)

The situation is different for the call to `sort` using `doubleGreater`. To see how it’s different, we must recall that there’s no such thing as passing a function as a parameter to another function. When we try to pass a function as a parameter, compilers silently convert the function into a <em>pointer</em> to that function, and it’s the pointer we actually pass. Hence, the call

```cpp
sort(v.begin(), v.end(), doubleGreater);
```

doesn’t pass `doubleGreater` to `sort`, it passes a pointer to `doubleGreater`. When the `sort` template is instantiated, this is the declaration for the function that is generated:

```cpp
void sort(vector<double>::iterator first,  // beginning of range
          vector<double>::iterator last,   // end of range
          bool (*comp)(double, double));   // comparison function
```

Because `comp` is a pointer to a function, each time it’s used inside `sort`, compilers make an indirect function call — a call through a pointer. Most compilers won’t try to inline calls to functions that are invoked through function pointers, even if, as in this example, such functions have been declared `inline` and the optimization appears to be straightforward. Why not? Probably because compiler vendors have never felt that it was worthwhile to implement the optimization. You have to have a little sympathy for compiler vendors. They have lots of demands on their time, and they can’t do everything. Not that this should stop you from asking them for it.

The fact that function pointer parameters inhibit inlining explains an observation that long-time C programmers often find hard to believe: C++’s `sort` virtually always embarrasses C’s `qsort` when it comes to speed. Sure, C++ has function and class templates to instantiate and funny-looking `operator()` functions to invoke while C makes a simple function call, but all that C++ “overhead” is absorbed during compilation. At runtime, `sort` makes inline calls to its comparison function (assuming the comparison function has been declared `inline` and its body is available during compilation) while `qsort` calls its comparison function through a pointer. The end result is that `sort` runs faster. In my tests on a `vector` of a million doubles, it ran up to 670% faster, but don’t take my word for it, try it yourself. It’s easy to verify that when comparing function objects and real functions as algorithm parameters, there’s an abstraction <em>bonus</em>.

There’s another reason to prefer function objects to functions as algorithm parameters, and it has nothing to do with efficiency. It has to do with getting your programs to compile. For whatever reason, it’s not uncommon for STL platforms to reject perfectly valid code, either through shortcomings in the compiler or the library or both. For example, one widely used STL platform rejects the following (valid) code to print to `cout` the length of each string in a set:

```cpp
set<string> s;

...

transform(s.begin(),
          s.end(),
          ostream_iterator<string::size_type>(cout, "\n"),
          mem_fun_ref(&string::size));
```

The cause of the problem is that this particular STL platform has a bug in its handling of `const` member functions (such as `string::size`). A workaround is to use a function object instead:

```cpp
struct StringSize
    : public unary_function<string, string::size_type> {  // see Item 40

  string::size_type operator()(const string& s) const { return s.size(); }
};

transform(s.begin(),
          s.end(),
          ostream_iterator<string::size_type>(cout, "\n"),
          StringSize());
```

There are other workarounds for this problem, but this one does more than just compile on every STL platform I know. It also facilitates inlining the call to `string::size`, something that would almost certainly not take place in the code above where `mem_fun_ref(&string::size)` is passed to `transform`. In other words, creation of the functor class `StringSize` does more than sidestep compiler conformance problems, it’s also likely to lead to an increase in performance.

Another reason to prefer function objects to functions is that they can help you avoid subtle language pitfalls. Occasionally, source code that looks reasonable is rejected by compilers for legitimate, but obscure, reasons. There are situations, for example, when the name of an instantiation of a function template is not equivalent to the name of a function. Here’s one such situation:

```cpp
template <typename FPType>                // return the average
FPType average(FPType val1, FPType val2)  // of 2 floating point
{                                         // numbers
  return (val1 + val2) / 2;
}

template <typename InputIter1,
          typename InputIter2>
void writeAverages(InputIter1 begin1,  // write the pairwise
                   InputIter1 end1,    // averages of 2
                   InputIter2 begin2,  // sequences to a
                   ostream&   s)       // stream
{
  transform(
      begin1,
      end1,
      begin2,
      ostream_iterator<typename iterator_traits<InputIter1>::value_type>(s,
                                                                         "\n"),
      average<typename iterator_traits<InputIter1>::value_type>  // error?
  );
}
```

Many compilers accept this code, but the C++ Standard appears to forbid it.† The reasoning is that there could, in theory, be another function template named `average` that takes a single type parameter. If there were, the expression `average<typename iterator_traits<InputIter1>:: value_type>` would be ambiguous, because it would not be clear which template to instantiate. In this particular example, no ambiguity is present, but some compilers reject the code anyway, and they are allowed to do that. No matter. The solution to the problem is to fall back on a function object:

```cpp
template <typename FPType>
struct Average
    : public binary_function<FPType, FPType, FPType> {  // see Item 40

  FPType operator()(FPType val1, FPType val2) const {
    return average(val1, val2);
  }
};

template <typename InputIter1, typename InputIter2>
void writeAverages(InputIter1 begin1,
                   InputIter1 end1,
                   InputIter2 begin2,
                   ostream&   s) {
  transform(
      begin1,
      end1,
      begin2,
      ostream_iterator<typename iterator_traits<InputIter1>::value_type>(s,
                                                                         "\n"),
      Average<typename iterator_traits<InputIter1>::value_type>());
}
```

Every compiler should accept this revised code. Furthermore, calls to `Average::operator()` inside `transform` are eligible for inlining, something that would not be true for an instantiation of `average` above, because `average` is a template for functions, not function <em>objects</em>.

Function objects as parameters to algorithms thus offer more than greater efficiency. They’re also more robust when it comes to getting your code to compile. Real functions are useful, of course, but when it comes to effective STL programing, function objects are frequently more useful.

> † In October 2003, the Standardization Committee clarified that this code should be valid. This decision doesn’t officially take effect until the next version of the C++ standard is adopted (anticipated to be in 2009), but compiler vendors are likely to implement the revised rules sooner.
