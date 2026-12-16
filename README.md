# TINY_LLM_TEACHIT
A WEB APPLICATION WHERE YOU CAN TEACH YOU OWN LLM WITH YOUR OWN DATAS OR SOME OTHER DATAS
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>TinyLLM: teach it, then talk to it</title>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;600;800&family=JetBrains+Mono:wght@500&display=swap" rel="stylesheet">
<style>
:root {
  --bg:#eef0f6; --card:#ffffff; --ink:#1b2238; --muted:#647089; --line:#d5d9e6;
  --accent:#4f46e5; --accent-ink:#fff; --soft:#e7e8fb; --bot:#f1f3f9; --ok:#0e7a4f;
  box-sizing:border-box; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
  color-scheme:light;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg:#0e1120; --card:#171b30; --ink:#e8ebf8; --muted:#97a1c0; --line:#2b3150;
    --accent:#8b8cff; --accent-ink:#0e1120; --soft:#242a52; --bot:#1f2441; --ok:#4ade9a; color-scheme:dark;
  }
}
:root[data-theme="dark"] {
  --bg:#0e1120; --card:#171b30; --ink:#e8ebf8; --muted:#97a1c0; --line:#2b3150;
  --accent:#8b8cff; --accent-ink:#0e1120; --soft:#242a52; --bot:#1f2441; --ok:#4ade9a; color-scheme:dark;
}
html { scroll-padding-top:env(safe-area-inset-top,0px); }
*,*::before,*::after { box-sizing:border-box; }
body { margin:0; background:var(--bg); color:var(--ink); line-height:1.5;
  font-family:"Bricolage Grotesque",system-ui,-apple-system,"Segoe UI",sans-serif; }
main { max-width:1040px; margin:0 auto; padding:28px 16px 56px; }
h1 { font-size:2.6rem; font-weight:800; letter-spacing:-.04em; line-height:1; margin:0 0 6px; }
.sub { color:var(--muted); margin:0 0 24px; max-width:640px; }
.grid { display:grid; grid-template-columns:1fr 1fr; gap:16px; }
@media (max-width:820px) { .grid { grid-template-columns:1fr; } }
.card { background:var(--card); border:1px solid var(--line); border-radius:14px; padding:18px; min-width:0; }
h2 { font-size:1.05rem; margin:0 0 12px; font-weight:800; }
label { display:block; font-size:.85rem; font-weight:600; color:var(--muted); margin:10px 0 4px; }
input[type=text], textarea {
  width:100%; padding:10px 12px; font:inherit; color:var(--ink); background:var(--bg);
  border:2px solid var(--line); border-radius:10px;
}
textarea { min-height:96px; resize:vertical; }
input:focus, textarea:focus { outline:none; border-color:var(--accent); }
button { font:inherit; cursor:pointer; }
button:focus-visible, input:focus-visible, textarea:focus-visible { outline:3px solid var(--accent); outline-offset:2px; }
.btn { padding:10px 16px; border-radius:10px; border:0; font-weight:600; background:var(--accent); color:var(--accent-ink); }
.btn.ghost { background:transparent; color:var(--ink); border:1px solid var(--line); }
.row { display:flex; gap:8px; flex-wrap:wrap; margin-top:12px; }
.stats { display:grid; grid-template-columns:repeat(4,1fr); gap:8px; margin:18px 0 12px; }
.stat { background:var(--bg); border-radius:10px; padding:8px 10px; }
.stat b { display:block; font-family:"JetBrains Mono",ui-monospace,monospace; font-size:1.1rem; }
.stat span { font-size:.72rem; color:var(--muted); }
.stage { font-weight:800; }
.meter { display:grid; grid-template-columns:repeat(4,1fr); gap:4px; margin:8px 0 2px; }
.seg { height:10px; border-radius:5px; background:var(--line); }
.seg.on { background:var(--accent); }
.hint { font-size:.8rem; color:var(--muted); }
.ctrl { display:flex; align-items:center; gap:10px; margin-top:8px; font-size:.85rem; }
.ctrl input { flex:1; accent-color:var(--accent); }
.chat { display:flex; flex-direction:column; height:100%; }
#log { flex:1; min-height:280px; max-height:420px; overflow-y:auto; display:flex; flex-direction:column; gap:10px; padding:4px 2px 10px; }
.msg { max-width:88%; padding:10px 14px; border-radius:14px; word-break:break-word; }
.msg.you { align-self:flex-end; background:var(--accent); color:var(--accent-ink); border-bottom-right-radius:4px; }
.msg.bot { align-self:flex-start; background:var(--bot); border-bottom-left-radius:4px; }
.tag { display:block; font-size:.7rem; margin-top:4px; color:var(--muted); font-family:"JetBrains Mono",ui-monospace,monospace; }
.tag.rec { color:var(--ok); }
.send { display:flex; gap:8px; margin-top:8px; }
.send input { flex:1; }
.toast { min-height:1.3em; font-size:.85rem; color:var(--ok); margin-top:8px; }
.btn:disabled { opacity:.45; cursor:not-allowed; }
.export { margin-top:20px; padding-top:14px; border-top:1px dashed var(--line); }
.export h3 { font-size:.95rem; margin:0 0 4px; font-weight:800; }
.export p { margin:0; font-size:.8rem; color:var(--muted); }
.note { margin-top:22px; font-size:.85rem; color:var(--muted); max-width:760px; }
</style>
</head>
<body>
<main>
  <h1>TinyLLM</h1>
  <p class="sub">Teach it facts and sentences, then talk to it. It trains a real next-word language model from what you teach it, right in your browser. The more you teach, the better it speaks.</p>

  <div class="grid">
    <section class="card" aria-labelledby="t-h">
      <h2 id="t-h">1. Teach it</h2>
      <label for="q">Question (optional)</label>
      <input id="q" type="text" placeholder="What is the largest planet?">
      <label for="a">Answer, or any text to learn from</label>
      <textarea id="a" placeholder="Jupiter is the largest planet in our solar system."></textarea>
      <div class="row">
        <button class="btn" id="teach">Teach it</button>
        <button class="btn ghost" id="sample">Load sample lesson</button>
        <button class="btn ghost" id="reset">Forget everything</button>
      </div>
      <div class="toast" id="toast" role="status"></div>

      <div class="stats">
        <div class="stat"><b id="s-tok">0</b><span>words learned</span></div>
        <div class="stat"><b id="s-voc">0</b><span>vocabulary</span></div>
        <div class="stat"><b id="s-qa">0</b><span>Q&amp;A pairs</span></div>
        <div class="stat"><b id="s-ctx">0</b><span>patterns</span></div>
      </div>
      <div>Stage: <span class="stage" id="stage">Empty</span></div>
      <div class="meter" id="meter"><div class="seg"></div><div class="seg"></div><div class="seg"></div><div class="seg"></div></div>
      <div class="hint">Grows as the model sees more words.</div>

      <div class="ctrl"><label for="order" style="margin:0;min-width:92px">Memory span</label>
        <input id="order" type="range" min="1" max="3" step="1" value="3"><span id="order-v">3 words</span></div>
      <div class="ctrl"><label for="temp" style="margin:0;min-width:92px">Creativity</label>
        <input id="temp" type="range" min="0.2" max="1.6" step="0.1" value="0.8"><span id="temp-v">0.8</span></div>

      <div class="export">
        <h3>3. Take it with you</h3>
        <p>Download your trained model. Everything you taught it is saved inside the file.</p>
        <div class="row">
          <button class="btn" id="dl-html" disabled>Download chatbot (.html)</button>
          <button class="btn ghost" id="dl-json" disabled>Download model (.json)</button>
          <button class="btn ghost" id="loadBtn">Load saved model</button>
          <input id="load" type="file" accept=".json,application/json" hidden>
        </div>
        <p style="margin-top:8px">The .html file opens by double-click, works offline, and still lets you keep teaching it.</p>
      </div>
    </section>

    <section class="card chat" aria-labelledby="c-h">
      <h2 id="c-h">2. Talk to it</h2>
      <div id="log" aria-live="polite"></div>
      <div class="send">
        <input id="msg" type="text" placeholder="Say something" aria-label="Your message">
        <button class="btn" id="send">Send</button>
      </div>
    </section>
  </div>

  <p class="note">How it works: it counts which word tends to follow which, then predicts the next word, one at a time. That is the same core idea behind large language models, but at toy scale. Real ones use neural networks trained on trillions of words, so this one will stay simple and sometimes say odd things. Replies marked “recalled” come straight from what you taught; “generated” ones are the model guessing.</p>
</main>

<script id="preload"></script>
<script id="core">
(function () {
  var KEY = "tinyllm-v1";
  var state = { qa: [], texts: [] };
  var saved = null;
  try { saved = JSON.parse(localStorage.getItem(KEY) || "null"); } catch (e) {}
  var pre = window.__PRELOAD;
  var start = (saved && saved.qa && saved.texts) ? saved : (pre && pre.qa && pre.texts) ? pre : null;
  if (start) state = start;
  function save() { try { localStorage.setItem(KEY, JSON.stringify(state)); } catch (e) {} }

  var $ = function (id) { return document.getElementById(id); };
  var STOP = {}; "a an the is are was were of to in on at and or it its this that for with as by be from i you me my what who how why when where do does did can".split(" ").forEach(function (w) { STOP[w] = 1; });
  var tables = [null, {}, {}, {}], vocab = {}, tokenCount = 0;

  function tokenize(t) { return (t.toLowerCase().match(/[\p{L}\p{N}']+|[.,!?;]/gu) || []); }
  function isPunct(w) { return /^[.,!?;]$/.test(w); }
  function content(t) { return tokenize(t).filter(function (w) { return !isPunct(w) && !STOP[w]; }); }
  function sentences(t) { return t.split(/(?<=[.!?])\s+|\n+/).map(function (x) { return x.trim(); }).filter(Boolean); }
  function allSentences() {
    var out = [];
    state.texts.forEach(function (t) { out = out.concat(sentences(t)); });
    state.qa.forEach(function (p) { out = out.concat(sentences(p.a)); });
    return out;
  }

  function build() {
    tables = [null, {}, {}, {}]; vocab = {}; tokenCount = 0;
    allSentences().forEach(function (sent) {
      var toks = ["<s>"].concat(tokenize(sent), ["<e>"]);
      toks.forEach(function (w) { if (w !== "<s>" && w !== "<e>" && !isPunct(w)) { vocab[w] = 1; tokenCount++; } });
      for (var i = 1; i < toks.length; i++) {
        for (var k = 1; k <= 3; k++) {
          if (i - k < 0) break;
          var ctx = toks.slice(i - k, i).join(" "), t = tables[k];
          if (!t[ctx]) t[ctx] = {};
          t[ctx][toks[i]] = (t[ctx][toks[i]] || 0) + 1;
        }
      }
    });
    stats();
  }

  function stats() {
    var patterns = 0; for (var k = 1; k <= 3; k++) patterns += Object.keys(tables[k]).length;
    $("s-tok").textContent = tokenCount;
    $("s-voc").textContent = Object.keys(vocab).length;
    $("s-qa").textContent = state.qa.length;
    $("s-ctx").textContent = patterns;
    var names = ["Empty", "Babbling", "Short sentences", "Making sense (almost)"];
    var lvl = tokenCount === 0 ? 0 : tokenCount < 60 ? 1 : tokenCount < 250 ? 2 : 3;
    $("stage").textContent = names[lvl];
    ["dl-html", "dl-json"].forEach(function (id) { $(id).disabled = tokenCount === 0; });
    var segs = $("meter").children, filled = tokenCount === 0 ? 0 : Math.min(4, 1 + Math.floor(tokenCount / 250 * 3));
    for (var i = 0; i < 4; i++) segs[i].className = "seg" + (i < filled ? " on" : "");
  }

  function pick(counts, temp) {
    var keys = Object.keys(counts), w = keys.map(function (k) { return Math.pow(counts[k], 1 / temp); });
    var r = Math.random() * w.reduce(function (a, b) { return a + b; }, 0);
    for (var i = 0; i < keys.length; i++) { r -= w[i]; if (r <= 0) return keys[i]; }
    return keys[keys.length - 1];
  }

  function detok(arr) {
    var s = "";
    arr.forEach(function (w) { s += isPunct(w) ? w : (s ? " " : "") + w; });
    s = s.replace(/\bi\b/g, "I");
    s = s.charAt(0).toUpperCase() + s.slice(1);
    return /[.!?]$/.test(s) ? s : s + ".";
  }

  function generate(prompt) {
    var order = +$("order").value, temp = +$("temp").value;
    var known = tokenize(prompt).filter(function (w) { return vocab[w] && !STOP[w]; });
    var ctx = ["<s>"], out = [], starts = null;
    if (known.length) {
      var seed = known[known.length - 1];
      starts = {};
      allSentences().forEach(function (sent) {
        var tk = tokenize(sent);
        if (tk.length && tk.indexOf(seed) >= 0) starts[tk[0]] = (tables[1]["<s>"] || {})[tk[0]] || 1;
      });
      if (!Object.keys(starts).length) starts = null;
    }
    for (var n = 0; n < 40; n++) {
      var next = null;
      if (n === 0 && starts) {
        next = pick(starts, temp);
      } else {
        for (var k = Math.min(order, ctx.length); k >= 1; k--) {
          var c = tables[k][ctx.slice(-k).join(" ")];
          if (c) { next = pick(c, temp); break; }
        }
      }
      if (!next || next === "<e>") break;
      out.push(next); ctx.push(next);
      if (out.length >= 8 && /^[.!?]$/.test(next)) break;
    }
    return out.length ? detok(out) : null;
  }

  function recall(prompt) {
    var q = content(prompt); if (!q.length) return null;
    var best = null, bestScore = 0;
    state.qa.forEach(function (p) {
      var t = content(p.q), inter = t.filter(function (w) { return q.indexOf(w) >= 0; }).length;
      var score = t.length ? 2 * inter / (q.length + t.length) : 0;
      if (score > bestScore) { bestScore = score; best = p.a; }
    });
    if (bestScore >= 0.45) return best;
    var bestS = null, bestRank = -1;
    allSentences().forEach(function (sent) {
      var low = tokenize(sent), st = content(sent);
      var inter = q.filter(function (w) { return st.indexOf(w) >= 0; }).length;
      if (!inter || (q.length > 1 && (inter < 2 || inter / q.length < 0.5))) return;
      var head = low.slice(0, 6);
      var early = head.slice(0, 4).some(function (w) { return q.indexOf(w) >= 0; });
      var def = early && (head.indexOf("is") >= 0 || head.indexOf("are") >= 0);
      var rank = inter * 10 + (early ? 4 : 0) + (def ? 8 : 0) - low.length * 0.1;
      if (rank > bestRank) { bestRank = rank; bestS = sent; }
    });
    return bestS;
  }

  function addMsg(text, who, tag, recalled) {
    var d = document.createElement("div"); d.className = "msg " + who; d.textContent = text;
    if (tag) { var t = document.createElement("span"); t.className = "tag" + (recalled ? " rec" : ""); t.textContent = tag; d.appendChild(t); }
    $("log").appendChild(d); $("log").scrollTop = $("log").scrollHeight;
  }

  function send() {
    var text = $("msg").value.trim(); if (!text) return;
    $("msg").value = ""; addMsg(text, "you");
    setTimeout(function () {
      if (!tokenCount) { addMsg("I haven’t learned anything yet. Teach me something on the left first.", "bot"); return; }
      var r = recall(text);
      if (r) { addMsg(r, "bot", "recalled from your lesson", true); return; }
      var cw = content(text), unk = cw.filter(function (w) { return !vocab[w]; });
      if (cw.length && unk.length === cw.length) {
        addMsg("I haven’t learned the word “" + unk[0] + "” yet. Teach me about it on the left, then ask again.", "bot", "unknown word");
        return;
      }
      var g = generate(text);
      addMsg(g || "I don’t have enough words to answer that yet. Teach me more.", "bot", g ? "generated by the model (a guess)" : "");
    }, 250);
  }

  function toast(m) { $("toast").textContent = m; }

  $("teach").onclick = function () {
    var q = $("q").value.trim(), a = $("a").value.trim();
    if (!a) { toast("Type an answer or some text for me to learn."); return; }
    var before = tokenCount;
    if (q) state.qa.push({ q: q, a: a }); else state.texts.push(a);
    $("q").value = ""; $("a").value = "";
    build(); save(); toast("Learned " + (tokenCount - before) + " new words. Try asking me something!");
  };
  $("sample").onclick = function () {
    state.texts.push("The sun is a star at the center of our solar system. Earth is the third planet from the sun. The moon orbits the earth about every twenty seven days. Mars is a cold red planet with a thin atmosphere. Jupiter is the largest planet in the solar system. Saturn is famous for its bright rings. A star is a giant ball of hot gas that makes its own light. Light from the sun takes about eight minutes to reach the earth. Astronauts travel to space in rockets. The earth spins once every day. Planets orbit stars because of gravity. Gravity is the force that pulls objects toward each other.");
    state.qa.push({ q: "What is the largest planet?", a: "Jupiter is the largest planet in our solar system." });
    build(); save(); toast("Sample lesson loaded. Ask about planets, or say “the sun”.");
  };
  $("reset").onclick = function () {
    state = { qa: [], texts: [] }; build(); save(); $("log").innerHTML = ""; toast("Memory wiped. I’m a blank slate again.");
  };
  $("send").onclick = send;
  $("msg").addEventListener("keydown", function (e) { if (e.key === "Enter") send(); });
  $("order").oninput = function () { $("order-v").textContent = this.value + (this.value === "1" ? " word" : " words"); };
  $("temp").oninput = function () { $("temp-v").textContent = this.value; };

  function saveFile(name, data, mime) {
    var viaClaude = (window.claude && window.claude.use) ? window.claude.use("downloads") : Promise.resolve(null);
    return viaClaude.then(function (dl) {
      if (dl) return dl.save({ filename: name, data: data }).then(function (r) { return r.status; });
      if (window.claude) throw { code: "unavailable", message: "downloads are not available in this view" };
      var a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([data], { type: mime }));
      a.download = name; document.body.appendChild(a); a.click(); a.remove();
      return "saved";
    });
  }
  function modelJSON() {
    return JSON.stringify({
      format: "tinyllm-model", version: 1, saved: new Date().toISOString(),
      stats: { words: tokenCount, vocabulary: Object.keys(vocab).length, qaPairs: state.qa.length },
      teachings: state, ngrams: tables.slice(1)
    }, null, 1);
  }
  function standaloneHTML() {
    var c = document.documentElement.cloneNode(true);
    Array.prototype.forEach.call(c.querySelectorAll("script:not(#preload):not(#core)"), function (s) { s.remove(); });
    c.querySelector("#log").innerHTML = "";
    c.querySelector("#toast").textContent = "";
    c.querySelector("title").textContent = "My TinyLLM";
    c.querySelector("#preload").textContent = "window.__PRELOAD=" + JSON.stringify(state).replace(/</g, String.fromCharCode(92) + "u003c") + ";";
    return "<!DOCTYPE html>\n" + c.outerHTML;
  }
  function download(name, data, mime) {
    saveFile(name, data, mime).then(function () {
      toast("Saved " + name + " with " + tokenCount + " words of teaching inside.");
    }, function (e) {
      if (e && e.code === "declined") return;
      toast("Couldn’t save the file here: " + ((e && e.message) || "unavailable"));
    });
  }
  $("dl-json").onclick = function () { download("my-tinyllm-model.json", modelJSON(), "application/json"); };
  $("dl-html").onclick = function () { download("my-tinyllm.html", standaloneHTML(), "text/html"); };
  $("loadBtn").onclick = function () { $("load").click(); };
  $("load").onchange = function () {
    var f = this.files && this.files[0]; if (!f) return;
    var rd = new FileReader();
    rd.onload = function () {
      try {
        var m = JSON.parse(rd.result), t = m.teachings || m;
        if (!t || !Array.isArray(t.qa) || !Array.isArray(t.texts)) throw new Error("bad");
        state = { qa: t.qa, texts: t.texts }; build(); save();
        toast("Model loaded. Restored " + tokenCount + " words of knowledge.");
      } catch (e) { toast("That file isn’t a TinyLLM model."); }
    };
    rd.readAsText(f); this.value = "";
  };

  build();
  addMsg("Hello! I’m a tiny language model. Teach me on the left, then ask me things.", "bot");
})();
</script>
</body>
</html>
