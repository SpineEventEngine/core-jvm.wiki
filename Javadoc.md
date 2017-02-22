###Foreword###
Warnings produced during documentation generation may cause mistakes in javadocs. It's the sign to check the documentation correctness.

###General advice###
General advice based on mistakes of our contributors:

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

* Do not use `@link` or `@linkplain` tags with primitives. Use `@code` instead.

###Conclusions###
* To be sure that the documentation is fine, run Javadoc tool periodically, to ensure that no errors produced by the tool.
* Do not ignore the warnings blindly.