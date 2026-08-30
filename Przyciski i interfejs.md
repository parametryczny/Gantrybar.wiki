# Przyciski i interfejs

Ściąga po elementach interfejsu Gantry. Ten sam układ działa na macOS, Windows i Linux; drobne różnice
w ikonach wynikają z natywnego wyglądu każdego systemu.

## Nagłówek dymka

Od lewej do prawej:

| Przycisk | Co robi |
| --- | --- |
| **Kolumny** (prostokąt / podział) | przełącza układ **1 lub 2 kolumny** kart (szeroka lub ostatnia samotna karta zajmuje pełną szerokość, zasada 2‑2‑1). |
| **Kompakt / Lista** | przełącza **tryb kompaktowy** (gęsta lista) i **pełne karty**; pojawia się, gdy masz więcej drukarek. |
| **✕ Wyczyść zakończone** | **sprząta karty** ze starych, **zakończonych** zadań i komunikatów połączenia. Drukarki, które **drukują lub są w pauzie, zostają nietknięte**. Nie usuwa drukarek. |
| **↻ Połącz ponownie** | wymusza **ponowne połączenie** ze wszystkimi drukarkami (przydatne po zmianie sieci). |
| **＋ Dodaj drukarkę** | otwiera **dodawanie / skanowanie** drukarek. |

Obok jest licznik floty, np. „5 drukarek • 5 online".

## Karta drukarki

| Element | Co robi |
| --- | --- |
| **Ikona wykresu** (przy nazwie) | otwiera **[[Szczegóły i kamera|Szczegóły]]** (wykres temperatur, wentylatory, prędkość, AMS). |
| **Uchwyt „⌄⌃"** | **przeciągnij** kartę w górę/dół, aby **zmienić kolejność** drukarek (kolejność jest zapamiętywana). |
| **Menu „⋯"** | Szczegóły, **Automatyzacje**, **Kamera na żywo**, Edytuj, Usuń oraz „Otwórz w…" dla wykrytych slicerów. |
| **Pastylka slotu** (fasolka AMS / pole EXT) | **klik** otwiera panel **przypisania rolki** ze [[Spoolbase]] (rolka z katalogu, nowa, przeniesienie, gramy, odłączenie). |

Kolory i stany na karcie: aktywny slot ma **biały pierścień**, niski stan **czerwoną kropkę** (tylko dla
wiarygodnego odczytu, patrz [[Rozwiązywanie problemów]]), pusty slot jest **wyszarzony / kreskowany**.

## Widok Szczegóły

| Przycisk | Co robi |
| --- | --- |
| **‹ Wróć** | wraca do listy drukarek. |
| **Sterowanie i automatyzacje** | otwiera reguły per drukarka (patrz [[Automations]]). |
| **Kamera na żywo** | otwiera podgląd kamery (Bambu RTSPS, Klipper MJPEG; patrz [[Szczegóły i kamera]]). |

## Różnice między platformami

- **macOS**: przyciski nagłówka to płaskie ikony SF Symbols.
- **Windows / Linux**: te same funkcje, ikony natywne dla systemu; „Wyczyść zakończone" bywa podpisane
  jako „Zwiń / Wyczyść".
