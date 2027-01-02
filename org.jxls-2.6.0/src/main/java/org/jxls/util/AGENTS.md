# AGENTS.md — `org.jxls-2.6.0/src/main/java/org/jxls/util`

Repackaged JXLS 2.6.0 OSGi glue. Differs from 2.10.0 in exception handling.

| File | Purpose |
| --- | --- |
| `OsgiJxlsHelper.java` | `OsgiJxlsHelper extends JxlsHelper`. `createTransformer` wraps `IOException` and `InvalidFormatException` in `IllegalStateException("Could not run transformer")`. Static `getProperty(key, defaultValue)` always returns null and ignores `defaultValue`. |
| `OsgiServiceFactoryImpl.java` | Empty `OsgiServiceFactoryImpl` class (4 lines). |
| `TransformerFactory.java` | `createTransformer` wraps `IOException` and `InvalidFormatException` in `IllegalStateException`. Declares a `logger` that this method does not use. |
