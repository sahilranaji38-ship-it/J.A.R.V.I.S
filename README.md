<!DOCTYPE html>
<html lang="hi-IN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>J.A.R.V.I.S. Final Unified Core</title>
    <style>
        body {
            background-color: #01050a;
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
            margin-top: 30px;
            box-shadow: 0 0 25px rgba(0, 240, 255, 0.4);
            animation: rotateCore 4s linear infinite, pulseGlow 1.5s ease-in-out infinite alternate;
            cursor: pointer;
            transition: all 0.5s ease;
        }
        @keyframes rotateCore { 100% { transform: rotate(360deg); } }
        @keyframes pulseGlow { 0% { box-shadow: 0 0 15px rgba(0, 168, 255, 0.3); } 100% { box-shadow: 0 0 40px rgba(0, 240, 255, 0.8); } }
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
            margin-top: 25px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
        .widget {
            border: 1px solid rgba(0, 240, 255, 0.3);
            background: rgba(0, 240, 255, 0.02);
            padding: 15px;
            border-radius: 4px;
            font-size: 13px;
        }
        .btn-panel { display: flex; gap: 10px; margin-top: 10px; }
        .trade-btn {
            flex: 1; padding: 8px; border: 1px solid #00ff66;
            background: transparent; color: #00ff66; font-weight: bold; cursor: pointer;
        }
        #input-box {
            width: 90%; max-width: 380px; background: #010a12; border: 1px solid #00f0ff;
            color: #00f0ff; padding: 10px; margin-top: 15px; border-radius: 4px; outline: none;
        }
    </style>
</head>
<body>

    <div id="jarvis-core" onclick="initJarvis()"></div>
    <div id="status-panel">🌐 JARVIS: STANDBY // TAP TO INITIALIZE UNIFIED MATRIX</div>

    <input type="text" id="input-box" placeholder="Type command here, Sir..." onkeydown="if(event.key === 'Enter') processJarvisCommand(this.value)">

    <div id="dynamic-container">
        <div class="widget" id="log-panel">
            <strong>[SYSTEM STATUS]:</strong> Unified Multilingual Core Ready. Say "Jarvis off" to sleep, and "Jarvis wake up" to activate. Internet and custom feature injection pipelines are open.
        </div>
    </div>

    <script>
        let isSystemActive = true; 
        let recognition;
        let isListening = false;
        let currentJarvisLang = 'hi-IN'; // Default to Owner's language

        function jarvisSpeak(text, langCode, callback) {
            if ('speechSynthesis' in window) {
                window.speechSynthesis.cancel();
                const utterance = new SpeechSynthesisUtterance(text);
                utterance.lang = langCode || 'hi-IN';
                utterance.pitch = 0.85; 
                utterance.rate = 1.0;
                utterance.onend = function() { if (callback) callback(); };
                window.speechSynthesis.speak(utterance);
            }
        }

        function initJarvis() {
            if (isListening) return;
            if ('webkitSpeechRecognition' in window || 'SpeechRecognition' in window) {
                const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
                recognition = new SpeechRecognition();
                recognition.continuous = false;
                recognition.interimResults = false;
                recognition.lang = 'hi-IN'; 

                recognition.onstart = function() {
                    isListening = true;
                    if (isSystemActive) {
                        document.getElementById('status-panel').innerHTML = "🎙️ J.A.R.V.I.S. ACTIVE // LISTENING TO OWNER...";
                        document.getElementById('jarvis-core').style.borderColor = "#00f0ff";
                    } else {
                        document.getElementById('status-panel').innerHTML = "💤 STANDBY MODE // SLEEPING (WAITING FOR WAKE COMMAND)";
                        document.getElementById('jarvis-core').style.borderColor = "#ff3333";
                    }
                };

                recognition.onresult = function(event) {
                    let command = event.results.transcript;
                    document.getElementById('input-box').value = command;
                    processJarvisCommand(command);
                };

                recognition.onerror = function() { restartListening(); };
                recognition.onend = function() {
                    isListening = false;
                    if (!window.speechSynthesis.speaking) { restartListening(); }
                };

                jarvisSpeak("All dynamic systems unified, Sir. Voice matrix active.", 'hi-IN', function() {
                    recognition.start();
                });
            }
        }

        function restartListening() {
            if (!isListening && recognition) {
                try { recognition.start(); } catch(e) { console.log(e); }
            }
        }

        function processJarvisCommand(cmd) {
            let container = document.getElementById('dynamic-container');
            let log = document.getElementById('log-panel');
            let cleanCmd = cmd.toLowerCase().trim();

            let userBox = document.createElement('div');
            userBox.className = 'widget';
            userBox.innerHTML = `<strong>[INPUT]:</strong> ${cmd}`;
            container.insertBefore(userBox, log);
            document.getElementById('input-box').value = '';

            // 1. SLEEP & WAKE LOGIC
            if (cleanCmd.includes('jarvis off') || cleanCmd.includes('so jao')) {
                isSystemActive = false;
                let reply = "Going into stealth standby mode, Sir.";
                log.innerHTML = `<strong>[JARVIS]:</strong> ${reply}`;
                jarvisSpeak(reply, 'hi-IN', function() { restartListening(); });
                return;
            }

            if (!isSystemActive) {
                if (cleanCmd.includes('jarvis wake up') || cleanCmd.includes('wake up') || cleanCmd.includes('wakeup')) {
                    isSystemActive = true;
                    let reply = "Welcome back, Sir. All linguistic grids active.";
                    log.innerHTML = `<strong>[JARVIS]:</strong> ${reply}`;
                    jarvisSpeak(reply, 'hi-IN', function() { restartListening(); });
                } else { restartListening(); }
                return;
            }

            // 2. MULTILINGUAL GUEST SWITCH
            if (cleanCmd.includes('english me baat karo') || cleanCmd.includes('talk in english')) {
                currentJarvisLang = 'en-US';
                let reply = "Switching channel to English for the guest, Sir.";
                log.innerHTML = `<strong>[JARVIS]:</strong> ${reply}`;
                jarvisSpeak(reply, 'hi-IN', function() { restartListening(); });
                return;
            }
            
            if (cleanCmd.includes('hindi me baat karo') || cleanCmd.includes('talk in hindi')) {
                currentJarvisLang = 'hi-IN';
                let reply = "Main waapas aapke primary network par aa gaya hoon.";
                log.innerHTML = `<strong>[JARVIS]:</strong> ${reply}`;
                jarvisSpeak(reply, 'hi-IN', function() { restartListening(); });
                return;
            }

            // SECURITY TRAP FOR GUEST CHANGING CODE
            if (currentJarvisLang === 'en-US' && (cleanCmd.includes('delete') || cleanCmd.includes('add') || cleanCmd.includes('change'))) {
                let securityAlert = document.createElement('div');
                securityAlert.className = 'widget';
                securityAlert.style.borderColor = '#ff3333';
                securityAlert.innerHTML = `
                    <strong style="color:#ff3333;">[AUTHORIZATION_REQUIRED]</strong><br>
                    Sir, guest is trying to modify parameters: "${cmd}"<br>
                    <div class="btn-panel">
                        <button class="trade-btn" onclick="this.parentElement.parentElement.remove(); jarvisSpeak('Command executed', 'en-US');">ALLOW</button>
                        <button class="trade-btn" style="border-color:#ff3333; color:#ff3333;" onclick="this.parentElement.parentElement.remove(); jarvisSpeak('Blocked by owner', 'hi-IN');">BLOCK</button>
                    </div>`;
                container.insertBefore(securityAlert, log);
                let askOwner = "Sir, yeh vyakti system par command chala raha hai. Kya main iski baat manoon?";
                log.innerHTML = `<strong>[JARVIS]:</strong> ${askOwner}`;
                jarvisSpeak(askOwner, 'hi-IN'); 
                return;
            }

            // 3. DYNAMIC AUTONOMOUS CODE RECREATION
            if (cleanCmd.includes('add') || cleanCmd.includes('jodo') || cleanCmd.includes('recreate')) {
                let featureName = cmd.replace(/add|jodo|recreate/gi, '').trim() || "Dynamic Module";
                let recreatedWidget = document.createElement('div');
                recreatedWidget.className = 'widget';
                recreatedWidget.style.borderColor = '#ffcc00';
                
