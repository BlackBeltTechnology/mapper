# AGENTS.md — `mapper-osgi/src/main/java/hu/blackbelt/mapper/osgi`

OSGi service that exposes the mapper coercer and collects converters from the registry.

| File | Purpose |
| --- | --- |
| `ExtendableCoercerService.java` | `@Component` extending `DefaultCoercer`, service `Coercer`. `converters` (MULTIPLE, DYNAMIC, GREEDY) bind `registerConverter`, `unregisterConverter`. `start` registers the collected converters in a `ConverterRegistry`. After start, `registerConverter` only adds to `additionalConverters` and `unregisterConverter` only removes from it, so the registry is never updated. |
