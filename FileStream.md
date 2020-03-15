# FileStream

If you're a programming student/a begginer/an amateur, you might face the task of analysing files. While you may want to use _StreamReader id = new StreamReader("file.txt");_ or _StreamWriter id = new StreamWriter("file2.txt");_, there is a better way to get over this mess.

## Single line - single string

In this section I will focus on parsing data from multi-line text files that store one bit of data in each line (mono-type). In a different case, it would require determining the delimiters and, in case of various types, also different operations.

* Functions.cs (parsing numeric value):

```csharp
using System;
using System.IO;

public class Functions
{
    static void ReadFromFile(string path)
    {
        string[] s = File.ReadAllLines(path);

        for (long n = 0; n < s.Length; n++)
        {
            var v = long.TryParse(s[n]) (* or whichever numeric type you're using *);
            //from here on you decide what to do with the parsed variable
        }
    }
}
```

You pretty much do the same with a file storing strings, except for parsing isn't necessary, you just replace **var v = type.TryParse(s[n])** with just s[n]. So the expression would look like this:

> var v = s[n];

## Writing the text to file

Once you have the variable created from parsed data, you may want to put it in a different file. Basically, do this after creating **var** _v_:

```csharp
if (args)
{
    File.AppendAllText("outputFileName.txt", (v.ToString() + "\n"));
}
```

That's all basic file reading knowledge that I can help you with. Regex.Matches() is useful in different contexts.