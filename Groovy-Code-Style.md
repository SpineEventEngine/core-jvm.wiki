Please apply our [Java Code Style](https://github.com/SpineEventEngine/core-java/wiki/Java-Code-Style) (what can be applied to Groovy).  
There are some extensions, differences and Groovy-specific things described below.

## No semicolons
Do not use semicolons at the end of a line (they can be used in loops, though).
The reason: it just looks neat.

## Use `return` keyword
Always use `return` keyword to make the code more readable and less error-prone.

## Use explicit types (not `def`)
Please use explicit types instead of `def` to make the code more readable and less error-prone.  
There can be rare exclusions, though: for example, if you need to check if a collection with elements of different types contains an element, then an element can be defined using `def`.

## Use parentheses
Please use parentheses in top-level expressions: `println("Hello")` instead of `println "Hello"`.  
This should be applied to regular methods in plugin classes. Parentheses can be omitted in the `build.gradle` files.

## No `public` keyword
By default, Groovy considers classes and methods public. Do not use any keyword to be more concise.

## No Java-style getters and setters definition
Instead of:
```````
class Person {
    private String name
    String getName() { return name }
    void setName(String name) { this.name = name }
}
```````

Simply write:
````````
class Person {
    String name
}
``````
As you can see, a free standing 'field' without modifier visibility actually makes the Groovy compiler to generate a private field, getter and setter for you.

## Use `==` instead of `equals()`
Java’s `==` is actually Groovy’s `is()` method, and Groovy’s `==` is a clever `equals()`.  
To compare the references of objects, instead of `==`, you should use `a.is(b)`.  
To do the `equals()` comparison, you should prefer Groovy’s `==`, as it also takes care of avoiding `NullPointerException`, independently of whether the left or right is `null` or not.  
Instead of:  

`a != null && a.equals(b)`  

Do:  

`a == b`

## Use `GString` instead of `String` on construction
Because the code reads better and it is more convenient to type:  

`"my string $var and $other"`  

instead of:  

 `"my sting " + var + " and " + other`.

**NOTE:**  
`GString` is not `String`. For example, putting `GString`s to `Map<String, Value>` leads to bugs, because the map will return `null` if try to get something by `String`.
So, use the exact type to avoid such bugs (especially for map keys). 
Since it is convenient to use `String`s in other places, we should pay attention to these types.

