## bibli־case

All Codesh identifiers are to be written in **bibli־case** (Hebrew: **קייס־מקרא**).

bibli־case is defined as pure Hebrew words separated by Maqaf Elions (־).

### Examples

```codesh
ויהי מעשה ושמו שחרר־את־עמי ...
ויהי שלם ושמו מצחיק ויהי שישים ושבע:
ויהי שניצל ושמו בצורת־ארץ־ישראל:
```

## Land of Origin
Every book resides within a land. A land is defined as a file system directory, equivalent to Java's packaging system. Nested lands are allowed.

**Every book must declare its homeland explicitly, immediately following the BASAD declaration.**

By convention, all Codesh books reside within the Land of Israel - equivalent to the source directory.

For example, [Talmud Codesh](Talmud‐Codesh) resides within `ישראל ל־קודש ל־בן ל־משה`. Its header is as such:

```codesh
בס"ד
וישב בארץ ישראל ל־קודש ל־בן ל־משה:
```