这个子模块包含了平面解析几何中的点、线、圆锥曲线的计算

This sub-module contains the calculation of points, lines and conic section in plane analytical geometry

# point2d

一个2维点
A 2D point

## class Point2d(number, number)

```python
>>> Point2d(1,2)
Point(1, 2)
```

### distance(Point2d)

计算两点之间的直线距离

Calculate the straight-line distance between two points

```python
>>> p1 = Point2d(1,2)
>>> p2 = Point2d(3,4)
>>> p1.distance(p2)
2.8284271247461903
```

# line2d

2维空间中的直线，采用直线的标准形式：

A straight line in a 2-dimensional space adopts the standard form of a straight line:

<img src="http://latex.codecogs.com/gif.latex? Ax + By + C = 0" />

## class Line2d(number, number, number)

```python
>>> Line2d(1, -2, 3)
Line: (1) x + (-2) y + (3) = 0
```

## vector()

返回直线的方向向量，且该向量的长度为1

Returns the direction vector of the line, and the length of the vector is one

<img src="http://latex.codecogs.com/gif.latex?\overrightarrow{vector}= (\frac{B}{\sqrt{A^2 + B^2}}, \frac{-A}{\sqrt{A^2 + B^2}}, 0)" />

```python
>>> line = Line2d(1, 2, 3)
>>> line.vector()
Vector(-0.8944271909999159, 0.4472135954999579, 0.0)
>>> line.vector().length()
0.9999999999999999
>>> line.vector().length() == 1
False
>>> import math
>>> math.isclose(line.vector().length(), 1)
True
```

## normal_vector()

返回直线的法向量，且该向量长度为1

<img src="http://latex.codecogs.com/gif.latex?\overrightarrow{normal\_vector}= (\frac{A}{\sqrt{A^2 + B^2}}, \frac{B}{\sqrt{A^2 + B^2}}, 0)" />

```python
>>> line.normal_vector()
Vector(0.4472135954999579, 0.8944271909999159, 0.0)
```



## slope()

返回直线的斜率

<img src="http://latex.codecogs.com/gif.latex?k_{slope} = -\frac{A}{B}" />

```python
>>> line.slope()
-0.5
```



## distance_with_point(Point2d)

返回点到直线的距离

<img src="http://latex.codecogs.com/gif.latex?P\left( x_1, y_1 \right)" /> 
<br>
<img src="http://latex.codecogs.com/gif.latex?distance= \frac{\left| A\cdot x_1 + B\cdot y_1 + C\right|}{\sqrt{A^2 + B^2}}" />

```python
>>> line.distance_with_point(Point2d(1, 2))
3.5777087639996634
```



## distance_with_line(Line2d)

返回两条直线的距离：如果直线相交，返回0，如果直线平行，按如下公式进行：

<img src="http://latex.codecogs.com/gif.latex?Line1: A_1 x + B_1 y + C_1 = 0" />
<br>
<img src="http://latex.codecogs.com/gif.latex?Line2: A_2 x + B_2 y + C_2 = 0" />

平行的条件：

<img src="http://latex.codecogs.com/gif.latex?\frac{A_1}{A_2} = \frac{B_1}{B_2} = k \left( k \ne 0 \right)" />

整理Line2的方程：

<img src="http://latex.codecogs.com/gif.latex?Line2: A_1 x + B_1 y + k\cdot C_2 = 0" />

距离公式：

<img src="http://latex.codecogs.com/gif.latex?distance = \frac{\left| C_1 - k \cdot C_2 \right|}{\sqrt{A_1^2 + B_1^2}}" />

```python
>>> line.distance_with_line(Line2d(3, 2, 1))
0 # 两条直线相交，距离为0
>>> line.distance_with_line(Line2d(1, 2, 8))
2.23606797749979
```



## angle_with_line(Line2d)

返回两条直线的夹角：如果直线平行，返回0， 如果直线垂直，返回 pi/2。其他情况下，沿用以上的的Line1和Line2的直线方程

<img src="http://latex.codecogs.com/gif.latex?\overrightarrow{v_1} = \left(\frac{B_1}{\sqrt{A_1^2 + B_1^2}}, \frac{-A_1}{\sqrt{A_1^2+B_1^2}},0\right)" />
<br>
<img src="http://latex.codecogs.com/gif.latex?\overrightarrow{v_2} = \left(\frac{B_2}{\sqrt{A_2^2 + B_2^2}}, \frac{-A_2}{\sqrt{A_2^2+B_2^2}},0\right)" />

返回夹角：

<img src="http://latex.codecogs.com/gif.latex?\angle{angle} = \arccos{\left(\overrightarrow{v_1}\cdot\overrightarrow{v_2}\right)}" />

```python
>>> line.angle_with_line(Line2d(3, 2, 1))
0.519146114246523
```



## vertical(Line2d)

如果两条直线互相垂直，返回True，否则返回False

```python
>>> line.vertical(Line2d(2, -1, 1))
True
```

## parallel(Line2d)

如果两条直线平行，返回True，否则返回False

```python
>>> line.parallel(Line2d(3, 6, 11))
True
```



## intersect(Line2d)

返回两条直线的交点，如果两条直线平行，返回None，否则返回Point2d对象

沿用上文的Line1和Line2的直线方程：

<img src="http://latex.codecogs.com/gif.latex?P = \left( \frac{C_2 B_1 - C_1 B_2}{A_1 B_2-A_2 B_1},\frac{C_1 A_2 - C_2 A_1}{A_1 B_2-A_2 B_1} \right)" />

```python
>>> line.intersect(Line2d(3, 2, 1))
Point(1.0, -2.0)
```

