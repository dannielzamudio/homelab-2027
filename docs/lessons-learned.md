# Lessons Learned

| What happened | Cause | Fix or takeaway |
| --- | --- | --- |
| The motherboard was first identified as a different model | I relied on an early reading of the photos | Check the model printed on the board itself. It's an ASUS PRIME Z390-P. |
| The CPU cooler was loose on the first installation | The Intel push-pins hadn't passed fully through the motherboard | Check the back of the board before mounting it in the case. |
| Front-panel cables blocked the graphics card slot | Cable routing didn't account for the GPU | Plan cable routes before installing large components. |
| The BIOS clock showed 2017, and settings reset after power loss | The CMOS battery is likely dead | Replace the CR2032 battery. Old stored hardware can need a new coin battery. |
| The login screen showed a stale `eth0` address from HiveOS | Misleading leftover network information | Trust the current interfaces shown by `ip a`. The real interface was `enp4s0`, and it was down. |
| Writing the Netplan file from the console took several attempts | Long commands were merged, split, or mistyped | Use a text editor for configuration files, review them before saving, and switch to SSH as soon as possible so commands can be pasted. |
| The driver installation returned 404 errors | The offline installation had an outdated package list | Run `apt update` and finish `apt upgrade` before installing drivers. |
| The SSD disappeared with input/output errors | A loose SATA connection | Check and reseat cables, then run a SMART test before concluding that a drive has failed. |
| Tailscale on the Mac kept disconnecting | The App Store app and then the standalone app had trouble on macOS 14.0; remnants of the previous installation also remained | Update the client operating system. The working combination was macOS Sonoma 14.8.10 and the standalone Tailscale app. |
| The local model gave a blank answer or tried to update an automation | Too many built-in tools for a small model | Match the configuration to the model. Turning off all 17 tools made BAC Assistant reliable. |
| The base model knew nothing specific about my café | A general model doesn't know a particular business | Attach a persistent knowledge collection and verify it with a question whose answer I know. |

## What I'm taking forward

**Start with what you have.** I didn't have a larger data drive, an M.2 SSD, or an I/O shield. None of those stopped me from building a working server. The case still has room for the storage I'll add later.

**Test one layer at a time.** Checking the GPU on the host, then Docker, then the GPU inside Docker meant that when something failed, I knew roughly where to look.

**Keep a recovery installer.** Saving the Ubuntu USB drive gave me a fallback when the SSD stopped responding, although I didn't end up needing it.

**Old hardware still has value.** A modest CPU paired with a 12 GB GPU is enough to run a useful private assistant for my business. Giving these parts a second life has been one of the most satisfying technical projects I've done.

[← Open WebUI and BAC Assistant](../automation/05-open-webui-bac-assistant.md) · [README](../README.md)
