<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#F4F7F2" />
  <title>또또 실시간 음성 홈 학습기</title>
  <style>
    :root {
      --bg: #F4F7F2;
      --card: #FFFFFF;
      --text: #2D3748;
      --muted: #64748B;
      --primary: #4A7FA8;
      --primary-soft: #E3EFF8;
      --accent: #6FA96E;
      --accent-soft: #E6F4E6;
      --warm-soft: #FFF8DC;
      --live: #4A7FA8;
      --live-active: #E0825B;
      --shadow: 0 6px 18px rgba(45, 55, 72, 0.08);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      min-height: 100dvh;
      background: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Noto Sans KR", sans-serif;
    }

    .app {
      max-width: 780px;
      min-height: 100dvh;
      margin: 0 auto;
      padding: 12px 14px 20px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .topbar {
      background: var(--card);
      border-radius: 18px;
      padding: 10px 14px;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .topbar-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .meta {
      display: flex;
      align-items: center;
      gap: 8px;
      min-width: 0;
      flex: 1;
    }

    .badge {
      background: var(--primary-soft);
      color: #1E4E79;
      font-weight: 800;
      font-size: 13px;
      padding: 5px 10px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .topic-label {
      font-size: 14px;
      font-weight: 700;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .actions {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-shrink: 0;
    }

    .timer-wrap {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .timer-bar {
      flex: 1;
      height: 10px;
      background: #E2E8F0;
      border-radius: 999px;
      overflow: hidden;
    }

    .timer-fill {
      width: 100%;
      height: 100%;
      background: var(--accent);
      transition: width 1s linear, background-color 0.4s;
    }

    .timer-text {
      font-size: 13px;
      font-weight: 800;
      color: var(--muted);
      min-width: 44px;
      text-align: right;
    }

    .icon-btn {
      border: none;
      background: #F1F5F9;
      color: var(--text);
      border-radius: 10px;
      padding: 7px 10px;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
    }

    .end-btn {
      border: none;
      background: #FEE2E2;
      color: #991B1B;
      border-radius: 10px;
      padding: 7px 11px;
      font-size: 13px;
      font-weight: 800;
      cursor: pointer;
    }

    .stage {
      flex: 1;
      background: var(--card);
      border-radius: 24px;
      box-shadow: var(--shadow);
      padding: 18px 16px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 14px;
      text-align: center;
    }

    .avatar {
      width: 108px;
      height: 108px;
      border-radius: 50%;
      background: var(--accent-soft);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 58px;
    }

    .avatar.listening {
      background: var(--primary-soft);
      box-shadow: 0 0 0 12px rgba(74, 127, 168, 0.16);
    }

    .avatar.speaking {
      background: #FFF1E6;
      box-shadow: 0 0 0 14px rgba(224, 130, 91, 0.22);
    }

    .state-pill {
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 14px;
      font-weight: 800;
      background: #F1F5F9;
      color: var(--muted);
    }

    .state-pill.active {
      background: var(--accent-soft);
      color: #275C27;
    }

    .state-pill.speaking {
      background: #FFE8DF;
      color: #9A3412;
    }

    .transcript-box {
      width: 100%;
      background: var(--primary-soft);
      color: #1E3A5F;
      border-radius: 18px;
      padding: 14px 16px;
      font-size: 19px;
      font-weight: 800;
      line-height: 1.45;
      word-break: keep-all;
    }

    .sub-caption {
      min-height: 20px;
      font-size: 13px;
      font-weight: 600;
      color: var(--muted);
      word-break: break-word;
    }

    .live-btn {
      width: 100%;
      border: none;
      border-radius: 22px;
      padding: 18px 16px;
      background: var(--live);
      color: #FFFFFF;
      font-size: 19px;
      font-weight: 900;
      cursor: pointer;
      box-shadow: 0 6px 16px rgba(74, 127, 168, 0.3);
      flex-shrink: 0;
    }

    .live-btn.connected {
      background: var(--live-active);
    }

    .overlay {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.48);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 50;
    }

    .overlay.show { display: flex; }

    .modal {
      width: 100%;
      max-width: 440px;
      background: #FFFFFF;
      border-radius: 20px;
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      max-height: 88dvh;
      overflow-y: auto;
    }

    .modal h3 { margin: 0; font-size: 18px; }
    .modal label { display: block; font-size: 12px; font-weight: 700; color: var(--muted); margin-bottom: 3px; }
    .modal input, .modal select {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid #CBD5E1;
      border-radius: 10px;
      font-size: 14px;
      background: #FFF;
    }

    .modal-actions { display: flex; gap: 8px; margin-top: 6px; }
    .modal-actions button {
      flex: 1;
      padding: 11px;
      border: none;
      border-radius: 10px;
      font-size: 14px;
      font-weight: 800;
      cursor: pointer;
    }

    .btn-primary { background: var(--primary); color: #FFF; }
    .btn-secondary { background: #E2E8F0; color: var(--text); }
    .report-box {
      background: var(--warm-soft);
      border-radius: 12px;
      padding: 12px;
      font-size: 13px;
      line-height: 1.55;
      white-space: pre-wrap;
    }
  </style>
</head>
<body>
  <div class="app">
    <header class="topbar">
      <div class="topbar-row">
        <div class="meta">
          <span class="badge" id="subjectBadge">국어</span>
          <span class="topic-label" id="topicLabel">설정 확인 필요</span>
        </div>
        <div class="actions">
          <button class="icon-btn" id="openSettingsBtn" aria-label="부모님 설정">⚙️</button>
          <button class="end-btn" id="finishBtn">마치기</button>
        </div>
      </div>
      <div class="timer-wrap">
        <div class="timer-bar"><div class="timer-fill" id="timerFill"></div></div>
        <span class="timer-text" id="timerText">15:00</span>
      </div>
    </header>

    <main class="stage">
      <div class="avatar" id="avatar">🐻</div>
      <div class="state-pill" id="statePill">아래 버튼을 눌러 또또를 불러줘</div>
      <div class="transcript-box" id="aiBubble">안녕! 오늘도 또또랑 편하게 이야기하자.</div>
      <div class="sub-caption" id="userCaption"></div>
    </main>

    <button class="live-btn" id="liveToggleBtn">📞 또또 만나기 (실시간 대화 시작)</button>
  </div>

  <div class="overlay" id="settingsOverlay">
    <div class="modal">
      <h3>부모님 Live 연결 설정</h3>
      <div>
        <label for="apiKeyInput">Gemini API 키 (Live 음성용)</label>
        <input id="apiKeyInput" type="password" placeholder="AIza..." />
      </div>
      <div>
        <label for="modelInput">Live 모델명</label>
        <input id="modelInput" type="text" value="models/gemini-2.5-flash-native-audio-preview-09-2025" />
      </div>
      <div>
        <label for="voiceSelect">또또 고정 목소리</label>
        <select id="voiceSelect">
          <option value="Aoede">Aoede (부드러운 톤)</option>
          <option value="Kore">Kore (차분한 톤)</option>
          <option value="Puck">Puck (친근한 톤)</option>
          <option value="Charon">Charon (안정적인 톤)</option>
        </select>
      </div>
      <div>
        <label for="gasUrlInput">Apps Script 웹 앱 URL</label>
        <input id="gasUrlInput" type="url" placeholder="https://script.google.com/macros/s/.../exec" />
      </div>
      <div>
        <label for="tokenInput">APP_TOKEN</label>
        <input id="tokenInput" type="password" placeholder="설정한 토큰" />
      </div>
      <div>
        <label for="minutesInput">세션 제한 시간(분)</label>
        <input id="minutesInput" type="number" min="1" max="60" value="15" />
      </div>
      <div class="modal-actions">
        <button class="btn-secondary" id="closeSettingsBtn">닫기</button>
        <button class="btn-primary" id="saveSettingsBtn">저장 및 불러오기</button>
      </div>
    </div>
  </div>

  <div class="overlay" id="reportOverlay">
    <div class="modal">
      <h3>오늘의 학습 리포트</h3>
      <div class="report-box" id="reportContent">처리 중...</div>
      <div class="modal-actions">
        <button class="btn-primary" id="newSessionBtn">새 세션 시작</button>
      </div>
    </div>
  </div>

  <script>
    const STORAGE = {
      apiKey: "toto_live_api_key",
      model: "toto_live_model",
      voice: "toto_live_voice",
      gasUrl: "toto_gas_url",
      token: "toto_app_token",
      minutes: "toto_minutes",
    };

    const WS_ENDPOINT =
      "wss://generativelanguage.googleapis.com/ws/google.ai.generativelanguage.v1beta.GenerativeService.BidiGenerateContent";

    const state = {
      apiKey: localStorage.getItem(STORAGE.apiKey) || "",
      model: localStorage.getItem(STORAGE.model) || "models/gemini-2.5-flash-native-audio-preview-09-2025",
      voice: localStorage.getItem(STORAGE.voice) || "Aoede",
      gasUrl: localStorage.getItem(STORAGE.gasUrl) || "",
      token: localStorage.getItem(STORAGE.token) || "",
      minutes: parseInt(localStorage.getItem(STORAGE.minutes) || "15", 10),
      config: { subject: "국어", topic: "학교생활과 규칙", targets: "교실, 준비물, 차례, 기다리다", level: "하", memo: "" },
      sessionId: makeSessionId(),
      turns: [],
      currentUserBuf: "",
      currentAiBuf: "",
      lastTurnEndTime: Date.now(),
      remainingSec: 15 * 60,
      totalSec: 15 * 60,
      timerId: null,
      timerStarted: false,
      warned13Min: false,
      connected: false,
      finishing: false,
      ws: null,
      micStream: null,
      audioCtx: null,
      micProcessor: null,
      nextPlayTime: 0,
      activeSources: [],
    };

    const els = {
      subjectBadge: document.getElementById("subjectBadge"),
      topicLabel: document.getElementById("topicLabel"),
      timerFill: document.getElementById("timerFill"),
      timerText: document.getElementById("timerText"),
      avatar: document.getElementById("avatar"),
      statePill: document.getElementById("statePill"),
      aiBubble: document.getElementById("aiBubble"),
      userCaption: document.getElementById("userCaption"),
      liveToggleBtn: document.getElementById("liveToggleBtn"),
      settingsOverlay: document.getElementById("settingsOverlay"),
      reportOverlay: document.getElementById("reportOverlay"),
      reportContent: document.getElementById("reportContent"),
    };

    function makeSessionId() {
      const d = new Date();
      const p = (n) => String(n).padStart(2, "0");
      return `${d.getFullYear()}${p(d.getMonth() + 1)}${p(d.getDate())}_${p(d.getHours())}${p(d.getMinutes())}${p(d.getSeconds())}`;
    }

    function setVisualState(mode, pillText) {
      els.avatar.classList.remove("listening", "speaking");
      els.statePill.classList.remove("active", "speaking");
      if (mode === "listening") {
        els.avatar.classList.add("listening");
        els.statePill.classList.add("active");
      } else if (mode === "speaking") {
        els.avatar.classList.add("speaking");
        els.statePill.classList.add("speaking");
      }
      if (pillText) els.statePill.textContent = pillText;
    }

    async function loadConfig() {
      if (!state.gasUrl || !state.token) {
        els.topicLabel.textContent = "설정(⚙️)에서 API 키·URL 입력";
        return;
      }
      try {
        const sep = state.gasUrl.includes("?") ? "&" : "?";
        const res = await fetch(`${state.gasUrl}${sep}token=${encodeURIComponent(state.token)}`);
        const data = await res.json();
        if (data.ok && data.config) {
          state.config = data.config;
          els.subjectBadge.textContent = state.config.subject;
          els.topicLabel.textContent = state.config.topic;
        } else {
          els.userCaption.textContent = data.error || "설정 조회 실패";
        }
      } catch (e) {
        els.userCaption.textContent = "설정 불러오기 오류(URL/토큰 확인)";
      }
    }

    function buildSystemPrompt() {
      return [
        '너는 초등학교 1학년 아이와 실시간 음성으로 대화하는 다정한 친구 "또또"야.',
        '반말로 1~2문장 이내의 쉬운 말만 쓰고, 재촉·교정하지 마.',
        `과목: ${state.config.subject}, 주제: ${state.config.topic}, 목표어휘: ${state.config.targets}, 난이도: ${state.config.level}`,
        state.config.memo ? `메모: ${state.config.memo}` : "",
      ].filter(Boolean).join("\n");
    }

    function floatTo16BitPCMBase64(float32Array) {
      const buffer = new ArrayBuffer(float32Array.length * 2);
      const view = new DataView(buffer);
      for (let i = 0; i < float32Array.length; i++) {
        const s = Math.max(-1, Math.min(1, float32Array[i]));
        view.setInt16(i * 2, s < 0 ? s * 0x8000 : s * 0x7fff, true);
      }
      const bytes = new Uint8Array(buffer);
      let binary = "";
      for (let i = 0; i < bytes.byteLength; i++) binary += String.fromCharCode(bytes[i]);
      return btoa(binary);
    }

    function downsampleTo16k(buffer, inputRate) {
      if (inputRate === 16000) return buffer;
      const ratio = inputRate / 16000;
      const newLen = Math.round(buffer.length / ratio);
      const result = new Float32Array(newLen);
      for (let i = 0; i < newLen; i++) {
        const start = Math.round(i * ratio);
        const end = Math.min(buffer.length, Math.round((i + 1) * ratio));
        let sum = 0, count = 0;
        for (let j = start; j < end; j++) { sum += buffer[j]; count++; }
        result[i] = count > 0 ? sum / count : 0;
      }
      return result;
    }

    function playPCM24kBase64(base64Data) {
      if (!state.audioCtx) return;
      const binary = atob(base64Data);
      const bytes = new Uint8Array(binary.length);
      for (let i = 0; i < binary.length; i++) bytes[i] = binary.charCodeAt(i);
      const int16 = new Int16Array(bytes.buffer);
      const float32 = new Float32Array(int16.length);
      for (let i = 0; i < int16.length; i++) float32[i] = int16[i] / 32768;

      const audioBuffer = state.audioCtx.createBuffer(1, float32.length, 24000);
      audioBuffer.getChannelData(0).set(float32);

      const src = state.audioCtx.createBufferSource();
      src.buffer = audioBuffer;
      src.connect(state.audioCtx.destination);

      const now = state.audioCtx.currentTime;
      if (state.nextPlayTime < now) state.nextPlayTime = now + 0.04;
      src.start(state.nextPlayTime);
      state.nextPlayTime += audioBuffer.duration;

      state.activeSources.push(src);
      setVisualState("speaking", "또또가 말하고 있어");

      src.onended = () => {
        state.activeSources = state.activeSources.filter((s) => s !== src);
        if (state.activeSources.length === 0 && state.connected) {
          setVisualState("listening", "듣고 있어 · 편하게 말해줘");
        }
      };
    }

    function stopAllAudioPlayback() {
      state.activeSources.forEach((s) => { try { s.stop(); } catch (_) {} });
      state.activeSources = [];
      if (state.audioCtx) state.nextPlayTime = state.audioCtx.currentTime;
    }

    async function startLive() {
      if (!state.apiKey) {
        els.settingsOverlay.classList.add("show");
        return;
      }
      try {
        els.userCaption.textContent = "";
        setVisualState("idle", "또또를 부르는 중...");
        state.audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        if (state.audioCtx.state === "suspended") await state.audioCtx.resume();
        state.nextPlayTime = state.audioCtx.currentTime;

        state.micStream = await navigator.mediaDevices.getUserMedia({
          audio: { echoCancellation: true, noiseSuppression: true, autoGainControl: true },
        });

        const url = `${WS_ENDPOINT}?key=${encodeURIComponent(state.apiKey)}`;
        state.ws = new WebSocket(url);

        state.ws.onopen = () => {
          state.connected = true;
          els.liveToggleBtn.classList.add("connected");
          els.liveToggleBtn.textContent = "📞 대화 잠시 멈추기";

          state.ws.send(JSON.stringify({
            setup: {
              model: state.model,
              generationConfig: {
                responseModalities: ["AUDIO"],
                speechConfig: { voiceConfig: { prebuiltVoiceConfig: { voiceName: state.voice } } },
              },
              systemInstruction: { parts: [{ text: buildSystemPrompt() }] },
             // inputAudioTranscription: {},
             // outputAudioTranscription: {},
            },
          }));
        };

        state.ws.onmessage = async (event) => {
          const text = event.data instanceof Blob ? await event.data.text() : event.data;
          let msg;
          try { msg = JSON.parse(text); } catch (_) { return; }

          if (msg.setupComplete) {
            startMicStreaming();
            setVisualState("listening", "연결 완료 · 또또가 인사할게");
            state.ws.send(JSON.stringify({
              clientContent: {
                turns: [{ role: "user", parts: [{ text: `안녕 또또야! ${state.config.topic} 주제로 짧게 인사해 줘.` }] }],
                turnComplete: true,
              },
            }));
            if (!state.timerStarted) startTimer();
            return;
          }

          const sc = msg.serverContent;
          if (!sc) return;

          if (sc.interrupted) {
            stopAllAudioPlayback();
            setVisualState("listening", "듣고 있어 · 편하게 말해줘");
          }
          if (sc.inputTranscription && sc.inputTranscription.text) {
            state.currentUserBuf += sc.inputTranscription.text;
            els.userCaption.textContent = `내가 한 말: ${state.currentUserBuf.trim()}`;
          }
          if (sc.outputTranscription && sc.outputTranscription.text) {
            state.currentAiBuf += sc.outputTranscription.text;
            els.aiBubble.textContent = state.currentAiBuf.trim();
          }
          if (sc.modelTurn && Array.isArray(sc.modelTurn.parts)) {
            for (const part of sc.modelTurn.parts) {
              if (part.inlineData && part.inlineData.data) playPCM24kBase64(part.inlineData.data);
            }
          }
          if (sc.turnComplete) {
            const u = state.currentUserBuf.trim();
            const a = state.currentAiBuf.trim();
            if (u || a) {
              const delaySec = Math.max(0, Math.round((Date.now() - state.lastTurnEndTime) / 1000));
              state.turns.push({ user: u || "(음성)", ai: a || "(음성)", delaySec });
            }
            state.currentUserBuf = "";
            state.currentAiBuf = "";
            state.lastTurnEndTime = Date.now();
          }
        };

        state.ws.onerror = () => {
          els.userCaption.textContent = "WebSocket 연결 오류(모델명·API 키·HTTPS 확인)";
          setVisualState("idle", "연결 실패 · 다시 눌러줘");
        };

        state.ws.onclose = (ev) => {
          if (!state.finishing) {
            if (ev && ev.code && ev.code !== 1000) {
              els.userCaption.textContent =  `종료 코드: ${ev.code} / 이유: ${ev.reason || "없음"}`;
            }
            stopLive(false);
          }
        };
      } catch (err) {
        els.userCaption.textContent = err && err.message ? err.message : "마이크 권한을 확인해 주세요.";
        setVisualState("idle", "시작 실패 · 다시 눌러줘");
      }
    }

    function startMicStreaming() {
      if (!state.audioCtx || !state.micStream) return;
      const source = state.audioCtx.createMediaStreamSource(state.micStream);
      const processor = state.audioCtx.createScriptProcessor(4096, 1, 1);
      state.micProcessor = processor;
      processor.onaudioprocess = (e) => {
        if (!state.connected || !state.ws || state.ws.readyState !== WebSocket.OPEN) return;
        const pcm16k = downsampleTo16k(e.inputBuffer.getChannelData(0), state.audioCtx.sampleRate);
        state.ws.send(JSON.stringify({
          realtimeInput: { mediaChunks: [{ mimeType: "audio/pcm;rate=16000", data: floatTo16BitPCMBase64(pcm16k) }] },
        }));
      };
      source.connect(processor);
      processor.connect(state.audioCtx.destination);
    }

    function stopLive(resetText = true) {
      state.connected = false;
      stopAllAudioPlayback();
      if (state.micProcessor) { try { state.micProcessor.disconnect(); } catch (_) {} state.micProcessor = null; }
      if (state.micStream) { state.micStream.getTracks().forEach((t) => t.stop()); state.micStream = null; }
      if (state.ws) { try { state.ws.close(1000); } catch (_) {} state.ws = null; }
      if (state.audioCtx) { try { state.audioCtx.close(); } catch (_) {} state.audioCtx = null; }
      els.liveToggleBtn.classList.remove("connected");
      els.liveToggleBtn.textContent = "📞 또또 만나기 (실시간 대화 시작)";
      if (resetText) setVisualState("idle", "잠시 쉬는 중 · 다시 눌러줘");
    }

    function startTimer() {
      clearInterval(state.timerId);
      state.timerStarted = true;
      state.totalSec = Math.max(60, state.minutes * 60);
      state.remainingSec = state.totalSec;
      state.warned13Min = false;

      const tick = () => {
        const m = Math.floor(state.remainingSec / 60);
        const s = state.remainingSec % 60;
        els.timerText.textContent = `${String(m).padStart(2, "0")}:${String(s).padStart(2, "0")}`;
        els.timerFill.style.width = `${Math.max(0, state.remainingSec / state.totalSec) * 100}%`;

        if (state.remainingSec <= 120 && !state.warned13Min) {
          state.warned13Min = true;
          els.timerFill.style.backgroundColor = "#E0825B";
          if (state.ws && state.ws.readyState === WebSocket.OPEN) {
            state.ws.send(JSON.stringify({
              clientContent: { turns: [{ role: "user", parts: [{ text: "2분 뒤 마칠 시간이야. 다정하게 마무리 예고해 줘." }] }], turnComplete: true },
            }));
          }
        }
        if (state.remainingSec <= 0) { finishSession(true); return; }
        state.remainingSec -= 1;
      };
      tick();
      state.timerId = setInterval(tick, 1000);
    }

    async function finishSession(autoEnded = false) {
      if (state.finishing) return;
      state.finishing = true;
      clearInterval(state.timerId);
      stopLive(false);

      if (state.currentUserBuf.trim() || state.currentAiBuf.trim()) {
        state.turns.push({ user: state.currentUserBuf.trim() || "(음성)", ai: state.currentAiBuf.trim() || "(음성)", delaySec: 0 });
      }

      els.reportOverlay.classList.add("show");
      if (!state.gasUrl || !state.token) {
        els.reportContent.textContent = "Apps Script URL/토큰이 없어 리포트 전송을 건너뛰었습니다.";
        return;
      }
      if (state.turns.length === 0) {
        els.reportContent.textContent = "저장할 대화 기록이 없어 세션이 종료되었습니다.";
        return;
      }

      els.reportContent.textContent = "대화 저장 및 리포트 전송 중...";
      try {
        const res = await fetch(state.gasUrl, {
          method: "POST",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify({
            action: "finishSession",
            token: state.token,
            sessionId: state.sessionId,
            config: state.config,
            turns: state.turns,
          }),
        });
        const data = await res.json();
        if (data.ok && data.report && data.report.evaluation) {
          const ev = data.report.evaluation;
          els.reportContent.textContent =
            `${autoEnded ? "시간이 다 되어 마쳤어요.\n" : ""}이해도: ${ev["이해도수준"]}\n` +
            `반응 어휘: ${ev["반응한_어휘"]}\n막힌 지점: ${ev["문제점_막힌지점"]}\n` +
            `내일 추천: ${ev["보완점_내일추천"]}\n메일 발송: ${data.report.emailStatus}`;
        } else {
          els.reportContent.textContent = data.error || "시트에서 결과를 확인해 주세요.";
        }
      } catch (e) {
        els.reportContent.textContent = "전송 중 오류가 발생했습니다.";
      }
    }

    els.liveToggleBtn.addEventListener("click", () => (state.connected ? stopLive(true) : startLive()));
    document.getElementById("finishBtn").addEventListener("click", () => finishSession(false));

    document.getElementById("newSessionBtn").addEventListener("click", () => {
      state.turns = [];
      state.currentUserBuf = "";
      state.currentAiBuf = "";
      state.sessionId = makeSessionId();
      state.finishing = false;
      state.timerStarted = false;
      clearInterval(state.timerId);
      els.timerFill.style.backgroundColor = "#6FA96E";
      els.timerFill.style.width = "100%";
      els.timerText.textContent = `${String(state.minutes).padStart(2, "0")}:00`;
      els.userCaption.textContent = "";
      els.aiBubble.textContent = "안녕! 오늘도 또또랑 편하게 이야기하자.";
      els.reportOverlay.classList.remove("show");
      loadConfig();
    });

    document.getElementById("openSettingsBtn").addEventListener("click", () => {
      document.getElementById("apiKeyInput").value = state.apiKey;
      document.getElementById("modelInput").value = state.model;
      document.getElementById("voiceSelect").value = state.voice;
      document.getElementById("gasUrlInput").value = state.gasUrl;
      document.getElementById("tokenInput").value = state.token;
      document.getElementById("minutesInput").value = state.minutes;
      els.settingsOverlay.classList.add("show");
    });

    document.getElementById("closeSettingsBtn").addEventListener("click", () => els.settingsOverlay.classList.remove("show"));

    document.getElementById("saveSettingsBtn").addEventListener("click", () => {
      state.apiKey = document.getElementById("apiKeyInput").value.trim();
      state.model = document.getElementById("modelInput").value.trim() || "models/gemini-2.5-flash-native-audio-preview-09-2025";
      state.voice = document.getElementById("voiceSelect").value;
      state.gasUrl = document.getElementById("gasUrlInput").value.trim();
      state.token = document.getElementById("tokenInput").value.trim();
      state.minutes = Math.max(1, parseInt(document.getElementById("minutesInput").value || "15", 10));

      localStorage.setItem(STORAGE.apiKey, state.apiKey);
      localStorage.setItem(STORAGE.model, state.model);
      localStorage.setItem(STORAGE.voice, state.voice);
      localStorage.setItem(STORAGE.gasUrl, state.gasUrl);
      localStorage.setItem(STORAGE.token, state.token);
      localStorage.setItem(STORAGE.minutes, String(state.minutes));

      els.settingsOverlay.classList.remove("show");
      els.timerText.textContent = `${String(state.minutes).padStart(2, "0")}:00`;
      loadConfig();
    });

    loadConfig();
  </script>
</body>
</html>
