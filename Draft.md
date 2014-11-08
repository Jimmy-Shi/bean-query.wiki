Index
===
1. [Usage](#usage)  
1.1. Enabling Bean Query  
1.2. Sorting  
1.3. Filtering  
1.4. Converting  
2. Components  
2.1. Selectors  
2.2. Matchers  
2.3. Comparators  
3. Concepts  
3.1. Hamcrest matchers  
3.2. BeanUtils property names  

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

### Sorting Beans with comparator applies on bean
```java
List<Book> sortResult=selectBean(Book.class).orderBy(yourComparator).executeFrom(bookCollection);
```
Above codes sort the `bookCollection` with the `yourComparator`. It has the same effect as below code:
```java
List copied = new ArrayList(bookCollection);
Collections.sort(copied, yourComparator);
sortResult=copied;
```
### Sorting Beans by comparator applies on bean property
```java
List<Book> sortResult=selectBean(Book.class).orderBy("author.name",beanPropertyComparator).executeFrom(bookCollection);
```
Above codes sort the `bookCollection` with the `beanPropertyComparator` applies on item's `author.name` property value. It has the same effect as below code:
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
sortResult=copied;
```
### Sorting Beans by comparable bean property

## Filtering
## Converting
# Components  
## Selectors  
## Matchers  
## Comparators  
# Concepts  
## Hamcrest matchers  
## BeanUtils property names  