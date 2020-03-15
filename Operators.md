# Operators

In the terms of operators, C# stays true to its sources of inspiration. It doesn't really use text-wise operators, so it's far less confusing in these terms than F# and VB .NET. For example, it uses the _=_ for assigning and the _==_ for comparison.

C# grammar uses left-to-right reading, but just like most languages, the compiler reads right-to-left.

## Arithmetic operators

Here are the standard operators for basic operations:

```csharp
/*
    + (addition)
    - (substraction)
    * (multiplication)
    / (division)
    = (assigning)
    % (modulus)
    ++ (plus-plus, can be defined using the operation below):
        q += 1;
    -- (minus-minus, can be defined using the operation below):
        q -= 1;
*/
```

## Comparison operators

These operators are used for **bool** conditions.

```csharp
/*
    == (equals to)
    != (is not equal to)
    > (greater than)
    < (lesser than)
    >= (greater than or equal to)
    <= (lesser than or equal to)
*/
```

## Logical operators

These are used for storing parallel arguements of if/while.

```csharp
/*
    && (and, parallel)
    || (or, different scenario)
    ! (not, denial of arguement)
*/
```

## Bitwise operators

Although I can't imagine you'd want to use these for anything, I might be wrong, so this might be handy for you. Bitwise operators are used for modifying binary/logical data of variables.

```csharp
/*
    & (binary and)
    | (binary or)
    ^ (binary xor/exclusive or)
    ~ (binary complement)
    << (binary left bit shift)
    >> (binary right bit shift)
*/
```

* Program.cs

```csharp
using System;

public class Program
{
    static void Main()
    {
        long x = 200;
        long y = 250;
        long[] v = {(x & y), (x | y), (x ^ y), (~x), (~y), (x << 2), (y << 2), (x >> 2), (y >> 2)};

        for (long n = 0; n < v.Length; n++)
            Console.WriteLine(v[n]);

        Console.ReadKey(true);
    }
}
```

The returned output goes as follows (I added binary conversions and operators for the convenience):

```
x & y = 200 (1100 1000)
x | y = 250 (1111 1010)
x ^ y = 50 (1100 10)
~x = -201 (1111 1111 1111 1111 0011 0111)
~y = -251 (1111 1111 1111 1111 0000 0101)
x >> 2 = 50 (1100 10)
y >> 2 = 62 (1111 10)
x << 2 = 800 (1100 1000 00)
y << 2 = 1000 (1111 1010 00)
```

* For clarification, the **>>** operator cuts off the last _n_ bits from stored data, while the **<<** one does the exact opposite. 

> Note: it expands the bit storage, it doesn't add a 0.

* The **~** operator follows the given formula:

> n = (-1) - n

* The **^** operator takes a pair of corresponding bits and switches them.

> If we have a 0101 and 0011, the output will be 0110.

* The **&** operator takes 2 chosen values, and if they have a set of corresponding bits, it returns a result, which is a bitwise combination of both values.

* The **|** operator takes 2 chosen values, and if they have a set of corresponding bits, it returns a result, which is an alternative for both values.