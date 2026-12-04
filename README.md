---
layout: null
---
<!DOCTYPE html>
<html>
...
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Simple Blackjack Counter</title>
<style>
  body { font-family: system-ui, sans-serif; background:#0b3d2e; color:#f4f1e8; margin:0; padding:24px; display:flex; justify-content:center; }
  .wrap { max-width:560px; width:100%; text-align:center; }
  h1 { font-size:1.4rem; margin:0 0 4px; }
  .sub { opacity:.75; margin-bottom:18px; font-size:.95rem; }
  .count { background:#0f5640; border-radius:16px; padding:18px; margin-bottom:18px; }
  .count .label { font-size:.8rem; text-transform:uppercase; letter-spacing:.08em; opacity:.75; }
  .count .big { font-size:5rem; font-weight:800; line-height:1.1; }
  .pos { color:#7dff9b; } .neg { color:#ff8a8a; }
  .small { display:flex; justify-content:space-around; margin-top:8px; font-size:.95rem; opacity:.9; }
  .small b { font-size:1.3rem; }

  .btns { display:grid; grid-template-columns:repeat(3,1fr); gap:12px; margin-bottom:10px; }
  .btns button { border:0; border-radius:16px; padding:18px 6px; cursor:pointer; color:#fff; font:inherit; }
  .btns .sym { display:block; font-size:2.6rem; font-weight:800; }
  .btns .what { display:block; font-size:.85rem; margin-top:2px; }
  .btns .key { display:block; font-size:.75rem; opacity:.85; margin-top:6px; }
  #add { background:#1f9d55; } #sub { background:#d64545; } #neu { background:#6b7280; }
  .btns button:active { transform:scale(.96); }

  .row { display:flex; gap:10px; justify-content:center; align-items:center; flex-wrap:wrap; margin:14px 0; }
  select, .row button { font:inherit; padding:8px 12px; border-radius:8px; border:0; }
  .row button { background:#f4f1e8; color:#0b3d2e; cursor:pointer; font-weight:600; }
  .last { background:#0f5640; border-radius:12px; padding:10px; min-height:2.4em; }
  .last span { display:inline-block; border-radius:6px; padding:2px 10px; margin:2px; font-weight:700; color:#fff; }
  .last .p { background:#1f9d55; } .last .m { background:#d64545; } .last .z { background:#6b7280; }

  .adv { margin-top:22px; background:#0f5640; border-radius:16px; padding:16px; }
  .adv h2 { margin:0 0 4px; font-size:1.15rem; }
  .adv .note { font-size:.85rem; opacity:.8; margin-bottom:6px; }
  .lbl { font-size:.8rem; opacity:.8; margin:12px 0 6px; text-transform:uppercase; letter-spacing:.06em; }
  .cardrow { display:flex; gap:6px; justify-content:center; flex-wrap:wrap; }
  .cardrow button { min-width:44px; padding:10px 0; border:0; border-radius:8px; background:#f4f1e8; color:#0b3d2e; font:inherit; font-weight:700; cursor:pointer; }
  .cardrow button:active { transform:scale(.94); }
  .hands { margin-top:12px; }
  .hands button { font:inherit; padding:6px 10px; border:0; border-radius:8px; background:#f4f1e8; color:#0b3d2e; font-weight:600; cursor:pointer; }
  .advice { margin-top:12px; font-size:2.2rem; font-weight:800; padding:14px; border-radius:12px; background:#0b3d2e; }
  .advice.hit { color:#7dff9b; } .advice.stand { color:#ff8a8a; } .advice.dbl { color:#ffd34d; } .advice.split { color:#7ec8ff; }
  .adv .hint { font-size:.8rem; opacity:.7; margin-top:10px; }
  .flash { animation: f .25s; } @keyframes f { from { transform:scale(1.1); } to { transform:scale(1); } }
</style>
</head>
<body>
<div class="wrap">
  <h1>Simple Blackjack Counter</h1>
  <div class="sub">Every time a card is dealt, press one of the three buttons.<br>Keyboard: <b>+</b> / <b>0</b> / <b>-</b> (or Up / Right / Down arrow). Click the page first if keys don't respond.</div>

  <div class="count">
    <div class="label">Running count</div>
    <div class="big" id="running">0</div>
    <div class="small">
      <div>True count<br><b id="true">0.0</b></div>
      <div>Cards seen<br><b id="seen">0</b></div>
      <div>Decks left<br><b id="left">6.0</b></div>
    </div>
  </div>

  <div class="btns">
    <button id="add"><span class="sym">+1</span><span class="what">Low card<br>2 3 4 5 6</span><span class="key">press +</span></button>
    <button id="neu"><span class="sym">0</span><span class="what">Middle card<br>7 8 9</span><span class="key">press 0</span></button>
    <button id="sub"><span class="sym">-1</span><span class="what">High card<br>10 J Q K A</span><span class="key">press -</span></button>
  </div>

  <div class="row">
    <label>Decks in shoe:
      <select id="decks">
        <option>1</option><option>2</option><option>4</option><option selected>6</option><option>8</option>
      </select>
    </label>
    <button id="undo">Undo (Backspace)</button>
    <button id="reset">Reset (Esc)</button>
  </div>

  <div class="last" id="last">No cards yet.</div>

  <div class="adv">
    <h2>Dealer's hand and my hand</h2>
    <div class="note">Clicking a card here <b>adds it to the count automatically</b> and gives you hit/stand advice. For other players' cards, use the three buttons above.</div>

    <div class="lbl">Dealer's cards (the first one is the up card)</div>
    <div class="cardrow" id="dealerBtns"></div>
    <div class="lbl">My cards</div>
    <div class="cardrow" id="mineBtns"></div>

    <div class="hands">
      Dealer: <b id="dShow">-</b> &nbsp;|&nbsp; Me: <b id="mShow">-</b>
      &nbsp; <button id="clearHand">New hand</button>
    </div>
    <div class="advice" id="advice">Add the dealer's card and your cards</div>
    <div class="hint">"New hand" clears both hands but keeps the count. Basic strategy for a multi-deck game where the dealer stands on soft 17. Rules vary by table.</div>
  </div>
</div>

<script>
  // Each history entry: { v: count value, who: 'd' (dealer) | 'm' (me) | null (manual button) }
  let history = [];
  let dealerCards = [], mine = [];
  const $ = id => document.getElementById(id);

  function render(flash) {
    const decks = parseInt($('decks').value, 10);
    const running = history.reduce((s, c) => s + c.v, 0);
    const seen = history.length;
    const left = Math.max(decks - seen / 52, 0.25);
    const tc = running / left;

    const r = $('running');
    r.textContent = (running > 0 ? '+' : '') + running;
    r.className = 'big ' + (running > 0 ? 'pos' : running < 0 ? 'neg' : '');
    $('true').textContent = (tc > 0 ? '+' : '') + tc.toFixed(1);
    $('seen').textContent = seen;
    $('left').textContent = left.toFixed(1);

    $('last').innerHTML = seen
      ? history.slice(-24).map(c => `<span class="${c.v > 0 ? 'p' : c.v < 0 ? 'm' : 'z'}">${c.v > 0 ? '+1' : c.v < 0 ? '-1' : '0'}</span>`).join('')
      : 'No cards yet.';

    if (flash) { r.classList.add('flash'); setTimeout(() => r.classList.remove('flash'), 250); }
  }

  function add(v, who) { history.push({ v, who: who || null }); render(true); }

  function undo() {
    const c = history.pop();
    if (c && c.who === 'd') dealerCards.pop();
    if (c && c.who === 'm') mine.pop();
    render(); showAdvice();
  }
  function resetAll() { history = []; dealerCards = []; mine = []; render(); showAdvice(); }

  $('add').onclick = () => add(1);
  $('neu').onclick = () => add(0);
  $('sub').onclick = () => add(-1);
  $('undo').onclick = undo;
  $('reset').onclick = resetAll;
  $('decks').onchange = () => { $('decks').blur(); render(); };

  function handleKey(e) {
    if (e.ctrlKey || e.metaKey || e.altKey) return;
    if (e.target && e.target.tagName === 'SELECT') return;
    const k = e.key, c = e.code;
    let used = true;
    if (k === '+' || k === '=' || c === 'Equal' || c === 'NumpadAdd' || k === 'ArrowUp') add(1);
    else if (k === '-' || k === '_' || c === 'Minus' || c === 'NumpadSubtract' || k === 'ArrowDown') add(-1);
    else if (k === '0' || c === 'Digit0' || c === 'Numpad0' || k === 'ArrowRight' || k === 'ArrowLeft') add(0);
    else if (k === 'Backspace') undo();
    else if (k === 'Escape') resetAll();
    else used = false;
    if (used) e.preventDefault();
  }
  window.addEventListener('keydown', handleKey);

  // make sure the page has keyboard focus
  document.body.tabIndex = -1;
  window.focus();
  document.body.focus();
  document.addEventListener('click', e => {
    if (e.target.tagName !== 'SELECT' && e.target.tagName !== 'OPTION') document.body.focus();
  });

  // ---------- Hit / Stand advisor (basic strategy) ----------
  const NAMES = ['A','2','3','4','5','6','7','8','9','10'];
  const val = n => n === 'A' ? 11 : parseInt(n, 10);
  const hiLo = v => (v >= 2 && v <= 6) ? 1 : (v >= 7 && v <= 9) ? 0 : -1; // 10 and Ace = -1
  const show = v => v === 11 ? 'A' : String(v);

  function advise(cards, d) {
    let total = cards.reduce((s, c) => s + c, 0), aces = cards.filter(c => c === 11).length;
    while (total > 21 && aces > 0) { total -= 10; aces--; }
    const soft = aces > 0, two = cards.length === 2;
    if (total > 21) return ['BUST', 'stand'];
    if (two && total === 21) return ['BLACKJACK!', 'stand'];
    const dbl = ok => ok ? (two ? ['DOUBLE', 'dbl'] : ['HIT', 'hit']) : ['HIT', 'hit'];
    const dblOrStand = ok => ok ? (two ? ['DOUBLE', 'dbl'] : ['STAND', 'stand']) : ['STAND', 'stand'];
    const inR = (a, b) => d >= a && d <= b;

    if (two && cards[0] === cards[1]) {
      const p = cards[0];
      const yes = c => c ? ['SPLIT', 'split'] : null;
      let r = null;
      if (p === 11 || p === 8) r = yes(true);
      else if (p === 2 || p === 3 || p === 7) r = yes(inR(2, 7));
      else if (p === 6) r = yes(inR(2, 6));
      else if (p === 4) r = yes(inR(5, 6));
      else if (p === 9) r = yes(inR(2, 6) || d === 8 || d === 9);
      if (r) return r;
      // 5s, 10s and unsplit pairs fall through to normal hand totals
    }
    if (soft) {
      if (total >= 19) return ['STAND', 'stand'];
      if (total === 18) {
        if (inR(3, 6)) return dblOrStand(true);
        return (d === 2 || d === 7 || d === 8) ? ['STAND', 'stand'] : ['HIT', 'hit'];
      }
      if (total === 17) return dbl(inR(3, 6));
      if (total === 16 || total === 15) return dbl(inR(4, 6));
      return dbl(inR(5, 6)); // soft 13, 14
    }
    if (total >= 17) return ['STAND', 'stand'];
    if (total >= 13) return inR(2, 6) ? ['STAND', 'stand'] : ['HIT', 'hit'];
    if (total === 12) return inR(4, 6) ? ['STAND', 'stand'] : ['HIT', 'hit'];
    if (total === 11) return dbl(d !== 11);
    if (total === 10) return dbl(inR(2, 9));
    if (total === 9) return dbl(inR(3, 6));
    return ['HIT', 'hit'];
  }

  function showAdvice() {
    $('dShow').textContent = dealerCards.length ? dealerCards.map(show).join(' ') : '-';
    $('mShow').textContent = mine.length ? mine.map(show).join(' ') : '-';
    const a = $('advice');
    if (!dealerCards.length) { a.textContent = 'Add the dealer\'s up card'; a.className = 'advice'; return; }
    if (mine.length < 2) { a.textContent = 'Add your cards'; a.className = 'advice'; return; }
    const [text, cls] = advise(mine, dealerCards[0]);
    a.textContent = text; a.className = 'advice ' + cls;
  }

  NAMES.forEach(n => {
    const v = val(n);
    const d = document.createElement('button'); d.textContent = n;
    d.onclick = () => { dealerCards.push(v); add(hiLo(v), 'd'); showAdvice(); };
    $('dealerBtns').appendChild(d);
    const m = document.createElement('button'); m.textContent = n;
    m.onclick = () => { mine.push(v); add(hiLo(v), 'm'); showAdvice(); };
    $('mineBtns').appendChild(m);
  });
  $('clearHand').onclick = () => { dealerCards = []; mine = []; showAdvice(); };

  render();
  showAdvice();
</script>
</body>
</html>
