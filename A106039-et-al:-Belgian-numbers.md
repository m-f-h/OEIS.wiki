# Belgian numbers

[Introduced by Eric Angelini in June 2005 on his personal blog website](http://www.cetteadressecomportecinquantesignes.com/EricNumbers.htm), a **Belgian-*k* number** is an integer $n$ which is member of the sequence starting with $k$ and where the next terms are given by subsequently adding each of the digits of n, one after the other, and starting over with the first digit after the last one has been used.

It's immediately clear that $n$ is a Belgian-*k* number iff $n\ge k$ and $n-k \equiv S(j) \pmod {S(L)}$ for some $j\in\{ 1,..., L \}$, where $L$ is the number of digits (or *length*) of $n$, and $S(j) = \sum_{i=1}^j d_i$ are the partial sums of the digits $(d_1,...,d_L)$ of $n$. (Instead of $j=1...L$ one could also use $j=0...L-1$.)
<br/>
This yields a quick and efficient algorithm to check whether any given $n$ is a Belgian-*k* number:
```
(PARI/GP)
is_Belgian(n, k=0) = { if( n >= k, my(s=0, S=[s+=d | d <- digits(n)]); (n-k)%s==0 || setsearch(S, (n-k)%s)) }

for(n=0,14, print(n": ",[ k | k<-[0..9],is_Belgian(n,k)])) \\ This is https://oeis.org/A257770
0: [0]
1: [0, 1]
2: [0, 2]
3: [0, 3]
4: [0, 4]
5: [0, 5]
6: [0, 6]
7: [0, 7]
8: [0, 8]
9: [0, 9]
10: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
11: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
12: [0, 2, 3, 5, 6, 8, 9]
13: [0, 1, 4, 5, 8, 9]
14: [3, 4, 8, 9]
```

Sequences [A106039](https://oeis.org/A106039), [A106439](https://oeis.org/A106439), [A106518](https://oeis.org/A106518), 
[A106596](https://oeis.org/A106596), [A106631](https://oeis.org/A106631), [A106792](https://oeis.org/A106792), 
[A107014](https://oeis.org/A107014), [A107018](https://oeis.org/A107018), [A107032](https://oeis.org/A107032), [A107043](https://oeis.org/A107043)
<br/>
list the Belgian-0,  Belgian-1, ..., Belgian-9 numbers.

Sequence [A257778](https://oeis.org/A257778) gives the least $k$ such that $n$ is a Belgian-*k* number.

The table [A257770](https://oeis.org/A257770) lists in each row $n \ge 0$, the $k$'s $(0\le k\le 9)$ for which $n$ is a Belgian-*k* number.
