# An-AI-tool-to-detect-misinformation-from-text-or-images-screenshots.
An AI tool to detect misinformation from text or images/screenshots.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BharatVerify - Fake News Detector</title>
    <title>setting</title>
    <link rel="stylsheet"
    href="04.css">
    <link
    href="https://fonts.googleapis.com/icon?family=Material+Icons"
    rel="stylesheet">
    </head>
    <div class="settings-list">
            
            <a href="/profile" class="setting-item">
                <div class="setting-icon"><span class="material-icons">person</span></div>
                <div class="setting-text">Profile</div>
                <div class="setting-arrow"><span class="material-icons">chevron_right</span></div>
            </a>

            <a href="/language" class="setting-item">
                <div class="setting-icon"><span class="material-icons">language</span></div>
                <div class="setting-text">Language</div>
                <div class="setting-arrow"><span class="material-icons">chevron_right</span></div>
            </a>

            <a href="/theme" class="setting-item">
                <div class="setting-icon"><span class="material-icons">palette</span></div>
                <div class="setting-text">Theme</div>
                <div class="setting-arrow"><span class="material-icons">chevron_right</span></div>
            </a>

            <a href="/notifications" class="setting-item">
                <div class="setting-icon"><span class="material-icons">notifications</span></div>
                <div class="setting-text">Notification</div>
                <div class="setting-arrow"><span class="material-icons">chevron_right</span></div>
            </a>

            <a href="/privacy" class="setting-item">
                <div class="setting-icon"><span class="material-icons">lock</span></div>
                <div class="setting-text">Privacy</div>
                <div class="setting-arrow"><span class="material-icons">chevron_right</span></div>
            </a>

            <a href="/backup" class="setting-item">
                <div class="setting-icon"><span class="material-icons">cloud_upload</span></div>
                <div class="setting-text">Backup</div>
                <div class="setting-arrow"><span class="material-icons">chevron_right</span></div>
            </a>

            <a href="/security" class="setting-item">
                <div class="setting-icon"><span class="material-icons">security</span></div>
                <div class="setting-text">Security</div>
                <div class="setting-arrow"><span class="material-icons">chevron_right</span></div>
            </a>

            <a href="/help" class="setting-item">
                <div class="setting-icon"><span class="material-icons">help_outline</span></div>
                <div class="setting-text">Help</div>
                <div class="setting-arrow"><span class="material-icons">chevron_right</span></div>
            </a>

        </div>

    </div>
</body>
</html>
    <style>
        /* Basic CSS for a clean, mobile-friendly design */
        body {
            font-family: 'Arial', sans-serif;
            background-color: #ca7540;
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }
        .container {
            background-color: #e6850f;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(69, 11, 196, 0.1);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }
        h1 {
            color: #1a5276; /* Dark Blue */
            margin-bottom: 5px;
        }
        p.subtitle {
            color: #5d6d7e;
            margin-bottom: 25px;
        }
        textarea {
            width: 100%;
            min-height: 150px; /* Slightly smaller to make room for buttons */
            padding: 15px;
            margin-bottom: 10px;
            border: 2px solid #aeb6bf;
            border-radius: 8px;
            box-sizing: border-box;
            font-size: 16px;
            resize: vertical;
        }
        .action-buttons {
            display: flex;
            justify-content: space-between;
            gap: 10px;
            margin-bottom: 20px;
        }
        .action-buttons button, .action-buttons label {
            flex-grow: 1;
            background-color: #ed16b0; /* Green */
            color: rgb(25, 25, 25);
            border: none;
            padding: 12px 10px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: background-color 0.3s ease;
            text-align: center;
            white-space: nowrap;
        }
        .action-buttons button:hover, .action-buttons label:hover {
            background-color: #cbfd05;
        }
        #file-upload-input {
            display: none; /* Hide the actual file input */
        }
        #result-area {
            margin-top: 30px;
            padding: 15px;
            border-radius: 8px;
            font-size: 20px;
            font-weight: bold;
            text-align: center;
            min-height: 50px; /* Ensure space for the result */
            position: relative;
        }
        .result-fake {
            background-color: #f5b7b1; /* Light Red */
            color: #c0392b; /* Dark Red */
            border: 2px solid #c0392b;
        }
        .result-genuine {
            background-color: #a9dfbf; /* Light Green */
            color: #239b56; /* Dark Green */
            border: 2px solid #239b56;
        }
        .result-loading {
            background-color: #d6eaf8; /* Light Blue */
            color: #2e86c1; /* Dark Blue */
            border: 2px solid #2e86c1;
        }
        .download-button {
            background: none;
            border: none;
            color: #1a5276;
            font-size: 14px;
            cursor: pointer;
            text-decoration: underline;
            margin-top: 10px;
            display: block;
            width: 100%;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🔍 💪💪📰🗞️📰</h1>
        <h3 class="subtitle">An AI tool to detect misinformation from text or images/screenshots.</h3>
        
        <textarea id="news-text" placeholder="1. Paste the news text here (Article, Tweet, Forward)..." required></textarea>
        
        <div class="action-buttons">
            <label for="file-upload-input">
                Scan Screenshot (Image)
            </label>
            <input type="file" id="file-upload-input" accept="image/*" onchange="handleImageUpload(event)">
            <button id="check-button" onclick="classifyText()">Verify Now</button>
        </div>
        
        <div id="result-area">
            </div>

    </div>

    <script>
        const API_ENDPOINT = '/api/check_fake_news'; // **Replace with your actual AI backend URL**

        /**
         * Simulates sending data to a backend AI model.
         * In a real app, this function would handle the fetch call and update the UI.
         */
        async function runAnalysis(data) {
            const resultArea = document.getElementById('result-area');
            const checkButton = document.getElementById('check-button');
            checkButton.disabled = true;

            // 1. Show Loading State
            resultArea.className = 'result-loading';
            resultArea.innerHTML = 'Processing... Analyzing text and fact-checking sources.';
            
            try {
                // --- PLACEHOLDER SIMULATION START ---
                // In a real app, you'd fetch the API_ENDPOINT with the data
                await new Promise(resolve => setTimeout(resolve, 2000)); // Simulate API delay
                
                // Get a dummy result (Replace this with actual API call)
                const dummyClassification = Math.random() > 0.5 ? 'fake' : 'genuine';
                const dummyConfidence = (Math.random() * 0.1 + 0.7).toFixed(4); // 80-100% confidence

                const result = {
                    classification: dummyClassification,
                    confidence: parseFloat(dummyConfidence),
                    analyzed_text: data.text || 'Text extracted from image.'
                };
                // --- PLACEHOLDER SIMULATION END ---

                // 2. Process the Result
                const classification = result.classification.toLowerCase();
                const confidence = (result.confidence * 100).toFixed(2);
                let message = "";

                if (classification === 'fake') {
                    message = `🚨 FAKE NEWS DETECTED 🚨`;
                    resultArea.className = 'result-fake';
                } else if (classification === 'genuine') {
                    message = `✅ GENUINE (Verified) ✅`;
                    resultArea.className = 'result-genuine';
                } else {
                     message = `❓ CLASSIFICATION ERROR ❓`;
                    resultArea.className = 'result-loading';
                }
                
                resultArea.innerHTML = `${message}<br><small>Confidence: ${confidence}%</small><br>`;
                
                // Add the Screenshot/Download button
                const downloadBtn = document.createElement('button');
                downloadBtn.className = 'download-button';
                downloadBtn.textContent = 'Download Verification Result (Screenshot)';
                downloadBtn.onclick = () => downloadResult(result.analyzed_text, classification, confidence);
                resultArea.appendChild(downloadBtn);

            } catch (error) {
                console.error('Error:', error);
                resultArea.className = 'result-fake';
                resultArea.innerHTML = `⚠️ ERROR: Could not connect to the AI service. ${error.message}`;
            } finally {
                checkButton.disabled = false;
            }
        }

        /**
         * Handles verification when the user pastes text.
         */
        function classifyText() {
            const textInput = document.getElementById('news-text').value;
            const resultArea = document.getElementById('result-area');

            if (textInput.trim() === "") {
                resultArea.innerHTML = "Please enter or scan text to verify.";
                resultArea.className = 'result-loading';
                return;
            }
            
            const data = { text: textInput };
            runAnalysis(data);
        }

        /**
         * Handles image file upload for OCR/Scan.
         * NOTE: OCR processing must be done on the backend. This simulates the process.
         */
        function handleImageUpload(event) {
            const file = event.target.files[0];
            const resultArea = document.getElementById('result-area');
            const textInput = document.getElementById('news-text');

            if (!file) return;

            // In a real app, you would upload the file to your backend server here.
            
            // 1. Show Loading State
            resultArea.className = 'result-loading';
            resultArea.innerHTML = `Uploading and processing image: ${file.name}... (OCR required on backend)`;
            textInput.value = ''; // Clear text area

            // --- SIMULATE OCR AND ANALYSIS ---
            // The backend would perform OCR, extract the text, and then classify it.
            // For this frontend, we just simulate the text extraction and classification call.
            setTimeout(() => {
                const simulatedText = `Simulated text extracted from image: A popular claim is circulating on WhatsApp stating that the RBI has recalled all ₹500 notes. This is FALSE. The RBI has confirmed that all ₹500 notes are valid.`;
                textInput.value = simulatedText; // Put extracted text into the box
                
                // Now, run the analysis on the simulated extracted text
                runAnalysis({ text: simulatedText });
            }, 1500); // Simulate upload and OCR delay
        }

        /**
         * Downloads the analysis result as a simple text file.
         */
        function downloadResult(analyzedText, classification, confidence) {
            const resultText = `
=============================================
         BHARAT VERIFY - ANALYSIS REPORT
=============================================

CLASSIFICATION: ${classification.toUpperCase()}
CONFIDENCE: ${confidence}%

---------------------------------------------
DATE: ${new Date().toLocaleDateString()}
TIME: ${new Date().toLocaleTimeString()}
---------------------------------------------

ANALYZED CONTENT:
${analyzedText}

=============================================
Disclaimer: This is an AI-powered analysis and should be cross-referenced with official fact-checking sources.
`;
            const filename = `BharatVerify_Result_${Date.now()}.txt`;
            
            const element = document.createElement('a');
            element.setAttribute('href', 'data:text/plain;charset=utf-8,' + encodeURIComponent(resultText));
            element.setAttribute('download', filename);
            element.style.display = 'none';
            document.body.appendChild(element);
            element.click();
            document.body.removeChild(element);
        }
    </script>
</body>
</html>
