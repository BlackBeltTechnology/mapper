# AGENTS.md — `mapper-itest/src/test/java/hu/blackbelt/mapper/itest/utils`

Pax Exam and Karaf helpers shared by the mapper integration tests.

| File | Purpose |
| --- | --- |
| `KarafFeatureProvider.java` | Static helpers (328 lines): `karafConfig`, `configureVmOptions`, `karafUrl`, `getKarafPort` (system property `karafPort`, else `getFreePort`), `getFreePort`, `getOsgiService` (3 overloads, default timeout `SERVICE_TIMEOUT` 30000), `findBundleByName`, `assertBundleStarted`, `waitWebPage`. `getFreePort` prints to stdout and drops the `IOException` cause. |
