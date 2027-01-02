# AGENTS.md — `fr.opensagres.xdocreport-1.0.6/src/main/java/fr/opensagres/xdocreport/document/preprocessor/sax`

Vendored XDocReport 1.0.6 SAX preprocessing base. Repackaged for OSGi.

| File | Purpose |
| --- | --- |
| `SAXXDocPreprocessor.java` | `public abstract class SAXXDocPreprocessor`. `preprocess(entryName, reader, writer, fieldsMetadata, ...)` runs the SAX pass. `getSource`, `closeSource` handle the input stream. Subclasses implement `createBufferedDocumentContentHandler`. |
