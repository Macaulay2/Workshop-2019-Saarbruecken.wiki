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
