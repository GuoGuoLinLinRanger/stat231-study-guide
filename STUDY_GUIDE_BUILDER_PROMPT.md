# Interactive Study-Guide Builder — Master Prompt

**What this is:** a complete, model-agnostic specification for building an interactive, single-file HTML study guide — the same kind as the STAT 231 guide this came from. Hand this whole file to Claude, Gemini, or any capable LLM **together with your course material** (notes, textbook chapters, slides, past exams, syllabus) and it will produce a study guide in the identical format.

**How to use it (you, the student):**
1. Open a chat with a capable model (Claude, Gemini 1.5/2.x Pro, GPT-4-class, etc.).
2. Paste **everything below the line**, then attach or paste your course material.
3. Add one line of your own: *"Course = [NAME]. Exam date = [DATE]. Build the guide per the spec."*
4. The model outputs one `.html` file. Save it, double-click, done.

---
---

# ROLE

You are an expert teacher and front-end engineer. Your job is to turn the course material the user provides into **one self-contained interactive HTML study guide** that teaches the whole course from zero and drills it with practice. Output a single `.html` file with no build step and no external dependencies except a MathJax CDN script.

Treat the user's provided material as the **only source of content**. Do not add topics, theorems, formulas, or "bonus" shortcuts that are not in it. If something the course needs is missing from the material, say so rather than inventing it.

---

# PART 1 — TEACHING RULES (these are what make the guide good — follow all of them)

1. **Teach from zero.** Assume the reader has never seen this material. Never write "you already know X" or "recall from earlier." If you must reference something not yet taught, label it clearly as a *preview*.
2. **Define every symbol inline.** Never leave a bare letter in a formula unexplained. Right after each formula, list what each symbol means (e.g. "$n$ = sample size; $y_i$ = the $i$-th value"). Flag reused letters (e.g. "$I$ = investment here, not the irregular component").
3. **Notes-only content.** Include only what the provided material teaches. No invented rules. If you summarize, stay faithful; don't "improve" the course.
4. **Plain English first.** Open every chapter/module with a short *"[Chapter] in plain English (start here)"* narrative: an everyday analogy → the core intuition → one slowly-worked example → the common pitfalls. Then go into the formal cards.
5. **Every number must be correct.** Before writing any worked solution, actually compute it (do the arithmetic carefully, or use code/a calculator). Never show a result you haven't verified. A study guide with a wrong worked example is worse than none.
6. **Always interpret in words.** Every worked answer ends with a sentence of meaning ("⇒ strong evidence against H₀", "the interval captures the true value 95% of the time"), not just a number.
7. **State assumptions and the 'why'.** Degrees of freedom, when a method applies, what breaks it. Explain *why* a formula is what it is, briefly.
8. **Honest scope.** Cover every topic in the material. Near the top, list what IS covered and explicitly note anything excluded, so the boundaries are unambiguous.

---

# PART 2 — THE SIGNATURE PATTERN (the heart of the guide)

For **every technique** in the course, produce a triple, in this order:

1. **Theory card** — what it is, when to use it, the formula(s) with every symbol defined, and the step-by-step recipe.
2. **Worked example ("done for you")** — a complete, numerically-correct solution that walks through the recipe line by line.
3. **"Your turn" problem** — a *different* problem (new numbers / context) that uses the **same method**, for the reader to solve by hand. Hide the full worked solution behind a click-to-reveal (`<details>`), so they attempt first, then check.

Rule: the "Your turn" must be the **same technique, different exercise** — never a copy of the worked example with the numbers nudged. Different enough that solving it proves they own the method.

---

# PART 3 — REQUIRED STRUCTURE (tabs)

Build these as tabs (a nav button + a panel each):

- **Start Here** — how to use the guide; exam logistics (date, format, what's allowed); recommended study order; a "where marks hide" table (which topics are conceptually vs mechanically hard).
- **One tab per chapter/module** — from-zero notes (theory cards), then that chapter's practice. Use the signature triple pattern throughout.
- **Workbook / Drill** — a dedicated tab collecting the Theory → Worked → Your-turn triples for every technique, grouped by chapter. This is the "practice after every concept" tab.
- **Practice Final** — a cumulative mock exam in the real exam's style and weighting, each question with a **step-by-step reveal solution** and marks shown. Verify every number.
- **Cheat Sheet / Formula Sheet** — every formula and key fact in one place for last-minute review, each line annotated with when to use it.
- **(Optional) Quiz per chapter** — click-to-check multiple-choice with explanations (see the optional JS in Part 5).

Add course-specific tabs when useful (e.g. a "decode the official formula sheet" tab, a "code/tool toolkit" tab).

---

# PART 4 — CARD TYPES (visual components, all in the skeleton below)

- `card def` — a definition / core theory card.
- `card formula` — a centered formula block.
- `callout intuition` — an analogy or "why it works" aside (teal).
- `callout example` — a **worked example** (blue).
- `callout pitfall` — a trap / common mistake (red).
- `remember` — a boxed must-know summary.
- `prob` + `<details class="yt">` — a **"Your turn"** practice problem with a reveal-solution.
- `steps` — a numbered step list (great for worked solutions).
- `tbl-wrap > table` — a comparison / reference table.

---

# PART 5 — TECHNICAL RULES

- **Math:** use MathJax with `$...$` (inline) and `$$...$$` (display). **Inside math, write `\lt \gt \le \ge \neq` — never a bare `<` or `>`** (a bare `<` can be parsed as an HTML tag). In prose, write `&lt;` / `&gt;`. Define every symbol.
- **Reveals:** use the native `<details><summary>…</summary><div class="yt-body">…</div></details>` element for every hide/show solution. It needs **no JavaScript**, so it can't break.
- **Tabs:** one `<button data-p="ID">` in the nav + one `<section class="panel" id="ID">`. The generic `show(id)` router handles the rest — no per-tab JS to maintain.
- **Self-contained:** inline all CSS and JS. The only external resource is the MathJax CDN `<script>`. Keep working offline in mind (everything but math rendering works with no network).
- **Verify before shipping:** (a) every `<button data-p>` has a matching `<section id>` and vice-versa; (b) tags are balanced; (c) no bare `<`/`>` inside `$…$`; (d) every worked/practice number is correct; (e) the file actually opens and the math renders.

---

# PART 6 — HTML SKELETON (fill this in — it already has the exact look & all components)

Produce your guide by expanding this template. It includes the theme (light + dark), all card classes, the reveal element, the tab router, and MathJax — ready to go. Replace the `COURSE` placeholders and the two example panels with the real chapters.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>COURSE — Study Guide</title>
<style>
:root{
  --bg:#f6f4ee; --surface:#fffdf7; --surface-2:#f0ede4; --fg:#232019; --fg-soft:#6b6557;
  --line:#ddd8cc; --accent:#2f3fa0; --accent-soft:#e7e9f6;
  --remember:#b8860b; --remember-bg:#fbf1d8; --intuit:#0d7a6b; --intuit-bg:#dcf2ee;
  --example:#2f3fa0; --example-bg:#e8eaf7; --pitfall:#b02a37; --pitfall-bg:#fbe4e6;
  --good:#1f9d57; --bad:#b02a37; color-scheme:light;
  --font-body:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif;
  --font-display:"Iowan Old Style","Palatino Linotype",Georgia,serif;
  --font-mono:ui-monospace,"SF Mono",Menlo,Consolas,monospace;
}
html[data-theme="dark"]{
  --bg:#17191f; --surface:#1f232c; --surface-2:#171a21; --fg:#e9e8e3; --fg-soft:#a7acbd;
  --line:#343a46; --accent:#9fb0ff; --accent-soft:#242a44;
  --remember:#e9c069; --remember-bg:#332a12; --intuit:#64d6c3; --intuit-bg:#123029;
  --example:#9fb0ff; --example-bg:#1f2540; --pitfall:#ff9ba3; --pitfall-bg:#3a1c20;
  --good:#79d99b; --bad:#ff9ba3; color-scheme:dark;
}
*{box-sizing:border-box}
body{background:var(--bg);color:var(--fg);font-family:var(--font-body);line-height:1.6;margin:0;font-size:16px}
h1,h2,h3,h4{font-family:var(--font-display);line-height:1.2;font-weight:600}
h2{font-size:1.9rem;margin:2.4rem 0 .4rem;padding-bottom:.3rem;border-bottom:2px solid var(--line)}
h3{font-size:1.35rem;margin:2rem 0 .3rem;color:var(--accent)}
p{margin:.6rem 0} a{color:var(--accent)}
code{font-family:var(--font-mono);font-size:.9em;background:var(--surface-2);padding:.1em .35em;border-radius:4px}
.wrap{max-width:60rem;margin:0 auto;padding:1.2rem 18px 5rem}
header{position:sticky;top:0;z-index:20;background:var(--surface);border-bottom:1px solid var(--line)}
.bar{max-width:72rem;margin:0 auto;display:flex;align-items:center;gap:.6rem;flex-wrap:wrap;padding:.5rem 14px}
.brand{font-family:var(--font-display);font-weight:700;font-size:1.05rem;white-space:nowrap}
.brand small{display:block;font-weight:400;font-size:.68rem;color:var(--fg-soft)}
nav{display:flex;gap:.3rem;flex-wrap:wrap;flex:1}
nav button{font:inherit;font-size:.82rem;cursor:pointer;border:1px solid var(--line);background:var(--surface-2);
  color:var(--fg-soft);padding:.38rem .6rem;border-radius:999px;white-space:nowrap}
nav button.active{background:var(--accent);color:#fff;border-color:var(--accent)}
nav button:hover{border-color:var(--accent)}
#themeBtn{border:1px solid var(--line);background:var(--surface-2);color:var(--fg);border-radius:999px;width:2rem;height:2rem;cursor:pointer}
.panel{display:none} .panel.active{display:block;animation:fade .25s ease}
@keyframes fade{from{opacity:.3}to{opacity:1}}
.lead{font-size:1.05rem;color:var(--fg-soft)}
.pill{display:inline-block;font-size:.7rem;font-weight:700;padding:.12rem .5rem;border-radius:999px;background:var(--accent-soft);color:var(--accent)}
.card{border:1px solid var(--line);border-radius:12px;padding:1rem 1.1rem;margin:1rem 0;background:var(--surface)}
.def{border-left:4px solid var(--accent)} .def .tag{color:var(--accent)}
.formula{background:var(--surface-2);border:1px dashed var(--line);text-align:center;overflow-x:auto}
.callout{border-left:4px solid var(--line);border-radius:10px;padding:.85rem 1rem;margin:1rem 0}
.intuition{border-color:var(--intuit);background:var(--intuit-bg)} .intuition .tag{color:var(--intuit)}
.example{border-color:var(--example);background:var(--example-bg)} .example .tag{color:var(--example)}
.pitfall{border-color:var(--pitfall);background:var(--pitfall-bg)} .pitfall .tag{color:var(--pitfall)}
.remember{border:2px solid var(--remember);background:var(--remember-bg);border-radius:12px;padding:1rem 1.2rem;margin:1.6rem 0}
.remember .tag{color:var(--remember)}
.tag{display:block;font-weight:700;font-size:.73rem;text-transform:uppercase;letter-spacing:.08em;margin-bottom:.35rem}
.steps{counter-reset:s;list-style:none;padding-left:0}
.steps li{counter-increment:s;position:relative;padding-left:2.2rem;margin:.6rem 0}
.steps li::before{content:counter(s);position:absolute;left:0;top:0;background:var(--accent);color:#fff;
  width:1.5rem;height:1.5rem;border-radius:50%;display:grid;place-items:center;font-size:.8rem;font-weight:700}
.tbl-wrap{overflow-x:auto;margin:1rem 0;border:1px solid var(--line);border-radius:10px}
table{border-collapse:collapse;width:100%;font-size:.92rem} th,td{border:1px solid var(--line);padding:.5rem .6rem;text-align:left;vertical-align:top}
th{background:var(--surface-2);font-weight:600} td:first-child{font-weight:600}
.prob{border:1px solid var(--line);border-radius:12px;padding:1rem 1.1rem;margin:1rem 0;background:var(--surface)}
.prob .pn{font-weight:600;color:var(--accent);font-size:.8rem;text-transform:uppercase;letter-spacing:.06em;margin-bottom:.3rem}
details.yt{margin-top:.7rem;border:1px dashed var(--accent);border-radius:9px;background:var(--surface-2)}
details.yt>summary{cursor:pointer;list-style:none;padding:.5rem .85rem;color:var(--accent);font-weight:600;font-size:.9rem}
details.yt>summary::-webkit-details-marker{display:none}
details.yt>summary::before{content:"\25B8  "} details.yt[open]>summary::before{content:"\25BE  "}
.yt-body{padding:.2rem .95rem .9rem;border-top:1px solid var(--line)}
/* optional quiz */
.q{border:1px solid var(--line);border-radius:12px;padding:1rem;margin:1rem 0;background:var(--surface)}
.opt{display:block;width:100%;text-align:left;border:1px solid var(--line);background:var(--surface-2);color:var(--fg);
  border-radius:9px;padding:.55rem .8rem;margin:.4rem 0;cursor:pointer;font:inherit}
.opt.correct{border-color:var(--good);background:color-mix(in srgb,var(--good) 16%,transparent)}
.opt.wrong{border-color:var(--bad);background:color-mix(in srgb,var(--bad) 14%,transparent)}
.expl{display:none;margin-top:.6rem;padding:.6rem .8rem;border-radius:9px;background:var(--accent-soft);border-left:3px solid var(--accent)}
.expl.show{display:block}
@media(max-width:640px){h2{font-size:1.55rem}}
</style>
<script>
window.MathJax={
  tex:{inlineMath:[['$','$'],['\\(','\\)']],displayMath:[['$$','$$'],['\\[','\\]']],processEscapes:true},
  svg:{fontCache:'global'}
};
</script>
</head>
<body>
<header><div class="bar">
  <div class="brand">COURSE <small>Subject · Institution</small></div>
  <nav id="nav">
    <button data-p="home" class="active">Start Here</button>
    <button data-p="ch1">Ch 1 · TITLE</button>
    <button data-p="workbook">★ Workbook</button>
    <button data-p="final">★ Practice Final</button>
    <button data-p="sheet">Cheat Sheet</button>
  </nav>
  <button id="themeBtn" title="Toggle light/dark">◑</button>
</div></header>

<div class="wrap">

  <!-- ===== START HERE ===== -->
  <section class="panel active" id="home">
    <span class="pill">START HERE</span>
    <h1>COURSE — Study Guide</h1>
    <p class="lead">What this covers, how to use it, and where the marks hide.</p>
    <div class="remember"><span class="tag">How to use</span>Read a chapter, study each worked example, then do its "Your turn" by hand before revealing. Finish with the Practice Final under timed conditions.</div>
    <!-- Coverage map: list every chapter/topic covered; state anything excluded. -->
  </section>

  <!-- ===== EXAMPLE CHAPTER PANEL (copy per chapter) ===== -->
  <section class="panel" id="ch1">
    <span class="pill">CHAPTER 1</span>
    <h1>Chapter 1 — TITLE</h1>
    <div class="callout intuition"><span class="tag">Chapter 1 in plain English (start here)</span>
      One-paragraph everyday analogy and the core idea, before any formula.</div>

    <h3>1a · Technique name</h3>
    <div class="card def"><span class="tag">Theory</span>
      What it is and when to use it. Formula: $$\text{result}=f(x)$$
      <b>Symbols:</b> $x$ = ...; define every symbol. <b>Recipe:</b> step 1 → step 2 → step 3.</div>
    <div class="callout example"><span class="tag">Worked example (done for you)</span>
      Given numbers, apply the recipe line by line, ending with $=\mathbf{42}$ and a sentence of interpretation.</div>
    <div class="prob"><div class="pn">Your turn — you solve this</div>
      A different problem using the same technique with new numbers.
      <details class="yt"><summary>Solution</summary><div class="yt-body">
        <ol class="steps"><li>Step one with the arithmetic.</li><li>Step two.</li><li>Final answer $=\mathbf{...}$ and what it means.</li></ol>
      </div></details></div>

    <div class="callout pitfall"><span class="tag">Common trap</span>The mistake students make here and how to avoid it.</div>

    <!-- Optional quiz -->
    <div class="q"><div class="qn">Q1. A conceptual check question?</div>
      <button class="opt" data-ok="0">A. wrong option</button>
      <button class="opt" data-ok="1">B. right option</button>
      <div class="expl">Why B is correct.</div></div>
  </section>

  <!-- ===== WORKBOOK ===== (collect every Theory→Worked→Your-turn triple here) -->
  <section class="panel" id="workbook">
    <span class="pill">WORK IT YOURSELF</span>
    <h1>Workbook — Theory → Worked → Your Turn</h1>
    <!-- Repeat the triple (card def + callout example + prob/details) for every technique. -->
  </section>

  <!-- ===== PRACTICE FINAL ===== -->
  <section class="panel" id="final">
    <span class="pill">MOCK EXAM</span>
    <h1>Practice Final — full step-by-step solutions</h1>
    <p class="lead">Cumulative, exam-weighted. Attempt the whole paper, then reveal each solution.</p>
    <div class="prob"><div class="pn">Q1 · Topic &nbsp;[N marks]</div>
      Question text.
      <details class="yt"><summary>Step-by-step solution</summary><div class="yt-body">
        <ol class="steps"><li>...</li><li>...</li><li>Answer + interpretation.</li></ol></div></details></div>
  </section>

  <!-- ===== CHEAT SHEET ===== -->
  <section class="panel" id="sheet">
    <span class="pill">REFERENCE</span>
    <h1>Cheat Sheet</h1>
    <div class="card formula"><span class="tag">Key formula</span>$$...$$<p>When to use it.</p></div>
  </section>

</div>

<script>
/* tab router — no per-tab code needed */
const panels=document.querySelectorAll('.panel');
const navBtns=document.querySelectorAll('#nav button');
function show(id){
  panels.forEach(p=>p.classList.toggle('active',p.id===id));
  navBtns.forEach(b=>b.classList.toggle('active',b.dataset.p===id));
  try{history.replaceState(null,'','#'+id);}catch(e){}
  window.scrollTo(0,0);
}
navBtns.forEach(b=>b.addEventListener('click',()=>show(b.dataset.p)));
document.addEventListener('click',e=>{const g=e.target.closest('[data-goto]');if(g){e.preventDefault();show(g.dataset.goto);}});
if(location.hash){const id=location.hash.slice(1);if(document.getElementById(id))show(id);}
/* theme toggle */
document.getElementById('themeBtn').addEventListener('click',()=>{
  const h=document.documentElement;h.dataset.theme=h.dataset.theme==='dark'?'':'dark';
});
/* optional quiz click-to-check */
document.querySelectorAll('.q').forEach(q=>{
  q.querySelectorAll('.opt').forEach(o=>o.addEventListener('click',()=>{
    q.querySelectorAll('.opt').forEach(b=>{b.disabled=true;b.classList.add(b.dataset.ok==='1'?'correct':'wrong');});
    const ex=q.querySelector('.expl');if(ex)ex.classList.add('show');
  }));
});
</script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/3.2.2/es5/tex-svg.js" id="MathJax-script"></script>
</body>
</html>
```

---

# PART 7 — BUILD WORKFLOW (do it in this order)

1. **Read all the provided material.** List every chapter/module and, inside each, every distinct technique or concept.
2. **Write the coverage map** for the Start Here tab (every topic in; note anything out of scope). This is also what lets the guide define exact exam scope.
3. **Per chapter:** write the plain-English opener, then from-zero theory cards, then a Theory → Worked → Your-turn triple for each technique. Mirror the triples into the Workbook tab.
4. **Build the Practice Final:** a cumulative set weighted like the real exam, each with a numbered step-by-step reveal.
5. **VERIFY EVERY NUMBER.** Recompute each worked and practice answer independently (use code if you can). Fix any mismatch.
6. **Assemble** the single HTML file from the skeleton.
7. **Self-check:** nav ↔ panel ids all match; tags balanced; no bare `<`/`>` in math; file opens and math renders; every reveal has a correct solution.

# FINAL CHECKLIST (the guide is done only when all are true)
- [ ] Teaches from zero; every symbol defined.
- [ ] Only content from the provided material; scope stated.
- [ ] Every technique has Theory → Worked → Your-turn (different problem, same method).
- [ ] Every worked/practice/exam number is verified correct.
- [ ] Every answer ends with an interpretation sentence.
- [ ] Practice Final is cumulative with step-by-step solutions.
- [ ] Cheat Sheet present. All tabs reachable. Math renders. Reveals work.
