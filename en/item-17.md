# Item 17: Use “the swap trick” to trim excess capacity.

So you’re writing software to support the TV game show <em>Give Me Lots Of Money — Now!</em>, and you’re keeping track of the potential contestants, whom you have stored in a vector:

```cpp
class Contestant { ... };

vector<Contestant> contestants;
```

When the show puts out a call for new contestants, it’s inundated with applicants, and your vector quickly acquires a lot of elements. As the show’s producers vet the prospective players, however, a relatively small number of viable candidates get moved to the front of the vector (perhaps via `partial_sort` or `partition` — see [Item 31](./item-31.md)), and the candidates no longer in the running are removed from the vector (typically by calling a range form of `erase` — see [Item 5](./item-05.md)). This does a fine job of reducing the size of the vector, but it does nothing to reduce its capacity. If your vector held a hundred thousand potential candidates at some point, its capacity would continue to be at least 100,000, even if later it held only, say, 10.

To avoid having your vector hold onto memory it no longer needs, you’d like to have a way to reduce its capacity from the maximum it used to the amount it currently needs. Such a reduction in capacity is commonly known as “shrink to fit.” Shrink-to-fit is easy to program, but the code is — how shall I put this? — something less than intuitive. Let me show it to you, then I’ll explain how it works.

This is how you trim the excess capacity from your `contestants` vector:

```cpp
vector<Contestant>(contestants.begin(), contestants.end()).swap(contestants);
```

The expression `vector<Contestant>(contestants.begin(), contestants.end())` creates a temporary vector that is a copy of `contestants`; `vector`’s range constructor (see [Item 5](./item-05.md)) does the work. The resulting temporary vector has no excess capacity. We then `swap` the data in the temporary vector with that in `contestants`. By the time we’re done, `contestants` has the trimmed capacity of the temporary, and the temporary holds the bloated capacity that used to be in `contestants`. At that point (the end of the statement), the temporary vector is destroyed, thus freeing the memory formerly used by `contestants`. <em>Voilà!</em> Shrink-to-fit.

The same trick is applicable to `string`s:

```cpp
string s;

...                                      // make s large, then erase most
                                         // of its characters

string(s.begin(), s.end()).swap(s);      // do a "shrink-to-fit" on s
```

Now, the language police require that I inform you that there’s no guarantee that this technique will truly eliminate excess capacity. Implementers are free to give `vector`s and `string`s excess capacity if they want to, and sometimes they want to. For example, they may have a minimum capacity below which they never go, or they may constrain a `vector`’s or `string`’s capacity to be a power of two. (In my experience, such anomalies are more common in `string` implementations than in `vector` implementations. For examples, see [Item 15](./item-15.md).) This approach to “shrink-to-fit,” then, doesn’t really mean “make the capacity as small as possible,” it means “make the capacity as small as this implementation is willing to make it given the current size of the container.” Short of switching to a different implementation of the STL, however, this is the best you can do, so when you think “shrink-to-fit” for `vector`s and `string`s, think “the `swap` trick.”

As an aside, a variant of the `swap` trick can be used both to clear a container and to reduce its capacity to the minimum your implementation offers. You simply do the swap with a temporary `vector` or `string` that is default-constructed:

```cpp
vector<Contestant> v;
string s;

...                                  // use v and s

vector<Contestant>().swap(v);        // clear v and minimize its capacity
string().swap(s);                    // clear s and minimize its capacity
```
