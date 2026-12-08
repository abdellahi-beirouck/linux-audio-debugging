# Linux Audio Debugging

A collection of notes, diagnostics, and workarounds for audio issues on Linux. 

---

## Issue 1: ES8336 Codec Power-State Deadlock

**Status:** Mitigated via userspace workarounds. The kernel bug hasn't been fixed yet. Filed as a bug report on Launchpad: [Bug 2172674](https://bugs.launchpad.net/ubuntu/+source/linux/+bug/2172674)
**Hardware:** Intel N95 Laptop (Dixmau), ESSX8336 Codec.
**OS:** Xubuntu 26.04.1 LTS (Kernel 7.0.0).

### The Problem
Audio would play on the first video or song after a reboot, but any subsequent audio would be completely silent. A reboot would only reset the hardware, allowing exactly one more stream to play before breaking again. Restarting the audio software did not help.

### The Debugging Process
1. **Ruled out buffer issues:** I tried increasing the audio buffer sizes (PipeWire quantum and ALSA headroom). No effect.
2. **Ruled out routing issues:** The system labeled the output as "Headphones" while "Speakers" were unavailable. I attempted a kernel "quirk" (a software patch for specific hardware bugs), but it broke the sound card entirely, proving the label was a red herring.
3. **Ruled out the audio server (PipeWire):** I bypassed the audio server and sent a test sound directly to the hardware using raw ALSA. When I ran this test after the second stream failed, it produced complete silence, even though the terminal showed the system was actively processing and playing the sound.
4. **Likely Root Cause:** The audio hardware (the ES8336 codec) enters a low-power sleep state after the first stream and fails to wake up. This is known as a DAPM (Dynamic Audio Power Management) deadlock. 

Later testing revealed a follow-up issue: if the whole laptop goes to sleep (system suspend), it cuts power to the hardware and completely breaks the `pacat` workaround. When the laptop wakes up, the audio hardware fails to wake up with it (`dmesg` shows `PM: suspend exit` right before the failure).

### The Workaround
Because the hardware freezes when it goes to sleep, the workaround requires preventing the audio hardware from going idle, and preventing the laptop from suspending. **Both of the following steps must be applied together.**

**Keep the hardware awake:**
Run this silent stream in the background to stop the audio from ever going idle:
    
    pacat --playback --device=alsa_output.pci-0000_00_1f.3-platform-sof-essx8336.stereo-fallback /dev/zero

**Make the silent stream start automatically:** The `pacat` command above only lasts for the current session. To make the workaround survive reboots, add it to Xubuntu’s autostart so the silent stream launches after each login.

1. Open **Settings → Sessions and Startup → Application Autostart**.
2. Click **Add**.
3. Set **Name** to `Keep ES8336 awake` or any other indication.
4. Set **Command** to the same `pacat` command used above:

```bash
    pacat --playback --device=alsa_output.pci-0000_00_1f.3-platform-sof-essx8336.stereo-fallback /dev/zero

**Stop the laptop from sleeping:**
If the whole laptop suspends, it cuts power to the hardware and breaks the `pacat` fix. In Xubuntu, go to **Settings -> Power Manager**. On both the AC and Battery tabs:
*   Set **"When inactive for"** to **Never**.
*   Set **"When laptop lid is closed"** to **Lock Screen** (or **Do nothing**).

### Lessons Learned
*   Always test the lowest layer first (direct hardware) to rule out the software layers above it.
*   A failing `modinfo` command does not always mean a driver is missing; it might be built directly into the kernel.
*   "Dummy Output" usually means the driver crashed, not that the hardware is dead.
*   Power management (suspend/resume) is often the hidden trigger for hardware deadlocks.

---

**Transparency & Methodology Note:**
I used an AI assistant to help isolate the underlying hardware issue based on my terminal outputs, and to draft the structure of this README.

I executed all commands, read the live terminal logs, performed the physical hardware testing (reboots, audio playback, and state changes), and verified the final workaround. The AI provided the diagnostic direction; I provided the execution and physical verification.
