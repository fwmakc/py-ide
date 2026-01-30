<template>
  <div class="container">
    <h1>Python Code Runner</h1>
    
    <div class="editor-container">
      <label for="code-input">Enter Python Code:</label>
      <textarea 
        id="code-input"
        v-model="code" 
        placeholder="Write your Python code here..."
        rows="15"
        cols="80"
      ></textarea>
    </div>
    
    <div class="button-container">
      <button @click="runCode" :disabled="loading" class="run-button">
        {{ loading ? 'Running...' : 'Start' }}
      </button>
      <button @click="clearConsole" class="clear-button">Clear Console</button>
    </div>
    
    <div class="console-container">
      <label for="console-output">Console Output:</label>
      <div 
        id="console-output"
        ref="consoleRef"
        class="console"
        :class="{ 'interactive': interactiveMode }"
      >
        <div 
          v-for="(line, index) in consoleLines" 
          :key="index" 
          class="console-line"
          :class="{ 'input-prompt': line.type === 'prompt', 'output-line': line.type !== 'prompt' }"
        >
          <span v-if="line.type === 'prompt'" class="prompt">>>> </span>
          <span v-html="formatOutput(line.content)"></span>
        </div>
        
        <!-- Input field for interactive mode -->
        <div v-if="interactiveMode" class="input-line">
          <span class="prompt">{{ inputPrompt }}</span>
          <input 
            type="text" 
            ref="inputRef"
            v-model="inputValue"
            @keyup.enter="submitInput"
            :autofocus="true"
            class="console-input"
          />
        </div>
      </div>
    </div>
    
    <!-- Modal for additional information -->
    <div v-if="showModal" class="modal-overlay" @click="closeModal">
      <div class="modal-content" @click.stop>
        <div class="modal-header">
          <h3>About This Application</h3>
          <button class="close-btn" @click="closeModal">&times;</button>
        </div>
        <div class="modal-body">
          <p>This application allows you to run Python code directly in your browser using Pyodide (Python compiled to WebAssembly).</p>
          <p>Features:</p>
          <ul>
            <li>Write and execute Python code</li>
            <li>Interactive console with input/output support</li>
            <li>Error handling and display</li>
            <li>Real-time output display</li>
          </ul>
          <p>Note: Some Python libraries might not be available due to browser limitations.</p>
        </div>
        <div class="modal-footer">
          <button @click="closeModal" class="close-btn">Close</button>
        </div>
      </div>
    </div>
    
    <div class="info-bar">
      <button @click="showModal = true" class="info-btn">About</button>
      <div class="status" :class="statusClass">{{ statusMessage }}</div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, nextTick, Ref } from 'vue';

// Reactive data
const code = ref<string>(`print("Hello, World!")
name = input("What's your name? ")
print(f"Nice to meet you, {name}!")
x = 5
y = 3
print(f"{x} + {y} = {x + y}")`);
const consoleLines = ref<Array<{ content: string; type: string }>>([]);
const loading = ref<boolean>(false);
const showModal = ref<boolean>(false);
const interactiveMode = ref<boolean>(false);
const inputValue = ref<string>('');
const inputPrompt = ref<string>('... ');
const statusMessage = ref<string>('Ready');
const statusClass = ref<string>('ready');
const consoleRef = ref<HTMLDivElement | null>(null);
const inputRef = ref<HTMLInputElement | null>(null);

// Initialize Pyodide
let pyodide: any = null;

onMounted(async () => {
  statusMessage.value = 'Loading Pyodide...';
  statusClass.value = 'loading';
  
  try {
    // Load Pyodide from CDN
    const script = document.createElement('script');
    script.src = 'https://cdn.jsdelivr.net/pyodide/v0.26.0/full/pyodide.js';
    document.head.appendChild(script);
    
    await new Promise((resolve) => {
      script.onload = resolve;
    });
    
    // Initialize Pyodide
    pyodide = await (window as any).loadPyodide({
      stdout: (text: string) => {
        addToConsole(text, 'output');
      },
      stderr: (text: string) => {
        addToConsole(text, 'error');
      }
    });
    
    // Install packages if needed
    await pyodide.loadPackage(['micropip']);
    
    statusMessage.value = 'Ready to run Python code';
    statusClass.value = 'ready';
    addToConsole('Python environment loaded successfully!', 'info');
  } catch (error) {
    console.error('Error loading Pyodide:', error);
    statusMessage.value = 'Error loading Python environment';
    statusClass.value = 'error';
    addToConsole('Error: Could not load Python environment', 'error');
  }
});

// Functions
const addToConsole = (content: string, type: string = 'output') => {
  // Split content by newlines to preserve formatting
  const lines = content.split('\n').filter(line => line !== '');
  
  lines.forEach(line => {
    if (line.trim() !== '') {
      consoleLines.value.push({ content: line, type });
    }
  });
  
  // Scroll to bottom
  nextTick(() => {
    if (consoleRef.value) {
      consoleRef.value.scrollTop = consoleRef.value.scrollHeight;
    }
  });
};

const runCode = async () => {
  if (!pyodide || loading.value) return;
  
  loading.value = true;
  interactiveMode.value = false;
  statusMessage.value = 'Running code...';
  statusClass.value = 'running';
  
  try {
    // Clear previous output (except initial info)
    if (consoleLines.value.length > 1) {
      consoleLines.value = [consoleLines.value[0]]; // Keep the initial info
    }
    
    // Add code to console as input
    addToConsole('>>> Running code:', 'prompt');
    code.value.split('\n').forEach(line => {
      if (line.trim()) addToConsole(line, 'code');
    });
    
    // Run the code
    await pyodide.runPythonAsync(code.value);
    
    statusMessage.value = 'Execution completed successfully';
    statusClass.value = 'success';
  } catch (error: any) {
    addToConsole(`Error: ${error.message}`, 'error');
    statusMessage.value = 'Execution failed';
    statusClass.value = 'error';
  } finally {
    loading.value = false;
  }
};

const clearConsole = () => {
  consoleLines.value = [];
  addToConsole('Console cleared', 'info');
};

const closeModal = () => {
  showModal.value = false;
};

const submitInput = () => {
  if (!pyodide || !inputValue.value) return;
  
  // Add user input to console
  addToConsole(inputValue.value, 'input');
  
  // Process the input
  try {
    // Set the input in Pyodide's scope temporarily
    pyodide.globals.set('_input_value', inputValue.value);
    
    // Execute the input assignment in Python
    pyodide.runPython(`
import sys
from io import StringIO

# Capture the input
class InputCapture(StringIO):
    def __init__(self):
        super().__init__()
        self.input_called = False
        
    def write(self, s):
        if not self.input_called:
            self.input_called = True
            super().write(s)

# Temporarily replace input function
original_input = input
def mock_input(prompt=""):
    print(prompt, end="")
    return _input_value

input = mock_input

# Clean up
del _input_value
    `);
    
    // Run the code again to process the input
    pyodide.runPython(code.value);
    
    statusMessage.value = 'Input processed';
    statusClass.value = 'ready';
  } catch (error: any) {
    addToConsole(`Error processing input: ${error.message}`, 'error');
    statusMessage.value = 'Input processing failed';
    statusClass.value = 'error';
  }
  
  inputValue.value = '';
  interactiveMode.value = false;
};

const formatOutput = (text: string) => {
  // Escape HTML entities for safe display
  return text
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/\n/g, '<br>');
};
</script>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
}

.editor-container, .console-container {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 8px;
  font-weight: bold;
  color: #555;
}

textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-family: 'Courier New', monospace;
  font-size: 14px;
  resize: vertical;
  box-sizing: border-box;
}

.button-container {
  display: flex;
  gap: 10px;
  margin: 20px 0;
}

.run-button, .clear-button, .info-btn, .close-btn {
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
  transition: background-color 0.3s;
}

.run-button {
  background-color: #4CAF50;
  color: white;
}

.run-button:hover:not(:disabled) {
  background-color: #45a049;
}

.run-button:disabled {
  background-color: #cccccc;
  cursor: not-allowed;
}

.clear-button {
  background-color: #f44336;
  color: white;
}

.clear-button:hover {
  background-color: #da190b;
}

.console {
  height: 300px;
  overflow-y: auto;
  border: 1px solid #ccc;
  border-radius: 4px;
  padding: 10px;
  background-color: #000;
  color: #0f0;
  font-family: 'Courier New', monospace;
  font-size: 14px;
  white-space: pre-wrap;
}

.console.interactive {
  border-color: #4CAF50;
  box-shadow: 0 0 5px rgba(76, 175, 80, 0.5);
}

.console-line {
  margin: 5px 0;
  line-height: 1.4;
}

.prompt {
  color: #ffff00;
}

.output-line {
  color: #0f0;
}

.input-prompt {
  color: #0ff;
}

.error {
  color: #f66 !important;
}

.info {
  color: #ff0;
}

.code {
  color: #aaa;
}

.input-line {
  display: flex;
  align-items: center;
  margin-top: 5px;
}

.console-input {
  background: transparent;
  border: none;
  color: #0f0;
  font-family: 'Courier New', monospace;
  font-size: 14px;
  outline: none;
  flex: 1;
  padding: 0;
  margin-left: 5px;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.7);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  border-radius: 8px;
  width: 500px;
  max-width: 90%;
  max-height: 80vh;
  overflow-y: auto;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  border-bottom: 1px solid #eee;
}

.modal-header h3 {
  margin: 0;
  color: #333;
}

.close-btn {
  background: none;
  border: none;
  font-size: 24px;
  cursor: pointer;
  color: #999;
  padding: 0;
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.close-btn:hover {
  color: #333;
}

.modal-body {
  padding: 20px;
}

.modal-body p {
  margin: 10px 0;
  line-height: 1.5;
}

.modal-body ul {
  padding-left: 20px;
}

.modal-body li {
  margin: 8px 0;
}

.modal-footer {
  padding: 20px;
  border-top: 1px solid #eee;
  text-align: right;
}

.info-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 15px;
  padding-top: 15px;
  border-top: 1px solid #eee;
}

.status {
  padding: 5px 10px;
  border-radius: 4px;
  font-size: 14px;
}

.status.ready { background-color: #e8f5e9; color: #2e7d32; }
.status.loading { background-color: #fff8e1; color: #f57f17; }
.status.running { background-color: #e3f2fd; color: #1976d2; }
.status.success { background-color: #e8f5e9; color: #2e7d32; }
.status.error { background-color: #ffebee; color: #c62828; }

@media (max-width: 768px) {
  .container {
    padding: 10px;
  }
  
  .button-container {
    flex-direction: column;
  }
  
  .info-bar {
    flex-direction: column;
    gap: 10px;
    align-items: stretch;
  }
}
</style>