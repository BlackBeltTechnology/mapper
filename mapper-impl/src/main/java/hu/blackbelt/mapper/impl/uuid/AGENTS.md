# AGENTS.md — `mapper-impl/src/main/java/hu/blackbelt/mapper/impl/uuid`

Converter for UUID values in the mapper implementation.

| File | Purpose |
| --- | --- |
| `StringToUuidConverter.java` | `Converter<String, UUID>`. `apply` calls `UUID.fromString(s)` with no null or format check. |
