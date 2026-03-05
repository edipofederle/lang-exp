# Language Design Exploration

## Core Philosophy
**`->` means "goes to"** -- one operator, two roles:
- Lambda: `x -> x * 2` (x transforms to...)
- Pipeline: `value -> fn` (value flows into...)

These are the same concept: sending something rightward.

---

## Syntax (settled)

```
-- binding
name = expression

-- lambda
double = x -> x * 2

-- multi-arg (curried)
add = x y -> x + y

-- pipeline
[1 2 3 4 5] -> map double -> filter (> 4) -> sum -> print

-- blocks via indentation (no {})
greet name =
  msg = "hello " + name
  msg -> print

-- conditionals: 'when' is a named function, not a keyword
-- guards are partially applied operators
label = when score
  > 90  "A"
  > 80  "B"
  else  "F"

-- lists use []
nums = [1 2 3 4 5]
```

### Ergonomic wins
- No `{}` -- indentation only
- No `;` -- newlines terminate
- No `()` for function calls -- spaces separate args
- No type annotations
- No verbose keywords (function, return, class, import...)
- `when` reads as English, not syntax

---

## Open Tensions

### 1. Operator sections in argument position
`filter (> 4)` still needs `()` for grouping. Options:
- Keep `()` for grouping only (single clear purpose, never for calling)
- Require naming partial applications: `gt4 = > 4` then `filter gt4`
- Use a sigil like `&> 4` for operator sections

### 2. Sequencing / side effects
- Option A: Newlines = sequence (imperative top-to-bottom)
- Option B: Explicit `do` block for effect sequences
- Option C: Monadic -- effects are values chained with `->>`

### 3. Recursion
Use the binding name directly:
```
factorial = n -> when n
  0  1
  _  n * factorial (n - 1)
```

### 4. Modules / imports
Not decided. Options: `use math`, file-scoped only, or skip for exploration.

### 5. String interpolation
Not decided. Options: `"hello {name}"`, `"hello" + name`, `"hello \(name)"`

---

## Remaining Questions
- Error handling (result types? `?` postfix?)
- Mutable state (immutable-by-default?)
- Loops without `for`/`while` -- just `map`/`each`/`repeat`?
- Boolean literals (`true`/`false` or named values?)

---

## Validation
Write small programs and check for:
- Typing comfort (Shift key usage, home row reliance)
- Readability (can you read it aloud naturally?)
- Ambiguity (does the parser have to guess?)

Test programs: FizzBuzz, fibonacci, data transform pipeline, simple IO
