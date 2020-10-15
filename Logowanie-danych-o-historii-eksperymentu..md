Proponuję następującą architekturę:
- każdemu budynkowi odpowiada PC
- każdy budynek zbiera wartości zmiennych (czujników / symulatora zwracającego temperatury)
- każdy budynek przechowuje lokalnie logi rotacyjne (np. zapisuje dane max tydzień do tyłu) dla oszczędności pamięci
- każdy budynek wysyła logi na centralny serwer logów
- centralny serwer logów zbiera dane ze wszystkich budynków
--- archiwizuje logi w plikach, np w plikach o nazwie ID<numer_budynku>_<nazwa_zmiennej>_<timestamp>.log
--- pliki nie są usuwane, tak jak w przypadku lokalnych logów w poszczególnych budynkach
- centralny serwer logów udostępnia logi aplikacjom do wizualizacji danych:
--- ALBO każdy użytkownik systemu będzie miał dostęp do logów (będzie znał ścieżkę do katalogu i posiadał uprawnienia)
--- ALBO stworzone będzie proste API do komunikacji (socket) między aplikacjami po sieci localhost

Komunikacja:
- z użyciem socket'ów

**Pytania na zajęcia:**
Czy trzeba napisać wszystkie programy od podstaw tzn. czy można skorzystać z narzędzi systemowych takich jak rsyslog, cron w linuxie?

Do zaimplementowania orientacyjnie:
- deamon do odczytu danych z czujników
- deamon do zarządzania logami lokalnie(w każdym budynku)
- deamon do wysyłania logów z budynku do serwera logów - tutaj mógłby być to rsyslog
- deamon do przyjmowania logów z budynków
- deamon do zarządzania logami na serwerze centralnym 
- (opcjonalnie) deamon do odpowiadania na żądania udostępnienia logów (jeśli będzie API, jeśli nie, to każdy użytkownik systemu będzie mógł bez problemu odczytać dane)