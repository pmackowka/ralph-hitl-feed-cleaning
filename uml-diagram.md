# Diagram sekwencji UML: budowa narzędzia → dane testowe → czyszczenie feedu

Przykład: syntetyczny feed 36 wierszy, wynik 12 OK, 12 naprawionych, 12 odrzuconych. Opis projektu: [README](README.md).

```mermaid
sequenceDiagram
    autonumber
    actor D as Programista
    participant R as :SkryptRalpha
    participant SBX as :SandboxSbx
    participant CC as :ClaudeCode
    participant REPO as :RepozytoriumGit
    participant GEN as :GeneratorFeedu
    actor DOS as Dostawca
    actor O as Operator
    participant CLI as :FeedCleanerCLI
    participant L as :Loader
    participant CL as :Classify
    participant PA as :Parsing
    participant E as :Export
    participant PR as :ProductRecord
    participant RP as :Report
    participant FS as :SystemPlikow

    Note over D,FS: Etap 1: budowa narzędzia w pętli Ralpha

    alt tryb HITL, jedna iteracja
        D->>R: uruchom ralph-once.sh
        R->>CC: claude --permission-mode acceptEdits (prompt)
        CC->>REPO: odczytaj PRD.json, progress.txt, CLAUDE.md
        REPO--)CC: zadania, historia, zasady
        CC->>CC: zaimplementuj pierwsze zadanie z passes = false
        loop dopóki pytest, mypy albo ruff nie przechodzi
            CC->>CC: popraw i uruchom ponownie
        end
        CC->>REPO: commit kodu i passes = true
        CC->>REPO: dopisz notatkę do progress.txt
        CC--)R: podsumowanie w sesji interaktywnej
        R--)D: sesja czeka na zamknięcie
    else tryb AFK, limit N iteracji
        D->>R: uruchom afk-ralph.sh N
        break brak argumentu N
            R--)D: komunikat użycia, kod 1
        end
        loop najwyżej N iteracji
            R->>SBX: sbx exec claude -p (prompt)
            SBX->>CC: sesja bezobsługowa
            CC->>REPO: odczytaj PRD.json, progress.txt, CLAUDE.md
            REPO--)CC: zadania, historia, zasady
            alt jest zadanie z passes = false
                CC->>CC: zaimplementuj je, uruchom pytest, mypy, ruff
                CC->>REPO: commit kodu i passes = true
                CC->>REPO: dopisz notatkę do progress.txt
                CC--)SBX: opis wykonanego zadania
            else wszystkie zadania ukończone
                CC--)SBX: sygnał COMPLETE
            end
            SBX--)R: wynik iteracji
            R-)D: wypisz wynik iteracji
            break wynik zawiera sygnał COMPLETE
                R--)D: PRD ukończony, kod 0
            end
        end
        opt limit wyczerpany bez sygnału COMPLETE
            R--)D: osiągnięto limit iteracji
        end
    end

    Note over D,FS: Etap 2: dane testowe o znanej liczbie błędów

    D->>GEN: uruchom scripts/generate_synthetic_feed.py
    GEN->>FS: zapisz data/raw/feed.csv (UTF-8 z BOM)
    GEN->>FS: zapisz data/raw/feed_manifest.json
    GEN--)D: liczba wierszy i manifest

    Note over D,FS: Etap 3: czyszczenie feedu

    opt feed od dostawcy zamiast syntetycznego
        DOS-)O: plik CSV
        O->>FS: zapisz plik CSV
    end
    O->>CLI: feed-cleaner --input (plik) --output-dir (katalog)
    CLI->>FS: czy plik wejściowy istnieje
    FS--)CLI: tak albo nie
    break plik nie istnieje
        CLI--)O: błąd na stderr, kod 2
    end
    CLI->>L: load_feed(plik)
    L->>FS: odczytaj CSV (utf-8-sig)
    FS--)L: zawartość pliku
    break plik nie jest w UTF-8
        L--)CLI: UnicodeDecodeError
        CLI--)O: błąd na stderr, kod 2
    end
    loop każdy wiersz pod nagłówkiem
        alt liczba kolumn inna niż w nagłówku
            L->>L: REJECTED, malformed_row
        else liczba kolumn zgodna
            L->>CL: classify_row(wiersz)
            CL->>PA: parse_sku, parse_name, parse_price, parse_quantity
            PA--)CL: status, wartość i powody każdego pola
            CL->>CL: category bez walidacji, status wiersza z pięciu pól
            CL--)L: ClassifiedRow (OK, REPAIRED albo REJECTED)
        end
    end
    L->>CL: deduplicate_by_sku(wiersze)
    CL--)L: kolejne wystąpienia SKU jako REJECTED, duplicate_sku
    L--)CLI: sklasyfikowane wiersze

    CLI->>E: export_to_parquet(wiersze)
    loop każdy wiersz OK albo REPAIRED
        E->>PR: model_validate(wartości po naprawie)
        PR--)E: zwalidowany rekord
    end
    E->>FS: zapisz clean.parquet
    E--)CLI: koniec eksportu

    CLI->>RP: build_report(wiersze)
    RP--)CLI: liczniki wierszy i powodów
    CLI->>RP: write_report(raport)
    RP->>FS: zapisz report.json
    RP--)CLI: koniec zapisu
    CLI->>RP: format_summary(raport)
    RP--)CLI: linia podsumowania
    CLI--)O: podsumowanie na stdout, kod 0

    Note over D,FS: Etap 4: ręczna weryfikacja na danych testowych

    opt feed syntetyczny z manifestem
        D->>FS: odczytaj report.json i feed_manifest.json
        FS--)D: liczniki z obu plików
        D->>D: porównaj, rozbieżność oznacza błąd w kodzie
    end
```
