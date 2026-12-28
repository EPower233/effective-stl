# 致谢

我差不多用了两年时间才真正对STL有所认识，同时设计了一门关于STL的培训课程以及著写了本书，在此过程中，我得到了来自许多途径的帮助。在所有的帮助中，有两个尤其重要。一个是Mark Rodgers，当我设计培训材料的时候，Mark总是自愿审查这些材料，而且，我从他身上学到的关于STL的知识，比从其他任何人身上学到的要多得多。他还担当了本书的技术审稿人，给出了许多富有洞察力的意见和建议，几乎每一个条款都得益于他的这些意见和建议。

另一个重要的信息来源是几个与C++有关的Usenet新闻组，尤其是comp.lang.c++.moderated("clcm")、comp.std.c++和microsoft.`public`.vc.stl。有十多年时间，我总是依靠参与像这样的新闻组，来解答我自己的问题，以及审视我的各种思考。很难想象，如果没有这些新闻组，我会怎么做。无论是为了这本书，还是我过去的C++出版物，我都要深深地感谢Usenet社群所提供的帮助。

我对于STL的理解受到了众多出版物的影响，其中最重要的已列在本书后面的参考文献中。尤其让我受益良多的是Josuttis的The C++ Standard Library<sup>[［3］](references.md#ref-3)</sup>。

本书基本上是许多人的见解和经验的一份总结，尽管其中也有我自己的一些想法。我曾经试图记述下我是在哪里学到的哪些内容，但是这项任务做起来是毫无希望的，因为每一个条款都包含了很长一段时间中从各种途径获得的信息。下面的叙述是不完整的，但这已经是竭尽我所能了。请注意，我这里的目标是，总结一下我是在哪里首先得到了一个想法或者学到了一项技术，而并非该想法或技术最初是从哪儿发展起来的，或者由谁提出来的。

在[第1条](item-01.md)中，我的见解“基于节点的容器为事务语义提供了更好的支持”建立在Josuttis的The C++ Standard Library<sup>[［3］](references.md#ref-3)</sup>的5.11.2节的基础之上。[第2条](item-02.md)包含的一个例子来自于Mark Rodgers的关于`typedef`如何在分配子改变的情况下能有所帮助的论述。[第5条](item-05.md)得到了Reeves在C++ Report上的专栏“STL Gotchas”<sup>[［17］](references.md#ref-17)</sup>的启发。[第8条](item-08.md)来源于Sutter的Exceptional C++中的第37条，以及Kevin Henney提供的关于“`auto_ptr`的容器在实践中如何未能工作”的重要细节。Matt Austern在Usenet的帖子中提供了一些关于分配子何时有用的例子，我把他的例子包含在[第11条](item-11.md)中。[第12条](item-12.md)建立在SGI STL Web站点<sup>[［21］](references.md#ref-21)</sup>上关于线程安全性的讨论的基础之上。[第13条](item-13.md)中关于在多线程环境下引用计数技术性能问题的材料来自于Sutter在这个话题上的文章<sup>[［20］](references.md#ref-20)</sup>。[第15条](item-15.md)的想法来自于Reeves在C++ Report上的专栏“Using Standard `string` in the Real World, Part 2”<sup>[［18］](references.md#ref-18)</sup>。在[第16条](item-16.md)中，Mark Rodgers提出了我所展示的技术，让一个C API将数据直接写到一个`vector`中。[第17条](item-17.md)包含了Siemel Naran和Carl Barron在Usenet上张贴的信息。我“偷”了Sutter在C++ Report上的专栏“When Is a Container Not a Container?”<sup>[［12］](references.md#ref-12)</sup>作为[第18条](item-18.md)。在[第20条](item-20.md)中，Mark Rodgers贡献了“通过一个解引用函数子把一个指针转换成一个对象”的想法，Scott Lewandowski提出了我所展示的Dereference Less的版本。[第21条](item-21.md)起源于Doug Harrison张贴在microsoft.`public`.vc.stl上的内容，但是，将该条款的焦点限定在等值上的决定则是我自己做出的。[第22条](item-22.md)则建立在Sutter在C++ Report上的专栏“Standard Library News: sets and maps”<sup>[［13］](references.md#ref-13)</sup>的基础之上；Matt Austern帮助我理解了标准化委员会的Library Issue #103的状况。[第23条](item-23.md)得到了Austern在C++ Report上的文章“Why you Shouldn't User `set`—and What to Use Instead”<sup>[［15］](references.md#ref-15)</sup>的启发；David Smallberg为我的DataCompare实现做了更为精细的加工。我介绍的Dinkumware散列容器建立在Plauger在C/C++ Users Journal上的专栏“Hash Tables”<sup>[［16］](references.md#ref-16)</sup>的基础之上。Mark Rodgers并不赞成[第26条](item-26.md)的全部建议，但是该条款原先的一个动机是，他观察到有些容器的成员函数只接收`iterator`类型的实参。我选择[第29条](item-29.md)是因为Usenet上Matt Austern和James Kanze所参与的一些讨论，同时我也受到了Kreft和Langer发表在C++ Report上的文章“A Sophisticated Implementation of User-Defined Inserters and Extractors”<sup>[［25］](references.md#ref-25)</sup>的影响。[第30条](item-30.md)是由于Josuttis在The C++ Standard Library<sup>[［3］](references.md#ref-3)</sup>的5.4.2节中的讨论。在[第31条](item-31.md)中，Marco Dalla Gasperina贡献了利用`nth_element`来计算中间值的示例用法，通过该算法来找到百分比的用法则直接来自于Stroustrup的The C++ Programming Language<sup>[［7］](references.md#ref-7)</sup>的18.7.1节。[第31条](item-31.md)受到了Josuttis在The C++ Standard Library<sup>[［3］](references.md#ref-3)</sup>的5.6.1节中的材料的影响。[第35条](item-35.md)起源于Austern在C++ Report上的专栏“How to Do Case-Insensitive String Comparison”<sup>[［11］](references.md#ref-11)</sup>，而且James Kanze以及John Potter的clcm帖子帮助我加深了对于所涉及的各个问题的理解。我在[第36条](item-36.md)中所展示的`copy_if`实现，来自于Stroustrup的The C++ Programming Language<sup>[［7］](references.md#ref-7)</sup>。[第37条](item-37.md)在很大程度上得到了Josuttis的多份出版物的启发，他在The C++ Standard Library<sup>[［3］](references.md#ref-3)</sup>、Standard Library Issue #92，以及在其C++ Report的文章“Predicates vs. Function Objects”<sup>[［14］](references.md#ref-14)</sup>中讲述了关于“stateful predicates”的内容。在我的介绍中，我使用了他的例子，并且推荐了他提出的一种方案，不过，我使用了自己的术语“纯函数”。Matt Austern证实了我在[第41条](item-41.md)中关于术语`mem_fun`和`mem_fun_ref`的历史的猜测。[第42条](item-42.md)可以追溯到当我考虑是否可以违反该指导原则时，我从Mark Rodgers处得到的一份演讲稿。Mark Rodgers也贡献了[第44条](item-44.md)中的见解：在`map`和`multimap`上的非成员搜索操作会检查每个元素的两个组件，而成员搜索操作只检查每个元素的第一个组件（键）。[第45条](item-45.md)包含了众多clcm发帖者贡献的信息，其中包括John Potter、Marcin Kasperski、Pete Becker、Dennis Yelle和David Abrahams。David Smallberg提醒我，在执行基于等价性的搜索，以及在排序的序列容器上进行计数时，要注意`equal_range`的用法。Andrei Alexandrescu帮助我更好地理解了[第50条](item-50.md)中讲述的“指向引用的引用”问题所发生的条件；针对此问题，我在Mark Rodgers所提供的例子（在Boost Web站点<sup>[［22］](references.md#ref-22)</sup>）的基础上，也模仿了一个类似的例子。

显然，附录A中的材料应该归功于Matt Austern。我感谢他不仅允许我将这些材料包含到本书中，而且他亲自对这些材料做了调整，使其更适合于本书。

好的技术书籍要求在出版前经过全面的检查，我有幸得益于一群天才的技术审稿人所提供的大量精辟的建议。Brian Kernighan和Cliff Green在很早的时候就根据本书的部分草稿提出了他们的建议，而下述人员则仔细检查了本书的完整原稿：Doug Harrison、Brian Kernighan、Tim Johnson、Francis Glassborow、Andrei Alexandrescu、David Smallberg、Aaron Campbell、Jared Manning、Herb Sutter、Stephen Dewhurst、Matt Austern、Gillmer Derge、Aaron Moore、Thomas Becker、Victor Von，当然还有Mark Rodgers。Katrina Avery为本书做了内容审查。

在准备一本书时，最为复杂的一项工作是寻找到好的技术审稿人。我要感谢John Potter为我引荐了Jared Manning和Aaron Campbell。

Herb Sutter很痛快地答应了帮助我在Microsoft Visual Studio.NET的beta版基础上编译和运行一些STL测试程序，并且将程序的行为记录下来，而Leor Zolman则承担了测试本书中所有代码的艰巨任务。当然，任何遗留下来的错误都是我的过错，不是Herb或者Leor的责任。

Angelika Langer使我看清了STL函数对象某些方面的中间状态。本书并没有过多地介绍函数对象，也许我应该多讲述一些这方面的内容，但是，凡是本书中讲到的内容极可能是正确的，至少我希望如此。

本书的印刷比以前的印刷要好得多，因为有一些目光敏锐的读者将问题指出来，所以我有机会解决这些问题，他们是：Jon Webb、Michael Hawkins、Derek Price和Jim Scheller。我要感谢他们，正是他们的帮助改进了Effective STL的印刷。

我在Addison-Wesley的合作者包括John Wait（我的编辑，现在也是一位资深的副总裁）、Alicia Carey和Susannah Buzard（他的第n位和n＋1位助手）、John Fuller（产品协调人）、Larin Hansen（封面设计）、Jason Jones（全才的技术高手，尤其是在Adobe开发的“恐怖”排版软件方面）、Marty Rabinowitz（以上人员的老板，但是他自己也工作），以及Curt Johnson、Chanda Leary-Coutu和Robin Bruce（市场人才，但仍然十分友善）。

是Abbi Staley让我觉得周日的午餐是一种美好的享受。

我的妻子Nancy一直以来对我的研究和写作抱着宽容的态度，在这本书之前还有6本书和一张CD，她不仅容忍了我的工作，而且在我最需要支持的时候，还给了我鼓励。她一直在提醒我，除了C++和软件，生活中还有很多很多东西。

然后是我们的小狗Persephone。当我写到这里的时候，她已经到6岁生日了。今天晚上，她和Nancy，还有我，将去Baskin-Robbins吃冰淇淋。Persephone将吃香草味的。盛上一勺，放在杯子里，打包带走。
