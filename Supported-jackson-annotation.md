# Supported jackson annotations

The list of supported annotations is not final and we add more support gradually as needed, feel free to request support for new annotations.

* `@JsonIgnoreProperties(ignoreUnknown = true)`
* `@JsonIgnore`
* `@JsonProperty`
* `@JsonFormat`
* `@JsonInclude`
* `@JsonDeserialize(builder = SomeBuilder.class)`
* `@JsonPOJOBuilder(buildMethodName = "create")`
* `@JsonIdentityInfo` this is a limited support as `@JsonIdentityReference` is not yet supported, but should work for common use cases.
* `@JsonTypeInfo` partial support, see [Polymorphism](https://github.com/DominoKit/domino-jackson/wiki/Polymorphism)
* `@JsonSubTypes` 
