# basic-compiler-with-golang (BemLang)

A tiny interpreter for a toy language called **BemLang**, written in Go as a learning project on lexers and recursive-descent parsing. Source files use the `.bem` extension.

## Language

| Keyword | Meaning |
| --- | --- |
| `Yazdir <word>` | print a word |
| `okut <name>` | read a number from the keyboard into a variable |
| `<name> = <expr>` | assign the result of an arithmetic expression |
| `Yazdirisle <name>` | evaluate an expression and print the result |

Expressions support `+`, `-`, `*`, `/`, unary signs and variables, with the usual operator precedence. Tokens are separated by spaces.

Example (`Bem/emre.bem`):

```
Yazdir hesap-makinesine-hoşgeldiniz-BemLang
okut ilk-sayi
okut ikinci-sayi
çarp = ilk-sayi * ikinci-sayi
Yazdirisle çarp
```

## Run

```bash
cd Bem
go run .
# then type the file name when prompted, e.g. emre.bem
```

## How it is built

- `Lexer` splits the input into tokens (numbers, identifiers, operators, keywords).
- `Parser` evaluates expressions with `parseExpression`, `parseTerm` and `parseFactor`.
- `readFile` validates the file name and reads the source.

## Status

An educational prototype. It evaluates as it parses, so there is no AST or bytecode stage yet.
