Bean-Query News
=============
[点击这里](News) 查看中文版.

## [2016-04-02] Enhancement (1.1.5) Released

Change log:
* New feature: Supporting chained comparators (../issues/10)

```java
List<Book> sortedResult=select(Book.class).orderBy(
                                           orderByProperty("author.name").desc(), 
                                           orderByProperty("bookName"),
                                           yourOwnComparator
                                         ).executeFrom(bookCollection);
```
## [2015-12-05] Bug Fix version (1.1.4) Released

Change log：
* Fix bug:[failed when property name containing token `as` ](../issues/10)

## [2015-12-05] Enhancement (1.1.3) Released

Change log:
* Added a `BeanQuery.nested()` method，with calling this method, properties or alias with same prefix will be returned as in a map. Check out [Allow format result into a map](../issues/9) for more details. 
* Mark method `BeanQuery.selectBean` as `@deprecated`, added another method with same function named `BeanQuery.select`.

## [2015-01-05] Bug fixing version (1.1.2) Released

Change log:
* change all logger to instance variables to fix the enable repository selector, read http://wiki.apache.org/commons/Logging/StaticLog to understand why

## [2014-11-22] Enhancement version (1.1.1) Released

Change log:

* Make customized converting easier.

Sample Code
```java
List<String> bookNames=select(new DefaultSelector<String>() {
      @Override
      public String select(Object item) {
        return ((Book)item).getName();
      }
    }).executeFrom(bookCollection);
```

Add it to your project via Maven
```xml
<dependency>
  <groupId>cn.jimmyshi</groupId>
  <artifactId>bean-query</artifactId>
  <version>1.1.1</version>
</dependency>
```

## [2014-11-21] Enhancement version (1.1.0) released

Change log:

* allow sorting with user provided comparator
* allow customized converting
* allow converting and filtering againt one java bean.
* an user guide documented all functions.

Add it to your project via Maven
```xml
<dependency>
  <groupId>cn.jimmyshi</groupId>
  <artifactId>bean-query</artifactId>
  <version>1.1.0</version>
</dependency>
```

## [2014-11-03] Release bug fixing version(1.0.1)
Change log: 
* [Fix Exception when sorting with a not existing property or the property value is null.](https://github.com/Jimmy-Shi/bean-query/issues/3)

Add it to your project via Maven
```xml
<dependency>
  <groupId>cn.jimmyshi</groupId>
  <artifactId>bean-query</artifactId>
  <version>1.0.1</version>
</dependency>
```
## [2014-10-29] The first release (1.0.0) is already in maven central repository

As title.

## [2014-10-29] First release version(1.0.0) is now available
I have just released version 1.0.0. It is now in Sonatype OSS repository, and should be able to copied to maven central repository in a short time. I will send another news when it is already in maven central repository.

URL to download from Sonatype OSS repository: 
https://oss.sonatype.org/content/groups/public/cn/jimmyshi/bean-query/1.0.0/

Code in Github: https://github.com/Jimmy-Shi/bean-query/tree/bean-query-1.0.0

Add it to your project via Maven
```xml
<dependency>
  <groupId>cn.jimmyshi</groupId>
  <artifactId>bean-query</artifactId>
  <version>1.0.0</version>
</dependency>
```