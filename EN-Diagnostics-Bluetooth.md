# Diagnostics: Bluetooth Issues

This page describes the checks to perform when the party box does not appear in the Bluetooth device list or when a Bluetooth connection cannot be established.

---

## Symptoms

The most common symptoms are:

- the party box is powered but does not appear in the Bluetooth device list  
- connection attempts fail systematically  
- connection is unstable  
- the mobile application does not detect the ESP32  
- audio streaming does not work  

---

## Step 1: Verify system startup

First ensure that:

- the power supply is working correctly  
- the ESP32 is powered  
- LEDs or other indicators are active  

If the party box does not start at all, refer to:

- **No Power**

---

## Step 2: Check Bluetooth range

Bluetooth has a limited range.

Try:

- moving the smartphone closer to the party box  
- removing major obstacles  
- reducing nearby sources of interference  

---

## Step 3: Restart devices

Restart:

- the party box  
- the smartphone  
- the mobile application (if used)  

Many connection issues are resolved by a simple restart.

---

## Step 4: Check existing pairing

If the device was previously paired:

1. Remove the existing pairing on the smartphone  
2. Restart Bluetooth scanning  
3. Try connecting again  

A previous pairing state can sometimes prevent a proper reconnection.

---

## Step 5: Check Bluetooth audio (A2DP)

If the device appears but no audio can be played:

- verify that the correct audio output is selected  
- ensure playback is routed to the party box  
- test with another audio application  

---

## Step 6: Check BLE connection

The mobile application uses Bluetooth Low Energy (BLE).

If the application does not detect the device:

- ensure Bluetooth is enabled  
- verify app permissions (Bluetooth access)  
- restart device scanning  

On some operating systems, location permissions may also be required for BLE scanning.

---

## Step 7: Check system load

In some cases, the ESP32 may be heavily loaded:

- Bluetooth audio streaming (A2DP)  
- STFT computation  
- complex LED animations  
- simultaneous BLE communication  

Depending on the smartphone and traffic load, this may cause temporary instability or connection issues.

A system restart usually restores normal behavior.

---

## Most common causes

| Cause | Likelihood |
|------|------------|
| Bluetooth disabled on smartphone | High |
| Corrupted pairing state | High |
| Excessive distance | Medium |
| Missing BLE permissions | Medium |
| ESP32 not properly started | Medium |
| High system load | Low |
| Hardware failure (ESP32) | Low |

---

## Quick troubleshooting

1. Ensure the party box is powered  
2. Ensure Bluetooth is enabled on the smartphone  
3. Remove existing pairings  
4. Restart the party box  
5. Restart Bluetooth scanning  
6. Check app permissions  

This procedure usually resolves most Bluetooth issues encountered on the prototype.