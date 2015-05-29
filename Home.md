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

Sana doesn't use *Symbol Table* for name resolution, but it uses a novel *id*
based table. All the AST nodes that introduce a new name will get a *unique
id*, this id is stored in a shared table, using a [state
monad](http://eed3si9n.com/learning-scalaz/State.html). Whenever a *use* node
is found, we lookup up the table and find its proper tree. Trees may never
change their ids, and this help the uses point to the right tree even after the
pointed tree itself is updated.

Currently the compiler has the following phases:
* Parser
* Well-formedness checker: Since the AST nodes are quite flexible, we need this
  extra phase to make sure that the generated trees are well-formed.
* IdAssigner: A compilation phase that assigns a unique id to every *DEF*
* OwnerAssigner: Computes the owners of the trees
* Namer: Binds the uses to the defs
* Typer: Type-checks (and ascribes types) the AST


## The Language

The goal of Sana is to have a full Java compiler that is ready to be extended
to other language, by adding more compilation phases (static checks,
transformation phases), and/or adding new AST trees.

Sana offers a very small base language called **tiny**, which almost has no
element at all, this language provides some necessary utilities that are used
in the languages built on top of Sana.

The first real language supported by Sana is called **calcj**, it is a subset
of Java and has binary expressions, unary expressions, postfix expressions
literals and cast only. Cast is needed for unary operations.

Calcj is extended by **primj** by adding conditional statements, loops, ternary
expressions, functions (at this level it is function not method), variables (no
fields yet), function application and assignments.

To achieve modularity, we break down the features of Java language into smaller
ones as shown in [[Language\ Modules]].
