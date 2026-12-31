# HomeLab 2027

Personal cloud, local AI and business automation infrastructure. A hands-on project focused on scalability, cybersecurity, cost optimization and technology leadership.

## Objective
Design and deploy a scalable self-hosted environment by repurposing existing hardware, documenting technical decisions and measuring outcomes.

## From Ethereum Mining Rig to Home Server and Private AI

I'm Daniel Zamudio. I own [Black Arrows Coffee](https://blackarrowscoffee.com), a Seattle coffee roaster and café, and I teach business at City University of Seattle. In December 2026, I took the parts from my old Ethereum-mining rig and turned them into **drinkbettercoffee**, a home server that runs a private AI assistant for my café and is ready to become the home for my photos and videos.

I assembled the hardware myself, installed Linux, and worked through every problem along the way: an offline installation, a loose SATA cable that looked like a failing SSD, and a Mac that lost its internet connection every time my VPN tried to connect. The result is a server I can reach securely from anywhere, with a local language model that answers questions using my café's own information.

**Status as of December 30, 2026:** The server, remote access, and local AI are working. The photo library is planned and waiting on a larger storage drive.

![The assembled server with the RTX 3060 installed and empty drive cages for future storage](docs/photos/06-assembled-server.jpg)

*The assembled server with the RTX 3060 installed and empty drive cages for future storage.*

![nvidia-smi detecting the RTX 3060 and its 12288 MiB of memory](docs/photos/17-nvidia-smi.jpg)

*nvidia-smi detecting the RTX 3060 and its 12288 MiB of memory.*

## Goals

1. Build a remotely accessible home server from hardware I already had.
2. Run a private local AI that can help me, and eventually my employees, run the café.
3. Store my photos and videos on hardware I control.
4. Start with the parts on hand instead of waiting to buy a bigger drive.

## Hardware

| Component | Details |
| --- | --- |
| Motherboard | ASUS PRIME Z390-P (ATX, LGA1151) |
| CPU | Intel Celeron G4930 @ 3.20 GHz, dual-core |
| CPU cooler | Intel stock cooler, repasted with ARCTIC MX-6 |
| Memory | 16 GB DDR4, two Corsair Vengeance LPX modules in dual channel (A2/B2) |
| GPU | ZOTAC NVIDIA GeForce RTX 3060, 12 GB |
| Storage | Kingston A400 240 GB 2.5" SATA SSD, reused from the mining rig |
| Power supply | Aresgame AGT1000, 1000 W modular |
| Case | DARKROCK Classico Storage Master, with three front fans, one rear fan, and 3.5" drive cages for future storage |
| Network | Wired Ethernet |

## Architecture

```mermaid
flowchart LR
    mac["MacBook Air"]
    phone["iPhone"]
    tailscale["Tailscale private network"]

    subgraph server["drinkbettercoffee - Ubuntu Server 24.04.5 LTS"]
        ssh["OpenSSH"]
        subgraph docker["Docker"]
            webui["Open WebUI<br/>BAC Assistant + Knowledge<br/>port 3000"]
            ollama["Ollama<br/>llama3.1:8b<br/>port 11434"]
        end
        toolkit["NVIDIA Container Toolkit"]
        gpu["RTX 3060 12 GB<br/>NVIDIA driver"]
        ssd[("Kingston 240 GB SSD<br/>ollama and open-webui volumes")]
        immich["Immich photo library<br/>(planned, needs ~2 TB drive)"]
    end

    mac --> tailscale
    phone --> tailscale
    tailscale --> ssh
    tailscale --> webui
    webui -->|"host.docker.internal:11434"| ollama
    ollama --> toolkit
    toolkit --> gpu
    ollama --- ssd
    webui --- ssd
```

At home, I can also reach the server directly over my local Ethernet network.

## Software stack

| Layer | Software | Purpose |
| --- | --- | --- |
| Operating system | Ubuntu Server 24.04.5 LTS | Lightweight, headless server OS |
| Local networking | Netplan, Ethernet `enp4s0`, DHCP | Automatic address from the router |
| Administration | OpenSSH | Remote terminal access |
| Remote access | Tailscale | Private connection from my MacBook Air and iPhone |
| GPU | NVIDIA driver, NVIDIA Container Toolkit | GPU access on the host and inside containers |
| Containers | Docker | Packaging and restarting applications automatically |
| Model serving | Ollama with `llama3.1:8b` | Local inference on the RTX 3060 |
| Chat interface | Open WebUI | Custom **BAC Assistant** model and document-based knowledge |

## Timeline

| Date | Milestone |
| --- | --- |
| December 25, 2026 | Reviewed the starting parts and began tracking the build |
| December 27, 2026 | Cleaned and repasted the CPU, assembled the server, completed the first boot, and installed Ubuntu Server offline |
| December 29, 2026 | Brought the server online, fixed an SSD connection problem, installed the GPU driver, Tailscale, Docker, Ollama, and Open WebUI, and set up BAC Assistant |
| December 30, 2026 | Confirmed that BAC Assistant answered questions from the uploaded café knowledge |

## Results

- The first BIOS check after repasting showed a CPU temperature of **29°C**, with all fans reporting.
- The reused SSD passed a SMART health check with **99% life remaining and 0 errors** after I fixed a loose cable.
- `nvidia-smi` detected the RTX 3060 and its 12 GB of memory both on the host and inside a Docker container.
- My Mac reaches the server over Tailscale. Ping across Tailscale showed no lost packets, and SSH was reachable.
- Ollama and Open WebUI run as containers with persistent volumes and restart automatically.
- **BAC Assistant** uses a private knowledge collection built from my café's website. On December 30, 2026, I confirmed that it answered a question about class prices correctly.

## Build log

1. [Hardware build](hardware/01-hardware-build.md)
2. [Ubuntu Server and networking](build-log/02-ubuntu-and-networking.md)
3. [Remote access with Tailscale](build-log/03-remote-access-tailscale.md)
4. [GPU, Docker, and Ollama](deployment/04-gpu-docker-ollama.md)
5. [Open WebUI and BAC Assistant](automation/05-open-webui-bac-assistant.md)
6. [Lessons learned](docs/lessons-learned.md)

Also see the [Docker Compose equivalent](deployment/docker-compose.yml) and [build photos](docs/photos/README.md).

## Roadmap

- [ ] **Immich photo library:** Add an approximately 2 TB drive, then install Immich to store photos and videos. The current 240 GB SSD holds the OS, containers, and model.
- [ ] **CMOS battery:** Replace the CR2032 motherboard battery, which is likely dead because the BIOS clock resets to 2017.
- [ ] **DHCP reservation:** Reserve a consistent local address for the server on my router.
- [ ] **Firmware review:** Review the firmware updates that Ubuntu reported as available.
- [ ] **More café knowledge:** Add drink recipes and opening and closing checklists to BAC Assistant.
- [ ] **Staff access:** Start with Tailscale on the shop iPad, or use a Cloudflare Tunnel subdomain for personal phones. Give each staff member an individual Open WebUI account with the User role and access only to BAC Assistant.
- [ ] **Cockpit dashboard:** Optionally add Cockpit to check server health, disk space, and updates from a browser.

## Skills demonstrated

PC assembly and maintenance, Linux installation and administration, networking, private remote access, GPU drivers, containers, local LLM deployment, retrieval-augmented generation (RAG) from business documents, and systematic troubleshooting.

## Documentation
- [Hardware inventory](hardware/README.md)
- [Architecture](architecture/README.md)
- [Deployment](deployment/README.md)
- [Build log](build-log/README.md)
- [Security](security/README.md)
- [Automation](automation/README.md)
- [Benchmarks](benchmarks/README.md)
- [Scripts](scripts/README.md)
- [Project documentation](docs/README.md)

## Notes

Login names and network addresses in this repository are replaced with placeholders such as `<user>` and `<server-ip>`. In photos and screenshots, identifying details are covered or cropped out, and image metadata has been removed. TODO: Record the exact versions of the NVIDIA driver, Docker, Ollama, and Open WebUI.

## Publication policy
Keep credentials, private network details, personal files and business/customer data out of version control. Review all content before making the repository public.

## License

Released under the [MIT License](LICENSE).
