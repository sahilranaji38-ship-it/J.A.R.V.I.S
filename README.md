<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>J.A.R.V.I.S. - Speak & Recreate</title>
    <style>
        body {
            background-color: #02060c;
            color: #00f0ff;
            font-family: 'Courier New', Courier, monospace;
            margin: 0;
            padding: 15px;
            display: flex;
            flex-direction: column;
            align-items: center;
            overflow-x: hidden;
        }
        #jarvis-core {
            width: 140px;
            height: 140px;
            border: 4px solid #00a8ff;
            border-top: 4px dashed #00f0ff;
            border-bottom: 4px dashed #00f0ff;
            border-radius: 50%;
            margin-top: 25px;
            box-shadow: 0 0 25px rgba(0, 240, 255, 0.4);
            animation: rotateCore 4s linear infinite, pulseGlow 1.5s ease-in-out infinite alternate;
            cursor: pointer;
        }
        @keyframes rotateCore { 100% { transform: rotate(360deg); } }
        @keyframes pulseGlow { 0% { box-shadow: 0 0 15px rgba(0, 168, 255, 0.3); } 100% { box-shadow: 0 0 35px rgba(0, 240, 255, 0.7); } }
        #status-panel {
            margin-top: 15px;
            font-size: 11px;
            letter-spacing: 1px;
            text-shadow: 0 0 5px #00f0ff;
            text-align: center;
        }
        #dynamic-container {
            width: 100%;
            max-width: 400px;
            margin-top: 20px;
            display: flex;
            flex-direction: column;
            gap: 12px;
        }
        .widget {
            border: 1px solid rgba(0, 240, 255, 0.3);
            background: rgba(0, 240, 255, 0.02);
            padding: 12px;
            border-radius: 4px;
            box-shadow: inset 0 0 10px rgba(0, 240, 255, 0.1);
            font-size: 13px;
        }
        .btn-panel { display: flex; gap: 10px; margin-top: 10px; }
        .trade-btn {
            flex: 1; padding: 8px; border: 1px solid #00f0ff;
            background: transparent; color: #00f0ff; font-weight: bold; cursor: pointer;
        }
        #input-panel {
            width: 100%; max-width: 400px; display: flex; gap: 8px; margin-top: 15px;
        }
        #chat-input {
            flex: 1; background: #010a12; border: 1px solid #00f0ff;
            color: #00f0ff; padding: 10px; border-radius: 4px; outline: none;
        }
        #mic-btn {
            background: #010a12; border: 1px solid #00f0ff; color: #00f0ff;
            padding: 0 15px; border-radius: 4px; cursor: pointer;
        }
    </style>
</head>
<body>

    <div id="jarvis-core" onclick="startVoiceRecognition()"></div>
    <div id="status-panel">⚡ J.A.R.V.I.S. // XM_GLOBAL: READY // VOICE_OUTPUT: READY</div>

    <div id="input-panel">
        <input type="text" id="chat-input" placeholder="Boliye ya type karein, Sir..." onkeydown="if(event.key === 'Enter') processCommand(this.value)">
        <button id="mic-btn" onclick="startVoiceRecognition()">🎙️</button>
    </div>

    <div id="dynamic-container">
        <div class="widget" id="xm-meta-panel">
            <strong>[XM_GLOBAL_LIVE]: Active Monitoring</strong><br>
            <span style="color: #aaa;">EUR/USD:</span> <span id="eurusd-rate">1.0914</span> | 
            <span style="color: #aaa;">GBP/USD:</span> <span id="gbpusd-rate">1.2745</span><br>
            <span style="color: #aaa;">Demo Balance:</span> <span style="color: #00ff66;">$10,000.00 USD</span>
        </div>
        
        <div class="widget" id="log-panel">
            <strong>[JARVIS]:</strong> Systems fully online, Sir. Tap the core to speak. I will now respond with a synthetic voice matrix.
        </div>
    </div>

    <script>
        // Fake Market Data updates
        setInterval(() => {
            document.getElementById('eurusd-rate').innerText = (1.0910 + Math.random() * 0.0030).toFixed(4);
            document.getElementById('gbpusd-rate').innerText = (1.2730 + Math.random() * 0.0040).toFixed(4);
        }, 3000);

        // Text-to-Speech Function (Jarvis ki Awaaz)
        function jarvisSpeak(text) {
            if ('speechSynthesis' in window) {
                window.speechSynthesis.cancel(); // Purani awaaz roko
                const utterance = new SpeechSynthesisUtterance(text);
                utterance.lang = 'hi-IN'; // Hindi/Hinglish accent
                utterance.pitch = 1.0;
                utterance.rate = 1.0;
                window.speechSynthesis.speak(utterance);
            }
        }

        // Voice Input Matrix
        function startVoiceRecognition() {
            if ('webkitSpeechRecognition' in window || 'SpeechRecognition' in window) {
                const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
                const recognition = new SpeechRecognition();
                recognition.lang = 'hi-IN';
                
                document.getElementById('status-panel').innerText = "🎙️ JARVIS LISTENING...";
                recognition.start();
                
                recognition.onresult = function(event) {
                    let text = event.results[0][0].transcript;
                    document.getElementById('chat-input').value = text;
                    processCommand(text);
                };
            } else {
                alert("Browser voice recognition support nahi karta.");
            }
        }

        // Command Processing Logic
        function processCommand(cmd) {
            let container = document.getElementById('dynamic-container');
            let log = document.getElementById('log-panel');
            document.getElementById('status-panel').innerText = "⚡ SYSTEM: ONLINE // XM_GLOBAL: READY";
            let cleanCmd = cmd.toLowerCase();

            // Condition 1: Normal Conversation / Greeting
            if (cleanCmd.includes('kaise ho') || cleanCmd.includes('hello') || cleanCmd.includes('hi')) {
                let reply = "Main bilkul theek hoon, Sir. Aapka trading panel aur dynamic matrix puri tarah active hain. Agla nirdesh dein.";
                log.innerHTML = `<strong>[JARVIS]:</strong> ${reply}`;
                jarvisSpeak(reply);
            }
            
            // Condition 2: Dynamic Panels Recreation (add calculator, add clock, etc.)
            else if (cleanCmd.includes('add') || cleanCmd.includes('jodo') || cleanCmd.includes('recreate')) {
                let featureName = cmd.replace(/add|jodo|recreate/gi, '').trim();
                let newWidget = document.createElement('div');
                newWidget.className = 'widget';
                newWidget.innerHTML = `<strong>[RECREATED_MODULE]: ${featureName.toUpperCase()}</strong><br><p style='color:#aaa; font-size:11px;'>Module deployed instantly on your command.</p>`;
                container.insertBefore(newWidget, container.childNodes[2]);
                
                let reply = `Maine aapki command par, ${featureName} module interface me add kar diya hai, Sir.`;
                log.innerHTML = `<strong>[JARVIS]:</strong> ${reply}`;
                jarvisSpeak(reply);
            }
            
            // Condition 3: Trading Action Orders
            else if (cleanCmd.includes('buy') || cleanCmd.includes('sell')) {
                let orderType = cleanCmd.includes('buy') ? 'BUY' : 'SELL';
                let tradeWidget = document.createElement('div');
                tradeWidget.className = 'widget';
                tradeWidget.style.border = "1px solid #ffcc00";
                tradeWidget.innerHTML = `
                    <strong style="color:#ffcc00;">[XM_ORDER_CONFIRMATION]</strong><br>Sir, confirm to execute ${orderType} order?<br>
                    <div class="btn-panel">
                        <button class="trade-btn" style="border-color:#00ff66; color:#00ff66;" onclick="executeTrade('${orderType}', this)">YES</button>
                        <button class="trade-btn" style="border-color:#ff3333; color:#ff3333;" onclick="this.parentElement.parentElement.remove()">CANCEL</button>
                    </div>`;
                container.insertBefore(tradeWidget, container.firstChild);
                
                let reply = `Sir, maine ${orderType} order formulate kar liya hai. Kripya confirmation panel par authorize karein.`;
                log.innerHTML = `<strong>[JARVIS]:</strong> ${reply}`;
                jarvisSpeak(reply);
            }
            
            // Default condition
            else {
                let reply = `Command acknowledged, Sir. Mujhe "${cmd}" ke liye koi explicit feature script nahi mili.`;
                log.innerHTML = `<strong>[JARVIS]:</strong> ${reply}`;
                jarvisSpeak(reply);
            }
        }

        function executeTrade(type, btnElement) {
            btnElement.parentElement.parentElement.innerHTML = `<strong style="color:#00ff66;">[XM_GLOBAL_SUCCESS]</strong><br>Order Type: ${type} // Executed successfully.`;
            jarvisSpeak(`Order successfully executed on XM Global matrix, Sir.`);
        }
    </script>
</body>
</html>
