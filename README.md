# Linux Audio Debugging

A collection of notes, diagnostics, and workarounds for audio issues on Linux. 

---

## Issue 1: ES8336 Codec Power-State Deadlock

**Status:** Resolved via userspace workaround. Filed as a bug report on Launchpad: [Bug 2172674](https://bugs.launchpad.net/ubuntu/+source/linux/+bug/2172674)
**Hardware:** Intel N95 Laptop (Dixmau), ESSX8336 Codec.
**OS:** Xubuntu 26.04.1 LTS (Kernel 7.0.0).

### The Problem
Audio would play on the first video or song after a reboot, but any subsequent audio would be completely silent. Reboots fixed it temporarily. Restarting the audio software did not.

### The Debugging Process
1. **Ruled out buffer issues:** I tried increasing the audio buffer sizes (PipeWire quantum and ALSA headroom). No effect.
2. **Ruled out routing issues:** The system labeled the output as "Headphones" while "Speakers" were unavailable. I attempted a kernel "quirk" (a software patch for specific hardware bugs), but it broke the sound card entirely, proving the label was a red herring.
3. **Ruled out the audio server (PipeWire):** I bypassed the audio server and sent a test sound directly to the hardware using raw ALSA. On a fresh boot, the test worked. But after the second stream failed, the raw test produced silence, even though the system thought it was playing.
4. **The Root Cause:** The audio hardware (the ES8336 codec) enters a low-power sleep state after the first stream and fails to wake up. This is known as a DAPM (Dynamic Audio Power Management) deadlock.

### The Workaround
Because the hardware freezes when it goes to sleep, the workaround is to never let it sleep. By running a silent audio stream in the background when I log in, the hardware stays awake, and multi-stream audio works perfectly.

**How to apply the workaround (Xubuntu/XFCE):**
1. Open **Settings** -> **Session and Startup**.
2. Go to the **Application Autostart** tab.
3. Click **Add**.
4. **Name:** `Keep Audio Awake`
5. **Command:** `pacat --playback --device=alsa_output.pci-0000_00_1f.3-platform-sof-essx8336.stereo-fallback /dev/zero`

### Lessons Learned
*   Always test the lowest layer first (direct hardware) to rule out the software layers above it.
*   A failing `modinfo` command does not always mean a driver is missing; it might be built directly into the kernel.
*   "Dummy Output" usually means the driver crashed, not that the hardware is dead.

---

**Transparency & Methodology Note:**
I used an AI assistant to diagnose the underlying hardware issue based on my terminal outputs, and to draft the structure of this README.

I executed all commands, read the live terminal logs, performed the physical hardware testing (reboots, audio playback, and state changes), and verified the final workaround. The AI provided the diagnostic direction; I provided the execution and physical verification.
