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

***

Q2. (Markus)

Occasionally, some messages refer to files in `/Users/dan`. Is this intended? For example:

    i1 : code assert
    stdio:1:1:(3): error: couldn't find file /Users/dan/src/M2/M2.git/M2/Macaulay2/d/startup.m2.in

***
