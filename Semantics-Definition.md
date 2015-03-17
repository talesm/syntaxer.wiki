The semantic definition is defined using the opposite arrow from the token definition: `-->`. The semantic definition name can be either the type name or the operation name prefixed with the type name and a dash: `type` or `type-operation`.

The definition of a type is a series of **fields** separated by space, each being a expression. The definition of a operation is a series of statements, either checks or changes, separated by spaces. A check is a expression, where falsy means it failed. The change has the form [*pos*]=*expression*.

Expression
===========

An expression can be one of bellow (combination is possible):

- *expression*|*expression* &ndash; set concatenation;
- [] &ndash; empty set;
- [*expression*] &ndash; unitary set;
- \\*pos*\\ &ndash; get value from position;
- \\*pos*[*expression*]\\ &ndash; the position of the *expression* in a set or 0;
- $ &ndash; token value use;
- $*operation* &ndash; operation over parametrized stackvalue.

Operation
=========

It is the same meaning from the use on [[Syntax Deffinition]]. The operation definition is simple, it can be one of the bellow:

- *name*[*expression*] &ndash; parametrized call;
- *name* &ndash; non-parametrized call.