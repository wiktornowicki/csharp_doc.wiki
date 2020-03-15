# Instructions and loops

Instructions and loops are nested sets of instructions that are to be evaluated under specific circumstances. 

## Instructions

The most popular instruction is **if** (args)/**else if** (args)/**else**, which can be easily replaced with a **switch** instruction, using the example of the isEven() method:

```csharp
static bool isEven(long n)
{
    bool even = (n % 2 == 0 && n != 0);

    switch (even)
    {
        case true:
            return true;
            break;
        default:
            return false;
            break; 
    }
}
```

However, **switch** doesn't work on non-enumerable values, so forget about using **string**s.

## Loops

Loops are sets of instructions that are to be repeated:

* in case of **for** loop - for as long, as the var++ value lasts;

* in case of **while** loop - for as long as the given condition is true (**while** (true || false) is an endless loop).

The **for** loop is mainly used for arrays or file reading (in the context of System.IO.File.ReadAllLines()), therefore it is incredibly handy when it gets to appending data from one file to another and for analysing all elements of an array. It is, like in most languages, created by using a variable that is supposed to have all available values in a specific range assigned to itself, for example:

```csharp
for (var n = 0; n < arg; n++)
{
    //code
}
```

The **while** loop, on the other hand, is incredibly useful when it gets to expanding a value to a specific point, or, if you're debugging, once you create a variable boolean, run a specific set of instructions (nested if/else if/else is recommended here), if your boolean is set to **true**, then the instructions should be evaluated until a specific condition is met. Once the instructions give the right result, switch that boolean to **false**, and then the loop should end.