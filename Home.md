Welcome to 欢迎来到 Bean Query Wiki!
=====

Bean Query is a userful tool that composites

Bean Query 是一个很有用的工具，它由

* [Apache Commons BeanUtils](http://commons.apache.org/proper/commons-beanutils/)
* [Apache Commons Collections](http://commons.apache.org/proper/commons-collections/) 
* [Java Hamcrest](http://hamcrest.org/JavaHamcrest/) 

together to provide functions: 

组成，提供了以下功能：

* filter a (collection of) java bean(s) using the Hamcrest matchers on java bean properties
* 使用应用在Bean属性上的Hamcrest matchers对Java Bean（集合）进行过滤
* sort the filter result according to java bean properties or user provided comparator
* 根据Java Bean的属性值或者用户提供的Comparator对Java Bean集合进行排序
* transfer the result to a map with the bean properties as keys
* 把Java Bean（集合）转换成由属性名称和属性值组成的Map（集合）

All Hamcrest matchers and BeanUtils property name format are supported by this tool.

支持所有的Hamcrest matchers和BeanUtils的属性名称格式。

# Documents 文档

* Read the [User Guide](https://github.com/Jimmy-Shi/bean-query/blob/master/docs/user_guide.md) to learn the usage.
* [使用说明](https://github.com/Jimmy-Shi/bean-query/blob/master/docs/user_guide_cn.md)
* Read [[news|News_en]]  to learn the latest news. 
* [[最新消息|News]]