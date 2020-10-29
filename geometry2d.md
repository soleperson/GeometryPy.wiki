# geometry2d

这个子模块包含了平面解析几何中的点、线、圆锥曲线的计算

This sub-module contains the calculation of points, lines and conic section in plane analytical geometry

## poing2d

一个2维点
A 2D point

### class Point2d([int | float], [int | float])

Example:
```python
>>> Point2d(1,2)
Point(1, 2)
```

#### distance(Point2d)
计算两点之间的直线距离

Calculate the straight-line distance between two points

Example:
```python
>>> p1 = Point2d(1,2)
>>> p2 = Point2d(3,4)
>>> p1.distance(p2)
2.8284271247461903
```

## line2d
2维空间中的直线，采用直线的标准形式：Ax + By + C = 0

A straight line in a 2-dimensional space adopts the standard form of a straight line: Ax + By + C = 0

### class Line2d([int | float], [int | float], [int | float])
```python
>>> Line2d(1, -2, 3)
Line: (1) x + (-2) y + (3) = 0
```

### vector()
返回直线的方向向量，且该向量的长度为1

Returns the direction vector of the line, and the length of the vector is one
```python
>>> line = Line2d(1, 2, 3)
>>> line.vector()
Vector(-0.8944271909999159, 0.4472135954999579, 0.0)
>>> from geometrypy.utils import float_equal
>>> line.vector().length()
0.9999999999999999
>>> line.vector().length() == 1
False
>>> float_equal(line.vector().length(), 1)
True
```