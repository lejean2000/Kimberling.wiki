**KimberlingCenter[n, A, B, C]**

Returns the cartesian coordinates of point X(n) from the ETC for triangle ABC.

Provided by: KimberlingPoints.m

Requires: TriangleExpressions.m and one or more of KimberlingTrilinearsXXXX.m

Example:
```
Get["sources/KimberlingPoints.m"]; 
Get["sources/TriangleExpressions.m"]; 
Get["sources/KimberlingTrilinears1000.m"];

PA = {3, 3}; PB = {0, 0}; PC = {6, 0};
(* 1st EPPSTEIN POINT *)
KimberlingCenter[481, PA, PB, PC] // Simplify
```
![result](https://render.githubusercontent.com/render/math?math=%5Cleft%5C{3,%5Cfrac{3%5Cleft(%5Csqrt{2%5Csqrt{2}%2B3}-1%5Cright)}{-%5Csqrt{2}%2B%5Csqrt{2%5Csqrt{2}%2B3}%2B1}%5Cright%5C})


**KimberlingCenterB[n]**

Returns the barycentric coordinates of point X(n) from the ETC for a triangle with sides a, b and c.

```

KimberlingCenterB[8]
{-a + b + c, a - b + c, a + b - c}
```

**Other Functions**

[[bDistance]] - Gives the distance between two points defined with barycentric coordinates.