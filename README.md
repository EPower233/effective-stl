# Effective STL

[在线阅读](https://epower233.github.io/effective-stl/) · [中文目录](https://epower233.github.io/effective-stl/zh/) · [English contents](https://epower233.github.io/effective-stl/en/) · [EPower 的计算机书架](https://github.com/EPower233/EPower-Books)

Scott Meyers 著，潘爱民、陈铭、邹开红译。全书 50 个条款，讨论容器选择、迭代器和算法。接口与示例沿用原书出版时的写法。按术语查找可用[英文索引](https://epower233.github.io/effective-stl/en/book-index.html)，另见[参考文献](https://epower233.github.io/effective-stl/zh/references.html)。

## 按主题选读

| 条款 | 中文 | English |
| ---: | --- | --- |
| 1 | [选择容器类型](https://epower233.github.io/effective-stl/zh/item-01.html) | [Item 1](https://epower233.github.io/effective-stl/en/item-01.html) |
| 16 | [向旧接口传递 vector 和 string 数据](https://epower233.github.io/effective-stl/zh/item-16.html) | [Item 16](https://epower233.github.io/effective-stl/en/item-16.html) |
| 22 | [set 和 multiset 中的键](https://epower233.github.io/effective-stl/zh/item-22.html) | [Item 22](https://epower233.github.io/effective-stl/en/item-22.html) |
| 31 | [选择排序算法](https://epower233.github.io/effective-stl/zh/item-31.html) | [Item 31](https://epower233.github.io/effective-stl/en/item-31.html) |

## 附录与出处

[附录 A](https://epower233.github.io/effective-stl/zh/appendix-a.html)讨论地域性与忽略大小写的字符串比较，[附录 B](https://epower233.github.io/effective-stl/zh/appendix-b.html)说明 Microsoft 的 STL 平台。中文书名页保留了[著作权声明](https://epower233.github.io/effective-stl/zh/title-page.html)。另见[英文版版权与引文出处](https://epower233.github.io/effective-stl/en/front-matter.html)、[译序](https://epower233.github.io/effective-stl/zh/translator-preface.html)和[致谢](https://epower233.github.io/effective-stl/zh/acknowledgments.html)。

## 阅读与检索

有两种语言的章节可选“中文”“English”或“中英对照”。对照时，宽屏左右并排，窄屏上下排列，两种语言随页面一起滚动。

按 `Ctrl+K`、`⌘K` 或 `/` 搜索全书。打开 **Aa** 可调字号、行距和纸色，也可打开“单页与打印版”。用“书签与笔记”标记段落，回到首页可继续阅读。进度、书签和笔记保存在当前浏览器。

## 同系列

[Effective C++](https://epower233.github.io/effective-cpp/) · [More Effective C++](https://epower233.github.io/more-effective-cpp/) · [Effective Modern C++](https://epower233.github.io/effective-modern-cpp/)

## 本地预览

在仓库根目录使用 Node.js 22，以下命令适用于 Bash。

```sh
npm ci
export PAGES_BASE_PATH=/effective-stl/
npm run build
npm run preview
```

打开终端显示的预览地址。若从网站根路径提供内容，将 `PAGES_BASE_PATH` 设为 `/`。
