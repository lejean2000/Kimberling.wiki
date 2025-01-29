**bDistance[p,q]**

Gives the distance between p, q, which are defined in barycentrics.
For example, let's calculate the distance between circumcenter and incenter:
```
OI = bDistance[X[1], X[3]] // Simplify
```
$$\sqrt{-\frac{a b c \left(a^3-a^2 (b+c)-a \left(b^2-3 b c+c^2\right)+(b-c)^2 (b+c)\right)}{a^4-2 a^2 \left(b^2+c^2\right)+\left(b^2-c^2\right)^2}}$$

```
SymmetricReduction[a^3 - a^2 (b + c) + (b - c)^2 (b + c) - a (b^2 - 3 b c + c^2), {a, b, c}]
{9 a b c + (a + b + c)^3 - 4 (a + b + c) (a b + a c + b c), 0}

SymmetricReduction[a^4 + (b^2 - c^2)^2 - 2 a^2 (b^2 + c^2), {a, b, c}]
{8 a b c (a + b + c) + (a + b + c)^4 - 4 (a + b + c)^2 (a b + a c + b c), 0}
```
Hence:

$${OI}^2=-\frac{abc\left((a+b+c)^3-4(ab+ac+bc)(a+b+c)+9abc\right)}{(a+b+c)\left((a+b+c)^3-4(ab+ac+bc)(a+b+c)+8abc\right)}$$