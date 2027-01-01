# AGENTS.md — `mapper-impl/src/main/java/hu/blackbelt/mapper/impl/temporal`

Converters between `java.time`, `java.sql` and `java.util` temporal types and between `String` and those types. The `String` converters have no null check: they throw `NullPointerException` until `setFormatter` is called.

| File | Purpose |
| --- | --- |
| `LocalDateTimeToLocalDateConverter.java` | `Converter<LocalDateTime, LocalDate>`. `apply` returns `toLocalDate()`, so the time part is dropped. |
| `LocalDateTimeToLocalTimeConverter.java` | `Converter<LocalDateTime, LocalTime>`. `apply` returns `toLocalTime()`, so the date part is dropped. |
| `LocalDateTimeToOffsetDateTimeConverter.java` | `Converter<LocalDateTime, OffsetDateTime>`. `apply` uses `atOffset(ZoneOffset.UTC)`. Javadoc says `SQL Time value`, but the input is `LocalDateTime`. |
| `LocalDateTimeToSqlTimestampConverter.java` | `Converter<LocalDateTime, Timestamp>`. `apply` returns `Timestamp.valueOf(localDateTime)`. |
| `LocalTimeToLocalDateTimeConverter.java` | `Converter<LocalTime, LocalDateTime>`. `apply` places the time on `LocalDate.EPOCH` in UTC. Javadoc says `SQL Time value` and `offset datetime`, but the input is `LocalTime`. |
| `LocalTimeToOffsetTimeConverter.java` | `Converter<LocalTime, OffsetTime>`. `apply` returns `atOffset(ZoneOffset.UTC)`. Javadoc is copied: `SQL Time value`, `offset datetime`. |
| `LocalTimeToSqlTimeConverter.java` | `Converter<LocalTime, Time>`. `apply` returns `Time.valueOf(localTime)`. |
| `LocalTimeToSqlTimestampConverter.java` | `Converter<LocalTime, Timestamp>`. `apply` places the time on `LocalDate.EPOCH` in UTC, then calls `Timestamp.valueOf`. |
| `NumberToDateConverter.java` | `Converter<Number, Date>` with `java.util.Date`. `apply` returns `new Date(number.longValue())`. |
| `OffsetDateTimeToLocalDateConverter.java` | `Converter<OffsetDateTime, LocalDate>`. `apply` converts to UTC with `atZoneSameInstant`, then takes the date. |
| `OffsetDateTimeToLocalDateTimeConverter.java` | `Converter<OffsetDateTime, LocalDateTime>`. `apply` converts to UTC with `atZoneSameInstant`, then returns `toLocalDateTime()`. |
| `OffsetDateTimeToSqlTimestampConverter.java` | `Converter<OffsetDateTime, Timestamp>`. `apply` returns `Timestamp.from(toInstant())`. |
| `OffsetTimeToLocalTimeConverter.java` | `Converter<OffsetTime, LocalTime>`. `apply` converts to UTC with `withOffsetSameInstant`, then returns `toLocalTime()`. |
| `OffsetTimeToSqlTimeConverter.java` | `Converter<OffsetTime, Time>`. `apply` converts to UTC, then calls `Time.valueOf`. |
| `SqlTimeToLocalTimeConverter.java` | `Converter<Time, LocalTime>` with `java.sql.Time`. `apply` uses `Instant.ofEpochMilli(getTime())` at UTC. |
| `SqlTimeToOffsetTimeConverter.java` | `Converter<Time, OffsetTime>`. `apply` uses the same epoch millis at UTC. Javadoc says the zone is UTC because the SQL type has none. |
| `SqlTimestampToLocalDateConverter.java` | `Converter<Timestamp, LocalDate>`. `apply` returns `toLocalDateTime().toLocalDate()`, in the JVM default zone. `@Slf4j` is unused. |
| `SqlTimestampToLocalDateTimeConverter.java` | `Converter<Timestamp, LocalDateTime>`. `apply` returns `toLocalDateTime()`, in the JVM default zone. `@Slf4j` is unused. |
| `SqlTimestampToLocalTimeConverter.java` | `Converter<Timestamp, LocalTime>`. `apply` returns `toLocalDateTime().toLocalTime()`, in the JVM default zone. `@Slf4j` is unused. |
| `SqlTimestampToOffsetDateTimeConverter.java` | `Converter<Timestamp, OffsetDateTime>`. `apply` returns `toInstant().atOffset(ZoneOffset.UTC)`. `@Slf4j` is unused. |
| `SqlTimestampToZonedDateTimeConverter.java` | `Converter<Timestamp, ZonedDateTime>`. `apply` returns a UTC value. It logs `warn` when the JVM zone offset at that time is positive. |
| `StringToCalendarConverter.java` | `Converter<String, Calendar>`. `setFormatter(Formatter<Calendar>)` sets the field; `apply` calls `formatter.parseString`. |
| `StringToDateConverter.java` | `Converter<String, Date>` with `java.util.Date`. Same `setFormatter` and `apply` as `StringToCalendarConverter`. `@Slf4j` is unused. |
| `StringToLocalDateConverter.java` | `Converter<String, LocalDate>`. `setFormatter` and `apply` via `formatter.parseString`. |
| `StringToLocalDateTimeConverter.java` | `Converter<String, LocalDateTime>`. `setFormatter` and `apply` via `formatter.parseString`. |
| `StringToLocalTimeConverter.java` | `Converter<String, LocalTime>`. `setFormatter` and `apply` via `formatter.parseString`. |
| `StringToOffsetDateTimeConverter.java` | `Converter<String, OffsetDateTime>`. `apply` parses, then `withOffsetSameInstant(ZoneOffset.UTC)`. |
| `StringToOffsetTimeConverter.java` | `Converter<String, OffsetTime>`. `apply` parses, then `withOffsetSameInstant(ZoneOffset.UTC)`. |
| `StringToSqlDateConverter.java` | `Converter<String, Date>` with `java.sql.Date`. `setFormatter` and `apply` via `formatter.parseString`. |
| `StringToSqlTimeConverter.java` | `Converter<String, Time>` with `java.sql.Time`. `setFormatter` and `apply` via `formatter.parseString`. |
| `StringToSqlTimestampConverter.java` | `Converter<String, Timestamp>`. `setFormatter` and `apply` via `formatter.parseString`. |
| `StringToZonedDateTimeConverter.java` | `Converter<String, ZonedDateTime>`. `setFormatter` and `apply` via `formatter.parseString`; the zone is not changed. |
| `ZonedDateTimeToLocalDateConverter.java` | `Converter<ZonedDateTime, LocalDate>`. `apply` returns `toLocalDateTime().toLocalDate()`, without zone conversion. |
| `ZonedDateTimeToSqlTimestampConverter.java` | `Converter<ZonedDateTime, Timestamp>`. Converts to UTC. Logs `warn` when the zone is not `ZoneOffset.UTC`. Returns a `Timestamp` built from epoch seconds in millis plus the nanos divided by 1000000. |
