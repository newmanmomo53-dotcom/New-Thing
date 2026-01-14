<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Newman Robot</title>
  <style>
    /* ====== Base layout ====== */
    : root {
      --bg: #0f1220;
      --panel: #171a2b;
      --accent: #6ee7ff;
      --accent-2: #a78bfa;
      --text: #e6e8ef;
      --muted: #9aa0b4;
      --danger: #ff6b6b;
      --success: #4ade80;
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, "Helvetica Neue", Arial, "Noto Sans", sans-serif;
      background: radial-gradient(1200px 600px at 20% 10%, #12152a 0%, var(--bg) 60%);
      color: var(--text);
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 24px;
    }

    .app {
      width: 100%;
      max-width: 900px;
      background: linear-gradient(180deg, #1b1f33 0%, var(--panel) 100%);
      border: 1px solid #232742;
      border-radius: 16px;
      box-shadow: 0 20px 60px rgba(0,0,0,0.35), inset 0 1px 0 rgba(255,255,255,0.04);
      overflow: hidden;
    }

    /* ====== Header / Robot display ====== */
    .header {
      display: grid;
      grid-template-columns: 220px 1fr;
      gap: 24px;
      padding: 24px;
      border-bottom: 1px solid #232742;
      background:
        radial-gradient(600px 200px at 10% 0%, rgba(167,139,250,0.15) 0%, transparent 60%),
        radial-gradient(600px 200px at 90% 0%, rgba(110,231,255,0.12) 0%, transparent 60%);
    }

    .robot {
      position: relative;
      background: #12162a;
      border: 1px solid #2a2f52;
      border-radius: 16px;
      padding: 16px;
      display: grid;
      place-items: center;
      overflow: hidden;
    }

    /* Robot body */
    .bot-body {
      width: 160px;
      height: 180px;
      background: linear-gradient(180deg, #1f2442 0%, #151a33 100%);
      border: 2px solid #2a2f52;
      border-radius: 18px;
      position: relative;
      box-shadow: 0 8px 24px rgba(0,0,0,0.35), inset 0 1px 0 rgba(255,255,255,0.05);
    }

    /* Antenna */
    .antenna {
      position: absolute;
      top: -22px;
      left: 50%;
      transform: translateX(-50%);
      width: 6px;
      height: 22px;
      background: #2a2f52;
      border-radius: 3px;
    }
    .antenna::after {
      content: "";
      position: absolute;
      top: -8px;
      left: 50%;
      transform: translateX(-50%);
      width: 14px;
      height: 14px;
      background: radial-gradient(circle at 50% 50%, var(--accent) 0%, #1b1f33 70%);
      border: 2px solid #2a2f52;
      border-radius: 50%;
      box-shadow: 0 0 12px rgba(110,231,255,0.6);
      animation: pulse 2.2s ease-in-out infinite;
    }

    /* Eyes */
    .eyes {
      position: absolute;
      top: 42px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      gap: 18px;
    }
    .eye {
      width: 26px;
      height: 26px;
      background: radial-gradient(circle at 40% 40%, #0b0e1f 0%, #0b0e1f 40%, #1b2142 100%);
      border: 2px solid #2a2f52;
      border-radius: 50%;
      position: relative;
      overflow: hidden;
    }
    .eye::after {
      content: "";
      position: absolute;
      top: 6px;
      left: 6px;
      width: 14px;
      height: 14px;
      background: radial-gradient(circle at 50% 50%, var(--accent-2) 0%, #1b1f33 80%);
      border-radius: 50%;
      box-shadow: 0 0 10px rgba(167,139,250,0.6);
    }

    /* Mouth / equalizer */
    .mouth {
      position: absolute;
      bottom: 42px;
      left: 50%;
      transform: translateX(-50%);
      width: 90px;
      height: 28px;
      background: #0f1328;
      border: 2px solid #2a2f52;
      border-radius: 8px;
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 6px;
      padding: 4px 6px;
    }
    .bar {
      align-self: end;
      width: 100%;
      background: linear-gradient(180deg, var(--accent) 0%, var(--accent-2) 100%);
      border-radius: 4px;
      height: 8px;
      animation: talk 1.6s ease-in-out infinite;
    }
    .bar:nth-child(2) { animation-delay: 0.1s; }
    .bar:nth-child(3) { animation-delay: 0.2s; }
    .bar:nth-child(4) { animation-delay: 0.3s; }
    .bar:nth-child(5) { animation-delay: 0.4s; }
    .bar:nth-child(6) { animation-delay: 0.5s; }

    /* Chest panel */
    .panel {
      position: absolute;
      bottom: 10px;
      left: 50%;
      transform: translateX(-50%);
      width: 120px;
      height: 40px;
      background: #0f1328;
      border: 2px solid #2a2f52;
      border-radius: 10px;
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      gap: 8px;
      padding: 6px;
    }
    .led {
      border-radius: 6px;
      background: #12162a;
      border: 1px solid #2a2f52;
      position: relative;
      overflow: hidden;
    }
    .led::after {
      content: "";
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at 50% 50%, rgba(110,231,255,0.25) 0%, transparent 70%);
      opacity: 0.6;
    }
    .led.is-on {
      background: linear-gradient(180deg, #13203a 0%, #0f162e 100%);
      box-shadow: 0 0 12px rgba(110,231,255,0.35) inset;
    }

    /* ====== Info panel ====== */
    .info {
      display: grid;
      gap: 8px;
      align-content: start;
    }
    .title {
      font-weight: 700;
      letter-spacing: 0.4px;
    }
    .subtitle {
      color: var(--muted);
      font-size: 0.95rem;
    }
    .status {
      margin-top: 8px;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 10px;
      border: 1px solid #2a2f52;
      border-radius: 999px;
      background: #12162a;
      color: var(--muted);
      font-size: 0.9rem;
    }
    .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--success);
      box-shadow: 0 0 10px rgba(74,222,128,0.6);
    }

    /* ====== Chat area ====== */
    .chat {
      height: 380px;
      overflow-y: auto;
      padding: 20px 24px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      background:
        radial-gradient(800px 300px at 10% 0%, rgba(167,139,250,0.08) 0%, transparent 60%),
        radial-gradient(800px 300px at 90% 0%, rgba(110,231,255,0.08) 0%, transparent 60%);
    }

    .msg {
      max-width: 70%;
      padding: 12px 14px;
      border-radius: 12px;
      line-height: 1.4;
      word-wrap: break-word;
      border: 1px solid #232742;
      box-shadow: 0 6px 20px rgba(0,0,0,0.25);
    }
    .msg.user {
      align-self: flex-end;
      background: #1f2442;
    }
    .msg.bot {
      align-self: flex-start;
      background: #141833;
    }
    .msg small {
      display: block;
      margin-top: 6px;
      color: var(--muted);
      font-size: 0.8rem;
    }

    /* ====== Input area ====== */
    .input {
      display: grid;
      grid-template-columns: 1fr auto auto;
      gap: 10px;
      padding: 16px 24px 24px;
      border-top: 1px solid #232742;
      background: #12152a;
    }
    .field {
      width: 100%;
      padding: 12px 14px;
      border-radius: 10px;
      border: 1px solid #2a2f52;
      background: #0f1328;
      color: var(--text);
      outline: none;
    }
    .field::placeholder { color: #6b7280; }

    .btn {
      padding: 12px 16px;
      border-radius: 10px;
      border: 1px solid #2a2f52;
      background: linear-gradient(180deg, #1f2442 0%, #151a33 100%);
      color: var(--text);
      cursor: pointer;
      transition: transform 0.08s ease, box-shadow 0.2s ease;
    }
    .btn:hover { transform: translateY(-1px); }
    .btn:active { transform: translateY(0); }
    .btn.primary {
      border-color: #3b3f6a;
      background: linear-gradient(180deg, #2a3060 0%, #1b214a 100%);
      box-shadow: 0 8px 24px rgba(110,231,255,0.15);
    }
    .btn.danger {
      border-color: #5b2a2a;
      background: linear-gradient(180deg, #4a1f1f 0%, #2a1515 100%);
      color: #ffd7d7;
    }

    /* ====== Animations ====== */
    @keyframes pulse {
      0%, 100% { transform: translateX(-50%) scale(1); opacity: 1; }
      50% { transform: translateX(-50%) scale(1.15); opacity: 0.85; }
    }
    @keyframes talk {
      0% { height: 8px; }
      25% { height: 18px; }
      50% { height: 10px; }
      75% { height: 22px; }
      100% { height: 8px; }
    }

    /* ====== Responsive ====== */
    @media (max-width: 720px) {
      .header { grid-template-columns: 1fr; }
      .chat { height: 320px; }
      .msg { max-width: 85%; }
    }
  </style>
</head>
<body>
  <div class="app" id="app">
    <!-- Header: Robot + Info -->
    <div class="header">
      <div class="robot" aria-label="Robot display">
        <div class="bot-body" id="botBody">
          <div class="antenna"></div>
          <div class="eyes">
            <div class="eye"></div>
            <div class="eye"></div>
          </div>
          <div class="mouth" id="mouth">
            <div class="bar"></div>
            <div class="bar"></div>
            <div class="bar"></div>
            <div class="bar"></div>
            <div class="bar"></div>
            <div class="bar"></div>
          </div>
          <div class="panel">
            <div class="led" id="led1"></div>
            <div class="led is-on" id="led2"></div>
            <div class="led" id="led3"></div>
          </div>
        </div>
      </div>

      <div class="info">
        <div class="title">Newman • Conversational Robot</div>
        <div class="subtitle">Type a message below—Newman responds to keywords like “hello”, “how are you”, “time”, “date”, “bye”.</div>
        <div class="status"><span class="dot"></span> Voice: <span id="voiceStatus">enabled</span></div>
        <div class="voice-controls" id="voiceControls" aria-hidden="true">
          <select id="voiceSelect" class="field" aria-label="Choose voice"></select>
          <div style="display:flex;gap:8px;margin-top:8px;align-items:center;">
            <label style="color:var(--muted);font-size:0.85rem">Rate</label>
            <input id="rate" type="range" min="0.5" max="2" step="0.1" value="1" />
            <label style="color:var(--muted);font-size:0.85rem">Pitch</label>
            <input id="pitch" type="range" min="0" max="2" step="0.1" value="1" />
          </div>
          <div style="display:flex;gap:8px;margin-top:8px;">
            <button class="btn" id="testVoice">Test Voice</button>
            <button class="btn" id="stopVoice">Stop</button>
          </div>
        </div>
        <div class="camera-controls" id="cameraControls" aria-hidden="true" style="margin-top:8px;">
          <video id="cameraVideo" autoplay playsinline style="width:200px;height:auto;border-radius:8px;display:none;border:1px solid #2a2f52;background:#000"></video>
          <div id="cameraError" style="color:var(--danger);font-size:0.9rem;margin-top:6px;display:none"></div>
          <div style="margin-top:8px;display:flex;gap:8px;align-items:center;">
            <button class="btn" id="cameraToggle">Camera</button>
            <button class="btn" id="captureBtn" disabled>Capture</button>
            <button class="btn" id="stopCameraBtn">Stop</button>
          </div>
        </div>
      </div>
    </div>

    <!-- Chat area -->
    <div class="chat" id="chat" aria-live="polite" aria-label="Chat messages">
      <div class="msg bot">
        Hi, I’m Newman. Say “hello” to start. <small>Newman • just now</small>
      </div>
    </div>

    <!-- Input area -->
    <div class="input">
      <input class="field" id="input" type="text" placeholder="Type your message…" autocomplete="off" />
      <button class="btn" id="micBtn" title="Speak">Mic</button>
      <button class="btn" id="cameraBtn" title="Camera">Camera</button>
      <button class="btn" id="voiceToggle" title="Toggle voice">Voice: On</button>
      <button class="btn danger" id="clear" title="Clear chat">Clear</button>
      <button class="btn" id="researchBtn" title="Research online">Research</button>
      <button class="btn primary" id="send">Send</button>
    </div>
  </div>

  <script>
    // ====== Utilities ======
    const chat = document.getElementById('chat');
    const input = document.getElementById('input');
    const sendBtn = document.getElementById('send');
    const clearBtn = document.getElementById('clear');
    const voiceToggleBtn = document.getElementById('voiceToggle');
    const voiceStatus = document.getElementById('voiceStatus');
    const led1 = document.getElementById('led1');
    const led2 = document.getElementById('led2');
    const led3 = document.getElementById('led3');
    const voiceSelect = document.getElementById('voiceSelect');
    const rateInput = document.getElementById('rate');
    const pitchInput = document.getElementById('pitch');
    const testVoiceBtn = document.getElementById('testVoice');
    const stopVoiceBtn = document.getElementById('stopVoice');
    const voiceControls = document.getElementById('voiceControls');
    const micBtn = document.getElementById('micBtn');
    const cameraToggle = document.getElementById('cameraToggle');
    const captureBtn = document.getElementById('captureBtn');
    const stopCameraBtn = document.getElementById('stopCameraBtn');
    const cameraVideo = document.getElementById('cameraVideo');
    const cameraControls = document.getElementById('cameraControls');
    const cameraBtn = document.getElementById('cameraBtn');

    let voiceEnabled = true;
    let messages = [];
    let voices = [];
    let lastUtterance = null;
    let recognition = null;
    let recognizing = false;
    let cameraStream = null;
    const cameraError = document.getElementById('cameraError');

    function nowStamp() {
      const d = new Date();
      const h = d.getHours().toString().padStart(2, '0');
      const m = d.getMinutes().toString().padStart(2, '0');
      return `${h}:${m}`;
    }

    function escapeHTML(str) {
      return String(str).replace(/[&<>"']/g, s => ({
        '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'
      }[s]));
    }

    function renderMessages() {
      chat.innerHTML = '';
      messages.forEach(m => {
        const el = document.createElement('div');
        el.className = `msg ${m.who}`;
        el.innerHTML = `${escapeHTML(m.text)} <small>${m.who === 'bot' ? 'Newman' : 'You'} • ${m.time}</small>`;
        chat.appendChild(el);
      });
      chat.scrollTop = chat.scrollHeight;
    }

    function saveMessages() {
      try { localStorage.setItem('Newman_msgs', JSON.stringify(messages)); } catch (e) {}
    }

    function addMessage(text, who = 'bot', opts = { save: true }) {
      const item = { text: String(text), who, time: nowStamp() };
      if (opts.save) {
        messages.push(item);
        saveMessages();
      }
      const el = document.createElement('div');
      el.className = `msg ${who}`;
      el.innerHTML = `${escapeHTML(text)} <small>${who === 'bot' ? 'Nova' : 'You'} • ${item.time}</small>`;
      chat.appendChild(el);
      chat.scrollTop = chat.scrollHeight;
    }

    // ====== Simple keyword-based responses ======
    function getResponse(userText) {
      const text = userText.toLowerCase().trim();

      if (/\b(hi|hello|hey|yo)\b/.test(text)) {
        return "Hello there! I’m James N Momo—your friendly robot. How can I help today, you want to read from google enginner?";
      }

      if (/\b(how are you|how's it going|how do you feel)\b/.test(text)) {
        return "I’m feeling electric—systems nominal and curiosity high. How are you doing?";
      }

      if (/\b(what is your name|who are you|your name)\b/.test(text)) {
        return "I’m Newman, a simple talking robot. I respond to keywords and enjoy good conversation, and I may get it from my source online that you may likee?";
      }

      if (/\b(time|current time|what time)\b/.test(text)) {
        const d = new Date();
        return `It’s ${d.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })}.`;
      }

      if (/\b(date|today|what day)\b/.test(text)) {
        const d = new Date();
        return `Today is ${d.toLocaleDateString([], { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' })}.`;
      }

      if (/\b(help|commands|what can you do)\b/.test(text)) {
        return "Try: “hello”, “how are you”, “time”, “date”, “joke”, “bye”. I match simple keywords.";
      }

      if (/\b(joke|funny)\b/.test(text)) {
        return "Here’s one: Why did the computer show up late? It is because need to take it time to analyz it data to good result and later print out.";
      }

      if (/\b(bye|goodbye|see you|later)\b/.test(text)) {
        return "Goodbye! Powering down my chatter—ping me anytime.";
      }

      // return null to indicate we should try online research
      return null;
    }

    // ====== Research (Wikipedia) ======
    async function researchQuery(query) {
      const typingEl = document.createElement('div');
      typingEl.className = 'msg bot';
      typingEl.textContent = 'Researching online…';
      chat.appendChild(typingEl);
      chat.scrollTop = chat.scrollHeight;

      try {
        // Search Wikipedia for the query
        const searchUrl = `https://en.wikipedia.org/w/api.php?action=query&list=search&srsearch=${encodeURIComponent(query)}&format=json&origin=*`;
        const sres = await fetch(searchUrl).then(r => r.json());
        const hits = (sres && sres.query && sres.query.search) || [];
        if (!hits.length) {
          chat.removeChild(typingEl);
          addMessage('No reliable results found on Wikipedia for that query.', 'bot');
          return;
        }

        // Take top result and fetch summary
        const top = hits[0];
        const title = top.title;
        const summaryUrl = `https://en.wikipedia.org/api/rest_v1/page/summary/${encodeURIComponent(title)}`;
        const sum = await fetch(summaryUrl).then(r => r.json());

        // Build message with summary and sources
        const extract = sum.extract || (top.snippet ? top.snippet.replace(/<[^>]+>/g, '') : 'No summary available.');
        const pageUrl = sum.content_urls?.desktop?.page || `https://en.wikipedia.org/wiki/${encodeURIComponent(title)}`;

        chat.removeChild(typingEl);

        const otherLinks = hits.slice(1,4).map(h => `https://en.wikipedia.org/wiki/${encodeURIComponent(h.title)}`);

        // Create bot message that includes summary and source links
        const container = document.createElement('div');
        container.className = 'msg bot';
        const safeExtract = escapeHTML(extract);
        let html = `<div>${safeExtract}</div><small>Source: <a href="${escapeHTML(pageUrl)}" target="_blank" rel="noopener">Wikipedia — ${escapeHTML(title)}</a></small>`;
        if (otherLinks.length) {
          html += '<div style="margin-top:8px;color:var(--muted);font-size:0.9rem">More sources:</div>';
          otherLinks.forEach(u => {
            html += `<div style="font-size:0.85rem"><a href="${escapeHTML(u)}" target="_blank" rel="noopener">${escapeHTML(u)}</a></div>`;
          });
        }
        container.innerHTML = html;
        chat.appendChild(container);
        chat.scrollTop = chat.scrollHeight;
        // persist
        messages.push({ text: extract + ' (source: ' + pageUrl + ')', who: 'bot', time: nowStamp() });
        saveMessages();

        // Speak short summary
        speak(extract);
      } catch (err) {
        try { chat.removeChild(typingEl); } catch (e) {}
        addMessage('Research failed — network or CORS issue.', 'bot');
      }
    }

    // ====== Voice (Text-to-Speech) ======
    function ensureVoices() {
      voices = window.speechSynthesis.getVoices() || [];
      populateVoiceList();
      if (!voices.length) return;
    }

    window.speechSynthesis.onvoiceschanged = () => {
      ensureVoices();
    };

    // Speech-to-text (Microphone) setup
    const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition || null;
    if (SpeechRecognition && micBtn) {
      try {
        recognition = new SpeechRecognition();
        recognition.lang = navigator.language || 'en-US';
        recognition.interimResults = true;
        recognition.maxAlternatives = 1;
        recognition.onstart = () => {
          recognizing = true;
          micBtn.textContent = 'Listening...';
          micBtn.classList.add('active');
          if (led2) led2.classList.add('is-on');
        };
        recognition.onerror = (ev) => {
          console.warn('Speech recognition error', ev);
        };
        recognition.onresult = (ev) => {
          let interim = '';
          let final = '';
          for (let i = ev.resultIndex; i < ev.results.length; i++) {
            const r = ev.results[i];
            if (r.isFinal) final += r[0].transcript;
            else interim += r[0].transcript;
          }
          input.value = (final || interim).trim();
        };
        recognition.onend = () => {
          recognizing = false;
          if (micBtn) {
            micBtn.textContent = 'Mic';
            micBtn.classList.remove('active');
          }
          if (led2) led2.classList.remove('is-on');
          // auto-send if there's captured text
          const t = input.value.trim();
          if (t) {
            handleSend();
          }
        };
      } catch (e) {
        recognition = null;
      }
    } else {
      if (micBtn) micBtn.disabled = true;
    }

    if (micBtn) {
      micBtn.addEventListener('click', () => {
        if (!recognition) {
          alert('Speech Recognition not supported in this browser. Use Chrome or Edge.');
          return;
        }
        try {
          if (recognizing) recognition.stop();
          else recognition.start();
        } catch (e) {
          console.warn(e);
        }
      });
    }

    // populate voices on load if available (some browsers require a user gesture)
    document.addEventListener('DOMContentLoaded', () => {
      try { ensureVoices(); } catch (e) {}
    });

    // UI events for voice controls
    if (voiceSelect) {
      voiceSelect.addEventListener('change', () => {
        try { localStorage.setItem('Newman_voiceIndex', voiceSelect.value); } catch (e) {}
      });
    }
    if (rateInput) {
      rateInput.addEventListener('input', () => {
        try { localStorage.setItem('Newman_rate', rateInput.value); } catch (e) {}
      });
    }
    if (pitchInput) {
      pitchInput.addEventListener('input', () => {
        try { localStorage.setItem('Newman_pitch', pitchInput.value); } catch (e) {}
      });
    }
    if (testVoiceBtn) {
      testVoiceBtn.addEventListener('click', () => {
        // request a short sample to ensure voices are allowed
        const sample = 'Hello, this is Newman speaking. Voice test successful.';
        speak(sample);
      });
    }
    if (stopVoiceBtn) {
      stopVoiceBtn.addEventListener('click', () => stopSpeaking());
    }

    function speak(text) {
      if (!voiceEnabled) return;
      ensureVoices();
      if (!('speechSynthesis' in window)) return;
      window.speechSynthesis.cancel();
      const utter = new SpeechSynthesisUtterance(text);
      utter.rate = parseFloat(localStorage.getItem('Newman_rate') || rateInput.value || 1.0);
      utter.pitch = parseFloat(localStorage.getItem('Newman_pitch') || pitchInput.value || 1.0);
      utter.volume = parseFloat(localStorage.getItem('Newman_volume') || 1.0);
      const sel = localStorage.getItem('Newman_voiceIndex');
      if (sel !== null && voices[sel]) utter.voice = voices[sel];
      lastUtterance = utter;
      // LED feedback while speaking
      led1.classList.add('is-on');
      led3.classList.add('is-on');
      utter.onend = () => {
        led1.classList.remove('is-on');
        led3.classList.remove('is-on');
        lastUtterance = null;
      };
      utter.onerror = () => {
        led1.classList.remove('is-on');
        led3.classList.remove('is-on');
        lastUtterance = null;
      };
      window.speechSynthesis.speak(utter);
    }

    function stopSpeaking() {
      try {
        window.speechSynthesis.cancel();
        lastUtterance = null;
        led1.classList.remove('is-on');
        led3.classList.remove('is-on');
      } catch (e) {}
    }

    function populateVoiceList() {
      if (!voiceSelect) return;
      voiceSelect.innerHTML = '';
      voices.forEach((v, i) => {
        const opt = document.createElement('option');
        opt.value = i;
        opt.textContent = `${v.name} — ${v.lang}` + (v.default ? ' (default)' : '');
        voiceSelect.appendChild(opt);
      });
      // restore saved selection
      const saved = localStorage.getItem('Newman_voiceIndex');
      if (saved !== null && voices[saved]) voiceSelect.value = saved;
      // show controls when voices available
      voiceControls.setAttribute('aria-hidden', voices.length ? 'false' : 'true');
    }

    // ====== Persistence & init ======
    function loadState() {
      try {
        const raw = localStorage.getItem('Newman_msgs');
        messages = raw ? JSON.parse(raw) : [];
      } catch (e) { messages = []; }
      try {
        const v = localStorage.getItem('Newman_voice');
        voiceEnabled = v === null ? true : v === '1';
      } catch (e) { voiceEnabled = true; }
      voiceToggleBtn.textContent = `Voice: ${voiceEnabled ? 'On' : 'Off'}`;
      voiceStatus.textContent = voiceEnabled ? 'enabled' : 'disabled';

      // restore rate/pitch settings to inputs
      try {
        const r = localStorage.getItem('Newman_rate');
        const p = localStorage.getItem('Newman_pitch');
        if (r && rateInput) rateInput.value = r;
        if (p && pitchInput) pitchInput.value = p;
      } catch (e) {}

      // Disable voice UI if Speech Synthesis not supported
      if (!('speechSynthesis' in window)) {
        voiceToggleBtn.disabled = true;
        voiceStatus.textContent = 'unsupported';
        if (voiceControls) voiceControls.setAttribute('aria-hidden', 'true');
      }
    }

    // Camera (getUserMedia) handlers
    async function startCamera() {
      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        const msg = 'Camera not supported in this browser.';
        if (cameraError) { cameraError.textContent = msg; cameraError.style.display = 'block'; }
        alert(msg);
        return;
      }
      try {
        cameraStream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'user', width: { ideal: 640 }, height: { ideal: 480 } }, audio: false });
        cameraVideo.srcObject = cameraStream;
        // show preview and enable capture
        cameraVideo.style.display = 'block';
        try { await cameraVideo.play(); } catch (e) {}
        if (cameraControls) cameraControls.setAttribute('aria-hidden', 'false');
        if (captureBtn) captureBtn.disabled = false;
        cameraToggle.textContent = 'Stop Camera';
        if (cameraBtn) cameraBtn.textContent = 'Stop Camera';
        if (cameraError) { cameraError.textContent = ''; cameraError.style.display = 'none'; }
      } catch (e) {
        console.warn('Camera start failed', e);
        const msg = 'Unable to access camera: ' + (e && e.message ? e.message : e);
        if (cameraError) { cameraError.textContent = msg; cameraError.style.display = 'block'; }
        // give user a hint about permissions
        if (e && (e.name === 'NotAllowedError' || e.name === 'PermissionDeniedError')) {
          const hint = 'Permission denied. Check browser site settings to allow camera access.';
          if (cameraError) cameraError.textContent += ' ' + hint;
        }
        // don't alert repeatedly; rely on visible error
      }
    }

    function stopCamera() {
      try {
        if (cameraStream) {
          cameraStream.getTracks().forEach(t => t.stop());
          cameraStream = null;
        }
        cameraVideo.srcObject = null;
        cameraVideo.style.display = 'none';
        if (cameraControls) cameraControls.setAttribute('aria-hidden', 'true');
        if (cameraToggle) cameraToggle.textContent = 'Camera';
        if (cameraBtn) cameraBtn.textContent = 'Camera';
        if (captureBtn) captureBtn.disabled = true;
        if (cameraError) { cameraError.textContent = ''; cameraError.style.display = 'none'; }
      } catch (e) {}
    }

    function captureImage() {
      if (!cameraVideo || cameraVideo.style.display === 'none') {
        alert('Camera is not running.');
        return;
      }
      const w = cameraVideo.videoWidth || 320;
      const h = cameraVideo.videoHeight || 240;
      const canvas = document.createElement('canvas');
      canvas.width = w;
      canvas.height = h;
      const ctx = canvas.getContext('2d');
      ctx.drawImage(cameraVideo, 0, 0, w, h);
      const dataUrl = canvas.toDataURL('image/png');

      // append image as a user message (not persisted to localStorage to avoid large storage)
      const el = document.createElement('div');
      el.className = 'msg user';
      el.innerHTML = `<img src="${dataUrl}" style="max-width:220px;border-radius:8px;border:1px solid #232742;display:block"/><small>You • ${nowStamp()}</small>`;
      chat.appendChild(el);
      chat.scrollTop = chat.scrollHeight;
    }

    if (cameraToggle) cameraToggle.addEventListener('click', () => {
      if (cameraStream) stopCamera(); else startCamera();
    });
    if (cameraBtn) cameraBtn.addEventListener('click', () => { if (cameraStream) stopCamera(); else startCamera(); });
    if (stopCameraBtn) stopCameraBtn.addEventListener('click', () => stopCamera());
    if (captureBtn) captureBtn.addEventListener('click', () => captureImage());


    function clearChat() {
      messages = [];
      saveMessages();
      renderMessages();
      addMessage('Hi, I’m Newman. Say “hello” to start.', 'bot', { save: true });
    }

    // ====== Events ======
    function botReplyWithDelay(userText) {
      // show typing hint
      const typingEl = document.createElement('div');
      typingEl.className = 'msg bot';
      typingEl.textContent = 'Nova is typing…';
      chat.appendChild(typingEl);
      chat.scrollTop = chat.scrollHeight;

      // small delay for realism
      setTimeout(() => {
        chat.removeChild(typingEl);
        const reply = getResponse(userText);
        if (reply === null) {
          // unknown to local responder — try online research
          researchQuery(userText);
        } else {
          addMessage(reply, 'bot');
          speak(reply);
        }
      }, 700 + Math.min(1200, userText.length * 40));
    }

    function handleSend() {
      const text = input.value.trim();
      if (!text) return;
      addMessage(text, 'user');
      input.value = '';
      botReplyWithDelay(text);
    }

    sendBtn.addEventListener('click', handleSend);
    input.addEventListener('keydown', (e) => {
      if (e.key === 'Enter') handleSend();
    });

    voiceToggleBtn.addEventListener('click', () => {
      voiceEnabled = !voiceEnabled;
      try { localStorage.setItem('Newman_voice', voiceEnabled ? '1' : '0'); } catch (e) {}
      voiceToggleBtn.textContent = `Voice: ${voiceEnabled ? 'On' : 'Off'}`;
      voiceStatus.textContent = voiceEnabled ? 'enabled' : 'disabled';
      if (!voiceEnabled) window.speechSynthesis.cancel();
    });

    clearBtn.addEventListener('click', () => {
      if (!confirm('Clear the chat history?')) return;
      clearChat();
    });

    // Research button event
    const researchBtn = document.getElementById('researchBtn');
    if (researchBtn) {
      researchBtn.addEventListener('click', () => {
        const text = input.value.trim();
        if (!text) return;
        addMessage(text, 'user');
        input.value = '';
        researchQuery(text);
      });
    }

    // initial setup
    loadState();
    ensureVoices();
    if (!messages.length) {
      messages = [{ text: 'Hi, I’m Nova. Say “hello” to start.', who: 'bot', time: nowStamp() }];
      saveMessages();
    }
    renderMessages();

</script>
</body>
</html>
