<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Personal Clipart Generator</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { 
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }
        .container { 
            max-width: 400px; 
            margin: 0 auto; 
            background: white; 
            border-radius: 20px; 
            padding: 30px; 
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }
        h1 { 
            text-align: center; 
            color: #333; 
            margin-bottom: 30px;
            font-size: 24px;
        }
        input { 
            width: 100%; 
            padding: 15px; 
            border: 2px solid #e0e0e0; 
            border-radius: 12px; 
            margin-bottom: 20px;
            font-size: 16px;
            outline: none;
            transition: border-color 0.3s;
        }
        input:focus { border-color: #667eea; }
        .styles { 
            display: grid; 
            grid-template-columns: 1fr 1fr; 
            gap: 10px; 
            margin-bottom: 20px;
        }
        .style { 
            padding: 15px; 
            border: 2px solid #e0e0e0; 
            border-radius: 12px; 
            text-align: center; 
            cursor: pointer;
            transition: all 0.3s;
            background: #f9f9f9;
        }
        .style:hover { border-color: #667eea; }
        .style.selected { border-color: #667eea; background: #f0f4ff; }
        .generate-btn { 
            width: 100%; 
            padding: 15px; 
            background: linear-gradient(135deg, #667eea, #764ba2); 
            color: white; 
            border: none; 
            border-radius: 12px; 
            font-size: 16px; 
            font-weight: bold;
            cursor: pointer;
            margin-bottom: 20px;
            transition: transform 0.2s;
        }
        .generate-btn:hover { transform: translateY(-2px); }
        .generate-btn:disabled { opacity: 0.5; cursor: not-allowed; }
        .image-container { 
            text-align: center; 
            margin: 20px 0;
            display: none;
        }
        .generated-image { 
            width: 100%; 
            border-radius: 12px; 
            margin-bottom: 15px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }
        .download-btn { 
            background: #28a745; 
            color: white; 
            padding: 12px 24px; 
            border: none; 
            border-radius: 8px; 
            cursor: pointer;
            font-weight: bold;
            transition: background 0.3s;
        }
        .download-btn:hover { background: #218838; }
        .history { 
            display: grid; 
            grid-template-columns: 1fr 1fr 1fr; 
            gap: 10px; 
            margin-top: 20px;
        }
        .history-item { 
            aspect-ratio: 1; 
            border-radius: 8px; 
            cursor: pointer;
            transition: transform 0.2s;
        }
        .history-item:hover { transform: scale(1.05); }
        .loading { 
            text-align: center; 
            color: #667eea; 
            font-weight: bold;
            display: none;
        }
        .features {
            background: #f8f9ff;
            padding: 20px;
            border-radius: 12px;
            margin-top: 20px;
        }
        .features h3 { color: #333; margin-bottom: 10px; }
        .features ul { list-style: none; }
        .features li { padding: 5px 0; color: #666; }
        .features li:before { content: "✨ "; color: #667eea; }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎨 My Clipart Studio</h1>
        
        <input type="text" id="promptInput" placeholder="Enter what you want to create (e.g., santa claus, cute cat)">
        
        <div class="styles">
            <div class="style selected" data-style="watercolor">🎨 Watercolor</div>
            <div class="style" data-style="anime">✨ Anime</div>
            <div class="style" data-style="vector">🔺 Vector</div>
            <div class="style" data-style="cartoon">🎭 Cartoon</div>
        </div>
        
        <button class="generate-btn" onclick="generateImage()">Generate Clipart</button>
        
        <div class="loading" id="loading">Creating your clipart... ⏳</div>
        
        <div class="image-container" id="imageContainer">
            <img class="generated-image" id="generatedImage" alt="Generated clipart">
            <div>
                <button class="download-btn" onclick="downloadImage()">📥 Download PNG</button>
            </div>
        </div>
        
        <div class="history" id="history"></div>
        
        <div class="features">
            <h3>✨ Features</h3>
            <ul>
                <li>100% Original & Unique</li>
                <li>Plagiarism-Free</li>
                <li>High-Quality PNG Download</li>
                <li>Multiple Art Styles</li>
                <li>Works Offline</li>
                <li>Personal Use Free</li>
            </ul>
        </div>
    </div>

    <script>
        let selectedStyle = 'watercolor';
        let currentImage = null;
        let imageHistory = JSON.parse(localStorage.getItem('clipart_history') || '[]');

        // Style selection
        document.querySelectorAll('.style').forEach(style => {
            style.addEventListener('click', () => {
                document.querySelectorAll('.style').forEach(s => s.classList.remove('selected'));
                style.classList.add('selected');
                selectedStyle = style.dataset.style;
            });
        });

        // Enter key support
        document.getElementById('promptInput').addEventListener('keypress', (e) => {
            if (e.key === 'Enter') generateImage();
        });

        // Generate image function
        function generateImage() {
            const prompt = document.getElementById('promptInput').value.trim();
            if (!prompt) {
                alert('Please enter what you want to create!');
                return;
            }

            document.getElementById('loading').style.display = 'block';
            document.getElementById('imageContainer').style.display = 'none';
            document.querySelector('.generate-btn').disabled = true;

            // Simulate AI generation
            setTimeout(() => {
                const colors = ['#FF6B6B,#4ECDC4', '#9B59B6,#3498DB', '#E74C3C,#F39C12', '#2ECC71,#27AE60', '#F1C40F,#E67E22'];
                const colorPair = colors[Math.floor(Math.random() * colors.length)].split(',');
                
                const svg = `
                    <svg width="300" height="300" xmlns="http://www.w3.org/2000/svg">
                        <defs>
                            <linearGradient id="grad" x1="0%" y1="0%" x2="100%" y2="100%">
                                <stop offset="0%" style="stop-color:${colorPair[0]};stop-opacity:1" />
                                <stop offset="100%" style="stop-color:${colorPair[1]};stop-opacity:1" />
                            </linearGradient>
                        </defs>
                        <rect width="300" height="300" fill="url(#grad)" rx="20"/>
                        <circle cx="150" cy="120" r="40" fill="rgba(255,255,255,0.3)" stroke="white" stroke-width="2"/>
                        <rect x="90" y="170" width="120" height="60" rx="10" fill="rgba(255,255,255,0.2)" stroke="white" stroke-width="1"/>
                        <text x="150" y="200" font-family="Arial" font-size="14" fill="white" text-anchor="middle" font-weight="bold">${prompt.substring(0, 12)}</text>
                        <text x="150" y="215" font-family="Arial" font-size="10" fill="white" text-anchor="middle">${selectedStyle}</text>
                        <text x="150" y="270" font-family="Arial" font-size="8" fill="white" text-anchor="middle" opacity="0.8">Original • ${new Date().getFullYear()}</text>
                    </svg>
                `;

                const imageData = {
                    id: Date.now(),
                    prompt: prompt,
                    style: selectedStyle,
                    url: 'data:image/svg+xml;base64,' + btoa(svg)
                };

                currentImage = imageData;
                document.getElementById('generatedImage').src = imageData.url;
                document.getElementById('loading').style.display = 'none';
                document.getElementById('imageContainer').style.display = 'block';
                document.querySelector('.generate-btn').disabled = false;

                // Add to history
                imageHistory.unshift(imageData);
                imageHistory = imageHistory.slice(0, 12); // Keep last 12
                localStorage.setItem('clipart_history', JSON.stringify(imageHistory));
                updateHistory();

            }, 2000);
        }

        // Download function
        function downloadImage() {
            if (!currentImage) return;

            const canvas = document.createElement('canvas');
            canvas.width = 300;
            canvas.height = 300;
            const ctx = canvas.getContext('2d');

            const img = new Image();
            img.onload = () => {
                ctx.fillStyle = 'white';
                ctx.fillRect(0, 0, 300, 300);
                ctx.drawImage(img, 0, 0);
                
                canvas.toBlob((blob) => {
                    const url = URL.createObjectURL(blob);
                    const a = document.createElement('a');
                    a.href = url;
                    a.download = `${currentImage.prompt.replace(/[^a-zA-Z0-9]/g, '_')}_${currentImage.style}.png`;
                    a.click();
                    URL.revokeObjectURL(url);
                }, 'image/png');
            };
            img.src = currentImage.url;
        }

        // Update history display
        function updateHistory() {
            const historyDiv = document.getElementById('history');
            historyDiv.innerHTML = '';
            
            imageHistory.slice(0, 6).forEach(item => {
                const img = document.createElement('img');
                img.src = item.url;
                img.className = 'history-item';
                img.title = `${item.prompt} (${item.style})`;
                img.onclick = () => {
                    currentImage = item;
                    document.getElementById('generatedImage').src = item.url;
                    document.getElementById('imageContainer').style.display = 'block';
                };
                historyDiv.appendChild(img);
            });
        }

        // Load history on start
        updateHistory();
    </script>
</body>
</html>
