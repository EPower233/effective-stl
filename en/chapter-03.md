# Chapter 3: Associative Containers

Somewhat like the polychromatic horse in <em>The Wizard of Oz</em> movie, the associative containers are creatures of a different color. True, they share many characteristics with the sequence containers, but they differ in a number of fundamental ways. For example, they automatically keep themselves sorted; they view their contents through the lens of equivalence instead of equality; `set`s and `map`s reject duplicate entries; and `map`s and `multimap`s generally ignore half of each object they contain. Yes, the associative containers are containers, but if you’ll excuse my likening `vector`s and `string`s to Kansas, we are definitely not in Kansas any more.

In the Items that follow, I explain the critical notion of equivalence, describe an important restriction on comparison functions, motivate custom comparison functions for associative containers of pointers, discuss the official and practical sides of key `const`ness, and offer advice on improving the efficiency of associative containers.

At the end of the chapter, I examine the STL’s lack of containers based on hash tables, and I survey two common (nonstandard) implementations. Though the STL proper doesn’t offer hash tables, you need not write your own or do without. High-quality implementations are readily available.
