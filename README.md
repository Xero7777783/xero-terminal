# XERO TERMINAL // MATH_ENGINE v1.0

> Zero-backend, pitch-black command-line scientific and engineering calculator running 100% locally in the browser.

**Live Terminal:** [xero7777783.github.io/xero-terminal](https://xero7777783.github.io/xero-terminal/)

---

### Core Capabilities

* **Real-Time Live Preview:** Evaluates expressions as you type before hitting `Enter`.
* **Persistent Session Memory:** Define variables (`x = 42`) and custom functions (`f(x) = x^2 + 3x`) across calculations.
* **Symbolic Calculus:** Computes derivatives rendered with mathematical typesetting via `KaTeX`.
* **Programmer Base Conversion:** Instant decimal, hexadecimal, binary, and octal output.
* **Keyboard-First Navigation:** Cycle past inputs with `Up`/`Down` arrow keys and click any output line to copy.

---

### Command Reference

| Command / Syntax | Example | Description |
| :--- | :--- | :--- |
| `<expression>` | `(15^2 + sqrt(625)) / 5` | Evaluates arithmetic, trigonometry, matrices, and algebra. |
| `<var> = <value>` | `rate = 0.085` | Stores variables or functions in active session memory. |
| `deriv <expr>, <var>` | `deriv x^3 + 4x^2, x` | Computes symbolic derivatives rendered via KaTeX. |
| `base <integer>` | `base 255` | Converts an integer into `DEC`, `HEX`, `BIN`, and `OCT`. |
| `<val> <unit> to <unit>` | `1024 MB to GB` | Converts physical, data, and engineering units natively. |
| `vars` | `vars` | Lists all active variables stored in current session scope. |
| `clear` | `clear` | Clears the terminal output buffer. |
| `help` | `help` | Displays the built-in command deck guide. |

---

### Stack

* **Engine:** `math.js` (client-side symbolic & numerical evaluation)
* **Typesetting:** `KaTeX`
* **Architecture:** Single-file static HTML/CSS/JS deployed on GitHub Pages
* 
