# 01 - Hardware Build

**December 25–27, 2026**

## Starting point

These parts previously ran as an Ethereum-mining rig under HiveOS. On December 25, I started a build log by inventorying the parts and tools I had. The motherboard was initially identified incorrectly from the first photos; after checking the label printed on the board, I confirmed it was an **ASUS PRIME Z390-P**.

I worked on an anti-static mat and used an anti-static wrist strap clipped to bare metal on the case.

![The reused parts and the tools I used to prepare them](../docs/photos/01-original-parts.jpg)

*The reused parts and the tools I used to prepare them.*

## Cleaning and repasting the CPU

1. I disconnected the CPU fan and released the four push-pins on the Intel stock cooler to remove it. I left the CPU in its socket to protect the socket pins.
2. The old thermal paste was completely dried out and patchy, which confirmed that repasting was worthwhile.
3. I cleaned the CPU and the cooler's contact plate.
4. I applied a pea-sized dot of **ARCTIC MX-6** to the center of the CPU.
5. I reinstalled the cooler, pressing the four push-pins in a diagonal pattern, and connected the fan to `CPU_FAN`.

The first check of the back of the motherboard showed that the cooler pins weren't fully locked. One pin had been pressed before it passed through the board, spreading its white tips too wide. I lifted the cooler off, reset the pins, and reinstalled it. The second check showed all four pins fully locked. Both RAM modules were already seated in the recommended A2 and B2 slots.

![The CPU with its old, dried thermal paste before cleaning](../docs/photos/02-cpu-dried-thermal-paste.jpg)

*The CPU with its old, dried thermal paste before cleaning.*

## Mounting the motherboard

- I didn't have an M.2 SSD, so I left the motherboard's M.2 slots empty for future use. The drive I had was a **Kingston A400 240 GB 2.5" SATA SSD**.
- I couldn't find the board's I/O shield, so I mounted the motherboard without one. The rear ports still lined up correctly.
- The DARKROCK Classico Storage Master case came with nine ATX standoffs preinstalled. The Z390-P used six of them, and the three unused standoffs sat clear of the board's edge. I secured the board with six screws.

![The ASUS PRIME Z390-P mounted in the case](../docs/photos/03-motherboard-mounted.jpg)

*The ASUS PRIME Z390-P mounted in the case.*

## Power supply and cabling

1. I attached the modular cables to the **Aresgame AGT1000** before sliding it into the case: 24-pin motherboard power, CPU power, PCIe power, and SATA power.
2. I mounted the power supply in the bottom chamber with its fan facing down toward the bottom vent.
3. I routed cables behind the motherboard tray and connected the 24-pin cable and the 8-pin (4+4) CPU cable to `EATX12V`.
4. I connected the front-panel USB 3.0, USB 2.0, and HD audio cables.
5. Those front-panel cables initially crossed the graphics card slot, so I rerouted them to keep the slot clear.
6. I connected the power switch, reset switch, power LED, and drive LED to the front-panel header, checking the pin layout because the connectors are small and easy to mix up.
7. I connected the three front fans through a 1-to-3 splitter and wired the case fans to the motherboard's chassis fan headers.

## Storage and graphics card

1. I screwed the Kingston SSD into a 2.5" mount behind the motherboard tray and connected SATA data and SATA power.
2. I opened the retention latch on the top PCIe slot and installed the **ZOTAC RTX 3060 12 GB**. The latch snapped back when the card was fully seated.
3. I secured the card with two bracket screws and connected one 8-pin (6+2) PCIe power cable.
4. I tidied the remaining cables to keep them away from the fans.

![Cables routed behind the motherboard tray, with the Kingston SSD mounted there](../docs/photos/05-rear-cabling-and-ssd.jpg)

*Cables routed behind the motherboard tray, with the Kingston SSD mounted there.*

![The assembled server with the RTX 3060 installed and empty drive cages for future storage](../docs/photos/06-assembled-server.jpg)

*The assembled server with the RTX 3060 installed and empty drive cages for future storage.*

## First boot

I powered the server on with the side panels off. All fans spun up and stayed running, and the power LED came on.

After connecting a monitor to the graphics card over HDMI, the system completed its power-on self-test on the first try. BIOS showed:

| Check | Reading |
| --- | --- |
| CPU | Intel Celeron G4930 @ 3.20 GHz, 29°C |
| Memory | 16 GB, both modules detected |
| Fans | CPU 1023 RPM; chassis fans 971 RPM and 914 RPM |
| Storage | Kingston 240 GB SSD |
| BIOS clock | January 1, 2017 |

The BIOS also displayed a message about recovering BIOS settings. Together with the reset clock, this suggests the motherboard's **CR2032 CMOS battery** is likely dead. Replacing it is on my to-do list.

![The first power-on self-test, including the BIOS recovery message](../docs/photos/07-first-boot-post.jpg)

*The first power-on self-test, including the BIOS recovery message.*

![The first BIOS screen, with the hardware detected and the clock reset to January 1, 2017](../docs/photos/08-first-bios.jpg)

*The first BIOS screen, with the hardware detected and the clock reset to January 1, 2017.*

The SSD still held the old **HiveOS** installation, and it booted into that system. HiveOS recognized the RTX 3060, which was idling at 30°C. After checking that there was nothing on the drive I needed to keep, I moved on to a clean installation.

The case has empty 3.5" drive cages, so I can add larger drives later. I decided to start with the 240 GB SSD and source a larger storage drive afterward.

[← README](../README.md) · [Next: Ubuntu Server and networking →](../build-log/02-ubuntu-and-networking.md)
