# Item 22: Avoid in-place key modification in set and multiset.

The motivation for this Item is easy to understand. Like all the standard associative containers, `set` and `multiset` keep their elements in sorted order, and the proper behavior of these containers is dependent on their remaining sorted. If you change the value of an element in an associative container (e.g., change a 10 to a 1000), the new value might not be in the correct location, and that would break the sortedness of the container. Simple, right?

It’s especially simple for `map` and `multimap`, because programs that attempt to change the value of a key in these containers won’t compile:

```cpp
map<int, string> m;
...
m.begin()->first = 10;               // error! map keys can't be changed

multimap<int, string> mm;
...
mm.begin()->first = 20;              // error! multimap keys can't
                                     // be changed, either
```

That’s because the elements in an object of type `map<K, V>` or `multimap<K, V>` are of type `pair<const K, V>`. Because the type of the key is `const` `K`, it can’t be changed. (Well, you can probably change it if you employ a `const_cast`, as we’ll see below. Believe it or not, sometimes that’s what you <em>want</em> to do.)

But notice that the title of this Item doesn’t mention `map` or `multimap`. There’s a reason for that. As the example above demonstrates, inplace key modification is impossible for `map` and `multimap` (unless you use a cast), but it may be possible for `set` and `multiset`. For objects of type `set<T>` or `multiset<T>`, the type of the elements stored in the container is simply `T`, not `const T`. Hence, the elements in a `set` or `multiset` may be changed anytime you want to. No cast is required. (Actually, things aren’t quite that straightforward, but we’ll come to that presently. There’s no reason to get ahead of ourselves. First we crawl. Later we crawl on broken glass.)

Let us begin with an understanding of why the elements in a `set` or `multiset` aren’t `const`. Suppose we have a class for employees:

```cpp
class Employee {
public:
  ...
  const string& name() const;                  // get employee name
  void setName(const string& name);            // set employee name

  const string& title() const;                 // get employee title
  void setTitle(const string& title);          // set employee title

  int idNumber() const;                        // get employee ID number
  ...
};
```

As you can see, there are various bits of information we can get about employees. Let us make the reasonable assumption, however, that each employee has a unique ID number, a number that is returned by the `idNumber` function. To create a `set` of employees, then, it could easily make sense to order the set by ID number only, like this:

```cpp
struct IDNumberLess:
  public binary_function<Employee, Employee, bool> {    // see Item 40

  bool operator()(const Employee& lhs,
                  const Employee& rhs) const
  {
    return lhs.idNumber() < rhs.idNumber();
  }

};

typedef set<Employee, IDNumberLess> EmpIDSet;

EmpIDSet se;                                            // se is a set of employees
                                                        // sorted by ID number
```

Practically speaking, the employee ID number is the <em>key</em> for the elements in this `set`. The rest of the employee data is just along for the ride. That being the case, there’s no reason why we shouldn’t be able to change the title of a particular employee to something interesting. Like so:

```cpp
Employee selectedID;                         // variable to hold employee
                                             // with selected ID number
...

EmpIDSet::iterator i = se.find(selectedID);
if (i != se.end()) {
  i->setTitle("Corporate Deity");            // give employee new title;
}                                            // this shouldn't compile —
                                             // see next page for why
```

Because all we’re doing here is changing an aspect of an employee that is unrelated to the way the set is sorted (a <em>non-key</em> part of the employee), this code can’t corrupt the set. That’s why it’s reasonable. But such reasonable code precludes having the elements of a `set`/`multiset` be `const`. And that’s why they aren’t.

Why, you might wonder, doesn’t the same logic apply to the keys in `map`s and `multimap`s? Wouldn’t it make sense to create a map from employees to, say, the country in which they live, a map where the comparison function was `IDNumberLess`, just as in the previous example? And given such a map, wouldn’t it be reasonable to change an employee’s title without affecting the employee’s ID number, just as in the previous example?

To be brutally frank, I think it would. Being equally frank, however, it doesn’t matter what I think. What matters is what the Standardization Committee thought, and what it thought is that `map`/`multimap` keys should be `const` and `set`/`multiset` values shouldn’t be.

Because the values in a `set` or `multiset` are not `const`, attempts to change them may compile. The purpose of this Item is to alert you that if you do change an element in a `set` or `multiset`, you must be sure not to change a <em>key part</em> — a part of the element that affects the sortedness of the container. If you do, you may corrupt the container, using the container will yield undefined results, and it will be your fault. On the other hand, this constraint applies only to the key parts of the contained objects. For all other parts of the contained elements, it’s open season; change away!

Except for the broken glass. Remember the broken glass I referred to earlier? We’re there now. Grab some bandages and follow me.

Even if `set` and `multiset` elements aren’t `const`, there are ways for implementations to keep them from being modified. For example, an implementation could have `operator*` for a `set<T>::iterator` return a `const T&`. That is, it could have the result of dereferencing a `set` iterator be a reference-to-`const` element of the set. Under such an implementation, there’d be no way to modify `set` or `multiset` elements, because all the ways of accessing the elements would add a `const` before letting you at them.

Are such implementations legal? Arguably yes. And arguably no. The Standard is inconsistent in this area, and in accord with Murphy’s Law, different implementers have interpreted it in different ways. The result is that it’s not uncommon to find STL implementations where this code compiles and others where it does not:

```cpp
EmpIDSet se;                           // as before, se is a set of employees
                                       // sorted by ID number

Employee selectedID;                   // as before, selectedID is a dummy
                                       // employee with the selected ID
                                       // number
...

EmpIDSet::iterator i = se.find(selectedID);
if (i != se.end()) {
  i->setTitle("Corporate Deity");      // some STL implementations
}                                      // accept this line, others reject it
```

Because of the equivocal state of the Standard and the differing interpretations it has engendered, code that attempts to modify elements in a `set` or `multiset` isn’t portable.†

So where do we stand? Encouragingly, things aren’t complicated:

- If portability is not a concern, you want to change the value of an element in a `set` or `multiset`, and your STL implementation will let you get away with it, go ahead and do it. Just be sure not to change a key part of the element, i.e., a part of the element that could affect the sortedness of the container.

- If you value portability, assume that the elements in `set`s and `multiset`s cannot be modified, at least not without a cast.

Ah, casts. We’ve seen that it can be entirely reasonable to change a non-key portion of an element in a `set` or a `multiset`, so I feel compelled to show you how to do it. How to do it correctly and portably, that is. It’s not hard, but it requires a subtlety too many programmers overlook: you must cast to a <em>reference</em>. As an example, look again at the `setTitle` call we just saw that failed to compile under some implementations:

```cpp
EmpIDSet::iterator i = se.find(selectedID);
if (i != se.end()) {
  i->setTitle("Corporate Deity");       // some STL implementations will
}                                       // reject this line because *i is const
```

To get this to compile and behave correctly, we must cast away the constness of `*i`. Here’s the correct way to do it:

```cpp
if (i != se.end()) {                                        // cast away
  const_cast<Employee&>(*i).setTitle("Corporate Deity");    // constness
}                                                           // of *i
```

This takes the object pointed to by `i`, tells your compilers to treat the result of the cast as a reference to a (non-`const`) `Employee`, then invoke `setTitle` on the reference. Rather than explain why this works, I’ll explain why an alternative approach fails to behave the way people often expect it to.

Many people come up with this code,

```cpp
if (i != se.end()) {                                          // cast *i
  static_cast<Employee>(*i).setTitle("Corporate Deity");      // to an
}                                                             // Employee
```

which is equivalent to the following:

```cpp
if (i != se.end()) {                                      // same as above,
  ((Employee)(*i)).setTitle("Corporate Deity");           // but using C
}                                                         // cast syntax
```

Both of these compile, and because these are equivalent, they’re wrong for the same reason. At runtime, they don’t modify `*i`! In both cases, the result of the cast is a temporary anonymous object that is a <em>copy</em> of `*i`, and `setTitle` is invoked on the anonymous object, not on `*i`! `*i` isn’t modified, because `setTitle` is never invoked on that object, it’s invoked on a <em>copy</em> of that object. Both syntactic forms are equivalent to this:

```cpp
  if (i != se.end()) {
    Employee tempCopy(*i);                    // copy *i into tempCopy
    tempCopy.setTitle("Corporate Deity");     // modify tempCopy
  }
```

Now the importance of a cast to a reference should be clear. By casting to a reference, we avoid creating a new object. Instead, the result of the cast is a reference to an <em>existing</em> object, the object pointed to by `i`. When we invoke `setTitle` on the object indicated by the reference, we’re invoking `setTitle` on `*i`, and that’s exactly what we want.

What I’ve just written is fine for `set`s and `multiset`s, but when we turn to `map`s and `multimap`s, the plot thickens. Recall that a `map<K, V>` or a `multimap<K, V>` contains elements of type `pair<const K, V>`. That `const` means that the first component of the pair is <em>defined</em> to be `const`, and <em>that</em> means that attempts to modify it (even after casting away its constness) are undefined. If you’re a stickler for following the rules laid down by the Standard, you’ll <em>never</em> try to modify an object serving as a key to a `map` or `multimap`.

You’ve surely heard that casts are dangerous, and I hope this book makes clear that I believe you should avoid them whenever you can. To perform a cast is to shuck temporarily the safety of the type system, and the pitfalls we’ve discussed exemplify what can happen when you leave your safety net behind.

Most casts can be avoided, and that includes the ones we’ve just considered. If you want to change an element in a `set`, `multiset`, `map`, or `multimap` in a way that always works and is always safe, do it in five simple steps:

1. Locate the container element you want to change. If you’re not sure of the best way to do that, [Item 45](./item-45.md) offers guidance on how to perform an appropriate search.

2. Make a copy of the element to be modified. In the case of a `map` or `multimap`, be sure not to declare the first component of the copy `const`. After all, you want to change it!

3. Modify the copy so it has the value you want to be in the container.

4. Remove the element from the container, typically via a call to `erase` (see [Item 9](./item-09.md)).

5. Insert the new value into the container. If the location of the new element in the container’s sort order is likely to be the same or adjacent to that of the removed element, use the “hint” form of `insert` to improve the efficiency of the insertion from logarithmic-time to amortized constant-time. Use the iterator you got from Step 1 as the hint.

Here’s the same tired employee example, this time written in a safe, portable manner:

```cpp
EmpIDSet se;                       // as before, se is a set of employees
                                   // sorted by ID number

Employee selectedID;               // as before, selectedID is a dummy
                                   // employee with the desired ID number
...

EmpIDSet::iterator i =
  se.find(selectedID);             // Step 1: find element to change

if (i != se.end()) {
  Employee e(*i);                  // Step 2: copy the element

  e.setTitle("Corporate Deity");   // Step 3: modify the copy

  se.erase(i++);                   // Step 4: remove the element;
                                   // increment the iterator to maintain
                                   // its validity (see Item 9)

  se.insert(i, e);                 // Step 5: insert new value; hint that its
                                   // location is the same as that of the
}                                  // original element
```

You’ll excuse my putting it this way, but the <em>key</em> thing to remember is that with `set` and `multiset`, if you perform any in-place modifications of container elements, you are responsible for making sure that the container remains sorted.

> † The Standardization Committee has since clarified that elements in a `set` or `map` should not be modifiable without a cast. However, versions of the STL implemented prior to this clarification continue to be used, so, practically speaking, the material in this Item continues to apply.
