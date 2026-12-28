# Item 12: Have realistic expectations about the thread safety of STL containers.

The world of standard C++ is rather sheltered and old-fashioned. In this rarefied world, all executables are statically linked. Neither memory-mapped files nor shared memory exist. There are no window systems, no networks, no databases, no other processes. That being the case, you should not be surprised to learn that the Standard says not a word about threading. The first expectation you should have about the thread safety of the STL, then, is that it will vary from implementation to implementation.

Of course, multithreaded programs are common, so most STL vendors strive to make their implementations work well in a threaded environment. Even when they do a good job, however, much of the burden remains on your shoulders, and it’s important to understand why. There’s only so much STL vendors can do to ease your multithreading pain, and you need to know what it is.

The gold standard in support for multithreading in STL containers (and the aspiration of most vendors) has been defined by SGI and is published at their STL Web Site &#91;21&#93;. In essence, it says that the most you can hope for from an implementation is the following.

- <strong>Multiple readers are safe</strong>. Multiple threads may simultaneously read the contents of a single container, and this will work correctly. Naturally, there must not be any writers acting on the container during the reads.

- <strong>Multiple writers to different containers are safe</strong>. Multiple threads may simultaneously write to different containers.

That’s all, and let me make clear that this is what you can <em>hope for</em>, not what you can <em>expect</em>. Some implementations offer these guarantees, but some do not.

Writing multithreaded code is hard, and many programmers wish that STL implementations were completely thread safe out of the box. Were that the case, programmers might hope to be relieved of the need to attend to concurrency control themselves. There’s no doubt this would be a convenient state of affairs, but it would also be very difficult to achieve. Consider the following ways a library might try to implement such comprehensive container thread safety:

- Lock a container for the duration of each call to its member functions.

- Lock a container for the lifetime of each iterator it returns (via, e.g., calls to `begin` or `end`).

- Lock a container for the duration of each algorithm invoked on that container. (This actually makes no sense, because, as [Item 32](./item-32.md) explains, algorithms have no way to identify the container on which they are operating. Nevertheless, we’ll examine this option here, because it’s instructive to see why it wouldn’t work even if it were possible.)

Now consider the following code. It searches a `vector<int>` for the first occurrence of the value 5, and, if it finds one, changes that value to 0.

```cpp
vector<int> v;

...

vector<int>::iterator first5(find(v.begin(), v.end(), 5));         // Line 1

if (first5 != v.end()) {                                           // Line 2
  *first5 = 0;                                                     // Line 3
}
```

In a multithreaded environment, it’s possible that a different thread will modify the data in `v` immediately after completion of Line 1. If that were to happen, the test of `first5` against `v.end` on Line 2 would be meaningless, because `v`’s values would be different from what they were at the end of Line 1. In fact, such a test could yield undefined results, because another thread could have intervened between Lines 1 and 2 and invalidated `first5`, perhaps by performing an insertion that caused the vector to reallocate its underlying memory. (That would invalidate all the vector’s iterators. For details on this reallocation behavior, turn to [Item 14](./item-14.md).) Similarly, the assignment to `*first5` on Line 3 is unsafe, because another thread might execute between Lines 2 and 3 in such a way as to invalidate `first5`, perhaps by erasing the element it points to (or at least <em>used</em> to point to).

None of the approaches to locking listed above would prevent these problems. The calls to `begin` and `end` in Line 1 both return too quickly to offer any help, the iterators they generate last only until the end of that line, and `find` also returns at the end of that line.

For the code above to be thread safe, `v` must remain locked from Line 1 through Line 3, and it’s difficult to imagine how an STL implementation could deduce that automatically. Bearing in mind the typically high cost of synchronization primitives (e.g., semaphores, mutexes, etc.), it’s even more difficult to imagine how an implementation could do it without imposing a significant performance penalty on programs that knew <em>a priori</em> — that were <em>designed</em> in such a way — that no more than one thread had access to `v` during the course of Lines 1-3.

Such considerations explain why you can’t expect any STL implementation to make your threading woes disappear. Instead, you’ll have to manually take charge of synchronization control in these kinds of scenarios. In this example, you might do it like this:

```cpp
vector<int> v;

...

getMutexFor(v);

vector<int>::iterator first5(find(v.begin(), v.end(), 5));

if (first5 != v.end()) {                                // this is now safe
  *first5 = 0;                                          // so is this
}

releaseMutexFor(v);
```

A more object-oriented solution is to create a `Lock` class that acquires a mutex in its constructor and releases it in its destructor, thus minimizing the chances that a call to `getMutexFor` will go unmatched by a call to `releaseMutexFor`. The essence of such a class (really a class template) is this:

```cpp
template<typename Container>        // skeletal template for classes
class Lock {                        // that acquire and release mutexes
public:                             // for containers; many details
                                    // have been omitted

  Lock(const Container& container)
  : c(container)
  {
    getMutexFor(c);                 // acquire mutex in the constructor
  }

  ~Lock()
  {
    releaseMutexFor(c);             // release it in the destructor
  }

private:
  const Container& c;
};
```

The idea of using a class (like `Lock`) to manage the lifetime of resources (such as mutexes) is generally known as <em>resource acquisition is initialization</em>, and you should be able to read about it in any comprehensive C++ textbook. A good place to start is Stroustrup’s <em>The C++ Programming Language</em> &#91;7&#93;, because Stroustrup popularized the idiom, but you can also turn to [Item 9](./item-09.md) of <em>More Effective C++</em>. No matter what source you consult, bear in mind that the above `Lock` is stripped to the bare essentials. An industrial-strength version would require a number of enhancements, but such a fleshing-out would have nothing to do with the STL. Furthermore, this minimalist `Lock` is enough to see how we could apply it to the example we’ve been considering:

```cpp
vector<int> v;

...

{                                          // create new block

  Lock<vector<int> > lock(v);              // acquire mutex

  vector<int>::iterator first5(find(v.begin(), v.end(), 5));

  if (first5 != v.end()) {
    *first5 = 0;
  }

}                                          // close block, automatically
                                           // releasing the mutex
```

Because a `Lock` object releases the container’s mutex in the `Lock`’s destructor, it’s important that the `Lock` be destroyed as soon as the mutex should be released. To make that happen, we create a new block in which to define the `Lock`, and we close that block as soon as we no longer need the mutex. This sounds like we’re just trading the need to call `releaseMutexFor` with the need to close a new block, but that’s not an accurate assessment. If we forget to create a new block for the `Lock`, the mutex will still be released, but it may happen later than it should — when control reaches the end of the enclosing block. If we forget to call `releaseMutexFor`, we never release the mutex.

Furthermore, the `Lock`-based approach is robust in the presence of exceptions. C++ guarantees that local objects are destroyed if an exception is thrown, so `Lock` will release its mutex even if an exception is thrown while we’re using the `Lock` object.† If we relied on manual calls to `getMutexFor` and `releaseMutexFor`, we’d never relinquish the mutex if an exception was thrown after calling `getMutexFor` but before calling `releaseMutexFor`.

Exceptions and resource management are important, but they’re not the subject of this Item. This Item is about thread safety in the STL. When it comes to thread safety and STL containers, you can hope for a library implementation that allows multiple readers on one container and multiple writers on separate containers. You <em>can’t</em> hope for the library to eliminate the need for manual concurrency control, and you can’t <em>rely</em> on any thread support at all.

> † There’s a loophole in the guarantee. If an exception is not caught at all, the program will terminate. In that case, local objects (such as `lock`) may not have their destructors called. Some compilers call them, some do not. Both behaviors are valid.
