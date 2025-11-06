<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hacker Environment</title>
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&family=Orbitron:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        /* Configuration Constants - Edit these values */
        :root {
            --primary-green: #00ff41;
            --primary-red: #ff0041;
            --bg-dark: #0a0a0a;
            --bg-darker: #000000;
            --text-green: #00ff41;
            --text-red: #ff0041;
            --text-white: #ffffff;
            --text-gray: #888888;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'JetBrains Mono', monospace;
            background: var(--bg-darker);
            color: var(--text-white);
            overflow: hidden;
            height: 100vh;
        }

        /* Matrix Background */
        #matrix-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
            opacity: 0.3;
        }

        /* Login Screen */
        #login-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 10;
            display: flex;
            align-items: center;
            justify-content: center;
            background: rgba(0, 0, 0, 0.8);
        }

        .login-card {
            background: rgba(0, 0, 0, 0.9);
            border: 2px solid var(--primary-green);
            border-radius: 10px;
            padding: 40px;
            min-width: 400px;
            text-align: center;
            box-shadow: 0 0 30px rgba(0, 255, 65, 0.3);
        }

        .login-card h1 {
            font-family: 'Orbitron', monospace;
            font-size: 2.5em;
            color: var(--primary-green);
            margin-bottom: 30px;
            text-shadow: 0 0 10px var(--primary-green);
        }

        .input-group {
            margin-bottom: 20px;
            text-align: left;
        }

        .input-group label {
            display: block;
            color: var(--text-gray);
            margin-bottom: 5px;
            font-size: 0.9em;
        }

        .input-group input {
            width: 100%;
            padding: 12px;
            background: rgba(0, 0, 0, 0.8);
            border: 1px solid var(--text-gray);
            border-radius: 5px;
            color: var(--text-white);
            font-family: 'JetBrains Mono', monospace;
            font-size: 1em;
        }

        .input-group input:focus {
            outline: none;
            border-color: var(--primary-green);
            box-shadow: 0 0 10px rgba(0, 255, 65, 0.3);
        }

        .login-btn {
            width: 100%;
            padding: 15px;
            background: var(--primary-green);
            color: var(--bg-darker);
            border: none;
            border-radius: 5px;
            font-family: 'JetBrains Mono', monospace;
            font-weight: bold;
            font-size: 1.1em;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .login-btn:hover {
            background: #00cc33;
            box-shadow: 0 0 20px rgba(0, 255, 65, 0.5);
        }

        /* Access Status */
        #access-status {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: 15;
            text-align: center;
            display: none;
        }

        .access-granted {
            color: var(--primary-green);
        }

        .access-denied {
            color: var(--primary-red);
        }

        .access-title {
            font-family: 'Orbitron', monospace;
            font-size: 4em;
            font-weight: 900;
            margin-bottom: 20px;
            text-shadow: 0 0 20px currentColor;
            animation: accessPop 0.5s ease-out;
        }

        .access-box {
            width: 300px;
            height: 80px;
            border: 3px solid currentColor;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5em;
            font-weight: bold;
            box-shadow: 0 0 30px currentColor;
            animation: accessPop 0.5s ease-out 0.2s both;
        }

        @keyframes accessPop {
            0% { transform: scale(0.8); opacity: 0; }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); opacity: 1; }
        }

        /* Terminal */
        #terminal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 12;
            background: rgba(0, 0, 0, 0.95);
            padding: 20px;
            display: none;
            overflow-y: auto;
        }

        .terminal-line {
            color: var(--primary-green);
            font-size: 0.9em;
            margin-bottom: 2px;
            opacity: 0;
            animation: terminalFadeIn 0.3s ease-out forwards;
        }

        @keyframes terminalFadeIn {
            to { opacity: 1; }
        }

        .typewriter {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 2em;
            color: var(--primary-green);
            text-shadow: 0 0 10px var(--primary-green);
        }

        .cursor {
            animation: blink 1s infinite;
        }

        @keyframes blink {
            0%, 50% { opacity: 1; }
            51%, 100% { opacity: 0; }
        }

        /* Dashboard */
        #dashboard {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 5;
            display: none;
            overflow-y: auto;
            padding: 20px;
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a1a 100%);
        }

        .dashboard-header {
            text-align: center;
            margin-bottom: 40px;
        }

        .dashboard-title {
            font-family: 'Orbitron', monospace;
            font-size: 4em;
            font-weight: 900;
            color: var(--primary-green);
            text-shadow: 0 0 20px var(--primary-green);
            margin-bottom: 10px;
        }

        .dashboard-subtitle {
            color: var(--text-gray);
            font-size: 1.2em;
        }

        .apps-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .app-tile {
            background: rgba(0, 0, 0, 0.8);
            border: 2px solid var(--text-gray);
            border-radius: 10px;
            padding: 20px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            text-decoration: none;
            color: var(--text-white);
            display: block;
        }

        .app-tile:hover {
            border-color: var(--primary-green);
            box-shadow: 0 0 20px rgba(0, 255, 65, 0.3);
            transform: translateY(-5px);
        }

        .app-tile.hacker {
            border-color: var(--primary-red);
        }

        .app-tile.hacker:hover {
            border-color: var(--primary-red);
            box-shadow: 0 0 20px rgba(255, 0, 65, 0.3);
        }

        .app-icon {
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        .app-name {
            font-size: 1.1em;
            font-weight: bold;
            margin-bottom: 5px;
        }

        .app-desc {
            font-size: 0.8em;
            color: var(--text-gray);
        }

        /* Modal */
        .modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            z-index: 20;
            display: none;
            align-items: center;
            justify-content: center;
        }

        .modal-content {
            background: var(--bg-dark);
            border: 2px solid var(--primary-green);
            border-radius: 10px;
            padding: 30px;
            max-width: 90%;
            max-height: 90%;
            overflow-y: auto;
            position: relative;
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            border-bottom: 1px solid var(--text-gray);
            padding-bottom: 10px;
        }

        .modal-title {
            font-size: 1.5em;
            color: var(--primary-green);
        }

        .close-btn {
            background: none;
            border: none;
            color: var(--text-gray);
            font-size: 1.5em;
            cursor: pointer;
            padding: 5px;
        }

        .close-btn:hover {
            color: var(--primary-red);
        }

        /* Notes App Styles */
        .notes-home {
            text-align: center;
            padding: 40px;
        }

        .create-note-btn {
            background: var(--primary-green);
            color: var(--bg-darker);
            border: none;
            padding: 15px 30px;
            border-radius: 5px;
            font-family: 'JetBrains Mono', monospace;
            font-weight: bold;
            font-size: 1.1em;
            cursor: pointer;
            margin: 20px 0;
        }

        .notes-list {
            display: none;
        }

        .notes-controls {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .search-input, .category-filter {
            padding: 8px;
            background: rgba(0, 0, 0, 0.8);
            border: 1px solid var(--text-gray);
            border-radius: 5px;
            color: var(--text-white);
            font-family: 'JetBrains Mono', monospace;
        }

        .notes-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 15px;
        }

        .note-card {
            background: rgba(0, 0, 0, 0.8);
            border: 1px solid var(--text-gray);
            border-radius: 8px;
            padding: 15px;
        }

        .note-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 10px;
        }

        .note-category {
            background: var(--primary-green);
            color: var(--bg-darker);
            padding: 2px 8px;
            border-radius: 3px;
            font-size: 0.8em;
            font-weight: bold;
        }

        .note-actions {
            display: flex;
            gap: 5px;
        }

        .note-btn {
            background: none;
            border: 1px solid var(--text-gray);
            color: var(--text-gray);
            padding: 2px 6px;
            border-radius: 3px;
            cursor: pointer;
            font-size: 0.8em;
        }

        .note-btn:hover {
            border-color: var(--primary-green);
            color: var(--primary-green);
        }

        .note-title {
            font-weight: bold;
            margin-bottom: 8px;
        }

        .note-content {
            color: var(--text-gray);
            font-size: 0.9em;
            line-height: 1.4;
        }

        /* Note Editor */
        .note-editor {
            display: none;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            color: var(--text-gray);
        }

        .form-group select, .form-group input, .form-group textarea {
            width: 100%;
            padding: 8px;
            background: rgba(0, 0, 0, 0.8);
            border: 1px solid var(--text-gray);
            border-radius: 5px;
            color: var(--text-white);
            font-family: 'JetBrains Mono', monospace;
        }

        .form-group textarea {
            min-height: 150px;
            resize: vertical;
        }

        .form-actions {
            display: flex;
            gap: 10px;
            justify-content: flex-end;
        }

        .btn {
            padding: 8px 16px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-family: 'JetBrains Mono', monospace;
        }

        .btn-primary {
            background: var(--primary-green);
            color: var(--bg-darker);
        }

        .btn-secondary {
            background: var(--text-gray);
            color: var(--text-white);
        }

        /* Fake App Styles */
        .fake-app {
            width: 600px;
            height: 400px;
        }

        .progress-bar {
            width: 100%;
            height: 20px;
            background: rgba(0, 0, 0, 0.8);
            border: 1px solid var(--text-gray);
            border-radius: 10px;
            overflow: hidden;
            margin: 10px 0;
        }

        .progress-fill {
            height: 100%;
            background: var(--primary-green);
            width: 0%;
            transition: width 0.3s ease;
        }

        .log-container {
            background: rgba(0, 0, 0, 0.9);
            border: 1px solid var(--text-gray);
            border-radius: 5px;
            padding: 10px;
            height: 200px;
            overflow-y: auto;
            font-size: 0.8em;
        }

        .log-line {
            margin-bottom: 2px;
            color: var(--primary-green);
        }

        .packet-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.8em;
        }

        .packet-table th, .packet-table td {
            border: 1px solid var(--text-gray);
            padding: 5px;
            text-align: left;
        }

        .packet-table th {
            background: rgba(0, 255, 65, 0.2);
        }

        /* HUD */
        .hud {
            position: fixed;
            top: 20px;
            right: 20px;
            background: rgba(0, 0, 0, 0.8);
            border: 1px solid var(--primary-green);
            border-radius: 5px;
            padding: 10px;
            font-size: 0.8em;
            z-index: 30;
            display: none;
        }

        .hud-item {
            margin-bottom: 5px;
        }

        .status-online {
            color: var(--primary-green);
        }

        .status-offline {
            color: var(--primary-red);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .login-card {
                min-width: 90%;
                padding: 30px 20px;
            }

            .dashboard-title {
                font-size: 2.5em;
            }

            .apps-grid {
                grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
                gap: 15px;
            }

            .modal-content {
                width: 95%;
                padding: 20px;
            }

            .fake-app {
                width: 100%;
                max-width: 500px;
            }
        }
    </style>
</head>
<body>
    <!-- Matrix Background -->
    <canvas id="matrix-canvas"></canvas>

    <!-- HUD -->
    <div class="hud" id="hud">
        <div class="hud-item">Status: <span class="status-online">ONLINE</span></div>
    </div>

    <!-- Login Screen -->
    <div id="login-screen">
        <div class="login-card">
            <h1>SECURE ACCESS</h1>
            <form id="login-form">
                <div class="input-group">
                    <label for="username">Login ID</label>
                    <input type="text" id="username" name="username" required>
                </div>
                <div class="input-group">
                    <label for="password">Password</label>
                    <input type="password" id="password" name="password" required>
                </div>
                <button type="submit" class="login-btn">ENTER</button>
            </form>
        </div>
    </div>

    <!-- Access Status -->
    <div id="access-status">
        <div class="access-title" id="access-title">ACCESS GRANTED</div>
        <div class="access-box" id="access-box">AUTHORIZED</div>
    </div>

    <!-- Terminal -->
    <div id="terminal">
        <div id="terminal-content"></div>
        <div class="typewriter" id="typewriter" style="display: none;">
            <span id="typewriter-text"></span><span class="cursor">█</span>
        </div>
    </div>

    <!-- Dashboard -->
    <div id="dashboard">
        <div class="dashboard-header">
            <h1 class="dashboard-title">Aarav Rughani</h1>
            <p class="dashboard-subtitle">Secure Student Portal</p>
        </div>
        
        <div class="apps-grid">
            <!-- Student Apps -->
            <a href="https://youtube.com" target="_blank" class="app-tile">
                <div class="app-icon">📺</div>
                <div class="app-name">YouTube</div>
                <div class="app-desc">Video Platform</div>
            </a>
            
            <a href="https://lavenir.cc" target="_blank" class="app-tile">
                <div class="app-icon">🌐</div>
                <div class="app-name">Lavenir.cc</div>
                <div class="app-desc">Learning Platform</div>
            </a>
            
            <a href="https://chat.openai.com" target="_blank" class="app-tile">
                <div class="app-icon">🤖</div>
                <div class="app-name">ChatGPT</div>
                <div class="app-desc">AI Assistant</div>
            </a>
            
            <a href="https://adobe.com" target="_blank" class="app-tile">
                <div class="app-icon">🎨</div>
                <div class="app-name">Adobe</div>
                <div class="app-desc">Creative Suite</div>
            </a>
            
            <a href="https://drive.google.com" target="_blank" class="app-tile">
                <div class="app-icon">💾</div>
                <div class="app-name">Google Drive</div>
                <div class="app-desc">Cloud Storage</div>
            </a>
            
            <a href="https://scholar.google.com" target="_blank" class="app-tile">
                <div class="app-icon">📚</div>
                <div class="app-name">Google Scholar</div>
                <div class="app-desc">Academic Search</div>
            </a>

            <!-- Notes App -->
            <div class="app-tile" onclick="openNotesApp()">
                <div class="app-icon">📝</div>
                <div class="app-name">Notes</div>
                <div class="app-desc">Personal Notes</div>
            </div>

            <!-- Fake Demo Apps (In-page) -->
            <div class="app-tile hacker" onclick="openFakeMiner()">
                <div class="app-icon">⛏️</div>
                <div class="app-name">Crypto Miner</div>
                <div class="app-desc">DEMO - Non-functional</div>
            </div>
            
            <div class="app-tile hacker" onclick="openPacketSniffer()">
                <div class="app-icon">📊</div>
                <div class="app-name">Packet Sniffer</div>
                <div class="app-desc">DEMO - Non-functional</div>
            </div>
            
            <div class="app-tile hacker" onclick="openNetworkAttack()">
                <div class="app-icon">⚡</div>
                <div class="app-name">Network Attack</div>
                <div class="app-desc">DEMO - Non-functional</div>
            </div>
        </div>
    </div>

    <!-- Notes Modal -->
    <div class="modal" id="notes-modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2 class="modal-title">Notes App</h2>
                <button class="close-btn" onclick="closeModal('notes-modal')">&times;</button>
            </div>
            
            <!-- Notes Home -->
            <div class="notes-home" id="notes-home">
                <h3>Welcome to Notes</h3>
                <p>Organize your thoughts and ideas</p>
                <button class="create-note-btn" onclick="showNoteEditor()">Create New Note</button>
                <button class="create-note-btn" onclick="showNotesList()" style="background: var(--text-gray);">View All Notes</button>
            </div>

            <!-- Notes List -->
            <div class="notes-list" id="notes-list">
                <div class="notes-controls">
                    <input type="text" class="search-input" id="notes-search" placeholder="Search notes..." oninput="filterNotes()">
                    <select class="category-filter" id="category-filter" onchange="filterNotes()">
                        <option value="">All Categories</option>
                    </select>
                    <button class="btn btn-primary" onclick="showNoteEditor()">New Note</button>
                    <button class="btn btn-secondary" onclick="showNotesHome()">Back</button>
                </div>
                <div class="notes-grid" id="notes-grid"></div>
            </div>

            <!-- Note Editor -->
            <div class="note-editor" id="note-editor">
                <form id="note-form">
                    <div class="form-group">
                        <label for="note-category">Category</label>
                        <select id="note-category" required>
                            <option value="">Select Category</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="note-title">Title</label>
                        <input type="text" id="note-title" required>
                    </div>
                    <div class="form-group">
                        <label for="note-content">Content</label>
                        <textarea id="note-content" required></textarea>
                    </div>
                    <div class="form-actions">
                        <button type="button" class="btn btn-secondary" onclick="cancelNoteEdit()">Cancel</button>
                        <button type="submit" class="btn btn-primary">Save Note</button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <!-- Fake Miner Modal -->
    <div class="modal" id="miner-modal">
        <div class="modal-content fake-app">
            <div class="modal-header">
                <h2 class="modal-title">Crypto Miner - DEMO</h2>
                <button class="close-btn" onclick="closeModal('miner-modal')">&times;</button>
            </div>
            <div class="progress-bar">
                <div class="progress-fill" id="miner-progress"></div>
            </div>
            <div>Progress: <span id="miner-percent">0</span>% | Hash Rate: <span id="hash-rate">0</span> H/s</div>
            <div class="log-container" id="miner-logs"></div>
            <button class="btn btn-primary" onclick="startMining()" id="mine-btn">Start Mining</button>
        </div>
    </div>

    <!-- Packet Sniffer Modal -->
    <div class="modal" id="sniffer-modal">
        <div class="modal-content fake-app">
            <div class="modal-header">
                <h2 class="modal-title">Packet Sniffer - DEMO</h2>
                <button class="close-btn" onclick="closeModal('sniffer-modal')">&times;</button>
            </div>
            <table class="packet-table">
                <thead>
                    <tr>
                        <th>Time</th>
                        <th>Source</th>
                        <th>Destination</th>
                        <th>Protocol</th>
                        <th>Length</th>
                    </tr>
                </thead>
                <tbody id="packet-table-body">
                </tbody>
            </table>
            <button class="btn btn-primary" onclick="startSniffing()" id="sniff-btn">Start Capture</button>
        </div>
    </div>

    <!-- Network Attack Modal -->
    <div class="modal" id="attack-modal">
        <div class="modal-content fake-app">
            <div class="modal-header">
                <h2 class="modal-title">Network Attack - DEMO</h2>
                <button class="close-btn" onclick="closeModal('attack-modal')">&times;</button>
            </div>
            <div class="log-container" id="attack-logs"></div>
            <button class="btn btn-primary" onclick="startAttack()" id="attack-btn">Start Demo Attack</button>
        </div>
    </div>

    <script>
        // ===== CONFIGURATION CONSTANTS =====
        // Edit these values to change login credentials and note categories
        const SAMPLE_USER = 'sanskri';
        const SAMPLE_PASS = 'sanskri@57';
        const NOTE_CATEGORIES = [
            'School', 'Personal', 'Reminders', 'Projects', 
            'Ideas', 'To-Do', 'Assignments', 'Diary / Journal'
        ];

        // ===== MAIN APPLICATION =====
        (function() {
            let currentEditingNote = null;
            let miningInterval = null;
            let sniffingInterval = null;

            // Initialize app
            document.addEventListener('DOMContentLoaded', function() {
                initMatrix();
                initNoteCategories();
                setupEventListeners();
                showHUD();
            });

            function showHUD() {
                document.getElementById('hud').style.display = 'block';
                document.getElementById('hud-creds').textContent = `${SAMPLE_USER} / ${SAMPLE_PASS}`;
            }

            function setupEventListeners() {
                document.getElementById('login-form').addEventListener('submit', handleLogin);
                document.getElementById('note-form').addEventListener('submit', handleNoteSave);
            }

            // ===== MATRIX BACKGROUND =====
            function initMatrix() {
                const canvas = document.getElementById('matrix-canvas');
                const ctx = canvas.getContext('2d');
                
                canvas.width = window.innerWidth;
                canvas.height = window.innerHeight;

                const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789@#$%^&*()';
                const charArray = chars.split('');
                const fontSize = 14;
                const columns = canvas.width / fontSize;
                const drops = [];

                for (let i = 0; i < columns; i++) {
                    drops[i] = 1;
                }

                function drawMatrix() {
                    ctx.fillStyle = 'rgba(0, 0, 0, 0.05)';
                    ctx.fillRect(0, 0, canvas.width, canvas.height);
                    
                    ctx.fillStyle = '#00ff41';
                    ctx.font = fontSize + 'px JetBrains Mono';

                    for (let i = 0; i < drops.length; i++) {
                        const text = charArray[Math.floor(Math.random() * charArray.length)];
                        ctx.fillText(text, i * fontSize, drops[i] * fontSize);
                        
                        if (drops[i] * fontSize > canvas.height && Math.random() > 0.975) {
                            drops[i] = 0;
                        }
                        drops[i]++;
                    }
                }

                setInterval(drawMatrix, 50);

                window.addEventListener('resize', function() {
                    canvas.width = window.innerWidth;
                    canvas.height = window.innerHeight;
                });
            }

            // ===== LOGIN SYSTEM =====
            function handleLogin(e) {
                e.preventDefault();
                const username = document.getElementById('username').value;
                const password = document.getElementById('password').value;

                document.getElementById('login-screen').style.display = 'none';

                if (username === SAMPLE_USER && password === SAMPLE_PASS) {
                    showAccessStatus(true);
                    document.getElementById('hud-user').textContent = username;
                } else {
                    showAccessStatus(false);
                }
            }

            function showAccessStatus(granted) {
                const statusEl = document.getElementById('access-status');
                const titleEl = document.getElementById('access-title');
                const boxEl = document.getElementById('access-box');

                if (granted) {
                    titleEl.textContent = 'ACCESS GRANTED';
                    boxEl.textContent = 'AUTHORIZED';
                    statusEl.className = 'access-granted';
                } else {
                    titleEl.textContent = 'ACCESS DENIED';
                    boxEl.textContent = 'UNAUTHORIZED';
                    statusEl.className = 'access-denied';
                }

                statusEl.style.display = 'block';

                setTimeout(() => {
                    statusEl.style.display = 'none';
                    if (granted) {
                        startTerminalSequence();
                    } else {
                        // Reset login for retry
                        document.getElementById('login-screen').style.display = 'flex';
                        document.getElementById('username').value = '';
                        document.getElementById('password').value = '';
                    }
                }, 2000);
            }

            // ===== TERMINAL SEQUENCE =====
            function startTerminalSequence() {
                const terminal = document.getElementById('terminal');
                const content = document.getElementById('terminal-content');
                
                terminal.style.display = 'block';
                content.innerHTML = '';

                const logs = [
                    '[SYSTEM] Initializing secure connection...',
                    '[NETWORK] Scanning available ports...',
                    '[SCAN] Port 22: SSH - OPEN',
                    '[SCAN] Port 80: HTTP - OPEN', 
                    '[SCAN] Port 443: HTTPS - OPEN',
                    '[SCAN] Port 3389: RDP - FILTERED',
                    '[TUNNEL] Establishing encrypted tunnel...',
                    '[TUNNEL] Tunnel established on port 8080',
                    '[AUTH] Authenticating with remote server...',
                    '[AUTH] Authentication successful',
                    '[DECRYPT] Decrypting configuration files...',
                    '[DECRYPT] RSA-2048 key found',
                    '[DECRYPT] Decryption complete',
                    '[ACCESS] Accessing system logs...',
                    '[LOG] 2024-01-15 14:32:01 - User login: admin',
                    '[LOG] 2024-01-15 14:32:15 - File access: /etc/passwd',
                    '[LOG] 2024-01-15 14:32:28 - Network connection established',
                    '[LOG] 2024-01-15 14:32:45 - Database query executed',
                    '[SYSTEM] Preparing user interface...',
                    '[SYSTEM] Loading security protocols...',
                    '[SYSTEM] Initializing dashboard modules...',
                    '[COMPLETE] System ready for user access'
                ];

                let i = 0;
                function addLogLine() {
                    if (i < logs.length) {
                        const line = document.createElement('div');
                        line.className = 'terminal-line';
                        line.textContent = logs[i];
                        content.appendChild(line);
                        content.scrollTop = content.scrollHeight;
                        i++;
                        setTimeout(addLogLine, Math.random() * 60 + 70);
                    } else {
                        setTimeout(startTypewriter, 500);
                    }
                }
                addLogLine();
            }

            function startTypewriter() {
                const typewriter = document.getElementById('typewriter');
                const textEl = document.getElementById('typewriter-text');
                const text = 'Penetrating system...';
                
                typewriter.style.display = 'block';
                textEl.textContent = '';

                let i = 0;
                function typeChar() {
                    if (i < text.length) {
                        textEl.textContent += text[i];
                        i++;
                        setTimeout(typeChar, Math.random() * 40 + 80);
                    } else {
                        setTimeout(() => {
                            typewriter.style.transition = 'opacity 0.8s ease';
                            typewriter.style.opacity = '0';
                            setTimeout(showDashboard, 800);
                        }, 3000);
                    }
                }
                typeChar();
            }

            function showDashboard() {
                document.getElementById('terminal').style.display = 'none';
                const dashboard = document.getElementById('dashboard');
                dashboard.style.display = 'block';
                dashboard.style.transform = 'scale(0.92)';
                dashboard.style.opacity = '0';
                dashboard.style.transition = 'all 0.6s ease';
                
                setTimeout(() => {
                    dashboard.style.transform = 'scale(1)';
                    dashboard.style.opacity = '1';
                }, 50);
            }

            // ===== NOTES APP =====
            function initNoteCategories() {
                const categorySelect = document.getElementById('note-category');
                const categoryFilter = document.getElementById('category-filter');
                
                NOTE_CATEGORIES.forEach(category => {
                    const option1 = document.createElement('option');
                    option1.value = category;
                    option1.textContent = category;
                    categorySelect.appendChild(option1);

                    const option2 = document.createElement('option');
                    option2.value = category;
                    option2.textContent = category;
                    categoryFilter.appendChild(option2);
                });
            }

            window.openNotesApp = function() {
                document.getElementById('notes-modal').style.display = 'flex';
                showNotesHome();
            };

            window.showNotesHome = function() {
                document.getElementById('notes-home').style.display = 'block';
                document.getElementById('notes-list').style.display = 'none';
                document.getElementById('note-editor').style.display = 'none';
            };

            window.showNotesList = function() {
                document.getElementById('notes-home').style.display = 'none';
                document.getElementById('notes-list').style.display = 'block';
                document.getElementById('note-editor').style.display = 'none';
                loadNotes();
            };

            window.showNoteEditor = function(noteId = null) {
                document.getElementById('notes-home').style.display = 'none';
                document.getElementById('notes-list').style.display = 'none';
                document.getElementById('note-editor').style.display = 'block';
                
                if (noteId) {
                    loadNoteForEdit(noteId);
                } else {
                    clearNoteForm();
                    currentEditingNote = null;
                }
            };

            function clearNoteForm() {
                document.getElementById('note-category').value = '';
                document.getElementById('note-title').value = '';
                document.getElementById('note-content').value = '';
            }

            function loadNoteForEdit(noteId) {
                const notes = getNotes();
                const note = notes.find(n => n.id === noteId);
                if (note) {
                    document.getElementById('note-category').value = note.category;
                    document.getElementById('note-title').value = note.title;
                    document.getElementById('note-content').value = note.content;
                    currentEditingNote = noteId;
                }
            }

            window.cancelNoteEdit = function() {
                showNotesList();
            };

            function handleNoteSave(e) {
                e.preventDefault();
                const category = document.getElementById('note-category').value;
                const title = document.getElementById('note-title').value;
                const content = document.getElementById('note-content').value;

                const note = {
                    id: currentEditingNote || Date.now().toString(),
                    category,
                    title,
                    content,
                    createdAt: currentEditingNote ? undefined : new Date().toISOString(),
                    updatedAt: new Date().toISOString()
                };

                saveNote(note);
                showNotesList();
            }

            function saveNote(note) {
                let notes = getNotes();
                if (currentEditingNote) {
                    const index = notes.findIndex(n => n.id === currentEditingNote);
                    if (index !== -1) {
                        notes[index] = { ...notes[index], ...note };
                    }
                } else {
                    notes.push(note);
                }
                localStorage.setItem('techhaven_notes_v2', JSON.stringify(notes));
            }

            function getNotes() {
                const stored = localStorage.getItem('techhaven_notes_v2');
                return stored ? JSON.parse(stored) : [];
            }

            function loadNotes() {
                const notes = getNotes();
                const grid = document.getElementById('notes-grid');
                grid.innerHTML = '';

                notes.forEach(note => {
                    const card = document.createElement('div');
                    card.className = 'note-card';
                    card.innerHTML = `
                        <div class="note-header">
                            <span class="note-category">${note.category}</span>
                            <div class="note-actions">
                                <button class="note-btn" onclick="showNoteEditor('${note.id}')">Edit</button>
                                <button class="note-btn" onclick="deleteNote('${note.id}')">Delete</button>
                            </div>
                        </div>
                        <div class="note-title">${note.title}</div>
                        <div class="note-content">${note.content.substring(0, 100)}${note.content.length > 100 ? '...' : ''}</div>
                    `;
                    grid.appendChild(card);
                });
            }

            window.deleteNote = function(noteId) {
                if (confirm('Are you sure you want to delete this note?')) {
                    let notes = getNotes();
                    notes = notes.filter(n => n.id !== noteId);
                    localStorage.setItem('techhaven_notes_v2', JSON.stringify(notes));
                    loadNotes();
                }
            };

            window.filterNotes = function() {
                const searchTerm = document.getElementById('notes-search').value.toLowerCase();
                const categoryFilter = document.getElementById('category-filter').value;
                const notes = getNotes();
                
                const filtered = notes.filter(note => {
                    const matchesSearch = note.title.toLowerCase().includes(searchTerm) || 
                                        note.content.toLowerCase().includes(searchTerm);
                    const matchesCategory = !categoryFilter || note.category === categoryFilter;
                    return matchesSearch && matchesCategory;
                });

                const grid = document.getElementById('notes-grid');
                grid.innerHTML = '';

                filtered.forEach(note => {
                    const card = document.createElement('div');
                    card.className = 'note-card';
                    card.innerHTML = `
                        <div class="note-header">
                            <span class="note-category">${note.category}</span>
                            <div class="note-actions">
                                <button class="note-btn" onclick="showNoteEditor('${note.id}')">Edit</button>
                                <button class="note-btn" onclick="deleteNote('${note.id}')">Delete</button>
                            </div>
                        </div>
                        <div class="note-title">${note.title}</div>
                        <div class="note-content">${note.content.substring(0, 100)}${note.content.length > 100 ? '...' : ''}</div>
                    `;
                    grid.appendChild(card);
                });
            };

            // ===== FAKE APPS =====
            window.openFakeMiner = function() {
                document.getElementById('miner-modal').style.display = 'flex';
                resetMiner();
            };

            function resetMiner() {
                document.getElementById('miner-progress').style.width = '0%';
                document.getElementById('miner-percent').textContent = '0';
                document.getElementById('hash-rate').textContent = '0';
                document.getElementById('miner-logs').innerHTML = '';
                document.getElementById('mine-btn').textContent = 'Start Mining';
                if (miningInterval) {
                    clearInterval(miningInterval);
                    miningInterval = null;
                }
            }

            window.startMining = function() {
                const btn = document.getElementById('mine-btn');
                if (miningInterval) {
                    clearInterval(miningInterval);
                    miningInterval = null;
                    btn.textContent = 'Start Mining';
                    return;
                }

                btn.textContent = 'Stop Mining';
                let progress = 0;
                const logs = document.getElementById('miner-logs');
                
                miningInterval = setInterval(() => {
                    progress += Math.random() * 2;
                    if (progress > 100) progress = 100;
                    
                    document.getElementById('miner-progress').style.width = progress + '%';
                    document.getElementById('miner-percent').textContent = Math.floor(progress);
                    document.getElementById('hash-rate').textContent = Math.floor(Math.random() * 1000 + 500);
                    
                    const logLine = document.createElement('div');
                    logLine.className = 'log-line';
                    logLine.textContent = `[${new Date().toLocaleTimeString()}] Mining block... Hash: ${Math.random().toString(16).substr(2, 8)}`;
                    logs.appendChild(logLine);
                    logs.scrollTop = logs.scrollHeight;
                    
                    if (progress >= 100) {
                        clearInterval(miningInterval);
                        miningInterval = null;
                        btn.textContent = 'Start Mining';
                        const completeLine = document.createElement('div');
                        completeLine.className = 'log-line';
                        completeLine.textContent = '[DEMO] Mining simulation complete - This is not real mining!';
                        logs.appendChild(completeLine);
                    }
                }, 500);
            };

            window.openPacketSniffer = function() {
                document.getElementById('sniffer-modal').style.display = 'flex';
                resetSniffer();
            };

            function resetSniffer() {
                document.getElementById('packet-table-body').innerHTML = '';
                document.getElementById('sniff-btn').textContent = 'Start Capture';
                if (sniffingInterval) {
                    clearInterval(sniffingInterval);
                    sniffingInterval = null;
                }
            }

            window.startSniffing = function() {
                const btn = document.getElementById('sniff-btn');
                if (sniffingInterval) {
                    clearInterval(sniffingInterval);
                    sniffingInterval = null;
                    btn.textContent = 'Start Capture';
                    return;
                }

                btn.textContent = 'Stop Capture';
                const tbody = document.getElementById('packet-table-body');
                
                sniffingInterval = setInterval(() => {
                    const protocols = ['TCP', 'UDP', 'HTTP', 'HTTPS', 'DNS'];
                    const ips = ['192.168.1.', '10.0.0.', '172.16.0.'];
                    
                    const row = document.createElement('tr');
                    row.innerHTML = `
                        <td>${new Date().toLocaleTimeString()}</td>
                        <td>${ips[Math.floor(Math.random() * ips.length)]}${Math.floor(Math.random() * 255)}</td>
                        <td>${ips[Math.floor(Math.random() * ips.length)]}${Math.floor(Math.random() * 255)}</td>
                        <td>${protocols[Math.floor(Math.random() * protocols.length)]}</td>
                        <td>${Math.floor(Math.random() * 1500 + 64)}</td>
                    `;
                    tbody.appendChild(row);
                    
                    // Keep only last 10 rows
                    while (tbody.children.length > 10) {
                        tbody.removeChild(tbody.firstChild);
                    }
                }, 1000);
            };

            window.openNetworkAttack = function() {
                document.getElementById('attack-modal').style.display = 'flex';
                document.getElementById('attack-logs').innerHTML = '';
                document.getElementById('attack-btn').textContent = 'Start Demo Attack';
            };

            window.startAttack = function() {
                const btn = document.getElementById('attack-btn');
                const logs = document.getElementById('attack-logs');
                
                btn.disabled = true;
                btn.textContent = 'Running Demo...';
                
                const attackSteps = [
                    '[DEMO] Starting network reconnaissance...',
                    '[DEMO] Scanning target network 192.168.1.0/24...',
                    '[DEMO] Found 15 active hosts',
                    '[DEMO] Identifying services and versions...',
                    '[DEMO] Target: 192.168.1.100 - Windows Server 2019',
                    '[DEMO] Checking for known vulnerabilities...',
                    '[DEMO] Found CVE-2021-34527 (PrintNightmare)',
                    '[DEMO] Preparing exploit payload...',
                    '[DEMO] Establishing reverse shell connection...',
                    '[DEMO] Connection established on port 4444',
                    '[DEMO] Escalating privileges...',
                    '[DEMO] Administrator access gained',
                    '[DEMO] Installing persistence backdoor...',
                    '[DEMO] Backdoor installed successfully',
                    '[DEMO] Cleaning up traces...',
                    '[DEMO] Attack simulation complete!',
                    '',
                    '⚠️  WARNING: This is a non-functional demonstration!',
                    '⚠️  No actual network attacks were performed!',
                    '⚠️  This is for educational purposes only!'
                ];

                let i = 0;
                function addAttackLog() {
                    if (i < attackSteps.length) {
                        const line = document.createElement('div');
                        line.className = 'log-line';
                        line.textContent = attackSteps[i];
                        if (attackSteps[i].includes('WARNING')) {
                            line.style.color = 'var(--primary-red)';
                        }
                        logs.appendChild(line);
                        logs.scrollTop = logs.scrollHeight;
                        i++;
                        setTimeout(addAttackLog, Math.random() * 500 + 800);
                    } else {
                        btn.disabled = false;
                        btn.textContent = 'Start Demo Attack';
                    }
                }
                addAttackLog();
            };

            // ===== MODAL MANAGEMENT =====
            window.closeModal = function(modalId) {
                document.getElementById(modalId).style.display = 'none';
                
                // Clean up intervals
                if (modalId === 'miner-modal' && miningInterval) {
                    clearInterval(miningInterval);
                    miningInterval = null;
                }
                if (modalId === 'sniffer-modal' && sniffingInterval) {
                    clearInterval(sniffingInterval);
                    sniffingInterval = null;
                }
            };

            // Close modals when clicking outside
            document.addEventListener('click', function(e) {
                if (e.target.classList.contains('modal')) {
                    e.target.style.display = 'none';
                }
            });

        })();
    </script>
</body>
</html>
