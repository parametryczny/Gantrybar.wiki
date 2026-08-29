# Szczegóły i kamera

## Widok Szczegóły

Otwórz **Szczegóły** drukarki: klik w **ikonę wykresu** na karcie albo menu `⋯` → **Szczegóły**.
Zobaczysz w jednym miejscu:

- **wykres temperatur w czasie** (dysza / stół / komora),
- temperatury z **wartościami zadanymi**,
- **wentylatory**: części, aux, komory (w %),
- **poziom prędkości** (Cichy / Standard / Sport / Wariat) i **średnicę dyszy**,
- moduły **AMS / AMS HT / CFS / MMU / EXT** ze slotami,
- postęp, warstwy, ETA.

Nie każdy model raportuje każde pole (np. wentylatory aux/komory albo prędkość), więc część kafli może
się nie pokazać, jeśli drukarka ich nie zgłasza.

## Kamera na żywo

W Szczegółach jest przycisk **Kamera na żywo** (jest też w menu karty). Obsługa zależy od typu:

### Bambu

- Strumień **RTSPS** z portu **322** (`rtsps://…/streaming/live/1`).
- **Wymagane:** włącz na drukarce **„LAN Mode Live View"**. Bez tego obraz nie przyjdzie.
- **Linux:** potrzebny `ffmpeg` (dekoder H.264). Jeśli go brak, aplikacja to napisze
  (`sudo apt install ffmpeg`).
- Obraz działa nawet przy połączeniu drukarki z chmurą, bo strumień idzie po sieci lokalnej.

### Klipper / Moonraker

- Podgląd **MJPEG** pobierany z `/server/webcams/list` (fallback `/webcam/?action=stream`).
- Nie wymaga `ffmpeg`.

### Prusa / Snapmaker

- Podgląd w aplikacji nie jest wspierany na tych modelach; użyj interfejsu web drukarki.

Jeśli obraz jest czarny albo się nie pojawia, zajrzyj do **[[Rozwiązywanie problemów]]**.
