Line
===================


The point class represents a Line in the Poincaré upper half plan passing from A and B, and touching Alfa e Beta in the infinity.

----------


Attributes
-------------
**A**
```C#
    point A
```
Represents the **A** point of the line. This attribute has no special business logic inside.
_________________________

**B**
```C#
    point B
```
Represents the **B** point of the line. This attribute has no special business logic inside.
_________________________

**Alfa**
```C#
    point Alfa
```
Represents the **Alfa** point in the infinity. This attribute has no special business logic inside.
_________________________

**Beta**
```C#
    point Beta
```
Represents the **Beta** point in the infinity. This attribute has no special business logic inside.
_________________________

**Center**
```C#
    point Center
```
Represents the **Center** of the line, this point is in the infinity. This attribute has no special business logic inside.
_________________________

**Radius**
```C#
    point Radius
```
Represents the **radius** of the line. This attribute has no special business logic inside.
_________________________

**Director**
```C#
    point Director
```
This should not be used!!!!!!
_________________________


Constructor
----------------------

   **Normal Constructor**
```C#
    Line(Point P, Point Q)
```
This constructor creates a (x,y) point. Its implementation goes like this:
```C#
    _a = new Point(P);
    _b = new Point(Q);
    if(P.X == Q.X) // se for vertical
    {
        _a = new Point((P.Y < Q.Y) ? P : Q);
        _b = new Point((P.Y < Q.Y) ? Q : P);
        _center = new Point(_a.X, 0);
        _radius = 0;
        _alfa = new Point (Center.X,0);
        _beta = new Point (Center.X,-1);
        _director = new Vector(new Point(0,1));
    }
    else
    {
        _a = new Point((P.X < Q.X) ? P : Q);
        _b = new Point((P.X < Q.X) ? Q : P);
        if (A.Y == B.Y)
        _center = new Point((A.X + B.X) / 2, 0);
        else
        {
            Euclidian._2.LineSegment aux = new Euclidian._2.LineSegment(new Euclidian._2.Point(A.X, A.Y), new Euclidian._2.Point(B.X, B.Y));
            Euclidian._2.Point pointaux = new Euclidian._2.Point((A.X + B.X) / 2, (A.Y + B.Y) / 2);
            Euclidian._2.Line L = new Euclidian._2.Line(pointaux, aux.Director.Normal);
            Euclidian._2.Point collision = L.IntersectionPoint(new Euclidian._2.Line(new Euclidian._2.Point(), new Euclidian._2.Point(1, 0)));
            _center = new Point(collision);
        }
        _radius = (float)A.EuclidianDistance(Center);
        _alfa = new Point(Center.X-Radius, 0);
        _beta = new Point(Center.X+Radius, 0);
        _director = new Vector(Center, A).Normal;
    }
```

____________________

**Clone Constructor**
```C#
    Line(Line L)
```
This constructor is a substitute for a Clone() for the sake of clean code. Its implementation goes like this:

```C#
    _a = L.A;
    _b = L.B;
    _alfa = L.Alfa;
    _beta = L.Beta;
    _center = L.Center;
    _radius = L.Radius;
    _director = new Vector(_center, _a).Normal;
```

Methods
----------------------

**Euclidean Distance From Center**

```C#
    public float EuclideanDistanceFromCenter(Point P)
```
This method returns the distance from the center of non-vertical line (DO NOT USE WITH VERTICAL LINES). The implementations goes like this:

```C#
    return (float)P.EuclideanDistance(_center);
```
____________________

**Euclidean Distance From Center**

```C#
    public float EuclideanPoweredDistanceFromCenter(Point P)
```
This method returns the powered distance from the center of non-vertical line (DO NOT USE WITH VERTICAL LINES). The implementations goes like this:

```C#
    return (float)P.EuclideanPoweredDistance(_center);
```

____________________


**Intersection Center**

```C#
    public virtual Point IntersectionPoint (Line L)
```
This method get the intersection of two lines and return a point. Intersections on infinity or no intersection will return null. The implementation goes like this:

```C#
    if (L.Alfa == this.Alfa && L.Beta == this.Beta)
        return null;
    if(this.Beta.Y < 0)
    {
        if(L.Beta.Y < 0)
        {
	    return null;
        }
        if(_center.X<=L.Alfa.X||_center.X>=L.Beta.X)
            return null;
        return new Point(A.X,(float)Math.Sqrt(L.Radius*L.Radius-Math.Pow(A.X- L._center.X,2)));
    }
    if(L.Beta.Y == -1)
    {
        if (L.Center.X <= this.Alfa.X || L.Center.X >= this.Beta.X)
            return null;
	return new Point(L.A.X, (float)Math.Sqrt(this.Radius * this.Radius - Math.Pow(Center.X - L.Center.X, 2)));
    }
    if(this.EuclidianDistanceFromCenter(L.Alfa)<this.Radius != this.EuclidianDistanceFromCenter(L.Beta) < this.Radius)
    {
        float X = (float)((Math.Pow(this.Center.X, 2) - Math.Pow(L.Center.X, 2) - Math.Pow(this.Radius, 2) + Math.Pow(L.Radius, 2)) / (2 * (this.Center.X - L.Center.X)));
        float Y = (float) Math.Sqrt((this._radius*this._radius)-((X-this._center.X)*(X-this._center.X)));
        return new Point(X,Y);
    }
    return null;

```

____________________

**Euclidean Distance From Center**

```C#
    public float EuclideanPoweredDistanceFromCenter(Point P)
```
This method returns the powered distance from the center of non-vertical line (DO NOT USE WITH VERTICAL LINES). The implementations goes like this:

```C#
    return (float)P.EuclideanPoweredDistance(_center);
```

