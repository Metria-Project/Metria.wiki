Line Segment
===================


The point class represents a line segment in the Poincaré upper half plan

----------


ATTRIBUTES
-------------
**NONE**

_________________________

CONSTRUCTORS
----------------------

**Base Constructor**
```C#
    LineSegment(Point P, Point Q) : base(P, Q)
```
This constructor takes two points and creates a line segment from P to Q. Its implementation goes like this:
```C#
    if (Beta.Y == -1)
    {
        _a = (P.Y < Q.Y) ? new Point(P) : new Point(Q);
        _b = (P.Y > Q.Y) ? new Point(P) : new Point(Q);
        _director = new Vector(_center, P).Normal;
    }
    else
    {
         _a = (P.X < Q.X) ? new Point(P) : new Point(Q);
         _b = (P.X > Q.X) ? new Point(P) : new Point(Q);
         _director = new Vector(_center, P).Normal;
         _radius = ((float)(P.EuclidianDistance(this._center)));
    }
```
_____________________

**Clone Constructor**
```C#
    LineSegment(LineSegment L) : base(L)
```
This constructor is a substitute for a Clone() for the sake of clean code. Its implementation is a blank code block.

METHODS
-------------

**Medium Bissector**

```C#
   public Line MediumBissector()
```

This method returns the medium bisector of **this**. Its implementation goes like this:

```C#
    if (A.Y == B.Y)
    {
        return new Line(new Point((A.X + B.X) / 2, A.Y), new Point((A.X + B.X) / 2, 0));
    }
    if (A.X != B.X)//reta torta
    {
        float P, Q, Ya, Yb;
        P = A.X - Alfa.X;
        Q = Beta.X - A.X;
        Ya = (A.Y * (P + Q)) / ((A.Y * A.Y) + (Q * Q));
        P = B.X - Alfa.X;
        Q = Beta.X - B.X;
        Yb = (B.Y * (P + Q)) / ((B.Y * B.Y) + (Q * Q));
        float M = Ya * (float)Math.Sqrt(Yb / Ya);
        float NovoAlfa = (Beta.X * M * -1 + Alfa.X) / (1 - M);
        float NovoBeta = (Beta.X * M + Alfa.X) / (M + 1);
        return new Line(new Point(NovoAlfa, 0), new Point(NovoBeta, 0));
    }
    float _M = A.Y * (float)Math.Sqrt(B.Y / A.Y);
    return new Line(new Point(-_M + Center.X, 0), new Point(_M + Center.X, 0));
```

___________________________

**Intersection Point**

```C#
   public override Point IntersectionPoint(Line L)
```

This method returns the intersection between **this** and **L**. Its implementation goes like this:
```C#
    Point P = base.IntersectionPoint(L);
    if (P == null) return null;
        if (P == A)
        {
            if (L.Beta.Y == -1)
            {
                A = new Point(P);
                return P;
            }
            return A;
        }
        if (P == B)
        {
            if (L.Beta.Y == -1)
            {
                B = new Point(P);
                return P;
            }
            return B;
        }
    if (this.A.X == this.B.X)
    {
        if (P.Y < A.Y || P.Y > B.Y)
            return null;
    }
    else
    {
        if (P.X < A.X || P.X > B.X)
            return null;
    }
    return P;
```

___________________________

**Intersection Point**

```C#
   public override Line Cut(Line l, Point reference)
```

This methods cut **this** with **L** and return the ones that is on the side of **reference**. Its implementation goes like this:
```C#
    Point cutP = IntersectionPoint(l);
    if (cutP == null || cutP == A || cutP == B)
    {
        return null;
    }
    if (this.Beta.Y < 0)
    {
        if (l.Center.EuclidianDistance(reference) < l.Radius)
        {
            return new LineSegment(A, cutP);
        }
        return new LineSegment(B, cutP);
    }
    if (l.Beta.Y < 0)//l é vertical
    {
        if (reference.X < l.Center.X)
            return new LineSegment(A, cutP);
        return new LineSegment(cutP, B);
    }
    if (l.Center.EuclidianDistance(reference) < l.Radius == l.Center.EuclidianDistance(A) < l.Radius)
    {
        if (l.Center.EuclidianDistance(reference) < l.Radius == l.Center.EuclidianDistance(B) < l.Radius)
        {
            return null;
        }
        return new LineSegment(A, cutP);
    }
    return new LineSegment(B, cutP);
```

___________________________