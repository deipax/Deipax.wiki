## Why write my own conversion library?

I didn't.  This library is nothing more than a strongly typed, generic, interface over the System.Convert interface that avoids boxing and unboxing through the use of reflection and expression trees.  Supports Enum, string, bool, char, sbyte, byte, short, ushort, int, unit, long, ulong, float, double, decimal, datetime, object and the nullable forms of those value types.  If the conversion is not supported, default(TTo) will be returned.

The signature is: ConvertTo<TTo, TFrom>.From(TFrom from, IFormatProvider provider = null);

## Sample Usage
ConvertTo<int>.From("1");
ConvertTo<int>.From("1", CultureInfo.InvariantCulture);

## Extension



