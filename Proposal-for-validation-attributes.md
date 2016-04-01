The framework should allow the developer to specify business model constraints for validating:
* commands
* events
* aggregate states
* projection states.

Constraints are to be defined as protobuf field options.

The features of business model constrains we provide will follow [Java Bean Validation](http://beanvalidation.org/) closely formulated in protobuf. The initial set of features provided by Spine is going to cover only most popular and straightforward aspects of Java Bean Validation.

The following table provides suggested syntax for option declaration in a protobuf messages. We want to keep these declaration terse, yet familiar to people with Bean Validation knowledge.

| Bean Validation Annotation | Spine Counterpart Example | Notes |
--- | --- | ---
`@NotNull` | `(required).value = true` | If the field type is `message`, it must be set to a non-default instance; if it is `string` or `bytes`, the value must not be an empty string or array. If the field is repeated, it must have at least one value set, and all its values must be valid.
`@DecimalMax(value=,inclusive=)` | `(decimal_max).value = "10.5", (decimal_max).inclusive = true` | The field value must be less than (or equal to, if the `inclusive` option is true) the given maximum number. If `inclusive` is `true`, the value can be equal to max.
`@DecimalMin(value=,inclusive=)` | `(decimal_min).value = "10.5", (decimal_min).inclusive = true` |  The field value must be greater than (or equal to, if the `inclusive` parameter is true) the given minimum number. If `inclusive` is `true`, the value can be equal to min.
`@Max(value=)` | `(max).value = "10.5"` | Checks whether a floating point or a long/int value is less or equal to the specified value.
`@Min(value=)` | `(min).value = "10.5"` | Checks whether a floating point or a long/int value is higher or equal to the specified value.
`@Digits(integer=,fraction=)` | `(digits).integer_max = 2, (digits).fraction_max = 2` |  The field value must be a number with the certain integral/fractional digit count.
`@Future` | `(when).in=FUTURE` | The field value is a `Timestamp` which points to the moment in the future.
`@Past` | `(when).in=PAST` | The field value is a `Timestamp` which points to the moment in the past.
`@Pattern(regex=,flag=)`| `(pattern).regex = "^[A-Za-z0-9+]+$"` |  A string field value must match the given regular expression.
`@Size(min=, max=)` | TODO |
`@Valid` | `(valid).value=true` | The request to validate enclosed message object.

### Constraints provided by Hibernate Validator

| Hibernate Validator Annotation | Spine Counterpart Example | Notes |
--- | --- | ---
`@CreditCardNumber(ignoreNonDigitCharacters=)` |  `(pattern).type = "@CreditCardNumber"` | TODO: what do we do about ignoring non-digit characters?
`@EAN` | `(pattern).type = "@EAN"` | TODO: have type for EAN value.
`@Email` | `(pattern).type = "@Email"` | The string contains well-formed email address. Spine provides value type `EmailAddress` too.
`@NotBlank` | TODO |
`@NotEmpty` | TODO | 
`@URL(protocol=,host=,port=,regexp=,flags=)` | TODO |
