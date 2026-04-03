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

---

For code to be executable, at least **one** class must declare a method of the *Bereshit* signature:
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
- **`לכל־:`:** static
- **`גלה:`:** public
- **`היה`:** it was

**Parameters:**
- **`ויקח`:** and it took...
- **`תובים:`:** text
- **`מסדר:`:** as an arrangement *(array)*
- **`ושמו`:** and its name was...
- **`מנחות`:** *(name of argument)*

We then define the method's scope using `ויאמר`/`ויתם` blocks.

## Final Result
All methods **must be present within a class**.

Putting it all together:

```codesh
בס"ד  
וישב בארץ ישראל:

ויהי עצם ושמו תוכנית נגלה היה ויאמר:
    ויהי מעשה ושמו בראשית לכל־נגלה היה ויקח כתובים כמסדר ושמו מנחות ויאמר:
    ויתם:
ויתם:
```