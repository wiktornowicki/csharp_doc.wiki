# Function and methods

Function is a set of instructions, created in any space other than a class. Methods, on the other hand, are basically functions stored inside of a class. Methods, just like classes, are to be named with the first character being an upper-case letter.

## Main()

The **Main()** method is the root method, which you put into any preferred file, however it's the best to put it in the "main.cs" or "Program.cs" file, just for the convenience. **Main()** has to be a static public member of a class, otherwise the compiler will refuse to compile your code.

## Defining methods

Defining methods is still simple, and should be done using this formula:

```
<access-modifier> static <type-word> methodName (args)
{
    //code
}
```

The access modifier is not obligatory, as it is completely dependent on how you create a class. For example, if you create a **public class MyClass**, everything inside of the class is automatically classified as public, unless stated otherwise. Putting the access modifier before the **class** keyword/class identifier is incredibly convenient, especially when it gets to the class storing the **Main()** method.

This is a template of a C# class storing **Main()**:

```csharp
using System;

public class Program
{
    static void Main()
    {
        //root method body
        Console.ReadKey(true);
    }
}
```

Of course, this is all purely theoretical, and you may create the class structure fully to your accordance, for example, you may want to put the access modifier before every method and variable in the class, so you don't specify the access modifier before the class. Or, for some reason, you may want to store the class inside of a namespace. Just like that:

```csharp
using System;

namespace Program
{
    public class MainClass
    {
        static void Main()
        {
            //root method
            Console.ReadKey(true);
        }
    }
}
```

**Main()**, regardless of circumstances, **CAN't** be empty. It must store atleast one line of actual code, even if it is pausing the console or, just like this thing below:

```csharp
    Console.WriteLine("hello!");
```

It may return a single line of code. Or you can combine these two.