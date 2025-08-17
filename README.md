Chatbot dengan Ollama dan Open WebUI (offline Llama 3.2:3B)

### install ollama
```bash
curl -fsSL https://ollama.com/install.sh | sh
```
### check version
```bash
ollama --version
```
### pull model
```bash
ollama pull llama3.2:3b
```
### check model
```bash
curl http://127.0.0.1:11434/api/tags
```
### setup open WebUI
```bash
sudo apt update
sudo apt install -y pipx python3-venv
pipx ensurepath
pipx install open-webui

open-webui serve --host 0.0.0.0 --port 3000
```
### UI chatbot
```bash
http://localhost:3000
```
