# NiducPSK – Symulator modulacji cyfrowych PSK/QAM

Aplikacja webowa do symulacji modulacji cyfrowych (m.in. BPSK, QPSK, 8-PSK, 16-QAM), modelowania zakłóceń kanału transmisyjnego (AWGN, zaniki Rayleigha, niezrównoważenie I/Q, CFO, szum fazowy) oraz analizy stopy błędów bitowych (BER).

## Funkcjonalności

* **Modulacje cyfrowe:** Generowanie i demodulacja sygnałów PSK oraz QAM.
* **Model kanału:** Symulacja wpływu zniekształceń kanałowych na konstelację sygnału.
* **Analiza BER:** Wyznaczanie i wizualizacja krzywych bitowej stopy błędów (Bit Error Rate) w funkcji stosunku sygnału do szumu ($E_b/N_0$ / SNR).
* **Interfejs webowy:** Interaktywna konfiguracja parametrów symulacji i podgląd wyników w przeglądarce.

## Wymagania

* **Python 3.14** lub nowszy (`requires-python = ">=3.14"`).
* Opcjonalnie: menedżer pakietów [uv](https://docs.astral.sh/uv/) (automatycznie zarządza wersją Pythona i zależnościami).

## Instalacja i uruchomienie

Sklonuj repozytorium i przejdź do katalogu projektu:

```bash
git clone https://github.com/Shado116/niduc
cd niducpsk
```

### Metoda 1: Z użyciem `uv` (zalecana)

`uv` samodzielnie pobierze odpowiednią wersję Pythona (jeśli nie masz jej w systemie), utworzy środowisko wirtualne i zainstaluje wszystkie pakiety na podstawie `pyproject.toml` oraz `uv.lock`.

1. Pobierz zależności:
   ```bash
   uv sync
   ```

2. Uruchom serwer aplikacji:
   ```bash
   uv run uvicorn main:app --reload --port 8080
   ```

### Metoda 2: Standardowa (`venv` + `pip`)

Jeśli nie korzystasz z `uv`, upewnij się, że masz zainstalowanego Pythona w wersji **3.14+**.

1. Utwórz i aktywuj środowisko wirtualne:
   * **Linux / macOS:**
     ```bash
     python3.14 -m venv .venv
     source .venv/bin/activate
     ```
   * **Windows (PowerShell):**
     ```powershell
     py -3.14 -m venv .venv
     .venv\Scripts\Activate.ps1
     ```

2. Zainstaluj wymagane biblioteki:
   ```bash
   pip install "fastapi>=0.162.0" "jinja2==3.1.6" "numpy>=2.5.4" "pandas==3.1.1" "pydantic>=2.14.2" "python-multipart==0.0.33" "uvicorn>=0.54.0"
   ```

3. Uruchom serwer aplikacji:
   ```bash
   uvicorn main:app --reload --port 8080
   ```

## Użycie

Po uruchomieniu serwera otwórz w przeglądarce:

* **Aplikacja:** `http://127.0.0.1:8080`
* **Dokumentacja API (Swagger UI):** `http://127.0.0.1:8080/docs`

*(Flaga `--reload` służy do automatycznego przeładowywania kodu przy zmianach w plikach – przy zwykłym użytkowaniu możesz ją pominąć).*

## Stos technologiczny

* **Backend i obliczenia:** Python 3.14, FastAPI, Uvicorn, NumPy, Pandas, Pydantic
* **Frontend:** Jinja2, HTML/CSS/JavaScript
