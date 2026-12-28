# Item 48: Always &#35;include the proper headers.

Among the minor frustrations of STL programming is that it is easy to create software that compiles on one platform, yet requires additional `#include` directives on others. This annoyance stems from the fact that the Standard for C++ (unlike the Standard for C) fails to dictate which standard headers must or may be `#include`d by other standard headers. Given such flexibility, different implementers have chosen to do different things.

To give you some idea of what this means in practice, I sat down one day with five STL platforms (let’s call them A, B, C, D, and E), and I spent a little time throwing toy programs at them to see which standard headers I could omit and still get a successful compilation. This indirectly told me which headers `#include` other headers. This is what I found:

- With A and C, `<vector>` `#include`s `<string>`.

- With C, `<algorithm>` `#include`s `<string>`.

- With C and D, `<iostream>` `#include`s `<iterator>`.

- With D, `<iostream>` `#include`s `<string>` and `<vector>`.

- With D and E, `<string>` `#include`s `<algorithm>`.

- With all five implementations, `<set>` `#include`s `<functional>`.

Except for the case of `<set>` `#include`ing `<functional>`, I didn’t find a way to get a program with a missing header past implementation B. According to Murphy’s Law, then, you will always develop under a platform like A, C, D, or E and you will always be porting to a platform like B, especially when the pressure for the port is greatest and the time to accomplish it is least. Naturally.

But don’t blame your compilers or library implementations for your porting woes. It’s your fault if you’re missing required headers. Any time you refer to elements of namespace `std`, you are responsible for having `#include`d the appropriate headers. If you omit them, your code might compile anyway, but you’ll still be missing necessary headers, and other STL platforms may justly reject your code.

To help you remember what’s required when, here’s a quick summary of what’s in each standard STL-related header:

- Almost all the containers are declared in headers of the same name, i.e., `vector` is declared in `<vector>`, `list` is declared in `<list>`, etc. The exceptions are `<set>` and `<map>`. `<set>` declares both `set` and `multiset`, and `<map>` declares both `map` and `multimap`.

- All but four algorithms are declared in `<algorithm>`. The exceptions are `accumulate` (see [Item 37](./item-37.md)), `inner_product`, `adjacent_difference`, and `partial_sum`. Those algorithms are declared in `<numeric>`.

- Special kinds of iterators, including `istream_iterator`s and `istreambuf_iterators` (see [Item 29](./item-29.md)), are declared in `<iterator>`.

- Standard functors (e.g., `less<T>`) and functor adapters (e.g., `not1`, `bind2nd`) are declared in `<functional>`.

Any time you use any of the components in a header, be sure to provide the corresponding `#include` directive, even if your development platform lets you get away without it. Your diligence will pay off in reduced stress when you find yourself porting to a different platform.
