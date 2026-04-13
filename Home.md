Welcome to the Codesh wiki!

# Esolang Wiki
Before getting serious about Codesh programming, it is recommended to first scout the [Codesh Esolang Wiki](https://esolangs.org/wiki/Codesh_(%D7%A7%D7%95%D7%93%D7%A9)) to better understand the language design.

# Table of Contents
- [IDEs](#IDEs) - How to easily & comfortably write Codesh
- [Minimal Program Structure](Minimal-Program-Structure) - Basic rules & syntax of the Codesh programming language
- [Bereshit (בראשית)](Bereshit-(בראשית)) - Creation of methods & the Main (bereshit) method
- [And the Terminal did say: "Hello World".](https://github.com/Codesh-Organization-Foundation-Inc/Codesh-Compiler/wiki/And-the-Terminal-did-say:-%22Hello-World%22.) - Your first "Hello World" program in Codesh
- [Codesh for Java Developers](Codesh-for-Java-Developers) - Mapping of Java keywords to Codesh ones
- [Biblical Numerals](Biblical-Numerals) - Writing numbers the Kosher way

# IDEs
[**Kate**](https://kate-editor.org/) and [**KDevelop**](https://kdevelop.org/) offer the best support for RTL coding. Both are extremely recommended for writing in Codesh, with Kate being more lightweight.

Codesh provides support for both editors - including syntax highlighting, indentation, and more. See [this repo](https://github.com/Codesh-Organization-Foundation-Inc/Codesh-for-Kate) for more details.

The Motzie B'She'ela additionally provides an **LSP mode** that can be enabled using the `--lsp` flag:
```bash
codeshc --lsp
```

...allowing integration with **any IDE** that supports the Language Server Protocol *(including the aforementioned editors)*.