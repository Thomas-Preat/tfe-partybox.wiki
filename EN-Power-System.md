# Power Management

The system power supply is based on USB-C Power Delivery (USB-C PD).

This approach allows the use of modern and widely available power sources while maintaining a high level of modularity.

---

## Selected Architecture

The prototype uses a USB-C PD Trigger module that automatically negotiates a 15 V output with a compatible power supply.

This voltage is directly used to power the WONDOM JAB5 amplifier.

The ESP32 is powered from the 5 V output provided by the amplifier module.

---

## Compatible Power Sources

The system can be powered by:

- a USB-C Power Delivery wall charger  
- a USB-C Power Delivery compatible power bank  
- any USB-C PD source capable of providing the negotiated voltage  

No internal battery is integrated into the prototype.

This design choice reduces:

- system cost  
- electronic complexity  
- safety constraints related to lithium battery management  

---

## Advantages of This Approach

- use of a widely adopted standard  
- easy replacement of the power source  
- reduced number of components  
- simplified maintenance  
- compatibility with both mains-powered and portable operation (via power banks)  

---

## Limitations

- requires a compatible USB-C Power Delivery source  
- portable usage depends on an external battery bank  
- maximum power is limited by the external supply capabilities  

---

## Main Components

| Component | Role |
|----------|------|
| USB-C PD Trigger module | Voltage negotiation |
| USB-C PD charger or power bank | Power source |
| WONDOM JAB5 | Audio amplification and power distribution |
| ESP32 | System control |

---

## Repair and Replacement

Since repairability is a core objective of the project, power-related components can be replaced independently:

- USB-C PD Trigger module
- USB-C cable
- power supply (charger or power bank)
- USB-C PD power bank

No software modification is required when replacing these components.