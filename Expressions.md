# Literals
```
int x = 5
float y = 5.0
bool b = true
String text = "Hello World"
Regex pattern = /\w+/
```

# Variables
```
int x = 5
int y = x
```

# Function Calls
```
my_func(5, 3, 7)
```

Maybe there will be the option to omit parenthesis for calls with exactly 1 argument
```
do_something()

print "without parens"
print("with parens")

func_with_3_args(x, y, z)
```
They can only be omitted as a single statement or when surrounded by parenthesis / other separators:
```
do_something(3, my_func(5), 8)
do_something(3, my_func 5, 8)
```

# Unary Operations
```
-
not
```

# Binary Operations
```
+ - * / %
and or
== != < > <= >=
```
Elvis Operator
```
MyObject obj = get_obj() ?: fallback
```

# Ternary Operations
```
bool result = condition ? on_true : on_false
```

# Tuples & Initializer Lists
```
(int, int) my_tuple = (2, 2)
int[4] array = { 5, 6, 2, 3 }
```
right not there is no destinction between tuples and initializer lists except for syntax
```
(int, float) tuple_from_init_list = { 5, 6.0 }
int[4] array_from_tuple = ( 5, 6, 2, 3 )
```