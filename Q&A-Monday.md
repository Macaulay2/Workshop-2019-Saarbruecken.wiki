Feel free to ask a question!


***

Q1. Objects over multiple rings (Yeongrak Kim)

If we define a ring as a local variable inside a method, M2 generates a new base ring at each time. Hence, it is impossible to take further operations on results, unless we define a global variable outside the method.
```
S=QQ[x,y,z];
M1=random(S^3, S^{3:-1}); 
M2=random(S^3,S^{3:-1}); 
M1+M2 

-- quotient out the last variable 
test=method() 
test(Matrix):= M->( 
    n:=numgens ring M; 
    R:=(coefficientRing S)[t_0..t_(n-2)]; 
    phi:=map(R,S,matrix{{t_0..t_(n-2), 0}}); 
    phi M  
   ) 

-- does not work since their rings are different 
test(M1)+test(M2) 
ring test M1 === ring test M2 

-- The following makes sense, but use global T and psi 
T=(coefficientRing S)[u,v] 
psi=map(T,S,{T_0,T_1,0}) 
psi(M1)+psi(M2) 
```

What is a better option to implement a method with different base rings as inputs, however, we need to play with several outputs sometimes? 

ANSWER:  Use "memoize", as shown here, to minimize the number of rings returned:
```

i2 : help memoize

o2 = memoize -- record results of function evaluation for future use
     ***************************************************************

     Description
     ===========

     memoize f -- produces, from a function f, a new function that behaves the same as f, but remembers
     previous answers to be provided the next time the same arguments are presented.


     +---------------------------------------------------------+
     |i1 : fib = n -> if n <= 1 then 1 else fib(n-1) + fib(n-2)|
     |                                                         |
     |o1 = fib                                                 |
     |                                                         |
     |o1 : FunctionClosure                                     |
     +---------------------------------------------------------+
     |i2 : time fib 28                                         |
     |     -- used 0.362113 seconds                            |
     |                                                         |
     |o2 = 514229                                              |
     +---------------------------------------------------------+
     |i3 : fib = memoize fib                                   |
     |                                                         |
     |o3 = fib                                                 |
     |                                                         |
     |o3 : FunctionClosure                                     |
     +---------------------------------------------------------+
     |i4 : time fib 28                                         |
     |     -- used 0.00003202 seconds                          |
     |                                                         |
     |o4 = 514229                                              |
     +---------------------------------------------------------+
     |i5 : time fib 28                                         |
     |     -- used 1.579e-6 seconds                            |
     |                                                         |
     |o5 = 514229                                              |
     +---------------------------------------------------------+


     The function memoize operates by constructing a "MutableHashTable" in which the argument sequences are
     used as keys for accessing the return value of the function.


     An optional second argument to memoize provides a list of initial values, each of the form x => v, where v
     is the value to be provided for the argument x.


     Warning: when the value returned by f is "null", it will always be recomputed, even if the same arguments
     are presented.


     Warning: the new function created by memoize will save references to all arguments and values it
     encounters, and this will often prevent those arguments and values from being garbage-collected as soon as
     they might have been.  If the arguments are implemented as mutable hash tables (modules, matrices and
     rings are implemented this way) then a viable strategy is to stash computed results in the arguments
     themselves.  See also CacheTable.

     Ways to use memoize :
     =====================

       * memoize(Function)
       * memoize(Function,List)

o2 : DIV

i3 : f = (k,n) -> k[t_0..t_(n-2)]

o3 = f

o3 : FunctionClosure

i4 : f (QQ,3)

o4 = QQ[t , t ]
         0   1

o4 : PolynomialRing

i5 : f (QQ,3)

o5 = QQ[t , t ]
         0   1

o5 : PolynomialRing

i6 : o4_0

o6 = t
      0

o6 : QQ[t , t ]
         0   1

i7 : o5_0

o7 = t
      0

o7 : QQ[t , t ]
         0   1

i8 : o4_0 + o5_0
stdio:8:6:(3): error: expected pair to have a method for '+'

i9 : g = memoize f

o9 = g

o9 : FunctionClosure

i10 : g (QQ,3)

o10 = QQ[t , t ]
          0   1

o10 : PolynomialRing

i11 : g (QQ,3)

o11 = QQ[t , t ]
          0   1

o11 : PolynomialRing

i12 : oo === ooo

o12 = true

i14 : o10_0 + o11_0

o14 = 2t
        0

o14 : QQ[t , t ]
          0   1

i15 : o4 === o5

o15 = false
```

***

Q2. (Markus)

Occasionally, some messages refer to files in `/Users/dan`. Is this intended? For example:

    i1 : code assert
    stdio:1:1:(3): error: couldn't find file /Users/dan/src/M2/M2.git/M2/Macaulay2/d/startup.m2.in

ANSWER: No, it was not intended.  Perhaps it can be fixed, so during the session, I showed how to
create an "issue" on github.  Here it is: https://github.com/Macaulay2/M2/issues/1005

***

Q3.

This question concerned how to use `y` and `y_0` simultaneously as variables in rings.  The answer was that it is not really possible, since, in order to access `y_0`, `y` has to have as its value a table that includes an entry for getting the value of `y_0`.  The discussion led to this code:
```

i18 : QQ[y]

o18 = QQ[y]

o18 : PolynomialRing

i19 : QQ[y_0]
stdio:19:5:(3): error: no method for binary operator _ applied to objects:
--            y (of class QQ[y])
--      _     0 (of class ZZ)

i20 : y

o20 = y

o20 : QQ[y]

i21 : QQ[symbol y_0]
warning: clearing value of symbol y to allow access to subscripted variables based on it
       : debug with expression   debug 9371   or with command line option   --debug 9371

o21 = QQ[y ]
          0

o21 : PolynomialRing

i22 : y

o22 = y

o22 : IndexedVariableTable

i23 : peek oo

o23 = IndexedVariableTable{0 => y      }
                                 0
                           symbol$ => y

i24 : tt

o24 = tt

o24 : Symbol

i25 : tt = symbol tt

o25 = tt

o25 : Symbol

i26 : local u

o26 = u

o26 : Symbol

i27 : u

i28 : mutable y

o28 = true

i30 : loadPackage "Foo"
--warning: symbol "sin" in Core.Dictionary is shadowed by a symbol in Foo.Dictionary
--  use the synonym Core$sin

o30 = Foo

o30 : Package

i31 : FOO

o31 = FOO

o31 : PolynomialRing

i32 : vars FOO

o32 = | y_0 y_1 |

                1         2
o32 : Matrix FOO  <--- FOO

i33 : y_0

o33 = y
       0

o33 : QQ[y ]
          0

i34 : FOO_0

o34 = y
       0

o34 : FOO

i35 : vars FOO

o35 = | y_0 y_1 |

                1         2
o35 : Matrix FOO  <--- FOO

i36 : y_0 * oo
stdio:36:5:(3): error: no method found for applying promote to:
     argument 1 :  y  (of class QQ[y ])
                    0               0
     argument 2 :  FOO

i37 : degreesRing o21

o37 = ZZ[T]

o37 : PolynomialRing

i38 : T

o38 = T

o38 : Symbol

i39 : use degreesRing o21

o39 = ZZ[T]

o39 : PolynomialRing

i40 : T

o40 = T

o40 : ZZ[T]

i41 : help Variable

o41 = Variable -- specify a name for a variable
      *****************************************

      Description
      ===========

      Variable => x -- an option used with "GF", to specify a symbol to be used as a name for the generator of
      the Galois field.

      Functions with optional argument named Variable :
      =================================================

        * GF(..., Variable => ...), see "GF" -- make a finite field
        * Grassmannian(..., Variable => ...), see "Grassmannian(ZZ,ZZ)" -- the Grassmannian of linear subspaces
          of a vector space
        * "idealizer(..., Variable => ...)" -- Sets the name of the indexed variables introduced in computing
          the endomorphism ring Hom(J,J).
        * "integralClosure(..., Variable => ...)" -- set the base letter for the indexed variables introduced
          while computing the integral closure
        * "integralClosures(..., Variable => ...)"
        * intersectInP(..., Variable => ...), see "intersectInP(..., BasisElementLimit => ...)" -- Option for
          intersectInP
        * multiplicity(..., Variable => ...), see "intersectInP(..., BasisElementLimit => ...)" -- Option for
          intersectInP
        * "makeS2(..., Variable => ...)" -- Sets the name of the indexed variables introduced in computing the
          S2-ification.
        * "ringFromFractions(..., Variable => ...)"
        * Schubert(..., Variable => ...), see "Schubert(ZZ,ZZ,VisibleList)" -- find the Pluecker ideal of a
          Schubert variety
        * distinguished(..., Variable => ...), see "symmetricKernel(..., Variable => ...)" -- Choose name for
          variables in the created ring
        * isReduction(..., Variable => ...), see "symmetricKernel(..., Variable => ...)" -- Choose name for
          variables in the created ring
        * jacobianDual(..., Variable => ...), see "symmetricKernel(..., Variable => ...)" -- Choose name for
          variables in the created ring
        * normalCone(..., Variable => ...), see "symmetricKernel(..., Variable => ...)" -- Choose name for
          variables in the created ring
        * reesAlgebra(..., Variable => ...), see "symmetricKernel(..., Variable => ...)" -- Choose name for
          variables in the created ring
        * reesIdeal(..., Variable => ...), see "symmetricKernel(..., Variable => ...)" -- Choose name for
          variables in the created ring
        * specialFiber(..., Variable => ...), see "symmetricKernel(..., Variable => ...)" -- Choose name for
          variables in the created ring
        * specialFiberIdeal(..., Variable => ...), see "symmetricKernel(..., Variable => ...)" -- Choose name
          for variables in the created ring
        * "symmetricKernel(..., Variable => ...)" -- Choose name for variables in the created ring

      For the programmer
      ==================

      The object "Variable" is a symbol.

o41 : DIV

i42 : help reesIdeal

o42 = reesIdeal -- Compute the defining ideal of the Rees Algebra
      ***********************************************************

      Synopsis
      ========

        * Usage: reesIdeal MreesIdeal(M,f)
        * Inputs:
            * M, a module, or an ideal of a quotient polynomial ring $R$
            * f, a ring element, any non-zerodivisor in ideal or the first Fitting ideal of the module.
              Optional
        * Optional inputs:
            * BasisElementLimit => ..., 
            * DegreeLimit => ...,  -- Bound the degrees considered in the saturation step. Defaults to infinity
            * Jacobian => ..., 
            * MinimalGenerators => ...,  -- Whether the saturation step returns minimal generators
            * PairLimit => ...,  -- Bound the number of s-pairs considered in the saturation step
            * Strategy => ...,  -- Choose a strategy for the saturation step
            * Variable => ..., 
        * Outputs:
            * an ideal, defining the Rees algebra of M

      Description
      ===========

      This routine gives the user a choice between two methods for finding the defining ideal of the Rees
      algebra of an ideal or module $M$ over a ring $R$: The command {\tt reesIdeal(M)} computes a versal
      embedding $g: M\to G$ and a surjection $f: F\to M$ and returns the result of symmetricKernel(gf).

      When M is an ideal (the usual case) or in characteristic 0, the same ideal can be computed by an
      alternate method that is often faster. If the user knows a non-zerodivisor $a\in{} R$ such that
      $M[a^{-1}$ is a free module (for example, when M is an ideal, any non-zerodivisor $a \in{} M$ then it is
      often much faster to compute {\tt reesIdeal(M,a)} which computes the saturation of the defining ideal of
      the symmetric algebra of M with respect to a. This gives the correct answer even under the slightly
      weaker hypothesis that $M[a^{-1}]$ is {\em of linear type}. (See also "isLinearType".)



      +-----------------------------------------------------------------------------+
      |i1 : kk = ZZ/101;                                                            |
      +-----------------------------------------------------------------------------+
      |i2 : S=kk[x_0..x_4];                                                         |
      +-----------------------------------------------------------------------------+
      |i3 : i= trim monomialCurveIdeal(S,{2,3,5,6})                                 |
      |                                                                             |
      |                          2                       3      2     2      2   2  |
      |o3 = ideal (x x  - x x , x  - x x , x x  - x x , x  - x x , x x  - x x , x x |
      |             2 3    1 4   2    0 4   1 2    0 3   3    2 4   1 3    0 4   1 3|
      |     ------------------------------------------------------------------------|
      |                3    2                                                       |
      |     - x x x , x  - x x )                                                    |
      |        0 2 4   1    0 4                                                     |
      |                                                                             |
      |o3 : Ideal of S                                                              |
      +-----------------------------------------------------------------------------+
      |i4 : time V1 = reesIdeal i;                                                  |
      |     -- used 0.0268453 seconds                                               |
      |                                                                             |
      |o4 : Ideal of S[w , w , w , w , w , w , w ]                                  |
      |                 0   1   2   3   4   5   6                                   |
      +-----------------------------------------------------------------------------+
      |i5 : time V2 = reesIdeal(i,i_0);                                             |
      |     -- used 0.0937453 seconds                                               |
      |                                                                             |
      |o5 : Ideal of S[w , w , w , w , w , w , w ]                                  |
      |                 0   1   2   3   4   5   6                                   |
      +-----------------------------------------------------------------------------+

      The following example shows how we handle degrees

      +---------------------------------------------------+
      |i6 : S=kk[a,b,c]                                   |
      |                                                   |
      |o6 = S                                             |
      |                                                   |
      |o6 : PolynomialRing                                |
      +---------------------------------------------------+
      |i7 : m=matrix{{a,0},{b,a},{0,b}}                   |
      |                                                   |
      |o7 = | a 0 |                                       |
      |     | b a |                                       |
      |     | 0 b |                                       |
      |                                                   |
      |             3       2                             |
      |o7 : Matrix S  <--- S                              |
      +---------------------------------------------------+
      |i8 : i=minors(2,m)                                 |
      |                                                   |
      |             2        2                            |
      |o8 = ideal (a , a*b, b )                           |
      |                                                   |
      |o8 : Ideal of S                                    |
      +---------------------------------------------------+
      |i9 : time I1 = reesIdeal i;                        |
      |     -- used 0.0133745 seconds                     |
      |                                                   |
      |o9 : Ideal of S[w , w , w ]                        |
      |                 0   1   2                         |
      +---------------------------------------------------+
      |i10 : time I2 = reesIdeal(i,i_0);                  |
      |     -- used 0.003947 seconds                      |
      |                                                   |
      |o10 : Ideal of S[w , w , w ]                       |
      |                  0   1   2                        |
      +---------------------------------------------------+
      |i11 : transpose gens I1                            |
      |                                                   |
      |o11 = {-1, -3} | aw_1-bw_2    |                    |
      |      {-1, -3} | aw_0-bw_1    |                    |
      |      {-2, -4} | w_1^2-w_0w_2 |                    |
      |                                                   |
      |                            3                     1|
      |o11 : Matrix (S[w , w , w ])  <--- (S[w , w , w ]) |
      |                 0   1   2             0   1   2   |
      +---------------------------------------------------+
      |i12 : transpose gens I2                            |
      |                                                   |
      |o12 = {-1, -3} | aw_1-bw_2    |                    |
      |      {-1, -3} | aw_0-bw_1    |                    |
      |      {-2, -4} | w_1^2-w_0w_2 |                    |
      |                                                   |
      |                            3                     1|
      |o12 : Matrix (S[w , w , w ])  <--- (S[w , w , w ]) |
      |                 0   1   2             0   1   2   |
      +---------------------------------------------------+

      {\bf Investigating plane curve singularities:}

      Proj of the Rees algebra of I \subset{} R is the blowup of I in spec R. Thus the Rees algebra is a basic
      construction in resolution of singularities. Here we work out a simple case:

      +-----------------------------------------------------------------------------------------------------------------------------+
      |i13 : R = ZZ/32003[x,y]                                                                                                      |
      |                                                                                                                             |
      |o13 = R                                                                                                                      |
      |                                                                                                                             |
      |o13 : PolynomialRing                                                                                                         |
      +-----------------------------------------------------------------------------------------------------------------------------+
      |i14 : I = ideal(x,y)                                                                                                         |
      |                                                                                                                             |
      |o14 = ideal (x, y)                                                                                                           |
      |                                                                                                                             |
      |o14 : Ideal of R                                                                                                             |
      +-----------------------------------------------------------------------------------------------------------------------------+
      |i15 : cusp = ideal(x^2-y^3)                                                                                                  |
      |                                                                                                                             |
      |               3    2                                                                                                        |
      |o15 = ideal(- y  + x )                                                                                                       |
      |                                                                                                                             |
      |o15 : Ideal of R                                                                                                             |
      +-----------------------------------------------------------------------------------------------------------------------------+
      |i16 : RI = reesIdeal(I)                                                                                                      |
      |                                                                                                                             |
      |o16 = ideal(x*w  - y*w )                                                                                                     |
      |               0      1                                                                                                      |
      |                                                                                                                             |
      |o16 : Ideal of R[w , w ]                                                                                                     |
      |                  0   1                                                                                                      |
      +-----------------------------------------------------------------------------------------------------------------------------+
      |i17 : S = ring RI                                                                                                            |
      |                                                                                                                             |
      |o17 = S                                                                                                                      |
      |                                                                                                                             |
      |o17 : PolynomialRing                                                                                                         |
      +-----------------------------------------------------------------------------------------------------------------------------+
      |i18 : totalTransform = substitute(cusp, S) + RI                                                                              |
      |                                                                                                                             |
      |                3    2                                                                                                       |
      |o18 = ideal (- y  + x , x*w  - y*w )                                                                                         |
      |                           0      1                                                                                          |
      |                                                                                                                             |
      |o18 : Ideal of S                                                                                                             |
      +-----------------------------------------------------------------------------------------------------------------------------+
      |i19 : D = decompose totalTransform -- the components are the strict transform of the cuspidal curve and the exceptional curve|
      |                                                                                                                             |
      |                            3    2   2              2    2                                                                   |
      |o19 = {ideal (x*w  - y*w , y  - x , y w  - x*w , y*w  - w ), ideal (y, x)}                                                   |
      |                 0      1              0      1     0    1                                                                   |
      |                                                                                                                             |
      |o19 : List                                                                                                                   |
      +-----------------------------------------------------------------------------------------------------------------------------+
      |i20 : totalTransform = first flattenRing totalTransform                                                                      |
      |                                                                                                                             |
      |                3    2                                                                                                       |
      |o20 = ideal (- y  + x , w x - w y)                                                                                           |
      |                         0     1                                                                                             |
      |                                                                                                                             |
      |                 ZZ                                                                                                          |
      |o20 : Ideal of -----[w , w , x, y]                                                                                           |
      |               32003  0   1                                                                                                  |
      +-----------------------------------------------------------------------------------------------------------------------------+
      |i21 : L = primaryDecomposition totalTransform                                                                                |
      |                                                                                                                             |
      |                          3    2     2         2     2           2        2                                                  |
      |o21 = {ideal (w x - w y, y  - x , w y  - w x, w y - w ), ideal (y , x*y, x ,                                                 |
      |               0     1             0      1    0     1                                                                       |
      |      -----------------------------------------------------------------------                                                |
      |      w x - w y)}                                                                                                            |
      |       0     1                                                                                                               |
      |                                                                                                                             |
      |o21 : List                                                                                                                   |
      +-----------------------------------------------------------------------------------------------------------------------------+
      |i22 : apply(L, i -> (degree i)/(degree radical i))                                                                           |
      |                                                                                                                             |
      |o22 = {1, 2}                                                                                                                 |
      |                                                                                                                             |
      |o22 : List                                                                                                                   |
      +-----------------------------------------------------------------------------------------------------------------------------+

      The total transform of the cusp contains the exceptional divisor with multiplicity two.  The strict
      transform of the cusp is a smooth curve but is tangent to the exceptional divisor

      +-------------------------------------------+
      |i23 : use ring L_0                         |
      |                                           |
      |        ZZ                                 |
      |o23 = -----[w , w , x, y]                  |
      |      32003  0   1                         |
      |                                           |
      |o23 : PolynomialRing                       |
      +-------------------------------------------+
      |i24 : singular = ideal(singularLocus(L_0));|
      |                                           |
      |                 ZZ                        |
      |o24 : Ideal of -----[w , w , x, y]         |
      |               32003  0   1                |
      +-------------------------------------------+
      |i25 : SL = saturate(singular, ideal(x,y)); |
      |                                           |
      |                 ZZ                        |
      |o25 : Ideal of -----[w , w , x, y]         |
      |               32003  0   1                |
      +-------------------------------------------+
      |i26 : saturate(SL, ideal(w_0,w_1))         |
      |                                           |
      |o26 = ideal 1                              |
      |                                           |
      |                 ZZ                        |
      |o26 : Ideal of -----[w , w , x, y]         |
      |               32003  0   1                |
      +-------------------------------------------+

      This shows that the strict transform is smooth.

      See also
      ========

        * "symmetricKernel" -- Compute the Rees ring of the image of a matrix
        * "reesAlgebra" -- Compute the defining ideal of the Rees Algebra

      Ways to use reesIdeal :
      =======================

        * reesIdeal(Ideal)
        * reesIdeal(Ideal,RingElement)
        * reesIdeal(Module)
        * reesIdeal(Module,RingElement)

o42 : DIV

i43 : "asd"_0

o43 = a

i44 : class oo

o44 = String

o44 : Type

i45 : QQ["asdf"]

o45 = QQ[asdf]

o45 : PolynomialRing

i46 : asdf

o46 = asdf

o46 : QQ[asdf]

i47 : s_"asdf"

o47 = s
       asdf

o47 : IndexedVariable

i48 : QQ[s_"asdf"]

o48 = QQ[s    ]
          asdf

o48 : PolynomialRing

i49 : "asdf"_"asdf"
stdio:49:7:(3): error: no method for binary operator _ applied to objects:
--            "asdf" (of class String)
--      _     "asdf" (of class String)

i50 : "a" .. "z"

o50 = (a, b, c, d, e, f, g, h, i, j, k, l, m, n, o, p, q, r, s, t, u, v, w, x, y, z)

o50 : Sequence

i51 : QQ[s_"a" .. s_"z"]

o51 = QQ[s , s , s , s , s , s , s , s , s , s , s , s , s , s , s , s , s , s , s , s , s , s , s , s , s , s ]
          a   b   c   d   e   f   g   h   i   j   k   l   m   n   o   p   q   r   s   t   u   v   w   x   y   z

o51 : PolynomialRing

i52 : QQ[s_"aa" .. s_"dd"]

o52 = QQ[s  , s  , s  , s  , s  , s  , s  , s  , s  , s  , s  , s  , s  , s  , s  , s  ]
          aa   ab   ac   ad   ba   bb   bc   bd   ca   cb   cc   cd   da   db   dc   dd

o52 : PolynomialRing
```

***

Q4.  This question involved the sort order for keys in tables being printed, as here:

```

i54 : -7 .. 7

o54 = (-7, -6, -5, -4, -3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7)

o54 : Sequence

i56 : toList oo

o56 = {-7, -6, -5, -4, -3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7}

o56 : List

i57 : tally oo

o57 = Tally{-1 => 1}
            -2 => 1
            -3 => 1
            -4 => 1
            -5 => 1
            -6 => 1
            -7 => 1
            0 => 1
            1 => 1
            2 => 1
            3 => 1
            4 => 1
            5 => 1
            6 => 1
            7 => 1

o57 : Tally
```
Notice that the keys in the tally displayed above appear in string-sorting order, not in numerical order.  This led to the creation of another issue: https://github.com/Macaulay2/M2/issues/1004

***

Q5.  Please describe `describe`.

The idea of `describe` is twofold: to bypass the printing just of the symbol name to which the object has been assigned; and to show more information to the user in mathematician-readable form.  (The function `peek` shows everything inside an object, and is of interest mainly to programmers.)

```
i64 : viewHelp describe 

i65 : R = QQ[x]

o65 = R

o65 : PolynomialRing

i66 : R

o66 = R

o66 : PolynomialRing

i67 : describe R

o67 = QQ[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1]
                                                          {GRevLex => {1}    }
                                                          {Position => Up    }

i68 : methods describe

o68 = {0 => (describe, AffineVariety)       }
      {1 => (describe, CoherentSheaf)       }
      {2 => (describe, FractionField)       }
      {3 => (describe, GaloisField)         }
      {4 => (describe, GeneralOrderedMonoid)}
      {5 => (describe, LocalRing)           }
      {6 => (describe, Matrix)              }
      {7 => (describe, Module)              }
      {8 => (describe, PolynomialRing)      }
      {9 => (describe, ProjectiveVariety)   }
      {10 => (describe, QuotientRing)       }
      {11 => (describe, RingMap)            }
      {12 => (describe, Thing)              }

o68 : NumberedVerticalList
```