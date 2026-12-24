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
      --live: #5B8FB9;
      --live-active: #E0825B;
      --shadow: 0 8px 22px rgba(45, 55, 72, 0.08);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      background: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Noto Sans KR", sans-serif;
      overflow: hidden;
    }

    .app {
      max-width: 780px;
      height: 100dvh;
      margin: 0 auto;
      padding: 16px 18px 22px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    /* 상단 바 */
    .topbar {
      background: var(--card);
      border-radius: 20px;
      padding: 12px 16px;
      box-shadow: var(--shadow);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-shrink: 0;
    }

    .meta {
      display: flex;
      align-items: center;
      gap: 8px;
      min-width: 0;
    }

    .badge {
      background: var(--primary-soft);
      color: #1E4E79;
      font-weight: 800;
      font-size: 14px;
      padding: 6px 10px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .topic-label {
      font-size: 15px;
      font-weight: 700;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .timer-wrap {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-shrink: 0;
    }

    .timer-bar {
      width: 86px;
      height: 12px;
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
      font-size: 14px;
      font-weight: 800;
      color: var(--muted);
      min-width: 46px;
      text-align: right;
    }

    .icon-btn {
      border: none;
      background: #F1F5F9;
      color: var(--text);
      border-radius: 12px;
      padding: 8px 11px;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
    }

    .end-btn {
      border: none;
      background: #FEE2E2;
      color: #991B1B;
      border-radius: 12px;
      padding: 8px 12px;
      font-size: 14px;
      font-weight: 800;
      cursor: pointer;
    }

    /* 메인 대화 무대 */
    .stage {
      flex: 1;
      min-height: 0;
      background: var(--card);
      border-radius: 28px;
      box-shadow: var(--shadow);
      padding: 24px 20px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 18px;
      text-align: center;
    }

    .avatar {
      width: 144px;
      height: 144px;
      border-radius: 50%;
      background: var(--accent-soft);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 74px;
      transition: transform 0.25s ease, box-shadow 0.25s ease, background-color 0.25s ease;
    }

    .avatar.listening {
      background: var(--primary-soft);
      box-shadow: 0 0 0 14px rgba(91, 143, 185, 0.16);
      animation: breathe 2.2s infinite ease-in-out;
    }

    .avatar.speaking {
      background: #FFF1E6;
      box-shadow: 0 0 0 18px rgba(224, 130, 91, 0.22);
      animation: bounce 0.9s infinite ease-in-out;
    }

    @keyframes breathe {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.05); }
    }

    @keyframes bounce {
      0%, 100% { transform: translateY(0) scale(1.04); }
      50% { transform: translateY(-7px) scale(1.06); }
    }

    .state-pill {
      padding: 8px 18px;
      border-radius: 999px;
      font-size: 16px;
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
      max-width: 600px;
      min-height: 92px;
      background: var(--primary-soft);
      color: #1E3A5F;
      border-radius: 22px;
      padding: 18px 22px;
      font-size: clamp(19px, 2.7vw, 24px);
      font-weight: 800;
      line-height: 1.45;
      word-break: keep-all;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .sub-caption {
      min-height: 24px;
      font-size: 15px;
      font-weight: 600;
      color: var(--muted);
    }

    /* 하단 원터치 Live 연결 버튼 */
    .live-btn {
      width: 100%;
      border: none;
      border-radius: 26px;
      padding: 22px;
      background: var(--live);
      color: #FFFFFF;
      font-size: 23px;
      font-weight: 900;
      cursor: pointer;
      box-shadow: 0 8px 20px rgba(91, 143, 185, 0.35);
      flex-shrink: 0;
      transition: background-color 0.2s, transform 0.12s;
    }

    .live-btn:active {
      transform: scale(0.98);
    }

    .live-btn.connected {
      background: var(--live-active);
      box-shadow: 0 8px 20px rgba(224, 130, 91, 0.35);
    }

    /* 모달 */
    .overlay {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.45);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 50;
    }

    .overlay.show { display: flex; }

    .modal {
      width: 100%;
      max-width: 460px;
      background: #FFFFFF;
      border-radius: 22px;
      padding: 22px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      max-height: 90dvh;
      overflow-y: auto;
    }

    .modal h3 { margin: 0; font-size: 19px; }

    .modal label {
      display: block;
      font-size: 13px;
      font-weight: 700;
      color: var(--muted);
      margin-bottom: 4px;
    }

    .modal input, .modal select {
      width: 100%;
      padding: 11px 12px;
      border: 1px solid #CBD5E1;
      border-radius: 12px;
      font-size: 14px;
      background: #FFF;
    }

    .modal-actions {
      display: flex;
      gap: 8px;
      margin-top: 6px;
    }

    .modal-actions button {
      flex: 1;
      padding: 12px;
      border: none;
      border-radius: 12px;
      font-size: 15px;
      font-weight: 800;
      cursor: pointer;
    }

    .btn-primary { background: var(--primary); color: #FFF; }
    .btn-secondary { background: #E2E8F0; color: var(--text); }

    .report-box {
      background: var(--warm-soft);
      border-radius: 14px;
      padding: 14px;
      font-size: 14px;
      line-height: 1.6;
      white-space: pre-wrap;
    }
  </style>
</head>
<body>
  <div class="app">
    <header class="topbar">
      <div class="meta">
        <span class="badge" id="subjectBadge">국어</span>
        <span class="topic-label" id="topicLabel">설정 불러오는 중...</span>
      </div>
      <div class="timer-wrap">
        <div class="timer-bar"><div class="timer-fill" id="timerFill"></div></div>
        <span class="timer-text" id="timerText">15:00</span>
        <button class="icon-btn" id="openSettingsBtn" aria-label="부모님 설정">⚙️</button>
        <button class="end-btn" id="finishBtn">마치기</button>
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

  <!-- 부모님 설정 모달 -->
  <div class="overlay" id="settingsOverlay">
    <div class="modal">
      <h3>부모님 Live 연결 설정</h3>
      <div>
        <label for="apiKeyInput">Gemini API 키 (Live 음성용 · 기기 내부 저장)</label>
        <input id="apiKeyInput" type="password" placeholder="AIza..." />
      </div>
      <div>
        <label for="voiceSelect">또또 고정 목소리</label>
        <select id="voiceSelect">
          <option value="Aoede">Aoede (따뜻하고 부드러운 톤)</option>
          <option value="Kore">Kore (차분하고 또렷한 톤)</option>
          <option value="Puck">Puck (밝고 친근한 친구 톤)</option>
          <option value="Charon">Charon (낮고 안정적인 톤)</option>
        </select>
      </div>
      <div>
        <label for="gasUrlInput">Apps Script 웹 앱 URL (시트 연동·리포트용)</label>
        <input id="gasUrlInput" type="url" placeholder="https://script.google.com/macros/s/.../exec" />
      </div>
      <div>
        <label for="tokenInput">APP_TOKEN (스크립트 속성과 동일)</label>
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

  <!-- 세션 종료 리포트 모달 -->
  <div class="overlay" id="reportOverlay">
    <div class="modal">
      <h3>오늘의 학습 리포트</h3>
      <div class="report-box" id="reportContent">대화 내용을 분석하고 저장 중입니다...</div>
      <div class="modal-actions">
        <button class="btn-primary" id="newSessionBtn">새 세션 시작</button>
      </div>
    </div>
  </div>

  <script>
    const STORAGE = {
      apiKey: "toto_live_api_key",
      voice: "toto_live_voice",
      gasUrl: "toto_gas_url",
      token: "toto_app_token",
      minutes: "toto_minutes",
    };

    const LIVE_MODEL = "models/gemini-2.5-flash-native-audio-preview-09-2025";
    const WS_ENDPOINT =
      "wss://generativelanguage.googleapis.com/ws/google.ai.generativelanguage.v1beta.GenerativeService.BidiGenerateContent";

    const state = {
      apiKey: localStorage.getItem(STORAGE.apiKey) || "",
      voice: localStorage.getItem(STORAGE.voice) || "Aoede",
      gasUrl: localStorage.getItem(STORAGE.gasUrl) || "",
      token: localStorage.getItem(STORAGE.token) || "",
      minutes: parseInt(localStorage.getItem(STORAGE.minutes) || "15", 10),
      config: {
        subject: "국어",
        topic: "학교생활과 규칙",
        targets: "교실, 준비물, 차례, 기다리다",
        level: "하",
        memo: "천천히 1~2문장으로만 말하고, 재촉하지 말아줘.",
      },
      sessionId: makeSessionId(),
      turns: [],
      currentUserBuf: "",
      currentAiBuf: "",
      lastTurnEndTime: Date.now(),
      remainingSec: 15 * 60,
      totalSec: 15 * 60,
      timerId: null,
      warned13Min: false,
      connected: false,
      finishing: false,

      // 오디오/WebSocket 객체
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

    // 1. Google Sheets(01_학습설정) 불러오기
    async function loadConfig() {
      if (!state.gasUrl || !state.token) {
        els.subjectBadge.textContent = state.config.subject;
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
        }
      } catch (e) {
        els.topicLabel.textContent = state.config.topic + " (기본값)";
      }
    }

    function buildSystemPrompt() {
      return [
        '너는 초등학교 1학년 자폐 스펙트럼 성향의 아이와 실시간 음성으로 대화하는 가장 다정하고 차분한 친구 "또또"야.',
        '[핵심 대화 규칙]',
        '1. 항상 부드럽고 느긋한 속도의 한국어 반말로, 한 번에 1~2문장 이내의 아주 쉬운 단어만 써서 말해줘.',
        '2. 아이가 대답하기 전 머뭇거리거나 단어로만 말해도 절대 재촉하거나 교정하지 말고 먼저 다정하게 받아줘.',
        '3. 비유나 추상적인 질문은 쓰지 말고, 한 번에 하나의 간단한 질문(또는 선택지 최대 2개)만 해줘.',
        '4. 아이가 3~4번 반응하면 "우와, 정말 잘했어!"라고 따뜻하게 칭찬해 줘.',
        '',
        '[오늘의 학습 설정]',
        `- 과목: ${state.config.subject}`,
        `- 주제: ${state.config.topic}`,
        `- 목표 어휘/개념: ${state.config.targets}`,
        `- 난이도: ${state.config.level}`,
        `- 부모 특별메모: ${state.config.memo}`,
      ].join("\n");
    }

    // 2. PCM 오디오 변환 유틸 (입력 16kHz / 출력 24kHz)
    function floatTo16BitPCMBase64(float32Array) {
      const buffer = new ArrayBuffer(float32Array.length * 2);
      const view = new DataView(buffer);
      for (let i = 0; i < float32Array.length; i++) {
        const s = Math.max(-1, Math.min(1, float32Array[i]));
        view.setInt16(i * 2, s < 0 ? s * 0x8000 : s * 0x7fff, true);
      }
      const bytes = new Uint8Array(buffer);
      let binary = "";
      for (let i = 0; i < bytes.byteLength; i++) {
        binary += String.fromCharCode(bytes[i]);
      }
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
        let sum = 0;
        let count = 0;
        for (let j = start; j < end; j++) {
          sum += buffer[j];
          count++;
        }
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
      state.activeSources.forEach((s) => {
        try { s.stop(); } catch (_) {}
      });
      state.activeSources = [];
      if (state.audioCtx) state.nextPlayTime = state.audioCtx.currentTime;
    }

    // 3. Gemini Live WebSocket 연결 및 시작
    async function startLive() {
      if (!state.apiKey) {
        els.settingsOverlay.classList.add("show");
        return;
      }

      try {
        setVisualState("idle", "또또를 부르는 중...");
        state.audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        if (state.audioCtx.state === "suspended") await state.audioCtx.resume();
        state.nextPlayTime = state.audioCtx.currentTime;

        state.micStream = await navigator.mediaDevices.getUserMedia({
          audio: {
            echoCancellation: true,
            noiseSuppression: true,
            autoGainControl: true,
          },
        });

        const url = `${WS_ENDPOINT}?key=${encodeURIComponent(state.apiKey)}`;
        state.ws = new WebSocket(url);

        state.ws.onopen = () => {
          state.connected = true;
          els.liveToggleBtn.classList.add("connected");
          els.liveToggleBtn.textContent = "📞 대화 잠시 멈추기";

          // Live 세션 초기 설정 (음성 출력 + 양방향 전사 로그 + 여유 대기)
          const setupMsg = {
            setup: {
              model: LIVE_MODEL,
              generationConfig: {
                responseModalities: ["AUDIO"],
                speechConfig: {
                  voiceConfig: {
                    prebuiltVoiceConfig: {
                      voiceName: state.voice,
                    },
                  },
                },
              },
              systemInstruction: {
                parts: [{ text: buildSystemPrompt() }],
              },
              inputAudioTranscription: {},
              outputAudioTranscription: {},
            },
          };
          state.ws.send(JSON.stringify(setupMsg));
        };

        state.ws.onmessage = async (event) => {
          const text = event.data instanceof Blob ? await event.data.text() : event.data;
          let msg;
          try { msg = JSON.parse(text); } catch (_) { return; }

          if (msg.setupComplete) {
            startMicStreaming();
            setVisualState("listening", "연결 완료 · 또또가 먼저 인사할게");
            // 또또가 먼저 따뜻하게 인사하도록 트리거
            state.ws.send(
              JSON.stringify({
                clientContent: {
                  turns: [
                    {
                      role: "user",
                      parts: [
                        {
                          text: `안녕 또또야! 오늘 주제(${state.config.topic})로 나한테 먼저 짧고 다정하게 인사해 줘.`,
                        },
                      ],
                    },
                  ],
                  turnComplete: true,
                },
              })
            );
            startTimer();
            return;
          }

          const sc = msg.serverContent;
          if (!sc) return;

          // 아이가 중간에 말을 시작하면 기존 오디오 부드럽게 중단
          if (sc.interrupted) {
            stopAllAudioPlayback();
            setVisualState("listening", "듣고 있어 · 편하게 말해줘");
          }

          // 아이 발화 전사 누적
          if (sc.inputTranscription && sc.inputTranscription.text) {
            state.currentUserBuf += sc.inputTranscription.text;
            els.userCaption.textContent = `내가 한 말: ${state.currentUserBuf.trim()}`;
          }

          // 또또 답변 전사 누적
          if (sc.outputTranscription && sc.outputTranscription.text) {
            state.currentAiBuf += sc.outputTranscription.text;
            els.aiBubble.textContent = state.currentAiBuf.trim();
          }

          // 실시간 네이티브 오디오 재생
          if (sc.modelTurn && Array.isArray(sc.modelTurn.parts)) {
            for (const part of sc.modelTurn.parts) {
              if (part.inlineData && part.inlineData.data) {
                playPCM24kBase64(part.inlineData.data);
              }
            }
          }

          // 1턴 종료 시 대화 로그 저장
          if (sc.turnComplete) {
            const u = state.currentUserBuf.trim();
            const a = state.currentAiBuf.trim();
            if (u || a) {
              const delaySec = Math.max(0, Math.round((Date.now() - state.lastTurnEndTime) / 1000));
              state.turns.push({ user: u || "(인사/듣기)", ai: a || "(음성 응답)", delaySec });
            }
            state.currentUserBuf = "";
            state.currentAiBuf = "";
            state.lastTurnEndTime = Date.now();
          }
        };

        state.ws.onerror = () => {
          setVisualState("idle", "연결이 불안정해 · 다시 눌러줘");
        };

        state.ws.onclose = () => {
          if (!state.finishing) stopLive(false);
        };
      } catch (err) {
        setVisualState("idle", "마이크 권한과 API 키를 확인해 주세요");
      }
    }

    function startMicStreaming() {
      if (!state.audioCtx || !state.micStream) return;
      const source = state.audioCtx.createMediaStreamSource(state.micStream);
      const processor = state.audioCtx.createScriptProcessor(4096, 1, 1);
      state.micProcessor = processor;

      processor.onaudioprocess = (e) => {
        if (!state.connected || !state.ws || state.ws.readyState !== WebSocket.OPEN) return;
        const input = e.inputBuffer.getChannelData(0);
        const pcm16k = downsampleTo16k(input, state.audioCtx.sampleRate);
        const base64Audio = floatTo16BitPCMBase64(pcm16k);
        state.ws.send(
          JSON.stringify({
            realtimeInput: {
              mediaChunks: [
                {
                  mimeType: "audio/pcm;rate=16000",
                  data: base64Audio,
                },
              ],
            },
          })
        );
      };

      source.connect(processor);
      processor.connect(state.audioCtx.destination);
    }

    function stopLive(resetText = true) {
      state.connected = false;
      stopAllAudioPlayback();

      if (state.micProcessor) {
        try { state.micProcessor.disconnect(); } catch (_) {}
        state.micProcessor = null;
      }
      if (state.micStream) {
        state.micStream.getTracks().forEach((t) => t.stop());
        state.micStream = null;
      }
      if (state.ws) {
        try { state.ws.close(); } catch (_) {}
        state.ws = null;
      }
      if (state.audioCtx) {
        try { state.audioCtx.close(); } catch (_) {}
        state.audioCtx = null;
      }

      els.liveToggleBtn.classList.remove("connected");
      els.liveToggleBtn.textContent = "📞 또또 만나기 (실시간 대화 시작)";
      if (resetText) setVisualState("idle", "잠시 쉬는 중 · 다시 눌러줘");
    }

    // 4. 15분 시각 타이머 & 13분 마무리 예고
    function startTimer() {
      clearInterval(state.timerId);
      state.totalSec = Math.max(60, state.minutes * 60);
      state.remainingSec = state.totalSec;
      state.warned13Min = false;

      const tick = () => {
        const m = Math.floor(state.remainingSec / 60);
        const s = state.remainingSec % 60;
        els.timerText.textContent = `${String(m).padStart(2, "0")}:${String(s).padStart(2, "0")}`;
        const ratio = Math.max(0, state.remainingSec / state.totalSec);
        els.timerFill.style.width = `${ratio * 100}%`;

        if (state.remainingSec <= 120 && !state.warned13Min) {
          state.warned13Min = true;
          els.timerFill.style.backgroundColor = "#E0825B";
          if (state.ws && state.ws.readyState === WebSocket.OPEN) {
            state.ws.send(
              JSON.stringify({
                clientContent: {
                  turns: [
                    {
                      role: "user",
                      parts: [
                        {
                          text: "이제 2분 뒤에 마칠 시간이야. 아이가 놀라지 않게 다정하게 마무리 예고를 짧게 말해줘.",
                        },
                      ],
                    },
                  ],
                  turnComplete: true,
                },
              })
            );
          }
        }

        if (state.remainingSec <= 0) {
          finishSession(true);
          return;
        }
        state.remainingSec -= 1;
      };

      tick();
      state.timerId = setInterval(tick, 1000);
    }

    // 5. 세션 종료 -> 기존 Code.gs(finishSession) 자동 전송 및 리포트
    async function finishSession(autoEnded = false) {
      if (state.finishing) return;
      state.finishing = true;
      clearInterval(state.timerId);
      stopLive(false);

      // 미완료 버퍼가 있으면 마지막 턴으로 반영
      if (state.currentUserBuf.trim() || state.currentAiBuf.trim()) {
        state.turns.push({
          user: state.currentUserBuf.trim() || "(음성)",
          ai: state.currentAiBuf.trim() || "(음성)",
          delaySec: 0,
        });
      }

      els.reportOverlay.classList.add("show");

      if (!state.gasUrl || !state.token) {
        els.reportContent.textContent = "Apps Script URL/토큰이 비어 있어 자동 리포트 전송을 건너뛰었습니다.";
        return;
      }
      if (state.turns.length === 0) {
        els.reportContent.textContent = "저장할 대화 기록이 없어 세션이 종료되었습니다.";
        return;
      }

      els.reportContent.textContent = "대화 원문 저장, AI 평가, 리포트 메일 발송 중...";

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
            `${autoEnded ? "15분이 되어 자동으로 마쳤어요.\n" : ""}이해도: ${ev["이해도수준"]}\n` +
            `반응 어휘: ${ev["반응한_어휘"]}\n` +
            `막힌 지점: ${ev["문제점_막힌지점"]}\n` +
            `내일 추천: ${ev["보완점_내일추천"]}\n` +
            `메일 발송: ${data.report.emailStatus}`;
        } else {
          els.reportContent.textContent = data.error || "리포트 처리 결과를 시트에서 확인해 주세요.";
        }
      } catch (e) {
        els.reportContent.textContent = "전송 중 오류가 발생했습니다. 네트워크와 배포 URL을 확인해 주세요.";
      }
    }

    // 이벤트 연결
    els.liveToggleBtn.addEventListener("click", () => {
      if (state.connected) stopLive(true);
      else startLive();
    });

    document.getElementById("finishBtn").addEventListener("click", () => finishSession(false));

    document.getElementById("newSessionBtn").addEventListener("click", () => {
      state.turns = [];
      state.currentUserBuf = "";
      state.currentAiBuf = "";
      state.sessionId = makeSessionId();
      state.finishing = false;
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
      document.getElementById("voiceSelect").value = state.voice;
      document.getElementById("gasUrlInput").value = state.gasUrl;
      document.getElementById("tokenInput").value = state.token;
      document.getElementById("minutesInput").value = state.minutes;
      els.settingsOverlay.classList.add("show");
    });

    document.getElementById("closeSettingsBtn").addEventListener("click", () => {
      els.settingsOverlay.classList.remove("show");
    });

    document.getElementById("saveSettingsBtn").addEventListener("click", () => {
      state.apiKey = document.getElementById("apiKeyInput").value.trim();
      state.voice = document.getElementById("voiceSelect").value;
      state.gasUrl = document.getElementById("gasUrlInput").value.trim();
      state.token = document.getElementById("tokenInput").value.trim();
      state.minutes = Math.max(1, parseInt(document.getElementById("minutesInput").value || "15", 10));

      localStorage.setItem(STORAGE.apiKey, state.apiKey);
      localStorage.setItem(STORAGE.voice, state.voice);
      localStorage.setItem(STORAGE.gasUrl, state.gasUrl);
      localStorage.setItem(STORAGE.token, state.token);
      localStorage.setItem(STORAGE.minutes, String(state.minutes));

      els.settingsOverlay.classList.remove("show");
      loadConfig();
    });

    // 시작 초기화
    loadConfig();
  </script>
</body>
</html>
