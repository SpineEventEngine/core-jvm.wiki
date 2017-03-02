###Foreword###
Warnings produced during documentation generation may cause mistakes in Javadocs. It's the sign to check the documentation correctness.

###General advice###
General advice based on our experience:

* Make proper choice between `@link` and `@linkplain`.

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

* Do not use `{@inheritDoc}` in constructor documentation.

It's invalid Javadoc construction, that produce empty constructor documentation.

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

If you want pay attention at `Base` constructor doc, do it in this or similar ways: 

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

* Javadocs should not introduce a new imports.

It's pollute implicit class dependencies. Keep imports clean using fully qualified names.

For example, if you link `Foo` class in Javadocs, that does not appear explicitly in the code, don't write Javadocs in the following manner:

```java
package com.example.foo;

import com.example.bar.Bar;

/**
 * @see Bar
 */
class Foo {
}
```

Instead use fully qualified name:

```java
package com.example.foo;

/**
 * @see com.example.bar.Bar
 */
class Foo {
}
```

* Do not use `@link` or `@linkplain` tags with primitives. Use `@code` instead.

###Conclusions###
* To be sure that the documentation is fine, run Javadoc tool periodically, to ensure that no errors produced by the tool.
* Do not ignore the warnings blindly.