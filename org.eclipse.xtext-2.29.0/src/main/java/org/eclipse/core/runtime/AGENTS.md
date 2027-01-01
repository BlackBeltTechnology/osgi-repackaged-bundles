# AGENTS.md — `org.eclipse.xtext-2.29.0/src/main/java/org/eclipse/core/runtime`

Own copy of an `org.eclipse.core.runtime` class in the Xtext 2.29.0 bundle, whose POM excludes `org.eclipse.equinox.common` from the Xtext dependency.

| File | Purpose |
| --- | --- |
| `OperationCanceledException.java` | `public final class OperationCanceledException extends RuntimeException`. Thrown to abort a cancelled long-running method. Byte-identical to the 2.39.0 copy. |
