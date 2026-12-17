# -Bilresor
Blueprinty Home Assistant dla pilotów IKEA z serii BILRESA.

## IKEA BILRESA Scroll Wheel (E2490, Matter) – blueprint uniwersalny v2.0

[![Import blueprintu](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FStaumeister%2F-Bilresor%2Fmain%2FBilresa-scrollwheel-remote-blueprint.yaml)

Plik: [`Bilresa-scrollwheel-remote-blueprint.yaml`](Bilresa-scrollwheel-remote-blueprint.yaml)

Każdy z 3 trybów pokrętła (kropek) steruje **dowolną encją**. Funkcja dobiera się automatycznie do domeny encji:

| Domena | Obrót | Kliknięcie (auto) | Domyślny krok |
|---|---|---|---|
| `light` | jasność (do wyboru: temperatura barwy, odcień) | przełącz | 5% / 250 K / 15° |
| `media_player` | głośność (`volume_set`, w razie braku `volume_up/down`) | play / pauza | 5% |
| `cover`, `valve` | pozycja (bez pozycji: otwórz / zamknij) | stop w ruchu, inaczej przełącz | 10% |
| `fan` | prędkość | przełącz | krok wentylatora |
| `climate` | temperatura zadana | przełącz | krok urządzenia |
| `number`, `input_number` | wartość (z min/max) | – | krok encji |
| `select`, `input_select` | następna / poprzednia opcja (opcjonalnie w pętli) | – | 1 |
| `counter` | +/- | – | 1 |
| `switch`, `input_boolean` | prawo = wł., lewo = wył. | przełącz | – |
| `button`, `input_button`, `scene`, `script` | – | naciśnij / uruchom | – |

Dodatkowo każdy tryb ma **własne akcje**: obrót w prawo / w lewo, kliknięcie pojedyncze, podwójne, potrójne, przytrzymanie i puszczenie po przytrzymaniu. W akcjach dostępne są zmienne: `target`, `direction` (1 / -1), `steps` (liczba ząbków), `delta` (krok × ząbki × kierunek), `mode_no`, `gesture`.

### Konfiguracja – które encje gdzie?

Dla każdego trybu wybierz **jedną** z dwóch opcji (nie obie naraz).

**Opcja A – masz integrację custom „IKEA BILRESA” ([ha-ikea-bilresa](https://github.com/Vituhlos/ha-ikea-bilresa))** – zalecana

| Pole w blueprincie | Encja |
|---|---|
| Tryb 1: kanał | `event.…_channel_1` |
| Tryb 2: kanał | `event.…_channel_2` |
| Tryb 3: kanał | `event.…_channel_3` |

Pola opcji B zostaw puste. Encji `switch.…_button_N` (przełącznik zapamiętujący stan po kliknięciu) i `number.…_dial_N` (wirtualne pokrętło 1–100) blueprint nie używa. Jeśli w panelu integracji masz dla tego kanału ustawione własne powiązania (bindings), wyłącz je, żeby ta sama encja nie była sterowana dwa razy.

**Opcja B – sama integracja Matter**

| Pole w blueprincie | Tryb 1 | Tryb 2 | Tryb 3 |
|---|---|---|---|
| obrót w prawo | Current switch position (1) | (4) | (7) |
| obrót w lewo | Current switch position (2) | (5) | (8) |
| kliknięcie | Przycisk (3) | Przycisk (6) | Przycisk (9) |

Sensory „Current switch position” są w sekcji **Diagnostyka** urządzenia i domyślnie są wyłączone, więc trzeba je włączyć. Zamiast sensorów można użyć eventów „Przycisk (1/2/4/5/7/8)”, ale wtedy reakcja przychodzi dopiero po zatrzymaniu pokrętła, a obrót o więcej niż 8 ząbków jest gubiony. Jeśli kierunek jest odwrotny, zamień encje „w prawo” i „w lewo”.

**Wspólne:** w każdym trybie wybierz **sterowaną encję**. Kilka świateł naraz? Użyj grupy (pomocnik „Grupa”).

### Jak pilot komunikuje się z HA (research, grudzień 2026)

* Pilot to Matter Generic Switch: 9 endpointów (3 tryby × obrót w prawo, obrót w lewo, przycisk). Endpointy obrotu mają `MultiPressMax = 18`, przycisk `3` plus long press.
* Integracja Matter w HA tworzy dla endpointów z MultiPress encje event z typami `multi_press_1…N`, gdzie N jest **obcięte do 8**. Zdarzenie przychodzi dopiero **po zatrzymaniu pokrętła** (`MultiPressComplete`). Zdarzenia `MultiPressOngoing` HA ignoruje, a obrót o więcej niż 8 ząbków jest **odrzucany w całości** ([home-assistant/core#159035](https://github.com/home-assistant/core/issues/159035), poprawka w toku).
* Sensor „Current switch position” zmienia się 0 → 1 → 0 przy każdym ząbku, więc daje reakcję w czasie rzeczywistym i nie ma limitu 8. Tę metodę stosuje większość dopracowanych blueprintów z forum HA.
* Pilot sam dławi zdarzenia (~0,5 s między paczkami), więc sterowanie zawsze będzie skokowe, nie analogowe.
* Integracja custom [Vituhlos/ha-ikea-bilresa](https://github.com/Vituhlos/ha-ikea-bilresa) odczytuje `MultiPressOngoing` i wystawia jedną encję event na kanał (`rotate_up` / `rotate_down` z atrybutem `notches`, `press`, `double_press`, `triple_press`, `hold`, `release`). Blueprint obsługuje ją bezpośrednio (opcja A).

### Zmiany względem v1

* Dowolna encja zamiast tylko świateł, mediów i rolet, plus własne akcje dla każdego gestu.
* Obsługa sensorów pozycji (czas rzeczywisty) oraz liczby ząbków z `multi_press_N` (v1 robiła 1 krok na całe zdarzenie).
* Odrzucanie „duchów” po restarcie HA lub utracie połączenia (v1 reagowała na każdą zmianę stanu, także `unavailable`).
* Temperatura barwy w kelwinach z ograniczeniem do zakresu lampy. Atrybut `color_temp` (mireds), używany w v1, został usunięty z HA.
* Kliknięcia: pojedyncze, podwójne, potrójne, przytrzymanie, puszczenie.
* Nowa składnia (`triggers` / `actions`) i sekcje w UI; wymaga HA 2024.10+.

Uwaga: v2 ma nowe pola, więc istniejące automatyzacje z v1 trzeba skonfigurować na nowo.
