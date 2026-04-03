# Getting Started

## Minimal Program Structure

Every Codesh source file follow this structure:

1. Opening declaration (typically `בס"ד`)
2. Origin of land declaration
3. Class(es)

## Example
```codesh
בס"ד  
וישב בארץ ישראל:

ויהי עצם ושמו תוכנית נגלה היה ויאמר:
ויתם:
```

Equivilant to:
```java
public class תוכנית {
}
```

### Explanation
- `**ויהי:**` And there was a... *(creation)*
- `**עצם:**` class
- `**ושמו:**` and its name was...
- `**תוכנית:**` *(name of class)*

To declare the class to be public, we can specify the **Nigle modifier**:
- `**נגלה:**` public
- `**היה:**` it was

Closing the modifiers list **requires** the `היה` keyword.

We then define the class scope using `ויאמר`/`ויתם` blocks.

## Important Rules

- Every line must end with `:`
- A file must begin with a valid opening declaration

## Bereshit Method
For code to be executable, at least one class must declare a method of the Bereshit signature:
```
מעשה ושמו בראשית ויקח כתובים כמסדר
```

By convention, the arguments parameter will be named **מנחות** (offerings).

## Example
```codesh
בס"ד  
וישב בארץ ישראל:

ויהי עצם ושמו ראשי נגלה היה ויאמר:
    ויהי מעשה ושמו בראשית לכל־נגלה היה ויקח כתובים כמסדר ושמו מנחות ויאמר:
        ויעש מסוף ל־אמר כי־ויקרא שלום עולם לאמר כי־טוב:
    ויתם:
ויתם:
```