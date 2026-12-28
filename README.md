# merOS MiniLang

A small programming language and editor in a single file, written in VBScript and running as a Windows HTML Application (`.hta`). No installer, no compiler, no dependencies.

```
FUNCTION factorial(n)
    IF n <= 1 THEN
        RETURN 1
    ENDIF
    RETURN n * factorial(n - 1)
ENDFUNCTION

PRINT "5! = " + STR(factorial(5))
```

## Features

- Variables, lists, functions with local scope, recursion
- `IF` / `ELSEIF` / `ELSE`, `WHILE`, `FOR ... TO ... STEP`, `BREAK`, `CONTINUE`
- Errors with line numbers, and typo hints such as `"ENDFORZ" is unknown, did you mean "ENDFOR"?`
- Expressions are compiled to bytecode, cached, and run on a small stack machine
- Dark editor with line numbers, Open / Save, F5 to run
- Asks before letting a program run for more than 5 seconds, so an endless loop can be stopped

## Running it

Requires Windows with VBScript available.

1. Download `MiniLang.hta`.
2. Read the source first if you like. It is plain text.
3. Double-click it, then press **F5**.

> **About `.hta` files:** they run with the full permissions of your user account, like an `.exe`. Antivirus software may scan or flag them, and you should only run ones you trust. MiniLang programs themselves have no commands for files, the network or the system. The editor only touches files you open or save.

## Language

Keywords and names are not case-sensitive. `#` starts a comment.

| Statement | Example |
|---|---|
| Assign | `SET x = 5` or `x = 5` |
| Print | `PRINT "x = " + STR(x)` |
| Input | `INPUT age "How old are you?"` |
| Condition | `IF x > 3 THEN` ... `ELSEIF x == 0 THEN` ... `ELSE` ... `ENDIF` |
| While | `WHILE x > 0` ... `ENDWHILE` |
| For | `FOR i = 10 TO 0 STEP -2` ... `ENDFOR` |
| Function | `FUNCTION add(a, b)` ... `RETURN a + b` ... `ENDFUNCTION` |
| List | `SET items = [1, "two", [3]]`, `items[0]`, `SET items[0] = 9` |

**Operators:** `+ - * / % ^`, `== != < > <= >=`, `AND OR NOT`

**Text escapes:** `\n`, `\t`, `\"`, `\\`

### Built-in functions

| Group | Functions |
|---|---|
| Convert | `STR(x)`, `NUM(text)` |
| Text | `LEN(t)`, `UPPER(t)`, `LOWER(t)`, `SUBSTR(t, start, length)` |
| Math | `ABS`, `INT`, `ROUND`, `SQRT`, `MAX(a, b)`, `MIN(a, b)` |
| Random | `RANDOM()`, `RANDOM(max)`, `RANDOM(min, max)`, `RND()`, `RANDINT(min, max)` |
| Lists | `LEN(l)`, `PUSH(l, x)`, `APPEND(l, x)`, `POP(l)`, `REMOVE(l, index)`, `CONTAINS(l, x)`, `JOIN(l, separator)` |

### Good to know

- Indexes start at 0, but `SUBSTR` counts from 1.
- `+` never mixes types. Use `STR()` to join text and `NUM()` to add numbers.
- Lists are shared by reference: after `SET b = a`, changing `b` also changes `a`.
- Functions can read global variables, but `SET` inside a function creates a local one.
- `AND` and `OR` always evaluate both sides.
- `ROUND` rounds halves to the nearest even number (`ROUND(2.5)` is `2`).

## Limits

- Windows only. Microsoft has deprecated VBScript and plans to remove it from future Windows versions.
- Nesting depth is limited to 200. Calls, blocks and parentheses share this limit.
- Variable and function names use only `A-Z`, `0-9` and `_`. Text can contain any characters.
- Very long-running programs may trigger Windows' own "Stop running this script?" dialog. Choose **No** to keep going.

## Examples

See [`examples`](examples): `guess_the_number.mini`, `factorial.mini`, `fizzbuzz.mini`. Open them with the **Open** button.

## Credits

Created, directed and tested by **merOS**. The code was written by AI: mostly Google Gemini, with fixes, the English translation and this README by Claude.

## License

[MIT](LICENSE)
