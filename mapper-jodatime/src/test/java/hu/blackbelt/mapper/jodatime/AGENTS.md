# AGENTS.md — `mapper-jodatime/src/test/java/hu/blackbelt/mapper/jodatime`

Unit tests of the Joda-Time coercer decoration.

| File | Purpose |
| --- | --- |
| `JodaTimeCoercerTest.java` | JUnit 5 test of `decorateWithJodaTime(new DefaultCoercer())`. `testLocalDate` round-trips `"2019-07-31"` to `LocalDate` and back. Its `@DisplayName` says `(with time)`, but the test uses a date only. |
