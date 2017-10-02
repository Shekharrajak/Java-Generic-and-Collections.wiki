Welcome to the Java-Generic-and-Collections wiki!

**It would be nice if we could write a single sort method that could sort the elements in an Integer array, a String array, or an array of any type that supports ordering.**

* java 5  in 2004

* hey were designed to extend Java's type system to allow “a type or method to operate on objects of various types while providing compile-time type safety


### What is Generics in Java

Generic in Java is added to provide compile time type-safety of code and removing risk of `ClassCastException` at runtime which was quite frequent error in Java code, for those who doesn’t know what is type-safety at compile time, it’s just a check by compiler that correct Type is used in correct place and there should not be any `ClassCastException`.

For example, HashSet of String will only contain String object and if you try to put Integer or any other object, the compiler will complain. Before Java 5 same code will pass compile time check but will fail at runtime which is worse. Generics allows Java programmer to write more robust and type-safe code.

### Why to use : 

* Java compiler guarantees type-safety and flag any type-safety relate error during compilation.

* No Casting


### Rules and Examples of Generics in Java

* 

```
Set setOfRawType = new HashSet<String>();
setOfRawType = new HashSet<Integer>();
```

* 
```
Set<Object> setOfAnyType = new HashSet<Object>();
setOfAnyType.add("abc"); //legal
setOfAnyType.add(new Float(3.0f)); //legal - <Object> can accept any type
```

* 

```
Set<?> setOfUnknownType = new LinkedHashSet<String>();
setOfUnknownType = new LinkedHashSet<Integer>();
```

* 

```
Set<String> setOfString = new HashSet<String>(); //valid in Generics
setOfString = new LinkedHashSet<String>(); // Ok

```

* 
```
Set<Object> SetOfObject = new HashSet<String>(); //compiler error - incompatible type

```

*

```
Set<? extends Number> setOfAllSubTypeOfNumber = new HashSet<Integer>(); //legal - Integer extends Number
setOfAllSubTypeOfNumber = new HashSet<Float>(); //legal - because Float extends Number
```

* 

```
Set<? super TreeMap> setOfAllSuperTypeOfTreeMap = new LinkedHashSet<TreeMap>(); //legal because TreeMap is superType of itself

setOfAllSuperTypeOfTreeMap = new HashSet<SortedMap>(); //legal because SorteMap is super class of TreeMap
setOfAllSuperTypeOfTreeMap = new LinkedHashSet<Map>(); //legal since Map is super type of TreeMap

```

* 

```
List.class //legal
List<String>.class  //illegal
```

* If you are writing Generics method then you need to declare type parameters in method signature between method modifiers and return type as shown in below Java Generics example :

```
public static <T> T identical(T source){
        return source;
 }
```

[[https://3.bp.blogspot.com/-hO7Vfq3u01w/VvU-2SHII5I/AAAAAAAAFYo/9V4lj9TH4EQutdqxvplxHa3Tc8UKtEFqA/s400/Generics%2BInheritance%2BJava.png]]


### Bounded and unbounded wildcards in Generics

In short <? extends T> and <? super T> represent bounded wildcards while <?> represent an unbounded wildcard in generics

Type can be upper bounded by using `<? extends T>`` where all Types must be sub-class of T or lower bounded using `<? super T>` where all Types required to be the super class of T, here T represent the lower bound. Single` <?> ` is called an unbounded wildcard in generic and it can represent any type, similar to Object in Java. For example ` List<?>` can represent any List e.g. `List<String> `or `List<Integer>` its provides highest level of flexibility on passing method argument.

#### Advantages of bound 

* One of the important benefits of using bounded wildcard is that it not only restrict the number of Types can be passed to any method as an argument it also provides access to methods declared  by bound. for example TreeMap(Comparator<? super K> comparator) allows access to compare() method of Comparator in Java.

* Bounded wildcards allow you to write methods which can operate on Collection of Type as well as Collection of Type subclasses.
