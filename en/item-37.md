# Item 37: Use accumulate or for&#95;each to summarize ranges.

Sometimes you need to boil an entire range down to a single number, or, more generally, a single object. For commonly needed information, special-purpose algorithms exist to do the jobs. `count` tells you how many elements with a particular value are in a range, for example, while `count_if` tells you how many elements satisfy a predicate. The minimum and maximum values in a range are available via `min_element` and `max_element`.

At times, however, you need to summarize a range in some custom manner, and in those cases, you need something more flexible than `count`, `count_if`, `min_element`, or `max_element`. For example, you might want the sum of the lengths of the strings in a container. You might want the product of a range of numbers. You might want the average coordinates of a range of points. In each of these cases, you need to <em>summarize</em> a range, but you need to be able to define the summary you want. Not a problem. The STL has the algorithm for you. It’s called `accumulate`. You might not be familiar with `accumulate`, because, unlike most algorithms, it doesn’t live in `<algorithm>`. Instead, it’s located with three other “numeric algorithms” in `<numeric>`. (The three others are `inner_product`, `adjacent_difference`, and `partial_sum`.)

Like many algorithms, `accumulate` exists in two forms. The form taking a pair of iterators and an initial value returns the initial value plus the sum of the values in the range demarcated by the iterators:

```cpp
list<double> ld;                                    // create a list and put
...                                                 // some doubles into it

double sum = accumulate(ld.begin(), ld.end(), 0.0); // calculate their sum,
                                                    // starting at 0.0
```

In this example, note that the initial value is specified as `0.0`, not simply `0`. That’s important. The type of `0.0` is `double`, so `accumulate` internally uses a variable of type `double` to store the sum it’s computing. Had the call been written like this,

```cpp
double sum = accumulate(ld.begin(), ld.end(), 0);   // calculate their sum,
                                                    // starting at 0; this
                                                    // is not correct!
```

the initial value would be the `int 0`, so `accumulate` would internally use an `int` to store the value it was computing. That `int` would ultimately become `accumulate`’s return value, and it would be used to initialize the variable `sum`. The code would compile and run, but `sum`’s value would be incorrect. Instead of holding the true sum of a list of `double`s, it would hold the result of adding all the `double`s together, but converting the result to an `int` after each addition.

`accumulate` requires only input iterators, so you can use it even with `istream_iterator`s and `istreambuf_iterator`s (see [Item 29](./item-29.md)):

```cpp
cout << "The sum of the ints on the standard input is " // print the sum of
     << accumulate(istream_iterator<int>(cin),          // the ints in cin
                     istream_iterator<int>(),
                     0);
```

It is this default behavior of `accumulate` that causes it to be labeled a numeric algorithm. But when `accumulate` is used in its alternate form, one taking an initial summary value and an arbitrary summarization function, it becomes much more general.

As an example, consider how to use `accumulate` to calculate the sum of the lengths of the strings in a container. To compute the sum, `accumulate` needs to know two things. First, as above, it must know the starting sum. In our case, it is zero. Second, it must know how to update this sum each time a new string is seen. To do that, we write a function that takes the sum so far and the new string and returns the updated sum:

```cpp
string::size_type                              // see below for info
stringLengthSum(string::size_type sumSoFar,    // on string::size_type
                  const string& s)
{
  return sumSoFar + s.size();
}
```

The body of this function reveals that what is going on is trivial, but you may find yourself bogged down in the appearances of `string::size_type`. Don’t let that happen. Every standard STL container has a typedef called `size_type` that is the container’s type for counting things. This is the type returned by the container’s `size` function, for example. For all the standard containers, `size_type` must be `size_t`, but, in theory, nonstandard STL-compatible containers might use a different type for `size_type` (though I have a hard time imagining why they’d want to). For standard containers, you can think of `Container::size_type` as a fancy way of writing `size_t`.

`stringLengthSum` is representative of the summarization functions `accumulate` works with. It takes a summary value for the range so far as well as the next element of the range, and it returns the new summary value. In general, that means the function will take parameters of different types. That’s what it does here. The summary so far (the sum of the lengths of the strings already seen) is of type `string::size_type`, while the type of the elements being examined is `string`. As is typically the case, the return type here is the same as that of the function’s first parameter, because it’s the updated summary value (the one taking the latest element into account).

We can use `stringLengthSum` with `accumulate` like this:

```cpp
set<string> ss;                          // create container of strings,
...                                      // and populate it
string::size_type lengthSum =            // set lengthSum to the result
  accumulate(ss.begin(), ss.end(),       // of calling stringLengthSum on
    static_cast<string::size_type>(0),   // each element in ss, using 0
    stringLengthSum);                    // as the initial summary value
```

Nifty, huh? Calculating the product of a range of numbers is even easier, because we don’t have to write our own summation function. We can use the standard `multiplies` functor class:

```cpp
vector<float> vf;                         // create container of floats
...                                       // and populate it

float product =                           // set product to the result of
  accumulate(vf.begin(), vf.end(),        // calling multiplies<float> on
              1.0f, multiplies<float>()); // each element in vf, using 1.0f
                                          // as the initial summary value
```

The only tricky thing here is remembering to use one (as a `float`, not as an `int`!) as the initial summary value instead of zero. If we used zero as the starting value, the result would always be zero, because zero times anything is zero, right?

Our final example is a bit more ambitious. It involves finding the average of a range of points, where a point looks like this:

```cpp
struct Point {
  Point(double initX, double initY): x(initX), y(initY) {}
  double x, y;
};
```

The summation function will be an object of a functor class called `PointAverage`, but before we look at `PointAverage`, let’s look at its use in the call to `accumulate`:

```cpp
list<Point> lp;
...

Point avg =                               // average the points in lp
  accumulate(lp.begin(), lp.end(),
              Point(0, 0), PointAverage());
```

Simple and straightforward, the way we like it. In this case, the initial summary value is a `Point` object located at the origin, and all we need to remember is not to take that point into account when computing the average of the range.

`PointAverage` works by keeping track of the number of points it has seen, as well as the sum of their `x` and `y` components. Each time it is called, it updates these values and returns the average coordinates of the points so far examined. Because it is called exactly once for each point in the range, it divides the `x` and `y` sums by the number of points in the range; the initial point value passed to `accumulate` is ignored, as it should be:

```cpp
class PointAverage:
  public binary_function<Point, Point, Point> {           // see Item 40
public:
  PointAverage(): numPoints(0), xSum(0), ySum(0) {}

  const Point operator()(const Point& avgSoFar, const Point& p)
  {
    ++numPoints;
    xSum += p.x;
    ySum += p.y;

    return Point(xSum/numPoints, ySum/numPoints);
  }

private:
  size_t numPoints;
  double xSum;
  double ySum;
};
```

This works fine, and it is only because I sometimes associate with an inordinately demented group of people (many of them on the Standardization Committee) that I can envision STL implementations where it could fail. Nevertheless, `PointAverage` runs afoul of paragraph 2 of section 26.4.1 of the Standard, which, as I’m sure you recall, forbids side effects in the function passed to `accumulate`. Modification of the member variables `numPoints`, `xSum`, and `ySum` constitutes a side effect, so, technically speaking, the code I’ve just shown you yields undefined results. In practice, it’s hard to imagine it not working, but I’m surrounded by menacing language lawyers as I write this, so I’ve no choice but to spell out the fine print on this matter.

That’s okay, because it gives me a chance to mention `for_each`, another algorithm that can be used to summarize ranges and one that isn’t constrained by the restrictions imposed on `accumulate`. Like `accumulate`, `for_each` takes a range and a function (typically a function object) to invoke on each element of the range, but the function passed to `for_each` receives only a single argument (the current range element), and `for_each` returns its function when it’s done. (Actually, it returns a <em>copy</em> of its function — see [Item 38](./item-38.md).) Significantly, the function passed to (and later returned from) `for_each` <em>may</em> have side effects.

Ignoring the side effects issue, `for_each` differs from `accumulate` in two primary ways. First, the name `accumulate` suggests an algorithm that produces a summary of a range. `for_each` sounds like you simply want to do something to every element of a range, and, of course, that is the algorithm’s primary application. Using `for_each` to summarize a range is legitimate, but it’s not as clear as `accumulate`.

Second, `accumulate` returns the summary we want directly, while `for_each` returns a function object, and we must extract the summary information we want from this object. In C++ terms, that means we must add a member function to the functor class to let us retrieve the summary information we’re after.

Here’s the last example again, this time using `for_each` instead of `accumulate`:

```cpp
struct Point { ... };                                      // as before

class PointAverage:
  public unary_function<Point, void> {                     // see Item 40
public:
  PointAverage(): numPoints(0), xSum(0), ySum(0) {}

  void operator()(const Point& p)
  {
    ++numPoints;
    xSum += p.x;
    ySum += p.y;
  }

  Point result() const
  {
    return Point(xSum/numPoints, ySum/numPoints);
  }

private:
  size_t numPoints;
  double xSum;
  double ySum;
};

list<Point> lp;
...

Point avg = for_each(lp.begin(), lp.end(), PointAverage()).result();
```

Personally, I prefer `accumulate` for summarizing, because I think it most clearly expresses what is going on, but `for_each` works, too, and the issue of side effects doesn’t dog `for_each` as it does `accumulate`. Both algorithms can be used to summarize ranges. Use the one that suits you best.

You may be wondering why `for_each`’s function parameter is allowed to have side effects while `accumulate`’s is not. This is a probing question, one that strikes at the heart of the STL. Alas, gentle reader, there are some mysteries meant to remain beyond our ken. Why the difference between `accumulate` and `for_each`? I’ve yet to hear a convincing explanation.
