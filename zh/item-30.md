# 第30条：确保目标区间足够大。

当有新的对象（通过`insert`、`push_front`、`push_back`等）被加入进来的时候，STL容器会自动扩充存储空间以容纳这些对象。这是一个非常不错的特性，以至于许多程序员会误以为STL容器总是能够正确地管理它的存储空间，而不用他们操心。可惜事实并非如此！

当程序员希望向容器中添加新的对象，却未能选用正确的方法来表达他们的愿望的时候，问题就来了。这里有一个非常常见的例子：

```cpp
int transmogrify(int x);                // 该函数根据x生成一个新的值

vector<int> values;
...                                     // 在values中存入一些值
vector<int> results;                    // 将transmogrify作用在values
transform(values.begin(), values.end(), // 的每个对象上，并把返回值追加在
          results.end(),                // results的末尾。
          transmogrify);                // 这段代码有一个错误！
```

在这个例子中，`transform`的任务是，对values的每个元素调用transmogrify，并且将结果写到从results.`end()`开始的目标区间中。与其他使用目标区间的算法类似，`transform`通过赋值操作将结果写到目标区间中。于是，`transform`首先以values\[0\]为参数调用transmogrify，并将结果赋给\*result.`end()`。然后，再以values\[1\]为参数调用transmogrify，并将结果赋给\*(results.`end()`+1)。这可能会引起灾难性的后果！因为在\*results.`end()`中并没有对象，\*(results.`end()`+1）就更没有对象了。这种`transform`调用是错误的，因为它导致了对无效对象的赋值操作。（[第50条](item-50.md)将会解释调试版本的STL实现是如何在运行时检测到这种问题的。）

犯这种错误的程序员总是希望它们所调用的算法的结果会被插入到目标容器中。如果这正是你所希望的，那么你必须向STL明确表达你的意图。STL只是个类库而已，它可不是你肚子里的蛔虫。在上面的例子中，如果你希望告诉STL“请将`transform`的结果添加到results容器的末尾”，那么你就需要通过调用`back_inserter`生成一个迭代器来指定目标区间的起始位置：

```cpp
vector<int> results;                    // 将transmogrify作用在values
transform(values.begin(), values.end(), // 的每个对象上，并将返回值插入到
          back_inserter(results),       // results的末尾
          transmogrify);
```

在内部，`back_inserter`返回的迭代器将使得`push_back`被调用，所以`back_inserter`可适用于所有提供了`push_back`方法的容器（例如，所有的标准序列容器：`vector`、`string`、`deque`和`list`）。如果需要让一个算法在容器的头部而不是尾部插入对象，则你可以使用`front_inserter`。`front_inserter`在内部利用了`push_front`，所以`front_inserter`仅适用于那些提供了`push_front`成员函数的容器（如`deque`和`list`）。

```cpp{2,4}
...                                     // 同前
list<int> results;                      // 现在results是一个list
transform(values.begin(), values.end(), // 将transform的结果以逆向顺序
          front_inserter(results),      // 插入到results的头部
          transmogrify);
```

由于`front_inserter`将通过`push_front`来加入每个对象，所以这些对象在results中的顺序将会与在values中的顺序相反。这正是为什么`front_inserter`不如`back_inserter`常用的原因之一。另一个原因是，`vector`并没有提供`push_front`方法，所以无法针对`vector`使用`front_inserter`。

如果你希望`transform`把输出结果存放在results的前端，同时保留它们在values中原有的顺序，那么你只需按相反顺序遍历values即可：

```cpp{2}
list<int> results;                        // 同前
transform(values.rbegin(), values.rend(), // 将transform的结果插入到
          front_inserter(results),        // results的头部，并保持对象
          transmogrify);                  // 的相对顺序
```

如你所见，使用`front_inserter`导致算法将结果插入到容器的头部，而`back_inserter`则导致算法将结果插入到容器的尾部。那么显而易见，inserter将用于把算法的结果插入到容器中的特定位置上：

```cpp{6}
vector<int> values;                     // 同前
...
vector<int> results;                    // 同前，只是在调用transform之前，
...                                     // 先在results中加入了一些数据
transform(values.begin(), values.end(),
          inserter(results, results.begin() + results.size() / 2),
          transmogrify);                // 将transmogrify的结果插入到
                                        // results 容器的中间位置上
```

无论选择使用`back_inserter`、`front_inserter`还是inserter，算法的结果都会被逐个地插入到目标区间中。[第5条](item-05.md)解释了这种插入方式对于连续内存的容器（`vector`、`string`和`deque`）效率并不理想。但是，如果该算法执行的是插入操作，则[第5条](item-05.md)中建议的方案（使用区间成员函数）并不适用。在本例中，`transform`总是逐个地将结果写到目标区间中，你无法改变这种行为方式。

如果插入操作的目标容器是`vector`或者`string`，则你可以遵从[第14条](item-14.md)的建议，预先调用`reserve`，从而可以提高插入操作的性能。在每次执行插入操作的时候，你仍然需要承受因移动元素而带来的开销，但这样做至少可以避免因重新分配容器内存而带来的开销：

```cpp{4}
vector<int> values;                                  // 同上
vector<int> results;
...
results.reserve(results.size() + values.size());     // 在results中为values
                                                     // 预留存储空间
transform(values.begin(), values.end(),
          inserter(results, results.begin() + results.size() / 2),
          transmogrify);                             // 同上，但这次results不需要
                                                     // 重新分配内存空间
```

当使用`reserve`提高一序列连续插入操作的效率的时候，切记`reserve`只是增加了容器的容量，而容器的大小并未改变。当一个算法需要向`vector`或者`string`中加入新元素的时候，即使已经调用了`reserve`，你也必须使用插入型的迭代器（如由`back_inserter`、`front_inserter`或者inserter返回的迭代器）。

为了使这一点更为清晰，下面给出了一种错误的方式来改进本条款开头的例子（需要将values中的数据经过变换之后添加到results的末尾）：

```cpp{6}
vector<int> values;                                // 同上
vector<int> results;
...
results.reserve(results.size() + values.size());   // 同上
transform(values.begin(), values.end(),            // 变换的结果会被写入到
          results.end(),                           // 尚未初始化的内存，
          transmogrify);                           // 结果将是不确定的
```

在以上的代码中，`transform`欣然接受了在results尾部未初始化的内存中进行赋值操作的任务。由于赋值操作总是在两个对象之间而不是在一个对象与一个未初始化的内存块之间进行的，所以一般情况下，这段代码在运行时将会失败。即使凑巧能够完成你所期望的赋值操作，results也不会知道`transform`在它尚未使用的内存空间中“创建”了新的“对象”。也就是说，results容器的大小在`transform`调用的前后并不会改变，并且，它的`end`迭代器仍然指向`transform`被调用之前的位置。由此可见，使用`reserve`但同时又不使用一个插入型的迭代器将会导致算法内部不确定的行为，并且破坏容器的数据一致性。

只要同时使用`reserve`和插入型迭代器就可以正确地解决上述问题：

```cpp{4,6}
vector<int> values;                                // 同上
vector<int> results;
...
results.reserve(results.size() + values.size());   // 同上
transform(values.begin(), values.end(),            // 将变化的结果加入到
          back_inserter(results),                  // results的尾部，同时避
          transmogrify);                           // 免内存的重新分配
```

到现在为止，我一直这样假设：你希望像`transform`这样的算法把结果以新元素的形式插入到容器中。这是很常见的情形，但有时你也许只是希望简单地覆盖容器中已有的元素，而不是插入新的元素。在这种情况下，就不需要插入型的迭代器了，但你仍然要遵从本条款的建议，确保目标区间足以容纳算法的结果。

举例来说，假设希望`transform`覆盖results容器中已有的元素，那么就需要确保results中已有的元素至少和values中的元素一样多。否则，就必须使用`resize`来保证这一点。

```cpp{4,5,6}
vector<int> values;
vector<int> results;
...
if (results.size() < values.size()) {     // 确保results至少
    results.resize(values.size());        // 和values一样大
}
transform(values.begin(), values.end(),   // 覆盖results中的前
          results.begin(),                // values.size()个元素
          transmogrify);
```

或者，也可以先清空results，然后按通常的方式使用一个插入型迭代器：

```cpp{2,5}
...
results.clear();                         // 清除results中的所有元素
results.reserve(values.size());          // 预留足够的空间
transform(values.begin(), values.end(),  // 将transform的结果放
          back_inserter(results),        // 到results中
          transmogrify);
```

本条款讲述了同一个问题的各种变化形式，需要牢记的是：无论何时，如果所使用的算法需要指定一个目标区间，那么必须确保目标区间足够大，或者确保它会随着算法的运行而增大。要在算法执行过程中增大目标区间，请使用插入型迭代器，比如`ostream_iterator`，或者由`back_inserter`、`front_inserter`和inserter返回的迭代器。这些都是你需要记住的。
