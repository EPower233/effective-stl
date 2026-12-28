# Item 9: Choose carefully among erasing options.

Suppose you have a standard STL container, `c`, that holds `int`s,

```cpp
Container<int> c;
```

and you’d like to get rid of all the objects in `c` with the value 1963. Surprisingly, the way to accomplish this task varies from container type to container type; no single approach works for all of them.

If you have a contiguous-memory container (`vector`, `deque`, or `string` — see [Item 1](./item-01.md)), the best approach is the `erase-remove` idiom (see [Item 32](./item-32.md)):

```cpp
c.erase( remove(c.begin(), c.end(), 1963),   // the erase-remove idiom is
        c.end());                            // the best way to get rid of
                                             // elements with a specific
                                             // value when c is a vector,
                                             // string, or deque
```

This approach works for `list`s, too, but, as [Item 44](./item-44.md) explains, the `list` member function `remove` is more efficient:

```cpp
c.remove(1963);               // the remove member function is the
                              // best way to get rid of elements with
                              // a specific value when c is a list
```

When `c` is a standard associative container (i.e., a `set`, `multiset`, `map`, or `multimap`), the use of anything named `remove` is completely wrong. Such containers have no member function named `remove`, and using the `remove` algorithm might overwrite container values (see [Item 32](./item-32.md)), potentially corrupting the container. (For details on such corruption, consult [Item 22](./item-22.md), which also explains why trying to use `remove` on `map`s and `multimap`s won’t compile, and trying to use it on `set`s and `multiset`s may not compile.)

No, for associative containers, the proper way to approach the problem is to call `erase`:

```cpp
c.erase(1963);                 // the erase member function is the
                               // best way to get rid of elements with
                               // a specific value when c is a
                               // standard associative container
```

Not only does this do the right thing, it takes only logarithmic time for `set` and `map`, and, for `multiset` and `multimap`, time linear in the number of elements with the specified value. (The `remove`-based techniques for sequence containers require time linear in the number of elements in the container.) Furthermore, the associative container `erase` member function has the advantage of being based on equivalence instead of equality, a distinction whose importance is explained in [Item 19](./item-19.md).

Let’s now revise the problem slightly. Instead of getting rid of every object in `c` that has a particular value, let’s eliminate every object for which the following predicate (see [Item 39](./item-39.md)) returns `true`:

b`ool badValue(int x); // returns whether x is "bad"`

For the sequence containers (`vector`, `string`, `deque`, and `list`), all we need to do is replace each use of `remove` with `remove_if`, and we’re done:

```cpp
c.erase(remove_if(c.begin(), c.end(), badValue),   // this is the best way to
        c.end());                                  // get rid of objects
                                                   // where badValue
                                                   // returns true when c is
                                                   // a vector, string, or
                                                   // deque

c.remove_if(badValue);                             // this is the best way to get rid of
                                                   // objects where badValue returns
                                                   // true when c is a list
```

For the standard associative containers, it’s not quite so straightforward. There are two ways to approach the problem, one easier to code, one more efficient. The easier-but-less-efficient solution uses `remove_copy_if` to copy the values we want into a new container, then `swap`s the contents of the original container with those of the new one:

```cpp
AssocContainer<int> c;                          // c is now one of the
...                                             // standard associative
                                                // containers

AssocContainer<int> goodValues;                 // temporary container
                                                // to hold unremoved
                                                // values

remove_copy_if(c.begin(), c.end(),              // copy desired
                inserter(goodValues,            // values from c to
                         goodValues.end()),     // goodValues
                badValue);

c.swap(goodValues);                             // swap the contents of
                                                // c and goodValues
```

The drawback to this approach is that it involves copying all the elements that aren’t being removed, and such copying might cost us more than we’re interested in paying.

We can dodge that bill by removing the elements from the original container directly. However, because associative containers offer no member function akin to `remove_if`, we must write a loop to iterate over the elements in `c`, erasing elements as we go.

Conceptually, the task is simple, and in fact, the code is simple, too. Unfortunately, the code that does the job correctly is rarely the code that springs to mind. For example, this is what many programmers come up with first:

```cpp
AssocContainer<int> c;
...

for (AssocContainer<int>::iterator i = c.begin();   // clear, straightforward,
    i != c.end();                                   // and buggy code to
    ++i) {                                          // erase every element
  if (badValue(*i)) c.erase(i);                     // in c where badValue
}                                                   // returns true; don't
                                                    // do this!
```

Alas, this has undefined behavior. When an element of a container is `erase`d, all iterators that point to that element are invalidated. Once `c.erase(i)` returns, `i` has been invalidated. That’s bad news for this loop, because after `erase` returns, `i` is incremented via the `++i` part of the `for` loop.

To avoid this problem, we have to make sure we have an iterator to the next element of `c` before we call `erase`. The easiest way to do that is to use postfix increment on `i` when we make the call:

```cpp
AssocContainer<int> c;
...

for (AssocContainer<int>::iterator i = c.begin();  // the 3rd part of the for
    i != c.end();                                  // loop is empty; i is now
    /* nothing */) {                               // incremented below

  if (badValue(*i)) c.erase(i++);                  // for bad values, pass the
  else ++i;                                        // current i to erase and
}                                                  // increment i as a side
                                                   // effect; for good values,
                                                   // just increment i
```

This approach to calling `erase` works, because the value of the expression `i++` is `i`’s old value, but as a side effect, `i` is incremented. Hence, we pass `i`’s old (unincremented) value to `erase`, but we also increment `i` itself before `erase` begins executing. That’s exactly what we want. As I said, the code is simple, it’s just not what most programmers come up with the first time they try.

Let’s now revise the problem further. Instead of merely erasing each element for which `badValue` returns `true`, we also want to write a message to a log file each time an element is erased.

For the associative containers, this is as easy as easy can be, because it requires only a trivial modification to the loop we just developed:

```cpp
ofstream logFile;                                 // log file to write to

AssocContainer<int> c;
...

for (AssocContainer<int>::iterator i = c.begin(); // loop conditions are the
    i != c.end(); ) {                             // same as before

  if (badValue(*i)) {
    logFile << "Erasing " << *i << '\n';          // write log file
    c.erase(i++);                                 // erase element
  }
  else ++i;
}
```

It’s `vector`, `string`, and `deque` that now give us trouble. We can’t use the `erase-remove` idiom any longer, because there’s no way to get `erase` or `remove` to write the log file. Furthermore, we can’t use the loop we just developed for associative containers, because it yields undefined behavior for `vector`s, `string`s, and `deque`s! Recall that for such containers, invoking `erase` not only invalidates all iterators pointing to the erased element, it also invalidates all iterators <em>beyond</em> the erased element. In our case, that includes all iterators beyond `i`. It doesn’t matter if we write `i++`, `++i`, or anything else you can think of, because none of the resulting iterators is valid.

We must take a different tack with `vector`, `string`, and `deque`. In particular, we must take advantage of `erase`’s return value. That return value is exactly what we need: it’s a valid iterator pointing to the element following the erased element once the `erase` has been accomplished. In other words, we write this:

```cpp
for (SeqContainer<int>::iterator i = c.begin();
    i != c.end(); ) {

  if (badValue(*i)) {
    logFile << "Erasing " << *i << '\n';
    i = c.erase(i);                           // keep i valid by assigning
  }                                           // erase's return value to it
  else ++i;
}
```

This works wonderfully, but only for the standard sequence containers. Due to reasoning one might question ([Item 5](./item-05.md) does), `erase`’s return type for the standard associative containers is `void`.† For those containers, you have to use the postincrement-the-iterator-you-pass-to-`erase` technique. (Incidentally, this kind of difference between coding for sequence containers and coding for associative containers is an example of why it’s generally ill-advised to try to write container-independent code — see [Item 2](./item-02.md).)

Lest you be left wondering what the appropriate approach for `list` is, it turns out that for purposes of iterating and erasing, you can treat `list` like a `vector`/`string`/`deque` or you can treat it like an associative container; both approaches work for `list`.

If we take stock of everything we’ve covered in this Item, we come to the following conclusions:

- <strong>To eliminate all objects in a container that have a particular value:</strong>

If the container is a `vector`, `string`, or `deque`, use the `erase-remove` idiom.

If the container is a `list`, use `list::remove`.

If the container is a standard associative container, use its `erase` member function.

- <strong>To eliminate all objects in a container that satisfy a particular predicate:</strong>

If the container is a `vector`, `string`, or `deque`, use the `erase-remove_if` idiom.

If the container is a `list`, use `list::remove_if`.

If the container is a standard associative container, use `remove_copy_if` and `swap`, or write a loop to walk the container elements, being sure to postincrement your iterator when you pass it to `erase`.

- <strong>To do something inside the loop (in addition to erasing objects):</strong>

If the container is a standard sequence container, write a loop to walk the container elements, being sure to update your iterator with `erase`’s return value each time you call it.

If the container is a standard associative container, write a loop to walk the container elements, being sure to postincrement your iterator when you pass it to `erase`.

As you can see, there’s more to erasing container elements effectively than just calling `erase`. The best way to approach the matter depends on how you identify which objects to erase, the type of container they’re stored in, and what (if anything) you want to do while you’re erasing them. As long as you’re careful and heed the advice in this Item, you’ll have no trouble. If you’re not careful, you run the risk of producing code that’s needlessly inefficient or that yields undefined behavior.

> † This is true only for the forms of `erase` that take iterator arguments. Associative containers also offer a form of `erase` taking a value argument, and that form returns the number of elements erased. Here, however, we’re concerned only with `erase`ing things via iterators.
