# 🎮 EdgeTX — CRSF Trainer przez USB-VCP + Pełny Dupleks Telemetrii
> Język: **Polski** | [English](README.md)

> [!CAUTION]
> ### ⚠️ WYDANIE EKSPERYMENTALNE — UŻYWASZ NA WŁASNĄ ODPOWIEDZIALNOŚĆ
> **Ważne ostrzeżenie:**
> - Niniejsze kompilacje firmware powstały na bazie eksperymentalnego brancha EdgeTX PR **#7630** (`feat/crsf-trainer-over-usb-vcp`, commit `e5784ee5`) z dodanym autorskim patchem `telemetrySetMirrorCb` umożliwiającym zwrotne przesyłanie telemetrii przez USB.
> - **Oprogramowanie dla nowo dodanych modeli (Boxer, TX16S, TX12, TX12 MKII, Zorro) NIE BYŁO testowane na fizycznym sprzęcie ani w warunkach polowych.**
> - Przed użyciem z modelem koniecznie przetestuj działanie na biurku (bench test), obserwując zachowanie kanałów w Channel Monitor.
> - Zawsze wykonaj kopię zapasową karty MicroSD oraz obecnego firmware radia przed wgraniem nowego wsadu! Zdejmij śmigła z drona lub odłącz zasilanie silnika w aucie RC.
> - **Status wersji MT12 jest w trakcie weryfikacji:** użytkownik zgłosił, że po wgraniu pliku MT12 z tego repozytorium radio przestało reagować na przycisk Power. Nie traktuj tej kompilacji jako sprawdzonej i nie wgrywaj jej do czasu odzyskania radia oraz testów sprzętowych.

---

## 🚀 Przegląd i Kluczowe Korzyści

Oprogramowanie zamienia aparaturę RadioMaster w **dwukierunkowy transceiver CRSF przez USB-VCP**, wykorzystujący pojedynczy fabryczny kabel USB-C:

1. **Bezpośrednie sterowanie z PC (RX 100–250 Hz):**
   Komputer (aplikacja **RCSIM-GCS**) przesyła standardowe ramki CRSF (kanały 1–16) bezpośrednio po wirtualnym porcie szeregowym USB-C (VCP) do miksera EdgeTX i modułu nadawczego.
2. **Pełny dupleks telemetrii (TX powrotny do PC):**
   Pakiety telemetrii wysyłane z pojazdu RC (napięcie baterii, prąd, zużycie mAh, Link Statistics, RSSI, jakość łącza LQ, współrzędne GPS, prędkość oraz przeciążenia z IMU) są natychmiast lustrzanie przesyłane kablem USB-C z powrotem do komputera!
3. **Zero dodatkowego sprzętu na biurku (Zero Dongles):**
   Nie potrzebujesz zewnętrznych modułów Nomad, przejściówek FTDI, mostków Arduino/RP2350 ani kabli audio DSC Jack 3.5mm. Pojedynczy przewód USB-C łączy stację symulatora bezpośrednio z aparaturą!
4. **Sprzętowy Force Feedback (FFB) i Wskaźniki Kokpitu:**
   Telemetria wpadająca do RCSIM-GCS w czasie rzeczywistym napędza wskaźniki na ekranie (prędkościomierz, stan zasilania, jakość sygnału) oraz fizyczne wibracje i utratę przyczepności na silniku kierownicy Force Feedback.

---

## 📦 Obsługiwane Radia i Pliki Binarne

| Plik | Model Aparatury | Status Testów | Uwagi |
|---|---|---|---|
| [`EdgeTX_v2.10_MT12_CRSF_VCP_FullDuplex.bin`](./EdgeTX_v2.10_MT12_CRSF_VCP_FullDuplex.bin) | **RadioMaster MT12** | ⚠️ W trakcie weryfikacji — zgłoszono brak reakcji na Power po flashowaniu | Nie wgrywać do czasu odzyskania i testów sprzętowych |
| [`EdgeTX_v2.10_Pocket_CRSF_VCP_FullDuplex.bin`](./EdgeTX_v2.10_Pocket_CRSF_VCP_FullDuplex.bin) | **RadioMaster Pocket** | Przetestowane (OK) | Zoptymalizowane pod 512KB Flash |
| [`EdgeTX_v2.10_Boxer_CRSF_VCP_FullDuplex.bin`](./EdgeTX_v2.10_Boxer_CRSF_VCP_FullDuplex.bin) | **RadioMaster Boxer** | ⚠️ Eksperymentalne (Nietestowane) | Pełny Flash (F407xG) |
| [`EdgeTX_v2.10_TX16S_CRSF_VCP_FullDuplex.bin`](./EdgeTX_v2.10_TX16S_CRSF_VCP_FullDuplex.bin) | **RadioMaster TX16S / TX16S MKII** | ⚠️ Eksperymentalne (Nietestowane) | Ekran kolorowy (2MB Flash) |
| [`EdgeTX_v2.10_TX12MK2_CRSF_VCP_FullDuplex.bin`](./EdgeTX_v2.10_TX12MK2_CRSF_VCP_FullDuplex.bin) | **RadioMaster TX12 MKII** | ⚠️ Eksperymentalne (Nietestowane) | Zoptymalizowane pod 512KB Flash |
| [`EdgeTX_v2.10_TX12_CRSF_VCP_FullDuplex.bin`](./EdgeTX_v2.10_TX12_CRSF_VCP_FullDuplex.bin) | **RadioMaster TX12 (V1)** | ⚠️ Eksperymentalne (Nietestowane) | Zoptymalizowane pod 512KB Flash |
| [`EdgeTX_v2.10_Zorro_CRSF_VCP_FullDuplex.bin`](./EdgeTX_v2.10_Zorro_CRSF_VCP_FullDuplex.bin) | **RadioMaster Zorro** | ⚠️ Eksperymentalne (Nietestowane) | Zoptymalizowane pod 512KB Flash |

**Integralność binarki MT12:** 541 408 bajtów; SHA-256 `7965ed897f933155779f7b0c7102239868076e05ca0e65b5e51da39e4c0f4964`. Użytkownik zgłosił brak reakcji radia na Power po wgraniu tego pliku przez **Write Firmware**. Zgłoszenie nie dowodzi, że przyczyną jest binarka, ale tej kompilacji nie uznajemy już za zweryfikowaną. Nie używaj jej, dopóki radio nie zostanie odzyskane, a plik niezależnie przetestowany na tej samej rewizji sprzętowej MT12.

### Dodatkowe Narzędzia
- [`crsf_vcp_duplex_test.py`](./crsf_vcp_duplex_test.py) — Skrypt testowy weryfikacji dwukierunkowej (nadawanie 100 Hz + dekodowanie telemetrii).
- [`crsf_vcp_test.py`](./crsf_vcp_test.py) — Prosty skrypt testowy tylko dla kanałów (simplex).
- [`legacy_v1_simplex/`](./legacy_v1_simplex/) — Wsady bazowe PR #7630 (tylko sterowanie, brak odbicia telemetrii).
- [`README.md`](./README.md) — Dokumentacja w języku angielskim (English Documentation).
