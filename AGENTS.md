# Piro Overlay — instrukcje dla Fable, Astry i pozostałych agentów AI

Piro Overlay (marka ShotHUD) synchronizuje wyniki strzelania z filmem. Użytkownik
wczytuje nagranie, wybiera sesję, ustawia początek i koniec fragmentu, sprawdza
nakładkę w podglądzie i eksportuje film. **Priorytet ma GUI na Windowsie.**
Zachowuj zgodność wspólnej logiki z CLI i wersją WWW.

Ten plik zawiera zasady pracy oraz skrót architektury z [CLAUDE.md](CLAUDE.md).
Tam znajdziesz też historię wdrożeń, przypadki z nagrań i uzasadnienia decyzji.
Przy rozbieżności opisów sprawdź bieżący kod i testy.

## Przed rozpoczęciem pracy

1. Przeczytaj `CLAUDE.md` i te instrukcje. Sprawdź `git status --short --branch` i `git log -5 --oneline`.
2. Odczytaj `__version__` z `src/piro_overlay/__init__.py` i porównaj z `version` w `pyproject.toml`.
3. Uruchom testy przed zmianami. Zapisz błędy i pominięcia, zwłaszcza gdy brakuje Qt lub FastAPI.

## Uruchamianie ze źródeł

W PowerShell, po aktywacji środowiska Pythona 3.10+ w katalogu repozytorium,
przy pierwszej instalacji wykonaj `python -m pip install -e ".[dev]"`.

```powershell
$env:PYTHONPATH = "src"
python -m pytest
python app.py
python -m piro_overlay.gui --screenshot .tmp-ui/main.png --scale 1.25 --light
```

Przed zrzutem utwórz katalog `.tmp-ui`. Bez `--light` aplikacja używa zapisanego
motywu. Sprawdź też `--video plik.mp4`, `--window batch` i `--window queue`.
Flagi zrzutów przyjmuje moduł GUI. `app.py` z argumentami uruchamia CLI.

W Bash lub WSL użyj poniższych poleceń w aktywnym środowisku.

```bash
PYTHONPATH=src pytest
QT_QPA_PLATFORM=offscreen PYTHONPATH=src pytest tests/test_gui_style_roundtrip.py
PYTHONPATH=src python -m piro_overlay.cli --video in.mp4 --timeline "1: 1.0s | 2: 2.5s (+1.5s)" --t0 0.5 -o out.mp4
```

## Mapa kodu i granice warstw

Ścieżki modułów dotyczą `src/piro_overlay/`. PySide6 pozostaje w warstwie GUI.
Logikę wspólną dodawaj do domeny, a obsługę kontrolek i sygnałów do GUI.

| Obszar | Gdzie pracować |
|---|---|
| Wejścia | `gui.py` obsługuje okno, odtwarzacz, oś audio, wsad i kolejkę. `cli.py` obsługuje argumenty i komunikaty. `web/backend/` wystawia API. |
| Wygląd aplikacji | `ui_theme.py` definiuje palety, odstępy, QSS i ikony. `ui_widgets.py` zawiera sekcje formularza i kontrolki. Teksty PL/EN są w `i18n.py`, ikony w `assets/icons/`. |
| Dane | `models.py` definiuje `Shot`, `Session`, `OverlayStyle`, `Lang` i `AnchorMode`. `parser.py` czyta i formatuje oś czasu. `api.py` pobiera sesje i kandydatów z kalkulatora. |
| Przepływ | `pipeline.py` buduje sesję, wybiera źródło audio, rozpoznaje ID, ustala kotwicę, T0 i przycięcie oraz składa nazwy wyników wsadu. Zachowaj niezależność od Qt, argparse i print. |
| Audio i dopasowanie | `audio_sync.py` wykrywa sygnał, początki dźwięków i ramki ID-tone. `session_match.py`, `matching.py` i `matching_score.py` obsługują czas, nazwy, ocenę i przydział ujęć. `assignment_store.py` zapisuje przypisania. |
| Obraz | `overlay.py` rysuje panele Pillow. `preview.py` składa klatkę. Przy zmianach sprawdź też ścieżkę podglądu w GUI i zdarzenia w `render.py`. |
| Eksport | `ffmpeg.py` wybiera binarkę, odczytuje metadane, wyciąga klatki i audio. `render.py` tworzy zdarzenia, rozdziały i polecenia FFmpeg oraz raportuje postęp. |
| Zasoby i stan | `resources.py` rozwiązuje ścieżki w źródłach i paczce PyInstaller. `config.py` przechowuje style, ustawienia plików, proxy i kolejkę. Zachowaj zgodność starszych JSON i kluczy QSettings. |

## Czas i identyfikacja sesji

- Czasy strzałów są w sekundach od sygnału startu T0. Dla `START_SIGNAL`
  kotwica to T0. Dla `FIRST_SHOT` odejmij czas pierwszego strzału od kotwicy
  (`audio_sync.resolve_t0`). Zero jest poprawną pozycją. T0 może wypaść przed filmem.
- `render.build_events` pokazuje panel od `T0 + czas_i` do następnego strzału.
  Ostatni trwa do 2 s (`_LAST_SHOT_HOLD`), potem wchodzi podsumowanie.
  Zegar zatrzymuje się na ostatnim strzale. Planszę START ograniczają czas
  trwania planszy, początek nagrania i pierwszy strzał. Rozdziały w MP4/WebM
  liczy `build_markers` na osi przyciętego wyniku. Start timera poprzedza T0
  o `Session.start_delay`, jeżeli opóźnienie jest dodatnie.
- W danych API oś pochodzi z `data.opis`. Oddziel prefiks opóźnienia przed
  parsowaniem. Przy edycji strzałów zachowuj metadane sesji i ręczne zmiany
  toru oraz uczestnika w podglądzie, kolejce i eksporcie.
- ID-tone v3 rozróżnia ID wpisu (kanał 0) i nieunikalny kod tymczasowy
  (kanały 1–9). `decode_id_tones` rozdziela ramki w jednym filmie.
  `pipeline.resolve_id_tone` sprawdza każdą osobno. Przy sprzecznych wpisach
  zostaw decyzję użytkownikowi. Nie zastępuj konfliktu dopasowaniem po czasie.
- Dopasowanie ujęć używa lokalnego czasu zegara i odchylenia per urządzenie.
  Przydział jest 1:1 na urządzenie. Respektuj ręczne blokady w
  `<rdzeń>.piro-match.json` lub w katalogu konfiguracji.

## GUI, kolejka i FFmpeg

- Operacje sieciowe, analizę i eksport wykonuj w tle. Zachowaj referencje do
  pracujących QThread. Pola `start` i `end` mogą przesłonić metody wątku.
  `QComboBox.currentData()` może oddać tekst zamiast `Lang`. Zachowaj normalizację w modelu.
- Przy zmianach UI sprawdź oba motywy, skalowanie Windows, małe okno, długie
  komunikaty, obsługę klawiaturą i stan podczas renderu. `tests/test_syntax.py`
  wykrywa błędy składni bez importowania Qt. Testy GUI wymagają PySide6.
- Wsad tworzy zadanie dla każdego wybranego wariantu. `overlay` zawiera
  strzały, `timer` dodaje zegar, `trim` przycina bez nakładki i wymaga MP4.
  Szablon może zawierać `{typ}` oraz podkatalogi. Zapisuj powód błędu
  w `RenderJob.error` przed zmianą statusu i czyść go przy ponowieniu.
- Proxy LRF lub 540p służy do pracy z podglądem. Eksportuj z oryginału.
  Dla DJI wybieraj `0:v:0`, bo drugi strumień może być miniaturą MJPEG.
  Uwzględniaj obrót telefonu i krótszy wymiar kadru (`overlay.ref_dim`).
- Przechwytuj wyjście FFmpeg z `encoding="utf-8", errors="replace"`.
  Na Windows stosuj `CREATE_NO_WINDOW`. Dbaj o zakończenie procesu po
  anulowaniu lub błędzie. Zachowaj przejście z NVENC na CPU w trybie auto.
- Budowanie wydania odbywa się na Windows przez `build_exe.spec` z wejściem
  `app.py`. Przy problemach sprawdź ostrzeżenia PyInstallera, fonty i binarkę
  w `imageio_ffmpeg/binaries`. Podczas iteracji uruchamiaj źródła.

## Wersja WWW

Backend FastAPI korzysta z domeny bez Qt. Frontend to `web/static/index.html`,
`app.js` i `style.css`. Do pracy lokalnej zainstaluj `python -m pip install -e ".[dev,web]" httpx`
i uruchom `python -m uvicorn web.backend.app:create_app --factory --reload`.
Magazyn zadań jest w pamięci, więc utrzymuj jeden proces serwera.

1. `POST /api/jobs` przyjmuje strumień filmu. Nazwa w `X-Filename-UTF8` jest
   kodowana przez `encodeURIComponent`. Starszy `X-Filename` zachowuje wartość dosłowną.
2. Po wyborze sesji lub trybu bez nakładki sprawdź analizę, ręczne T0,
   przycięcie i podgląd. Podczas renderu pozostaw dostęp do anulowania.
3. `/events` przesyła stan i postęp przez SSE. Po ponownym połączeniu odtwórz
   stan przycisków. Udostępnij pobieranie po udanym renderze.
4. Zachowaj rozdział zadań i historii nazw według `piro_sid`, limity `PIRO_WEB_*`
   oraz sprzątanie plików. Zachowaj `UNTRUSTED_INPUT_ARGS` dla wejść użytkownika.
   Testy są w `tests/test_web_api.py` i `tests/test_web_limits.py`.
   Szczegóły wdrożenia opisuje [readme_web.md](readme_web.md).

## Zasady pracy z kodem

### Separacja warstw (OBOWIĄZKOWA)

Moduły domenowe **nie importują PySide6**: `models`, `parser`, `api`, `i18n`, `audio_sync`,
`overlay`, `render`, `ffmpeg`, `resources`. Nowa logika trafia do domeny, nie do `gui.py`.

### Styl

- Python 3.10+; używaj `dataclasses` / `dataclassy`, type hints wszędzie.
- Brak komentarzy wyjaśniających *co* kod robi — tylko *dlaczego* (nieoczywiste pułapki).
- Bez abstrakcji na zapas — trzy podobne linie są lepsze niż przedwczesna funkcja pomocnicza.
- Bez obsługi błędów dla scenariuszy niemożliwych; waliduj tylko na granicach systemu.

### Testy

- Nowa funkcja domenowa → test jednostkowy w `tests/`.
- Zmiana `overlay.py` → sprawdź snapshoty; jeśli różnica jest zamierzona, zregeneruj:
  `PIRO_UPDATE_SNAPSHOTS=1 PYTHONPATH=src pytest tests/test_overlay.py`.
- NIE mockuj FFmpeg w testach integracyjnych — przy potrzebie użyj prawdziwego pliku wideo.

---

## Wersjonowanie (OBOWIĄZEK WYKONANIA PRZED ZAKOŃCZENIEM SESJI)

Każda sesja z funkcjonalnymi zmianami lub naprawionymi bugami **musi** kończyć się
bumpem wersji. Jedyne źródło prawdy: `src/piro_overlay/__init__.py`.

| Typ zmiany | Bump |
|---|---|
| Naprawa buga, kosmetyka | PATCH (`+0.0.1`) |
| Nowa funkcja, nowy moduł, zmiana zachowania | MINOR (`+0.1.0`) |
| Przełomowa zmiana architektury lub publicznego API | MAJOR (`+1.0.0`) |

Po zmianie `__init__.py` zaktualizuj **też** `pyproject.toml` (pole `version`).

---

## Praca z subagentami (obowiązkowe)

Każde zadanie, które dotyka więcej niż jednego pliku albo wymaga przeszukania repozytorium, prowadź przez subagentów (narzędzie Task/Agent), zamiast czytać wszystko w głównym kontekście:
- **Rozpoznanie** („gdzie jest X", „które pliki dotyczą Y") → subagent typu Explore; główny kontekst dostaje wniosek, nie zrzuty plików.
- **Zmiany w kilku niezależnych obszarach** (albo w kilku repozytoriach naraz: timer / kalkulator / Piro Overlay) → po jednym subagencie na obszar, uruchamiane równolegle w jednej wiadomości.
- **Wspólne protokoły** (np. ID-tone) → najpierw spisz specyfikację i przekaż ją KAŻDEMU subagentowi dosłownie; inaczej repozytoria rozjadą się na stałych.
- Subagent NIE commituje i NIE aktualizuje dokumentacji — commit, push i dokumentację robi sesja główna po zebraniu raportów.

Wyjątek: pojedyncza, znana zmiana w jednym pliku — rób ją bez subagenta.

---

## Wbudowane narzędzia / środowisko

| Narzędzie | Cel | Uwaga |
|---|---|---|
| `ffmpeg.probe` | metadane wideo/audio | ffprobe, awaryjnie stderr z ffmpeg -i |
| `ffmpeg.find_lrf` | proxy LRF (DJI Osmo) | zwraca `Path \| None` |
| `audio_sync.detect_start` | detekcja sygnału startu (RMS) | przyjmuje okno `[start, end]` |
| `render.render_video` | główny render | jeden przebieg FFmpeg, filtergraph |
| `overlay.render_*` | panele PNG | deterministyczny — nadaje się do snapshotów |

FFmpeg: `PIRO_FFMPEG` env → `assets/bin` (full) → systemowy → imageio-ffmpeg (CPU only).

---

## Czego NIE robić

- Nie dodawaj importów PySide6 do modułów domenowych.
- Nie używaj `git push --force` ani `git reset --hard` bez jawnej zgody użytkownika.
- Nie pomijaj bumpu wersji gdy zmieniałeś funkcjonalność.
- Nie buduj `.exe` podczas pracy — iteruj ze źródła (`python app.py`).
- Nie ignoruj czerwonych testów — napraw je lub wyjaśnij, zanim zaproponujesz merge.
- Nie zmieniaj stałych protokołu ID-tone (`_ID_TONE_*`, `_id_tone_checksum` w `audio_sync.py`)
  w oderwaniu od dwóch pozostałych repozytoriów — `playIdToneFrame`/`idToneChecksum`
  w `www.timer.pifpaf.fun/index.php` i `id_tone.js` w `www.piro-kalkulator.pifpaf.fun`
  muszą mieć IDENTYCZNE częstotliwości, czasy, liczbę slotów i wagi checksumy.
- Nie commituj plików `.env`, kluczy API ani dużych binariów.

---

## Typowy przepływ pracy

```
1. git status / git log — zorientuj się w stanie brancha
2. PYTHONPATH=src pytest — baseline zielony?
3. Implementuj zmiany (domenowe w src/piro_overlay/, testy w tests/)
4. PYTHONPATH=src pytest — testy nadal zielone?
5. Bump wersji w __init__.py + pyproject.toml
6. git diff — przejrzyj wszystko przed commitem
7. Twórz małe commity, każdy z jednym celem. Bump może mieć osobny commit.
```
