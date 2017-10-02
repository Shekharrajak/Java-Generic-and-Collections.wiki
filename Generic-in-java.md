Welcome to the Java-Generic-and-Collections wiki!

* java 5  in 2004

* hey were designed to extend Java's type system to allow “a type or method to operate on objects of various types while providing compile-time type safety


### What is Generics in Java

Generic in Java is added to provide compile time type-safety of code and removing risk of `ClassCastException` at runtime which was quite frequent error in Java code, for those who doesn’t know what is type-safety at compile time, it’s just a check by compiler that correct Type is used in correct place and there should not be any `ClassCastException`.

For example, HashSet of String will only contain String object and if you try to put Integer or any other object, the compiler will complain. Before Java 5 same code will pass compile time check but will fail at runtime which is worse. Generics allows Java programmer to write more robust and type-safe code.

### Why to use : 

* Java compiler guarantees type-safety and flag any type-safety relate error during compilation.

* 