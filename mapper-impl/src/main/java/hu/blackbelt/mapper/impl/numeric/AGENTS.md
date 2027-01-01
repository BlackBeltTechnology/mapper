# AGENTS.md — `mapper-impl/src/main/java/hu/blackbelt/mapper/impl/numeric`

Converters between numeric types (`String` to `BigDecimal`, `BigInteger`, `Byte`, `Character`, `Double`, `Float`, `Integer`, `Long`, `Short`) and `Date` to `Long`. Each class is a `Converter` with fixed source and target types.

| File | Purpose |
| --- | --- |
| `DateToLongConverter.java` | `Converter<Date, Long>` returning `getTime()`. `apply` has Lombok `@NonNull`, so a null `Date` throws a NullPointerException. |
| `StringToBigDecimalConverter.java` | `Converter<String, BigDecimal>` via `new BigDecimal(s)`. Invalid text throws NumberFormatException. |
| `StringToBigIntegerConverter.java` | `Converter<String, BigInteger>` via `toBigIntegerExact()`. A fractional value throws ArithmeticException. |
| `StringToByteConverter.java` | `Converter<String, Byte>` via `byteValueExact()`. Fractional or out-of-range text throws ArithmeticException. |
| `StringToCharacterConverter.java` | `Converter<String, Character>` returning `charAt(0)`. Input length must be 1, otherwise `ConverterException` with "Length must be 1". |
| `StringToDoubleConverter.java` | `Converter<String, Double>` via `new BigDecimal(s).doubleValue()`. Invalid text throws NumberFormatException; too-large values become infinity silently. |
| `StringToFloatConverter.java` | `Converter<String, Float>` via `floatValue()`. Precision loss and overflow to infinity happen without any error. |
| `StringToIntegerConverter.java` | `Converter<String, Integer>` via `intValueExact()`. Fractional or out-of-range text throws ArithmeticException. |
| `StringToLongConverter.java` | `Converter<String, Long>` via `longValueExact()`. Fractional or out-of-range text throws ArithmeticException. |
| `StringToShortConverter.java` | `Converter<String, Short>` via `shortValueExact()`. Fractional or out-of-range text throws ArithmeticException. |
