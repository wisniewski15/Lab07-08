Projekt wykorzystuje **GitHub Actions** (`.github/workflows/build.yml`) do automatycznej weryfikacji kodu.

### Triggery (wyzwalacze)
Workflow uruchamia się automatycznie przy:
- `push` na gałąź `main`,
- otwarciu lub aktualizacji `pull_request` skierowanego do gałęzi `main`.

### Zakres kontroli
Pipeline buduje projekt `./Labs.csproj` na środowisku **.NET 10** i wykonuje kolejno:
1. **Check repository structure** (`scripts/check-repository.sh`) – weryfikuje obecność pliku `.csproj` oraz niepustego pliku `README.md`.
2. **Restore** (`dotnet restore`) – pobiera wymagane pakiety NuGet.
3. **Build** (`dotnet build --configuration Release`) – kompiluje aplikację.
4. **Publish** (`dotnet publish`) – przygotowuje gotową paczkę wynikową w katalogu `./artifacts/app`.

### Artefakty i logi
- **Artefakt kompilacji:** Po udanym przejściu kroków generowany jest artefakt o nazwie `app-<github.sha>`, przechowywany przez **7 dni**.
- **Gdzie znaleźć wyniki:** Szczegółowe logi z każdego kroku oraz paczkę z artefaktem można pobrać w zakładce **Actions** na GitHubie (w podsumowaniu konkretnego uruchomienia w sekcji *Artifacts*) lub bezpośrednio z widoku **Checks** w Pull Requeście.