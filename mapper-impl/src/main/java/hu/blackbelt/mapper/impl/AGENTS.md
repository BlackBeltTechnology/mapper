# AGENTS.md — `mapper-impl/src/main/java/hu/blackbelt/mapper/impl`

Core implementation of the mapper API: the default coercer, its OSGi factory, the converter registry and the `Java8Module` that registers the java.time, SQL, UUID and string converters.

| File | Purpose |
| --- | --- |
| `DefaultCoercer.java` | Default `ExtendableCoercer`: `coerce(S, Class<T>)`/`(S, String)`. Null gives null; assignable values are returned as-is (by name: same class name or `Object`); else converters, `toString()` for `String`, or via `String`. Bug: `coerce(S, String)` compares `"Void"`, but `void` resolves to `java.lang.Void`, so a non-null value with target `void` is not nulled. |
| `DefaultCoercerFactory.java` | OSGi `@Component` `DefaultCoercerFactory` implementing `CoercerFactory`. Both factory methods return a new `DefaultCoercer`. Uses `ConfigurationPolicy.REQUIRE`, so it is active only with configuration. |
| `DefaultConverterFactory.java` | `ConverterFactory` and `ConverterRegistry` backed by a `ConcurrentHashMap` keyed by `Key(sourceType, targetType)`. `getConverters` returns the live internal set, while the other getters copy. `unregisterConverter` keeps the empty set in the map. |
| `Java8Module.java` | Registers the java.time, SQL, UUID, Date and String converters into a `ConverterFactory`, and sets their formatters. Converters are static fields shared by all instances; each constructor calls `setFormatter` on them. `decorateWithJava8` and `destroy` manage registration. |
