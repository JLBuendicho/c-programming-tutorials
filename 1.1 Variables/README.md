# Variables

Think of variables as something like a box that can store values.

![box analogy](src/images/variable-box.png)

To include these variables in our program we must first make them identifiable. Following the box analogy, think labels, these boxes have two labels:

- type - this identifies the type of value to be stored inside the box

- name - this gives the box a name that we can reference in the future to "call" the box and get/set its value

![box analogy example](src/images/variable-box-example.png)

The image above shows an example of a variable storing a value. The image shows the following:

- type - the variable has a type int (integer)

- name - the variable is named "num"

- value - and the variable stores the value 10

---

## Basic Variable types in  C
| Type | Definition | Example |
|------|------------|---------|
| ```int``` | Whole numbers from -2.1E9 to 2.1E9 (approximately) | -10 |
| ```float``` | Real numbers from 3.4E-38 to 3.4E+38 (approximately) | 3.14|
| ```char``` | ASCII characters. In C we put characters inside single quotes ```''``` | 'c' |

---

## Variables in C

In C programming, the example given would look like this:
```C
int num = 10;
```
Here we can see that the variable is declared by specifying the variable type ```int``` and the variable name ```num```, and then the value is set using the assignment operator ```=```.

This is how the example would look like inside the main function:
```C
#include <stdio.h>

int main() {
    int num = 10;

    return 0;
}
```

> We can also declare variables without giving it a value
```C
int num;
```

---

## Calling variables
In C programming we can call variables by using its name

We can call variables to set/change its value
```C
#include <stdio.h>

int main() {
    int num = 10;
    char character;

    num = 12;
    character = 'c';

    return 0;
}
```

> We can also call variables to get its value. This will be discussed in a future lesson