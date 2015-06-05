# The Glorified Database (Or simply the big database)


Sana does not use symbol table in its traditional sense. It uses an *id* based
database that maps unique *id*s to trees. Each definition has assigned an *id*
to it, that is done in *id assigning* phase. At the same phase blocks (and the
trees that are not definitions but introduce new scopes) also get assigned.
Again, in the same phase we assign lexical owners to tree that. Owner of tree
`A` is the tree that syntactically contains `A`. For example in the following
example:

```
package b                      // has no owner

class A {                      // package b is the owner of class A
  int z;                       // class B is the owner of field z 
  int m(int x, int y) {        // class B is the owner of method m
                               // method m is the owner of parameter
                               // x and y
    int z = ...;               // method m is the owner of z
    for(int i; i ...; ...) {   // the block that for loop defines, is the owner
                               // of i
    
    }
  }
}
```

We store these information in a multi-table database. Each table represents a
lexical scope. We will have a root table which assigns compilation units to
their ids. A compilation unit has a table too, which either contains simple
definitions (like variables) or pointers to definitions that can contain other
definitions (like methods). The more complex definitions themselves have their
own table to assign defined trees.

Once this is done, scoping becomes trivial. There still two issues remain,
inheritance and import. To support those the tables provide lookup mask, i.e.
you the caller specifies which access modifier it can access, for example a
class can only access protected or more visible members from its parent, that
means it needs to use private as the lookup mask when searches in the inherited
definitions.
