###Foreword###
Warnings produced during documentation generation may cause mistakes in javadocs. It's the sign to check the documentation correctness.

###General mistakes###
Some advice based on mistakes of our contributors:
* Do not use `@inheritDoc` in constructor documentation. It's invalid Javadoc construction.
* Do not use `@link` or `@linkplain` tags with primitives. Use `@code` instead.

###Conclusions###
* To be sure that the documentation is fine, run Javadoc tool periodically, to ensure that no errors produced by the tool.
* Do not ignore the warnings blindly.