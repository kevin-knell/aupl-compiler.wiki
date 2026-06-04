# Member Variables
```
Type name
Type name = expression
```

# Functions
A function is declared similar to **Java** or **C/C++**:
```
Type name(Type arg, Type arg...) {
	...
}
```

A function may directly return a value:
```
static int sum(a, b) = a + b
```

Functions may be abstract:
```
class Animal
void do_noise() = abstract
```

Functions of parent classes may be overridden. It does not matter wether the parent function was abstract or not. (syntax might change):
```
class Dog : Animal
override do_noise() {
	print("bark!")
}
```

# Inner Classes
```
class MyInnerClass {
	...
}
```

# Singletons
Singletons are classes that are automatically created as a static member.
```
singleton MySingleton {
	...
}
```
...is similar to:
```
class MySingletonClass { ... }
static MySingletonClass instance
```

singleton values can be accessed by using the name of the singleton:
```
singleton MySingleton {
	int value = 5
}

void do_smth() {
	print(MySingleton.value)
}
```

Singletons can inherit from classes:
```
class Base {}
singleton Derived : Base {}
```

# Singletons instead of Static Members
Instead of:
```
static int x
static int y
static int z
```
...Users are encouraged to use:
```
private class BaseData {
	int x
	int y
	int z
}
singleton Data : BaseData {}
```

# Implementations
```
class MyObject

int value

impl Comparable {
	int main(MyObject obj) = compare(obj)

	int compare(MyObject obj) {
		return obj.value - owner.value
	}
}
```
calling:
```
MyObject a
MyObject b
a.Comparable(b)
a.Comparable.main(b)
a.Comparable.compare(b)
```
using as instance:
```
MyObject a
MyObject b
Comparable c = a.Comparable
c(b)
c.main(b)
c.compare(b)
```
this Program compares 2 classes:
```
generic<T>
int compare(Comparable<T> a, Comparable<T> b) {
	return a(b)
}

static void main() {
	Dog dog_1(5)
	Dog dog_2(6)

	Cat cat_1(1)
	Cat cat_2(2)

	print(compare(dog_1.Comparable, dog_2.Comparable))
	print(compare(cat_1.Comparable, cat_2.Comparable))
}
```