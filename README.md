# Code-assisant
helps you make games
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Code Companion</title>
    <style>
        :root {
            --bg-dark: #0f172a;
            --bg-panel: #1e293b;
            --text-primary: #f8fafc;
            --text-secondary: #94a3b8;
            --accent: #3b82f6;
            --accent-hover: #2563eb;
            --border: #334155;
            --code-bg: #0d1117;
            --success: #10b981;
            --font-mono: 'Fira Code', 'Courier New', monospace;
            --font-sans: 'Inter', system-ui, -apple-system, sans-serif;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: var(--font-sans);
            background-color: var(--bg-dark);
            color: var(--text-primary);
            height: 100vh;
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }

        /* --- Header --- */
        header {
            height: 60px;
            background-color: var(--bg-panel);
            border-bottom: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 20px;
        }

        .logo {
            font-weight: 700;
            font-size: 1.2rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo span {
            color: var(--accent);
        }

        .header-actions button {
            background: transparent;
            border: 1px solid var(--border);
            color: var(--text-secondary);
            padding: 6px 12px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 0.85rem;
            transition: all 0.2s;
        }

        .header-actions button:hover {
            color: var(--text-primary);
            border-color: var(--text-secondary);
        }

        /* --- Main Layout --- */
        main {
            flex: 1;
            display: flex;
            overflow: hidden;
        }

        /* --- Sidebar / History --- */
        aside {
            width: 250px;
            background-color: var(--bg-panel);
            border-right: 1px solid var(--border);
            display: flex;
            flex-direction: column;
            transition: transform 0.3s ease;
        }

        .history-header {
            padding: 15px;
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: var(--text-secondary);
            font-weight: 600;
        }

        .history-list {
            list-style: none;
            overflow-y: auto;
            flex: 1;
        }

        .history-item {
            padding: 10px 15px;
            cursor: pointer;
            border-left: 3px solid transparent;
            color: var(--text-secondary);
            font-size: 0.9rem;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .history-item:hover {
            background-color: rgba(255, 255, 255, 0.05);
            color: var(--text-primary);
        }

        .history-item.active {
            background-color: rgba(59, 130, 246, 0.1);
            border-left-color: var(--accent);
            color: var(--text-primary);
        }

        /* --- Workspace --- */
        .workspace {
            flex: 1;
            display: flex;
            flex-direction: column;
            position: relative;
        }

        /* --- Input Area --- */
        .input-area {
            padding: 20px;
            border-bottom: 1px solid var(--border);
            background-color: var(--bg-dark);
        }

        .prompt-container {
            position: relative;
        }

        textarea {
            width: 100%;
            height: 80px;
            background-color: var(--bg-panel);
            border: 1px solid var(--border);
            border-radius: 8px;
            color: var(--text-primary);
            padding: 12px;
            font-family: var(--font-sans);
            font-size: 1rem;
            resize: none;
            outline: none;
            transition: border-color 0.2s;
        }

        textarea:focus {
            border-color: var(--accent);
        }

        .action-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 10px;
        }

        .model-selector {
            display: flex;
            gap: 10px;
            align-items: center;
        }

        select {
            background-color: var(--bg-panel);
            color: var(--text-secondary);
            border: 1px solid var(--border);
            padding: 5px 10px;
            border-radius: 4px;
            outline: none;
        }

        .btn-generate {
            background-color: var(--accent);
            color: white;
            border: none;
            padding: 8px 20px;
            border-radius: 6px;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 8px;
            transition: background-color 0.2s;
        }

        .btn-generate:hover {
            background-color: var(--accent-hover);
        }

        .btn-generate:disabled {
            background-color: var(--border);
            cursor: not-allowed;
            opacity: 0.7;
        }

        /* --- Code Editors Split View --- */
        .editors-container {
            display: flex;
            flex: 1;
            overflow: hidden;
        }

        .editor-pane {
            flex: 1;
            display: flex;
            flex-direction: column;
            min-width: 0; /* Prevents flex overflow */
        }

        .pane-header {
            height: 40px;
            background-color: #131b2e;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 15px;
            border-bottom: 1px solid var(--border);
            font-size: 0.85rem;
            color: var(--text-secondary);
        }

        .pane-actions {
            display: flex;
            gap: 10px;
        }

        .icon-btn {
            background: none;
            border: none;
            color: var(--text-secondary);
            cursor: pointer;
            font-size: 1rem;
            display: flex;
            align-items: center;
        }

        .icon-btn:hover {
            color: var(--text-primary);
        }

        .code-wrapper {
            flex: 1;
            position: relative;
            background-color: var(--code-bg);
            overflow: auto;
        }

        /* Custom Syntax Highlighting Simulation */
        .code-display {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            padding: 15px;
            font-family: var(--font-mono);
            font-size: 0.9rem;
            line-height: 1.5;
            white-space: pre-wrap;
            color: #e6edf3;
            pointer-events: none; /* Let clicks pass through to textarea if editing */
        }

        .code-input {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            padding: 15px;
            font-family: var(--font-mono);
            font-size: 0.9rem;
            line-height: 1.5;
            background: transparent;
            color: transparent; /* Text is transparent, caret is visible */
            caret-color: var(--text-primary);
            border: none;
            resize: none;
            outline: none;
            white-space: pre-wrap;
            z-index: 2;
        }

        /* Simple Syntax Colors */
        .token-keyword { color: #ff7b72; }
        .token-function { color: #d2a8ff; }
        .token-string { color: #a5d6ff; }
        .token-comment { color: #8b949e; font-style: italic; }
        .token-number { color: #79c0ff; }

        /* --- Toast Notification --- */
        .toast {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background-color: var(--bg-panel);
            border-left: 4px solid var(--accent);
            padding: 12px 20px;
            border-radius: 4px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.5);
            transform: translateY(100px);
            opacity: 0;
            transition: all 0.3s ease;
            z-index: 100;
        }

        .toast.show {
            transform: translateY(0);
            opacity: 1;
        }

        /* --- Scrollbar --- */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: var(--bg-dark);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--border);
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: var(--text-secondary);
        }

        /* --- Mobile Responsive --- */
        @media (max-width: 768px) {
            aside {
                position: absolute;
                height: 100%;
                z-index: 10;
                transform: translateX(-100%);
            }
            aside.open {
                transform: translateX(0);
            }
            .editors-container {
                flex-direction: column;
            }
            .editor-pane {
                height: 50%;
                border-bottom: 1px solid var(--border);
            }
        }

        /* Loading Animation */
        .loading-dots:after {
            content: '.';
            animation: dots 1.5s steps(5, end) infinite;
        }
        @keyframes dots {
            0%, 20% { content: '.'; }
            40% { content: '..'; }
            60% { content: '...'; }
            80%, 100% { content: ''; }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <polyline points="16 18 22 12 16 6"></polyline>
                <polyline points="8 6 2 12 8 18"></polyline>
            </svg>
            AI<span>Code</span>
        </div>
        <div class="header-actions">
            <button id="toggleHistory" style="display: none;">History</button>
            <button id="clearBtn">Clear All</button>
        </div>
    </header>

    <main>
        <!-- Sidebar -->
        <aside id="sidebar">
            <div class="history-header">Session History</div>
            <ul class="history-list" id="historyList">
                <!-- Items added via JS -->
            </ul>
        </aside>

        <!-- Main Workspace -->
        <div class="workspace">
            <!-- Input Section -->
            <div class="input-area">
                <div class="prompt-container">
                    <textarea id="userPrompt" placeholder="Describe the code you want to generate (e.g., 'Create a function to fetch data from an API')..."></textarea>
                </div>
                <div class="action-row">
                    <div class="model-selector">
                        <label for="languageSelect" style="font-size: 0.85rem; color: var(--text-secondary);">Language:</label>
                        <select id="languageSelect">
                            <option value="javascript">JavaScript</option>
                            <option value="python">Python</option>
                            <option value="html">HTML/CSS</option>
                            <option value="sql">SQL</option>
                        </select>
                    </div>
                    <button id="generateBtn" class="btn-generate">
                        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"></path>
                        </svg>
                        Generate Code
                    </button>
                </div>
            </div>

            <!-- Editors Split View -->
            <div class="editors-container">
                
                <!-- User / Input Code (Manual Edit) -->
                <div class="editor-pane">
                    <div class="pane-header">
                        <span>Input / Context</span>
                        <div class="pane-actions">
                            <button class="icon-btn" title="Copy Code" onclick="copyCode('inputCode')">
                                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path></svg>
                            </button>
                        </div>
                    </div>
                    <div class="code-wrapper">
                        <!-- Syntax Highlight Layer -->
                        <div id="inputHighlight" class="code-display"></div>
                        <!-- Actual Input Layer -->
                        <textarea id="inputCode" class="code-input" spellcheck="false" placeholder="// Paste existing code here to fix or explain..."></textarea>
                    </div>
                </div>

                <!-- AI / Output Code -->
                <div class="editor-pane" style="border-left: 1px solid var(--border);">
                    <div class="pane-header">
                        <span>AI Response</span>
                        <div class="pane-actions">
                            <button class="icon-btn" title="Copy Code" onclick="copyCode('outputCode')">
                                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path></svg>
                            </button>
                        </div>
                    </div>
                    <div class="code-wrapper">
                        <!-- For Output, we just render the highlighted text -->
                        <div id="outputCode" class="code-display" style="pointer-events: auto; cursor: text;">
                            <span style="color: var(--text-secondary);">// AI generated code will appear here...</span>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </main>

    <div id="toast" class="toast">Code copied to clipboard!</div>

    <script>
        // --- DOM Elements ---
        const generateBtn = document.getElementById('generateBtn');
        const userPrompt = document.getElementById('userPrompt');
        const inputCode = document.getElementById('inputCode');
        const inputHighlight = document.getElementById('inputHighlight');
        const outputCode = document.getElementById('outputCode');
        const languageSelect = document.getElementById('languageSelect');
        const historyList = document.getElementById('historyList');
        const toast = document.getElementById('toast');
        const clearBtn = document.getElementById('clearBtn');
        const toggleHistoryBtn = document.getElementById('toggleHistory');
        const sidebar = document.getElementById('sidebar');

        // --- State ---
        let history = [];

        // --- Event Listeners ---
        
        // Sync Input Code with Syntax Highlighter
        inputCode.addEventListener('input', updateHighlight);
        inputCode.addEventListener('scroll', () => {
            inputHighlight.scrollTop = inputCode.scrollTop;
            inputHighlight.scrollLeft = inputCode.scrollLeft;
        });

        // Generate Button
        generateBtn.addEventListener('click', handleGeneration);

        // Clear All
        clearBtn.addEventListener('click', () => {
            inputCode.value = '';
            outputCode.innerHTML = '<span style="color: var(--text-secondary);">// AI generated code will appear here...</span>';
            userPrompt.value = '';
            updateHighlight();
            showToast('Workspace cleared');
        });

        // Mobile Sidebar Toggle
        if (window.innerWidth <= 768) {
            toggleHistoryBtn.style.display = 'block';
            toggleHistoryBtn.addEventListener('click', () => {
                sidebar.classList.toggle('open');
            });
        }

        // --- Core Logic ---

        function updateHighlight() {
            let text = inputCode.value;
            // Escape HTML entities first
            text = text.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
            
            // Apply basic syntax highlighting regex
            const lang = languageSelect.value;
            
            if (lang === 'javascript' || lang === 'html') {
                // Keywords
                text = text.replace(/\b(const|let|var|function|return|if|else|for|while|class|import|from|export)\b/g, '<span class="token-keyword">$1</span>');
                // Functions
                text = text.replace(/(\w+)(?=\()/g, '<span class="token-function">$1</span>');
                // Strings
                text = text.replace(/(['"`].*?['"`])/g, '<span class="token-string">$1</span>');
                // Comments (simple)
                text = text.replace(/(\/\/.*)/g, '<span class="token-comment">$1</span>');
            } else if (lang === 'python') {
                text = text.replace(/\b(def|return|if|else|elif|for|while|import|from|class|print)\b/g, '<span class="token-keyword">$1</span>');
                text = text.replace(/(['"`].*?['"`])/g, '<span class="token-string">$1</span>');
                text = text.replace(/(#.*)/g, '<span class="token-comment">$1</span>');
            }

            // Handle final newline for correct height
            if (text[text.length - 1] === "\n") {
                text += " ";
            }

            inputHighlight.innerHTML = text;
        }

        async function handleGeneration() {
            const prompt = userPrompt.value.trim();
            const lang = languageSelect.value;
            
            if (!prompt && !inputCode.value.trim()) {
                showToast('Please enter a prompt or code.');
                return;
            }

            // UI Loading State
            generateBtn.disabled = true;
            generateBtn.innerHTML = '<span class="loading-dots">Generating</span>';
            outputCode.innerHTML = '<span style="color: var(--text-secondary);">Analyzing request...</span>';

            // Simulate Network Delay (1-2 seconds)
            await new Promise(r => setTimeout(r, 1000));

            // Generate "AI" Response
            const response = simulateAIResponse(prompt, lang, inputCode.value);
            
            // Typewriter effect
            outputCode.innerHTML = ''; // Clear loading text
            typeWriter(response, outputCode);

            // Add to history
            addToHistory(prompt);

            // Reset Button
            generateBtn.disabled = false;
            generateBtn.innerHTML = `
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"></path>
                </svg> Generate Code`;
        }

        // --- Mock AI Brain ---
        // This function simulates an AI by detecting keywords and returning relevant code templates.
        function simulateAIResponse(prompt, lang, context) {
            const p = prompt.toLowerCase();
            let code = "";
            let comment = "// Here is the code you requested based on your prompt.\n";

            if (lang === 'javascript') {
                if (p.includes('fetch') || p.includes('api') || p.includes('data')) {
                    code = `
async function getData(url) {
  try {
    const response = await fetch(url);
    if (!response.ok) {
      throw new Error(\`Response status: \${response.status}\`);
    }
    const json = await response.json();
    console.log(json);
  } catch (error) {
    console.error(error.message);
  }
}

getData('https://api.example.com/data');`;
                } else if (p.includes('sort') || p.includes('array')) {
                    code = `
const numbers = [4, 2, 8, 1, 5];

// Ascending sort
numbers.sort((a, b) => a - b);
console.log('Sorted:', numbers);

// Descending sort
numbers.sort((a, b) => b - a);
console.log('Reversed:', numbers);`;
                } else if (p.includes('loop') || p.includes('iterate')) {
                    code = `
const items = ['Apple', 'Banana', 'Cherry'];

// Using for...of loop (modern)
for (const item of items) {
  console.log(item);
}

// Using forEach method
items.forEach((item, index) => {
  console.log(\`\${index}: \${item}\`);
});`;
                } else {
                    code = `
// I generated a standard function structure for you.
function performTask(input) {
  // TODO: Implement specific logic based on: "${prompt}"
  
  const result = input * 2; 
  return result;
}

console.log(performTask(5));`;
                }
            } else if (lang === 'python') {
                if (p.includes('fetch') || p.includes('request')) {
                    code = `
import requests

def get_data(url):
    try:
        response = requests.get(url)
        response.raise_for_status()
        data = response.json()
        print(data)
        return data
    except requests.exceptions.RequestException as e:
        print(f"Error: {e}")

get_data('https://api.example.com/data')`;
                } else if (p.includes('class')) {
                    code = `
class Robot:
    def __init__(self, name, color):
        self.name = name
        self.color = color

    def introduce(self):
        print(f"Hello, I am {self.name} and I am {self.color}.")

# Create instance
my_robot = Robot("Robo-X", "Blue")
my_robot.introduce()`;
                } else {
                    code = `
# Python generated code for: ${prompt}
def main():
    print("AI Code Assistant Active")
    data = [1, 2, 3, 4, 5]
    # Processing data...
    result = [x * 2 for x in data]
    print(f"Result: {result}")

if __name__ == "__main__":
    main()`;
                }
            } else if (lang === 'html') {
                code = `
<!-- Generated HTML Structure -->
<div class="card">
  <h2>Card Title</h2>
  <p>This is a generated component based on your request.</p>
  <button>Action Button</button>
</div>

<style>
.card {
  border: 1px solid #ddd;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}
button {
  background-color: #3b82f6;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
}
</style>`;
            } else if (lang === 'sql') {
                code = `
-- SQL Query for: ${prompt}
SELECT * 
FROM users 
WHERE created_at > '2023-01-01'
ORDER BY last_login DESC
LIMIT 10;`;
            }

            return comment + code;
        }

        // --- Utilities ---

        function typeWriter(text, element, speed = 10) {
            // We need to apply syntax highlighting to the result as we type? 
            // For simplicity in this demo, we will type the raw text, then highlight it at the end.
            // Or type HTML directly if we pre-highlighted it. 
            // Let's pre-highlight the simulated code.
            
            const lang = languageSelect.value;
            let highlighted = text;
            
            // Basic highlighting for output
            highlighted = highlighted.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
            if(lang === 'javascript') {
                 highlighted = highlighted.replace(/\b(const|let|var|function|return|if|else|for|while|class|import|from|export|async|await)\b/g, '<span class="token-keyword">$1</span>');
                 highlighted = highlighted.replace(/(['"`].*?['"`])/g, '<span class="token-string">$1</span>');
                 highlighted = highlighted.replace(/(\/\/.*)/g, '<span class="token-comment">$1</span>');
            } else if (lang === 'python') {
                 highlighted = highlighted.replace(/\b(def|return|if|else|elif|for|while|import|from|class|print|async|await)\b/g, '<span class="token-keyword">$1</span>');
                 highlighted = highlighted.replace(/(['"`].*?['"`])/g, '<span class="token-string">$1</span>');
                 highlighted = highlighted.replace(/(#.*)/g, '<span class="token-comment">$1</span>');
            }

            element.innerHTML = highlighted;
        }

        function addToHistory(prompt) {
            if (!prompt) return;
            
            // Remove duplicates at top
            history = history.filter(h => h !== prompt);
            history.unshift(prompt);
            
            // Limit to 10 items
            if (history.length > 10) history.pop();

            renderHistory();
        }

        function renderHistory() {
            historyList.innerHTML = '';
            history.forEach(item => {
                const li = document.createElement('li');
                li.className = 'history-item';
                li.textContent = item;
                li.onclick = () => {
                    userPrompt.value = item;
                    // On mobile, close sidebar
                    if (window.innerWidth <= 768) sidebar.classList.remove('open');
                };
                historyList.appendChild(li);
            });
        }

        function copyCode(elementId) {
            let text = "";
            if (elementId === 'inputCode') {
                text = document.getElementById(elementId).value;
            } else {
                // Get text content without HTML tags
                text = document.getElementById(elementId).innerText;
            }

            if (!text) {
                showToast('Nothing to copy!');
                return;
            }

            navigator.clipboard.writeText(text).then(() => {
                showToast('Code copied to clipboard!');
            }).catch(err => {
                showToast('Failed to copy');
            });
        }

        function showToast(message) {
            toast.textContent = message;
            toast.classList.add('show');
            setTimeout(() => {
                toast.classList.remove('show');
            }, 3000);
        }

        // Initialize highlight
        updateHighlight();

    </script>
</body>
</html>
