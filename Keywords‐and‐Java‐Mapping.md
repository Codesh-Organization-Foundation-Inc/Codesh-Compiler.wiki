# Keywords and Java Mapping
# ---- NOT FINISHED YET ----

Codesh maps Java keywords and operators into Biblical Hebrew equivalents.

This mapping is central to how Codesh compiles into JVM bytecode.

Not all the keywords in Codesh exists in Java

---

## 🧱 Structural Keywords

| Codesh | Java | Description |
|--------|------|------------|
| עצם | class | Class declaration |
| צלם | interface | Interface declaration |
| מניין | enum | Enumeration |
| מעשה | method | Method declaration |
| מעשה בריאה | constructor | Constructor |

---

## 🔓 Access Modifiers

| Codesh | Java |
|--------|------|
| נגלה | public |
| נחבא | private |
| קדש | protected |

---

## ⚙️ Modifiers

| Codesh | Java |
|--------|------|
| לכל־ | static |
| ימות ולא־יתחלף | final |
| רוחני | abstract |

---

## 🧬 Inheritance & Interfaces

| Codesh | Java |
|--------|------|
| בן־ | extends |
| מצלם | implements |

---

## 🏗 Object Creation

| Codesh | Java |
|--------|------|
| ויברא | new |
| אנכי | this |
| אבי | super |

---

## 📦 Packages & Imports

| Codesh | Java |
|--------|------|
| וישב בארץ | package |
| ויבא את | import |
| ויבא לכל־את | import static |

---

## 🔁 Control Flow

### Conditionals

| Codesh | Java |
|--------|------|
| אם־ | if |
| אחרת | else |
| אם־אחרת | else if |

---

### Switch

| Codesh | Java |
|--------|------|
| ויחלוק על | switch |
| כאשר | case |
| באין־צדיק | default |

---

### Loops

| Codesh | Java |
|--------|------|
| וימנה | for |
| בעוד | while |
| עשה | do |

---

### Loop Control

| Codesh | Java |
|--------|------|
| פסח | continue |
| לך־לך | break |

---

## ⚠️ Exception Handling

| Codesh | Java |
|--------|------|
| וינסה | try |
| ויתפוש | catch |
| גזר | throw |
| פן־יחטא | throws |

---

## 🔢 Primitive Types

| Codesh | Java |
|--------|------|
| שלם | int |
| צף | float |
| מצף | double |
| רב | long |
| קצר | short |
| קצרצר | byte |
| אות | char |
| דבר־מה | boolean |

---

## 🔤 Special Values

| Codesh | Java |
|--------|------|
| תהו | null |
| אמן | true |
| כזב | false |

---

## 🧮 Operators

### Arithmetic

| Codesh | Java |
|--------|------|
| ויוסף ל־ | + |
| ויוחסר מן | - |
| ויוכפל | * |
| ויחולק | / |
| ויושרה | % |

---

### Unary

| Codesh | Java |
|--------|------|
| ויתקדם | ++ |
| ויפחת | -- |
| ויחזק את־לב | - (negation) |

---

### Assignment

| Codesh | Java |
|--------|------|
| ויחלף | = |
| ויסף | += |
| ויחסר | -= |
| ויכפל | *= |
| ויחלק | /= |
| וישרה | %= |

---

### Comparison

| Codesh | Java |
|--------|------|
| שווה | == |
| אינו־שווה | != |
| גדול | > |
| גדול־ושווה | >= |
| קטן | < |
| קטן־ושווה | <= |

---

### Logical

| Codesh | Java |
|--------|------|
| וגם | && |
| או | \|\| |
| שקרי־הוא | ! |

---

## 🧠 Type & Casting

| Codesh | Java |
|--------|------|
| מזרע | instanceof |
| בתור | as |

---

## 📚 Arrays

| Codesh | Java |
|--------|------|
| כמסדר | [] (declaration) |
| ב־מקום | [index] |

---

## 🔤 Variables

| Codesh | Java |
|--------|------|
| משתנה | var (conceptual) |

---

## 🧾 Syntax Symbols

| Codesh | Java |
|--------|------|
| : | ; |
| ו־ | , |
| ל־ | . |

---

## 🔁 Method Invocation

| Codesh | Java |
|--------|------|
| ויעש | method call |
| ויקח | parameter declaration |

---

## 🧠 Notes

- Codesh is **not a direct translation of Java**, but a thematic reinterpretation.
- Some constructs exist only for stylistic or narrative reasons.
- All mappings ultimately compile into valid JVM bytecode.

---

## ⚡ Example

### Codesh

```codesh
ויעש מסוף ל־אמר כי־ויקרא שלום עולם לאמר כי־טוב: