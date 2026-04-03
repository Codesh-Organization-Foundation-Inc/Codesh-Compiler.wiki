This page will guide you in creating your first Hello World program in Codesh.

**TL;DR:**

```codesh
בס"ד  
וישב בארץ ישראל:

ויהי עצם ושמו תוכנית נגלה היה ויאמר:
    ויהי מעשה ושמו בראשית לכל־נגלה היה ויקח כתובים כמסדר ושמו מנחות ויאמר:
        ויעש מסוף ל־אמר כי־דבריו יקרא היי אמא לאמר כי־טוב:
    ויתם:
ויתם:
```

## `מסוף` - The Terminal Class
`מסוף` is a class present in Talmud Codesh that handles **all interactions with the terminal**. It is similar to C#'s `Console` class.

### `אמר` - Codesh's `WriteLine`
For printing a simple string to the terminal then appending a newline, we can use the **`אמר`** method of the `מסוף` class.  
It is a static method that has all overloads as Java's `System.out.println`.

Internally, it calls it.

To refer to the `אמר` method of the `מסוף` class, we will refer to both by name **separated by the `ל־` operator**.  
`ל־` is equivalent to the dot operator.

The result is as follows:
```codesh
מסוף ל־אמר
```

## Strings
String literals, or **כתובים**, are wrapped in `יקרא ... לאמר`.

>[!IMPORTANT]
> The space after `יקרא` **is not part of the string.** It is part of the keyword.  
> Same goes for the space before `אמר`.
>
> The literal `יקרא היי אמא לאמר` would otherwise read as `"היי אמא"` in foreign languages.

## Printing Strings
To print "`היי אמא`" to the terminal, we will pass `יקרא היי אמא לאמר` to `מסוף ל־אמר`.

```codeshc
ויעש מסוף ל־אמר כי־דבריו יקרא היי אמר לאמר כי־טוב:
```

### Explanation
- **`ויעש`:** And ... did ... *(call function)*
- **`מסוף ל־אמר`:** *(method name)* 
- **`כי־`:** *(supplying parameters)*
- **`דבריו`:** *(named parameter\*)*
- **`יקרא היי אמא לאמר`:** *(parameter)*
- **`כי־טוב`:** and God saw that it was good. *(end of supplying parameters)*

In English, the above reads: *"And the Terminal did say: "Hi Mom", and God saw that it was good."*

>[!NOTE]
> The *"named parameter"*'s value **does not matter at all**.  
> It is a **required grammar sugar** that can be set to **anything**.  
>
> By convention, `מסוף ל־אמר` is associated with **"`דבריו`"**.

## Putting it Together

We'll print "Hi Mom" as soon as we enter the program. Hence, use the above snippet directly within the `בראשית` method:

```codesh
בס"ד  
וישב בארץ ישראל:

ויהי עצם ושמו תוכנית נגלה היה ויאמר:
    ויהי מעשה ושמו בראשית לכל־נגלה היה ויקח כתובים כמסדר ושמו מנחות ויאמר:
        ויעש מסוף ל־אמר כי־דבריו יקרא היי אמא לאמר כי־טוב:
    ויתם:
ויתם:
```
