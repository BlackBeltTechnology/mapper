# AGENTS.md — `mapper-jodatime/src/main/java/hu/blackbelt/mapper/jodatime/formatters`

Formatters for Joda-Time types used by the joda converters.

| File | Purpose |
| --- | --- |
| `LocalDateFormatter.java` | OSGi `@Component`; `Formatter<LocalDate>` with ISO `yearMonthDay()` format: `convertValueToString` and `parseString`. `getType` returns `LocalDate.class`. |
