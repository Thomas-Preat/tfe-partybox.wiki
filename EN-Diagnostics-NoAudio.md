# Diagnostics: No Sound

This page describes the checks to perform when the party box powers on correctly but no sound is emitted from the speakers.

---

## Symptoms

The most common symptoms are:

- the party box starts normally  
- LEDs are working  
- the mobile application connects successfully  
- music appears to be playing on the smartphone  
- no audio comes from the speakers  

---

## Step 1: Check Bluetooth audio connection

Make sure the smartphone is connected to the Bluetooth audio device.

Verify:

- A2DP connection is active  
- music is actually playing  
- the correct output device is selected (party box)  

If needed, test with another audio application.

---

## Step 2: Check volume levels

Check:

- smartphone volume  
- volume set in the mobile application  
- DSP gain settings  

A zero volume or very low gain can give the impression that the system is not working.

---

## Step 3: Check audio reception on the ESP32

If music-reactive LEDs are working:

- audio is likely correctly received by the ESP32  
- Bluetooth A2DP is functioning properly  

If music-reactive LEDs remain inactive during playback, the issue may be at the Bluetooth reception stage.

---

## Step 4: Check I2S link

Audio is transmitted digitally between the ESP32 and the WONDOM JAB5 via I2S.

Verify:

- I2S wiring  
- solder joints  
- connectors  
- loose or disconnected wires  

A broken I2S link completely prevents audio output.

---

## Step 5: Check the amplifier

Check:

- WONDOM JAB5 is properly powered  
- no visible physical damage  
- no burn smell  

If the amplifier is not correctly powered, no audio will be produced.

---

## Step 6: Check speakers

Inspect:

- speaker connectors  
- cables  
- solder joints  

Also verify:

- no disconnected wires  
- no damaged speaker units  

Testing with another compatible speaker can help isolate the issue.

---

## Step 7: Check DSP configuration

If the amplifier is powered and audio is correctly received:

- verify DSP settings  
- ensure gain is not set to zero  
- ensure no filter is fully cutting the output  

Incorrect DSP configuration can fully block audio output.

---

## Most common causes

| Cause | Likelihood |
|------|------------|
| Volume set to zero | High |
| Incorrect Bluetooth audio connection | High |
| Disconnected speaker wire | High |
| Broken I2S connection | Medium |
| Amplifier not powered | Medium |
| Wrong DSP configuration | Medium |
| Faulty speaker | Low |

---

## Quick troubleshooting

To quickly isolate the issue:

1. Verify that music is playing on the smartphone  
2. Check volume levels  
3. Check if LEDs react to music  
4. Check I2S connections  
5. Check speaker wiring  
6. Check power supply to the WONDOM JAB5  

This procedure usually identifies most audio issues in the prototype.