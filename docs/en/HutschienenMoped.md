# DINRailMoped

## 🎧 Podcast

- [DINRailMoped XL: ISOBUS ECU Development](https://podcasters.spotify.com/pod/show/ms-muc-lama/episodes/Hutschienenmoped-XL-ISOBUS-ECU-Entwicklung-e368hdg)]

## 📂 Repository & Resources

The source code and hardware files are located in the GitHub repository:
[📂 GitHub: DINRailMoped](https://github.com/Meisterschulen-am-Ostbahnhof-Munchen/ISOBUS_Hardware/tree/master/Hutschienenmoped)]

---

## ⚡ Connection & Pinout

The DIN rail moped features fused outputs and flexible connection options.

- **Fuse Protection:** The individual outputs are protected by MOSFETs (see datasheet).
- **Power Supply:** The power supply requires an external fuse for line protection.

### Pin Assignment

![Übersicht Pinbelegung](https://github.com/Meisterschulen-am-Ostbahnhof-Munchen/Install-ISOBUS-Environment-docs/raw/main/images/Uebersicht2.jpeg)

---

## ⚙️ Configuration (4-pin vs. 6-pin)

The device can be operated in different ways depending on the application.

### Operation with a 4-pin cable

For operation with a 4-pin cable, **two jumpers** must be installed.

| View | Description |
| :--- | :--- |
| ![Brücken Ansicht 1](https://user-images.githubusercontent.com/69573151/131333242-37b01669-0a5e-4522-ae8c-900cef21592d.png) | **Position of the jumpers** <br>Detailed view of the slots. |
| ![Brücken Ansicht 2](https://user-images.githubusercontent.com/69573151/131331910-578d9168-a6c1-4cf7-9bb2-5b77f2ccbbf9.png) | **Schematic representation** <br>Visualization of the jumper connection. |

---

## 📸 Gallery & Mounting

The housing is designed for various mounting scenarios.

### 🔌 Hardware Views

| View | Description |
| :--- | :--- |
| ![PCB Ansicht](https://user-images.githubusercontent.com/69573151/130034499-ade4596b-8bae-4b48-abe8-2d4ee707ee7e.jpeg) | **PCB (Populated)**<br>View of the components. |
| ![Gehäuse offen](https://user-images.githubusercontent.com/69573151/131330184-93827d18-490c-441f-bc93-b73dbf996116.jpg) | **Case Open**<br>Interior View. |
| ![Gehäuse geschlossen](https://user-images.githubusercontent.com/69573151/131330185-a5d692ec-0d46-441e-a151-64e2bf59f1b0.jpg) | **Case Closed**<br>Front View. |

### Mounting Options

| DIN Rail | Wall Mount |
| :--- | :--- |
| ![Tragschienenmontage](https://user-images.githubusercontent.com/69573151/131330181-5c6e684e-a757-45c4-ad04-8df08671e7e3.jpg) | ![Wandmontage 1](https://user-images.githubusercontent.com/69573151/131330182-306f53df-81f9-43d6-97c5-6507573636bf.jpg)<br><br>![Wandmontage 2](https://user-images.githubusercontent.com/69573151/131330183-92ab4422-f9f1-42fa-8dcd-2d5a47942687.jpg) |

--

### 🌐 Related topic subpages on ms-muc-docs.de

- [🌐 PCB design & assembly on ms-muc-docs.de](https://www.ms-muc-docs.de/elektrotechnik/leiterplatten/bestückung/)
- [🌐 Fuses and line protection at ms-muc-docs.de](https://www.ms-muc-docs.de/elektrotechnik/elektrik/leitungen/sicherungen-und-leitungsschutz)
