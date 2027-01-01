# AGENTS.md — `mapper-impl/src/test/java/hu/blackbelt/mapper/impl`

Unit tests of the default coercer implementation.

| File | Purpose |
| --- | --- |
| `DefaultCoercerTest.java` | JUnit 5 tests of `DefaultCoercer.coerce`: 26 `@Test` methods, each with `@DisplayName`, for numbers, booleans, dates, times, calendars and `java.sql` types. `testSqlTimeToLocalTime` is `@Disabled` because `java.sql.Time` uses time zones. `testVoid` expects null for `Void.class`. |
