This page will guide you in creating your first executable Codesh program.

**TL;DR:**

```codesh
בס"ד  
וישב בארץ ישראל:

ויהי עצם ושמו תוכנית נגלה היה ויאמר:
    ויהי מעשה ושמו בראשית לכל־נגלה היה ויקח כתובים כמסדר ושמו מנחות ויאמר:
    ויתם:
ויתם:
```

## Important Rules

Every Codesh source file follow this structure:

1. Opening declaration (typically `בס"ד`)
2. Origin of land declaration
3. Class(es)

In addition, every statement must end with `:`.

## Example
```codesh
בס"ד  
וישב בארץ ישראל:

ויהי עצם ושמו תוכנית נגלה היה ויאמר:
ויתם:
```

Is equivalent to Java's:
```java
public class תוכנית {
}
```

### Explanation
- **`ויהי`:** And there was a... *(creation)*
- **`עצם`:** class
- **`שמו:`:** and its name was...
- **`וכנית`:** *(name of class)*

To declare the class to be public, we can specify the **Nigle modifier**:
- **`נגלה`:** public
- **`היה`:** it was

Closing the modifiers list **requires** the `היה` keyword.

We then define the class' scope using `ויאמר`/`ויתם` blocks.

## Bereshit Method
For code to be executable, at least one class must declare a method of the Bereshit signature:
```
מעשה ושמו בראשית ויקח כתובים כמסדר
```

Said method must be **static**.

By convention, the arguments parameter will be named **מנחות** (offerings).

## Example
```codesh
ויהי מעשה ושמו בראשית לכל־נגלה היה ויקח כתובים כמסדר ושמו מנחות ויאמר:
ויתם:
```

### Exmplanation
- **`ויהי`:** And there was a... *(creation)*
- **`מעשה`:** method 
- **`ושמו`:** and its name was...
- **`בראשית:`:** *(name of class)*

**Modifiers:**
- **`כל־:`:** static
- **`גלה:`:** public
- **`היה`:** it was

**Parameters:**
- **`ויקח`:** and it took...
- **`תובים:`:** text
- **`מסדר:`:** as an arrangement *(array)*
- **`ושמו`:** and its name was...
- **`מנחות`:** *(name of argument)*

We then define the method's scope using `ויאמר`/`ויתם` blocks.

## Final Resullt
Putting it al together:

```codesh
בס"ד  
וישב בארץ ישראל:

ויהי עצם ושמו תוכנית נגלה היה ויאמר:
    ויהי מעשה ושמו בראשית לכל־נגלה היה ויקח כתובים כמסדר ושמו מנחות ויאמר:
    ויתם:
ויתם:
```