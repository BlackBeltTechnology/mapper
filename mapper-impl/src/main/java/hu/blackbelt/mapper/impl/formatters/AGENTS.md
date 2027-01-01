# AGENTS.md — `mapper-impl/src/main/java/hu/blackbelt/mapper/impl/formatters`

`Formatter` implementations for java.time, `java.util.Calendar`/`Date` and `java.sql` date/time types. Each class converts one type to and from `String` using ISO `DateTimeFormatter` formats.

| File | Purpose |
| --- | --- |
| `CalendarFormatter.java` | `Formatter<Calendar>` with `ISO_ZONED_DATE_TIME`. `convertValueToString` casts to `GregorianCalendar`, so other `Calendar` subclasses fail with a ClassCastException. `parseString` wraps parse errors in `ConverterException`. |
| `DateFormatter.java` | `Formatter<Date>` with `ISO_LOCAL_DATE`: formats the date part in the system zone and parses to start of day. The parse error message says "LocalDateTime" although the value is a date. |
| `DateWithTimeFormatter.java` | `Formatter<Date>` with `ISO_LOCAL_DATE_TIME`, converting through `ZoneId.systemDefault()` in both directions. Results depend on the JVM default zone. |
| `LocalDateFormatter.java` | `Formatter<LocalDate>` with `ISO_LOCAL_DATE`. Parse failures throw `ConverterException`. |
| `LocalDateTimeFormatter.java` | `Formatter<LocalDateTime>` with `ISO_LOCAL_DATE_TIME`. `parseString` falls back to offset date-time (converted to UTC), then to `LocalTime`, which yields date 1970-01-01. The final `IllegalArgumentException` has the first exception as cause. |
| `LocalTimeFormatter.java` | `Formatter<LocalTime>` with `ISO_LOCAL_TIME`. Parse failures throw `ConverterException`. |
| `OffsetDateTimeFormatter.java` | `Formatter<OffsetDateTime>` with `ISO_OFFSET_DATE_TIME`. `parseString` falls back to local date-time with UTC offset. The final `IllegalArgumentException` has the first exception as cause. |
| `OffsetTimeFormatter.java` | `Formatter<OffsetTime>` built on `ISO_OFFSET_DATE_TIME`, which needs a date, so formatting an `OffsetTime` throws, and a time-only string such as `10:00:00+01:00` fails to parse with `ConverterException`. |
| `SqlDateFormatter.java` | `Formatter<java.sql.Date>` with `ISO_LOCAL_DATE`: formats `toLocalDate()`, parses to start of day in the system zone. The parse error message says "LocalDateTime" although the value is a date. |
| `SqlTimeFormatter.java` | `Formatter<Time>` with `ISO_LOCAL_TIME`. Parses with `Time.valueOf(LocalTime)`; parse failures throw `ConverterException`. |
| `SqlTimestampFormatter.java` | `Formatter<Timestamp>` with `ISO_LOCAL_DATE_TIME`. Parses with `Timestamp.valueOf(LocalDateTime)`; parse failures throw `ConverterException`. |
| `ZonedDateTimeFormatter.java` | `Formatter<ZonedDateTime>` with `ISO_ZONED_DATE_TIME` in both directions. Parse failures throw `ConverterException`. |
