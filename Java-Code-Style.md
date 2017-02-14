**Table of contents**

* [Comments for implementation notes](#comments-for-implementation-notes)
* [Javadocs](#javadocs)
	* [Class description](#class-description)
	* [Do not use imports for referencing classes from Javadocs](#do-not-use-imports-for-referencing-classes-from-javadocs)
* [Wrapping for ternary operator](#wrapping-for-ternary-operator)
* [Static import for String.format()](#static-import-for-stringformat)
* [Dealing with nulls](#dealing-with-nulls)
	* [@ParametersAreNonnullByDefault](#parametersarenonnullbydefault)
	* [Use @Nullable when required](#use-nullable-when-required)
	* [Use Tests.<T>nullRef() method in tests](#use-teststnullref-method-in-tests)
	* [Checking multiple parameters with checkNotNull()](#checking-multiple-parameters-with-checknotnull)
	* [Check null state with checkNotNull()](#check-null-state-with-checknotnull)
* [API for tests](#api-for-tests)
	* [Do not use deprecated org.mockito.Matchers](#do-not-use-deprecated-orgmockitomatchers)
* [Suppress unchecked warnings using annotation](#suppress-unchecked-warnings-using-annotation)
* [Comment separators for sections of the class](#comment-separators-for-sections-of-the-class)


***

We use [Google Style](https://google.github.io/styleguide/javaguide.html) conventions with...
* 4 spaces (instead of 2) for indentation;
* other extensions and changes described in the sections below. 

# Comments for implementation notes
Notes on implementation details should be made using the following syntax:
```java
/**
 * Some text with links to {@link AnotherClass} or {@link #methodInThisClass()}.
 **/
```
IDEA treats such a comment as Javadoc and handles links accordingly. Notice that the closing of the comment has two `*` symbols.

# Javadocs
Please document **all** non-private elements.

## Class description
Please use the following layout.
```java
/**
 * Class description goes here.
 *
 * <p>More details on the class.
 *
 * @author John Doe
 */
```

## Do not use imports for referencing classes from Javadocs
Avoid using importing a class just to reference the class from a Javadoc. Such false imports obfuscate the real dependencies of the importing class.

In order to reference a class or a member of the class, which is not imported by the class you document, please use the following `{@link}` syntax:

```java
/**
 * ...
 * Use the {@link org.spine3.package.SomeClass#getComponentAt(int) SomeClass.getComponentAt()} method.
 */
```
You may also want to reference an element using `{@linkplain}` syntax:

```java
/**
 * ...
 * This class {@linkplain org.spine3.package.SomeClass#getComponentAt(int) obtains a component} by its index.
 */
```

If you need to include a class or its member into the “See Also” section, please use the following syntax:

```java
/**
 * ...
 * @see org.spine3.package.SomeClass#getComponentAt(int) SomeClass.getComponentAt(int)
 */
```

# Wrapping for ternary operator
When wrapped the ternary operator should have `?` and `:` starting lines with options. This way they look like bullet items in a list:

```java
final EntityStorageRecord singleResult = shouldApplyFieldMask 
                                           ? standStorage.read(singleId, fieldMask) 
                                           : standStorage.read(singleId);
```
# Static import for `String.format()`
Do use the following syntax for building formatted strings:
```java
import static java.lang.String.format;
...

   final String msg = format("Missing event handler for event class %s", eventClass);
```
This makes the code more compact. And w* e don't really need to read the text `String` twice on a line.

# Dealing with `null`s

## `@ParametersAreNonnullByDefault`
This annotation must be set in `package-info.java` of all the framework packages.

## Use `@Nullable` when required
Everything which is not annotated with `@Nullable` is not `null` by default.

## Use `Tests.<T>nullRef()` method in tests
If it is needed to pass `null` to some method in tests, use `Tests.<T>nullRef()` method to avoid warning suppressions.

## Checking multiple parameters with `checkNotNull()`
Non-nullity of parameters should be checked in `public` and `protected` methods to catch incorrect use of the API as early as possible.

If a method accepts two or more parameters that cannot be `null` we call `Preconditions.checkNotNull()` in the order of parameters. `checkNotNull()` must be statically imported:

`````java
    protected void dispatch(Message message, CommandContext context) {
        checkNotNull(message);
        checkNotNull(context);
        ...
    }
````` 

## Check `null` state with `checkNotNull()`
By convention checking nullity of a state should be done via `checkNotNull()`, not via `checkState()`. For example, a `Product.Builder`’s method `build()` should look like this: 

``````java
    ...

    public Product build() {
        checkNotNull(this.name, "Product name must be set.");
        checkNotNull(this.price, "Product price must be set.");
        ...
    }
``````

# API for tests
If you *really* need to call some non-public method in tests, add a method wrapper with the access modifier you need.  
This method must:

* have `@VisibleForTesting` annotation (this means that the method is only for tests);  
* have the same name as the needed method + `forTest` suffix;  
* not perform any complex actions, just calling the needed method is the best;  
* have a Javadoc stating that this method is provided only for testing, and what method does it wrap.  

The example:

``````java
    // This is a private method to wrap
    private void apply(Iterable<? extends Message> messages, CommandContext commandContext) {
        ...
    }

    /**
     * This method is provided <em>only</em> for the purpose of testing event appliers
     * of an aggregate and must not be called from the production code.
     *
     * <p>Calls {@link #apply(Iterable, CommandContext)}.
     */
    @VisibleForTesting
    public final void applyForTest(Message message, CommandContext commandContext) {
        // may perform some setup
        init();
        // may wrap the checked exception
        try {
            apply(singletonList(message), commandContext);
        } catch (InvocationTargetException e) {
            throw propagate(e);
        }
    }
``````

## Do not use deprecated `org.mockito.Matchers`
Use `org.mockito.ArgumentMatchers` instead.

# Suppress `unchecked` warnings using annotation
Please suppress `unchecked` warnings via annotation (not via comments, as it's also allowed by IntelliJ IDEA). 
Gradle doesn't see suppressions made via comments, which generates warnings in the build logs.

Please do not forget to provide a comment, why a suppression is valid.

# Comment separators for sections of the class
Please use such comment separators if you need to split a class into sections:

``````java
/*
 * Test command handlers
 ************************/
``````

Such comments are not collapsed in the IDE, so you can collapse all code blocks in the class and still see the comment separators, which is quite convenient.  
Typically, the comment separators are useful in big test classes. Please notice that it is better to perform some refactoring instead of splitting a big production class into sections (for example, move members to other classes).
