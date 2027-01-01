# AGENTS.md — `mapper-jodatime/src/main/java/hu/blackbelt/mapper/jodatime`

Joda-Time support for the mapper: converters between `org.joda.time.LocalDate` and `String`, and a module that registers them.

| File | Purpose |
| --- | --- |
| `JodaTimeModule.java` | Registers the joda converters in a `ConverterFactory`. `CONVERTERS`, `LOCAL_DATE_FORMATTER` and the converter instances are `static`, so every module instance shares and re-configures them. `decorateWithJodaTime(ExtendableCoercer)` registers them in that coercer's `ConverterFactory` and returns a new `DefaultCoercer` using it. |
| `LocalDateToStringConverter.java` | OSGi `@Component`; `Converter<LocalDate, String>`. `@Reference Formatter<LocalDate> formatter`; `apply` calls `convertValueToString`. |
| `StringToLocalDateConverter.java` | OSGi `@Component`; `Converter<String, LocalDate>`. `@Reference Formatter<LocalDate> formatter`; `apply` calls `parseString`. |
