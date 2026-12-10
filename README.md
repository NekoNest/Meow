# Meow

> [!WARNING]
> This project has been archived since 2026-12-10.

An experimental programming language grammar built with ANTLR 4. This repository contains the grammar definition ([`Meow.g4`](src/moe/lemonneko/meow/antlr/Meow.g4)) and its generated Java lexer, parser, and visitor; no compiler or interpreter runtime was implemented.

## Supported Syntax

- **Packages & `using`**: `package` declarations and `using` directives (intentionally using `using` instead of `import`, e.g., `package moe.lemonneko`, `using std.io`)
- **Variables & constants**: `var` and `val` declarations with optional explicit `: Type` annotations and initializer expressions
- **Modifiers**: optional visibility (`private`, `protected`, `public`) and `static` modifiers on classes, variables, constants, and functions
- **Classes**: `class` definitions supporting nested variables, constants, functions, and inner classes (type identifiers start with an uppercase letter)
- **Functions**: `fun` declarations with typed parameters, return types, and either a `{ ... }` block body or an `= expr` expression body, plus direct or `obj.fn(...)` calls
- **Literals & expressions**: decimal, hexadecimal (`0x...`), and binary integers; decimal floats; double-quoted strings; parenthesized arithmetic expressions (`+`, `-`, `*`, `/`)
- **Comments**: single-line (`//`), multi-line (`/* ... */`), and doc comments (`/** ... */`)

## Example

```text
package moe.lemonneko

using std.io

public class Greeter {
    private val prefix: String = "Meow, "

    public fun greet(name: String): String = name
}
```

## Usage

### Compile the generated parser

Compile the generated Java sources against the bundled ANTLR 4.8 runtime ([`lib/antlr-runtime-4.8.jar`](lib/antlr-runtime-4.8.jar)):

```bash
javac -cp lib/antlr-runtime-4.8.jar -d out src/moe/lemonneko/meow/antlr/*.java
```

### Parse Meow source code in Java

Use `MeowLexer`, `MeowParser`, and `MeowBaseVisitor` starting from the `compilation_unit` entry rule:

```java
import moe.lemonneko.meow.antlr.MeowLexer;
import moe.lemonneko.meow.antlr.MeowParser;
import org.antlr.v4.runtime.CharStreams;
import org.antlr.v4.runtime.CommonTokenStream;

var lexer = new MeowLexer(CharStreams.fromString(source));
var parser = new MeowParser(new CommonTokenStream(lexer));
MeowParser.Compilation_unitContext tree = parser.compilation_unit();
```

### Regenerate from `Meow.g4`

If you modify [`Meow.g4`](src/moe/lemonneko/meow/antlr/Meow.g4), regenerate the Java lexer, parser, and visitor with ANTLR 4.8:

```bash
antlr4 -visitor -no-listener -package moe.lemonneko.meow.antlr src/moe/lemonneko/meow/antlr/Meow.g4
```
