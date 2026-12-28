# Item 11: Understand the legitimate uses of custom allocators.

So you’ve benchmarked, profiled, and experimented your way to the conclusion that the default STL memory manager (i.e., `allocator<T>`) is too slow, wastes memory, or suffers excessive fragmentation for your STL needs, and you’re certain you can do a better job yourself. Or you discover that `allocator<T>` takes precautions to be thread-safe, but you’re interested only in single-threaded execution and you don’t want to pay for the synchronization overhead you don’t need. Or you know that objects in certain containers are typically used together, so you’d like to place them near one another in a special heap to maximize locality of reference. Or you’d like to set up a unique heap that corresponds to shared memory, then put one or more containers in that memory so they can be shared by other processes. Congratulations! Each of these scenarios corresponds to a situation where custom allocators are well suited to the problem.

For example, suppose you have special routines modeled after `malloc` and `free` for managing a heap of shared memory,

```cpp
void* mallocShared(size_t bytesNeeded);

void freeShared(void *ptr);
```

and you’d like to make it possible to put the contents of STL containers in that shared memory. No problem:

```cpp
template<typename T>
class SharedMemoryAllocator {
public:
  ...

  pointer allocate(size_type numObjects, const void *localityHint = 0)
  {
    return static_cast<pointer>(mallocShared(numObjects * sizeof(T)));
  }

  void deallocate(pointer ptrToMemory, size_type numObjects)
  {
    freeShared(ptrToMemory);
  }

  ...
};
```

For information on the `pointer` type as well as the cast and the multiplication inside `allocate`, see [Item 10](./item-10.md).

You could use `SharedMemoryAllocator` like this:

```cpp
// convenience typedef
typedef
  vector<double, SharedMemoryAllocator<double> > SharedDoubleVec;
...

{                                   // begin some block
  ...

  SharedDoubleVec v;                // create a vector whose elements
                                    // are in shared memory

  ...
}                                   // end the block
```

The wording in the comment next to `v`’s definition is important. `v` is using a `SharedMemoryAllocator`, so the memory `v` allocates to hold its elements will come from shared memory. `v` itself, however — including all its data members — will almost certainly <em>not</em> be placed in shared memory. `v` is just a normal stack-based object, so it will be located in whatever memory the runtime system uses for all normal stack-based objects. That’s almost never shared memory. To put both `v`’s contents and `v` itself into shared memory, you’d have to do something like this:

```cpp
void *pVectorMemory =                      // allocate enough shared
  mallocShared(sizeof(SharedDoubleVec));   // memory to hold a
                                           // SharedDoubleVec object

SharedDoubleVec *pv =                      // use "placement new" to
  new (pVectorMemory) SharedDoubleVec;     // create a SharedDoubleVec
                                           // object in the memory;
                                           // see below

...                                        // use the object (via pv)

pv->~SharedDoubleVec();                    // destroy the object in the
                                           // shared memory

freeShared(pVectorMemory);                 // deallocate the initial
                                           // chunk of shared memory
```

I hope the comments make clear how this works. Fundamentally, you acquire some shared memory, then construct a `vector` in it that uses shared memory for its own internal allocations. When you’re done with the vector, you invoke its destructor, then release the memory the vector occupied. The code isn’t terribly complicated, but it’s a lot more demanding than just declaring a local variable as we did above. Unless you really need a container (as opposed to its elements) to be in shared memory, I encourage you to avoid this manual four-step allocate/construct/destroy/deallocate process.

In this example, you’ve doubtless noticed that the code ignores the possibility that `mallocShared` might return a null pointer. Obviously, production code would have to take such a possibility into account. Also, construction of the `vector` in the shared memory is accomplished by “placement `new`.” If you’re unfamiliar with placement `new`, your favorite C++ text should be able to introduce you. If that text happens to be <em>More Effective C++</em>, you’ll find that the pleasantries are exchanged in [Item 8](./item-08.md).

As a second example of the utility of allocators, suppose you have two heaps, identified by the classes `Heap1` and `Heap2`. Each heap class has static member functions for performing allocation and deallocation:

```cpp
class Heap1 {
public:
  ...
  static void* alloc(size_t numBytes, const void *memoryBlockToBeNear);
  static void dealloc(void *ptr);
  ...
};

class Heap2 { ... };                 // has the same alloc/dealloc interface
```

Further suppose you’d like to co-locate the contents of some STL containers in different heaps. Again, no problem. First you write an allocator designed to use classes like `Heap1` and `Heap2` for the actual memory management:

```cpp
template<typename T, typename Heap>
class SpecificHeapAllocator {
public:
  ...

  pointer allocate(size_type numObjects, const void *localityHint = 0)
  {
    return static_cast<pointer> (Heap::alloc(numObjects * sizeof(T),
                                localityHint));
  }

  void deallocate(pointer ptrToMemory, size_type numObjects)
  {
    Heap::dealloc(ptrToMemory);
  }

  ...
};
```

Then you use `SpecificHeapAllocator` to cluster containers’ elements together:

```cpp
vector<int, SpecificHeapAllocator<int, Heap1> > v;     // put both v's and
set<int, SpecificHeapAllocator<int, Heap1> > s;        // s's elements in
                                                       // Heap1

list<Widget,
    SpecificHeapAllocator<Widget, Heap2> > L;          // put both L's and
map<int, string, less<int>,                            // m's elements in
      SpecificHeapAllocator<pair<const int, string>,   // Heap2
                             Heap2> > m;
```

In this example, it’s quite important that `Heap1` and `Heap2` be <em>types</em> and not objects. The STL offers a syntax for initializing different STL containers with different allocator objects of the same type, but I’m not going to show you what it is. That’s because if `Heap1` and `Heap2` were <em>objects</em> instead of types, they’d be inequivalent allocators, and that would violate the equivalence constraint on allocators that is detailed in [Item 10](./item-10.md).

As these examples demonstrate, allocators are useful in a number of contexts. As long as you obey the constraint that all allocators of the same type must be equivalent, you’ll have no trouble employing custom allocators to control general memory management strategies, clustering relationships, and use of shared memory and other special heaps.
