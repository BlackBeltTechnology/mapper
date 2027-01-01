# AGENTS.md — `mapper-api/src/main/java/hu/blackbelt/mapper/api`

Public API of the mapper: interfaces for coercion, converter registration and string formatting, plus the `ConverterException` type. Contains no implementation; implementations live in `mapper-impl`.

| File | Purpose |
| --- | --- |
| `Coercer.java` | Interface `Coercer` with `coerce(S sourceValue, Class<T> targetClass)` and `coerce(S sourceValue, String targetClassName)`. The javadoc does not say what happens when no conversion exists. |
| `CoercerFactory.java` | Interface `CoercerFactory` with `getCoercerInstance()` and `getExtendableCoercerInstance()`. Javadoc typo "Corercer". No lifecycle or instance-reuse contract is documented. |
| `Converter.java` | Interface `Converter<S, T>` extends `Function<S, T>`: `getSourceType()`, `getTargetType()` and `apply(S)`. The type tokens are supplied by implementors and are not tied to `apply` by the interface. |
| `ConverterException.java` | Unchecked `RuntimeException` for unsupported or invalid conversions. Constructors `(String)` and `(String, Throwable)`. |
| `ConverterFactory.java` | Interface `ConverterFactory` extends `ConverterRegistry`: `getConvertersFrom`, `getConvertersTo` (Class and String overloads) and `getConverters`, each returning raw `Collection<Converter>`. |
| `ConverterRegistry.java` | Interface `ConverterRegistry` with `registerConverter` and `unregisterConverter` for `Converter<S, T>`. The file does not state what a duplicate registration does. |
| `ExtendableCoercer.java` | Interface `ExtendableCoercer` extends `Coercer` with `getConverterFactory()`, which returns the `ConverterFactory` that supplies converters. Javadoc has a missing space in "a{@link". |
| `Formatter.java` | Interface `Formatter<T>`: `convertValueToString(T)`, `parseString(String)` and `getType()`, for structured types to and from string. The javadoc does not say what `parseString` does on malformed input. |
