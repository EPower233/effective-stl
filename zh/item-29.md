# 第29条：对于逐个字符的输入请考虑使用`istreambuf_iterator`。

假如你想把一个文本文件的内容复制到一个`string`对象中，以下的代码看上去是一种合理的解决方案：

```cpp
ifstream inputFile("interestingData.txt");
string   fileData((istream_iterator<char>(inputFile)),  // 将inputFile读入
                  istream_iterator<char>());            // fileData；为什么
                                                        // 这是不正确的，请看
                                                        // 下文解释；关于该语
                                                        // 句的一条警告，请参
                                                        // 阅第6条
```

你应该会很快意识到这段代码并没有把文件中的空白字符复制到`string`对象中。因为`istream_iterator`使用`operator>>`函数来完成实际的读操作，而默认情况下`operator>>`函数会跳过空白字符。

假定你希望保留空白字符，那么所需要做的工作是改写这种默认行为，只要清除输入流的skipws标志即可：

```cpp{2}
ifstream inputFile("interestingData.txt");
inputFile.unsetf(ios::skipws);     // 禁止忽略inputFile中的空格
string fileData((istream_iterator<char>(inputFile)),
                istream_iterator<char>());
```

现在，inputFile中的所有字符都会被复制到fileData中。

然而，你可能会发现整个复制过程远不及你希望的那般快。`istream_iterator`内部使用的`operator>>`函数实际上执行了格式化的输入，这意味着你每调用一次`operator>>`操作符，它都要执行许多附加的操作：一个内部的sentry对象的构造和析构（sentry是在调用`operator>>`的过程中进行设置和清理行为的特殊iostream对象）；检查那些可能会影响其行为的流标志（比如skipws）；检查所有可能发生的读取错误；如果遇到错误的话，还需要检查输入流的异常屏蔽标志以决定是否抛出相应的异常。这些操作对于格式化的输入来说是非常重要的行为，但如果你只是想从输入流中读出下一个字符的话，它们就显得有点多余了。

有一种更为有效的途径，那就是使用STL中最为神秘的法宝之一：`istreambuf_iterator`。`istreambuf_iterator`的使用方法与`istream_iterator`大致相同，但是`istream_iterator<char>`对象使用`operator>>`从输入流中读取单个字符，而`istreambuf_iterator<char>`则直接从流的缓冲区中读取下一个字符。（更为特殊的是，`istreambuf_iterator<char>`对象从一个输入流istream s中读取下一个字符的操作是通过s.`rdbuf()`-&gt;`sgetc()`来完成的。）

为了使用`istreambuf_iterator`，我们需要修改前面的读取文件的代码，而且做法非常简单。大多数Visual Basic程序员至多试验两次就可以做到正确无误了：

```cpp{2,3}
ifstream inputFile("interestingData.txt");
string   fileData((istreambuf_iterator<char>(inputFile)),
                  istreambuf_iterator<char>());
```

请注意，这一次我们用不着清除输入流的skipws标志，因为`istreambuf_iterator`不会跳过任何字符，它只是简单地取回流缓冲区中的下一个字符，而不管它们是什么字符。

与`istream_iterator`相比，使用`istreambuf_iterator`的方案要快得多——我执行的一个简单测试表明，速度提高了近40％，当然，不同的STL实现其速度提高也会有所不同。而且，随着时间的推移，这种速度的提升可能会更加明显。由于`istreambuf_iterator`存在于STL中一个很少被访问的角落里，所以，大多数的STL实现者并没有花费更多的时间对它进行优化。例如，在我所使用的一个STL实现中，对于一次基本的测试，使用`istreambuf_iterator`仅仅比使用`istream_iterator`快5％左右。很显然，对于这样的实现，`istreambuf_iterator`的性能仍然有很大的提升空间。

如果你需要从一个输入流中逐个读取字符，那么就不必使用格式化输入；如果你关心的是读取流的时间开销，那么使用`istreambuf_iterator`取代`istream_iterator`只是多输入了3个字符，却可以获得明显的性能改善。对于非格式化的逐个字符输入过程，你总是应该考虑使用`istreambuf_iterator`。

同样地，对于非格式化的逐个字符输出过程，你也应该考虑使用`ostreambuf_iterator`。它可以避免因使用`ostream_iterator`而带来的额外负担（但同时也损失了格式化输出的灵活性），从而具有更为优越的性能。
