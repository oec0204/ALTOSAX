[index.html](https://github.com/user-attachments/files/36491214/index.html)
# ALTOSAX
SAXOPHONE(和弦音階生成ALTO)大師練習庫
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Alto Sax Pro" />
  <title>Alto Sax Lab (Db3–C7)</title>
  <style>
    :root {
      --bg: #090d16;
      --panel: #111827;
      --border: #1f2937;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --glow: #f59e0b;
      --glow-bg: rgba(245, 158, 11, 0.22);
      --active: #10b981;
      --orange-bright: #ff7a00;
    }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      display: flex;
      justify-content: center;
      padding: 12px;
      min-height: 100vh;
    }
    .app {
      width: 100%;
      max-width: 840px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 1px solid var(--border);
      padding-bottom: 10px;
      gap: 8px;
    }
    .chord-display {
      font-size: 1.9rem;
      font-weight: 800;
      color: var(--accent);
      text-shadow: 0 0 16px rgba(56, 189, 248, 0.4);
    }
    .sub-info { font-size: 0.8rem; color: var(--muted); }
    .controls {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
    }
    @media (min-width: 640px) {
      .controls { grid-template-columns: repeat(4, 1fr); }
    }
    .ctrl {
      background: #0d1320;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 7px 9px;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }
    label {
      font-size: 0.72rem;
      color: var(--muted);
      display: flex;
      justify-content: space-between;
    }
    select, input[type="range"] {
      width: 100%;
      background: #172033;
      color: var(--text);
      border: 1px solid #2d3b59;
      border-radius: 6px;
      padding: 5px;
      font-size: 0.85rem;
    }
    .tones-bar {
      background: rgba(255, 122, 0, 0.2);
      border: 2px solid var(--orange-bright);
      border-radius: 12px;
      padding: 12px 16px;
      display: flex;
      flex-direction: row;
      flex-wrap: nowrap;
      align-items: center;
      gap: 14px;
      overflow-x: auto;
      white-space: nowrap;
      box-shadow: 0 0 22px rgba(255, 122, 0, 0.35);
    }
    /* 組成音最前方標準和弦記號：根音放大加粗，和弦後綴標準緊貼 */
    .tones-chord-badge {
      background: #ff7a00;
      color: #090d16;
      padding: 6px 16px;
      border-radius: 10px;
      display: inline-flex;
      align-items: baseline;
      flex-shrink: 0;
      line-height: 1.1;
      letter-spacing: 0.3px;
    }
    .chord-root-big {
      font-size: 2.25rem;
      font-weight: 900;
      color: #05080f;
    }
    .chord-quality-std {
      font-size: 1.45rem;
      font-weight: 800;
      color: #090d16;
      margin-left: 1px;
    }
    .tones-bar-list {
      display: flex;
      flex-direction: row;
      flex-wrap: nowrap;
      align-items: center;
      gap: 14px;
      font-size: 1.7rem;
      font-weight: 900;
      color: #ff9e00;
      text-shadow: 0 0 14px rgba(255, 136, 0, 0.65);
      letter-spacing: 0.6px;
    }
    .tone-pill {
      background: rgba(255, 122, 0, 0.32);
      border: 2px solid #ffaa00;
      color: #ffea00;
      padding: 6px 14px;
      border-radius: 10px;
      font-size: 1.65rem;
      font-weight: 900;
      flex-shrink: 0;
      text-shadow: 0 2px 8px rgba(0, 0, 0, 0.65);
    }
    .lights-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(72px, 1fr));
      gap: 8px;
      max-height: 210px;
      overflow-y: auto;
      padding: 2px;
    }
    .note-card {
      background: #0d1320;
      border: 1.5px solid #1e293b;
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 12px 4px;
      transition: all 0.12s ease;
    }
    .note-card.lit {
      border-color: var(--glow);
      background: var(--glow-bg);
      box-shadow: 0 0 14px rgba(245, 158, 11, 0.35);
    }
    .note-card.step-active {
      border-color: var(--active);
      background: rgba(16, 185, 129, 0.38);
      box-shadow: 0 0 22px rgba(16, 185, 129, 0.85);
      transform: scale(1.05);
    }
    .note-label { font-size: 1.2rem; font-weight: 800; color: #fff; }
    .matrix-wrap {
      border-top: 1px solid var(--border);
      padding-top: 10px;
      overflow-x: auto;
    }
    .matrix-title {
      font-size: 0.75rem;
      color: var(--muted);
      margin-bottom: 6px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }
    .matrix-grid {
      display: grid;
      grid-template-columns: repeat(12, minmax(46px, 1fr));
      grid-template-rows: repeat(4, 1fr);
      gap: 4px;
      min-width: 580px;
    }
    .cell {
      background: #0c111d;
      border: 1px solid #1e293b;
      border-radius: 5px;
      padding: 8px 2px;
      text-align: center;
      font-size: 0.75rem;
      font-weight: 700;
      color: #64748b;
      transition: all 0.1s ease;
      user-select: none;
    }
    .cell.in-pattern {
      border-color: var(--glow);
      background: rgba(245, 158, 11, 0.22);
      color: #fde68a;
    }
    .cell.current-note {
      border-color: var(--active);
      background: var(--active);
      color: #031911;
      box-shadow: 0 0 14px rgba(16, 185, 129, 0.9);
      transform: scale(1.06);
    }
    .actions {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      padding-top: 4px;
    }
    button {
      padding: 14px 8px;
      border-radius: 10px;
      border: none;
      font-weight: 800;
      font-size: 0.98rem;
      cursor: pointer;
      box-shadow: 0 4px 12px rgba(0,0,0,0.3);
    }
    button:active { transform: scale(0.97); }
    .btn-gen { background: var(--accent); color: #05131f; }
    .btn-play { background: var(--active); color: #041d15; }
    .btn-stop { background: #ef4444; color: #ffffff; }
  </style>
</head>
<body>
  <div class="app">
    <div class="header">
      <div>
        <div class="chord-display" id="chordSymbol">C7</div>
        <div class="sub-info">Db3 – C7 (48音全音域) · 末音換氣停頓 <span id="holdBadge">1.0</span> 秒</div>
      </div>
      <div style="text-align:right">
        <div class="sub-info">換題倒數</div>
        <div style="font-weight:700;color:#fbbf24" id="roundCounter">剩餘 2 輪</div>
      </div>
    </div>

    <div class="controls">
      <div class="ctrl">
        <label>移調記譜 (Key)</label>
        <select id="pitchMode">
          <option value="concert">(實際音高 Db3–C7)</option>
          <option value="eb">Alto Sax E♭ (移調記譜)</option>
        </select>
      </div>

      <div class="ctrl">
        <label>和弦根音 (Root)</label>
        <select id="rootSelect">
          <option value="random">隨機根音 (Random)</option>
        </select>
      </div>

      <div class="ctrl">
        <label>和弦類型 (Chord Type)</label>
        <select id="chordTypeSelect">
          <option value="無">無</option>
          <option value="random">隨機和弦類型</option>
          <option value="Maj7">Maj7</option>
          <option value="Maj9">Maj9</option>
          <option value="Maj11">Maj11</option>
          <option value="Maj13">Maj13</option>
          <option value="Maj7#11">Maj7#11</option>
          <option value="6">6 (Dominant 6)</option>
          <option value="6/9">6/9 (Dominant 6/9)</option>
          <option value="7">7 (Dominant 7)</option>
          <option value="7#5">7#5 (Dominant 7#5)</option>
          <option value="7alt">7alt (Altered)</option>
          <option value="7b9">7b9</option>
          <option value="m6">m6</option>
          <option value="m7">m7</option>
          <option value="m9">m9</option>
          <option value="m11">m11</option>
          <option value="m13">m13</option>
          <option value="m7b5">m7b5 (Half-Dim)</option>
          <option value="dim7">dim7</option>
          <option value="mMaj7">m(Maj7)</option>
          <option value="sus2">sus2</option>
          <option value="sus4">sus4</option>
        </select>
      </div>

      <div class="ctrl">
        <label>和弦轉位 (Inversion)</label>
        <select id="inversionSelect">
          <option value="0">原位 (Root)</option>
          <option value="1">第一轉位 (1st)</option>
          <option value="2">第二轉位 (2nd)</option>
          <option value="3">第三轉位 (3rd)</option>
          <option value="random">隨機轉位</option>
        </select>
      </div>

      <div class="ctrl">
        <label>大師練習庫</label>
        <select id="categorySelect">
          <option value="parker">Charlie Parker Patterns</option>
          <option value="coltrane_dim">John Coltrane Diminished Patterns</option>
          <option value="slonimsky">Slonimsky Patterns</option>
          <option value="modes">7 Modes (七種調式音階)</option>
          <option value="cat_random">隨機(Db3~C7內隨機爬上或爬下)</option>
          <option value="cat_none">(無)</option>
        </select>
      </div>

      <div class="ctrl">
        <label>大師音型庫細項</label>
        <select id="patternSelect">
          <option value="none">無 (依照練習庫類別)</option>
          <option value="random">隨機音型 (Random)</option>
        </select>
      </div>

      <div class="ctrl">
        <label>進行型態 (上/下/折疊型)</label>
        <select id="shapeSelect">
          <option value="up">上行型 (Ascending)</option>
          <option value="down">下行型 (Descending)</option>
          <option value="fold_up">折疊型：上折 (1-3-2-4-3-5)</option>
          <option value="fold_down">折疊型：下折 (高往低折返)</option>
        </select>
      </div>

      <div class="ctrl">
        <label>組成音數量 <span id="noteCountVal">16 音</span></label>
        <input type="range" id="noteCount" min="3" max="60" value="16" />
      </div>

      <div class="ctrl">
        <label>跑馬燈方向</label>
        <select id="dirSelect">
          <option value="shuttle">折返跑 (最低Root至最高再折返)</option>
          <option value="up">上行 (Ascending)</option>
          <option value="down">下行 (Descending)</option>
        </select>
      </div>

      <div class="ctrl">
        <label>速度 <span id="bpmVal">140 BPM</span></label>
        <input type="range" id="bpmRange" min="60" max="260" value="140" />
      </div>

      <div class="ctrl">
        <label>末音換氣停留 <span id="endHoldVal">1.0 秒</span></label>
        <input type="range" id="endHoldRange" min="0" max="3.0" step="0.1" value="1.0" />
      </div>

      <div class="ctrl">
        <label>幾輪自動換題 <span id="autoRoundVal">2 輪</span></label>
        <input type="range" id="autoRound" min="1" max="16" value="2" />
      </div>

      <div class="ctrl">
        <label>音域排列</label>
        <select id="spreadSelect">
          <option value="asc_root">上行 (最低Root爬到最高)</option>
          <option value="desc_root">下行 (最高和弦內音往下到最低Root)</option>
          <option value="none">無 (Db3~C7內所有和弦內音)</option>
          <option value="random">隨機 (Db3~C7內和弦內音隨機爬上或爬下)</option>
        </select>
      </div>
    </div>

    <!-- 最前方補上標準和弦記號，根音字體放大顯示 -->
    <div class="tones-bar">
      <div class="tones-chord-badge" id="tonesChordBadge">
        <span class="chord-root-big">C</span><span class="chord-quality-std">7</span>
      </div>
      <div class="tones-bar-list" id="allTonesList"></div>
    </div>

    
    <div class="matrix-wrap">
      <div class="matrix-title">
        <span>ALTO 薩克斯風全音域矩陣 (4×12=48 · 由左往右、由下往上)</span>
        <span id="statusText">就緒</span>
      </div>
      <div class="matrix-grid" id="matrixGrid"></div>
    </div>

    <div class="actions">
      <button type="button" class="btn-gen" id="btnGen">換題 / 亮燈</button>
      <button type="button" class="btn-play" id="btnPlay">▶ 跑馬燈播放</button>
      <button type="button" class="btn-stop" id="btnStop">■ 停止</button>
    </div>
  </div>

  <script>
    const NOTE_NAMES = ["C", "Db", "D", "E♭", "E", "F", "F#", "G", "Ab", "A", "B♭", "B"];
    const MIN_MIDI = 49; // Db3
    const MAX_MIDI = 96; // C7

    const CHORD_TYPES = {
      "Maj7": [0, 4, 7, 11],
      "Maj9": [0, 4, 7, 11, 14], 
      "Maj11": [0, 4, 7, 11, 17],
      "Maj13": [0, 4, 7, 11, 21], 
      "Maj7#11": [0, 4, 7, 11, 14, 18, 21],
      "6": [0, 4, 7, 9],
      "6/9": [0, 4, 7, 9, 14],
      "7": [0, 4, 7, 10],
      "7#5": [0, 4,,6, 7, 10],
      "7alt": [0, 4, 10, 13, 15, 18, 20],
      "7b9": [0, 4, 7, 10, 13],
      "m6": [0, 3, 7, 9],
      "m7": [0, 3, 7, 10],
      "m11": [0, 3, 7, 10, 14, 17],
      "m13": [0, 2, 3, 5, 7, 9, 10, 21],
      "m7b5": [0, 3, 6, 10],
      "dim7": [0, 3, 6, 9],
      "mMaj7": [0, 3, 7, 11],
      "sus2": [0, 2, 7],
      "sus4": [0, 4, 5],
    };

    const CHORD_13_MAP = {
      "Maj7": [0, 4, 7, 11, 14, 17, 21],
      "Maj9": [0, 4, 7, 11, 14], 
      "Maj11": [0, 4, 7, 11, 17],
      "Maj13": [0, 4, 7, 11, 21],  
      "Maj7#11": [0, 4, 7, 11, 14, 18, 21],
      "6": [0, 4, 7, 9],
      "6/9": [0, 4, 7, 9, 14],
      "7": [0, 4, 7, 10, 14, 17, 21],
      "7#5": [0, 4,,6, 7, 10],
      "7alt": [0, 4, 8, 10, 13, 18, 20],
      "7b9": [0, 4, 7, 10, 13, 17, 21],
      "m6": [0, 3, 7, 9],
      "m7": [0, 3, 7, 10, 14, 17, 21],
      "m11": [0, 3, 7, 10, 14, 17, 21],
      "m13": [0, 2, 3, 5, 7, 9, 10, 21],
      "m7b5": [0, 3, 6, 10, 14, 17, 20],
      "dim7": [0, 3, 6, 9, 14, 17, 20],
      "mMaj7": [0, 3, 7, 11, 14, 17, 21],
      "sus2": [0, 2, 7],
      "sus4": [0, 4, 5],
    };

    const CHORD_SCALE_MAP = {
      "Maj7": [0, 2, 4, 5, 7, 9, 11],
      "Maj9": [0, 4, 7, 11, 14], 
      "Maj11": [0, 4, 7, 11, 17],
      "Maj13": [0, 4, 7, 11, 21],     
      "Maj7#11": [0, 2, 4, 6, 7, 9, 11], 
      "6": [0, 4, 7, 10],
      "6/9": [0, 4, 7, 9, 14],   
      "7": [0, 2, 4, 5, 7, 9, 10],
      "7#5": [0, 4,,6, 7, 10],
      "7alt": [0, 1, 3, 4, 6, 8, 10],
      "7b9": [0, 1, 4, 5, 7, 8, 10],
      "m6": [0, 3, 7, 9],   
      "m7": [0, 2, 3, 5, 7, 9, 10],
      "m11": [0, 2, 3, 5, 7, 9, 10],
      "m13": [0, 2, 3, 5, 7, 9, 10, 21],
      "m7b5": [0, 1, 3, 5, 6, 8, 10],
      "dim7": [0, 2, 3, 5, 6, 8, 9],
      "mMaj7": [0, 2, 3, 5, 7, 9, 11],
      "sus2": [0, 2, 7],
      "sus4": [0, 4, 5], 
    };

        const PATTERNS = [
      { id: "p_bebop7", cat: "parker", name: "Parker Bebop Dom7", chordQuality: "7", intervals: [0, 2, 4, 5, 7, 9, 10, 11] },
      { id: "p_bebop6", cat: "parker", name: "Parker Bebop Maj6", chordQuality: "Maj6", intervals: [0, 2, 4, 5, 7, 8, 9, 11] },
      { id: "p_enclosure", cat: "parker", name: "Parker Chromatic Enclosure", chordQuality: "Maj7", intervals: [0, 4, 7, 11, 13, 11, 10, 7] },
      { id: "p_honeysuckle", cat: "parker", name: "Parker 3-5-7-9 Honeysuckle", chordQuality: "m7", intervals: [4, 7, 10, 14, 12, 10, 7, 4] },
      { id: "p_ornithology", cat: "parker", name: "Parker Ornithology Cell", chordQuality: "Maj7", intervals: [0, 2, 4, 7, 11, 9, 7, 4] },

      { id: "cd_wh", cat: "coltrane_dim", name: "Coltrane Whole-Half Dim", chordQuality: "dim7", intervals: [0, 2, 3, 5, 6, 8, 9, 11] },
      { id: "cd_hw", cat: "coltrane_dim", name: "Coltrane Half-Whole DomDim", chordQuality: "7b9", intervals: [0, 1, 3, 4, 6, 7, 9, 10] },
      { id: "cd_cell1", cat: "coltrane_dim", name: "Coltrane Dim 1-2-3-5 Cell", chordQuality: "dim7", intervals: [0, 2, 3, 6, 3, 5, 6, 9] },
      { id: "cd_triad_pair", cat: "coltrane_dim", name: "Coltrane Dim Major Triad Pair", chordQuality: "7b9", intervals: [0, 4, 7, 3, 7, 10, 6, 10] },
      { id: "cd_4note_seq", cat: "coltrane_dim", name: "Coltrane Minor 3rd Cycle", chordQuality: "dim7", intervals: [0, 3, 6, 9, 12, 9, 6, 3] },

      { id: "s_tri1", cat: "slonimsky", name: "Slonimsky Tritone +1 Infra", chordQuality: "7alt", intervals: [0, 1, 6, 7] },
      { id: "s_tri2", cat: "slonimsky", name: "Slonimsky Tritone +2 Ultra", chordQuality: "7#11", intervals: [0, 2, 6, 8] },
      { id: "s_dit1", cat: "slonimsky", name: "Slonimsky Ditone +1 Interp", chordQuality: "Maj7#5", intervals: [0, 1, 4, 5, 8, 9] },
      { id: "s_dit2", cat: "slonimsky", name: "Slonimsky Ditone +2 Ultra", chordQuality: "7#11", intervals: [0, 4, 6, 8, 10] },
      { id: "s_sesq", cat: "slonimsky", name: "Slonimsky Sesquitone Interp", chordQuality: "dim7", intervals: [0, 2, 3, 5, 6, 8, 9, 11] },
      { id: "s_quad", cat: "slonimsky", name: "Slonimsky Quadritone +1", chordQuality: "Maj7#5", intervals: [0, 1, 4, 5, 8, 9, 12] },

      { id: "m_ionian", cat: "modes", name: "1. Ionian (自然大調)", chordQuality: "Maj7", intervals: [0, 2, 4, 5, 7, 9, 11] },
      { id: "m_dorian", cat: "modes", name: "2. Dorian (多利安)", chordQuality: "m7", intervals: [0, 2, 3, 5, 7, 9, 10] },
      { id: "m_phrygian", cat: "modes", name: "3. Phrygian (弗里吉安)", chordQuality: "m7", intervals: [0, 1, 3, 5, 7, 8, 10] },
      { id: "m_lydian", cat: "modes", name: "4. Lydian (利底亞)", chordQuality: "Maj7#11", intervals: [0, 2, 4, 6, 7, 9, 11] },
      { id: "m_mixolydian", cat: "modes", name: "5. Mixolydian (混合利底亞)", chordQuality: "7", intervals: [0, 2, 4, 5, 7, 9, 10] },
      { id: "m_aeolian", cat: "modes", name: "6. Aeolian (自然小調)", chordQuality: "m7", intervals: [0, 2, 3, 5, 7, 8, 10] },
      { id: "m_locrian", cat: "modes", name: "7. Locrian (洛克里安)", chordQuality: "m7b5", intervals: [0, 1, 3, 5, 6, 8, 10] }
    ];

    let sequenceNotes = [];
    let playQueue = [];
    let queueIdx = 0;
    let isPlaying = false;
    let playSessionId = 0;
    let stepTimer = null;
    let roundsLeft = 2;
    let circleRoot = 0;
    let audioCtx = null;
    let activeOsc = null;

    const rootSelect = document.getElementById("rootSelect");
    NOTE_NAMES.forEach((n, i) => {
      const opt = document.createElement("option");
      opt.value = i;
      opt.textContent = n;
      rootSelect.appendChild(opt);
    });

       function populatePatternSelect() {
      const cat = document.getElementById("categorySelect").value;
      const patSelect = document.getElementById("patternSelect");
      patSelect.innerHTML = `
        <option value="none">無 (依照練習庫類別)</option>
        <option value="random">隨機音型 (Random)</option>
      `;

      const list = PATTERNS.filter(p => p.cat === cat);
      if (list.length > 0) {
        list.forEach(p => {
          const opt = document.createElement("option");
          opt.value = p.id;
          opt.textContent = p.name;
          patSelect.appendChild(opt);
        });
      }
    }


    function stopCurrentTone() {
      if (activeOsc) {
        try {
          activeOsc.stop();
          activeOsc.disconnect();
        } catch (e) {}
        activeOsc = null;
      }
    }

    function playTone(midi, dur = 0.25) {
      stopCurrentTone();
      if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      if (audioCtx.state === "suspended") audioCtx.resume();
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = "triangle";
      osc.frequency.value = 440 * Math.pow(2, (midi - 69) / 12);
      gain.gain.setValueAtTime(0.18, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + dur);
      activeOsc = osc;
    }

    function formatMidi(midi) {
      const offset = document.getElementById("pitchMode").value === "eb" ? 9 : 0;
      const m = midi + offset;
      const pc = ((m % 12) + 12) % 12;
      const name = NOTE_NAMES[pc];
      const oct = Math.floor(m / 12) - 1;
      return { name, oct, full: `${name}${oct}` };
    }

    function buildMatrix() {
      const grid = document.getElementById("matrixGrid");
      grid.innerHTML = "";
      for (let r = 3; r >= 0; r--) {
        for (let c = 0; c < 12; c++) {
          const midi = MIN_MIDI + r * 12 + c;
          const info = formatMidi(midi);
          const cell = document.createElement("div");
          cell.className = "cell";
          cell.dataset.midi = midi;
          cell.textContent = info.full;
          cell.onclick = () => {
            playTone(midi, 0.35);
            highlightActiveMidi(midi);
          };
          grid.appendChild(cell);
        }
      }
    }

    function highlightActiveMidi(activeMidi) {
      const patternSet = new Set(sequenceNotes);
      document.querySelectorAll(".cell").forEach(cell => {
        const m = parseInt(cell.dataset.midi, 10);
        cell.classList.toggle("in-pattern", patternSet.has(m));
        cell.classList.toggle("current-note", m === activeMidi);
      });
      document.querySelectorAll(".note-card").forEach(card => {
        const m = parseInt(card.dataset.midi, 10);
        card.classList.toggle("step-active", m === activeMidi);
      });
    }

    function applyShapeTransform(scalePool, shapeType, count) {
      if (!scalePool.length) return [];
      const sorted = [...scalePool].sort((a, b) => a - b);
      if (shapeType === "down") {
        return sorted.slice().reverse().slice(0, count);
      }
      if (shapeType === "fold_up") {
        const res = [];
        for (let i = 0; i < sorted.length && res.length < count; i++) {
          res.push(sorted[i]);
          if (i + 2 < sorted.length && res.length < count) {
            res.push(sorted[i + 2]);
          }
        }
        return res.slice(0, count);
      }
      if (shapeType === "fold_down") {
        const desc = sorted.slice().reverse();
        const res = [];
        for (let i = 0; i < desc.length && res.length < count; i++) {
          res.push(desc[i]);
          if (i + 2 < desc.length && res.length < count) {
            res.push(desc[i + 2]);
          }
        }
        return res.slice(0, count);
      }
      return sorted.slice(0, count);
    }

    function generateExercise(advanceCircle = false) {
      const cat = document.getElementById("categorySelect").value;
      const selectedPatId = document.getElementById("patternSelect").value;
      const shapeType = document.getElementById("shapeSelect").value;
      const count = parseInt(document.getElementById("noteCount").value, 10);
      const spread = document.getElementById("spreadSelect").value;
      const chordChoice = document.getElementById("chordTypeSelect").value;

      let rootPc;
      if (cat === "circle5" || cat === "circle4") {
        if (!advanceCircle && rootSelect.value !== "random") {
          circleRoot = parseInt(rootSelect.value, 10);
        }
        rootPc = circleRoot;
        if (advanceCircle) {
          circleRoot = (circleRoot + (cat === "circle5" ? 7 : 5)) % 12;
          rootPc = circleRoot;
        }
      } else {
        rootPc = rootSelect.value === "random"
          ? Math.floor(Math.random() * 12)
          : parseInt(rootSelect.value, 10);
      }

      const chordKeys = Object.keys(CHORD_TYPES);
      const activeChordKey = chordChoice === "random"
        ? chordKeys[Math.floor(Math.random() * chordKeys.length)]
        : chordChoice;

      let patName = "";
      let standardChordQuality = activeChordKey;
      let baseIntervals = [];

      const isRangeCat = ["cat_asc_root", "cat_stepwise_mode", "cat_none", "cat_random"].includes(cat);

      if (selectedPatId === "CHORD") {
        const cTag = cat === "circle5" ? " [五度圈]" : cat === "circle4" ? " [四度圈]" : "";
        patName = `${activeChordKey} CHORD (1-3-5-7-9-11-13)${cTag}`;
        standardChordQuality = activeChordKey;
        baseIntervals = [...CHORD_13_MAP[activeChordKey]];
      } else if (selectedPatId === "SCALE") {
        const cTag = cat === "circle5" ? " [五度圈]" : cat === "circle4" ? " [四度圈]" : "";
        patName = `${activeChordKey} SCALE (1-2-3-4-5-6-7)${cTag}`;
        standardChordQuality = activeChordKey;
        baseIntervals = [...CHORD_SCALE_MAP[activeChordKey]];
      } else if (selectedPatId === "none" || selectedPatId === "random") {
        if (cat === "circle5" || cat === "circle4") {
          const chosenType = chordChoice === "random" ? "7" : chordChoice;
          patName = `${chosenType} [${cat === "circle5" ? "五度圈" : "四度圈"}]`;
          standardChordQuality = chosenType;
          baseIntervals = [...CHORD_TYPES[chosenType]];
        } else if (isRangeCat) {
          patName = activeChordKey;
          standardChordQuality = activeChordKey;
          baseIntervals = [...CHORD_TYPES[activeChordKey]];
        } else {
          const pool = PATTERNS.filter(p => p.cat === cat);
          const pat = pool[Math.floor(Math.random() * pool.length)];
          patName = ` ${pat.name}`;
          standardChordQuality = pat.chordQuality || activeChordKey;
          baseIntervals = [...pat.intervals];
        }
      } else {
        if (selectedPatId.startsWith("chord_")) {
          const cKey = selectedPatId.replace("chord_", "");
          patName = cat === "circle5" ? `${cKey} [五度圈]` : cat === "circle4" ? `${cKey} [四度圈]` : cKey;
          standardChordQuality = cKey;
          baseIntervals = [...CHORD_TYPES[cKey]];
        } else {
          const found = PATTERNS.find(p => p.id === selectedPatId) || PATTERNS[0];
          patName = ` ${found.name}`;
          standardChordQuality = found.chordQuality || activeChordKey;
          baseIntervals = [...found.intervals];
        }
      }

      let invVal = document.getElementById("inversionSelect").value;
      let inv = invVal === "random" ? Math.floor(Math.random() * 4) : parseInt(invVal, 10);
      if (inv > 0 && baseIntervals.length > inv) {
        const head = baseIntervals.slice(0, inv).map(x => x + 12);
        baseIntervals = baseIntervals.slice(inv).concat(head);
      }

      const displayRoot = formatMidi(60 + rootPc);
      const invSuffix = inv > 0 ? ` / Inv${inv}` : "";
      const chordTitle = `${displayRoot.name}${patName}${invSuffix}`;

      // 標準和弦記號：根音放大 + 標準和弦性質（如 Cmaj7, E♭7alt, B♭m7b5）
      const badgeEl = document.getElementById("tonesChordBadge");
      badgeEl.innerHTML = `<span class="chord-root-big">${displayRoot.name}</span><span class="chord-quality-std">${standardChordQuality}</span>`;

      const tonesListEl = document.getElementById("allTonesList");
      tonesListEl.innerHTML = "";
      const seenPc = new Set();
      baseIntervals.forEach(iv => {
        const m = 60 + rootPc + iv;
        const info = formatMidi(m);
        if (!seenPc.has(info.name)) {
          seenPc.add(info.name);
          const pill = document.createElement("span");
          pill.className = "tone-pill";
          pill.textContent = info.name;
          tonesListEl.appendChild(pill);
        }
      });

      let lowestRoot = MIN_MIDI;
      while (lowestRoot % 12 !== rootPc) lowestRoot++;

      const allowedPcSet = new Set(baseIntervals.map(iv => ((rootPc + iv) % 12 + 12) % 12));
      const allInRangeNotes = [];
      for (let m = MIN_MIDI; m <= MAX_MIDI; m++) {
        if (allowedPcSet.has(m % 12)) {
          allInRangeNotes.push(m);
        }
      }

      const fromLowestRootPool = [];
      let octShift = 0;
      while (lowestRoot + octShift * 12 <= MAX_MIDI + 12) {
        for (let iv of baseIntervals) {
          const m = lowestRoot + iv + octShift * 12;
          if (m >= MIN_MIDI && m <= MAX_MIDI && !fromLowestRootPool.includes(m)) {
            fromLowestRootPool.push(m);
          }
        }
        octShift++;
      }
      fromLowestRootPool.sort((a, b) => a - b);

      const effectiveMode = isRangeCat ? cat.replace("cat_", "") : spread;

      let notes = [];
      if (effectiveMode === "asc_root") {
        notes = fromLowestRootPool.slice(0, count);
      } else if (effectiveMode === "stepwise_mode") {
        const descToRoot = allInRangeNotes
          .filter(m => m >= lowestRoot)
          .sort((a, b) => b - a);
        const ascFromRoot = allInRangeNotes
          .filter(m => m > lowestRoot)
          .sort((a, b) => a - b);
        notes = descToRoot.concat(ascFromRoot).slice(0, count);
      } else if (effectiveMode === "desc_root") {
        const descToRoot = allInRangeNotes
          .filter(m => m >= lowestRoot)
          .sort((a, b) => b - a);
        notes = descToRoot.slice(0, count);
      } else if (effectiveMode === "none") {
        notes = applyShapeTransform(allInRangeNotes, shapeType, count);
      } else {
        let prevMidi = null;
        for (let i = 0; i < count; i++) {
          let poolC = allInRangeNotes.filter(m => prevMidi === null || (Math.abs(m - prevMidi) <= 12 && m !== prevMidi));
          if (!poolC.length) poolC = allInRangeNotes;
          const chosen = poolC[Math.floor(Math.random() * poolC.length)];
          prevMidi = chosen;
          notes.push(chosen);
        }
      }

      sequenceNotes = notes;
      buildPlayQueue();
      roundsLeft = parseInt(document.getElementById("autoRound").value, 10);

      document.getElementById("chordSymbol").textContent = chordTitle;
      document.getElementById("roundCounter").textContent = `剩餘 ${roundsLeft} 輪`;

      renderCards();
      highlightActiveMidi(-1);
    }

    function buildPlayQueue() {
      const dir = document.getElementById("dirSelect").value;
      if (dir === "up") {
        playQueue = [...sequenceNotes];
      } else if (dir === "down") {
        playQueue = [...sequenceNotes].reverse();
      } else {
        const asc = [...sequenceNotes];
        const desc = asc.slice(0, -1).reverse();
        playQueue = asc.concat(desc);
      }
      queueIdx = 0;
    }

    function renderCards() {
      const grid = document.getElementById("lightsGrid");
      grid.innerHTML = "";
      sequenceNotes.forEach(midi => {
        const info = formatMidi(midi);
        const card = document.createElement("div");
        card.className = "note-card lit";
        card.dataset.midi = midi;
        card.innerHTML = `<div class="note-label">${info.full}</div>`;
        card.onclick = () => {
          playTone(midi, 0.35);
          highlightActiveMidi(midi);
        };
        grid.appendChild(card);
      });
    }

    function scheduleNextStep(sessionId) {
      if (!isPlaying || sessionId !== playSessionId || !playQueue.length) return;
      const bpm = parseInt(document.getElementById("bpmRange").value, 10);
      const baseMs = Math.round(60000 / bpm);
      const endHoldSec = parseFloat(document.getElementById("endHoldRange").value);

      const midi = playQueue[queueIdx];
      const isLastNote = queueIdx === playQueue.length - 1;
      const holdMs = isLastNote ? Math.max(baseMs, Math.round(endHoldSec * 1000)) : baseMs;

      highlightActiveMidi(midi);
      playTone(midi, Math.min(2.5, (holdMs / 1000) * 0.88));
      document.getElementById("statusText").textContent = isLastNote && endHoldSec > 0
        ? `末音換氣停留 ${endHoldSec.toFixed(1)} 秒...`
        : "跑馬燈播放中...";

      stepTimer = setTimeout(() => {
        if (!isPlaying || sessionId !== playSessionId) return;
        queueIdx++;
        if (queueIdx >= playQueue.length) {
          queueIdx = 0;
          roundsLeft--;
          if (roundsLeft <= 0) {
            generateExercise(true);
          } else {
            document.getElementById("roundCounter").textContent = `剩餘 ${roundsLeft} 輪`;
          }
        }
        scheduleNextStep(sessionId);
      }, holdMs);
    }

    function startPlayback() {
      stopPlayback();
      buildPlayQueue();
      isPlaying = true;
      playSessionId++;
      scheduleNextStep(playSessionId);
    }

    function stopPlayback() {
      isPlaying = false;
      playSessionId++;
      if (stepTimer) {
        clearTimeout(stepTimer);
        stepTimer = null;
      }
      stopCurrentTone();
      highlightActiveMidi(-1);
      document.getElementById("statusText").textContent = "已停止";
    }

    document.getElementById("btnGen").onclick = () => {
      generateExercise(true);
      if (isPlaying) startPlayback();
    };
    document.getElementById("btnPlay").onclick = startPlayback;
    document.getElementById("btnStop").onclick = stopPlayback;

    document.getElementById("categorySelect").onchange = () => {
      populatePatternSelect();
      generateExercise(false);
      if (isPlaying) startPlayback();
    };

    ["pitchMode", "rootSelect", "chordTypeSelect", "inversionSelect", "patternSelect", "shapeSelect", "spreadSelect"].forEach(id => {
      document.getElementById(id).onchange = () => {
        buildMatrix();
        generateExercise(false);
        if (isPlaying) startPlayback();
      };
    });

    document.getElementById("dirSelect").onchange = () => {
      buildPlayQueue();
      if (isPlaying) startPlayback();
    };

    document.getElementById("noteCount").oninput = (e) => {
      document.getElementById("noteCountVal").textContent = `${e.target.value} 音`;
      generateExercise(false);
      if (isPlaying) startPlayback();
    };
    document.getElementById("bpmRange").oninput = (e) => {
      document.getElementById("bpmVal").textContent = `${e.target.value} BPM`;
    };
    document.getElementById("endHoldRange").oninput = (e) => {
      const val = parseFloat(e.target.value).toFixed(1);
      document.getElementById("endHoldVal").textContent = `${val} 秒`;
      document.getElementById("holdBadge").textContent = val;
    };
    document.getElementById("autoRound").oninput = (e) => {
      document.getElementById("autoRoundVal").textContent = `${e.target.value} 輪`;
      roundsLeft = parseInt(e.target.value, 10);
      document.getElementById("roundCounter").textContent = `剩餘 ${roundsLeft} 輪`;
    };

    populatePatternSelect();
    buildMatrix();
    generateExercise(false);
  </script>
</body>
</html>
