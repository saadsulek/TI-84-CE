<div align="center">

# 🧮 TI-84-CE

### A TI-84 Plus CE graphing calculator, rebuilt pixel-by-pixel for the browser.

[![Live App](https://img.shields.io/badge/%F0%9F%9A%80_Live_App-saadsulek.github.io%2FTI--84--CE-1a6ea8?style=for-the-badge)](https://saadsulek.github.io/TI-84-CE/)
[![No Dependencies](https://img.shields.io/badge/%F0%9F%A7%B1_No_Dependencies-00B894?style=for-the-badge)](#-tech-stack)
[![100% Client-Side](https://img.shields.io/badge/%F0%9F%94%92_100%25_Client--Side-00B894?style=for-the-badge)](#-usage)

</div>

TI-84-CE is a fully interactive, single-file recreation of the TI-84 Plus CE — the keypad, the screen, the menus, and a real expression engine underneath. It's not a static image of a calculator; you can type expressions, graph functions, trace a curve, and flip between MODE, WINDOW, and Y= screens exactly like the real device.

<div align="center">

**🔗 Try it live → [saadsulek.github.io/TI-84-CE](https://saadsulek.github.io/TI-84-CE/)**

</div>

---

## 💡 Why TI-84-CE

Most calculator "replicas" online are just a static image with a few buttons wired to a basic `eval()`. TI-84-CE goes further:

- 🧮 **A real expression engine.** A hand-written tokenizer and recursive-descent parser handle operator precedence, implicit multiplication, trig functions, powers, factorials, and more — the same way the real OS parses input, not a JavaScript `eval()` in disguise.
- 📈 **An actual graphing screen.** Enter a function on the Y= screen and GRAPH renders it live on a canvas, gridlines and all, with TRACE mode for walking along the curve point by point.
- ⌨️ **Keyboard *and* mouse.** Every key works by click or by physical keyboard, including ENTER, DEL, arrow-key navigation, and history recall.
- 🎯 **Faithful screen states.** HOME, Y=, WINDOW, MODE, and GRAPH are modeled as distinct screens with their own cursor and input handling, just like navigating the real menus.

## ✨ Features

|     |                                                                                       |
| --- | ------------------------------------------------------------------------------------- |
| 🧮  | Full expression parser — `+ − × ÷ ^`, parentheses, implicit multiplication            |
| 📐  | Trig & log functions: `sin`, `cos`, `tan` and their inverses, `log`, `ln`, `√`, `abs`  |
| 🔢  | Constants and shortcuts: `π`, `e`, `Ans`, `x²`, `x⁻¹`, `!`, scientific notation (`EE`) |
| 💾  | `STO▶` / `RCL` to store and recall variables                                          |
| 📜  | Scrolling calculation history on the HOME screen                                      |
| 📈  | Y= editor, WINDOW editor, and a live-rendered GRAPH screen                            |
| 🎯  | TRACE mode with real-time `X=` / `Y=` readout                                         |
| 🌗  | DEGREE / RADIAN mode toggle                                                           |
| ⌨️  | 2ND and ALPHA layers, mirrored on the physical keyboard                               |

## ⚙️ How it works

| Layer | Details |
| --- | --- |
| 🔤 **Tokenizer** | Walks the input string once, emitting numbers, constants, functions, and operators as typed tokens. |
| 🌳 **Parser** | A recursive-descent parser (`parseExpression → parseAddSub → parseTerm → parseUnary → parsePower → parsePostfix → parsePrimary`) enforces correct precedence, including implicit multiplication like `2π` or `3(4+1)`. |
| 🖥️ **State machine** | A single `state` object tracks which screen is active (`home`, `yeq`, `window`, `mode`, `graph`) and routes keystrokes and rendering accordingly. |
| 📈 **Graphing** | On the GRAPH screen, the parser is re-evaluated once per horizontal pixel with `X` bound to that pixel's value, plotted directly onto a `<canvas>`. |

## 🚀 Usage

1. 🌐 Open [the live app](https://saadsulek.github.io/TI-84-CE/) (or run it locally — see below).
2. 🔢 Type an expression using the on-screen keys or your physical keyboard, then press `ENTER`.
3. 📈 Press `Y=`, enter a function of `X`, then press `GRAPH` to plot it.
4. 🎯 Press `TRACE` and use `◄ ►` to walk along the curve.
5. ⚙️ Press `WINDOW` to adjust the plot bounds, or `MODE` to switch between Degree and Radian.

## 🖥️ Running locally

TI-84-CE is a static, single-file site — no build step, no backend.

```
git clone https://github.com/saadsulek/TI-84-CE.git
cd TI-84-CE
# serve the folder with any static server, e.g.:
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## 🧰 Tech stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

- 🧱 Vanilla HTML/CSS/JavaScript — no framework, no build tooling, no external libraries
- 🖥️ A hand-rolled tokenizer/parser for expression evaluation
- 🎨 Canvas 2D API for the graphing screen

## 🤝 Contributing

Issues and pull requests are welcome! 🎉 If you find an expression the parser mishandles, or a key that doesn't match the real TI-84 Plus CE, open an issue with the input you tried and the expected output.
