# Kamala-ai-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI Crypto Analyzer</title>
<script src="https://js.puter.com/v2/"></script>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", system-ui, sans-serif;
    background: #0b0e11;
    color: #eaecef;
    padding: 24px 16px;
    max-width: 720px;
    margin: 0 auto;
  }
  h1 { color: #f0b90b; text-align: center; margin-bottom: 4px; font-size: 24px; }
  .subtitle { text-align: center; color: #848e9c; font-size: 13px; margin-bottom: 22px; }
  .controls { display: flex; gap: 8px; margin-bottom: 20px; flex-wrap: wrap; }
  .chips { display: flex; gap: 6px; margin-bottom: 12px; flex-wrap: wrap; }
  .chip {
    background: #1e2329; color: #848e9c; border: 1px solid #2b3139;
    padding: 6px 12px; border-radius: 20px; font-size: 12px; cursor: pointer;
  }
  .chip:hover { border-color: #f0b90b; color: #f0b90b; }
  input, button {
    padding: 12px 16px; border: none; border-radius: 8px; font-size: 14px;
  }
  input {
    flex: 1; background: #1e2329; color: #fff; border: 1px solid #2b3139;
    min-width: 140px;
  }
  input:focus { outline: none; border-color: #f0b90b; }
  button {
    background: #f0b90b; color: #000; font-weight: 700; cursor: pointer;
    white-space: nowrap;
  }
  button:disabled { opacity: 0.5; cursor: default; }
  .price-card {
    background: #1e2329; padding: 20px; border-radius: 12px;
    margin-bottom: 16px; border: 1px solid #2b3139;
  }
  .price-head { display: flex; justify-content: space-between; align-items: baseline; }
  .symbol-name { color: #848e9c; font-size: 13px; letter-spacing: 0.5px; }
  .price { font-size: 34px; font-weight: 700; margin: 4px 0 14px; }
  .up { color: #0ecb81; } .down { color: #f6465d; }
  .stats-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .stat { background: #161a1e; border-radius: 8px; padding: 10px 12px; }
  .stat-label { font-size: 11px; color: #848e9c; text-transform: uppercase; letter-spacing: 0.5px; }
  .stat-value { font-size: 15px; font-weight: 600; margin-top: 2px; }
  .ai-box {
    background: #1e2329; padding: 20px; border-radius: 12px;
    line-height: 1.65; white-space: pre-wrap; border: 1px solid #2b3139;
    font-size: 14.5px;
  }
  .ai-title {
    color: #f0b90b; font-weight: 700; margin-bottom: 10px;
    display: flex; align-items: center; gap: 8px; font-size: 13px;
    text-transform: uppercase; letter-spacing: 0.5px;
  }
  .disclaimer {
    text-align: center; color: #5e6673; font-size: 11px; margin-top: 18px;
  }
  .error { color: #f6465d; }
  .spinner {
    display: inline-block; width: 12px; height: 12px; border: 2px solid #2b3139;
    border-top-color: #f0b90b; border-radius: 50%; animation: spin 0.7s linear infinite;
  }
  @keyframes spin { to { transform: rotate(360deg); } }

  .raw-toggle {
    background: none; border: 1px solid #2b3139; color: #848e9c;
    padding: 6px 12px; font-size: 12px; border-radius: 6px; cursor: pointer;
    margin-bottom: 16px; width: 100%; text-align: left;
  }
  .raw-toggle:hover { border-color: #f0b90b; color: #f0b90b; }
  .raw-data {
    display: none; background: #161a1e; border: 1px solid #2b3139; border-radius: 8px;
    padding: 12px; margin-bottom: 16px; overflow-x: auto;
  }
  .raw-data pre {
    font-family: ui-monospace, "SF Mono", Menlo, Consolas, monospace;
    font-size: 12px; color: #b7bdc6; white-space: pre-wrap; word-break: break-all;
  }

  .chat-section {
    display: none; margin-top: 20px;
  }
  .chat-header {
    color: #f0b90b; font-weight: 700; font-size: 13px; text-transform: uppercase;
    letter-spacing: 0.5px; margin-bottom: 10px;
  }
  .chat-messages {
    display: flex; flex-direction: column; gap: 10px; margin-bottom: 12px;
    max-height: 360px; overflow-y: auto;
  }
  .msg {
    padding: 10px 14px; border-radius: 10px; font-size: 14px; line-height: 1.5;
    white-space: pre-wrap; max-width: 88%;
  }
  .msg.user {
    background: #2b3139; align-self: flex-end; color: #eaecef;
  }
  .msg.assistant {
    background: #1e2329; align-self: flex-start; color: #eaecef;
    border: 1px solid #2b3139;
  }
  .chat-input-row { display: flex; gap: 8px; }
  .chat-input-row input { background: #1e2329; }
</style>
</head>
<body>
  <h1>📊 AI Crypto Analyzer</h1>
  <div class="subtitle">Live Binance data &middot; analyzed by Claude (via Puter)</div>

  <div class="chips">
    <div class="chip" onclick="setSymbol('BTCUSDT')">BTC</div>
    <div class="chip" onclick="setSymbol('ETHUSDT')">ETH</div>
    <div class="chip" onclick="setSymbol('SOLUSDT')">SOL</div>
    <div class="chip" onclick="setSymbol('BNBUSDT')">BNB</div>
    <div class="chip" onclick="setSymbol('XRPUSDT')">XRP</div>
    <div class="chip" onclick="setSymbol('DOGEUSDT')">DOGE</div>
    <div class="chip" onclick="setSymbol('EURUSDT')">EUR</div>
    <div class="chip" onclick="setSymbol('PAXGUSDT')">GOLD (PAXG)</div>
  </div>

  <div class="controls">
    <input id="symbol" value="BTCUSDT" placeholder="e.g. BTCUSDT, ETHUSDT" onkeydown="if(event.key==='Enter') analyze()">
    <button id="btn" onclick="analyze()">Analyze</button>
  </div>

  <div id="priceCard" class="price-card" style="display:none;"></div>

  <button id="rawToggle" class="raw-toggle" style="display:none;" onclick="toggleRaw()">▸ Show raw API data (JSON)</button>
  <div id="rawData" class="raw-data"><pre id="rawDataContent"></pre></div>

  <div id="aiBox" class="ai-box" style="display:none;"></div>

  <div id="chatSection" class="chat-section">
    <div class="chat-header">💬 Ask Claude about this data</div>
    <div id="chatMessages" class="chat-messages"></div>
    <div class="chat-input-row">
      <input id="chatInput" placeholder="e.g. Is this a good entry point?" onkeydown="if(event.key==='Enter') sendChatMessage()">
      <button id="chatSendBtn" onclick="sendChatMessage()">Send</button>
    </div>
  </div>

  <div class="disclaimer">Market data from Binance public API. AI commentary is informational only — not financial advice.</div>

  <script>
    let lastRawData = null;
    let conversation = []; // full message history sent to puter.ai.chat

    function toggleRaw() {
      const box = document.getElementById('rawData');
      const toggle = document.getElementById('rawToggle');
      const showing = box.style.display === 'block';
      box.style.display = showing ? 'none' : 'block';
      toggle.textContent = (showing ? '▸ Show' : '▾ Hide') + ' raw API data (JSON)';
    }

    function setSymbol(sym) {
      document.getElementById('symbol').value = sym;
      analyze();
    }

    function fmt(n) {
      const num = parseFloat(n);
      if (isNaN(num)) return n;
      return num.toLocaleString(undefined, { maximumFractionDigits: num < 1 ? 6 : 2 });
    }

    // Races two Binance mirror hosts with a timeout, returns whichever answers first.
    async function fetchTicker(symbol) {
      const hosts = [
        'https://api.binance.com',
        'https://data-api.binance.vision'
      ];

      const attempt = (host) => {
        const controller = new AbortController();
        const timeout = setTimeout(() => controller.abort(), 5000);
        return fetch(`${host}/api/v3/ticker/24hr?symbol=${symbol}`, { signal: controller.signal })
          .then(res => res.json())
          .finally(() => clearTimeout(timeout));
      };

      try {
        return await Promise.any(hosts.map(attempt));
      } catch (e) {
        throw new Error('Could not reach Binance — check your connection and try again.');
      }
    }

    async function analyze() {
      const symbolInput = document.getElementById('symbol');
      const symbol = symbolInput.value.trim().toUpperCase();
      const btn = document.getElementById('btn');
      const priceCard = document.getElementById('priceCard');
      const aiBox = document.getElementById('aiBox');

      if (!symbol) return;

      btn.disabled = true;
      btn.textContent = 'Loading...';
      priceCard.style.display = 'none';
      aiBox.style.display = 'none';
      document.getElementById('chatSection').style.display = 'none';
      document.getElementById('rawToggle').style.display = 'none';
      conversation = [];

      try {
        // 1. Fetch LIVE 24h stats from Binance's public REST API (no key required).
        //    Two mirror hosts are tried in parallel with a short timeout so a slow/blocked
        //    endpoint never stalls the UI — whichever responds first wins.
        const data = await fetchTicker(symbol);

        if (data.code) {
          throw new Error(data.msg || 'Invalid symbol — try e.g. BTCUSDT, ETHUSDT, EURUSDT, PAXGUSDT');
        }

        lastRawData = data;

        // Raw data viewer — the exact JSON payload Binance returned
        document.getElementById('rawToggle').style.display = 'block';
        document.getElementById('rawToggle').textContent = '▸ Show raw API data (JSON)';
        document.getElementById('rawData').style.display = 'none';
        document.getElementById('rawDataContent').textContent = JSON.stringify(data, null, 2);

        const change = parseFloat(data.priceChangePercent);
        const dir = change >= 0 ? 'up' : 'down';
        const arrow = change >= 0 ? '▲' : '▼';

        // 2. Render the live price card
        priceCard.style.display = 'block';
        priceCard.innerHTML = `
          <div class="price-head">
            <span class="symbol-name">${symbol}</span>
            <span class="${dir}">${arrow} ${Math.abs(change)}%</span>
          </div>
          <div class="price ${dir}">$${fmt(data.lastPrice)}</div>
          <div class="stats-grid">
            <div class="stat"><div class="stat-label">24h High</div><div class="stat-value">$${fmt(data.highPrice)}</div></div>
            <div class="stat"><div class="stat-label">24h Low</div><div class="stat-value">$${fmt(data.lowPrice)}</div></div>
            <div class="stat"><div class="stat-label">24h Volume</div><div class="stat-value">${fmt(data.volume)} ${symbol.replace('USDT','')}</div></div>
            <div class="stat"><div class="stat-label">Weighted Avg</div><div class="stat-value">$${fmt(data.weightedAvgPrice)}</div></div>
          </div>
        `;

        // 3. Send the live data to Claude (via Puter) for a short market read
        aiBox.style.display = 'block';
        aiBox.innerHTML = '<div class="ai-title"><span class="spinner"></span> Claude is analyzing...</div>';

        if (typeof puter === 'undefined' || !puter.ai) {
          throw new Error('Puter.js failed to load — check your internet connection and reload the page.');
        }

        const systemPrompt = `You are a crypto market analyst helping a user understand LIVE Binance 24h ticker data for ${symbol}. Here is the raw data:
${JSON.stringify(data, null, 2)}

When responding: be concise, reference specific numbers from the data when relevant, and end any market-outlook statement with a brief reminder that this is not financial advice.`;

        conversation = [
          { role: 'system', content: systemPrompt },
          { role: 'user', content: `Give me a brief (under 120 words) read on ${symbol}: current momentum/sentiment, where price sits in today's range, and anything notable about volume or volatility.` }
        ];

        const timeoutMs = 25000;
        const aiTimeout = new Promise((_, reject) =>
          setTimeout(() => reject(new Error('Claude took too long to respond. If a sign-in popup opened, complete it and click Analyze again.')), timeoutMs)
        );

        const response = await Promise.race([
          puter.ai.chat(conversation, { model: 'claude-sonnet-4-6', stream: true }),
          aiTimeout
        ]);

        aiBox.innerHTML = '<div class="ai-title">🤖 Claude\'s Analysis</div>';
        const textNode = document.createElement('span');
        aiBox.appendChild(textNode);

        let gotText = false;
        let fullReply = '';
        for await (const part of response) {
          if (part?.text) {
            gotText = true;
            fullReply += part.text;
            textNode.textContent += part.text;
          }
        }

        if (!gotText) {
          textNode.textContent = 'No response text came back — try clicking Analyze again.';
        } else {
          conversation.push({ role: 'assistant', content: fullReply });
        }

        // Reveal the follow-up chat now that we have context loaded
        document.getElementById('chatSection').style.display = 'block';
        document.getElementById('chatMessages').innerHTML = '';

      } catch (err) {
        aiBox.style.display = 'block';
        aiBox.innerHTML = '<div class="ai-title error">⚠️ Error</div>' + err.message;
      }

      btn.disabled = false;
      btn.textContent = 'Analyze';
    }

    function appendChatBubble(role, text) {
      const messages = document.getElementById('chatMessages');
      const bubble = document.createElement('div');
      bubble.className = 'msg ' + role;
      bubble.textContent = text;
      messages.appendChild(bubble);
      messages.scrollTop = messages.scrollHeight;
      return bubble;
    }

    async function sendChatMessage() {
      const input = document.getElementById('chatInput');
      const sendBtn = document.getElementById('chatSendBtn');
      const text = input.value.trim();
      if (!text || conversation.length === 0) return;

      input.value = '';
      sendBtn.disabled = true;
      appendChatBubble('user', text);
      conversation.push({ role: 'user', content: text });

      const replyBubble = appendChatBubble('assistant', '...');

      try {
        const timeoutMs = 25000;
        const aiTimeout = new Promise((_, reject) =>
          setTimeout(() => reject(new Error('Claude took too long to respond.')), timeoutMs)
        );

        const response = await Promise.race([
          puter.ai.chat(conversation, { model: 'claude-sonnet-4-6', stream: true }),
          aiTimeout
        ]);

        replyBubble.textContent = '';
        let fullReply = '';
        for await (const part of response) {
          if (part?.text) {
            fullReply += part.text;
            replyBubble.textContent += part.text;
            document.getElementById('chatMessages').scrollTop = document.getElementById('chatMessages').scrollHeight;
          }
        }

        if (fullReply) {
          conversation.push({ role: 'assistant', content: fullReply });
        } else {
          replyBubble.textContent = 'No response came back — try again.';
        }
      } catch (err) {
        replyBubble.textContent = '⚠️ ' + err.message;
      }

      sendBtn.disabled = false;
    }

    // NOTE: we don't auto-run analyze() on load. Puter needs to open a sign-in
    // popup the first time it's used, and browsers block popups unless they're
    // triggered directly by a user click — so the first call must come from
    // a click on a chip or the Analyze button.
  </script>
</body>
</html>
