# 03 - Remote Access with Tailscale

**December 29, 2026**

I wanted to reach the server from outside my home network, including from the café, without exposing the server directly to the internet. I used **Tailscale** to create a private network between the server, my MacBook Air, and my iPhone.

## Server setup

On the server, I installed Tailscale and signed in:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

The second command printed a login link, which I opened in my Mac's browser to authorize the server. The server joined the network as **drinkbettercoffee**. The free Tailscale plan covers what I need.

![The server listed as drinkbettercoffee in the Tailscale admin console](../docs/photos/15-tailscale-machines.jpg)

*The server listed as drinkbettercoffee in the Tailscale admin console.*

## MacBook Air troubleshooting

The Mac was the hardest part of this stage.

1. I installed Tailscale on the Mac and allowed it to add a VPN configuration.
2. The **Mac App Store** version got stuck during sign-in, even after restarting.
3. I removed it and installed the **standalone Tailscale app** from [Tailscale's website](https://tailscale.com/download/mac). The standalone app also needed approval for its network extension under macOS Privacy & Security.
4. The Mac still lost its internet connection whenever Tailscale tried to connect. At one point, macOS wouldn't let me switch the VPN off.
5. Remnants of the old Tailscale network extension were waiting to be removed on reboot. Restarting cleared those remnants, but the disconnections continued.
6. I then checked the macOS version. The Mac was running **macOS 14.0**, the first release of Sonoma, which was a likely source of the networking problem.
7. I plugged the Mac into power and updated it to **macOS Sonoma 14.8.10**, staying on the standalone Tailscale app.

After the update, Tailscale connected. A ping from the Mac to the server over Tailscale had no lost packets, and the SSH port was reachable.

## Connecting

```bash
ssh <user>@drinkbettercoffee
```

The hostname works across Tailscale. If name resolution ever fails, I can use the server's Tailscale address instead:

```bash
ssh <user>@<tailscale-ip>
```

Tailscale is installed on my iPhone as well.

I set Tailscale on the Mac to start at login. The connection runs through the app, so I don't need to keep the Tailscale admin dashboard open. I only use the terminal for setup and maintenance; everyday use of the AI happens in a web browser at `http://drinkbettercoffee:3000`.

## Key expiry

I deliberately **left key expiry enabled on my MacBook Air**. If the laptop is lost or stolen, its access will expire on its own, and renewing access on a device I carry is simple.

Disabling key expiry was recommended for the server, because nobody sits at it to sign in again periodically.

TODO: Confirm whether key expiry is disabled for the server.

## Security

- This repository doesn't include my Tailscale addresses, local addresses, account email, or usernames.
- Staff access hasn't been enabled yet. See the [roadmap](../README.md#roadmap).

[← Ubuntu Server and networking](02-ubuntu-and-networking.md) · [README](../README.md) · [Next: GPU, Docker, and Ollama →](../deployment/04-gpu-docker-ollama.md)
