AirTape 📼📻🌍
An open-source idea shared openly. No bosses, no experts required. Everyone is welcome, and everyone is equal.
The other day, I came across a pile of old, unused VHS tapes. It reminded me of watching movies on VHS years ago. I also thought about an old radio announcement I'd once wanted to hear again, but had never recorded. It was lost forever.

That got me thinking: could we give old VCRs and unwanted VHS tapes a new purpose?

AirTape is an early open-source concept exploring whether everyday people, tinkerers, and radio and software enthusiasts could turn cheap, unwanted VCRs and VHS cassettes into offline digital time capsules for local FM radio, DAB+, and Free-to-Air TV.

💡 The Core Idea (1 Day = 1 Tape)
24-Hour Overlapping Capture (PC1 ↔ PC2): Two simple Linux PCs alternate at midnight, with a 10-second overlap. They capture local FM radio (8–10 stations simultaneously via SDR), DAB+ multiplexes, or unencrypted TV.
Offline Compression to ~4.8 GB: While one PC records today's broadcasts, the other compresses yesterday's 24-hour recording offline using SVT-AV1 and Opus, aiming to fit everything onto a single E-240 VHS cassette in 8-hour LP mode.
Digital-over-VHS Modem (ESP32-S3): Encodes the compressed archive into a PAL/NTSC-compatible composite video signal carrying multi-carrier LoRa chirps, targeting approximately 1.38 Mbps net throughput, with Reed-Solomon error correction.
GPS Time and Coarse Region Stamp: A low-cost GPS module (approximately $5) provides a 1PPS timing reference. Each recording receives a UTC date and a general region or grid-square stamp, never a home address.
Self-Describing NFC Stickers (NTAG215/216): Each cassette gets a cheap, rewritable NFC sticker. A modified VCR reads the sticker before recording to help prevent accidental overwrites. Once recording is complete, it updates the sticker with the date, region, and channel/program manifest.
Hands-Free Weekly Station (7+1 VCRs): Seven daily decks and one automatic standby deck provide continuous operation, with just one weekly tape swap. That's approximately 365 tapes per year, taking up around 1.5 Billy bookcases.
🛠️ Small Pieces Anyone Can Help With
I can't build all of this alone, and that's the point. If any part sounds like an interesting weekend project, feel free to join the discussion or open an issue.

Python Modem Simulator (sim/): Simulate multi-carrier LoRa chirps inside PAL sync, including synthetic VHS tape noise.
ESP32-S3 Firmware (firmware/): Experiment with 10 MSPS parallel DMA DAC/ADC, esp-dsp FFT processing, and 1PPS GPS synchronisation.
VCR NFC Mod (hardware/): Explore mounting a $3 PN532/RC522 reader/writer inside a VCR lid, with IR control using an ESP32-C3.
Linux Capture & Compression (host/): Build RTL-SDR (FM/DAB+) and DVB-T2 capture workflows, alongside FFmpeg-based 24-hour ping-pong recording scripts.
VCR Rescue & Shelf Hosting: Bring old decks back to life (belts, head cleaning, repairs) or host a collection of 30 tapes (approximately one month's recordings).

📜 License
MIT License — completely free and open for anyone to fork, experiment with, criticise, and improve.

AirTape is an invitation to experiment. You don't need to be an expert, own expensive equipment, or have everything figured out. If you have an idea, an old VCR, some technical knowledge, or simply curiosity, there's room for you.
