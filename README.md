<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>斬切 — Japanese Vocabulary Demo</title>
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, 'Helvetica Neue', sans-serif;
    background: #f5f4f0;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 2rem 1rem;
  }
  :root {
    --bg-primary: #ffffff;
    --bg-secondary: #f5f4f0;
    --text-primary: #1a1a1a;
    --text-secondary: #6b6b6b;
    --text-tertiary: #a0a0a0;
    --border-tertiary: rgba(0,0,0,0.1);
    --border-secondary: rgba(0,0,0,0.18);
    --text-success: #1a6640;
    --text-danger: #a32d2d;
    --radius-md: 8px;
    --radius-lg: 12px;
  }
  button { font-family: inherit; cursor: pointer; }
</style>
</head>
<body>

<div style="background: var(--bg-secondary); border-radius: var(--radius-lg); padding: 1rem; width: 100%; max-width: 400px;">
<div style="max-width: 356px; margin: 0 auto;">

  <div style="display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 1.25rem; padding: 0 2px;">
    <div style="font-size: 20px; font-weight: 500; letter-spacing: 2px;">斬切</div>
    <div style="font-size: 11px; color: var(--text-secondary); letter-spacing: 1px;">N2 基本語彙</div>
  </div>

  <div style="margin-bottom: 1.25rem;">
    <div style="height: 2px; background: var(--border-tertiary); border-radius: 1px; overflow: hidden;">
      <div id="prog" style="height: 100%; width: 0%; background: var(--text-primary); transition: width 0.4s ease; border-radius: 1px;"></div>
    </div>
    <div style="display: flex; justify-content: space-between; margin-top: 5px;">
      <span style="font-size: 11px; color: var(--text-tertiary);" id="prog-lbl">0 / 6</span>
      <span style="font-size: 11px; color: var(--text-tertiary);" id="prog-pct">0%</span>
    </div>
  </div>

  <div style="position: relative; height: 370px; margin-bottom: 1.25rem;" id="card-area">
    <div style="position: absolute; inset: 0; background: var(--bg-primary); border-radius: var(--radius-lg); border: 0.5px solid var(--border-tertiary); transform: translateY(9px) translateX(5px); opacity: 0.4;"></div>
    <div style="position: absolute; inset: 0; background: var(--bg-primary); border-radius: var(--radius-lg); border: 0.5px solid var(--border-tertiary); transform: translateY(4px) translateX(2px); opacity: 0.7;"></div>

    <div id="card" style="position: absolute; inset: 0; background: var(--bg-primary); border-radius: var(--radius-lg); border: 0.5px solid var(--border-secondary); padding: 1.5rem 1.75rem; cursor: grab; overflow: hidden; touch-action: none; will-change: transform;">

      <div id="slash" style="position: absolute; top: 48%; left: -20%; width: 140%; height: 2px; background: var(--text-primary); transform: rotate(-22deg) scaleX(0); transform-origin: 0% 50%; pointer-events: none; z-index: 10;"></div>
      <div id="hint-k" style="position: absolute; top: 1.25rem; right: 1.25rem; border: 2px solid var(--text-success); color: var(--text-success); padding: 3px 10px; border-radius: var(--radius-md); font-size: 12px; font-weight: 500; opacity: 0; transform: rotate(12deg); pointer-events: none;">斬切！</div>
      <div id="hint-r" style="position: absolute; top: 1.25rem; left: 1.25rem; border: 2px solid var(--text-danger); color: var(--text-danger); padding: 3px 10px; border-radius: var(--radius-md); font-size: 12px; font-weight: 500; opacity: 0; transform: rotate(-12deg); pointer-events: none;">復習</div>

      <div style="height: 100%; display: flex; flex-direction: column;">
        <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 1rem;">
          <span id="w-type" style="font-size: 11px; color: var(--text-secondary); border: 0.5px solid var(--border-tertiary); padding: 2px 8px; border-radius: var(--radius-md);"></span>
          <span style="font-size: 11px; color: var(--text-tertiary);">N2 &nbsp;<span id="w-num" style="opacity: 0.5;"></span></span>
        </div>

        <div style="flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 6px; text-align: center;">
          <div id="w-reading" style="font-size: 14px; color: var(--text-secondary); letter-spacing: 5px;"></div>
          <div id="w-kanji" style="font-size: 54px; font-weight: 500; line-height: 1.15; letter-spacing: 5px;"></div>
          <div id="w-meaning" style="font-size: 14px; color: var(--text-secondary); margin-top: 2px; letter-spacing: 0.5px;"></div>
        </div>

        <div style="border-top: 0.5px solid var(--border-tertiary); padding-top: 1rem;">
          <div id="w-ex" style="font-size: 13px; margin-bottom: 4px; line-height: 1.7; color: var(--text-primary);"></div>
          <div id="w-exm" style="font-size: 12px; color: var(--text-secondary);"></div>
        </div>
      </div>
    </div>
  </div>

  <div id="complete-screen" style="display: none; text-align: center; padding: 3rem 1rem 1rem;">
    <div style="font-size: 36px; font-weight: 500; letter-spacing: 4px; margin-bottom: 1rem;">完了</div>
    <div style="font-size: 14px; color: var(--text-secondary); margin-bottom: 0.5rem;" id="c-msg"></div>
    <div style="font-size: 12px; color: var(--text-tertiary); margin-bottom: 2rem;" id="c-sub"></div>
    <button onclick="restart()" style="padding: 10px 28px; border-radius: var(--radius-md); border: 0.5px solid var(--border-secondary); background: transparent; font-size: 13px; color: var(--text-primary);">再スタート</button>
  </div>

  <div style="font-size: 11px; color: var(--text-tertiary); text-align: center; margin-bottom: 1rem; letter-spacing: 1px;">← スワイプ または ボタンで判定 →</div>

  <div style="display: flex; margin-bottom: 1.25rem; text-align: center;">
    <div style="flex: 1;">
      <div style="font-size: 11px; color: var(--text-secondary); margin-bottom: 4px;">斬切済み</div>
      <div style="font-size: 22px; font-weight: 500;" id="s-k">0</div>
    </div>
    <div style="width: 0.5px; background: var(--border-tertiary);"></div>
    <div style="flex: 1;">
      <div style="font-size: 11px; color: var(--text-secondary); margin-bottom: 4px;">残り</div>
      <div style="font-size: 22px; font-weight: 500;" id="s-r">6</div>
    </div>
    <div style="width: 0.5px; background: var(--border-tertiary);"></div>
    <div style="flex: 1;">
      <div style="font-size: 11px; color: var(--text-secondary); margin-bottom: 4px;">復習待ち</div>
      <div style="font-size: 22px; font-weight: 500;" id="s-v">0</div>
    </div>
  </div>

  <div id="btns" style="display: flex; gap: 10px;">
    <button onclick="doAction('review')" style="flex: 1; padding: 13px; border-radius: var(--radius-md); border: 0.5px solid var(--border-secondary); background: transparent; font-size: 13px; color: var(--text-primary);">また後で</button>
    <button onclick="doAction('known')"  style="flex: 1; padding: 13px; border-radius: var(--radius-md); border: 0.5px solid var(--border-secondary); background: transparent; font-size: 14px; font-weight: 500; color: var(--text-primary);">斬切！</button>
  </div>

</div>
</div>

<script>
const words = [
  {kanji:'曖昧', reading:'あいまい', type:'形容動詞',  meaning:'模糊的，不明确的', ex:'彼の返答は曖昧だった。',  exm:'他的回答很模糊。'},
  {kanji:'克服', reading:'こくふく', type:'他動詞',    meaning:'克服，战胜',        ex:'恐怖を克服した。',       exm:'克服了恐惧。'},
  {kanji:'把握', reading:'はあく',   type:'他動詞',    meaning:'掌握，理解',        ex:'状況を把握している。',   exm:'掌握了情况。'},
  {kanji:'概念', reading:'がいねん', type:'名詞',      meaning:'概念，理念',        ex:'抽象的な概念を学ぶ。',   exm:'学习抽象的概念。'},
  {kanji:'洗練', reading:'せんれん', type:'名詞・形動', meaning:'精炼，洗练',        ex:'洗練されたデザイン。',   exm:'精炼的设计。'},
  {kanji:'緻密', reading:'ちみつ',   type:'形容動詞',  meaning:'精密，细密',        ex:'緻密な計画を立てた。',   exm:'制定了精密的计划。'},
];

let idx=0, knownC=0, revC=0, busy=false, dragging=false, startX=0, curX=0;
const card  = document.getElementById('card');
const slash = document.getElementById('slash');
const hintK = document.getElementById('hint-k');
const hintR = document.getElementById('hint-r');

function load(w) {
  document.getElementById('w-type').textContent    = w.type;
  document.getElementById('w-reading').textContent = w.reading;
  document.getElementById('w-kanji').textContent   = w.kanji;
  document.getElementById('w-meaning').textContent = w.meaning;
  document.getElementById('w-ex').textContent      = w.ex;
  document.getElementById('w-exm').textContent     = w.exm;
  document.getElementById('w-num').textContent     = (idx + 1) + '/' + words.length;
}

function stats() {
  document.getElementById('s-k').textContent      = knownC;
  document.getElementById('s-r').textContent      = words.length - idx;
  document.getElementById('s-v').textContent      = revC;
  const p = Math.round((idx / words.length) * 100);
  document.getElementById('prog').style.width     = p + '%';
  document.getElementById('prog-lbl').textContent = idx + ' / ' + words.length;
  document.getElementById('prog-pct').textContent = p + '%';
}

function resetCard() {
  card.style.transition  = 'none';
  card.style.transform   = '';
  card.style.opacity     = '1';
  slash.style.transition = 'none';
  slash.style.transform  = 'rotate(-22deg) scaleX(0)';
  hintK.style.opacity    = '0';
  hintR.style.opacity    = '0';
  busy = false;
}

function animateIn(fromRight) {
  card.style.transition = 'none';
  card.style.transform  = 'translateX(' + (fromRight ? '60px' : '-60px') + ')';
  card.style.opacity    = '0';
  slash.style.transition = 'none';
  slash.style.transform  = 'rotate(-22deg) scaleX(0)';
  hintK.style.opacity = '0';
  hintR.style.opacity = '0';
  requestAnimationFrame(() => { requestAnimationFrame(() => {
    card.style.transition = 'transform 0.28s ease-out, opacity 0.22s';
    card.style.transform  = '';
    card.style.opacity    = '1';
    busy = false;
  }); });
}

function showComplete() {
  document.getElementById('card-area').style.display       = 'none';
  document.getElementById('btns').style.display            = 'none';
  document.getElementById('complete-screen').style.display = 'block';
  document.getElementById('c-msg').textContent = 'すべての単語を確認しました！';
  document.getElementById('c-sub').textContent = '斬切: ' + knownC + '語　　復習待ち: ' + revC + '語';
}

function restart() {
  idx = 0; knownC = 0; revC = 0;
  document.getElementById('card-area').style.display       = 'block';
  document.getElementById('btns').style.display            = 'flex';
  document.getElementById('complete-screen').style.display = 'none';
  load(words[0]); stats();
  setTimeout(resetCard, 10);
}

function doAction(type) {
  if (busy) return;
  busy = true;
  if (type === 'known') {
    slash.style.transition = 'transform 0.16s ease-out';
    slash.style.transform  = 'rotate(-22deg) scaleX(1)';
    hintK.style.opacity    = '1';
    setTimeout(() => {
      card.style.transition = 'transform 0.32s ease-in, opacity 0.32s';
      card.style.transform  = 'translateX(130%) rotate(18deg)';
      card.style.opacity    = '0';
    }, 220);
    setTimeout(() => {
      knownC++; idx++;
      if (idx >= words.length) { stats(); showComplete(); return; }
      load(words[idx]); stats(); animateIn(false);
    }, 580);
  } else {
    hintR.style.opacity   = '1';
    card.style.transition = 'transform 0.28s ease-in, opacity 0.28s';
    card.style.transform  = 'translateX(-130%) rotate(-18deg)';
    card.style.opacity    = '0';
    setTimeout(() => {
      revC++; idx++;
      if (idx >= words.length) { stats(); showComplete(); return; }
      load(words[idx]); stats(); animateIn(true);
    }, 380);
  }
}

function updateDrag() {
  card.style.transform = 'translateX(' + curX + 'px) rotate(' + (curX * 0.04) + 'deg)';
  if      (curX >  50) { hintK.style.opacity = Math.min(1, (curX  - 50) / 50) + ''; hintR.style.opacity = '0'; }
  else if (curX < -50) { hintR.style.opacity = Math.min(1, (-curX - 50) / 50) + ''; hintK.style.opacity = '0'; }
  else                 { hintK.style.opacity = '0'; hintR.style.opacity = '0'; }
}

card.addEventListener('mousedown', e => {
  if (busy) return;
  dragging = true; startX = e.clientX; curX = 0;
  card.style.cursor = 'grabbing'; card.style.transition = 'none';
});
card.addEventListener('touchstart', e => {
  if (busy) return;
  dragging = true; startX = e.touches[0].clientX; curX = 0;
  card.style.transition = 'none';
}, { passive: true });

document.addEventListener('mousemove', e => {
  if (!dragging) return;
  curX = e.clientX - startX; updateDrag();
});
document.addEventListener('touchmove', e => {
  if (!dragging) return;
  curX = e.touches[0].clientX - startX; updateDrag();
}, { passive: true });

function endDrag() {
  if (!dragging) return; dragging = false; card.style.cursor = 'grab';
  if      (curX >  75) doAction('known');
  else if (curX < -75) doAction('review');
  else {
    card.style.transition = 'transform 0.25s ease-out';
    card.style.transform  = '';
    hintK.style.opacity   = '0';
    hintR.style.opacity   = '0';
  }
  curX = 0;
}
document.addEventListener('mouseup',  endDrag);
document.addEventListener('touchend', endDrag);

load(words[0]); stats();
</script>
</body>
</html>
