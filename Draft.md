Index
===
1. [Usage](#usage)  
1.1. [Enabling Bean Query](#enabling-bean-query)  
1.2. [Sorting](#sorting)  
1.3. [Filtering](#filtering)  
1.4. [Converting](#converting)   
2. [Concepts](#concepts)  
2.1. [Hamcrest matchers](#hamcrest-matchers)  
2.2. [BeanUtils property names](#beanutils)  

# Usage
Bean Query reuses [Apache Commons BeanUtils](http://commons.apache.org/proper/commons-beanutils/), [Apache Commons Collections](http://commons.apache.org/proper/commons-collections/), [Java Hamcrest](http://hamcrest.org/JavaHamcrest/) to make [sorting](#sorting), [filtering](#filtering) and [converting](#converting) a collection of java bean easily.
## Enabling Bean Query
To enable Bean Query in your maven project, you should:
* Added it to your dependencies.
```xml
<dependency>
  <groupId>cn.jimmyshi</groupId>
  <artifactId>bean-query</artifactId>
  <version>${Bean-Query-Version}</version>
</dependency>
```
* Import BeanQuery
```java
import static cn.jimmyshi.beanquery.BeanQuery.*;
```
* Create a [BeanQuery](https://github.com/Jimmy-Shi/bean-query/blob/master/src/main/java/cn/jimmyshi/beanquery/BeanQuery.java) instance with one of the below methods
```java
public static BeanQuery<Map<String, Object>> select(KeyValueMapSelector... selectors);
public static BeanQuery<Map<String, Object>> select(String selectString);
public static BeanQuery<Map<String, Object>> select(String... propertyStrings);
public static <T> BeanQuery<T> selectBean(Class<T> beanClass);
public static <T> BeanQuery<T> select(Selector<T> selector);
```
## Sorting
Bean Query allows to sort a collection of java beans easily. The sorting function is implemented by [Comparators](#comparators), currently 3 sorting types are supported.
### Sorting Beans with comparator applies on bean
```java
List<Book> sortResult=selectBean(Book.class).orderBy(yourComparator).executeFrom(bookCollection);
```
Above codes sort the `bookCollection` with the `yourComparator`. It has the same effect as below code:
```java
List copied = new ArrayList(bookCollection);
Collections.sort(copied, yourComparator);
sortedResult=copied;
```
### Sorting Beans by comparator applies on bean property
```java
List<Book> sortResult=selectBean(Book.class).orderBy("author.name",beanPropertyComparator).executeFrom(bookCollection);
```
Above codes sort the `bookCollection` with the `beanPropertyComparator` applies on item's `author.name` property value. They have the same effect as below code:
```java
List copied = new ArrayList(bookCollection);
Collections.sort(copied, new Comparator() {
  @Override
  public int compare(Object o1, Object o2) {
    return beanPropertyComparator.compare(getProperty(o1), getProperty(o2));
  }

  private Object getProperty(Object o) {
    try {
      return PropertyUtils.getProperty(o, "author.name");
    } catch (Exception ex) {
      return null;
    }
  }
});
sortedResult=copied;
```

The string object "author.name" is a property name to fetch property value of a java bean, read section [BeanUtils property names](#beanUtils-property-names) for more information.
### Sorting Beans by comparable bean property
```java
List<Book> sortResult=selectBean(Book.class).orderBy("author.name").executeFrom(bookCollection);
```
Above codes assume that each item of the `bookCollection` has a comparable property `author.name`. For each `author.name` call their `compareTo` method to compare.
This function is implemented by providing a [ComparableObjectComparator](https://github.com/Jimmy-Shi/bean-query/blob/master/src/main/java/cn/jimmyshi/beanquery/comparators/ComparableObjectComparator.java) to compare the property value. The `compare` method of this ComparableObjectComparator works in the below way:

1. First convert the input objects to comparable instances(comparable1, comparable2). If they are null or not instance of comparable, the convert result is null. 
  * If both converted result are null, return 0. 
  * If comparable1 is null and comparable2 is not null, return -1 
  * If comparable1 is not null and comparable2 is null, return 1
2. Then return comparable1.compareTo(comparable2) 
3. If there is an exception in the above step, return 0 as the result 

### DESC & ASC Sorting
For all sorting methods, the default sorting way is considered as `ASC` sorting, you can easily to revert the sort method by calling `desc()` method. Sample code as below:
```java
List<Book> sortResult=selectBean(Book.class).orderBy("author.name",beanPropertyComparator).desc().executeFrom(bookCollection);
```
Above codes have the same effect as below code:
```java
List copied = new ArrayList(bookCollection);
Collections.sort(copied, new Comparator() {
  @Override
  public int compare(Object o1, Object o2) {
    return 0-beanPropertyComparator.compare(getProperty(o1), getProperty(o2));//to reverse the compare result
  }

  private Object getProperty(Object o) {
    try {
      return PropertyUtils.getProperty(o, "author.name");
    } catch (Exception ex) {
      return null;
    }
  }
});
sortedResult=copied;
```
You can apply the `desc()` method for other sorting methods like below:
```java
List<Book> sortResult=selectBean(Book.class).orderBy(yourComparator).desc().executeFrom(bookCollection);
List<Book> sortResult=selectBean(Book.class).orderBy("author.name").desc().executeFrom(bookCollection);
```
An `asc()` method is provided to rollback the calling of the `desc()` method so that you can sort different bean collections in different direction. Sample code as below:
```java
BeanQuery query=selectBean(Book.class).orderBy(yourComparator).desc();
List<Book> result1=query.executeFrom(bookCollection1);
List<Book> result2=query.asc().executeFrom(bookCollection2);
```
## Filtering
Filtering is implemented by
 
1. Converting Hamcrest Matchers to [commons-collections Predicate](http://commons.apache.org/proper/commons-collections/javadocs/api-release/org/apache/commons/collections4/Predicate.html),
2. Call [CollectionUtils.filter](http://commons.apache.org/proper/commons-collections/javadocs/api-release/org/apache/commons/collections4/CollectionUtils.html#filter(java.lang.Iterable, org.apache.commons.collections4.Predicate)) method
  
you can read section [Hamcrest matchers](#hamcrest-matchers) for more infomation.

Bean Query allows you to filter a collection of java beans with Hamcrest Matchers. The matchers can be applied on bean itself or on bean properties.
```java
List<Book> result=selectBean(Book.class)
                  .where(
                      //for books name is Book2 or starts with Book1
                      anyOf(value("name", startsWith("Book1")), value("name", is("Book2"))),
                      //for books price between (53,65)
                      allOf(value("price", greaterThan(53d)),value("price",lessThan(65d)))
                  )
                  .executeFrom(bookCollection);
```
After execution, object `result` contains books that their name started with "Book1" or is "Book2" and their price between 53 & 65.

* Static methods `anyOf`, `startsWith`, `is`, `greaterThan` and `lessThan` are part of predefined Hamcrest matcher methods.
* Static method `BeanPropertyMatcher value(String property, Matcher<?> matcher)` is defined by Bean Query to allow Hamcrest matchers applied on bean properties.
* The string object "name" and "price" are a property name to fetch property value of a java bean, read section [BeanUtils property names](#beanUtils-property-names) for more information.
 
## Converting
Bean Query allows to convert the sorted/filtered result into a list of other objects. There are 2 predefined converting behavior.
### Converting to specified java type
```java
List<Book> sortResult=selectBean(Book.class).orderBy(yourComparator).executeFrom(bookCollection);
```
Above codes convert the sorted result into a list of `Book` instances. For items that are not instances of the `Book` class, the converted results are null.

**If you don't want to change items types in the result, you should create the BeanQuery instance using `Object.class` like below.**
```java
BeanQuery<Object> beanQuery=selectBean(Object.class);
``` 
### Converting to Map
With the converting to map function, you can pick some (nested) properties of the sorted/filtered result beans into a map.
```java
List<Map<String,Object>> result=select("price,name,mainAuthor.name as mainAuthorName").from(bookCollection).execute();
``` 
After executing above line, all items of the `result` object is a `LinkedHashMap` instance with 3 entries in below order:
* key=price, value=book.getPrice()
* key=name, value=book.getName()
* key=mainAuthorName, value=book.getMainAuthor().getName()

#### Converting to Map based on a java class
```java
List<Map<String, Object>> result = select(allOf(Book.class)).from(bookCollection).execute();
```
Assuming besides the `getClass()` method, the `Book` class has 3 public property read methods: `public String getName()`,`public Double getPrice()`,`public Author getMainAuthor()`,
After executing above line, all items of the `result` object is a `LinkedHashMap` instance with 3 entries:
* key=name, value=book.getName()
* key=price, value=book.getPrice()
* key=mainAuthor, value=book.getMainAuthor()

If you don't want to know the price and name, you don't have to included them in the result map items. It is very simple to `except` them when create the BeanQuery. Sample code below:
```java
List<Map<String, Object>> result = select(allOf(Book.class).except("name","price")).from(bookCollection).execute();
``` 
You can also add more fields to the map items by using the `add` method. Sample code below:
```java
List<Map<String, Object>> result = select(allOf(Book.class).add("paperPrice","digitalPrice")).from(bookCollection).execute();
```
**The `except` and `add` methods are designed for scenario that the based class to construct the BeanQuery and items in the from collection are of different types in a type hierarchy tree.**

#### Converting to Map using property name and alias
```java
List<Map<String, Object>> result = select("name","price","price as p", "mainAuthor").executeFrom(bookCollection);
List<Map<String, Object>> result = select("name,price,price as p, mainAuthor").executeFrom(bookCollection);
List<Map<String, Object>> result = select(property("name"), property("price"), property("price").as("p"),property("mainAuthor")).executeFrom(bookCollection);
```
The above 3 lines of code has the same effect. After executing any line of them, all items of the `result` object is a `LinkedHashMap` instance with 4 entries:
* key=name, value=book.getName()
* key=price, value=book.getPrice()
* key=p, value=book.getPrice()
* key=mainAuthor, value=book.getMainAuthor()

The string objects "name", "price", "mainAuthor" are property names to fetch property values of a java bean, read section [BeanUtils property names](#beanUtils-property-names) for more information.
The token "as" is a separator between property name and alias, it is case sensitive.

#### Converting to Map with mixed selectors
You can mix the java class based selector and property selector together. For example:
```java
List<Map<String, Object>> result = select(allOf(Book.class).except("authorList","authorMap","mainAuthor"),
                                          property("price").as("p"),
                                          property("mainAuthor")
                                         ).from(bookCollection).execute();
```
### Customize converting
By implementing a [Selector<T>](https://github.com/Jimmy-Shi/bean-query/blob/master/src/main/java/cn/jimmyshi/beanquery/Selector.java) instance and create BeanQuery instance by calling the `BeanQuery.select(Selector<T> selector)` method. You can customize the converting.
# Components
Bean Query composed by 3 components: selectors, matchers and comparators. The logic of BeanQuery.execute or executeFrom is:
1. Filter the from bean collection with the matchers. This step does not change the from bean collection. 
2. If comparator is set, sort the filtered bean collections.
3. Call `Selector.select` method to convert the filtered(and/or sorted) bean collections.

## Selectors
There are 2 selectors:
* `BeanSelector<T>`: convert the result to a java type using `Class.cast` method.
* `KeyValueMapSelector`: convert the result to a map using BeanUtils.

### BeanSelector
BeanSelector casts the item to the type used to construct the BeanSelector instance. For null item or not castable item, the converted result is null. 
### KeyValueMapSelector
KeyValueMapSelectors convert item to a map. There are 
## Matchers
## Comparators
# Concepts
## Hamcrest matchers
Hamcrest is a framework for writing matcher objects allowing 'match' rules to be defined declaratively. 
* Read [Java Hamcrest Tutorial](https://code.google.com/p/hamcrest/wiki/Tutorial) to learn it.
* Code repository of Hamcrest matchers https://github.com/hamcrest/JavaHamcrest.

Since `BeanQuery` is a subclass of the `org.hamcrest.Matchers` class, once you static import the `BeanQuery`, all the Hamcrest built-in matchers is available.

### Useful matchers
Below content of this section is copied from the Hamcrest tutorial.
Hamcrest comes with a library of useful matchers. Here are some of the most important ones.

* Core
  - anything - always matches, useful if you don't care what the object under test is
  - describedAs - decorator to adding custom failure description
  - is - decorator to improve readability - see "Sugar", below
* Logical
  - allOf - matches if all matchers match, short circuits (like Java &&)
  - anyOf - matches if any matchers match, short circuits (like Java ||)
  - not - matches if the wrapped matcher doesn't match and vice versa
* Object
  - equalTo - test object equality using Object.equals
  - hasToString - test Object.toString
  - instanceOf, isCompatibleType - test type
  - notNullValue, nullValue - test for null
  - sameInstance - test object identity
* Beans
  - hasProperty - test JavaBeans properties
* Collections
  - array - test an array's elements against an array of matchers
  - hasEntry, hasKey, hasValue - test a map contains an entry, key or value
  - hasItem, hasItems - test a collection contains elements
  - hasItemInArray - test an array contains an element
* Number
  - closeTo - test floating point values are close to a given value
  - greaterThan, greaterThanOrEqualTo, lessThan, lessThanOrEqualTo - test ordering
* Text
  - equalToIgnoringCase - test string equality ignoring case
  - equalToIgnoringWhiteSpace - test string equality ignoring differences in runs of whitespace
  - containsString, endsWith, startsWith - test string matching

## BeanUtils
In this BeanQuery lib, we use `BeanUtils` to fetch property value from bean to converter, compare, filter. 
* Official web site: http://commons.apache.org/proper/commons-beanutils/
* User Guide: http://commons.apache.org/proper/commons-beanutils/javadocs/v1.9.2/apidocs/org/apache/commons/beanutils/package-summary.html#package_description

### BeanUtils Property Name
The feature we used a lot is the [PropertyUtils.getProperty(Object bean, String name)](http://commons.apache.org/proper/commons-beanutils/javadocs/v1.9.2/apidocs/org/apache/commons/beanutils/PropertyUtils.html#getProperty(java.lang.Object, java.lang.String)) method. 
With this method, it is very easy to fetch simple/nested/indexed/mapped property value of a java bean at runtime. 

The official guide of this method is section [2.2 Basic Property Access](http://commons.apache.org/proper/commons-beanutils/javadocs/v1.9.2/apidocs/org/apache/commons/beanutils/package-summary.html#standard.basic) and [2.3 Nested Property Access](http://commons.apache.org/proper/commons-beanutils/javadocs/v1.9.2/apidocs/org/apache/commons/beanutils/package-summary.html#standard.nested).
Below sample codes illustrate how to use it in different scenarios. 
* **Get a simple property value**
```java
String authorName=(String)PropertyUtils.getProperty(book,"authorName");
//above line is the same with below code
String authorName=book.getAuthorName();
```
* **Get a nested property value**
```java
String authorName=(String)PropertyUtils.getProperty(book,"author.name");
//above line is the same with below code
String authorName=book.getAuthor().getName();
```
* **Get a indexed property value**
```java
Author firstAuthor=(Author)PropertyUtils.getProperty(book,"authors[0]");
//above line is the same with below code
Author firstAuthor=book.getAuthors().get(0);
```
* **Get a mapped property value**
```java
String postCode=(String)PropertyUtils.getProperty(book,"author.addresses(home).postCode");
//above line is the same with below code
Author postCode=book.getAuthor().getAddresses().get("home").getPostCode();
```