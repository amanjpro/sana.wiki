# Mutation In Sana

Sana does almost use no mutable variable at all. Everything in the framework is
expected to be fully immutable, even name resolution and symbol tables (or
better say definition table), with two exceptions:

1. Id generation in IDGen class relies on `java.uti.AtomicInteger` to generate
   the next id.
2. `tiny.settings.Configurations#SanaConfig` and all its subtypes contain a 
   bunch of mutable fields. This decision was made to make the class both 
   extensible and easy to understand and extend. The good thing about these 
   fields is that its members are all mutable privately (within 
   `tiny.settings.Configurations` and its subclasses) and mutable elsewhere.
