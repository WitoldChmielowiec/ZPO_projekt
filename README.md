# Connect-4
Projekt na przedmiot "Zaawansowane programowanie obiektowe"

## Opis projektu
Implementacja gry Connect-4 w języku Python z wykorzystaniem programowania obiektowego. Aktualna wersja gry umożliwia rozgrywkę dla dwóch graczy w terminalu. W przyszłości planowane jest dodanie możliwości gry z komputerem oraz implementacja interfejsu graficznego w pygame.

## Instalacja i uruchomienie

Testowano na systemie Windows 10 i Windows 11, z wersją Pythona 3.13.13

### Uruchomienie programu z paczki wydania:
Pobierz .whl z Releases, a następnie:
```PowerShell
python -m venv .venv
.venv\Scripts\activate
pip install connect4-X.Y.Z-py3-none-any.whl
python -m connect4
```

### Uruchomienie programu z kodu źródłowego:
Pobierz .zip z Releases, rozpakuj w wybranym katalogu:
```PowerShell
python -m venv .venv
.venv\Scripts\activate
pip install -e ".[dev]"
python -m connect4
```

#### Uruchomienie testów:
```PowerShell
python -m venv .venv
.venv\Scripts\activate
pip install -e ".[dev]"
python -m pytest
```

## Diagram klas
TODO

## Mapa koncepcji obiektowych
TODO

## Rejestr użycia LLM

| Plik | Narzędzie | Opis |
|------|---------|------|
| pyproject.toml | Claude | Wygenerowanie szablonu, uzupełnione ręczne |
| ci.yml i release.yml | Claude | Większość napisana ręcznie i poprawione przez Claude |
| --- | GitHub Copilot | Biężące podpowiedzi w trakcie pisania kodu, zawsze sprawdzane i poprawiane ręcznie |