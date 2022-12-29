**KimberlingCenter[n, A, B, C]**

Returns the cartesian coordinates of point X(n) from the ETC for triangle ABC.

Provided by: KimberlingPoints.m

Requires: TriangleExpressions.m and ETC.mx

Example:
```
Get["sources/KimberlingPoints.m"]; 
Get["sources/TriangleExpressions.m"];
Get["sources/TriangleTools.m"];
Get["db/ETC.mx"];

PA = {3, 3}; PB = {0, 0}; PC = {6, 0};
(* 1st EPPSTEIN POINT *)
KimberlingCenter[481, PA, PB, PC] // Simplify
```
![result](https://render.githubusercontent.com/render/math?math=%5Cleft%5C{3,%5Cfrac{3%5Cleft(%5Csqrt{2%5Csqrt{2}%2B3}-1%5Cright)}{-%5Csqrt{2}%2B%5Csqrt{2%5Csqrt{2}%2B3}%2B1}%5Cright%5C})


**KimberlingCenterCN[n]**

Returns the barycentric coordinates of point X(n) from the ETC for a triangle with sides a, b and c.

```

KimberlingCenterCN[8]
{-a + b + c, a - b + c, a + b - c}
```

**Other Functions**

[[bDistance]] - Gives the distance between two points defined with barycentric coordinates.
[[bCollinearityMatrix]] - Checks if three points are collinear. If the result evaluates to zero, they are collinear.

[[
```
bCollinearityMatrix[KimberlingCenterCN[5889], KimberlingCenterCN[6],  KimberlingCenterCN[7503]]
0
```