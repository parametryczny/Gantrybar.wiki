# Dodawanie drukarek

Gantry obsługuje **Bambu Lab, Klipper/Moonraker, Prusa (PrusaLink) i Snapmaker**. Wszystkie drukarki
muszą być w tej samej sieci lokalnej co komputer, z włączonym dostępem LAN.

## Skanowanie sieci

W oknie dodawania kliknij **Skanuj**. Gantry szuka drukarek w sieci (SSDP + skan podsieci) i pokazuje
je na liście **Wykryte**. Jeśli drukarka się nie pojawia, dodaj ją ręcznie po adresie IP.

## Bambu Lab

Potrzebujesz **numeru seryjnego** i **kodu dostępu (Access Code / PIN)**.

- **Gdzie znaleźć kod:** na ekranie drukarki, w ustawieniach sieci/LAN (Access Code). Włącz też tryb
  **LAN** na drukarce.
1. Wybierz urządzenie z listy **Wykryte** (albo zaimportuj z Bambu Studio, wtedy Gantry dopasuje
   wykryte drukarki do kodów zapisanych w lokalnej konfiguracji Studio).
2. Wpisz **kod dostępu** i kliknij **Dodaj**.
- Połączenie: MQTT po TLS (port 8883). Certyfikat jest **przypinany po pierwszym zaufanym połączeniu**.

## Klipper / Moonraker

Wystarczy **adres IP** drukarki (Moonraker, domyślnie port 7125).

1. Dodaj ręcznie, podaj host (IP).
2. **Klucz API** jest opcjonalny; podaj go tylko, jeśli Moonraker wymaga autoryzacji. Trafia do
   bezpiecznego magazynu sekretów, nie do zwykłej konfiguracji.
- Happy Hare (MMU) i Creality CFS są wykrywane automatycznie.

## Prusa (PrusaLink)

- Podaj host (IP, port 80) i **klucz API PrusaLink**.

## Snapmaker

- Podaj host (IP, domyślnie port 8080). Autoryzacja tokenem załatwiana jest przez aplikację.

## Edycja i usuwanie

Menu `⋯` na karcie drukarki → **Edytuj** lub **Usuń**. Przy usunięciu kod dostępu również znika z
magazynu sekretów.

## Kolejność kart

Karty przestawisz **przeciągnij i upuść** (uchwyt na karcie). Kolejność jest zapamiętywana.

Zobacz też: **[[Rozwiązywanie problemów]]** (co zrobić, gdy skan nic nie znajduje albo kod jest
odrzucany).
