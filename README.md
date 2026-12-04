<div align="center">
  <img src="./assets/hero-glass.svg" alt="txhaweb (@godwontsave) - FiveM Developer & txha Creator" width="100%" />
</div>

<br />

<div align="center">
  <img src="./assets/stack-glass.svg" alt="Tech Stack & txha Language" width="100%" />
</div>

<br />

<div align="center">
  <a href="https://wstudios.cc/"><img src="https://img.shields.io/badge/wStudios-wstudios.cc-7C3AED?style=for-the-badge&logo=vercel&logoColor=white" alt="wStudios" /></a>
  <a href="https://t.me/txhaweb"><img src="https://img.shields.io/badge/Telegram-@txhaweb-0EA5E9?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
  <a href="https://github.com/godwontsave/txha"><img src="https://img.shields.io/badge/Language-txha_v1.0-10B981?style=for-the-badge&logo=javascript&logoColor=white" alt="txha Language" /></a>
  <a href="https://godwontsave.github.io/txha/"><img src="https://img.shields.io/badge/Playground-Try_Live-38BDF8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="txha Playground" /></a>
</div>

<br />

### Featured Project: [`txha`](https://github.com/godwontsave/txha)

A custom interpreted programming language written in pure JavaScript with pipe operators (`|>`), `repeat` loops, lexical closures, and a built-in event pipeline — try it live in the [Glassmorphism Web Playground](https://godwontsave.github.io/txha/).

```js
const dev = "txhaweb"
dev |> upper |> (name => "Welcome " + name + " @ wStudios") |> print

on("player:join", (p) => {
  print("[FX]", p.name, "connected")
})

emit("player:join", { name: "godwontsave" })
```

---

<div align="center">
  <sub>Mersin • FiveM Systems • Glassmorphic NUI • Pure JS Tooling</sub>
</div>
