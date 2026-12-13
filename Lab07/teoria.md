# funkcje, rekurencja i konstrukcje uzupełniające Bash
------------------------------------------------------------
## Instrukcja case

Instrukcja case działa podobnie do switch w innych językach i jest wygodna, gdy chcemy dopasować wartość do różnych wzorców.

Składnia
```bash
case "$zmienna" in
    wzorzec1)
        polecenia
        ;;
    wzorzec2|wzorzec3)
        polecenia
        ;;
    *)
        polecenia_domyslne
        ;;
esac
```
### Cechy

Wzorce bazują na globbingu: *, ?, [abc].

;; kończy każdą gałąź.

*) pełni funkcję „else”.

Przykład
```bash
read opcja
case "$opcja" in
    start)  echo "Uruchamiam..." ;;
    stop)   echo "Zatrzymuję..." ;;
    status) echo "OK" ;;
    *)      echo "Nieznana opcja." ;;
esac
```

## Kody wyjścia i exit, return, $?
Kody wyjścia

Każde polecenie zwraca kod:

`
0 — sukces
`

`
1–255 — błąd lub stan nietypowy
`

Ostatni kod:

`
echo $? 
`

Kończenie skryptu
```bash
if ! cp a.txt b.txt; then
    echo "Błąd!"
    exit 1
fi
```

Kończenie funkcji
```bash
sprawdz() {
    [[ -f "$1" ]] && return 0 || return 1
}

sprawdz "plik.txt"
echo "$?"
```

## Debugowanie — set -x

Tryb trace pokazuje polecenia tak, jak wykonuje je powłoka.

Włączanie i wyłączanie
```bash
set -x

wartosc=10
wynik=$(( wartosc * 2 ))
echo "Wynik: $wynik"

set +x
```
Efekt

Bash wypisze linie:

+ wartosc=10
+ wynik=20
+ echo Wynik: 20

Dobre praktyki

używaj lokalnie,

wyłączaj po sekcji kodu,

szczególnie przydatne z funkcjami i pętlami.

------------------------------------------------------------
## Funkcje w Bash

Funkcje ułatwiają organizację kodu, zmniejszają powtórzenia i umożliwiają budowanie bardziej złożonych skryptów.

Definicja funkcji — dwa równoważne zapisy:
```bash
moja_funkcja() {
    echo "Działa!"
}
```

lub
```bash
function moja_funkcja {
    echo "Działa!"
}
```
Wywołanie
`moja_funkcja`

### Argumenty funkcji

Argumenty funkcji działają tak samo jak argumenty skryptu:
```
$1, $2, $3 — kolejne argumenty

$# — liczba argumentów

$@ — wszystkie argumenty jako osobne słowa

$* — wszystkie argumenty jako jedno słowo
```
Przykład
```bash
powitaj() {
    echo "Witaj $1!"
}

powitaj "Studencie"
```
### Zwracanie wartości

Funkcje zwracają kody wyjścia (0–255) przez return.

Do zwracania tekstu używamy po prostu echo:
```bash
dodaj() {
    echo $(( $1 + $2 ))
}

wynik=$(dodaj 3 5)
echo "$wynik"
```
### Zmienna lokalna

Domyślnie każda zmienna w funkcji jest globalna.
Można to zmienić:
```bash
funkcja() {
    local liczba=10
    echo "$liczba"
}
```

## Rekurencja w Bash

Prosty przykład — silnia
```bash
silnia() {
    local n=$1

    if (( n <= 1 )); then
        echo 1
    else
        local poprzednia=$(silnia $(( n - 1 )))
        echo $(( n * poprzednia ))
    fi
}
```

Wywołanie:

`silnia 5`

### Rekurencja na plikach (praktyczna)

Rekurencyjne przejście przez katalogi:
```bash
przejdz() {
    local katalog="$1"

    for plik in "$katalog"/*; do
        if [[ -d "$plik" ]]; then
            echo "[KATALOG] $plik"
            przejdz "$plik"
        else
            echo "[PLIK] $plik"
        fi
    done
}
```
