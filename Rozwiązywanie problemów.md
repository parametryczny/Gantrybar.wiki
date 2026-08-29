# Rozwiązywanie problemów (FAQ)

## Skan nie znajduje drukarek

- Sprawdź, że komputer i drukarki są w **tej samej sieci/podsieci** (nie gość-Wi-Fi, nie inny VLAN).
- Włącz **dostęp LAN** na każdej drukarce.
- **macOS:** przy pierwszym starcie musisz **zezwolić na dostęp do sieci lokalnej**. Jeśli odmówiono,
  włącz to w Ustawieniach systemu (Prywatność i bezpieczeństwo → Sieć lokalna) i uruchom aplikację
  ponownie.
- Jeśli drukarka i tak się nie pokazuje, **dodaj ją ręcznie po adresie IP**.

## macOS: po reinstalacji drukarki zniknęły / brak zapytania o Keychain

Ponowna instalacja lub podpisanie aplikacji **resetuje zgodę „Sieć lokalna"** (mechanizm TCC).

- **Zrestartuj komputer**, potem uruchom Gantry i ponownie zezwól na dostęp do sieci lokalnej.
- Może też wrócić pytanie o dostęp do **Keychain** (kody dostępu) przy pierwszym połączeniu.

## Bambu: „kod dostępu odrzucony"

- Sprawdź **Access Code / PIN** na ekranie drukarki (bywa zmieniany).
- Upewnij się, że na drukarce włączony jest **tryb LAN**.

## „Certyfikat drukarki się zmienił"

Gantry **przypina** certyfikat po pierwszym zaufanym połączeniu. Komunikat oznacza, że certyfikat się
zmienił (np. po resecie / reflashu drukarki). Jeśli zmiana jest oczekiwana, usuń i dodaj drukarkę
ponownie, żeby przypiąć nowy certyfikat. Jeśli nie, potraktuj to jako ostrzeżenie.

## Kamera: czarny obraz albo brak obrazu

- **Bambu:** włącz na drukarce **„LAN Mode Live View"**. Na **Linuksie** zainstaluj `ffmpeg`
  (`sudo apt install ffmpeg`), bo służy jako dekoder H.264.
- **Klipper:** sprawdź, że webcam jest skonfigurowany w Moonraker (`/server/webcams/list`).
- Więcej: **[[Szczegóły i kamera]]**.

## Klipper: światło komory z automatyzacji nie działa

Domyślnie Gantry wysyła `SET_PIN PIN=caselight VALUE=1/0`. Jeśli Twoja konfiguracja używa innego pinu
lub makra, ustaw **własną komendę** w regule (albo makro w `printer.cfg`). Zobacz **[[Automations]]**.

## Nie widzę gramów na rolce

- Włącz w **Ustawieniach**: „Gramy na rolce (AMS NFC / Spoolbase)".
- Rolka **bez tagu RFID i bez przypisania** nie ma skąd wziąć wagi. **Przypisz rolkę ze Spoolbase**
  do slotu. Zobacz **[[Spoolbase]]**.

## Nazwa pliku zostaje po zakończeniu wydruku

To już naprawione: gdy drukarka nie drukuje (idle/zakończono), karta pokazuje brak aktywnego zadania,
a nie starą nazwę pliku. Zaktualizuj aplikację, jeśli widzisz stare zachowanie.
