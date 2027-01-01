# AGENTS.md — `mapper-impl/src/main/java/hu/blackbelt/mapper/impl/logical`

Converters for logical (boolean) values. Holds only the string-to-boolean converter.

| File | Purpose |
| --- | --- |
| `StringToBooleanConverter.java` | `Converter<String, Boolean>` via `Boolean.parseBoolean`. Any value other than true, ignoring case, gives false with no error, so yes or 1 silently become false. |
