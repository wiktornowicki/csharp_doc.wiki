# Arrays

Arrays in C# are pretty much like arrays in every other language (not counting F# and VB .NET).

There are two methods of creating explicitly typed arrays:

* Method 1 - empty array with an instanty determined size:

```csharp
long[] arrayID = new long[4];
```

* Method 2 - creating an array without a size that's instantly determined:

```csharp
long[] arrayID = {99402, 3492509, 3905, -35358795};
```

The second method is better, as you instantly create an array, and you can use a **for** loop later on to analyse it.

> **Note:** use arrayID.Length in the **for** loop. It'll automatically compare the loop variable and the array size without unnecessary allocation of variables and will work if you're parsing an array from a file of which line count is unknown to you.