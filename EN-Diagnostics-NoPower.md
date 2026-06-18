# Diagnostics: No Power

This page describes the checks to perform when the party box does not start or shows no signs of activity.

---

## Symptoms

The most common symptoms are:

- no LEDs turn on  
- no audio output  
- ESP32 is not visible over Bluetooth  
- amplifier appears unpowered  
- no reaction after connecting power  

---

## Step 1: Check USB-C power source

Verify that:

- the USB-C cable is properly connected  
- the power supply is working  
- the power source supports USB-C Power Delivery  
- the USB-C connector is not damaged  

If possible, test with another cable or power supply.

---

## Step 2: Check USB-C PD Trigger module

The USB-C PD Trigger module must negotiate the correct voltage with the power source.

Check:

- no visible physical damage  
- no burn smell  
- expected output voltage is present (multimeter)  

If no output voltage is present, the module may be faulty.

---

## Step 3: Check the amplifier

The WONDOM JAB5 amplifier receives the main power supply directly.

Verify:

- power connectors  
- terminal blocks  
- possible fuses  
- no visible component damage  

Measure input voltage to confirm proper power delivery to the module.

---

## Step 4: Check the ESP32

If the amplifier is powered but the system remains inactive:

- verify that the ESP32 receives power  
- check connections between ESP32 and amplifier  
- confirm that the ESP32 power LED is on  

If needed, connect the ESP32 to a computer to verify detection.

---

## Step 5: Check wiring

Visually inspect:

- power wires  
- connectors  
- solder joints  
- terminal blocks  

Look for:

- disconnected wires  
- broken cables  
- cold solder joints  
- short circuits  

---

## Most common causes

| Cause | Likelihood |
|------|------------|
| Faulty USB-C power supply | High |
| Defective USB-C cable | High |
| Faulty PD trigger module | Medium |
| Loose connector | Medium |
| ESP32 not powered | Medium |
| Wiring error or short circuit | Low |

---

## If the issue persists

If all previous steps have been checked:

1. Disconnect all non-essential peripherals  
2. Power only the amplifier and ESP32  
3. Check voltages at each stage of the power chain  
4. Consult other diagnostic pages  

In most cases, the issue comes from the power supply, USB-C cable, or a loose connection.