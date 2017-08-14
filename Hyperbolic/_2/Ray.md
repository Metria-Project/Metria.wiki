Ray
===================


The point class represents a Ray in the Poincaré upper half plane going from A and passing in B to the infinity.

----------


Attributes
-------------
**NONE**

Constructor
----------------------

**Base Constructor**
```C#
    Line(Point P, Point Q)
```
A ray coming from **P** passing through **Q**. 
```C#
    if (P.Y == -1)
        throw new Exception("A ray may never begin on infinty");
    _a = new Point(P);
    if(Beta.Y == -1)
    {
        if(Q.Y > P.Y)
        {
            _b = new Point(Beta);
            _director = new Vector(0, 1);
        }
        else
        {
            _b = new Point(Alfa);
            _director = new Vector(0, -1);
        }
    }
    else
    {
        if(P.X < Q.X)
        {
            _b = new Point(Beta);
            _director = new Vector(_center, B).Normal;
        }
        else
        {
            _b = new Point(Alfa);
            _director = new Vector(_center, B).Normal;
        }
    }
```

____________________

**Clone Constructor**
```C#
    Ray(Ray r) : base(r)
```

This constructor is a substitute for a Clone() for the sake of clean code. Its implementation goes like this:

```C#
    this._a = r._a;
    this._b = r._b;
```

Methods
----------------------

**Intersection Point**

```C#
    public override Point IntersectionPoint(Line L)
```
This method returns the intersection point between **this** and **L**. The implementations goes like this:

```C#
    Point P = base.IntersectionPoint(L);
    if(P==null)
        return null;
    if (P == A)
        return A;
    if (this.Beta.Y != -1)
    {
        if (P.X < this.A.X == P.X > this.B.X)
        {
            return P;
        }
    }
    else
    {
        if (this.B.Y == -1)
        {
            if (P.Y > this.A.Y)
                return P;
        }
        else
        {
            if (P.Y < this.A.Y)
                return P;
        }
    }
    return null;
```
____________________

**Cut**

```C#
    public override Line Cut (Line l, Point reference)
```
This methods cut **this** with **L** and return the ones that is on the side of reference. Its implementation goes like this:

```C#
    if (this == l)
        return null;
    Point P = this.IntersectionPoint(l);
    if (P == null)
    {
        return null;
    }
    if (P == A)
    {
        return null;
    }
    if(this.Beta.X == this.Alfa.X)//this is a vertical ray
    {
        if (l.Center.EuclidianDistance(reference)<l.Radius)
        {
            if(l.Center.EuclidianDistance(this.A) < l.Radius)
            {
                return new LineSegment(this.A, P);
            }
            return new Ray(P, this.Beta);
        }
        if (l.Center.EuclidianDistance(this.A) < l.Radius)
        {
            return new Ray(P,this.Beta);
        }
        return new Ray(P, this.A);
    }
    if(l.Beta.X == l.Alfa.X)//l is vertical
    {
        if(reference.X<l.Center.X)//Ponto de referencia esta a direita
        {
            if(this.Beta.X<l.Center.X)
            {
                return new Ray(P, this.Beta);
            }
            return new LineSegment(P, this.A);
        }
        if (this.Beta.X < l.Center.X)
        {
            return new LineSegment(P, this.A);
        }
        return new Ray(P, this.Beta);
    }
    //Se chegamos aqui significa que tanto a this quanto a l são arcos
    if(l.Center.EuclidianDistance(reference)<l.Radius)
    {
        if(l.Center.EuclidianDistance(this.A) < l.Radius)
        {
            return new LineSegment(this.A, P);
        }
        return new Ray(P, this.B);
    }
    if (l.Center.EuclidianDistance(this.A) < l.Radius)
    {
        return new Ray(P, this.B);
    }
    return new LineSegment(this.A, P);
```
____________________
