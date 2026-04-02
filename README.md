<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Amr Translate - النسخة الاحترافية</title>
    <style>
        :root {
            --bg: #f5f7fa;
            --card: rgba(255, 255, 255, 0.6);
            --text: #2d3436;
            --accent: #6c5ce7;
            --border: rgba(226, 232, 240, 0.5);
            --textarea-bg: rgba(250, 250, 250, 0.7);
        }

        [data-theme="dark"] {
            --bg: #1a1c1e;
            --card: rgba(45, 47, 49, 0.6);
            --text: #e2e8f0;
            --accent: #a29bfe;
            --border: rgba(63, 65, 68, 0.5);
            --textarea-bg: rgba(36, 38, 40, 0.7);
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg);
            background-image: linear-gradient(135deg, var(--bg) 0%, #dde4eb 100%);
            color: var(--text);
            transition: all 0.3s ease;
            margin: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
        }
        
        [data-theme="dark"] body {
            background-image: linear-gradient(135deg, var(--bg) 0%, #111315 100%);
        }

        .header { padding: 30px; text-align: center; position: relative; width: 100%; max-width: 1000px; }
        
        .theme-toggle {
            position: absolute;
            top: 30px;
            left: 20px;
            cursor: pointer;
            background: var(--card);
            border: 1px solid var(--border);
            padding: 8px 15px;
            border-radius: 20px;
            color: var(--text);
            font-size: 14px;
            backdrop-filter: blur(10px);
        }

        .main-container {
            width: 90%;
            max-width: 1000px;
            background: var(--card);
            border-radius: 24px;
            box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.15);
            padding: 25px;
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.18);
        }

        .controls {
            display: flex;
            justify-content: space-between;
            margin-bottom: 20px;
            gap: 10px;
            flex-wrap: wrap;
        }

        select, .file-btn {
            background: var(--textarea-bg);
            color: var(--text);
            border: 1px solid var(--border);
            padding: 12px;
            border-radius: 12px;
            outline: none;
            cursor: pointer;
            font-weight: 500;
        }

        .translation-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .box-wrapper { position: relative; }

        textarea, .output-box {
            width: 100%;
            height: 280px;
            border: 1px solid var(--border);
            padding: 20px;
            font-size: 18px;
            border-radius: 18px;
            background: var(--textarea-bg);
            color: var(--text);
            resize: none;
            outline: none;
            box-sizing: border-box;
            line-height: 1.6;
        }

        .voice-btn {
            position: absolute;
            bottom: 15px;
            left: 15px;
            background: var(--accent);
            color: white;
            border: none;
            width: 45px;
            height: 45px;
            border-radius: 50%;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            transition: 0.3s;
        }
        
        .voice-btn:hover { transform: scale(1.1); background: #5b4cc4; }

        .footer-tools {
            margin-top: 25px;
            display: flex;
            gap: 15px;
            justify-content: center;
        }

        .btn-main {
            background: var(--accent);
            color: white;
            padding: 12px 35px;
            border: none;
            border-radius: 12px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.3s;
        }
        
        .btn-main:hover { opacity: 0.9; transform: translateY(-2px); }

        @media (max-width: 768px) { .translation-grid { grid-template-columns: 1fr; } }
    </style>
</head>
<body>

    <div class="header">
        <button class="theme-toggle" onclick="toggleTheme()">🌓 تبديل الوضع</button>
        <h1 style="margin:0;">Amr <span style="font-weight:300">Translate</span></h1>
        <p style="opacity:0.7">مترجم زجاجي يدعم العربية، الإنجليزية، الفرنسية، والألمانية</p>
    </div>

    <div class="main-container">
        <div class="controls">
            <div>
                <select id="sourceLang">
                    <option value="en">الإنجليزية</option>
                    <option value="ar">العربية</option>
                    <option value="fr">الفرنسية</option>
                    <option value="de">الألمانية</option>
                </select>
                <label class="file-btn" for="fileInput">📁 رفع ملف</label>
                <input type="file" id="fileInput" hidden accept=".txt">
            </div>
            
            <select id="targetLang">
                <option value="ar" selected>العربية</option>
                <option value="en">الإنجليزية</option>
                <option value="fr">الفرنسية</option>
                <option value="de">الألمانية</option>
            </select>
        </div>

        <div class="translation-grid">
            <div class="box-wrapper">
                <textarea id="inputText" placeholder="اكتب شيئاً لترجمته..."></textarea>
                <button class="voice-btn" onclick="speak('inputText', 'sourceLang')" title="نطق النص">🔊</button>
            </div>
            
            <div class="box-wrapper">
                <div id="outputText" class="output-box">الترجمة ستظهر هنا...</div>
                <button class="voice-btn" onclick="speak('outputText', 'targetLang')" title="نطق الترجمة">🔊</button>
            </div>
        </div>

        <div class="footer-tools">
            <button class="btn-main" onclick="copyText()">نسخ الترجمة</button>
            <button onclick="clearAll()" style="background:none; border:none; color:var(--text); cursor:pointer;">مسح الكل</button>
        </div>
    </div>

    <script>
        function toggleTheme() {
            const body = document.body;
            const currentTheme = body.getAttribute('data-theme');
            body.setAttribute('data-theme', currentTheme === 'dark' ? 'light' : 'dark');
        }

        document.getElementById('fileInput').addEventListener('change', function(e) {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (e) => {
                document.getElementById('inputText').value = e.target.result;
                translate();
            };
            reader.readAsText(file);
        });

        async function translate() {
            const text = document.getElementById('inputText').value;
            const outputDiv = document.getElementById('outputText');
            
            if(!text.trim()) {
                outputDiv.innerText = "الترجمة ستظهر هنا...";
                return;
            }
            
            const s = document.getElementById('sourceLang').value;
            const t = document.getElementById('targetLang').value;
            
            try {
                const r = await fetch(`https://api.mymemory.translated.net/get?q=${encodeURIComponent(text)}&langpair=${s}|${t}`);
                const d = await r.json();
                outputDiv.innerText = d.responseData.translatedText;
            } catch(e) { 
                outputDiv.innerText = "حدث خطأ في الاتصال.";
            }
        }

        function speak(id, langId) {
            const el = document.getElementById(id);
            const text = el.value || el.innerText;
            if(!text || text.includes("...")) return;
            
            window.speechSynthesis.cancel();
            const msg = new SpeechSynthesisUtterance(text);
            msg.lang = document.getElementById(langId).value;
            window.speechSynthesis.speak(msg);
        }

        let timer;
        document.getElementById('inputText').addEventListener('input', () => {
            clearTimeout(timer);
            timer = setTimeout(translate, 800);
        });

        function copyText() {
            const text = document.getElementById('outputText').innerText;
            if(text.includes("...")) return;
            navigator.clipboard.writeText(text);
            alert("تم النسخ!");
        }

        function clearAll() {
            document.getElementById('inputText').value = "";
            document.getElementById('outputText').innerText = "الترجمة ستظهر هنا...";
            window.speechSynthesis.cancel();
        }
    </script>
</body>
</html>
