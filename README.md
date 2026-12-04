<div align="center">
  <img src="./assets/hero-glass.svg" alt="txhaweb (@godwontsave) - FiveM & Systems Developer" width="100%" />
</div>

<br />

<div align="center">
  <img src="./assets/stack-glass.svg" alt="Stack & txha Language" width="100%" />
</div>

<br />

<div align="center">
  <a href="https://wstudios.cc/"><img src="https://img.shields.io/badge/wStudios-wstudios.cc-0B2447?style=for-the-badge&labelColor=030712" alt="wStudios" /></a>
  <a href="https://t.me/txhaweb"><img src="https://img.shields.io/badge/Telegram-@txhaweb-0284C7?style=for-the-badge&labelColor=030712" alt="Telegram" /></a>
  <a href="https://github.com/godwontsave/txha"><img src="https://img.shields.io/badge/txha-v1.0_ESM-1D4ED8?style=for-the-badge&labelColor=030712" alt="txha" /></a>
  <a href="https://godwontsave.github.io/txha/"><img src="https://img.shields.io/badge/Playground-Live-38BDF8?style=for-the-badge&labelColor=030712" alt="txha Playground" /></a>
</div>

<br />

### [`txha`](https://github.com/godwontsave/txha) — Pure JS Tree-Walking Interpreter

Designed and implemented from scratch in zero-dependency ESM JavaScript (lexer, recursive-descent AST parser, lexical closures, `|>` pipe operator, `repeat` loops, and an event bus) — [run it live in the browser](https://godwontsave.github.io/txha/).

```js
const dev = "txhaweb"
dev |> upper |> (name => name + " @ wStudios") |> print

on("fx:ready", (ms) => {
  print("Runtime online:", ms, "ms")
})

emit("fx:ready", 0.01)
```
