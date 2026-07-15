<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Prompt Lab — SkillCraft Technology Internship</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=IBM+Plex+Sans:wght@400;500;600&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#1b2430;
    --ink-soft:#4c5a63;
    --paper:#eef1ef;
    --paper-raised:#ffffff;
    --amber:#c98d2e;
    --amber-soft:#f3e2bd;
    --teal:#2f7a6b;
    --teal-soft:#d9ece7;
    --rose:#a8442e;
    --rose-soft:#f2ddd6;
    --rule:#ccd3cf;
    --shadow: 0 1px 0 rgba(27,36,48,0.06), 0 8px 24px -12px rgba(27,36,48,0.18);
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:var(--paper);
    color:var(--ink);
    font-family:'IBM Plex Sans', sans-serif;
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
  }
  .mono{font-family:'JetBrains Mono', monospace;}
  h1,h2,h3,.display{font-family:'Space Grotesk', sans-serif;}

  /* ---------- topbar / index rail ---------- */
  .rail{
    position:fixed; top:0; left:0; right:0; z-index:50;
    display:flex; align-items:center; justify-content:space-between;
    padding:14px 32px;
    background:rgba(238,241,239,0.86);
    backdrop-filter: blur(10px);
    border-bottom:1px solid var(--rule);
  }
  .rail-brand{display:flex; align-items:center; gap:10px; font-family:'Space Grotesk'; font-weight:700; font-size:15px; letter-spacing:0.02em;}
  .rail-brand .dot{width:9px;height:9px;background:var(--amber);border-radius:2px; transform:rotate(45deg);}
  .rail nav{display:flex; gap:22px;}
  .rail nav a{
    font-family:'JetBrains Mono'; font-size:12.5px; color:var(--ink-soft); text-decoration:none;
    letter-spacing:0.03em; padding:4px 2px; border-bottom:1px solid transparent; transition:.2s;
  }
  .rail nav a:hover{ color:var(--ink); border-bottom-color:var(--amber);}

  /* ---------- hero ---------- */
  .hero{
    padding:150px 32px 80px;
    max-width:980px; margin:0 auto;
    position:relative;
  }
  .hero-eyebrow{
    display:inline-flex; align-items:center; gap:8px;
    font-family:'JetBrains Mono'; font-size:12.5px; color:var(--teal);
    background:var(--teal-soft); padding:6px 12px; border-radius:20px;
    margin-bottom:26px;
  }
  .hero-eyebrow .blink{width:6px;height:6px;border-radius:50%;background:var(--teal); animation:blink 1.6s infinite;}
  @keyframes blink{0%,100%{opacity:1;}50%{opacity:.25;}}
  h1.hero-title{
    font-size:clamp(38px, 6vw, 68px);
    line-height:1.03; font-weight:700; margin:0 0 26px; letter-spacing:-0.02em;
  }
  h1.hero-title .line2{ display:block; color:var(--ink-soft); font-weight:500; font-size:0.5em; margin-top:14px; font-family:'IBM Plex Sans';}
  .hero-desc{max-width:600px; font-size:17px; color:var(--ink-soft); margin-bottom:36px;}
  .hero-meta{display:flex; gap:36px; flex-wrap:wrap; padding-top:28px; border-top:1px solid var(--rule);}
  .hero-meta div{font-family:'JetBrains Mono'; font-size:12px; color:var(--ink-soft); text-transform:uppercase; letter-spacing:0.06em;}
  .hero-meta div b{display:block; font-family:'Space Grotesk'; font-size:17px; color:var(--ink); text-transform:none; letter-spacing:0; margin-top:4px; font-weight:600;}

  /* ---------- section shell ---------- */
  .task{
    max-width:980px; margin:0 auto; padding:70px 32px 40px;
    border-top: 1px solid var(--rule);
    position:relative;
  }
  .task-head{display:flex; align-items:baseline; gap:18px; margin-bottom:8px; flex-wrap:wrap;}
  .task-num{
    font-family:'Space Grotesk'; font-weight:700; font-size:14px;
    color:var(--paper); background:var(--ink); padding:4px 10px; border-radius:4px;
    letter-spacing:0.04em;
  }
  .task-title{font-size:clamp(26px,3.4vw,34px); font-weight:700; margin:0; letter-spacing:-0.01em;}
  .task-tag{font-family:'JetBrains Mono'; font-size:12px; color:var(--amber); letter-spacing:0.03em; margin-left:auto;}
  .task-intro{color:var(--ink-soft); max-width:640px; margin:14px 0 34px; font-size:15.5px;}

  /* diff card (signature element) */
  .diff-card{
    background:var(--paper-raised); border:1px solid var(--rule); border-radius:10px;
    box-shadow:var(--shadow); margin-bottom:22px; overflow:hidden;
  }
  .diff-label{
    display:flex; justify-content:space-between; align-items:center;
    padding:12px 18px; border-bottom:1px solid var(--rule); background:#f7f8f7;
  }
  .diff-label span{font-family:'JetBrains Mono'; font-size:12px; color:var(--ink-soft);}
  .diff-body{padding:18px 20px;}
  .diff-row{
    font-family:'JetBrains Mono'; font-size:14px; line-height:1.7;
    padding:10px 14px; border-radius:6px; margin-bottom:8px;
  }
  .diff-row.rem{background:var(--rose-soft); color:#7a2e1c;}
  .diff-row.add{background:var(--teal-soft); color:#1d5347;}
  .diff-row .mark{font-weight:700; margin-right:8px;}
  .diff-note{font-size:13.5px; color:var(--ink-soft); padding:0 20px 18px; margin:0;}

  /* generic panel */
  .panel{
    background:var(--paper-raised); border:1px solid var(--rule); border-radius:10px;
    box-shadow:var(--shadow); padding:22px 24px; margin-bottom:22px;
  }
  .panel h4{margin:0 0 12px; font-size:13px; text-transform:uppercase; letter-spacing:0.06em; color:var(--ink-soft); font-family:'JetBrains Mono'; font-weight:500;}
  .prompt-block{
    font-family:'JetBrains Mono'; font-size:13.5px; background:#1b2430; color:#eef1ef;
    padding:16px 18px; border-radius:8px; white-space:pre-wrap; line-height:1.65;
    overflow-x:auto;
  }
  .prompt-block .amber{color:#e0b567;}
  .prompt-block .teal{color:#7fd6c2;}

  .two-col{display:grid; grid-template-columns:1fr 1fr; gap:18px;}
  @media(max-width:760px){.two-col{grid-template-columns:1fr;}}

  .output-box{
    background:#f7f8f7; border:1px solid var(--rule); border-radius:8px; padding:14px 16px;
    font-size:14px; color:var(--ink-soft);
  }
  .output-box.weak{border-left:3px solid var(--rose);}
  .output-box.strong{border-left:3px solid var(--teal);}
  .output-tag{font-family:'JetBrains Mono'; font-size:11px; letter-spacing:0.05em; text-transform:uppercase; display:block; margin-bottom:8px;}
  .output-box.weak .output-tag{color:var(--rose);}
  .output-box.strong .output-tag{color:var(--teal);}

  table.compare{width:100%; border-collapse:collapse; font-size:14px;}
  table.compare th, table.compare td{ text-align:left; padding:11px 14px; border-bottom:1px solid var(--rule);}
  table.compare th{font-family:'JetBrains Mono'; font-size:11.5px; text-transform:uppercase; letter-spacing:0.05em; color:var(--ink-soft); font-weight:500;}
  table.compare tr:last-child td{border-bottom:none;}
  .pill{display:inline-block; padding:2px 9px; border-radius:20px; font-size:12px; font-family:'JetBrains Mono';}
  .pill.hi{background:var(--teal-soft); color:#1d5347;}
  .pill.mid{background:var(--amber-soft); color:#8a5f13;}
  .pill.lo{background:var(--rose-soft); color:#7a2e1c;}

  .io-example{border:1px solid var(--rule); border-radius:8px; margin-bottom:12px; overflow:hidden;}
  .io-head{background:#f7f8f7; padding:9px 16px; font-family:'JetBrains Mono'; font-size:12px; color:var(--ink-soft); border-bottom:1px solid var(--rule);}
  .io-grid{display:grid; grid-template-columns:1fr 1fr;}
  @media(max-width:700px){.io-grid{grid-template-columns:1fr;}}
  .io-cell{padding:14px 16px; font-size:13.5px;}
  .io-cell.input{border-right:1px solid var(--rule); font-family:'JetBrains Mono'; color:var(--ink-soft);}
  @media(max-width:700px){.io-cell.input{border-right:none; border-bottom:1px solid var(--rule);}}
  .io-cell pre{margin:0; white-space:pre-wrap; font-family:'JetBrains Mono'; font-size:12.5px; color:#1d5347;}

  .flow-steps{display:flex; flex-direction:column; gap:0; margin-bottom:8px;}
  .flow-step{display:flex; gap:16px; padding:16px 0; border-bottom:1px dashed var(--rule);}
  .flow-step:last-child{border-bottom:none;}
  .flow-idx{font-family:'Space Grotesk'; font-weight:700; color:var(--amber); font-size:15px; width:26px; flex-shrink:0;}
  .flow-body b{display:block; font-size:14.5px; margin-bottom:3px;}
  .flow-body span{font-size:13.5px; color:var(--ink-soft);}

  .chat-log{display:flex; flex-direction:column; gap:10px;}
  .bubble{max-width:78%; padding:11px 15px; border-radius:12px; font-size:13.8px; line-height:1.55;}
  .bubble.bot{background:var(--teal-soft); color:#1d5347; border-bottom-left-radius:3px; align-self:flex-start; font-family:'JetBrains Mono'; font-size:13px;}
  .bubble.user{background:#e4e7e5; color:var(--ink); border-bottom-right-radius:3px; align-self:flex-end;}
  .bubble .who{display:block; font-family:'JetBrains Mono'; font-size:10.5px; letter-spacing:0.05em; opacity:.65; margin-bottom:4px; text-transform:uppercase;}

  .reflect{background:var(--amber-soft); border:1px solid #e4cb95; border-radius:10px; padding:18px 20px; font-size:14.5px; color:#5c4213;}
  .reflect b{font-family:'Space Grotesk';}

  footer{max-width:980px; margin:0 auto; padding:50px 32px 90px; border-top:1px solid var(--rule); margin-top:20px;}
  footer p{font-family:'JetBrains Mono'; font-size:12.5px; color:var(--ink-soft);}

  .reveal{opacity:0; transform:translateY(14px); transition:opacity .6s ease, transform .6s ease;}
  .reveal.in{opacity:1; transform:translateY(0);}
</style>
</head>
<body>

<div class="rail">
  <div class="rail-brand"><span class="dot"></span> PROMPT LAB</div>
  <nav>
    <a href="#task1">01 · Prompts</a>
    <a href="#task2">02 · Creativity</a>
    <a href="#task3">03 · Automation</a>
    <a href="#task4">04 · Assistant</a>
  </nav>
</div>

<section class="hero">
  <div class="hero-eyebrow"><span class="blink"></span> SkillCraft Technology — Prompt Engineering Internship</div>
  <h1 class="hero-title">Four exercises in<br>getting a model<br>to do what you mean.
    <span class="line2">A working notebook of prompts, edits, outputs, and what changed between drafts.</span>
  </h1>
  <p class="hero-desc">Every task below starts from the same question: what's the smallest, clearest instruction that removes ambiguity for the model? Each entry keeps the actual prompt text, the outputs it produced, and the reasoning behind each revision — not just the final version.</p>
  <div class="hero-meta">
    <div>Tasks<b>01 – 04</b></div>
    <div>Focus<b>Clarity → Creativity → Automation → Persona</b></div>
    <div>Format<b>Prompt · Output · Reflection</b></div>
  </div>
</section>

<!-- ============ TASK 01 ============ -->
<section class="task reveal" id="task1">
  <div class="task-head">
    <span class="task-num">TASK 01</span>
    <h2 class="task-title">Writing Better Prompts</h2>
    <span class="task-tag">clarity · specificity · tone</span>
  </div>
  <p class="task-intro">Three vague prompts, rewritten for a stated audience, format, and constraint. Each pair below is shown as a redline: what was removed in spirit, and what specificity was added.</p>

  <div class="diff-card">
    <div class="diff-label"><span>REWRITE 01 — explaining a concept</span><span class="pill hi">clarity</span></div>
    <div class="diff-body">
      <div class="diff-row rem"><span class="mark">−</span>Explain climate change</div>
      <div class="diff-row add"><span class="mark">+</span>Explain climate change in 3 bullet points for a 12-year-old student, using one everyday analogy.</div>
    </div>
    <p class="diff-note">Added: audience, output length, and format. The analogy constraint stops the model from defaulting to a dense, textbook-style answer.</p>
  </div>

  <div class="two-col" style="margin-bottom:22px;">
    <div class="output-box weak"><span class="output-tag">Vague prompt → output</span>Six paragraphs covering greenhouse gases, IPCC reports, and policy — technically correct, but too long and too formal for a 12-year-old to sit through.</div>
    <div class="output-box strong"><span class="output-tag">Improved prompt → output</span>Three tight bullets, opened with "Earth is like a car with the windows rolled up" — heat gets trapped instead of escaping. Reading level matched, length matched.</div>
  </div>

  <div class="diff-card">
    <div class="diff-label"><span>REWRITE 02 — informative copy</span><span class="pill hi">specificity</span></div>
    <div class="diff-body">
      <div class="diff-row rem"><span class="mark">−</span>Write about dogs</div>
      <div class="diff-row add"><span class="mark">+</span>Write a 150-word paragraph, for a pet-adoption website, on why Labrador Retrievers suit first-time family owners.</div>
    </div>
    <p class="diff-note">Added: word count, publishing context, breed, and audience angle. Without these, "write about dogs" has no way to decide what's relevant.</p>
  </div>

  <div class="two-col" style="margin-bottom:22px;">
    <div class="output-box weak"><span class="output-tag">Vague prompt → output</span>A generic 400-word overview of dog breeds in general — no single breed, no persuasive angle, wrong length for a web page.</div>
    <div class="output-box strong"><span class="output-tag">Improved prompt → output</span>150 words on Labs specifically: temperament, trainability, energy level for kids — written in the warm, reassuring voice an adoption page needs.</div>
  </div>

  <div class="diff-card">
    <div class="diff-label"><span>REWRITE 03 — actionable advice</span><span class="pill hi">tone + structure</span></div>
    <div class="diff-body">
      <div class="diff-row rem"><span class="mark">−</span>Give me tips for productivity</div>
      <div class="diff-row add"><span class="mark">+</span>List 5 productivity tips for remote software engineers with meeting-heavy days. Numbered list, one-sentence rationale per tip.</div>
    </div>
    <p class="diff-note">Added: who it's for, the specific pain point (meetings, not productivity in general), count, and format — turns a search-engine-style answer into a usable checklist.</p>
  </div>

  <div class="two-col">
    <div class="output-box weak"><span class="output-tag">Vague prompt → output</span>A 12-item generic list mixing diet, sleep, and app recommendations — none of it specific to engineers or meeting overload.</div>
    <div class="output-box strong"><span class="output-tag">Improved prompt → output</span>5 tips (e.g. "block a no-meeting focus window each morning") each with a one-line rationale, directly addressing the meeting-heavy constraint.</div>
  </div>

  <div class="panel" style="margin-top:8px;">
    <h4>What changed the outputs most</h4>
    <p style="margin:0; font-size:14.5px; color:var(--ink-soft);">In all three cases the biggest lever wasn't wording niceness — it was <b style="color:var(--ink);">constraint density</b>: naming an audience, a format, and a length turned an open-ended request into one the model could satisfy in a single pass, without a follow-up "make it shorter" or "who is this for?"</p>
  </div>
</section>

<!-- ============ TASK 02 ============ -->
<section class="task reveal" id="task2">
  <div class="task-head">
    <span class="task-num">TASK 02</span>
    <h2 class="task-title">Prompting for Creativity</h2>
    <span class="task-tag">few-shot · persona · variant testing</span>
  </div>
  <p class="task-intro">One few-shot prompt generating startup ideas, run through three persona variants to see how voice shifts tone, creativity, and detail without touching the underlying task.</p>

  <div class="panel">
    <h4>Base prompt (few-shot template)</h4>
    <div class="prompt-block">You generate startup ideas in the style of the examples below. Keep the same structure: <span class="amber">Name</span> → <span class="amber">One-line pitch</span> → <span class="amber">Who it's for</span>.

Example 1:
Name: Fernbank
Pitch: A subscription box that mails you a single houseplant matched to your apartment's actual light levels, measured from a photo.
Who it's for: Renters who've killed three plants this year.

Example 2:
Name: Loopcloset
Pitch: A peer-to-peer rental app for occasion wear — one wedding, one dress, no purchase.
Who it's for: People who attend more weddings than they'd like to admit.

Now generate 3 new ideas in the category: <span class="teal">{{category}}</span>. Persona: <span class="teal">{{persona}}</span>.</div>
  </div>

  <table class="compare panel" style="display:table;">
    <thead><tr><th>Variant</th><th>Persona instruction</th><th>Tone</th><th>Creativity</th><th>Detail</th></tr></thead>
    <tbody>
      <tr><td class="mono">V1</td><td>Witty Silicon Valley VC</td><td>Punchy, pitch-deck cadence</td><td><span class="pill mid">Moderate</span></td><td><span class="pill hi">High</span></td></tr>
      <tr><td class="mono">V2</td><td>No-nonsense engineer</td><td>Flat, spec-first</td><td><span class="pill lo">Low</span></td><td><span class="pill hi">High</span></td></tr>
      <tr><td class="mono">V3</td><td>Whimsical sci-fi writer</td><td>Playful, imagery-driven</td><td><span class="pill hi">High</span></td><td><span class="pill mid">Moderate</span></td></tr>
    </tbody>
  </table>

  <div class="io-example">
    <div class="io-head">category = "home cooking" → three persona outputs, first idea only</div>
    <div class="io-grid" style="grid-template-columns:1fr 1fr 1fr;">
      <div class="io-cell input" style="border-right:1px solid var(--rule);"><b style="font-family:'Space Grotesk'; color:var(--ink); display:block; margin-bottom:6px;">VC voice</b>"Panfleet — a marketplace that matches home cooks with idle commercial kitchen hours overnight. Unit economics write themselves."</div>
      <div class="io-cell input" style="border-right:1px solid var(--rule);"><b style="font-family:'Space Grotesk'; color:var(--ink); display:block; margin-bottom:6px;">Engineer voice</b>"Recipe Diff — tracks which ingredient swap actually changed a dish, using before/after user ratings as ground truth."</div>
      <div class="io-cell input"><b style="font-family:'Space Grotesk'; color:var(--ink); display:block; margin-bottom:6px;">Sci-fi voice</b>"Groveline — a fridge sensor that whispers what your vegetables are about to become if you don't cook them tonight."</div>
    </div>
  </div>

  <div class="panel" style="margin-top:8px;">
    <h4>Comparison notes</h4>
    <p style="margin:0; font-size:14.5px; color:var(--ink-soft);">The few-shot examples anchored structure across all three — every output kept the Name → Pitch → Who-it's-for shape. Persona wording alone was enough to shift vocabulary and risk-taking: the VC frame pulled toward market language, the engineer frame toward mechanisms, and the sci-fi frame toward sensory imagery, <b style="color:var(--ink);">even though the underlying task and category never changed.</b></p>
  </div>
</section>

<!-- ============ TASK 03 ============ -->
<section class="task reveal" id="task3">
  <div class="task-head">
    <span class="task-num">TASK 03</span>
    <h2 class="task-title">Prompting for Task Automation</h2>
    <span class="task-tag">bullet points → JSON</span>
  </div>
  <p class="task-intro">A prompt that turns loose meeting notes into structured JSON — built to handle varied input shapes and return the same schema every time.</p>

  <div class="panel">
    <h4>Final prompt</h4>
    <div class="prompt-block">Convert the meeting notes below into JSON. Use exactly this schema:
{
  "action_items": [{"task": string, "owner": string|null, "due": string|null}],
  "decisions": [string],
  "open_questions": [string]
}

Rules:
- If an owner or due date isn't stated, use null — never invent one.
- Output raw JSON only. No markdown fences, no commentary.

Notes:
<span class="amber">{{input}}</span></div>
  </div>

  <div class="io-example">
    <div class="io-head">Example 1</div>
    <div class="io-grid">
      <div class="io-cell input">- Sarah to send the Q3 deck by Friday<br>- We decided to push the launch to next month<br>- Still unsure who owns the vendor contract</div>
      <div class="io-cell"><pre>{
  "action_items": [
    {"task": "send the Q3 deck",
     "owner": "Sarah", "due": "Friday"}
  ],
  "decisions": [
    "push the launch to next month"
  ],
  "open_questions": [
    "who owns the vendor contract"
  ]
}</pre></div>
    </div>
  </div>

  <div class="io-example">
    <div class="io-head">Example 2</div>
    <div class="io-grid">
      <div class="io-cell input">- Team agreed to switch to weekly standups<br>- Someone needs to update the onboarding doc, no owner assigned yet<br>- Budget question still open</div>
      <div class="io-cell"><pre>{
  "action_items": [
    {"task": "update the onboarding doc",
     "owner": null, "due": null}
  ],
  "decisions": [
    "switch to weekly standups"
  ],
  "open_questions": [
    "budget question"
  ]
}</pre></div>
    </div>
  </div>

  <div class="io-example">
    <div class="io-head">Example 3 — no action items present</div>
    <div class="io-grid">
      <div class="io-cell input">- Reviewed last quarter's numbers, no changes needed<br>- Confirmed the new hire starts Monday<br>- Debated whether to sunset the legacy API — no consensus</div>
      <div class="io-cell"><pre>{
  "action_items": [],
  "decisions": [
    "new hire starts Monday"
  ],
  "open_questions": [
    "whether to sunset the legacy API"
  ]
}</pre></div>
    </div>
  </div>

  <div class="reflect">
    <b>Reflection on iteration</b> — the first draft asked the model to "summarize the notes as JSON" with no schema, which produced a different key structure almost every run. Adding the explicit schema fixed shape consistency, but the model still wrapped output in <span class="mono">```json</span> fences about a third of the time — fine for a person reading it, but it broke a downstream parser expecting raw JSON. Adding the line "Output raw JSON only. No markdown fences, no commentary" as its own rule, rather than folding it into the schema description, resolved it consistently across every re-run after that.
  </div>
</section>

<!-- ============ TASK 04 ============ -->
<section class="task reveal" id="task4">
  <div class="task-head">
    <span class="task-num">TASK 04</span>
    <h2 class="task-title">Simulating an Assistant</h2>
    <span class="task-tag">persona · chained turns</span>
  </div>
  <p class="task-intro">A persona-driven mock interview coach, built as a structured turn sequence rather than a single prompt — each turn depends on what the candidate said in the last one.</p>

  <div class="panel">
    <h4>How it flows</h4>
    <div class="flow-steps">
      <div class="flow-step"><span class="flow-idx">01</span><div class="flow-body"><b>System / persona turn</b><span>Sets the bot as a calm, encouraging interview coach for a specific role (e.g. "junior product manager"), asks one question at a time, and never reveals feedback mid-answer.</span></div></div>
      <div class="flow-step"><span class="flow-idx">02</span><div class="flow-body"><b>Question turn</b><span>Bot asks a single behavioral question drawn from a fixed bank, waits for the full answer before responding.</span></div></div>
      <div class="flow-step"><span class="flow-idx">03</span><div class="flow-body"><b>Follow-up turn</b><span>Bot asks exactly one clarifying follow-up, targeting whichever part of the STAR structure (Situation, Task, Action, Result) the candidate skipped.</span></div></div>
      <div class="flow-step"><span class="flow-idx">04</span><div class="flow-body"><b>Feedback turn</b><span>Bot scores the answer against a fixed 3-point rubric (structure, specificity, outcome) and gives one concrete thing to improve — never more than one, to keep feedback usable.</span></div></div>
    </div>
  </div>

  <div class="panel">
    <h4>Sample conversation log</h4>
    <div class="chat-log">
      <div class="bubble bot"><span class="who">coach</span>Tell me about a time you had to convince a teammate to change their approach.</div>
      <div class="bubble user"><span class="who">candidate</span>I noticed our onboarding flow had too many steps, so I pushed for cutting it down and we did.</div>
      <div class="bubble bot"><span class="who">coach</span>What did you actually say to get the team on board — and what changed once it shipped?</div>
      <div class="bubble user"><span class="who">candidate</span>I showed drop-off data in a team meeting and proposed removing two steps. Sign-ups went up 14% after we shipped it.</div>
      <div class="bubble bot"><span class="who">coach</span><b style="font-weight:600;">Score: 3/3 structure, 2/3 specificity, 3/3 outcome.</b> Strong close with the 14% number — next time, name the two steps you cut so the "action" is as concrete as the result.</div>
    </div>
  </div>

  <div class="reflect">
    <b>Improvements made</b> — the first version let the bot ask two or three follow-ups in a row before scoring, which made the conversation feel like an interrogation rather than coaching. Capping follow-ups to exactly one, and moving the rubric into its own fixed turn instead of blending it into conversation, made responses noticeably more consistent — scores stopped drifting between generous and harsh across different candidate answers once the rubric criteria were spelled out as fixed categories rather than left to the model's judgment each time.
  </div>
</section>

<footer>
  <p>SkillCraft Technology — Prompt Engineering Internship · Tasks 01–04</p>
</footer>

<script>
  const els = document.querySelectorAll('.reveal');
  const io = new IntersectionObserver((entries)=>{
    entries.forEach(e=>{ if(e.isIntersecting){ e.target.classList.add('in'); io.unobserve(e.target);} });
  }, {threshold:0.08});
  els.forEach(el=>io.observe(el));
</script>

</body>
</html>