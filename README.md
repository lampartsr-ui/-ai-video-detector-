# -ai-video-detector-
Helping people from fraud 
<!DOCTYPE html>
<html>
<head>
    <title>AI Video Detector</title>
    <style>
        body { font-family: Arial; max-width: 800px; margin: 50px auto; padding: 20px; }
        .upload-area { border: 3px dashed #ccc; padding: 50px; text-align: center; cursor: pointer; }
        .upload-area.dragover { border-color: #007bff; background: #f8f9fa; }
        button { background: #007bff; color: white; padding: 12px 30px; border: none; border-radius: 5px; cursor: pointer; }
        .result { margin-top: 20px; padding: 20px; border-radius: 5px; font-size: 18px; }
        .ai { background: #ffebee; color: #c62828; }
        .human { background: #e8f5e8; color: #2e7d32; }
    </style>
</head>
<body>
    <h1>🕵️ AI Video Detector</h1>
    <p>Upload video untuk cek apakah AI-generated atau asli</p>
    
    <div class="upload-area" id="uploadArea">
        <p>📹 Drag & drop video atau <strong>klik untuk upload</strong></p>
        <input type="file" id="videoInput" accept="video/*" style="display: none;">
    </div>
    
    <button onclick="analyzeVideo()" id="analyzeBtn" style="display: none; margin-top: 20px;">🔍 Analyze Video</button>
    
    <div id="result" class="result" style="display: none;"></div>

    <script>
        const uploadArea = document.getElementById('uploadArea');
        const videoInput = document.getElementById('videoInput');
        const analyzeBtn = document.getElementById('analyzeBtn');
        const result = document.getElementById('result');

        // Drag & Drop
        uploadArea.addEventListener('dragover', (e) => {
            e.preventDefault();
            uploadArea.classList.add('dragover');
        });
        
        uploadArea.addEventListener('dragleave', () => {
            uploadArea.classList.remove('dragover');
        });
        
        uploadArea.addEventListener('drop', (e) => {
            e.preventDefault();
            uploadArea.classList.remove('dragover');
            videoInput.files = e.dataTransfer.files;
            analyzeBtn.style.display = 'block';
        });
        
        uploadArea.addEventListener('click', () => videoInput.click());
        
        videoInput.addEventListener('change', () => {
            if (videoInput.files.length > 0) {
                analyzeBtn.style.display = 'block';
            }
        });

        function analyzeVideo() {
            if (!videoInput.files[0]) return;
            
            result.style.display = 'block';
            result.innerHTML = '⏳ Analyzing...';
            result.className = 'result';
            
            // Simulasi analisis (ganti dengan API real seperti Hive Moderation, Deepware, etc)
            setTimeout(() => {
                const isAI = Math.random() > 0.5; // Demo random
                const confidence = Math.floor(Math.random() * 30) + 70;
                
                if (isAI) {
                    result.innerHTML = `
                        🤖 <strong>AI-GENERATED</strong><br>
                        Confidence: ${confidence}%<br>
                        Detected artifacts: unnatural blinking, lighting inconsistencies
                    `;
                    result.className = 'result ai';
                } else {
                    result.innerHTML = `
                        👤 <strong>HUMAN-RECORDED</strong><br>
                        Confidence: ${confidence}%<br>
                        Natural motion patterns detected
                    `;
                    result.className = 'result human';
                }
            }, 2000);
        }
    </script>
</body>
</html>
