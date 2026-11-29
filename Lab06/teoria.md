# Pętle i tablice w Bash 

## Tablice w Bash

### Deklarowanie tablic

Tablice tworzymy przez przypisanie wielu elementów:

```
fruits=("jabłko" "banan" "gruszka")
```

Można też tworzyć tablicę pustą:
```
fruits=()
```
Dodawanie elementu:
```
fruits+=("śliwka")

```
### Dostęp do elementów tablicy

Pojedynczy element:
```
echo "${fruits[0]}"
```
Liczba elementów:
```
echo "${#fruits[@]}"
```
Wszystkie elementy:
```
echo "${fruits[@]}"
```


### Indeksy tablicy:
```
echo "${!fruits[@]}"
```
### Tablice asocjacyjne

Wymagają deklaracji:
```
declare -A capital
capital[Polska]="Warszawa"
capital[Niemcy]="Berlin"
capital[Czechy]="Praga"
```

Dostęp:
```
echo "${capital[Polska]}"
```

Wypisanie wszystkich kluczy:
```
echo "${!capital[@]}"
```
##  Pętle w Bash
### Pętla for — najczęściej używana
Po wartościach:
```
for x in a b c; do
    echo "$x"
done
```

Po elementach tablicy:
```
for f in "${fruits[@]}"; do
    echo "$f"
done
```
Zakres numeryczny:
```
for i in {1..5}; do
    echo "$i"
done
```
Z krokiem:
```
for i in {0..10..2}; do
    echo "$i"
done
```
### Pętla while
Prosty warunek logiczny:
```
i=0
while [ "$i" -lt 5 ]; do
    echo "$i"
    i=$((i+1))
done
```
Odczyt wierszy z pliku:
```
while read line; do
    echo "-> $line"
done < plik.txt
```

Uwaga: aby zachować spacje i backslash, używaj:
```
while IFS= read -r line; do
```
### Pętla until

Działa jak while, ale warunek jest odwrócony:
```
i=0
until [ "$i" -ge 5 ]; do
    echo "$i"
    i=$((i+1))
done
```
## Łączenie pętli i tablic

Przykład praktyczny:
```
numbers=(3 7 2 9)

sum=0

for n in "${numbers[@]}"; do
    sum=$((sum + n))
done

echo "Suma: $sum"
```
## Wczytywanie danych do tablicy
Z argumentów skryptu:
```
args=("$@")

for a in "${args[@]}"; do
    echo "$a"
done
```
Z pliku (każda linia jako element):
```
mapfile -t lines < plik.txt
```
