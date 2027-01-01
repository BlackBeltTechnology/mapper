# AGENTS.md — `mapper-itest/src/test/java/hu/blackbelt/mapper/itest`

Pax Exam integration test of the OSGi coercer service in Karaf.

| File | Purpose |
| --- | --- |
| `CoercerServiceTest.java` | Pax Exam `PerClass` test. `config()` installs `mapper-osgi` and `mapper-jodatime` features, sets alias `DefaultCoercerService`, and configures the joda converters. Tests: `testStringToLong`, `testLongToDate`, `testStringToJodaLocalDate`. Field `stringToLocalDateConverter` is injected but no test body uses it. |
