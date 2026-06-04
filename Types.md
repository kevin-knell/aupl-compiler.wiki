# Basic Types
The following basic types are integrated into the language:
```
void
bool
int (64 bit)
float (64 bit)

These specific Native Types:
String
Shared
List

specific size types:
	i8		i16		i32		i64		| signed integers
	u8		u16		u32		u64		| unsigned integers
	f32		f64						| floating point
```
```String```, ```Shared```,... are not just registered into the ```ClassDB``` like ```vec2``` or ```Console``` are; They are required by the compiler for **instancing String Literals** and for **managing Object instances**.

# Arrays / Lists
In **AUPL**, an ```Array``` is presented as a specific case of a ```List```.
While an ```Array``` has a fixed size, a an ```List``` may resize.
The user only has to care wether the size should be ```const```.
An ```Array``` / ```List``` may be declared in the following ways:
```
int[] list1
int[5] list2				// initial capacity = 5
int[my_value] list3			// initial capacity = my_variable

int[const] array1 = {1, 2, 3}		// size inferred
int[const 5] array2
int[const my_value]					// dynamically allocated
```

# Tuples
Tuples may contain any Types of Objects:
```
(int, int)					// same as int[const 2]
(int, float, String)
(int, (int, int), int)		// nested
```

# Generics
```
class MyList<T>
```

```
generic<T>
T my_function(T a, T b) = a + b
```

# Type Expressions
when using ```auto``` in a variable declaration, the type is inferred.
```
auto a = 5
```

```typeof(...)``` can be used to infer the type of an expression. The result must be unambiguous at compiler time.
```
typeof(5) a = 5
```

```typename``` can be used to declare a type as if it was a variable.
```
typename T = int
T a = 5
```
it can also use ```typeof```.
```
typename T = typeof(5)
T a = 5
```