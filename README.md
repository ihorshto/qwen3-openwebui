# Qwen3:1.7B + OpenWebUI on Raspberry Pi 4

Local LLM setup using Ollama + OpenWebUI on Raspberry Pi 4 (4GB RAM, 64GB SSD, 64-bit OS / aarch64).

Once Ollama and the model are installed, you can chat with it directly in the Pi terminal:

```bash
ollama run qwen3:1.7b
```

For a more convenient browser-based chat interface, we also install OpenWebUI — a web UI that connects to your local Ollama instance and lets you access the model from any device on your network.

> **Performance note:** Raspberry Pi 4 runs models on CPU only. Expect ~1–2 tokens/sec. Models 3B+ may not run reliably.

---

## 1. Update the system

```bash
sudo apt update && sudo apt upgrade -y
```

## 2. Install Docker

```bash
sudo apt install -y curl docker.io
sudo systemctl enable docker
sudo systemctl start docker
docker version
```

If you get a permission error, add your user to the Docker group and reboot:

```bash
sudo usermod -aG docker $USER
sudo reboot
```

## 3. Configure swap memory

With 4GB RAM, adding 2GB swap prevents crashes during memory spikes.

```bash
sudo apt install dphys-swapfile -y
sudo dphys-swapfile swapoff
sudo nano /etc/dphys-swapfile
```

Set:

```
CONF_SWAPSIZE=2048
```

Save (`Ctrl+X`, `Y`, `Enter`), then apply:

```bash
sudo dphys-swapfile setup
sudo dphys-swapfile swapon
free -h
```

Expected output includes: `Swap: 2.0G`

## 4. Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama --version
systemctl status ollama
```

Ollama API runs at `http://127.0.0.1:11434`.

## 5. Download Qwen3 1.7B

```bash
ollama run qwen3:1.7b
```

Verify it's installed:

```bash
ollama list
```

## 6. Run OpenWebUI

> **Note:** The `:main` image connects to the native Ollama installed in step 4.
> An alternative `:ollama` tag (`ghcr.io/open-webui/open-webui:ollama`) bundles its own internal Ollama instance — but it will be a separate, isolated instance that does not share models with the one installed natively in step 4.

```bash
docker run -d \
  --network host \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

## 7. Open the interface

Get your Pi's IP address:

```bash
hostname -I
```

Open in a browser: `http://<YOUR_PI_IP>:8080`

Select `qwen3:1.7b` from the model dropdown in the chat interface and start chatting.

## 8. Access from other devices

From any device on the same Wi-Fi network: `http://<YOUR_PI_IP>:8080`

---

## Useful commands

| Action                 | Command                          |
|------------------------|----------------------------------|
| List installed models  | `ollama list`                    |
| List running containers | `docker ps`                     |
| View OpenWebUI logs    | `docker logs open-webui`         |
| Restart Ollama         | `sudo systemctl restart ollama`  |
| Stop OpenWebUI         | `docker stop open-webui`         |
| Start OpenWebUI        | `docker start open-webui`        |