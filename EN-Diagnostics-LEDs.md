# Diagnostics: LED Issues

This page describes the checks to perform when the LEDs do not turn on, remain stuck on a single color, or no longer respond correctly to commands.

---

## Symptoms

The most common symptoms are:

- no LEDs light up  
- LEDs remain off after startup  
- LEDs are stuck on a single color  
- animations do not work  
- LEDs do not react to music  
- only part of the LED strip works while others remain off  

---

## Step 1: Check LED power supply

WS2812B LEDs require:

- a stable power supply  
- a common ground with the ESP32  
- a functional DATA connection  

Verify:

- correct supply voltage is present  
- VCC wiring  
- GND wiring  

Missing power prevents LEDs from working entirely.

---

## Step 2: Check DATA connection

The LED strip uses only three connections:

- VCC  
- GND  
- DATA  

Check:

- DATA wire is properly connected  
- correct ESP32 GPIO pin is used  
- no broken solder joints  

A broken DATA line prevents all communication with the LEDs.

---

## Step 3: Check strip direction

WS2812B LEDs have a defined data direction.

Verify:

- DATA IN is connected to the ESP32  
- DATA OUT is oriented toward the rest of the strip  

Reversed wiring prevents the strip from working.

---

## Step 4: Check mobile application

Test multiple commands:

- color change  
- brightness adjustment  
- animation switching  

If some commands work but others do not, the issue is likely software-related rather than hardware-related.

---

## Step 5: Check music-reactive modes

Music-reactive animations rely on audio analysis performed by the ESP32.

If:

- static colors work  
- basic animations work  
- but music-reactive modes do not respond  

then the issue may be related to:

- STFT analysis  
- detection thresholds  
- missing or inactive audio stream  

Try testing with louder or more dynamic music.

---

## Step 6: Check brightness settings

A very low brightness level can make LEDs appear off.

Verify:

- brightness level in the application  
- active animation settings  

---

## Step 7: Test individual LEDs

If only part of the strip works:

- inspect the LED strip  
- look for damaged LEDs  
- check intermediate solder joints  

On WS2812B strips, a single faulty LED can block data propagation to subsequent LEDs.

---

## Most common causes

| Cause | Likelihood |
|------|------------|
| Missing power supply | High |
| Disconnected DATA wire | High |
| Reversed LED strip direction | High |
| Brightness too low | Medium |
| Incorrect animation settings | Medium |
| Faulty LED on strip | Medium |
| Software issue | Low |

---

## Quick troubleshooting

1. Check LED power supply  
2. Check VCC, GND, and DATA connections  
3. Verify strip direction  
4. Test a static color from the app  
5. Test a simple animation  
6. Test music-reactive mode  
7. Inspect the LED strip physically  

This procedure covers most LED-related issues encountered on the prototype.