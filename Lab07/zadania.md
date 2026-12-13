# Funkcje, Rekurencja

# Zadanie 1
Napisz funkcję powitaj, która:

przyjmuje jeden argument (imię),

wypisuje: `Witaj, <imię>!`,

jeśli nie podano argumentu, wypisuje komunikat o błędzie i kończy działanie funkcji poprzez `return 1`.

## Zadanie 2
Napisz funkcję suma, która:

przyjmuje dowolną liczbę argumentów,

zwraca ich sumę poprzez `echo`,

wykorzystuje pętlę `for`.

Wywołaj ją w skrypcie z argumentami przekazanymi z linii poleceń.

## Zadanie 3
Napisz funkcję `max2`, która:

przyjmuje dwa argumenty,

wypisuje większą z liczb,

korzysta z arytmetyki w (( )) i instrukcji if.

## Zadanie 4
Pobierz od użytkownika (polecenie read) imiona studentów i zapisuj je do tablicy aż do wpisania słowa STOP.

Następnie:

wypisz ile imion zapisano,

wypisz imiona posortowane alfabetycznie.

## Zadanie 5
Napisz funkcję `filtruj_wg_litery`, która:

przyjmuje literę,

wypisuje tylko te elementy tablicy, które zaczynają się od tej litery.

## Zadanie 6
Napisz funkcję policz_wystapienia:

przyjmuje 2 argumenty:

`wzorzec` `plik`

zwraca ile linii zawiera wzorzec,

używa w środku: grep -c.

Funkcja powinna sprawdzać:

czy plik istnieje,

czy wzorzec nie jest pusty.

## Zadanie 7 
Napisz skrypt wykorzystujący funkcję z zad. 6 na wszystkich plikach .txt w katalogu.

Wynik wypisz w formacie:
`plik.txt -> 7 wystąpień`

Jeśli katalog nie zawiera plików .txt, wypisz odpowiedni komunikat.

------------------------------------------------------------
## Zadanie 8
Napisz funkcję rekurencyjną silnia, która:

przyjmuje jeden argument,

oblicza wartość silni,

zwraca wynik poprzez echo.

Dodaj ochronę przed liczbami ujemnymi.

## Zadanie 9
Napisz funkcję zlicz_pliki_rekurencyjnie, która:

przyjmuje ścieżkę,

rekurencyjnie przechodzi po katalogach,

liczy wszystkie pliki,

zwraca liczbę poprzez echo.

Uwaga:
Unikaj używania find; wykorzystaj własną rekurencję.

## Zadanie 10
Napisz skrypt, który:

używa funkcji z zadania 9,

sprawdza, czy liczba plików w katalogu przekracza 100,

jeśli tak — wypisuje komunikat ostrzegający,

jeśli nie — wypisuje informację że katalog jest „lekki”.

## Zadanie 11
Napisz skrypt `analiza_csv`, który:

przyjmuje jeden argument – nazwę pliku .csv,

sprawdza poprawność (plik istnieje, kończy się na .csv, jest czytelny),

zlicza:

liczbę wierszy (wc -l),

liczbę unikalnych wartości kolumnie `Imię`(o ile taka istnieje),

liczbę wystąpień słowa „Kraków” w kolumnie `Adres` (o ile taka istnieje).

Wyniki wypisz w formacie:
```
Wiersze: X
Unikalne imiona: Y
Pracownicy z Krakowa: Z
```
## Zadanie 12
Dopisz funkcję `pobierz_kolumne()`, która:

przyjmuje 2 argumenty: numer kolumny i plik,

wypisuje kolumnę jako listę,

jeśli kolumna nie istnieje `return 2`.
