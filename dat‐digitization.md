# DAT Tape Playback and Capture via RME Fireface

## Purpose

This procedure describes how to connect a DAT (Digital Audio Tape) deck to an RME Fireface audio interface and capture the digital audio in WaveLab while preserving the original digital signal path.

## Equipment Required

- DAT deck (Sony, TASCAM, Panasonic, etc.)
- RME Fireface interface
- AES/EBU digital audio cable (XLR-to-XLR)
- Computer with:
  - RME Fireface USB Settings utility
  - Steinberg WaveLab
- DAT tape

## Before You Begin

1. Place the DAT deck on a stable surface or rolling cart.
2. Connect power and verify that the deck powers on normally.
3. Confirm that the transport functions (Play, Stop, and Rewind) are working.
4. Insert the DAT tape.

---

## Hardware Connections

### Connect DAT Digital Output to Fireface

Use an AES/EBU XLR cable to connect:

**DAT Deck AES/EBU Digital Output**  
→  
**RME Fireface AES Input**

### Audio Lab Note

In the audio lab, the Fireface AES input is normally connected to the **Black Lion Audio Sparrow Mk2** for digital clocking.

To use the DAT deck:

1. Disconnect the Sparrow Mk2 AES connection from the Fireface.
2. Connect the DAT deck AES output directly to the Fireface AES input.

When finished, reconnect the Sparrow Mk2 to restore the standard lab configuration.

---

## Configure Fireface Clock Source

DAT playback requires the Fireface to lock to the clock embedded in the DAT signal.

1. Open **Fireface USB Settings**.
2. Locate the **Clock Source** setting.
3. Change the clock source from:

   **Internal**

   to

   **AES**

4. Verify that the Fireface reports a valid lock or sync condition on the AES input.

### Why This Matters

The DAT deck is the source device and provides the digital clock. If the Fireface remains set to Internal clock, audio may contain clicks, dropouts, or may not pass correctly.

---

## Determine Recording Settings

Before creating a recording file in WaveLab:

### Bit Depth

DAT recordings are typically:

- 16-bit

Use 16-bit recording unless there is evidence that the source was recorded differently.

### Sample Rate

Check the DAT deck display to determine the tape sample rate.

Common DAT rates are:

- 44.1 kHz
- 48 kHz

Set the WaveLab recording project to match the sample rate shown on the DAT deck.

---

## Verify Signal in WaveLab

1. Launch WaveLab.
2. Create a new audio recording session.
3. Select the Fireface as the audio device.
4. Enable input monitoring.
5. Press **Play** on the DAT deck.

You should hear the tape playback and see signal activity on the input meters.

If audio is not present:

- Verify the AES cable connection.
- Verify the Fireface clock source is set to AES.
- Confirm that the DAT deck is playing.
- Confirm that the correct Fireface input is selected in WaveLab.

---

## Capture Procedure

### Start at the Physical Beginning of the Tape

Do not rely solely on DAT program numbers (PNO, Program Number, or Track Number) to determine whether you are at the beginning of the tape.

Program markers are optional and are not always written correctly.

Recommended procedure:

1. Press **Stop**.
2. Fully rewind the tape.
3. Allow the deck to rewind to the physical beginning of the tape.

This ensures that capture begins at the actual start of the recording.

---

### Record the Tape

1. Begin recording in WaveLab.
2. Start playback on the DAT deck.
3. Allow the tape to play continuously.

#### Recommended Practice

Capture the entire tape in a single pass rather than attempting to capture individual tracks.

This preserves:

- Original program order
- Timing between segments
- Any undocumented content between program markers

---

### End of Tape

1. Allow playback to continue until the tape reaches the true end.
2. Stop recording in WaveLab.
3. Save the captured file according to local file-naming conventions.
4. Verify playback of the captured file before returning the tape or clearing the equipment.

---

## Troubleshooting

| Problem | Possible Cause | Solution |
|----------|----------|----------|
| No audio in WaveLab | AES cable disconnected or wrong input selected | Verify Fireface AES input connection |
| No lock/sync indication | Fireface not clocking from DAT | Set Clock Source to AES |
| Clicks, pops, or digital artifacts | Clock mismatch | Confirm Fireface clock source is AES |
| Audio meters inactive | DAT not playing or blank tape | Confirm playback and tape content |
| Tape appears to start late | Program numbers are not aligned with actual tape start | Fully rewind and capture from the beginning |

---

## Post-Capture

1. Return the Fireface clock source to **Internal** (or the lab's standard configuration).
2. Reconnect the **Black Lion Audio Sparrow Mk2** if it was disconnected.
3. Remove the DAT tape.
4. Power down and store the DAT deck when finished.
