The semantic definition is defined using the opposite arrow from the token definition: `-->`. The semantic definition name can be either the type name or the operation name prefixed with the type name and a dash: `type` or `type-operation`.

The definition of a type is a series of **fields** separated by space. Each field can use the `$` as parameter. It can also call an operation o `$` (like the `$-operation`). If it is used directly, you only should call it on a token. If it is used through operation, you should only call it as an stack-top. If a field uses `'something'` it is a string. If it uses `[expr]` it is an set, where it can be empty or unitary. Multiple sets can be concatenated by juxtaposition, like `[expr][expr]`. Also a set can be returned by a $-operation.

The definition of a operation is a series of statements, either checks or changes, separated by spaces. A check has the form of another operation call or set check ([*pos*][*value*]), the change has the form [*pos*]=*val*, where val can be another function call or set

Expression
===========

An expression can be one of bellow (combination is possible):

- [] &ndash; empty set;
- [*expression*] &ndash; unitary set;
- *expression*|*expression* &ndash; set concatenation;
- \\*pos* &ndash; get value from position;
- \\*pos*[*expression*] &ndash; the position of the *expression* in a set or 0;
- $ &ndash; token value use;
- $-*operation* &ndash; operation over parametrized stackvalue.

Operation
=========

It is the same meaning from the use on [[Syntax Deffinition]]. The operation definition is simple, it can be one of the bellow:

- *name*[*expression*] &ndash; parametrized call;
- *name* &ndash; non-parametrized call.