
Regarding method names, we follow the following convention:

* asX takes an object of one type and creates a view of that object of a different type.
* getX gets a property of the object.
* toX takes an input object and creates a new object of a different type, initialized by the input object.
* xValue - Converts to a primitive type. For example, `BigDecimal` has methods `doubleValue`, `floatValue`, `intValue`, `longValue`, and so on.

See https://stackoverflow.com/questions/25610624/java-method-naming-conventions-totype-and-astype-differences