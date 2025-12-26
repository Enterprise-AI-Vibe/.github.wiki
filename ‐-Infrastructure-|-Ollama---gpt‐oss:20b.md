# Infrastructure Guide: Running OSS Models on Ubuntu
---

This guide outlines the setup for local LLM inference using **Ollama**, specifically optimized for high-parameter models (20B+) used within the **Enterprise AI Vibe** framework.
> Co-developed with **Gemini**

---

## 🏗️ Hardware Readiness: The 20B+ Threshold
Running a **20B parameter model** requires a balance of VRAM and System RAM. 
- **VRAM Required:** ~14GB (4-bit quantization) to 24GB+ (Full precision).
- **Architecture:** We recommend NVIDIA (CUDA) for production-grade "Vibe-Coding" velocity.


---

## 1. Installation & Environment Setup

Install Ollama using the optimized Ubuntu script:
```bash
curl -fsSL [https://ollama.com/install.sh](https://ollama.com/install.sh) | sh
```

## 2. Deployment: Running gpt-oss:20b
For a 20B parameter model, ensure you have at least 16GB-24GB of VRAM (or 32GB+ System RAM).
```bash
# Pull and run the model in interactive mode
ollama run gpt-oss:20b
```

## 3. Enable Remote Access: The Gateway Setup
```bash
sudo systemctl edit ollama.service
> [Service]
> Environment="OLLAMA_HOST=0.0.0.0"
> Environment="OLLAMA_ORIGINS=*"
--> curl http://<YOUR_UBUNTU_IP>:11434/api/tags


