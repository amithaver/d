# Powtórka

Trening dla ucznia klasy 5: zadania z tematów lekcji, sprawdzanie odpowiedzi i procent błędów.

Strona: https://amithaver.github.io/d/

## Jak dodać nowy zestaw zadań

Wszystko jest w jednym pliku `index.html`, w skrypcie `<script id="logic">`.

1. Dopisz nową tablicę przedmiotów (wzór: `SUBJECTS2`). Każde zadanie musi mieć własne, nowe `id`.
2. Dodaj ją do tablicy `SETS` z nowym `id` (`z3`, `z4`, ...), nazwą i podpisem.
3. Nie zmieniaj `id` starych zadań: po nich strona rozpoznaje zapisane odpowiedzi.

Wyniki liczą się osobno dla każdego zestawu, przedmiotu i tematu oraz razem dla wszystkich zestawów.
