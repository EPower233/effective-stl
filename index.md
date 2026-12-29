---
layout: doc
title: "Effective STL"
pageClass: book-frontispiece
sidebar: false
aside: false
outline: false
prev: false
next: false
comment: false
---

<div class="book-folio">
<header class="folio-title">
<figure id="book-cover" class="folio-cover">

![Effective STL 封面](/figures/effective-stl/en/cover.jpeg)

</figure>
<div class="folio-byline">
<span class="folio-edition">中英双语</span>
<h1 lang="en">Effective STL</h1>
<p>有效使用 STL 的 50 个条款</p>
<span class="folio-author" lang="en">Scott Meyers</span>
</div>
<div class="folio-actions">

[从第 1 条读起](zh/item-01.md) [Start with Item 1](en/item-01.md)

</div>
<div id="book-resume"></div>
</header>
<nav id="book-contents" class="folio-index" aria-label="全书目录">
<div class="folio-head">
<h2>全书目录</h2>

[中文目录](zh/index.md) [English contents](en/index.md)

</div>
<div class="folio-entry">
<div class="chapter-pair"><span>01</span><a href="./zh/chapter-01.html">容器</a><a lang="en" href="./en/chapter-01.html">Containers</a></div>
<details>
<summary aria-label="第 01 章，条款 1 至 12">条款 1–12</summary>
<div class="item-pair"><span>01</span><a href="./zh/item-01.html">慎重选择容器类型。</a><a lang="en" href="./en/item-01.html">Choose your containers with care&#46;</a></div>
<div class="item-pair"><span>02</span><a href="./zh/item-02.html">不要试图编写独立于容器类型的代码。</a><a lang="en" href="./en/item-02.html">Beware the illusion of container&#45;independent code&#46;</a></div>
<div class="item-pair"><span>03</span><a href="./zh/item-03.html">确保容器中的对象副本正确而高效。</a><a lang="en" href="./en/item-03.html">Make copying cheap and correct for objects in containers&#46;</a></div>
<div class="item-pair"><span>04</span><a href="./zh/item-04.html">调用empty而不是检查size&#40;&#41;是否为0。</a><a lang="en" href="./en/item-04.html">Call empty instead of checking size&#40;&#41; against zero&#46;</a></div>
<div class="item-pair"><span>05</span><a href="./zh/item-05.html">区间成员函数优先于与之对应的单元素成员函数。</a><a lang="en" href="./en/item-05.html">Prefer range member functions to their single&#45;element counterparts&#46;</a></div>
<div class="item-pair"><span>06</span><a href="./zh/item-06.html">当心C&#43;&#43;编译器最烦人的分析机制。</a><a lang="en" href="./en/item-06.html">Be alert for C&#43;&#43;’s most vexing parse&#46;</a></div>
<div class="item-pair"><span>07</span><a href="./zh/item-07.html">如果容器中包含了通过new操作创建的指针，切记在容器对象析构前将指针delete掉。</a><a lang="en" href="./en/item-07.html">When using containers of newed pointers&#44; remember to delete the pointers before the container is destroyed&#46;</a></div>
<div class="item-pair"><span>08</span><a href="./zh/item-08.html">切勿创建包含auto&#95;ptr的容器对象。</a><a lang="en" href="./en/item-08.html">Never create containers of auto&#95;ptrs&#46;</a></div>
<div class="item-pair"><span>09</span><a href="./zh/item-09.html">慎重选择删除元素的方法。</a><a lang="en" href="./en/item-09.html">Choose carefully among erasing options&#46;</a></div>
<div class="item-pair"><span>10</span><a href="./zh/item-10.html">了解分配子（allocator）的约定和限制。</a><a lang="en" href="./en/item-10.html">Be aware of allocator conventions and restrictions&#46;</a></div>
<div class="item-pair"><span>11</span><a href="./zh/item-11.html">理解自定义分配子的合理用法。</a><a lang="en" href="./en/item-11.html">Understand the legitimate uses of custom allocators&#46;</a></div>
<div class="item-pair"><span>12</span><a href="./zh/item-12.html">切勿对STL容器的线程安全性有不切实际的依赖。</a><a lang="en" href="./en/item-12.html">Have realistic expectations about the thread safety of STL containers&#46;</a></div>
</details>
</div>
<div class="folio-entry">
<div class="chapter-pair"><span>02</span><a href="./zh/chapter-02.html">vector和string</a><a lang="en" href="./en/chapter-02.html">vector and string</a></div>
<details>
<summary aria-label="第 02 章，条款 13 至 18">条款 13–18</summary>
<div class="item-pair"><span>13</span><a href="./zh/item-13.html">vector和string优先于动态分配的数组。</a><a lang="en" href="./en/item-13.html">Prefer vector and string to dynamically allocated arrays&#46;</a></div>
<div class="item-pair"><span>14</span><a href="./zh/item-14.html">使用reserve来避免不必要的重新分配。</a><a lang="en" href="./en/item-14.html">Use reserve to avoid unnecessary reallocations&#46;</a></div>
<div class="item-pair"><span>15</span><a href="./zh/item-15.html">注意string实现的多样性。</a><a lang="en" href="./en/item-15.html">Be aware of variations in string implementations&#46;</a></div>
<div class="item-pair"><span>16</span><a href="./zh/item-16.html">了解如何把vector和string数据传给旧的API。</a><a lang="en" href="./en/item-16.html">Know how to pass vector and string data to legacy APIs&#46;</a></div>
<div class="item-pair"><span>17</span><a href="./zh/item-17.html">使用“swap技巧”除去多余的容量。</a><a lang="en" href="./en/item-17.html">Use “the swap trick” to trim excess capacity&#46;</a></div>
<div class="item-pair"><span>18</span><a href="./zh/item-18.html">避免使用vector&#60;bool&#62;。</a><a lang="en" href="./en/item-18.html">Avoid using vector&#60;bool&#62;&#46;</a></div>
</details>
</div>
<div class="folio-entry">
<div class="chapter-pair"><span>03</span><a href="./zh/chapter-03.html">关联容器</a><a lang="en" href="./en/chapter-03.html">Associative Containers</a></div>
<details>
<summary aria-label="第 03 章，条款 19 至 25">条款 19–25</summary>
<div class="item-pair"><span>19</span><a href="./zh/item-19.html">理解相等（equality）和等价（equivalence）的区别。</a><a lang="en" href="./en/item-19.html">Understand the difference between equality and equivalence&#46;</a></div>
<div class="item-pair"><span>20</span><a href="./zh/item-20.html">为包含指针的关联容器指定比较类型。</a><a lang="en" href="./en/item-20.html">Specify comparison types for associative containers of pointers&#46;</a></div>
<div class="item-pair"><span>21</span><a href="./zh/item-21.html">总是让比较函数在等值情况下返回false。</a><a lang="en" href="./en/item-21.html">Always have comparison functions return false for equal values&#46;</a></div>
<div class="item-pair"><span>22</span><a href="./zh/item-22.html">切勿直接修改set或multiset中的键。</a><a lang="en" href="./en/item-22.html">Avoid in&#45;place key modification in set and multiset&#46;</a></div>
<div class="item-pair"><span>23</span><a href="./zh/item-23.html">考虑用排序的vector替代关联容器。</a><a lang="en" href="./en/item-23.html">Consider replacing associative containers with sorted vectors&#46;</a></div>
<div class="item-pair"><span>24</span><a href="./zh/item-24.html">当效率至关重要时，请在map&#58;&#58;operator&#91;&#93;与map&#58;&#58;insert之间谨慎做出选择。</a><a lang="en" href="./en/item-24.html">Choose carefully between map&#58;&#58;operator&#91;&#93; and map&#58;&#58;insert when efficiency is important&#46;</a></div>
<div class="item-pair"><span>25</span><a href="./zh/item-25.html">熟悉非标准的散列容器。</a><a lang="en" href="./en/item-25.html">Familiarize yourself with the nonstandard hashed containers&#46;</a></div>
</details>
</div>
<div class="folio-entry">
<div class="chapter-pair"><span>04</span><a href="./zh/chapter-04.html">迭代器</a><a lang="en" href="./en/chapter-04.html">Iterators</a></div>
<details>
<summary aria-label="第 04 章，条款 26 至 29">条款 26–29</summary>
<div class="item-pair"><span>26</span><a href="./zh/item-26.html">iterator优先于const&#95;iterator、reverse&#95;iterator以及const&#95;reverse&#95;iterator。</a><a lang="en" href="./en/item-26.html">Prefer iterator to const&#95;iterator&#44; reverse&#95;iterator&#44; and const&#95;reverse&#95;iterator&#46;</a></div>
<div class="item-pair"><span>27</span><a href="./zh/item-27.html">使用distance和advance将容器的const&#95;iterator转换成iterator。</a><a lang="en" href="./en/item-27.html">Use distance and advance to convert a container’s const&#95;iterators to iterators&#46;</a></div>
<div class="item-pair"><span>28</span><a href="./zh/item-28.html">正确理解由reverse&#95;iterator的base&#40;&#41;成员函数所产生的iterator的用法。</a><a lang="en" href="./en/item-28.html">Understand how to use a reverse&#95;iterator’s base iterator&#46;</a></div>
<div class="item-pair"><span>29</span><a href="./zh/item-29.html">对于逐个字符的输入请考虑使用istreambuf&#95;iterator。</a><a lang="en" href="./en/item-29.html">Consider istreambuf&#95;iterators for character&#45;by&#45;character input&#46;</a></div>
</details>
</div>
<div class="folio-entry">
<div class="chapter-pair"><span>05</span><a href="./zh/chapter-05.html">算法</a><a lang="en" href="./en/chapter-05.html">Algorithms</a></div>
<details>
<summary aria-label="第 05 章，条款 30 至 37">条款 30–37</summary>
<div class="item-pair"><span>30</span><a href="./zh/item-30.html">确保目标区间足够大。</a><a lang="en" href="./en/item-30.html">Make sure destination ranges are big enough&#46;</a></div>
<div class="item-pair"><span>31</span><a href="./zh/item-31.html">了解各种与排序有关的选择。</a><a lang="en" href="./en/item-31.html">Know your sorting options&#46;</a></div>
<div class="item-pair"><span>32</span><a href="./zh/item-32.html">如果确实需要删除元素，则需要在remove这一类算法之后调用erase。</a><a lang="en" href="./en/item-32.html">Follow remove&#45;like algorithms by erase if you really want to remove something&#46;</a></div>
<div class="item-pair"><span>33</span><a href="./zh/item-33.html">对包含指针的容器使用remove这一类算法时要特别小心。</a><a lang="en" href="./en/item-33.html">Be wary of remove&#45;like algorithms on containers of pointers&#46;</a></div>
<div class="item-pair"><span>34</span><a href="./zh/item-34.html">了解哪些算法要求使用排序的区间作为参数。</a><a lang="en" href="./en/item-34.html">Note which algorithms expect sorted ranges&#46;</a></div>
<div class="item-pair"><span>35</span><a href="./zh/item-35.html">通过mismatch或lexicographical&#95;compare实现简单的忽略大小写的字符串比较。</a><a lang="en" href="./en/item-35.html">Implement simple case&#45;insensitive string comparisons via mismatch or lexicographical&#95;compare&#46;</a></div>
<div class="item-pair"><span>36</span><a href="./zh/item-36.html">理解copy&#95;if算法的正确实现。</a><a lang="en" href="./en/item-36.html">Understand the proper implementation of copy&#95;if&#46;</a></div>
<div class="item-pair"><span>37</span><a href="./zh/item-37.html">使用accumulate或者for&#95;each进行区间统计。</a><a lang="en" href="./en/item-37.html">Use accumulate or for&#95;each to summarize ranges&#46;</a></div>
</details>
</div>
<div class="folio-entry">
<div class="chapter-pair"><span>06</span><a href="./zh/chapter-06.html">函数子、函数子类、函数及其他</a><a lang="en" href="./en/chapter-06.html">Functors, Functor Classes, Functions, etc.</a></div>
<details>
<summary aria-label="第 06 章，条款 38 至 42">条款 38–42</summary>
<div class="item-pair"><span>38</span><a href="./zh/item-38.html">遵循按值传递的原则来设计函数子类。</a><a lang="en" href="./en/item-38.html">Design functor classes for pass&#45;by&#45;value&#46;</a></div>
<div class="item-pair"><span>39</span><a href="./zh/item-39.html">确保判别式是“纯函数”。</a><a lang="en" href="./en/item-39.html">Make predicates pure functions&#46;</a></div>
<div class="item-pair"><span>40</span><a href="./zh/item-40.html">若一个类是函数子，则应使它可配接。</a><a lang="en" href="./en/item-40.html">Make functor classes adaptable&#46;</a></div>
<div class="item-pair"><span>41</span><a href="./zh/item-41.html">理解ptr&#95;fun、mem&#95;fun和mem&#95;fun&#95;ref的来由。</a><a lang="en" href="./en/item-41.html">Understand the reasons for ptr&#95;fun&#44; mem&#95;fun&#44; and mem&#95;fun&#95;ref&#46;</a></div>
<div class="item-pair"><span>42</span><a href="./zh/item-42.html">确保less&#60;T&#62;与operator&#60;具有相同的语义。</a><a lang="en" href="./en/item-42.html">Make sure less&#60;T&#62; means operator&#60;&#46;</a></div>
</details>
</div>
<div class="folio-entry">
<div class="chapter-pair"><span>07</span><a href="./zh/chapter-07.html">在程序中使用STL</a><a lang="en" href="./en/chapter-07.html">Programming with the STL</a></div>
<details>
<summary aria-label="第 07 章，条款 43 至 50">条款 43–50</summary>
<div class="item-pair"><span>43</span><a href="./zh/item-43.html">算法调用优先于手写的循环。</a><a lang="en" href="./en/item-43.html">Prefer algorithm calls to hand&#45;written loops&#46;</a></div>
<div class="item-pair"><span>44</span><a href="./zh/item-44.html">容器的成员函数优先于同名的算法。</a><a lang="en" href="./en/item-44.html">Prefer member functions to algorithms with the same names&#46;</a></div>
<div class="item-pair"><span>45</span><a href="./zh/item-45.html">正确区分count、find、binary&#95;search、lower&#95;bound、upper&#95;bound和equal&#95;range。</a><a lang="en" href="./en/item-45.html">Distinguish among count&#44; find&#44; binary&#95;search&#44; lower&#95;bound&#44; upper&#95;bound&#44; and equal&#95;range&#46;</a></div>
<div class="item-pair"><span>46</span><a href="./zh/item-46.html">考虑使用函数对象而不是函数作为STL算法的参数。</a><a lang="en" href="./en/item-46.html">Consider function objects instead of functions as algorithm parameters&#46;</a></div>
<div class="item-pair"><span>47</span><a href="./zh/item-47.html">避免产生“直写型”（write&#45;only）的代码。</a><a lang="en" href="./en/item-47.html">Avoid producing write&#45;only code&#46;</a></div>
<div class="item-pair"><span>48</span><a href="./zh/item-48.html">总是包含（&#35;include）正确的头文件。</a><a lang="en" href="./en/item-48.html">Always &#35;include the proper headers&#46;</a></div>
<div class="item-pair"><span>49</span><a href="./zh/item-49.html">学会分析与STL相关的编译器诊断信息。</a><a lang="en" href="./en/item-49.html">Learn to decipher STL&#45;related compiler diagnostics&#46;</a></div>
<div class="item-pair"><span>50</span><a href="./zh/item-50.html">熟悉与STL相关的Web站点。</a><a lang="en" href="./en/item-50.html">Familiarize yourself with STL&#45;related web sites&#46;</a></div>
</details>
</div>
<div class="folio-refs">

[引言](./zh/introduction.md) [参考文献](./zh/references.md) [附录 A](./zh/appendix-a.md) [附录 B](./zh/appendix-b.md) [英文索引](./en/book-index.md)

</div>
</nav>
</div>

<style src="./.vitepress/theme/frontispiece.css"></style>
