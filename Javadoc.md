### Document **all** non-private elements ###

### Use the following layout for a class description ###
```java
/**
 * Class description goes here.
 *
 * <p>More details on the class.
 *
 * @author John Doe
 */
```

### Run Javadoc tool periodically ###

Warnings produced during documentation generation may cause a mistakes in Javadocs. It's the sign to check the documentation correctness.

Analyze a Javadoc warnings, if any. It either can improve your understanding of the Javadoc syntax or indicate an outdated links or something else. So do not ignore the warnings blindly.

### Javadocs should not introduce a new imports ###

It pollutes implicit class dependencies. Keep imports clean using a fully qualified names.

For example, if you link `Foo` class in a Javadocs, that does not appear explicitly in the code, don't write a Javadocs in the following manner:

```java
package com.example.foo;

import com.example.bar.Bar;

/**
 * @see Bar
 */
class Foo {
}
```

Instead use the fully qualified name:

```java
package com.example.foo;

/**
 * @see com.example.bar.Bar
 */
class Foo {
}
```

### Make proper choice between `@link` and `@linkplain` ###

If a link label is a program element name, use `@link`:

```java
/**
 * Uses {@link com.example.Foo Foo} class. */
```

In this case, `Foo` will displayed as a code.

Otherwise, if a link label is a plain text, use `@linkplain`:

```java
/**
 * Collects {@linkplain com.example.Document documents}. */
```

In this case, `documents` will displayed as a plain text.   

### Do not use `{@inheritDoc}` in a constructor documentation ###

It's invalid Javadoc construction, that produce an empty constructor documentation.

In this case `Derived` constructor documentation will be empty:

```java
class Base {
    /** 
     * Constructors of derived classes should
     * have package access level... */
    Base() {}
}

class Derived extends Base {
    /** {@inheritDoc} */
    Derived() {}
}
```

If you want pay attention at the `Base` constructor doc, do it in this or similar ways: 

```java
class Base {
    /** 
     * Constructors of derived classes should
     * have package access level... */
    Base() {}
}

class Derived extends Base {
    /** @see Base#Base() */
    Derived() {}
}
```

### Do not use `@link` or `@linkplain` with keywords ###

Use `@code` instead.
In particular, it relates to primitives or literals like `null`, `true`, `false`.

This Javadoc is correct:

```java
/** Returns {@code true} if some condition... */
```

But this Javadoc generates the warning, because Javadoc tool can't link a `true` literal:

```java
/** Returns {@link true} if some condition... */
```

