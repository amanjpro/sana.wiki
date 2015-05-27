# Sana Compiler Framework

Sana is an extensible compiler framework written in Scala. As a research
project, Sana aims to be both easy-to-use and safe. Sana's design has a number
of consideration, the framework heavily uses monads, cake-pattern and
immutability everywhere.



## Naming

Sana is a Kurdish word, means easy.

## Architecture

Sana consists of a number of compilation phases, each phase does exactly one
task, this might slow down compilation process, but on the other hand it makes
the compiler easier to understand.
