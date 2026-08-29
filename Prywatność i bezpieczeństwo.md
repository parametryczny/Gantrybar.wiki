# Prywatność i bezpieczeństwo

Gantry jest **lokalny z założenia**: bez chmury, bez konta, bez logowania. Cała komunikacja idzie po
Twojej sieci lokalnej, między komputerem a drukarkami.

## Gdzie trzymane są sekrety

Kody dostępu Bambu i klucze API trafiają do **bezpiecznego magazynu systemu**:

- **macOS:** Keychain,
- **Windows:** DPAPI,
- **Linux:** Secret Service (np. GNOME Keyring).

Nie leżą w zwykłym pliku konfiguracyjnym i **nigdy nie są wysyłane** na zewnątrz ani w synchronizacji.

## Połączenia z drukarkami

- **TLS z przypięciem certyfikatu (pinning)** po pierwszym zaufanym połączeniu. Jeśli certyfikat
  drukarki się zmieni, Gantry to zauważy i pokaże ostrzeżenie zamiast po cichu ufać nowemu.
- Bambu: MQTT po TLS (8883). Kamera Bambu: RTSPS (322), certyfikat self-signed akceptowany świadomie
  dla strumienia lokalnego.

## Synchronizacja

Synchronizacja działa **tylko w LAN**, parowana wspólnym tokenem. Przesyłane są rolki, katalog,
lista drukarek i ustawienia, ale **nie kody dostępu**. Szczegóły: **[[Serwer WWW i synchronizacja]]**.

## Automatyzacje: akcje uruchamiające kod

Automatyzacje mogą wysyłać **własne komendy** (surowy MQTT / G-code) i **skrypty** powłoki. Te dwie
akcje są **domyślnie wyłączone** (kill-switch w Ustawieniach) i przy pierwszym użyciu wymagają
**jednorazowej zgody dla danej reguły**. Dzięki temu podrzucona konfiguracja nie uruchomi kodu po
cichu. Testuj każdą regułę ręcznie przyciskiem **Uruchom**. Więcej: **[[Automations]]**.

## Import ze slicera

Gantry **nie czyta** automatycznie konfiguracji Bambu Studio / Orca. Import (dopasowanie kodów) jest
świadomym działaniem uruchamianym przez Ciebie.
