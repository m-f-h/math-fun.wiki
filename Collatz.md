Regarding the Collatz conjecture, I have made [this interactive visualization of the (inverse) graph](https://m-f-h.github.io/collatz).

The most efficient way to tackle the conjecture might be to consider the "odd only" Collatz or Syracuse graph, where nodes are the odd numbers, and arrows correspond to the map $$ \hat C (x) = {\rm odd_part}(3\,x+1) = \frac{3\,x+1}{2^\nu}, ~ \nu = {\rm val}_2(3x+1). $$

The only fixed point is 1. Multiples of 3 are "leaves", they have no incoming arrow. All other odd numbers > 1 have the smallest ancestor
$$ A(n, 0) = \cases{ (n + 1) \cdot 2/3 - 1 & n = 2 \pmod 3 \\ (n - 1) \cdot 4/3 + 1 & n = 1 \pmod 3 }, $$
and then all $ A(n, k+1) = M(A(n,k)) := 4 \cdot A(n,k) + 1 ~;~~ k \ge 0 $ as larger ancestors.
One term out of three in this sequence is a multiple of 3, since $ M(x) \equiv x \pmod 3 $.

## first generation of ancestors

Direct ancestors of 1 are {5, 21, 85, 341, 1365, ...} = [oeis:A2450](https://oeis.org/A2450)(2..oo), with a(n+1) = M(a(n)) := 1 + 4 &times; a(n).
Every third term (21, 1365, ... = A2450(3k; k &ge 1)) is a multiple of 3 (since $ M(m) \equiv m+1 \pmod 3 $) and therefore a leaf with no ancestors.

## second generation

The ancestors of 5 start at (5 + 1) * 2/3 - 1 = 3. 
They are {3, 13, 53, 213, 853, 3413, 13653, ...} = [oeis:A72197](https://oeis.org/A72197) = 10*A2450 + 3.
(Just append a digit 3 to the previous sequence including {0, 1}.)
In base 4, these terms are written 3, 31, 311, 3111, ...
Again, that's $ x(n+1) = M(x(n)) $, and again every third term (3, 213, 13653, ...) is a multiple of 3 and therefore a leaf with no ancestors.

The ancestors of 85 are {(85 - 1) * 4/3 + 1 = 113, 453, 1813, 7253, ...} = [A353957](https://oeis.org/A353957), where the multiples of 3 start at 453.
In base 4, they are written 1301, 13011, 130111, ...

The ancestors of 341 are {(341 + 1) * 2/3 - 1 = 227, 909, 3637...} (not in the OEIS).
In base 4, they are written 3203, 32031, 320311, 3203111, ...


## third generation

* For ancestors of 5 = 11[4], not multiple of 3, viz. {13, 53, 853, 3413, ...}:

The ancestors of 13 = 31[4] are {(13 - 1) * 4/3 + 1 = 17, 69, 277, ...} = [A330246](https://oeis.org/A330246)
In base 4, they read 101, 1011, 10111, ...

The ancestors of 53 = 311[4] are {(53 + 1) * 2/3 - 1 = 35, 141, 565, ...} (not in OEIS).
In base 4, they read 203, 2031, 20311, ...

The ancestors of 853 = 31111[4] are {1137 = 101301[4], 4549 = 1013011[4], 18197 = 10130111[4], ...} (not in OEIS).
We have again 1137 = (853 - 1) * 4/3 + 1.


* For ancestors of 85, not multiple of 3, viz. {113, 1813, 7253, 29013, ...}:

The ancestors of 113 are {(113 + 1) * 2/3 - 1 = **75** = 1023[4], **301** = 10231[4], **1205**, ...}, not in OEIS.

The ancestors of 1813 are {(1813 - 1) * 4/3 + 1 = **2417** = 211301[4], **9669**, ...}, not in OEIS.

The ancestors of 7253 are {(7253 + 1) * 2/3 - 1 = **4835** = 1023203[4], **19341** = 10232031[4], **77365**, ...}.

