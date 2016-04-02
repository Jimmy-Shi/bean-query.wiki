Bean-Query 新闻页
=============
[Click Here](News_en) for English version.

## [2016-04-02] 功能改进版版(1.1.5)已发布

修改内容：
* 添加新的功能:[增加多重排序的支持](../issues/11)

```java
List<Book> sortedResult=select(Book.class).orderBy(
                                           orderByProperty("author.name").desc(), 
                                           orderByProperty("bookName"),
                                           yourOwnComparator
                                         ).executeFrom(bookCollection);
```

## [2015-12-05] Bug修复版(1.1.4)已发布

修改内容：
* 修复Bug:[failed when property name containing token `as` ](../issues/10)

## [2015-12-05] 功能改进版(1.1.3)已发布

修改内容：
* 添加`BeanQuery.nested()`方法，调用该方法后，具有同样前缀的属性或者别名会被放到一个Map中返回，详情请看[Allow format result into a map](../issues/9)
* 把`BeanQuery.selectBean`方法标为`@deprecated`，并添加同一样功能的方法，命名为`BeanQuery.select`

## [2015-01-05] Bug修复版(1.1.2)已发布

修改内容：
* 把所有的logger对象都改成实例变量，修改原因请查看http://wiki.apache.org/commons/Logging/StaticLog

## [2014-11-22] 功能改进版(1.1.1)已发布

修改内容：
* 简化用户自定义转换

例子：
```java
List<String> bookNames=select(new DefaultSelector<String>() {
      @Override
      public String select(Object item) {
        return ((Book)item).getName();
      }
    }).executeFrom(bookCollection);
```

在Maven项目中引用:
```xml
<dependency>
  <groupId>cn.jimmyshi</groupId>
  <artifactId>bean-query</artifactId>
  <version>1.1.1</version>
</dependency>
```

## [2014-11-21] 功能改进版(1.1.0)已发布

修改内容:

* 支持用户自定义排序
* 支持用户自定义转换
* 支持对一个对象进行转换和过滤
* 提供了完整的使用说明文档

在Maven项目中引用:
```xml
<dependency>
  <groupId>cn.jimmyshi</groupId>
  <artifactId>bean-query</artifactId>
  <version>1.1.0</version>
</dependency>
```

## [2014-11-03] 修改Bug的版本(1.0.1)已发布
修改内容：
* [修复输入对象被排序的属性不存在或者为Null时出错的bug](https://github.com/Jimmy-Shi/bean-query/issues/3)

在Maven项目中引用
```xml
<dependency>
  <groupId>cn.jimmyshi</groupId>
  <artifactId>bean-query</artifactId>
  <version>1.0.1</version>
</dependency>
```

## [2014-10-29] 第一个版本(1.0.0)已经在Maven中央库了

如题。

## [2014-10-29] 第一个版本(1.0.0)已发布
我刚刚发布了版本1.0.0. 现在已经在Sonatype OSS库上了，很快将会被同步到Maven中央库上。到了中央库的时候我将会发通知。

Sonatype OSS 库下载地址: 
https://oss.sonatype.org/content/groups/public/cn/jimmyshi/bean-query/1.0.0/

Github上的代码: https://github.com/Jimmy-Shi/bean-query/tree/bean-query-1.0.0

在Maven项目中引用
```xml
<dependency>
  <groupId>cn.jimmyshi</groupId>
  <artifactId>bean-query</artifactId>
  <version>1.0.0</version>
</dependency>
```