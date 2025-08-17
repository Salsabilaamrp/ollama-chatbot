# ollama-chatbot
Chatbot dengan Ollama dan Open WebUI (offline Llama 3.2:3B)

# install ollama
curl -fsSL https://ollama.com/install.sh | sh

# check version
ollama --version

# pull model
ollama pull llama3.2:3b

# check model
curl http://127.0.0.1:11434/api/tags

# setup open WebUI
sudo apt update
sudo apt install -y pipx python3-venv
pipx ensurepath
pipx install open-webui

open-webui serve --host 0.0.0.0 --port 3000

# chatbot
http://localhost:3000
