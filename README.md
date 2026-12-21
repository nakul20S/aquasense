# AquaSense: Offline-First Pond Monitoring and Aeration Control

> An aquaculture prototype from Sri Sairam Engineering College that measures pond conditions and is designed to control aeration locally, even when internet access drops.

**PALS innoWAH! 2025–26 Grand Finalist** · IIT Madras · 28 March 2026

## Why we built it

Fish and shrimp farmers need to know when dissolved oxygen is falling. Manual sampling can miss a drop, while running aerators continuously uses electricity even when the pond has enough oxygen. AquaSense uses local readings to decide when aeration is needed, rather than relying on a fixed schedule or a cloud connection.

## Field prototype

![AquaSense hardware prototype](public/assets/prototype.png)

The project design uses an ESP32 controller, pond probes, and relay outputs. The probes track dissolved oxygen (DO), pH, temperature, salinity, and oxidation-reduction potential (ORP). When oxygen falls below the configured threshold, the controller is designed to switch on aeration locally. The design uses **RS-485/Modbus** between field devices and **Wi-Fi/MQTT** for remote monitoring and sync when connectivity is available.

```text
Pond probes → ESP32 local control → relay → aerator
                     └─ RS-485/Modbus → hub → Wi-Fi/MQTT when connected
```

Sri Sairam Engineering College reports a **one-month field trial** of the initial monitoring prototype at the **ICAR-CIBA Muttukadu Experimental Station**. The trial compared sensor readings with reference instruments and established testing methods. It did not establish how much energy or feed the system saves. [College field-trial account](https://sairam.edu.in/sustainability-impact-ratings/sdg-14.php)

## What this repository contains

This repository contains the **public dashboard demo**, not the full offline controller firmware. The [demo ESP32 sketch](AquaSense_ESP32/AquaSense_ESP32.ino) generates sample DO, pH and temperature readings and sends them to Firebase Realtime Database. The [React dashboard](src/pages/CustomerDashboard.jsx) displays those readings and recent trends. The checked-in sketch does not read pond sensors or control an aerator.

| Part | Where to look |
| --- | --- |
| Web app and showcase | [`src/`](src/) |
| Firebase demo connection | [`src/firebase.js`](src/firebase.js) |
| Sample-data sender | [`AquaSense_ESP32/`](AquaSense_ESP32/) |
| Prototype and workflow images | [`public/assets/`](public/assets/) |

### Run the dashboard locally

With Node.js and npm installed:

```sh
git clone https://github.com/nakul20S/aquasense.git
cd aquasense
npm ci
npm run dev
```

Open the URL printed by Vite. Live chart updates require a reachable Firebase backend with incoming demo readings; starting the dashboard alone does not generate readings. [Hosted dashboard link](https://aquasense-blond.vercel.app)

## PALS innoWAH! 2025–26

- **31 January 2026:** Presented at the Chennai Cluster Finals, hosted by Rajalakshmi Institute of Technology, and qualified for the Grand Finale. [Cluster Finals announcement](https://www.linkedin.com/posts/palspgm_innowah-clusterfinals-bytesandbolts-activity-7423405554351415297-8vQ3) · [Team update](https://www.linkedin.com/posts/dhanush2716_pals-innowah-engineering-activity-7440307661012885504-UWiF)
- **28 March 2026:** Presented at the Grand Finale at IIT Madras as one of 64 finalist teams. [Event details](https://www.linkedin.com/posts/palspgm_innowah-2025-26-finals-and-exhibition-activity-7441896444430790658-GSgl) · [Finale recap](https://www.linkedin.com/posts/palspgm_innovation-engineering-studentinnovation-activity-7443963243808616448-3v2V)

## Next steps

Extend multi-pond validation, test local control through connectivity loss, and measure energy use before making savings claims. Multi-pond automation and on-device predictive features are not part of the public demo.

## Team

Team AquaSense, Sri Sairam Engineering College. Repository maintained by Nakul S. Thanks to Dr. Porselvi T for guiding the innoWAH! team.
