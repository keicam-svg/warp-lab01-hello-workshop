# HelloWorkshop

Aplikacja konsolowa .NET stworzenia podczas laboratorium.

## Uruchomienie
\`\`\`bash
dotnet run
\`\`\`

## Kontakt
Autor: Student
Zespół: Warsztat Programisty

## Nagłówek
to jest nagłówek
``npm start

## Continuous Integration

Projekt wykorzystuje narzędzie GitHub Actions do automatycznej weryfikacji kodu przy każdej zmianie.

### Zdarzenia uruchamiające (Triggers)
Workflow uruchamia się automatycznie w następujących przypadkach:
* **Push** do gałęzi `main`
* **Pull Request** skierowany do gałęzi `ci/lab08-workflow`

### Środowisko i projekt
* **Sprawdzany projekt:** `HelloWorkshop.csproj`
* **Wersja .NET:** . `.NET 8.0`

### Wykonywane kontrole
Pipeline realizuje następujące kroki weryfikacyjne:
1. **Struktura repozytorium** – sprawdzenie poprawności układu plików i obecności wymaganych katalogów/plików konfiguracyjnych.
2. **Restore (`dotnet restore`)** – pobranie i przywrócenie wszystkich wymaganych zależności oraz pakietów NuGet.
3. **Build (`dotnet build`)** – kompilacja projektu w konfiguracji `[np. Release]` w celu wykrycia błędów składniowych i kompilacji.
4. **Run / Publish (`[dotnet run / dotnet publish]`)** – `[uruchomienie aplikacji w celu weryfikacji jej startu / opublikowanie gotowej paczki wdrożeniowej]`.

### Artefakty
Po pomyślnym zakończeniu procesu budowania generowany jest artefakt zawierający skompilowane pliki wynikowe:
* **Nazwa artefaktu:** `workflows`
* **Czas przechowywania (Retention):** 7 dni
