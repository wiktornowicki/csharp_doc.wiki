# Namespaces and classes

Much like Visual Basic .NET and C++, and in contrast to Java, C# uses both namespaces and classes. Namespaces, however, are not obligatory and can be uses to your accordance. They can, however, store multiple classes, therefore even though they can't directly store data, you may create classes that store these. That's the contrast between C++ namespaces and C# namespaces: C++ can store data in namespaces, C# can only store instructions and classes. Just like F# namespaces cannot store data, F# modules can do that. Visual Basic .NET doesn't really care, whether you use a **Module**, **Namespace** or a **Class**, you can still store data inside without any bigger trouble.

## Default namespaces/classes/methods

Microsoft uses **namespaces** for the **System** library, as you can see multiple classes with multiple methods inside. If **System** was a class, you'd have to use **using static System**, instead of **using System**.

## Importing namespaces/classes

Once you use the **using** instruction, much like **using namespace** in C++, **Imports** in VB .NET and **import** in Java, you are no longer forced to use the namespace ID prefix for calling out a method. For classes, you should go with **using static**. Brings the same result, but for classes.