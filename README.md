# Laboratory Work 2 — Building a Console Calculator

An interactive Kotlin console calculator supporting `+`, `-`, `*`, `/`.

## Contents
- `src/main/kotlin/Calculator.kt` — arithmetic functions, `parseNumber` null-safety helper and interactive loop
- `screenshots/` — calculator code and working sessions (basic operations, divide-by-zero, invalid input)
- `notes.txt` — submission notes and checklist

## Run
```bash
./gradlew -q run --console=plain
```
Enter `quit` at any prompt to exit.

### Tested cases
| Input | Expected |
|---|---|
| `5 + 3` | `8.0` |
| `10 - 4` | `6.0` |
| `7 * 2` | `14.0` |
| `15 / 3` | `5.0` |
| `5 / 0` | `Error: Cannot divide by zero` |
| `abc` | `Invalid number. Try again.` |
