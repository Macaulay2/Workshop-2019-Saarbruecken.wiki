Put some questions here:

Is it OK to put `debug SomePackage` at the beginning of my package? Is there a better way to access internal functions of `OtherPackage` from within my package? (Marc)

***

What are the differences between the various functions: presentation, minimalPresentation, prune, trim etc.?
Say we are given a module in a subquotient form and we want to compute some things with it. In general, is it recommended to rather use a presentation and/or the other functions above and compute that way?
Are these functions implemented correctly for D-modules by any chance? (Andras)

***

How can one programmatically obtain the string `ZZ-module, submodule of ZZ^2` that is printed after the following? (Markus)

```
i1 : kernel matrix {{1,2},{3,6}}

o1 = image | 2  |
           | -1 |

                               2
o1 : ZZ-module, submodule of ZZ
```
(`class o1` just gives `Module`)

***

Is there a client-server protocol for Macaulay2 that allows external software to communicate with M2, or how difficult is it to implement this? (Markus)
