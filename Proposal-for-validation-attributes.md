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
`@NotNull` | `required = true` | There’s no `null`s in protobuf. The message field must be explicitly set. In Java it’s verified via `hasXxx()` methods.
`@Null` | `absent = true` | The field must be in its default state.
`@AssertTrue` | `assert = true` | The `bool` field must be `true`.
`@AssertFalse` | `assert = false` | The `bool` field must be `false`.
`@DecimalMax(value=,inclusive=)` | `(decimal).max="100.5"; (decimal).inclusive=true` | If `inclusive` true, the comparison is made with equality too.
`@DecimalMin(value=,inclusive=)` | `(decimal.min)="10.1"; (decimal).inclusive=true` |  If `inclusive` true, the comparison is made with equality too.
`@Digits(integer=,fraction=)` | `(digits).integer=3; (digits).fraction=2` |
`@Future` | `when=Time.FUTURE` | The `Timestamp` attribute points to the future.
`@Past` | `when=Time.PAST` | The `Timestamp` attribute points to the past.
`@Max(value=)` | `max=10500.1` | Checks whether a floating point or a long/int value is less or equal to the specified value.
`@Min(value=)` | `min=100.5` | Checks whether a floating point or a long/int value is higher or equal to the specified value.
`@Pattern(regex=,flag=)`| TODO | 
`@Size(min=, max=)` | TODO |
`@Valid` | TODO |

### Constraints provided by Hibernate Validator

| Hibernate Validator Annotation | Spine Counterpart Example | Notes |
--- | --- | ---
`@CreditCardNumber(ignoreNonDigitCharacters=)` |  `(pattern).type = "@CreditCardNumber"` | TODO: what do we do about ignoring non-digit characters?
`@EAN` | `(pattern).type = "@EAN"` | TODO: have type for EAN value.
`@Email` | `(pattern).type = "@Email"` | The string contains well-formed email address. Spine provides value type `EmailAddress` too.
`@NotBlank` | TODO |
`@NotEmpty` | TODO | 
`@URL(protocol=,host=,port=,regexp=,flags=)` | TODO |


