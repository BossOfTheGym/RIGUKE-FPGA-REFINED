---
title: "RK-XCZU15EG-F V1.0 Development Board: Read Before Purchase"
lang: en
---

```{=typst}
#set figure(numbering: none, gap: 0.6em)
#show figure: set block(above: 1.1em, below: 1.2em)
#show figure.caption: set text(size: 9.5pt)
// code: shrink only listings with long lines, keep short ones in one piece
#show raw.where(block: true): it => {
  let n = calc.max(..it.text.replace("\t", "    ").split("\n").map(l => l.clusters().len()))
  set text(size: calc.max(6.4pt, calc.min(8.4pt, 399pt / (calc.max(n, 1) * 0.6021))))
  set block(breakable: it.lines.len() > 14)
  set par(leading: 0.54em)
  it
}
// picture without a caption: centred; lead-in ending in a colon: kept with what follows
#let tail(c) = if type(c) != content { "" } else if c.has("text") { c.text } else if c.has("children") {
  let k = c.children.filter(x => x != [ ])
  if k.len() > 0 { tail(k.last()) } else { "" }
} else if c.has("body") { tail(c.body) } else { "" }
#let plain(c) = if type(c) != content { "" } else if c.has("text") { c.text } else if c.has("children") {
  c.children.map(plain).join("") } else if c.has("body") { plain(c.body) } else if c == [ ] { " " } else { "" }
// "(12) Linux": a step label standing alone, stays with its text
#let label-like(c) = { let t = plain(c); t != none and t.len() < 60 and t.match(regex("^\\(\\d+\\)[^.:;!?]*$")) != none }
// numbered steps stay with the picture or command that follows them
#let pic(p) = p.body.func() == box and p.body.body.func() == image
#show enum: it => {
  show par: p => if pic(p) { p } else { block(sticky: true, p) }
  if it.children.len() <= 2 and not repr(it.children.last().body).contains("image(") { block(sticky: true, it) } else { it }
}
#show par: it => {
  if it.body.func() == box and it.body.body.func() == image { align(center, it.body.body) }
  else if tail(it.body).trim().ends-with(":") or label-like(it.body) { block(sticky: true, it) } else { it }
}
```

[]{#p1}

[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date       | Description     |
|---------|------------|-----------------|
| V0.1    | 2024.04.20 | Initial release |

[]{#p3}

# 1 Where to Buy {#ch-1}

[Taobao store link](https://do0wmb5hyeryeyw3ayvb8jm5nqfuz4b.taobao.com/search.htm?spm=a1z10.1-c.w5002-25238424481.1.36f85190jwvSHy&search=y)

# 2 After-Sales Service, Returns and Exchanges {#ch-2}

1.  Returns are accepted within 7 days without giving a reason (damage caused by the user excepted).

2.  Warranty period: all components are covered by a two-year warranty, starting from the date the courier delivery
    is signed for.

3.  The following cases are not covered by the warranty:

    a.  Damage to the board caused by improper use, for example a short circuit on the board caused by excessive
        voltage, or lifted pads and peeling copper traces caused by the user's own soldering.

    b.  Damage to the board caused by improper day-to-day care, for example corrosion of the circuit board or cracks
        in the substrate caused by improper storage.

4.  Paid repair is available for products outside the warranty period. Only the cost of component materials is
    charged; shipping in both directions is paid entirely by the customer.

# 3 Salvaged Components Used on the Board {#ch-3}

The salvaged components (removed from used equipment) are the XCZU15EG (FPGA) and the AD9523-1 (PLL). The metal lid
of the XCZU15EG (FPGA) is in average cosmetic condition.
