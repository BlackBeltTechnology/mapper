# AGENTS.md — `mapper-impl/src/main/java/hu/blackbelt/mapper/impl/string`

Converters from date and time types to `String`. Each class is a `Converter<T, String>` that delegates to a `Formatter<T>` injected through `setFormatter`. Formatters are set by `Java8Module`.

| File | Purpose |
| --- | --- |
| `CalendarToStringConverter.java` | `Converter<Calendar, String>`: `apply` calls the `Formatter<Calendar>` from `setFormatter`. Without a formatter, `apply` throws NullPointerException; there is no check. |
| `DateToStringConverter.java` | `Converter<Date, String>`: `apply` calls the `Formatter<Date>` from `setFormatter`. No null check on the formatter. |
| `LocalDateTimeToStringConverter.java` | `Converter<LocalDateTime, String>`: `apply` calls the `Formatter<LocalDateTime>` from `setFormatter`. No null check on the formatter. |
| `LocalDateToStringConverter.java` | `Converter<LocalDate, String>`: `apply` calls the `Formatter<LocalDate>` from `setFormatter`. No null check on the formatter. |
| `LocalTimeToStringConverter.java` | `Converter<LocalTime, String>`: `apply` calls the `Formatter<LocalTime>`. The `apply` parameter is named `LocalTime`, which shadows the type name. No null check on the formatter. |
| `OffsetDateTimeToStringConverter.java` | `Converter<OffsetDateTime, String>`: `apply` calls the `Formatter<OffsetDateTime>` from `setFormatter`. No null check on the formatter. |
| `OffsetTimeToStringConverter.java` | `Converter<OffsetTime, String>`: `apply` calls the `Formatter<OffsetTime>` from `setFormatter`. No null check on the formatter. |
| `SqlDateToStringConverter.java` | `Converter<Date, String>` for `java.sql.Date`: `apply` calls the `Formatter<Date>` from `setFormatter`. No null check on the formatter. |
| `SqlTimeToStringConverter.java` | `Converter<Time, String>`: `apply` calls the `Formatter<Time>`. The `apply` parameter is named `Time`, which shadows the type name. No null check on the formatter. |
| `SqlTimestampToStringConverter.java` | `Converter<Timestamp, String>`: `apply` calls the `Formatter<Timestamp>` from `setFormatter`. No null check on the formatter. |
| `ZonedDateTimeToStringConverter.java` | `Converter<ZonedDateTime, String>`: `apply` calls the `Formatter<ZonedDateTime>` from `setFormatter`. No null check on the formatter. |
