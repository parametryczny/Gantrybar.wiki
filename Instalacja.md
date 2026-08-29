# Instalacja

Gantry działa na **macOS, Windows i Linux**. Pobierz wersję dla swojego systemu z
[Releases](https://github.com/parametryczny/Gantrybar/releases). Nic nie wymaga logowania ani chmury.

## Wymagania

- komputer i drukarki w **tej samej sieci lokalnej**,
- **dostęp LAN włączony na każdej drukarce**,
- Bambu: **numer seryjny** i **kod dostępu (Access Code / PIN)**; Prusa: **klucz API PrusaLink**;
  Klipper/Moonraker i Snapmaker: wystarczy **adres IP**.

## macOS

1. Pobierz `Gantry-*-macOS.dmg` i przeciągnij aplikację do **Programów**.
2. Aplikacja jest podpisana lokalnie, więc przy pierwszym uruchomieniu otwórz ją **prawym przyciskiem
   → Otwórz** (raz).
3. Przy pierwszym starcie **zezwól na dostęp do sieci lokalnej**, gdy system zapyta. Bez tego Gantry
   nie zobaczy drukarek.
4. Build jest **uniwersalny (Apple Silicon + Intel)**, wymaga **macOS 13 (Ventura)** lub nowszego.

> Uwaga: ponowna instalacja/podpisanie aplikacji resetuje zgodę „Sieć lokalna" (TCC). Jeśli po
> reinstalacji drukarki znikną, **zrestartuj komputer** i ponownie zezwól na dostęp.

## Windows

1. Pobierz **`Gantry-Setup-Windows-x64.exe`** (instalator, zalecany) albo przenośny
   `Gantry-Windows-x64.zip`.
2. Uruchom. **Nie potrzebujesz osobnej instalacji .NET.**
3. Efekt szkła (Acrylic) działa na Windows 11; siłę tintu ustawisz w Ustawieniach (Przezroczystość:
   Mała / Średnia / Duża).

## Linux (beta, GTK)

1. Pobierz paczkę **`.deb`** i zainstaluj:

   ```bash
   sudo apt install ./Gantry-*-Linux-all.deb
   ```

   `apt` dociągnie zależności (GTK 3, `python3-gi`, itd.).
2. Do **podglądu kamery Bambu** potrzebny jest `ffmpeg` (pakiet zalecany):

   ```bash
   sudo apt install ffmpeg
   ```
3. Uruchom „Gantry" z menu aplikacji. Program ląduje w zasobniku systemowym.

## Aktualizacje

- **macOS i Windows** mają wbudowane auto-aktualizacje (karta „Aktualizacje" w Ustawieniach,
  przełącznik automatycznego pobierania; pobranie jest weryfikowane: podpis na macOS, SHA-256 na
  Windows).
- **Linux**: zainstaluj nowszą paczkę `.deb`.

Następny krok: **[[Dodawanie drukarek]]**.
