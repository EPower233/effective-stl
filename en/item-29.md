# Item 29: Consider istreambuf&#95;iterators for character-by-character input.

Let’s suppose you’d like to copy a text file into a `string` object. This seems like a pretty reasonable way to do it:

```cpp
ifstream inputFile("interestingData.txt");

string fileData((istream_iterator<char>(inputFile)), // read inputFile into
               istream_iterator<char>());            // fileData; see below
                                                     // for why this isn't
                                                     // quite right, and see
                                                     // Item 6 for a warning
                                                     // about this syntax
```

It wouldn’t take long before you’d notice that this approach fails to copy whitespace in the file into the string. That’s because `istream_iterator`s use `operator>>` functions to do the actual reading, and, by default, `operator>>` functions skip whitespace.

Assuming you’d like to retain the whitespace, all you need to do is override the default. Just clear the `skipws` flag for the input stream:

```cpp
ifstream inputFile("interestingData.txt");

inputFile.unsetf(ios::skipws);                  // disable the skipping of
                                                // whitespace in inputFile

string fileData((istream_iterator<char>(inputFile)),
               istream_iterator<char>());
```

Now all the characters in `inputFile` are copied into `fileData`.

Alas, you may discover that they aren’t copied as quickly as you’d like. The `operator>>` functions on which `istream_iterator`s depend perform formatted input, and that means they must undertake a fair amount of work on your behalf each time you call one. They have to create and destroy `sentry` objects (special iostream objects that perform setup and cleanup activities for each call to `operator>>`), they have to check stream flags that might affect their behavior (e.g., `skipws`), they have to perform comprehensive checking for read errors, and, if they encounter a problem, they have to check the stream’s exception mask to determine whether an exception should be thrown. Those are all important activities if you’re performing formatted input, but if all you want to do is grab the next character from the input stream, it’s overkill.

A more efficient approach is to use one of the STL’s best kept secrets: `istreambuf_iterator`s. You use `istreambuf_iterator`s like `istream_iterator`s, but where `istream_iterator<char>` objects use `operator>>` to read individual characters from an input stream, `istreambuf_iterator<char>` objects go straight to the stream’s buffer and read the next character directly. (More specifically, an `istreambuf_iterator<char>` object reading from an istream `s` will call `s.rdbuf()->sgetc()` to read `s`’s next character.)

Modifying our file-reading code to use `istreambuf_iterator`s is so easy, most Visual Basic programmers need no more than two tries to get it right:

```cpp
ifstream inputFile("interestingData.txt");

string fileData((istreambuf_iterator<char>(inputFile)),
               istreambuf_iterator<char>());
```

Notice how there’s no need to “unset” the `skipws` flag here. `istreambuf_iterator`s never skip any characters. Whatever’s next in the stream buffer, that’s what they grab.

Compared to `istream_iterator`s, they grab it quickly — up to 40% faster in the simple benchmarks I performed, though don’t be surprised if your mileage varies. Don’t be surprised if the speed advantage increases over time, too, because `istreambuf_iterator`s inhabit a seldomvisited corner of the STL where implementers haven’t yet spent a lot of time on optimizations. For example, in one implementation I used, `istreambuf_iterator`s were only about 5% faster than `istream_iterator`s on my primitive tests. Such implementations clearly have lots of room to streamline their `istreambuf_iterator` implementations.

If you need to read the characters in a stream one by one, you don’t need the power of formatted input, and you care about how long it takes to read the stream, typing three extra characters per iterator is a small price to pay for what is often a significant increase in performance. For unformatted character-by-character input, you should always consider `istreambuf_iterator`s.

While you’re at it, you should also consider `ostreambuf_iterator`s for the corresponding unformatted character-by-character output operations. They avoid the overhead (and flexibility) of their `ostream_iterator` cousins, so they generally outperform them, too.
