# Talmud Codesh

**Talmud Codesh** is the standard library of **Codesh**.
It is a collection of files that contain predefined *ma'asim* (functions) which can be reused across programs.

Much like standard libraries in other languages, Talmud Codesh provides pre-made functionality such as console output, mathematical operations, and more. allowing developers to avoid rewriting common logic.

---

# Core Files

## מסוף.אמן (Masof)

Handles all console output operations.

### Functions

* **אמר**
  Prints a value and adds a new line
  *(equivalent to `println`)*

* **הגד**
  Prints a value without adding a new line
  *(equivalent to `print`)*

### Supported Types

* שלם 
* רב 
* צף 
* מצף 
* כתובים 
* תו 
* תוים 
* האם 
* דבר 

### Examples

```codesh
:ויעש מסוף ל־אמר
:ויעש מסוף ל־אמר כי־דבריו יקרא היי אמא לאמר כי־טוב
:ויעש מסוף ל־הגד כי־דבריו מאה ועשרים ושבע כי־טוב
```

---

## מתמט.אמן (Matemat)

Provides mathematical operations.

### Functions

* **סיני**
  Returns the greater of two numbers *(max)*

* **ים־המלחים**
  Returns the smaller of two numbers *(min)*

* **ויחליט**
  Returns the absolute value *(abs)*

* **הגרל**
  Returns a random number *(random)*

* **הגרל־בטווח**
  Returns a random number within a given range

### Supported Types

* שלם
* רב
* צף
* מצף

### Example

```codesh
:ויהי שלם ושמו א ויהי שמונה
:ויהי שלם ושמו ב ויהי מאה

:ויעש מתמט ל־סיני כי א ו־ב כי־טוב
:ויעש מתמט ל־הגרל
```

---

# Summary

Talmud Codesh is the functional backbone of Codesh.
It provides a reliable and reusable foundation of core operations while preserving the unique identity of the language.


