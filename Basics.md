# Basics

Let's get started. I'll be giving tutorials on creating projects on Windows, however the source code will be written with more universal tools (such as Notepad++ or Sublime Text), the compiling method is up to you. The recommended project template is **Console App (.NET Core)**, as it is more universal and is designed to run on various platforms.

## Introduction

As mentioned in the ReadMe file, C# bears many similarities to other .NET languages, as well as to Java, JS and C or C++. Of course, this doesn't mean it's 100% identical, nor is it absolutely different. As mentioned, it was built from the remains of J#, just so Java/C++ programmers wouldn't have much issue with moving on to this language. Types are mainly resemblent of C++, and just like the listed languages, it is an objective language, so by default values are mutable. No need to worry about adding keywords such as **mutable** or **dim**.

C#, just like Java, stores all data in classes, however it also uses **namespaces**, which, unlike C++ and VB .NET, but very much like F#, cannot directly allocate variables or functions. This is one of the elementary things. Another elementary thing is that methods inside of the class **must** have an identifier starting with an upper-case letter. Otherwise, IntelliSense or the compiler will yield an error due to incorrect naming. This rule does not apply to variables or arrays, it's purely optional for these. With all this out of the way, we can move on to other things.