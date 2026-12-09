A projekt egy NIXIE órát szimulál, ESP32-S3-N16R8-as chip-el és 6db ST7789-170X320-as kijelzőkkel.2 kijelzési mód közül lehet választani.
---
1. különböző háttérképes és karakteres kijelzés,
---
3. Igazi NIXIE kijelzésü képek megjelenítése.
---
Az óra wifi kapcsolattal kérdezi le a pontos időt, korrigálható időzónával.

SD kártyáról tölti be a bemondandó idő fájlokat font karakterek és háttér képeket.

Az óra ébresztési funkcióval is rendelkezik 7db idő beállítással.

Megadható időnkénti bemondás.

Megadható csendes idő szak, amikor az idő bemondás inaktív lesz.

Az óra rendelkezik fény érzékeléssel **VEML7700**, ami ha kevesebb fény éri sötétebb lesz a kijelző, (éjszakai üzemmód).

Beállítható karakter méret, stílus, és szin. 

A készülék alkalmas lesz hang vezérlésre is, de ez még "nem aktív".

Wifi kapcsolatnál külső hőmérséklet, légnyomás, pára tartalom mérés. Belső mérés **AHT20+BMP280**.

Internet nélkül egy belső mérő eszköz méri az adatokat.

Háttér képes módban kiírja a wifi hálózat nevét, ip-címét, dátumot. egy egy kijelző alá.

---

**Mellékelve a KICAD Projekt, és szoftver. Visual Stusio Code-ba.**

---

**A nyák lapon a pozitív és negatív BLK-s kijelző kivan vezetékezve. Negativ-hoz a N-MOSFET-et "AO3400A" kell beültetni a másikat nem kell.**

---

**Pozitiv-hoz AO3401A kell a másik nem**

---

<img width="4000" height="2252" alt="20261206_160911" src="https://github.com/user-attachments/assets/c8841a52-b83c-4f38-8dbb-2b5595d34084" />

---

<img width="4000" height="2252" alt="20261209_190519" src="https://github.com/user-attachments/assets/e95b44c1-0584-489e-800f-9c5ab7e87a2f" />

---

<p align="center">
  <img width="100" height="188" alt="0" src="https://github.com/user-attachments/assets/e1223fae-8edd-411f-bc0b-ad7758cd9731" />
  <img width="100" height="188" alt="0" src="https://github.com/user-attachments/assets/0c8f49e1-566b-4bda-92ea-7d2c83335303" />
  <img width="100" height="188" alt="0" src="https://github.com/user-attachments/assets/45c6353a-34de-433f-b3c8-7599abd468b4" />
  <img width="100" height="188" alt="0" src="https://github.com/user-attachments/assets/efdffeab-4a1d-47ae-aa22-ff7d573167bf" />
  <img width="100" height="188" alt="0" src="https://github.com/user-attachments/assets/b9aa1bda-7be8-43b8-be31-1a4bd0c67176" />
  <img width="100" height="188" alt="0" src="https://github.com/user-attachments/assets/92edc6e0-a776-410b-b2ba-af652975a293" />
</p>

---

<img width="1918" height="978" alt="ESP_S3_TUBE_CLOK" src="https://github.com/user-attachments/assets/0025329f-a1cc-47a0-a30e-e592863227c9" />

---

<img width="1918" height="978" alt="ESP_S3_TUBE_CLOK_2" src="https://github.com/user-attachments/assets/d4459715-bf92-4f13-8b20-aa35886256d3" />

---

<img width="1918" height="978" alt="ESP_S3_TUBE_CLOK_1" src="https://github.com/user-attachments/assets/6929cfb6-60ef-4a38-b64b-a5cceddbdf0b" />

---

<img width="1920" height="1080" alt="ESP_S3_TUBE_CLOK_sch_01" src="https://github.com/user-attachments/assets/6e776ec1-faad-4f29-8ea6-c0d515f43c71" />

---






