# paxcounter-firmware

Hotový firmware pro sondu Paxcounter (LILYGO LoRa32 T3 V1.6.1). Deska si nové verze stahuje sama přes Wi-Fi.

- `manifest.json`: aktuální verze, otisk souboru SHA-256 a podpis ECDSA P-256. Deska přijme jen firmware s platným podpisem.
- `firmware/`: vydané verze. Neobsahují žádná hesla ani adresy, ty jsou uložené jen v desce.

Upraveno z [ESP32-Paxcounter](https://github.com/cyberman54/ESP32-Paxcounter).
