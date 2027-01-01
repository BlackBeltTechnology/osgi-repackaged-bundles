# AGENTS.md — `org.jxls-2.10.0/src/main/java/org/jxls/util`

Repackaged JXLS 2.10.0 OSGi glue: helper, service factory and transformer factory.

| File | Purpose |
| --- | --- |
| `OsgiJxlsHelper.java` | `OsgiJxlsHelper extends JxlsHelper`. `getInstance()` returns a new instance. `createTransformer` delegates to `PoiTransformer`. Static `getProperty(key, defaultValue)` always returns null and ignores `defaultValue`. |
| `OsgiServiceFactoryImpl.java` | Empty `OsgiServiceFactoryImpl` class (4 lines). |
| `TransformerFactory.java` | `createTransformer(InputStream, OutputStream)` returns `PoiTransformer.createTransformer` without catching exceptions. Declares a `logger` that this method does not use. |
