**bDistance[p,q]**

Gives the distance between p, q, which are defined in barycentrics.
For example, let's calculate the distance between circumcenter and incenter:
```
OI = bDistance[KimberlingCenterB[1], KimberlingCenterB[3]] // Simplify
```
![result](https://render.githubusercontent.com/render/math?math=%5Csqrt{-%5Cfrac{abc%5Cleft(a^3-a^2(b%2Bc)-a%5Cleft(b^2-3bc%2Bc^2%5Cright)%2B(b-c)^2(b%2Bc)%5Cright)}{a^4-2a^2%5Cleft(b^2%2Bc^2%5Cright)%2B%5Cleft(b^2-c^2%5Cright)^2}})

```
SymmetricReduction[a^3 - a^2 (b + c) + (b - c)^2 (b + c) - a (b^2 - 3 b c + c^2), {a, b, c}]
{9 a b c + (a + b + c)^3 - 4 (a + b + c) (a b + a c + b c), 0}

SymmetricReduction[a^4 + (b^2 - c^2)^2 - 2 a^2 (b^2 + c^2), {a, b, c}]
{8 a b c (a + b + c) + (a + b + c)^4 - 4 (a + b + c)^2 (a b + a c + b c), 0}
```
Hence:

![result](https://render.githubusercontent.com/render/math?math=%5Ctext{OI}^2=-%5Cfrac{abc%5Cleft((a%2Bb%2Bc)^3-4(ab%2Bac%2Bbc)(a%2Bb%2Bc)%2B9abc%5Cright)}{(a%2Bb%2Bc)%5Cleft((a%2Bb%2Bc)^3-4(ab%2Bac%2Bbc)(a%2Bb%2Bc)%2B8abc%5Cright)})