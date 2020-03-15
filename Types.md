# Types

Unlike in C++ and Java, you don't have to manually assign the **unsigned** type modifier, as it is assigned by default to various types. Fortunately, C# doesn't have an ultra-large range of default types, in contrast to F#:

* short - 16-bit integer, ranging between 2<sup>15</sup> and (2<sup>15</sup> - 1);

* int - 32-bit integer, ranging between 2<sup>31</sup> and (2<sup>31</sup> - 1);

* long - 64-bit integer, ranging between 2<sup>63</sup> and (2<sup>63</sup> - 1);

* ushort - 16-bit integer, ranging between 0 and (2<sup>16</sup> - 1);

* uint - 32-bit integer, ranging between 0 and (2<sup>32</sup> - 1);

* ulong - 64-bit integer, ranging between 0 and (2<sup>64</sup> - 1);

* byte - unsigned 8-bit integer, ranging between 0 and 255;

* sbyte - signed 8-bit integer, ranging between -128 and 127;

* char - unsigned 16-bit integer converted to an ASCII value, ranging between 0 and (2<sup>15</sup> - 1);

* string - a 32-bit ASCII character storage of custom length, can be also referred to as an array of **char** values using the for loop with the stringName.Length member;

* float - a standard, 32-bit floating point value, up to 9 decimal fraction digits of precision;

* double - a 64-bit floating point value, up to 17 decimal fraction digits of precision;

* decimal - a 128-bit floating point value, up to 29 decimal fraction digits of precision;

* bool - a 1-bit basic binary storage type, can store true/false/null data;

* void - the type reference to a null, used for methods not meant to return any values or byte addressing, size of the type depends on processor architecture (IA-64/amd64 = 64-bit, IA-32/x32_86 = 32-bit).

Now that you know the basic types, you're all good to go with standard operations.