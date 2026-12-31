# 04 - GPU, Docker, and Ollama

**December 29, 2026**

I verified each layer before adding the next: first the GPU on the host, then Docker, then the GPU inside Docker, and finally the language model.

## 1. NVIDIA driver

```bash
sudo ubuntu-drivers install
sudo reboot
```

After rebooting:

```bash
nvidia-smi
```

The first two attempts didn't complete. One failed because the package list was stale, and the next was interrupted by the [loose SSD cable](../build-log/02-ubuntu-and-networking.md#ssd-connection-problem---december-29-2026). Once those were fixed, `nvidia-smi` showed the **NVIDIA GeForce RTX 3060** with **12288 MiB** of memory, idling at 32°C.

![nvidia-smi detecting the RTX 3060 and its 12288 MiB of memory](../docs/photos/17-nvidia-smi.jpg)

*nvidia-smi detecting the RTX 3060 and its 12288 MiB of memory.*

TODO: Record the installed NVIDIA driver and CUDA versions.

## 2. Docker

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
exit
```

I logged back in so the new group membership would apply, then tested Docker:

```bash
docker run hello-world
```

The container printed **"Hello from Docker!"**.

## 3. NVIDIA Container Toolkit

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt update && sudo apt install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
docker run --rm --gpus all ubuntu nvidia-smi
```

The last command showed the same RTX 3060 from inside a container, confirming that containers could use the GPU.

## 4. Ollama

```bash
docker run -d --gpus all -v ollama:/root/.ollama -p 11434:11434 --name ollama --restart always ollama/ollama
```

| Option | Purpose |
| --- | --- |
| `-d` | Run in the background |
| `--gpus all` | Give the container access to the GPU |
| `-v ollama:/root/.ollama` | Persist downloaded models in a named volume |
| `-p 11434:11434` | Publish the Ollama API port |
| `--restart always` | Restart the container automatically, including after a server reboot |

## 5. Open WebUI

```bash
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data -e OLLAMA_BASE_URL=http://host.docker.internal:11434 --name open-webui --restart always ghcr.io/open-webui/open-webui:main
```

The web interface is available on port 3000, mapped to port 8080 inside the container. The `open-webui` volume stores the application's data, and Open WebUI reaches Ollama through the host gateway.

## 6. First model

```bash
docker exec -it ollama ollama pull llama3.1:8b
```

`llama3.1:8b` is about 5 GB, which fits within the RTX 3060's 12 GB of memory. TODO: Add a performance benchmark if I measure one.

## Storage decision

I postponed **Immich**, the photo and video library. My phone photos alone were roughly 95 GB, and the 240 GB SSD also holds the operating system, containers, and AI model. I'll install Immich after adding an approximately 2 TB drive.

## Firmware

Ubuntu reported that two devices had firmware upgrades available. I deferred those updates until I can review them.

## Docker Compose

[`docker-compose.yml`](docker-compose.yml) describes the same two containers in Compose format. I originally deployed them with the `docker run` commands above.

[← Remote access](../build-log/03-remote-access-tailscale.md) · [README](../README.md) · [Next: Open WebUI and BAC Assistant →](../automation/05-open-webui-bac-assistant.md)
