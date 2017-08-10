Point
===================


The point class represents a point in the Poincaré upper half plan

----------


ATTRIBUTES
-------------
**X**
```C#
    float X
```
Represents the **X** coordinate of the point. This attribute has no special business logic inside.

_________________________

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

_________________________

**Empty Constructor**
```C#
    Point()
```
This constructor creates a point in the origin. Its implementation goes like this:
```C#
    X = 0;
    Y = 0;
```

_________________________

   **Normal Constructor**
```C#
    Point(float x, float y)
```
This constructor creates a (x,y) point. Its implementation goes like this:
```C#
    X = x;
    Y = y;
```
_________________________

**Clone Constructor**
```C#
    Point(Point p)
```
This constructor is a substitute for a Clone() for the sake of clean code. Its implementation goes like this:
```C#
    X = p.X;
    Y = p.Y;
```
_________________________

**Euclidean Converter**
```C#
    Point(Euclidean._2.Point p)
```
This constructor converts a Euclidean point to a hyperbolic point. Its implementation goes like this:
```C#
    X = p.X;
    Y = p.Y;
```

METHODS
-------------

**Euclidean Distance**

```C#
   public double EuclideanDistace(Point p)
```

This method returns the euclidean distance between **this** and **p**. Its implementation goes like this:
```C#
    return Math.Sqrt(Math.Pow(this.X-P.X,2) + Math.Pow(this.Y-P.Y,2));
```

___________________________

**Euclidean Powered Distance**

```C#
   public double EuclideanPoweredDistace(Point p)
```

This method returns the euclidean distance between **this** and **p**, this is a good way to get a better precision. Its implementation goes like this:
```C#
    return Math.Pow(this.X-P.X,2) + Math.Pow(this.Y-P.Y,2);
```

___________________________
