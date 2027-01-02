# AGENTS.md — `org.jxls-3.0.0/src/main/java/org/jxls/util`

Repackaged JXLS 3.0.0 OSGi glue and logger.

| File | Purpose |
| --- | --- |
| `JxlsSlf4jLogger.java` | `JxlsLogger` implementation. Its `handle*Exception` methods throw `JxlsException` without logging; `handleSheetNameChange` logs at info; `warn` and `error` log through slf4j, and `error` then throws `JxlsException`. |
| `OsgiJxlsHelper.java` | `OsgiJxlsHelper extends JxlsPoiTemplateFillerBuilder`. `getInstance()` returns a new instance. `createTransformer` delegates to `TransformerFactory`. Static `getProperty(key, defaultValue)` always returns null and ignores `defaultValue`. |
| `OsgiServiceFactoryImpl.java` | Empty `OsgiServiceFactoryImpl` class (4 lines). |
| `TransformerFactory.java` | `createTransformer` uses static `poiTransformerFactory` with `JxlsStreaming.STREAMING_ON` and a new `JxlsSlf4jLogger`. |
