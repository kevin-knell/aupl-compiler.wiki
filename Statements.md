# Variable Declaration & Assignment
Variables are declared and reassigned like in **Java** or **C/C++**:
```
int x
int y = 5
y = 3
```

Object Instances can be declared like in **C/C++**:
```
MyClass foo
MyClass bar = MyClass(...)
MyClass baz(...)
```

# If / Else
```
if my_condition {
	...
}
```

```
if my_condition {
	...
} else {
	...
}
```

```
if my_condition {
	...
} else if second_condition {
	...
} else {
	...
}
```

# While
```
while my_condition {
	...
}
```
```
while my_condition {
	...
	if second_condition {
		continue
	}
	...
	if third_condition {
		break
	}
	...
}
```

# For
A for loop may iterate through integers:
```
for i in 5 {
	print(i)
}
```

> output:
> ```
> 0
> 1
> 2
> 3
> 4
> ```

A for loop may iterate through an array:
```
String[] messages = {"foo", "bar", "baz"}
for s in messages {
	print(s)
}
```

> output:
> ```
> foo
> bar
> baz
> ```

A for loop may use ```continue``` & ```break```:
```
for i in 5 {
	...
	if second_condition {
		continue
	}
	...
	if third_condition {
		break
	}
	...
}
```

# Return
In a ```void``` function, ```return``` may be used without an expression to preemptively exit a function.
```
void my_function() {
	...
	if my_condition {
		return
	}
	...
}
```
A non-```void``` function must return a value.
```
int my_function() {
	return 5
}
```
A short function can use ```=``` instead of ```{...}``` & ```return```.
```
int my_function() = 5
```