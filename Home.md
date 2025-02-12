# Pool Monitoring Setup with Raspberry Pi

This guide provides information on the components needed for a DIY pH, ORP, and temperature monitoring system using a Raspberry Pi (3, 4, or 5).

---

## 1. Raspberry Pi 3, 4, or 5

If you already have a Raspberry Pi, you can use it. Otherwise, here's a link to the Raspberry Pi 5:

**Product Link:**  
[Raspberry Pi 5 - 8 GB RAM](https://www.adafruit.com/product/5813)

<img src="https://cdn-shop.adafruit.com/970x728/5813-01.jpg" alt="Raspberry Pi" width="25%"/>

---

## 2. Carrier Board (I³ Interlink)

This carrier board connects to the Raspberry Pi and provides an easy interface for the Atlas Scientific sensors.

**Carrier Board Link:**  
[I³ Interlink - Electrical Isolation from Atlas Scientific](https://atlas-scientific.com/electrical-isolation/i3-interlink/)

<img src="https://atlas-scientific.com/files/i3-interlink-01.jpg" alt="I³ Interlink Carrier Board" width="25%"/>

---

## 3. pH Monitoring

### 3.1 pH Circuit

Use the Atlas Scientific EZO-pH circuit to interface your pH sensor with the Raspberry Pi through the carrier board.

**pH Circuit Link:**  
[EZO-pH Circuit from Atlas Scientific](https://atlas-scientific.com/embedded-solutions/ezo-ph-circuit/)

<img src="https://atlas-scientific.com/files/EZO-pH-Circuit-01-1.jpg" alt="EZO-pH Circuit" width="25%"/>

### 3.2 pH Sensor

A cost-effective alternative pH sensor from Amazon (requires a cable adapters #6).

**pH Sensor Link:**  
[Amazon pH Probe](https://amzn.to/4hUZUFb)

<img src="https://m.media-amazon.com/images/I/618Ge8sWBbL._SL1500_.jpg" alt="Amazon pH Probe" width="25%"/>

---

## 4. ORP Monitoring

### 4.1 ORP Circuit

Use the Atlas Scientific EZO-ORP circuit to read oxidation-reduction potential (chlorine/bromine levels).

**ORP Circuit Link:**  
[EZO-ORP Circuit from Atlas Scientific](https://atlas-scientific.com/embedded-solutions/ezo-orp-circuit/)

<img src="https://atlas-scientific.com/files/EZO-ORP-Circuit-01-1.jpg" alt="EZO-ORP Circuit" width="25%"/>

### 4.2 ORP Sensor

A cost-effective chlorine/bromine (ORP) sensor from Amazon (requires a cable adapters #6).

**ORP Sensor Link:**  
[Amazon ORP Probe](https://amzn.to/4gDIRXj)
<img src="https://m.media-amazon.com/images/I/619PQpJXESL._SL1500_.jpg" alt="EZO-ORP Circuit" width="25%"/>

---

## 5. Temperature Monitoring

Atlas Scientific micro PT-1000 temperature kit, which includes the necessary circuit and sensor.

**Temperature Kit Link:**  
[Micro PT-1000 Temperature Kit from Atlas Scientific](https://atlas-scientific.com/kits/mirco-pt-1000-temperature-kit/)

<img src="https://atlas-scientific.com/files/Micro-RTD-Temp-Kit-01.jpg" alt="Micro PT-1000 Temperature Kit" width="25%"/>

---

## 6. SMA to BNC Cable Adapters

Used to connect certain probes/adapters if needed.

**Adapter Link:**  
[SMA to BNC Adapters on Amazon](https://amzn.to/4hvOtUT)

<img src="https://m.media-amazon.com/images/I/716YEp9oDxL._AC_SL1500_.jpg" alt="SMA to BNC Adapter" width="25%"/>

---

## Notes & Tips

- **Power Supply & Enclosure:** Ensure your Raspberry Pi and circuits are safely enclosed and powered.
- **Cable Management:** Keep sensor cables away from high-current wires to avoid interference.
- **Calibration:** pH and ORP probes need regular calibration. Follow the manufacturer’s instructions.
- **Temperature Compensation:** pH and ORP readings can be temperature-dependent, so ensure the temperature sensor is working and accounted for in the software.

---

## Contributing

If you have improvements, wiring diagrams, code snippets, or other useful contributions, feel free to submit a pull request!

---

### End of Wiki