<!doctype html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Irregular Verbs — Complete Training</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
    background: linear-gradient(160deg, #eef2ff 0%, #f8fafc 60%, #eef2ff 100%);
    color: #0f172a;
    min-height: 100vh;
    line-height: 1.55;
  }
  .wrap { max-width: 960px; margin: 0 auto; padding: 20px 16px 90px; }

  /* ---------- header ---------- */
  header.top { margin-bottom: 6px; }
  .brand { font-size: 1.35rem; font-weight: 800; letter-spacing: .3px; }
  .brand .accent { color: #4f46e5; }
  .lesson { color: #64748b; font-size: .92rem; margin-top: 2px; }
  .bar { display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap; margin-top: 14px; }
  #dots { display: flex; gap: 6px; flex-wrap: wrap; }
  .dot {
    border: 1px solid #c7d2fe; background: #ffffff; color: #475569;
    font-size: .78rem; padding: 5px 11px; border-radius: 999px; cursor: pointer;
    transition: all .15s;
  }
  .dot:hover { border-color: #4f46e5; color: #4338ca; }
  .dot.active { background: #4f46e5; color: #ffffff; font-weight: 700; border-color: #4f46e5; }
  .dot.done { border-color: #16a34a; color: #15803d; }
  .dot.done.active { background: #4f46e5; color: #ffffff; }
  .score-pill {
    background: #ffffff; border: 1px solid #c7d2fe; border-radius: 999px;
    padding: 5px 14px; font-weight: 700; font-size: .9rem; white-space: nowrap;
  }
  .score-pill span { color: #4f46e5; }

  /* ---------- slides ---------- */
  .slide { display: none; animation: fade .35s ease; }
  .slide.active { display: block; }
  @keyframes fade { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: none; } }
  .kicker {
    display: inline-block; font-size: .72rem; font-weight: 800; letter-spacing: 1.5px;
    color: #b45309; text-transform: uppercase; margin-bottom: 6px;
  }
  h1 { font-size: 1.7rem; line-height: 1.25; margin-bottom: 10px; }
  h2 { font-size: 1.3rem; margin-bottom: 8px; }
  p.lead { color: #475569; margin-bottom: 14px; }
  .card {
    background: #ffffff; border: 1px solid #e2e8f0; border-radius: 16px;
    padding: 18px 20px; margin-top: 14px; box-shadow: 0 1px 3px rgba(15,23,42,.05);
  }

  /* ---------- cover ---------- */
  .goal-box {
    border-left: 4px solid #4f46e5; padding: 12px 16px; background: #eef2ff;
    border-radius: 0 12px 12px 0; margin: 14px 0;
  }
  .steps { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 10px; margin-top: 14px; }
  .step { background: #ffffff; border: 1px solid #e2e8f0; border-radius: 12px; padding: 12px; text-align: center; }
  .step .n { display: inline-block; width: 26px; height: 26px; border-radius: 50%; background: #4f46e5; color: #ffffff; font-weight: 800; line-height: 26px; margin-bottom: 6px; }
  .step .t { font-size: .85rem; font-weight: 700; }
  .step .d { font-size: .75rem; color: #64748b; }

  /* ---------- reference tables ---------- */
  .ref-tools { display: flex; gap: 10px; flex-wrap: wrap; align-items: center; margin-top: 14px; }
  .refgrid { display: grid; grid-template-columns: repeat(auto-fit, minmax(400px, 1fr)); gap: 14px; margin-top: 14px; }
  @media (max-width: 880px) { .refgrid { grid-template-columns: 1fr; } }
  .refcard { background: #ffffff; border: 1px solid #e2e8f0; border-radius: 14px; padding: 16px; box-shadow: 0 1px 3px rgba(15,23,42,.05); }
  .refcard h3 { font-size: 1.05rem; color: #4338ca; }
  .refcard .rdesc { font-size: .82rem; color: #64748b; margin-bottom: 8px; }
  table.vtable { width: 100%; border-collapse: collapse; font-size: .88rem; }
  table.vtable th {
    background: #eef2ff; color: #3730a3; text-align: left; font-size: .75rem;
    letter-spacing: .5px; text-transform: uppercase; padding: 6px 8px; border: 1px solid #e2e8f0;
  }
  table.vtable td { padding: 4px 8px; border: 1px solid #e2e8f0; }
  table.vtable td.de { color: #64748b; font-size: .82rem; }
  table.vtable td.h { transition: all .15s; }
  #refContainer.hidecells td.h { background: #1e293b; color: transparent; cursor: pointer; border-radius: 4px; }
  #refContainer.hidecells td.h:hover { background: #4f46e5; }
  #refContainer.hidecells td.h.revealed { background: #fef9c3; color: #b45309; font-weight: 700; }
  .note { font-size: .75rem; color: #b45309; }

  /* ---------- exercises ---------- */
  .bank { display: flex; gap: 8px; flex-wrap: wrap; margin: 12px 0 18px; }
  .word {
    background: #eef2ff; color: #3730a3; border: 1px solid #c7d2fe; border-radius: 999px;
    padding: 7px 16px; font-size: .95rem; font-weight: 700; cursor: pointer; transition: all .15s;
  }
  .word:hover { border-color: #4f46e5; }
  .word.used { opacity: .3; pointer-events: none; }
  .gap-sent { font-size: 1rem; margin: 14px 0 3px; }
  .gap-sent .num { display: inline-flex; width: 22px; height: 22px; border-radius: 50%; background: #e2e8f0; color: #475569; font-size: .75rem; font-weight: 700; align-items: center; justify-content: center; margin-right: 8px; }
  .blank {
    display: inline-block; min-width: 110px; text-align: center; padding: 1px 10px;
    border-bottom: 3px dashed #94a3b8; cursor: pointer; color: #b45309; font-weight: 700;
  }
  .blank:hover { border-color: #d97706; }
  .blank.active { border-color: #d97706; background: #fef3c7; border-radius: 6px 6px 0 0; }
  .blank.ok { color: #15803d; border-color: #16a34a; background: #f0fdf4; border-radius: 6px 6px 0 0; }
  .blank.ko { color: #b91c1c; border-color: #dc2626; background: #fef2f2; border-radius: 6px 6px 0 0; }
  .hint { font-size: .8rem; color: #64748b; margin: 0 0 6px 30px; }
  .fb { border-radius: 12px; padding: 12px 16px; margin-top: 14px; font-size: .95rem; display: none; }
  .fb.show { display: block; animation: fade .25s; }
  .fb.good { background: #f0fdf4; border: 1px solid #16a34a; }
  .fb.bad { background: #fef2f2; border: 1px solid #dc2626; }
  .btn {
    background: #4f46e5; color: #ffffff; border: none; border-radius: 999px;
    padding: 10px 20px; font-size: .95rem; font-weight: 800; cursor: pointer; transition: all .15s;
  }
  .btn:hover { background: #4338ca; }
  .btn.ghost { background: transparent; color: #334155; border: 1px solid #c7d2fe; }
  .btn.ghost:hover { border-color: #4f46e5; color: #4338ca; background: transparent; }
  .btn.small { padding: 7px 14px; font-size: .82rem; }
  .btn:disabled { opacity: .4; cursor: default; }
  .qfb, .sel-fb { font-size: .88rem; margin-top: 8px; display: none; }
  .qfb.good, .sel-fb.good { display: block; color: #15803d; }
  .qfb.bad, .sel-fb.bad { display: block; color: #b91c1c; }
  .done-badge { display: inline-block; background: #f0fdf4; border: 1px solid #16a34a; color: #15803d; font-size: .78rem; border-radius: 999px; padding: 3px 10px; margin-top: 10px; }

  /* ---------- quiz ---------- */
  .qopt {
    display: inline-block; background: #ffffff; border: 2px solid #c7d2fe; color: #0f172a;
    border-radius: 999px; padding: 8px 22px; font-size: .98rem; font-weight: 700; cursor: pointer; transition: all .15s;
    margin: 4px 6px 0 0;
  }
  .qopt:hover { border-color: #4f46e5; background: #eef2ff; }
  .qopt.ok { border-color: #16a34a; background: #f0fdf4; color: #15803d; pointer-events: none; }
  .qopt.wrong { border-color: #dc2626; background: #fef2f2; color: #b91c1c; opacity: .55; pointer-events: none; }
  .qopt.locked { pointer-events: none; opacity: .5; }
  .qverb { font-weight: 800; color: #4338ca; }

  /* ---------- two forms ---------- */
  .formcard { padding: 14px 16px; }
  .fnum { display: inline-flex; width: 24px; height: 24px; border-radius: 50%; background: #e2e8f0; color: #475569; font-size: .78rem; font-weight: 700; align-items: center; justify-content: center; }
  .fverb { font-weight: 800; font-size: 1.05rem; color: #4338ca; }
  .fde { color: #64748b; font-size: .85rem; margin-left: 6px; }
  .fstatus { font-size: .95rem; }
  .fprompt { font-size: .95rem; margin-top: 6px; }
  .formtiles { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px; }
  .tile {
    background: #eef2ff; border: 1px solid #c7d2fe; color: #312e81; border-radius: 10px;
    padding: 8px 16px; font-size: .95rem; font-weight: 700; cursor: pointer; transition: all .15s;
  }
  .tile:hover { border-color: #4f46e5; }
  .tile.ok { border-color: #16a34a; background: #f0fdf4; color: #15803d; pointer-events: none; }
  .tile.wrong { border-color: #dc2626; background: #fef2f2; color: #b91c1c; opacity: .55; pointer-events: none; }
  .tile.locked { pointer-events: none; opacity: .5; }

  /* ---------- role play ---------- */
  .chat { display: flex; flex-direction: column; gap: 10px; margin-top: 14px; }
  .bubble { max-width: 82%; padding: 11px 15px; border-radius: 16px; font-size: .97rem; }
  .bubble.client { align-self: flex-start; background: #e2e8f0; color: #0f172a; border-bottom-left-radius: 4px; }
  .bubble.client b { color: #1d4ed8; }
  .bubble.trainer { align-self: flex-end; background: #e0e7ff; border: 1px solid #a5b4fc; color: #0f172a; border-bottom-right-radius: 4px; }
  .bubble.trainer b { color: #3730a3; }
  .opts { display: flex; flex-direction: column; gap: 9px; margin-top: 16px; }
  .opt {
    text-align: left; background: #ffffff; color: #0f172a; border: 1px solid #c7d2fe;
    border-radius: 12px; padding: 12px 16px; font-size: .95rem; cursor: pointer; transition: all .15s;
  }
  .opt:hover { border-color: #4f46e5; background: #eef2ff; }
  .opt.wrong { border-color: #dc2626; background: #fef2f2; opacity: .5; pointer-events: none; }
  .typing { color: #64748b; font-style: italic; font-size: .85rem; align-self: flex-start; }
  .rolehint { font-size: .85rem; color: #64748b; margin-top: 8px; display: none; }

  /* ---------- final ---------- */
  .finalbox { border: 1px solid #16a34a; background: #f0fdf4; border-radius: 16px; padding: 20px; margin-top: 16px; }
  .results { display: grid; grid-template-columns: repeat(auto-fit, minmax(130px,1fr)); gap: 10px; margin: 14px 0; }
  .res { background: #ffffff; border: 1px solid #e2e8f0; border-radius: 12px; padding: 12px; text-align: center; }
  .res .v { font-size: 1.25rem; font-weight: 800; color: #4f46e5; }
  .res .l { font-size: .75rem; color: #64748b; }

  /* ---------- footer ---------- */
  footer.nav {
    position: fixed; left: 0; right: 0; bottom: 0; background: rgba(238,242,255,.95);
    border-top: 1px solid #e2e8f0;
    display: flex; justify-content: center; padding: 12px 16px;
  }
  footer.nav .inner { display: flex; gap: 12px; align-items: center; max-width: 960px; width: 100%; justify-content: space-between; }
  .pageinfo { color: #64748b; font-size: .85rem; }
</style>
</head>
<body>
<div class="wrap">

  <header class="top">
    <div class="brand">⏰ Time to <span class="accent">Study</span> — Irregular Verbs</div>
    <div class="lesson">All the verbs from your 4 sheets · 8 groups · ~93 verbs · B1</div>
    <div class="bar">
      <nav id="dots"></nav>
      <div class="score-pill">🏆 <span id="scoreTotal">0</span>/56 points</div>
    </div>
  </header>

  <!-- ============ SLIDE 0 · WELCOME ============ -->
  <section class="slide" id="s0">
    <span class="kicker">Welcome! 📚</span>
    <h1>Irregular verbs: from the table to real conversation</h1>
    <p class="lead">All the irregular verbs from your four sheets — organised exactly like in class: <b>Same</b>, <b>D</b>, <b>Past participle -n</b>, <b>O-A-O / U-A-U</b>, <b>I-A-U</b>, <b>Vowel change</b>, <b>T</b> and <b>-ought / -aught</b>.</p>

    <div class="goal-box">
      <b>🎯 Today's goal:</b> know the three forms of every verb on your sheets — and USE them in a real conversation about last weekend.
      <div class="it">🇩🇪 Ziel: alle drei Formen von jedem Verb kennen — und sie in einem echten Gespräch über das letzte Wochenende benutzen.</div>
    </div>

    <div class="steps">
      <div class="step"><div class="n">1</div><div class="t">Verb groups</div><div class="d">all 8 groups + test mode</div></div>
      <div class="step"><div class="n">2</div><div class="t">Quick quiz</div><div class="d">12 past forms</div></div>
      <div class="step"><div class="n">3</div><div class="t">Fill the gaps</div><div class="d">8 sentences</div></div>
      <div class="step"><div class="n">4</div><div class="t">Past + Participle</div><div class="d">10 verbs, both forms</div></div>
      <div class="step"><div class="n">5</div><div class="t">Story time</div><div class="d">Lena's Saturday</div></div>
      <div class="step"><div class="n">6</div><div class="t">Role play 🎭</div><div class="d">talk to Jonas</div></div>
    </div>

    <div class="card">
      💡 <b>How it works:</b> everything is clickable — and say every verb and sentence <b>out loud</b>. Say the three forms like a rhythm: <i>go – went – gone. sing – sang – sung.</i> 🎵
    </div>
  </section>

  <!-- ============ SLIDE 1 · REFERENCE ============ -->
  <section class="slide" id="s1">
    <span class="kicker">Slide 1 · Your verb groups</span>
    <h2>All the verbs — with test mode 🙈</h2>
    <p class="lead">First, look through your groups. Then switch on <b>Test mode</b>: the past forms disappear — click a dark cell to check if you knew it!</p>

    <div class="ref-tools">
      <button class="btn ghost" id="refToggle">🙈 Test mode: hide the past forms</button>
      <div class="it">🇩🇪 Bedeutungen wie auf deinem Blatt.</div>
    </div>

    <div id="refContainer"></div>
    <div class="done-badge" id="refDone" style="display:none;">👀 Good — you tested yourself on the verb groups!</div>
  </section>

  <!-- ============ SLIDE 2 · QUIZ ============ -->
  <section class="slide" id="s2">
    <span class="kicker">Slide 2 · Exercise 1</span>
    <h2>Quick quiz: the past simple 🎯</h2>
    <p class="lead">What is the <b>past simple</b> of each verb? Click the right form. One try = one point!</p>

    <div id="quizList"></div>
    <div style="margin-top:14px;">
      <button class="btn ghost" id="quizReset">↻ Reset quiz</button>
    </div>
    <div class="done-badge" id="quizDone" style="display:none;">🏆 Quiz complete — strong start!</div>
  </section>

  <!-- ============ SLIDE 3 · GAP FILL 1 ============ -->
  <section class="slide" id="s3">
    <span class="kicker">Slide 3 · Exercise 2</span>
    <h2>Fill the gaps ✏️</h2>
    <p class="lead">Click a gap, then click the right past form from the bank. These sentences come from your sheets!</p>

    <div class="bank" id="g1Bank"></div>
    <div id="g1Sents"></div>
    <div style="display:flex; gap:10px; flex-wrap:wrap; margin-top:16px;">
      <button class="btn" id="g1Check">Check answers ✓</button>
      <button class="btn ghost" id="g1Reset">↻ Reset</button>
    </div>
    <div class="fb" id="g1Fb"></div>
    <div class="done-badge" id="g1Done" style="display:none;">✅ Exercise complete!</div>
  </section>

  <!-- ============ SLIDE 4 · TWO FORMS ============ -->
  <section class="slide" id="s4">
    <span class="kicker">Slide 4 · Exercise 3</span>
    <h2>Past simple + past participle ⚡</h2>
    <p class="lead">The hard part! For each verb, click <b>1️⃣ the past simple</b> and then <b>2️⃣ the past participle</b> from the tiles. Watch out — some tiles are traps!</p>

    <div id="formsList"></div>
    <div style="margin-top:14px;">
      <button class="btn ghost" id="formsReset">↻ Reset</button>
    </div>
    <div class="done-badge" id="formsDone" style="display:none;">🏆 All 10 verbs — past AND participle! Excellent!</div>
  </section>

  <!-- ============ SLIDE 5 · STORY ============ -->
  <section class="slide" id="s5">
    <span class="kicker">Slide 5 · Exercise 4</span>
    <h2>Story time: Lena's Saturday 📖</h2>
    <p class="lead">Read the story and fill the gaps with the right past form. The German verb is there to help you. <span class="it">🇩🇪 Das deutsche Verb hilft dir.</span></p>

    <div class="bank" id="g2Bank"></div>
    <div id="g2Sents"></div>
    <div style="display:flex; gap:10px; flex-wrap:wrap; margin-top:16px;">
      <button class="btn" id="g2Check">Check answers ✓</button>
      <button class="btn ghost" id="g2Reset">↻ Reset</button>
    </div>
    <div class="fb" id="g2Fb"></div>
    <div class="done-badge" id="g2Done" style="display:none;">✅ Story complete — perfect past tense!</div>
  </section>

  <!-- ============ SLIDE 6 · ROLE PLAY ============ -->
  <section class="slide" id="s6">
    <span class="kicker">Slide 6 · Role play — the real thing 🎭</span>
    <h2>Talking to Jonas about the weekend</h2>
    <p class="lead">Jonas is your friend from Basel. He wants to know about your weekend. Choose the best answer — every good answer uses an irregular verb!
      <span class="it">🇩🇪 Jonas will von deinem Wochenende wissen. Wähle die beste Antwort!</span></p>

    <div class="chat" id="chat"></div>
    <div class="opts" id="opts"></div>
    <button class="btn ghost small" id="roleHintBtn" style="margin-top:12px;">💡 Need a hint?</button>
    <div class="rolehint" id="roleHint"></div>
    <div class="fb" id="roleFb"></div>

    <div class="finalbox" id="finalBox" style="display:none;">
      <h3>🎉 Congratulations!</h3>
      <p>You just talked about your whole weekend in past tense — with irregular verbs like <b>woke up, went, swam, bought, ate, read, spoke, met</b>. That's exactly what you need for the test… and for real life!</p>
      <div class="results" id="finalResults"></div>
      <p style="margin-top:10px;"><b>Next step:</b> in our next lesson we do this conversation <b>live</b> — and then we practise with YOUR real weekends and stories. 🚀</p>
      <button class="btn small" id="roleReplay" style="margin-top:12px;">↻ Talk to Jonas again</button>
    </div>
  </section>

  <footer class="nav">
    <div class="inner">
      <button class="btn ghost" id="prevBtn">← Back</button>
      <div class="pageinfo" id="pageInfo"></div>
      <button class="btn" id="nextBtn">Next →</button>
    </div>
  </footer>
</div>

<script>
/* ================= VERB DATA (all 93 from the sheets) ================= */
var VERBS = [
  /* SAME */
  { i:"bet", p:"bet", pp:"bet", g:"wetten", grp:"same" },
  { i:"burst", p:"burst", pp:"burst", g:"platzen, bersten", grp:"same" },
  { i:"cost", p:"cost", pp:"cost", g:"kosten", grp:"same" },
  { i:"cut", p:"cut", pp:"cut", g:"schneiden", grp:"same" },
  { i:"hit", p:"hit", pp:"hit", g:"schlagen", grp:"same" },
  { i:"hurt", p:"hurt", pp:"hurt", g:"verletzen", grp:"same" },
  { i:"let", p:"let", pp:"let", g:"(zu-)lassen", grp:"same" },
  { i:"put", p:"put", pp:"put", g:"stellen", grp:"same" },
  { i:"quit", p:"quit", pp:"quit", g:"beenden, aufgeben", grp:"same" },
  { i:"set", p:"set", pp:"set", g:"setzen", grp:"same" },
  { i:"shut", p:"shut", pp:"shut", g:"zumachen", grp:"same" },
  { i:"spread", p:"spread", pp:"spread", g:"ausbreiten", grp:"same" },
  { i:"read", p:"read", pp:"read", g:"lesen", note:"pronounced like 'red'! 🗣️", grp:"same" },
  /* D */
  { i:"feed", p:"fed", pp:"fed", g:"füttern", grp:"d" },
  { i:"find", p:"found", pp:"found", g:"finden", grp:"d" },
  { i:"have", p:"had", pp:"had", g:"haben", grp:"d" },
  { i:"hear", p:"heard", pp:"heard", g:"hören", grp:"d" },
  { i:"hold", p:"held", pp:"held", g:"halten", grp:"d" },
  { i:"lay", p:"laid", pp:"laid", g:"legen", grp:"d" },
  { i:"make", p:"made", pp:"made", g:"machen", grp:"d" },
  { i:"pay", p:"paid", pp:"paid", g:"zahlen", grp:"d" },
  { i:"say", p:"said", pp:"said", g:"sagen", grp:"d" },
  { i:"slide", p:"slid", pp:"slid", g:"rutschen", grp:"d" },
  { i:"sell", p:"sold", pp:"sold", g:"verkaufen", grp:"d" },
  { i:"tell", p:"told", pp:"told", g:"erzählen", grp:"d" },
  /* PAST PARTICIPLE -N */
  { i:"be", p:"was / were", pp:"been", g:"sein", grp:"n" },
  { i:"beat", p:"beat", pp:"beaten", g:"schlagen, besiegen", grp:"n" },
  { i:"bite", p:"bit", pp:"bitten", g:"beissen", grp:"n" },
  { i:"blow", p:"blew", pp:"blown", g:"blasen", grp:"n" },
  { i:"break", p:"broke", pp:"broken", g:"brechen", grp:"n" },
  { i:"choose", p:"chose", pp:"chosen", g:"wählen", grp:"n" },
  { i:"do", p:"did", pp:"done", g:"tun", grp:"n" },
  { i:"draw", p:"drew", pp:"drawn", g:"zeichnen", grp:"n" },
  { i:"drive", p:"drove", pp:"driven", g:"fahren, lenken", grp:"n" },
  { i:"eat", p:"ate", pp:"eaten", g:"essen", grp:"n" },
  { i:"fall", p:"fell", pp:"fallen", g:"fallen", grp:"n" },
  { i:"fly", p:"flew", pp:"flown", g:"fliegen", grp:"n" },
  { i:"freeze", p:"froze", pp:"frozen", g:"frieren", grp:"n" },
  { i:"forget", p:"forgot", pp:"forgotten", g:"vergessen", grp:"n" },
  { i:"give", p:"gave", pp:"given", g:"geben", grp:"n" },
  { i:"go", p:"went", pp:"gone", g:"gehen", grp:"n" },
  { i:"grow", p:"grew", pp:"grown", g:"wachsen", grp:"n" },
  { i:"hide", p:"hid", pp:"hidden", g:"verstecken", grp:"n" },
  { i:"know", p:"knew", pp:"known", g:"wissen", grp:"n" },
  { i:"lie", p:"lay", pp:"lain", g:"liegen", grp:"n" },
  { i:"ride", p:"rode", pp:"ridden", g:"reiten, fahren", grp:"n" },
  { i:"rise", p:"rose", pp:"risen", g:"aufsteigen", grp:"n" },
  { i:"see", p:"saw", pp:"seen", g:"sehen", grp:"n" },
  { i:"shake", p:"shook", pp:"shaken", g:"schütteln", grp:"n" },
  { i:"show", p:"showed", pp:"shown", g:"zeigen", grp:"n" },
  { i:"speak", p:"spoke", pp:"spoken", g:"sprechen", grp:"n" },
  { i:"steal", p:"stole", pp:"stolen", g:"stehlen", grp:"n" },
  { i:"take", p:"took", pp:"taken", g:"nehmen, (überholen)", grp:"n" },
  { i:"throw", p:"threw", pp:"thrown", g:"werfen", grp:"n" },
  { i:"wear", p:"wore", pp:"worn", g:"anziehen", grp:"n" },
  { i:"write", p:"wrote", pp:"written", g:"schreiben", grp:"n" },
  { i:"wake up", p:"woke up", pp:"woken up", g:"aufwachen", grp:"n" },
  /* O-A-O / U-A-U */
  { i:"come", p:"came", pp:"come", g:"kommen", grp:"oao" },
  { i:"become", p:"became", pp:"become", g:"werden", grp:"oao" },
  { i:"run", p:"ran", pp:"run", g:"rennen", grp:"oao" },
  /* I-A-U */
  { i:"begin", p:"began", pp:"begun", g:"beginnen", grp:"iau" },
  { i:"drink", p:"drank", pp:"drunk", g:"trinken", grp:"iau" },
  { i:"ring", p:"rang", pp:"rung", g:"läuten", grp:"iau" },
  { i:"sing", p:"sang", pp:"sung", g:"singen", grp:"iau" },
  { i:"sink", p:"sank", pp:"sunk", g:"sinken", grp:"iau" },
  { i:"swim", p:"swam", pp:"swum", g:"schwimmen", grp:"iau" },
  /* VOWEL CHANGE */
  { i:"dig", p:"dug", pp:"dug", g:"graben", grp:"vow" },
  { i:"hang", p:"hung", pp:"hung", g:"hängen", grp:"vow" },
  { i:"shine", p:"shone", pp:"shone", g:"scheinen", grp:"vow" },
  { i:"win", p:"won", pp:"won", g:"gewinnen", grp:"vow" },
  /* T */
  { i:"bend", p:"bent", pp:"bent", g:"biegen, bücken", grp:"t" },
  { i:"build", p:"built", pp:"built", g:"bauen", grp:"t" },
  { i:"deal", p:"dealt", pp:"dealt", g:"handeln", grp:"t" },
  { i:"feel", p:"felt", pp:"felt", g:"fühlen", grp:"t" },
  { i:"get", p:"got", pp:"got", g:"bekommen, ankommen", grp:"t" },
  { i:"keep", p:"kept", pp:"kept", g:"behalten", grp:"t" },
  { i:"leave", p:"left", pp:"left", g:"verlassen", grp:"t" },
  { i:"lend", p:"lent", pp:"lent", g:"ausleihen", grp:"t" },
  { i:"light", p:"lit", pp:"lit", g:"anzünden", grp:"t" },
  { i:"lose", p:"lost", pp:"lost", g:"verlieren", grp:"t" },
  { i:"mean", p:"meant", pp:"meant", g:"bedeuten, meinen", grp:"t" },
  { i:"meet", p:"met", pp:"met", g:"treffen", grp:"t" },
  { i:"send", p:"sent", pp:"sent", g:"senden", grp:"t" },
  { i:"shoot", p:"shot", pp:"shot", g:"schiessen", grp:"t" },
  { i:"sit", p:"sat", pp:"sat", g:"sitzen", grp:"t" },
  { i:"sleep", p:"slept", pp:"slept", g:"schlafen", grp:"t" },
  { i:"spend", p:"spent", pp:"spent", g:"verbringen, ausgeben", grp:"t" },
  /* -OUGHT / -AUGHT */
  { i:"bring", p:"brought", pp:"brought", g:"bringen", grp:"ought" },
  { i:"buy", p:"bought", pp:"bought", g:"kaufen", grp:"ought" },
  { i:"catch", p:"caught", pp:"caught", g:"fangen", grp:"ought" },
  { i:"fight", p:"fought", pp:"fought", g:"kämpfen", grp:"ought" },
  { i:"teach", p:"taught", pp:"taught", g:"unterrichten, lehren", grp:"ought" },
  { i:"think", p:"thought", pp:"thought", g:"denken", grp:"ought" }
];

var GROUP_META = [
  { id: "same", title: "🏠 Same — no change", desc: "bet–bet–bet, cut–cut–cut … (read: pronounced like 'red'!)" },
  { id: "d", title: "🅳 D group", desc: "fed, found, had, made, paid, told …" },
  { id: "n", title: "🔻 Past participle -n", desc: "the biggest group: eaten, written, driven, known …" },
  { id: "oao", title: "🔄 O–A–O / U–A–U", desc: "come–came–come, run–ran–run" },
  { id: "iau", title: "🎵 I–A–U", desc: "begin–began–begun, sing–sang–sung, swim–swam–swum" },
  { id: "vow", title: "🔁 Vowel change", desc: "dig–dug–dug, win–won–won" },
  { id: "t", title: "🅃 T group", desc: "felt, kept, left, met, slept, spent …" },
  { id: "ought", title: "🕸️ -OUGHT / -AUGHT", desc: "bring–brought, buy–bought, catch–caught, teach–taught" }
];

/* ================= EXERCISE DATA ================= */
var QUIZ = ["bet","find","make","see","take","sing","dig","feel","buy","leave","run","tell"];

var GAP1 = [
  { pre: "I almost ", post: " off my bike.", ans: "fell" },
  { pre: "She ", post: " out the candles on her birthday cake.", ans: "blew" },
  { pre: "The gangster ", post: " my mobile phone at the festival.", ans: "stole" },
  { pre: "We ", post: " our jackets on the hook.", ans: "hung" },
  { pre: "The butcher ", post: " with meat.", ans: "dealt" },
  { pre: "I ", post: " the bill with my credit card.", ans: "paid" },
  { pre: "She ", post: " a beautiful song.", ans: "sang" },
  { pre: "He ", post: " the candles with a match.", ans: "lit" }
];

var FORMS = [
  { i: "eat", g: "essen", p: "ate", pp: "eaten", wrong: ["eated", "ated", "eatten", "eat"] },
  { i: "write", g: "schreiben", p: "wrote", pp: "written", wrong: ["writed", "wroted", "writtened", "writing"] },
  { i: "swim", g: "schwimmen", p: "swam", pp: "swum", wrong: ["swimmed", "swummed", "swime", "swaming"] },
  { i: "break", g: "brechen", p: "broke", pp: "broken", wrong: ["breaked", "broked", "brokedown", "breaking"] },
  { i: "fly", g: "fliegen", p: "flew", pp: "flown", wrong: ["flyed", "flowned", "flowned", "flying"] },
  { i: "spend", g: "verbringen", p: "spent", pp: "spent", wrong: ["spended", "spendid", "spendt", "spending"] },
  { i: "win", g: "gewinnen", p: "won", pp: "won", wrong: ["winned", "wined", "woned", "winning"] },
  { i: "choose", g: "wählen", p: "chose", pp: "chosen", wrong: ["choosed", "chosed", "chosening", "chusing"] },
  { i: "drink", g: "trinken", p: "drank", pp: "drunk", wrong: ["drinked", "drunked", "drunking", "drinks"] },
  { i: "teach", g: "lehren", p: "taught", pp: "taught", wrong: ["teached", "teacht", "taughted", "teaching"] }
];

var GAP2 = [
  { pre: "Last Saturday, Lena ", post: " up at 9 o'clock.", ans: "woke up", hint: "🇩🇪 aufwachen" },
  { pre: "She ", post: " a big breakfast.", ans: "had", hint: "🇩🇪 haben" },
  { pre: "Then she ", post: " to the lake with her friends.", ans: "drove", hint: "🇩🇪 fahren" },
  { pre: "They ", post: " in the lake — the water was cold!", ans: "swam", hint: "🇩🇪 schwimmen" },
  { pre: "In the afternoon, Lena ", post: " a film at the cinema.", ans: "saw", hint: "🇩🇪 sehen" },
  { pre: "She ", post: " popcorn and a drink.", ans: "bought", hint: "🇩🇪 kaufen" },
  { pre: "On the way home, she ", post: " her friend Jonas.", ans: "met", hint: "🇩🇪 treffen" },
  { pre: "They ", post: " about the film.", ans: "spoke", hint: "🇩🇪 sprechen" },
  { pre: "Lena ", post: " home at 11 pm.", ans: "came", hint: "🇩🇪 kommen" },
  { pre: "She was tired, but she ", post: " very well that night.", ans: "slept", hint: "🇩🇪 schlafen" }
];

var ROLE = [
  { speaker: "Jonas", client: "Hi! How was your weekend?",
    hint: "💡 Answer in the PAST tense — the weekend is over!",
    options: [
      { t: "It was great, thanks! I did a lot of cool things.", ok: true,
        fb: "Perfect start — past tense, positive and natural! 💪" },
      { t: "It was boring. I sleeped all day.", ok: false,
        fb: "'sleeped' doesn't exist: sleep → slept! 🇩🇪 sleep → slept, niemals 'sleeped'. And tell Jonas the good things too!" },
      { t: "I am fine, and you?", ok: false,
        fb: "Jonas asked about your WEEKEND — that's the past. Answer in past tense! 🇩🇪 antworte in der Vergangenheit!" }
    ] },
  { speaker: "Jonas", client: "Nice! What did you do on Saturday?",
    hint: "💡 Two irregular verbs: wake up → ? and go → ?",
    options: [
      { t: "I woke up late, then I went to the lake with my friends.", ok: true,
        fb: "Excellent: wake → woke, go → went. Two irregular verbs in one sentence! 💪" },
      { t: "I goed to the lake with my friends.", ok: false,
        fb: "Almost! go → went — never 'goed'. 🇩🇪 go → went!" },
      { t: "I wake up late and go to the lake.", ok: false,
        fb: "That's the PRESENT! The weekend is over: woke up, went. 🇩🇪 Vergangenheit!" }
    ] },
  { speaker: "Jonas", client: "The lake! Did you swim?",
    hint: "💡 swim → ? (I–A–U group!)",
    options: [
      { t: "Yes, we swam for two hours! The water was freezing.", ok: true,
        fb: "Perfect: swim → swam (I–A–U). And 'freezing' — very natural! 🥶" },
      { t: "Yes, we swimmed for two hours.", ok: false,
        fb: "🇩🇪 swim → swam, niemals 'swimmed'!" },
      { t: "No, I swim tomorrow.", ok: false,
        fb: "Jonas asks about Saturday — past tense: swam! 🇩🇪 Vergangenheit!" }
    ] },
  { speaker: "Jonas", client: "Did you eat something there?",
    hint: "💡 buy → ? and eat → ?",
    options: [
      { t: "Yes, we bought ice cream and I ate three scoops!", ok: true,
        fb: "Perfect: buy → bought, eat → ate. Irregular verbs are your friends now! 🍦" },
      { t: "Yes, I eated a big pizza.", ok: false,
        fb: "🇩🇪 eat → ate, niemals 'eated'!" },
      { t: "Yes, I buy ice cream every day.", ok: false,
        fb: "Present again! Jonas asks about Saturday: bought, ate. 🇩🇪 Vergangenheit!" }
    ] },
  { speaker: "Jonas", client: "And on Sunday? What did you do?",
    hint: "💡 Careful with 'read' — same spelling, different sound!",
    options: [
      { t: "I read a whole book and spoke with my grandma on the phone.", ok: true,
        fb: "Beautiful! read → read (pronounced 'red' 🗣️) and speak → spoke." },
      { t: "I readed a book all day.", ok: false,
        fb: "🇩🇪 read → read — same spelling, but pronounced like 'red'! Never 'readed'." },
      { t: "I don't did something.", ok: false,
        fb: "Careful: 'I didn't do anything.' do → did! 🇩🇪 do → did!" }
    ] },
  { speaker: "Jonas", client: "Sounds perfect! Let's do something together next weekend!",
    hint: "💡 meet → ? (T group!)",
    options: [
      { t: "Great idea! The last time we met was in June — that's too long ago!", ok: true,
        fb: "PERFECT ending! meet → met. Your irregular verbs are ready for the test! 🎉" },
      { t: "The last time we meet was in June.", ok: false,
        fb: "Almost! The meeting is in the past: we met. 🇩🇪 meet → met!" },
      { t: "No thanks, I stay at home always.", ok: false,
        fb: "Say yes to Jonas! 😄 And: last time we MET — past tense!" }
    ] }
];

/* ================= STATE ================= */
var MAX = { quiz: QUIZ.length, gap1: GAP1.length, forms: FORMS.length * 2, gap2: GAP2.length, role: ROLE.length };
var TOTAL = MAX.quiz + MAX.gap1 + MAX.forms + MAX.gap2 + MAX.role;
var score = { ref: null, quiz: null, gap1: null, forms: null, gap2: null, role: null };
var done = { ref: false, quiz: false, gap1: false, forms: false, gap2: false, role: false };
var current = 0;

function $(id) { return document.getElementById(id); }
function shuffled(arr) {
  var a = arr.slice();
  for (var i = a.length - 1; i > 0; i--) {
    var j = Math.floor(Math.random() * (i + 1));
    var tmp = a[i]; a[i] = a[j]; a[j] = tmp;
  }
  return a;
}

/* ================= NAVIGATION ================= */
var LABELS = ["👋 Welcome", "📚 Verb groups", "🎯 Quick quiz", "✏️ Fill the gaps", "⚡ Past + Participle", "📖 Story time", "🎭 Role play"];

function buildDots() {
  var nav = $("dots");
  LABELS.forEach(function (lab, i) {
    var b = document.createElement("button");
    b.className = "dot"; b.textContent = lab; b.onclick = function () { go(i); };
    nav.appendChild(b);
  });
}
function go(i) {
  current = i;
  var slides = document.querySelectorAll(".slide");
  for (var k = 0; k < slides.length; k++) { slides[k].classList.toggle("active", k === i); }
  var dots = document.querySelectorAll(".dot");
  for (var d = 0; d < dots.length; d++) { dots[d].classList.toggle("active", d === i); }
  $("prevBtn").disabled = (i === 0);
  $("nextBtn").style.visibility = (i === LABELS.length - 1) ? "hidden" : "visible";
  $("pageInfo").textContent = "Slide " + (i + 1) + " / " + LABELS.length;
  window.scrollTo(0, 0);
}
function refreshDots() {
  document.querySelectorAll(".dot")[1].classList.toggle("done", done.ref);
  document.querySelectorAll(".dot")[2].classList.toggle("done", done.quiz);
  document.querySelectorAll(".dot")[3].classList.toggle("done", done.gap1);
  document.querySelectorAll(".dot")[4].classList.toggle("done", done.forms);
  document.querySelectorAll(".dot")[5].classList.toggle("done", done.gap2);
  document.querySelectorAll(".dot")[6].classList.toggle("done", done.role);
}
function totalScore() {
  var s = function (x) { return (x === null ? 0 : x); };
  return s(score.quiz) + s(score.gap1) + s(score.forms) + s(score.gap2) + s(score.role);
}
function updateScorePill() { $("scoreTotal").textContent = totalScore() + " / " + TOTAL; }

/* ================= SLIDE 1 · REFERENCE ================= */
var hideMode = false;

function buildRef() {
  var c = $("refContainer");
  c.innerHTML = "";
  GROUP_META.forEach(function (meta) {
    var card = document.createElement("div");
    card.className = "refcard";
    var h = document.createElement("h3");
    h.textContent = meta.title;
    var desc = document.createElement("div");
    desc.className = "rdesc"; desc.textContent = meta.desc;
    card.appendChild(h); card.appendChild(desc);

    var table = document.createElement("table");
    table.className = "vtable";
    var thead = document.createElement("tr");
    ["Infinitive", "Past simple", "Past participle", "🇩🇪"].forEach(function (t) {
      var th = document.createElement("th"); th.textContent = t; thead.appendChild(th);
    });
    var theadEl = document.createElement("thead");
    theadEl.appendChild(thead);
    table.appendChild(theadEl);
    var tbody = document.createElement("tbody");
    VERBS.forEach(function (v) {
      if (v.grp !== meta.id) return;
      var tr = document.createElement("tr");
      var td1 = document.createElement("td"); td1.textContent = v.i;
      var td2 = document.createElement("td"); td2.className = "h"; td2.textContent = v.p;
      if (v.note) { var nn = document.createElement("div"); nn.className = "note"; nn.textContent = v.note; td2.appendChild(nn); }
      var td3 = document.createElement("td"); td3.className = "h"; td3.textContent = v.pp;
      if (v.note) { var nn2 = document.createElement("div"); nn2.className = "note"; nn2.textContent = v.note; td3.appendChild(nn2); }
      var td4 = document.createElement("td"); td4.className = "de"; td4.textContent = v.g;
      tr.appendChild(td1); tr.appendChild(td2); tr.appendChild(td3); tr.appendChild(td4);
      tbody.appendChild(tr);
    });
    table.appendChild(tbody);
    card.appendChild(table);
    c.appendChild(card);
  });
}
function toggleHide() {
  hideMode = !hideMode;
  var c = $("refContainer");
  if (hideMode) {
    c.classList.add("hidecells");
    var cells = c.querySelectorAll("td.h");
    for (var k = 0; k < cells.length; k++) { cells[k].classList.remove("revealed"); }
    $("refToggle").textContent = "👁️ Show all the past forms";
  } else {
    c.classList.remove("hidecells");
    $("refToggle").textContent = "🙈 Test mode: hide the past forms";
  }
}
function revealCell(e) {
  var t = e.target;
  if (hideMode && t.classList && t.classList.contains("h") && !t.classList.contains("revealed")) {
    t.classList.add("revealed");
    if (!done.ref) { done.ref = true; refreshDots(); $("refDone").style.display = ""; }
  }
}

/* ================= SLIDE 2 · QUIZ ================= */
var quizState = [];

function buildQuiz() {
  score.quiz = null;
  var list = $("quizList");
  list.innerHTML = "";
  quizState = [];
  QUIZ.forEach(function (inf, i) {
    var v = null;
    for (var k = 0; k < VERBS.length; k++) { if (VERBS[k].i === inf) { v = VERBS[k]; break; } }
    var st = { tried: false, solved: false };
    var card = document.createElement("div");
    card.className = "card formcard";
    var q = document.createElement("div");
    var num = document.createElement("span"); num.className = "fnum"; num.textContent = (i + 1);
    q.appendChild(num);
    var qtext = document.createElement("span");
    qtext.innerHTML = ' &nbsp;What is the <b>PAST SIMPLE</b> of <span class="qverb">to ' + inf + "</span>?";
    q.appendChild(qtext);
    card.appendChild(q);

    var other = shuffled(VERBS).filter(function (x) { return x.p !== v.p; })[0];
    var opts = shuffled([v.p, inf + "ed", other.p]);
    var btnRow = document.createElement("div");
    btnRow.style.marginTop = "8px";
    var fb = document.createElement("div");
    fb.className = "qfb";
    opts.forEach(function (w) {
      var b = document.createElement("button");
      b.className = "qopt"; b.textContent = w;
      b.onclick = function () {
        if (st.solved) return;
        if (w === v.p) {
          if (!st.tried) { st.tried = true; score.quiz = (score.quiz === null ? 0 : score.quiz) + 1; }
          st.solved = true;
          b.classList.add("ok");
          var kids = btnRow.children;
          for (var k = 0; k < kids.length; k++) { if (kids[k] !== b) { kids[k].classList.add("locked"); } }
          fb.className = "qfb good";
          fb.innerHTML = "✅ to " + inf + " → " + v.p + " → " + v.pp;
          updateScorePill(); updateQuizDone();
        } else {
          st.tried = true;
          b.classList.add("wrong");
          fb.className = "qfb bad";
          fb.innerHTML = "❌ Not this one — try again! Remember the group it belongs to.";
        }
      };
      btnRow.appendChild(b);
    });
    card.appendChild(btnRow);
    card.appendChild(fb);
    list.appendChild(card);
    quizState.push(st);
  });
  done.quiz = false;
  $("quizDone").style.display = "none";
}
function updateQuizDone() {
  var solved = quizState.filter(function (s) { return s.solved; }).length;
  if (solved === QUIZ.length) {
    done.quiz = true;
    $("quizDone").style.display = "";
    refreshDots();
  }
}

/* ================= GAP FILL (shared factory) ================= */
function makeGapFill(prefix, data, fbEl, doneCb, scoreKey) {
  var api = {};
  var filled = [], checked = false, active = -1;
  function render() {
    var bank = $(prefix + "Bank");
    var box = $(prefix + "Sents");
    bank.innerHTML = "";
    shuffled(data.map(function (d) { return d.ans; })).forEach(function (w) {
      var b = document.createElement("button");
      b.className = "word"; b.textContent = w; b.dataset.word = w;
      b.onclick = function () { place(w); };
      bank.appendChild(b);
    });
    box.innerHTML = "";
    filled = data.map(function () { return null; });
    checked = false; active = -1;
    data.forEach(function (d, i) {
      var row = document.createElement("div");
      row.className = "gap-sent";
      var num = document.createElement("span");
      num.className = "num"; num.textContent = (i + 1);
      var blank = document.createElement("span");
      blank.className = "blank"; blank.textContent = "______";
      blank.onclick = function () { select(i); };
      row.appendChild(num);
      row.appendChild(document.createTextNode(d.pre));
      row.appendChild(blank);
      row.appendChild(document.createTextNode(d.post));
      box.appendChild(row);
      if (d.hint) {
        var hint = document.createElement("div");
        hint.className = "hint"; hint.textContent = d.hint;
        box.appendChild(hint);
      }
    });
    fbEl.className = "fb";
  }
  function select(i) {
    if (filled[i] !== null) {
      var w = filled[i];
      filled[i] = null;
      var words = $(prefix + "Bank").children;
      for (var k = 0; k < words.length; k++) {
        if (words[k].dataset.word === w) { words[k].classList.remove("used"); }
      }
    }
    active = i;
    draw();
  }
  function place(w) {
    if (filled.indexOf(w) !== -1) return;
    var target = active;
    if (target === -1 || target === null || filled[target] !== null) {
      target = filled.indexOf(null);
    }
    if (target === -1) return;
    filled[target] = w;
    var words = $(prefix + "Bank").children;
    for (var k = 0; k < words.length; k++) {
      if (words[k].dataset.word === w) { words[k].classList.add("used"); }
    }
    active = filled.indexOf(null);
    draw();
  }
  function draw() {
    var blanks = $(prefix + "Sents").querySelectorAll(".blank");
    for (var i = 0; i < blanks.length; i++) {
      blanks[i].textContent = (filled[i] === null) ? "______" : filled[i];
      blanks[i].classList.remove("active", "ok", "ko");
      if (i === active) { blanks[i].classList.add("active"); }
    }
  }
  function check() {
    var allFilled = filled.every(function (x) { return x !== null; });
    if (!allFilled) {
      fbEl.className = "fb bad show";
      fbEl.innerHTML = "Fill all the gaps first, then check!";
      return;
    }
    var blanks = $(prefix + "Sents").querySelectorAll(".blank");
    var ok = 0;
    data.forEach(function (d, i) {
      var good = filled[i].toLowerCase().trim() === d.ans.toLowerCase();
      blanks[i].classList.add(good ? "ok" : "ko");
      if (good) { ok++; }
    });
    if (!checked) { score[scoreKey || prefix] = ok; checked = true; }
    if (ok === data.length) {
      fbEl.className = "fb good show";
      fbEl.innerHTML = "🏆 Perfect! " + ok + "/" + data.length + " — every past form in the right place!";
    } else {
      fbEl.className = "fb bad show";
      fbEl.innerHTML = "Almost! " + ok + "/" + data.length + " correct. Fix the red gaps and check again — practice makes perfect!";
    }
    if (ok === data.length) { doneCb(); }
    updateScorePill();
  }
  api.render = render;
  api.check = check;
  api.reset = render;
  return api;
}

/* ================= SLIDE 4 · TWO FORMS ================= */
var formState = [];

function buildForms() {
  score.forms = null;
  var list = $("formsList");
  list.innerHTML = "";
  formState = FORMS.map(function (f, i) {
    var st = { step: 1, triedPast: false, triedPP: false, done: false };
    var card = document.createElement("div");
    card.className = "card formcard";
    var head = document.createElement("div");
    var num = document.createElement("span"); num.className = "fnum"; num.textContent = (i + 1);
    head.appendChild(num);
    var vb = document.createElement("span"); vb.className = "fverb";
    vb.innerHTML = " &nbsp;to " + f.i;
    head.appendChild(vb);
    var de = document.createElement("span"); de.className = "fde"; de.textContent = "🇩🇪 " + f.g;
    head.appendChild(de);
    var status = document.createElement("span"); status.className = "fstatus"; status.textContent = "";
    head.appendChild(status);
    card.appendChild(head);
    var prompt = document.createElement("div");
    prompt.className = "fprompt";
    card.appendChild(prompt);
    var tiles = document.createElement("div");
    tiles.className = "formtiles";
    shuffled([f.p, f.pp].concat(f.wrong)).forEach(function (w) {
      var t = document.createElement("button");
      t.className = "tile"; t.textContent = w;
      t.onclick = function () { clickFormTile(i, w, t, prompt, status); };
      tiles.appendChild(t);
    });
    card.appendChild(tiles);
    var fb = document.createElement("div");
    fb.className = "sel-fb";
    card.appendChild(fb);
    list.appendChild(card);
    st.card = card; st.prompt = prompt; st.status = status;
    return st;
  });
  formState.forEach(function (st, i) { setFormPrompt(i); });
  done.forms = false;
  $("formsDone").style.display = "none";
  updateFormsSolved();
}
function setFormPrompt(i) {
  var st = formState[i];
  st.prompt.innerHTML = (st.step === 1)
    ? "1️⃣ Click the <b>PAST SIMPLE</b>:"
    : "2️⃣ Now click the <b>PAST PARTICIPLE</b>:";
}
function clickFormTile(i, w, tile) {
  var f = FORMS[i], st = formState[i];
  if (st.done) return;
  var fb = st.card.querySelector(".sel-fb");
  if (st.step === 1) {
    if (w === f.p) {
      if (!st.triedPast) { st.triedPast = true; score.forms = (score.forms === null ? 0 : score.forms) + 1; }
      st.step = 2;
      tile.classList.add("ok");
      fb.className = "sel-fb good";
      fb.innerHTML = "✅ " + f.p + " — correct! Now the participle.";
      setFormPrompt(i);
    } else if (w === f.pp) {
      st.triedPast = true;
      tile.classList.add("wrong");
      fb.className = "sel-fb bad";
      fb.innerHTML = "⚠️ That's the past PARTICIPLE — we need the PAST SIMPLE first!";
    } else {
      st.triedPast = true;
      tile.classList.add("wrong");
      fb.className = "sel-fb bad";
      fb.innerHTML = "❌ Not this one. Think of the group — and try again!";
    }
  } else {
    if (w === f.pp) {
      if (!st.triedPP) { st.triedPP = true; score.forms = (score.forms === null ? 0 : score.forms) + 1; }
      st.done = true;
      tile.classList.add("ok");
      st.status.textContent = "✅";
      fb.className = "sel-fb good";
      fb.innerHTML = "🏆 to " + f.i + " — " + f.p + " — " + f.pp + ". Say it out loud like a rhythm!";
      updateFormsSolved();
    } else if (w === f.p) {
      st.triedPP = true;
      tile.classList.add("wrong");
      fb.className = "sel-fb bad";
      fb.innerHTML = "⚠️ You already have the past simple — now the PARTICIPLE!";
    } else {
      st.triedPP = true;
      tile.classList.add("wrong");
      fb.className = "sel-fb bad";
      fb.innerHTML = "❌ Not this one. Try again!";
    }
  }
  updateScorePill();
}
function updateFormsSolved() {
  var solved = formState.filter(function (s) { return s.done; }).length;
  if (solved === FORMS.length) {
    done.forms = true;
    $("formsDone").style.display = "";
    refreshDots();
  }
}

/* ================= SLIDE 6 · ROLE PLAY ================= */
var roleTurn = 0;
var roleScore = 0;
var typingTimer = null;

function bubble(text, who, name) {
  var b = document.createElement("div");
  b.className = "bubble " + who;
  var label = (who === "client") ? name : "You";
  b.innerHTML = "<b>" + label + ":</b> " + text;
  $("chat").appendChild(b);
  var box = $("chat");
  box.scrollTop = box.scrollHeight;
}
function showTyping(name) {
  var t = document.createElement("div");
  t.className = "typing"; t.id = "typing";
  t.textContent = name + " is typing…";
  $("chat").appendChild(t);
}
function renderRoleOpts() {
  var turn = ROLE[roleTurn];
  var box = $("opts");
  box.innerHTML = "";
  shuffled(turn.options.map(function (_, i) { return i; })).forEach(function (i) {
    var o = turn.options[i];
    var b = document.createElement("button");
    b.className = "opt"; b.textContent = o.t;
    b.onclick = function () { pickOption(b, o); };
    box.appendChild(b);
  });
  $("roleHint").style.display = "none";
}
function pickOption(el, o) {
  var fb = $("roleFb");
  if (o.ok) {
    el.style.borderColor = "#16a34a";
    el.style.background = "#f0fdf4";
    fb.className = "fb good show";
    fb.innerHTML = "✓ " + o.fb;
    $("opts").innerHTML = "";
    roleScore++;
    score.role = roleScore;
    bubble(o.t, "trainer");
    updateScorePill();
    roleTurn++;
    if (roleTurn < ROLE.length) {
      showTyping(ROLE[roleTurn].speaker);
      typingTimer = setTimeout(function () {
        var t = document.getElementById("typing");
        if (t) { t.remove(); }
        bubble(ROLE[roleTurn].client, "client", ROLE[roleTurn].speaker);
        renderRoleOpts();
      }, 1100);
    } else {
      finishRole();
    }
  } else {
    el.classList.add("wrong");
    fb.className = "fb bad show";
    fb.innerHTML = "✗ " + o.fb;
  }
}
function finishRole() {
  done.role = true;
  refreshDots(); updateScorePill();
  function fmt(x, m) { return (x === null ? "—" : x + "/" + m); }
  $("finalResults").innerHTML =
    '<div class="res"><div class="v">' + fmt(score.quiz, MAX.quiz) + '</div><div class="l">🎯 Quick quiz</div></div>' +
    '<div class="res"><div class="v">' + fmt(score.gap1, MAX.gap1) + '</div><div class="l">✏️ Fill the gaps</div></div>' +
    '<div class="res"><div class="v">' + fmt(score.forms, MAX.forms) + '</div><div class="l">⚡ Past + Participle</div></div>' +
    '<div class="res"><div class="v">' + fmt(score.gap2, MAX.gap2) + '</div><div class="l">📖 Story</div></div>' +
    '<div class="res"><div class="v">' + fmt(score.role, MAX.role) + '</div><div class="l">🎭 Role play</div></div>' +
    '<div class="res"><div class="v">' + totalScore() + "/" + TOTAL + '</div><div class="l">🏆 Total</div></div>';
  $("finalBox").style.display = "";
}
function startRole() {
  roleTurn = 0; roleScore = 0;
  if (typingTimer) { clearTimeout(typingTimer); }
  score.role = null;
  $("chat").innerHTML = "";
  $("finalBox").style.display = "none";
  $("roleFb").className = "fb";
  bubble(ROLE[0].client, "client", ROLE[0].speaker);
  renderRoleOpts();
  updateScorePill();
}

/* ================= WIRE-UP ================= */
buildDots();
buildRef();
buildQuiz();
var gap1 = makeGapFill("g1", GAP1, $("g1Fb"), function () { done.gap1 = true; refreshDots(); $("g1Done").style.display = ""; }, "gap1");
var gap2 = makeGapFill("g2", GAP2, $("g2Fb"), function () { done.gap2 = true; refreshDots(); $("g2Done").style.display = ""; }, "gap2");
gap1.render();
gap2.render();
buildForms();
startRole();

$("prevBtn").onclick = function () { go(Math.max(0, current - 1)); };
$("nextBtn").onclick = function () { go(Math.min(LABELS.length - 1, current + 1)); };
$("refToggle").onclick = toggleHide;
$("refContainer").onclick = revealCell;
$("quizReset").onclick = function () { buildQuiz(); updateScorePill(); };
$("g1Check").onclick = gap1.check;
$("g1Reset").onclick = function () { gap1.reset(); updateScorePill(); };
$("g2Check").onclick = gap2.check;
$("g2Reset").onclick = function () { gap2.reset(); updateScorePill(); };
$("formsReset").onclick = function () { buildForms(); updateScorePill(); };
$("roleHintBtn").onclick = function () {
  if (roleTurn >= ROLE.length) { return; }
  var h = $("roleHint");
  h.style.display = "";
  h.textContent = ROLE[roleTurn].hint;
};
$("roleReplay").onclick = startRole;

refreshDots();
go(0);
updateScorePill();
</script>
</body>
</html>
