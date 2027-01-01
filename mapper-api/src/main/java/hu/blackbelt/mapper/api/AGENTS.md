# AGENTS.md — `mapper-api/src/main/java/hu/blackbelt/mapper/api`

Public API of the mapper: interfaces for coercion, converter registration and string formatting, plus the `ConverterException` type. Contains no implementation; implementations live in `mapper-impl`.

| File | Purpose |
| --- | --- |
| `Coercer.java` | Interface `Coercer` with `coerce(S sourceValue, Class<T> targetClass)` and `coerce(S sourceValue, String targetClassName)`. The javadoc does not say what happens when no conversion exists. |
| `CoercerFactory.java` | Interface `CoercerFactory` with `getCoercerInstance()` and `getExtendableCoercerInstance()`. The class javadoc says it gives a new coercer instance (typo "Corercer"). No other lifecycle contract is documented. |
| `Converter.java` | Interface `Converter<S, T>` extends `Function<S, T>`: `getSourceType()` returns `Class<S>`, `getTargetType()` returns `Class<T>`, and `apply(S)` returns `T`. Implementors supply the type tokens. |
| `ConverterException.java` | Unchecked `RuntimeException`; the javadoc says it is thrown on unsupported/invalid conversions. Constructors `(String)` and `(String, Throwable)`. `mapper-impl` does not use it for every failure: a missing converter gives a different exception. |
| `ConverterFactory.java` | Interface `ConverterFactory` extends `ConverterRegistry`: `getConvertersFrom`, `getConvertersTo` (Class and String overloads) and `getConverters`, each returning raw `Collection<Converter>`. |
| `ConverterRegistry.java` | Interface `ConverterRegistry` with `registerConverter` and `unregisterConverter` for `Converter<S, T>`. The file does not state what a duplicate registration does. |
| `ExtendableCoercer.java` | Interface `ExtendableCoercer` extends `Coercer` with `getConverterFactory()`, which returns the `ConverterFactory` that supplies converters. Javadoc has a missing space in "a{@link". |
| `Formatter.java` | Interface `Formatter<T>`: `convertValueToString(T)`, `parseString(String)` and `getType()`, for structured types to and from string. The javadoc does not say what `parseString` does on malformed input. |
