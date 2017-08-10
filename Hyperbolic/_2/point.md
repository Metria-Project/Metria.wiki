Point
===================


The point class represents a point in the Poincaré upper half plan

----------


Attributes
-------------
**X**
```C#
    float X
```
Represents the **X** coordinate of the point. This attribute has no special business logic inside.


**Y**
```C#
    float Y
```
Represents the **Y** coordinate of the point. This attribute has no special business logic inside.
_________________________

CONSTRUCTORS
----------------------

**Rational Constructor**
```C#
    Point(float xu,float xd, float yu, float yd)
```

This constructor is used when you have at least a rational-ish number. The implementation goes like this:
```C#
    X = xu/xd;
    if(yd == 0)
        throw new Exception("Cannot create a point dividing by zero");
    Y = yu/yd;
```

**Empty Constructor**
```C#
    Point()
```
This constructor creates a point in the origin. Its implementation goes like this:
```C#
    X = 0;
    Y = 0;
```
   
   **Normal Constructor**
```C#
    Point(float x, float y)
```
This constructor creates a (x,y) point. Its implementation goes like this:
```C#
    X = x;
    Y = y;
```
**Clone Constructor**
```C#
    Point(Point p)
```
This constructor is a substitute for a Clone() for the sake of clean code. Its implementation goes like this:
```C#
    X = p.X;
    Y = p.Y;
```
**Euclidean Converter**
```C#
    Point(Euclidean._2.Point p)
```
This constructor converts a Euclidean point to a hyperbolic point. Its implementation goes like this:
```C#
    X = p.X;
    Y = p.Y;
```
