```aura width=860 height=252 align=center
<div style={{
  width: '100%',
  height: '100%',
  background: 'linear-gradient(135deg, #030712 0%, #07152B 52%, #0B2447 100%)',
  display: 'flex',
  alignItems: 'center',
  justifyContent: 'space-between',
  padding: '28px 34px',
  fontFamily: 'Inter',
  position: 'relative',
  overflow: 'hidden',
  borderRadius: 16,
  border: '1px solid rgba(125, 211, 252, 0.24)'
}}>
  <style>{`
    @keyframes drift-a {
      0%, 100% { transform: translate(0px, 0px); opacity: 0.78; }
      50% { transform: translate(-180px, 18px); opacity: 1; }
    }
    @keyframes drift-b {
      0%, 100% { transform: translate(0px, 0px); opacity: 0.65; }
      50% { transform: translate(160px, -16px); opacity: 0.95; }
    }
    @keyframes pulse-c {
      0%, 100% { transform: scale(1); opacity: 0.55; }
      50% { transform: scale(1.18); opacity: 0.85; }
    }
    #glow-sky { animation: drift-a 11s ease-in-out infinite; }
    #glow-cobalt { animation: drift-b 14s ease-in-out infinite; }
    #glow-deep { animation: pulse-c 9s ease-in-out infinite; }
  `}</style>

  <svg width="860" height="252" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="skyAura" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(56, 189, 248, 0.42)" />
        <stop offset="48%" stopColor="rgba(2, 132, 199, 0.18)" />
        <stop offset="75%" stopColor="rgba(2, 132, 199, 0)" />
      </radialGradient>
      <radialGradient id="cobaltAura" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(37, 99, 235, 0.45)" />
        <stop offset="50%" stopColor="rgba(29, 78, 216, 0.18)" />
        <stop offset="75%" stopColor="rgba(29, 78, 216, 0)" />
      </radialGradient>
      <radialGradient id="iceAura" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(125, 211, 252, 0.28)" />
        <stop offset="70%" stopColor="rgba(125, 211, 252, 0)" />
      </radialGradient>
    </defs>
    <ellipse id="glow-sky" cx="710" cy="48" rx="260" ry="150" fill="url(#skyAura)" />
    <ellipse id="glow-cobalt" cx="170" cy="220" rx="280" ry="160" fill="url(#cobaltAura)" />
    <ellipse id="glow-deep" cx="460" cy="130" rx="200" ry="110" fill="url(#iceAura)" />
  </svg>

  <div style={{
    display: 'flex',
    flexDirection: 'column',
    width: 470
  }}>
    <div style={{ display: 'flex', alignItems: 'center', marginBottom: 14 }}>
      <div style={{
        width: 3,
        height: 18,
        borderRadius: 2,
        background: 'linear-gradient(180deg, #7DD3FC, #2563EB)',
        marginRight: 10
      }} />
      <span style={{
        color: '#7DD3FC',
        fontSize: 11,
        fontWeight: 700,
        letterSpacing: '1.8px'
      }}>
        FIVEM &amp; SYSTEMS DEVELOPER · WSTUDIOS
      </span>
    </div>

    <div style={{ display: 'flex', alignItems: 'baseline', marginBottom: 10 }}>
      <span style={{
        color: '#F8FAFC',
        fontSize: 38,
        fontWeight: 700,
        letterSpacing: '-1.2px',
        lineHeight: 1
      }}>
        {github?.user?.name || 'txhaweb'}
      </span>
      <span style={{
        color: '#38BDF8',
        fontSize: 18,
        fontWeight: 400,
        marginLeft: 12
      }}>
        @{github?.user?.login || 'godwontsave'}
      </span>
    </div>

    <div style={{
      display: 'flex',
      color: '#94A3B8',
      fontSize: 14,
      fontWeight: 400,
      lineHeight: 1.4,
      marginBottom: 20
    }}>
      Cfx.re runtime architecture, low-overhead NUI &amp; the pure-JS txha interpreter.
    </div>

    <div style={{
      display: 'flex',
      borderTop: '1px solid rgba(56, 189, 248, 0.16)',
      paddingTop: 14,
      gap: 28
    }}>
      <div style={{ display: 'flex', flexDirection: 'column' }}>
        <span style={{ color: '#64748B', fontSize: 10, fontWeight: 700, letterSpacing: '0.8px' }}>RUNTIME</span>
        <span style={{ color: '#E0F2FE', fontSize: 13, fontWeight: 700, marginTop: 3 }}>Lua · Node.js ESM</span>
      </div>
      <div style={{ display: 'flex', flexDirection: 'column' }}>
        <span style={{ color: '#64748B', fontSize: 10, fontWeight: 700, letterSpacing: '0.8px' }}>LANGUAGE</span>
        <span style={{ color: '#E0F2FE', fontSize: 13, fontWeight: 700, marginTop: 3 }}>txha-lang v1.0</span>
      </div>
      <div style={{ display: 'flex', flexDirection: 'column' }}>
        <span style={{ color: '#64748B', fontSize: 10, fontWeight: 700, letterSpacing: '0.8px' }}>BASE</span>
        <span style={{ color: '#E0F2FE', fontSize: 13, fontWeight: 700, marginTop: 3 }}>Mersin, TR</span>
      </div>
    </div>
  </div>

  <div style={{
    display: 'flex',
    flexDirection: 'column',
    width: 296,
    height: 184,
    borderRadius: 12,
    background: 'rgba(4, 11, 24, 0.84)',
    border: '1px solid rgba(56, 189, 248, 0.24)',
    overflow: 'hidden'
  }}>
    <div style={{
      display: 'flex',
      justifyContent: 'space-between',
      alignItems: 'center',
      padding: '9px 14px',
      background: 'rgba(11, 31, 58, 0.65)',
      borderBottom: '1px solid rgba(56, 189, 248, 0.14)'
    }}>
      <span style={{ color: '#7DD3FC', fontSize: 11, fontWeight: 700 }}>runtime.txha</span>
      <span style={{ color: '#38BDF8', fontSize: 10, fontWeight: 700 }}>ESM</span>
    </div>
    <div style={{
      display: 'flex',
      flexDirection: 'column',
      padding: '14px 16px',
      gap: 7,
      fontSize: 12
    }}>
      <div style={{ display: 'flex' }}>
        <span style={{ color: '#475569', width: 22 }}>01</span>
        <span style={{ color: '#7DD3FC', fontWeight: 700 }}>const</span>
        <span style={{ color: '#F1F5F9', marginLeft: 6 }}>core = &quot;txha&quot;</span>
      </div>
      <div style={{ display: 'flex' }}>
        <span style={{ color: '#475569', width: 22 }}>02</span>
        <span style={{ color: '#E0F2FE' }}>core |&gt; upper |&gt; print</span>
      </div>
      <div style={{ display: 'flex' }}>
        <span style={{ color: '#475569', width: 22 }}>03</span>
        <span style={{ color: '#38BDF8', fontWeight: 700 }}>on</span>
        <span style={{ color: '#CBD5E1' }}>(&quot;fx:tick&quot;, (ms) =&gt; &#123;</span>
      </div>
      <div style={{ display: 'flex' }}>
        <span style={{ color: '#475569', width: 22 }}>04</span>
        <span style={{ color: '#93C5FD', marginLeft: 14 }}>return ms &lt;= 0.01</span>
      </div>
      <div style={{ display: 'flex' }}>
        <span style={{ color: '#475569', width: 22 }}>05</span>
        <span style={{ color: '#CBD5E1' }}>&#125;)</span>
      </div>
    </div>
  </div>
</div>
```

```aura width=860 height=188 align=center
<div style={{
  width: '100%',
  height: '100%',
  background: 'linear-gradient(135deg, #030712 0%, #07152B 55%, #0A2142 100%)',
  display: 'flex',
  padding: 18,
  gap: 16,
  fontFamily: 'Inter',
  position: 'relative',
  overflow: 'hidden',
  borderRadius: 16,
  border: '1px solid rgba(125, 211, 252, 0.2)'
}}>
  <svg width="860" height="188" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="sGlow1" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(2, 132, 199, 0.28)" />
        <stop offset="70%" stopColor="rgba(2, 132, 199, 0)" />
      </radialGradient>
      <radialGradient id="sGlow2" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(56, 189, 248, 0.22)" />
        <stop offset="70%" stopColor="rgba(56, 189, 248, 0)" />
      </radialGradient>
    </defs>
    <circle cx="150" cy="170" r="140" fill="url(#sGlow1)" />
    <circle cx="740" cy="24" r="150" fill="url(#sGlow2)" />
  </svg>

  <div style={{
    flex: 1,
    display: 'flex',
    flexDirection: 'column',
    padding: '16px 18px',
    borderRadius: 12,
    background: 'rgba(11, 34, 66, 0.45)',
    border: '1px solid rgba(125, 211, 252, 0.2)'
  }}>
    <span style={{ color: '#38BDF8', fontSize: 10, fontWeight: 700, letterSpacing: '1.2px', marginBottom: 8 }}>01 / FIVEM RUNTIME</span>
    <div style={{ height: 1, background: 'rgba(56, 189, 248, 0.16)', marginBottom: 12 }} />
    <span style={{ color: '#F1F5F9', fontSize: 14, fontWeight: 700, marginBottom: 6 }}>Cfx.re · Lua &amp; JS</span>
    <span style={{ color: '#CBD5E1', fontSize: 12.5, marginBottom: 5 }}>Glassmorphic NUI Pipelines</span>
    <span style={{ color: '#CBD5E1', fontSize: 12.5, marginBottom: 14 }}>oxmysql · Net State Sync</span>
    <span style={{ color: '#7DD3FC', fontSize: 11, fontWeight: 700 }}>resmon: 0.00ms idle</span>
  </div>

  <div style={{
    flex: 1,
    display: 'flex',
    flexDirection: 'column',
    padding: '16px 18px',
    borderRadius: 12,
    background: 'rgba(11, 34, 66, 0.45)',
    border: '1px solid rgba(125, 211, 252, 0.2)'
  }}>
    <span style={{ color: '#7DD3FC', fontSize: 10, fontWeight: 700, letterSpacing: '1.2px', marginBottom: 8 }}>02 / JS &amp; WEB STACK</span>
    <div style={{ height: 1, background: 'rgba(56, 189, 248, 0.16)', marginBottom: 12 }} />
    <span style={{ color: '#F1F5F9', fontSize: 14, fontWeight: 700, marginBottom: 6 }}>Node.js ESM · TypeScript</span>
    <span style={{ color: '#CBD5E1', fontSize: 12.5, marginBottom: 5 }}>React · Modern CSS Systems</span>
    <span style={{ color: '#CBD5E1', fontSize: 12.5, marginBottom: 14 }}>REST APIs · WebSockets</span>
    <span style={{ color: '#7DD3FC', fontSize: 11, fontWeight: 700 }}>arch: zero-bloat</span>
  </div>

  <div style={{
    flex: 1,
    display: 'flex',
    flexDirection: 'column',
    padding: '16px 18px',
    borderRadius: 12,
    background: 'rgba(11, 34, 66, 0.45)',
    border: '1px solid rgba(125, 211, 252, 0.2)'
  }}>
    <span style={{ color: '#93C5FD', fontSize: 10, fontWeight: 700, letterSpacing: '1.2px', marginBottom: 8 }}>03 / TXHA LANGUAGE</span>
    <div style={{ height: 1, background: 'rgba(56, 189, 248, 0.16)', marginBottom: 12 }} />
    <span style={{ color: '#F1F5F9', fontSize: 14, fontWeight: 700, marginBottom: 6 }}>Lexer + Recursive AST</span>
    <span style={{ color: '#CBD5E1', fontSize: 12.5, marginBottom: 5 }}>Lexical Scope &amp; Closures</span>
    <span style={{ color: '#CBD5E1', fontSize: 12.5, marginBottom: 14 }}>Pipe |&gt; &amp; Built-in Event Bus</span>
    <span style={{ color: '#7DD3FC', fontSize: 11, fontWeight: 700 }}>target: CLI · REPL · Web</span>
  </div>
</div>
```

```aura width=204 height=42 inline align=center link="https://wstudios.cc/"
<div style={{
  width: '100%',
  height: '100%',
  display: 'flex',
  paddingLeft: 5,
  paddingRight: 5,
  fontFamily: 'Inter'
}}>
  <div style={{
    width: '100%',
    height: '100%',
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
    background: 'linear-gradient(135deg, #07152B, #0B2447)',
    borderRadius: 21,
    position: 'relative'
  }}>
    <svg width="194" height="42" viewBox="0 0 194 42" style={{ position: 'absolute', top: 0, left: 0 }}>
      <defs>
        <linearGradient id="btnGrad1" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0%" stopColor="#7DD3FC" />
          <stop offset="50%" stopColor="#1E3A8A" />
          <stop offset="100%" stopColor="#38BDF8" />
          <animateTransform attributeName="gradientTransform" type="rotate" from="0 0.5 0.5" to="360 0.5 0.5" dur="7s" repeatCount="indefinite" />
        </linearGradient>
      </defs>
      <rect x="1" y="1" width="192" height="40" rx="20" fill="none" stroke="url(#btnGrad1)" strokeWidth="1.5" />
    </svg>
    <span style={{ color: '#E0F2FE', fontSize: 13, fontWeight: 700 }}>wstudios.cc</span>
  </div>
</div>
```

```aura width=204 height=42 inline align=center link="https://t.me/txhaweb"
<div style={{
  width: '100%',
  height: '100%',
  display: 'flex',
  paddingLeft: 5,
  paddingRight: 5,
  fontFamily: 'Inter'
}}>
  <div style={{
    width: '100%',
    height: '100%',
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
    background: 'linear-gradient(135deg, #07152B, #0B2447)',
    borderRadius: 21,
    position: 'relative'
  }}>
    <svg width="194" height="42" viewBox="0 0 194 42" style={{ position: 'absolute', top: 0, left: 0 }}>
      <defs>
        <linearGradient id="btnGrad2" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0%" stopColor="#38BDF8" />
          <stop offset="50%" stopColor="#0F294A" />
          <stop offset="100%" stopColor="#7DD3FC" />
          <animateTransform attributeName="gradientTransform" type="rotate" from="0 0.5 0.5" to="360 0.5 0.5" dur="7s" repeatCount="indefinite" />
        </linearGradient>
      </defs>
      <rect x="1" y="1" width="192" height="40" rx="20" fill="none" stroke="url(#btnGrad2)" strokeWidth="1.5" />
    </svg>
    <span style={{ color: '#E0F2FE', fontSize: 13, fontWeight: 700 }}>Telegram @txhaweb</span>
  </div>
</div>
```

```aura width=204 height=42 inline align=center link="https://github.com/godwontsave/txha"
<div style={{
  width: '100%',
  height: '100%',
  display: 'flex',
  paddingLeft: 5,
  paddingRight: 5,
  fontFamily: 'Inter'
}}>
  <div style={{
    width: '100%',
    height: '100%',
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
    background: 'linear-gradient(135deg, #07152B, #0B2447)',
    borderRadius: 21,
    position: 'relative'
  }}>
    <svg width="194" height="42" viewBox="0 0 194 42" style={{ position: 'absolute', top: 0, left: 0 }}>
      <defs>
        <linearGradient id="btnGrad3" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0%" stopColor="#60A5FA" />
          <stop offset="50%" stopColor="#1E3A8A" />
          <stop offset="100%" stopColor="#7DD3FC" />
          <animateTransform attributeName="gradientTransform" type="rotate" from="0 0.5 0.5" to="360 0.5 0.5" dur="7s" repeatCount="indefinite" />
        </linearGradient>
      </defs>
      <rect x="1" y="1" width="192" height="40" rx="20" fill="none" stroke="url(#btnGrad3)" strokeWidth="1.5" />
    </svg>
    <span style={{ color: '#E0F2FE', fontSize: 13, fontWeight: 700 }}>txha Language</span>
  </div>
</div>
```

```aura width=204 height=42 inline align=center link="https://godwontsave.github.io/txha/"
<div style={{
  width: '100%',
  height: '100%',
  display: 'flex',
  paddingLeft: 5,
  paddingRight: 5,
  fontFamily: 'Inter'
}}>
  <div style={{
    width: '100%',
    height: '100%',
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
    background: 'linear-gradient(135deg, #0284C7, #1D4ED8)',
    borderRadius: 21,
    position: 'relative'
  }}>
    <svg width="194" height="42" viewBox="0 0 194 42" style={{ position: 'absolute', top: 0, left: 0 }}>
      <defs>
        <linearGradient id="btnGrad4" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0%" stopColor="#BAE6FD" />
          <stop offset="50%" stopColor="#0284C7" />
          <stop offset="100%" stopColor="#7DD3FC" />
          <animateTransform attributeName="gradientTransform" type="rotate" from="0 0.5 0.5" to="360 0.5 0.5" dur="6s" repeatCount="indefinite" />
        </linearGradient>
      </defs>
      <rect x="1" y="1" width="192" height="40" rx="20" fill="none" stroke="url(#btnGrad4)" strokeWidth="1.5" />
    </svg>
    <span style={{ color: '#FFFFFF', fontSize: 13, fontWeight: 700 }}>Live Playground</span>
  </div>
</div>
```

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

```aura width=860 height=28 align=center link="https://github.com/godwontsave/txha"
<div style={{
  display: 'flex',
  justifyContent: 'center',
  alignItems: 'center',
  width: '100%',
  height: '100%',
  fontFamily: 'Inter'
}}>
  <span style={{ fontSize: 11.5, color: 'rgba(125, 211, 252, 0.65)', fontWeight: 400, letterSpacing: '0.6px' }}>
    Mersin · FiveM Runtime · Pure JS Tooling · built with readme-aura
  </span>
</div>
```
