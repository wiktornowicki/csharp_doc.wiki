# Variables

You may desire to store variables inside of a class. Unlike methods, variables don't have to start off with an upper-case character in their name. And, if you don't want to explicitly give a type to a variable (or you are unaware due to using a default method), just use the **var** keyword. It instantly creates a variable without an explicit type. However, you cannot just allocate a variable without assigning a value to it. The **var** variables require an explicit assignment, just like so:

```csharp
var x; //wrong
var y = 852; //correct
```

## Arrays using the _var_ keyword

The **var** keyword can be used to initiate arrays as well, the only trick is that you don't have to do **var[]**, just **var**. This is a general idea of an array:

```csharp
var arrayID = {1, 2, 5, 17};
```

We'll talk about explicitly-typed arrays in the **Arrays** section, but before that, you should go on and read the **Types** section.