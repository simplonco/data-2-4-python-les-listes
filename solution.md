---
title: "2.4 Python - Les listes - Solution"
description: "Découvre les listes en Python, une structure de données mutable très flexible, et entraîne-toi à les manipuler."
show_toc: true
parent: "2.4 Python - Les listes"
---

Voici une solution pour chaque exercice du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-2-4-python-les-listes/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code produit le même résultat, il est tout aussi valable !

## Mission 1

> Define a list, then display only the elements (and their position) that have even positions (0, 2, 4, 6...).

```python
test_list = ["a", "b", "c", "d", "e"]

for position, element in enumerate(test_list):
    if position % 2 == 0:
        print(element, "at position", position)
```

`enumerate()` donne à chaque tour la position et l'élément. Une position est paire quand le reste de sa division par 2 vaut 0.

Autre possibilité : parcourir directement les positions paires avec un pas de 2, `for position in range(0, len(test_list), 2):`, puis afficher `test_list[position]`.

## Mission 2

> Define a list, then **ask** for an index, followed by a string. Then, replace the list element at that **index** with the given string and display the resulting list.

```python
test_list2 = ['hello', 'good morning', 'bye bye', 'have a good day']

index = int(input("Enter an index: "))
text = input("Enter a string: ")

test_list2[index] = text

print(test_list2)
```

`input()` renvoie toujours une chaîne de caractères : il faut la convertir en entier avec `int()` pour l'utiliser comme index. Les listes étant mutables, on peut remplacer directement l'élément à cette position.

## Mission 3

> Define a list with five numbers, then ask the user for a number. Put the number at the end of the list, remove the first element from the list, and finally display the list.

```python
test_list3 = [1, 9, 6, 15, 4]

number = int(input("Enter a number: "))

test_list3.append(number)   # ajoute le nombre à la fin de la liste
del test_list3[0]           # supprime le premier élément

print(test_list3)
```

Avec l'entrée `7`, on obtient `[9, 6, 15, 4, 7]`. Sans la conversion `int()`, la liste contiendrait la chaîne `'7'` au lieu du nombre `7`.

## Mission 4

> Define a list, then ask the user for a string. Then, insert the string in the list at a random position, and display the resulting list.

```python
import random

test_list4 = ["p", "y", "t", "h", "o"]

text = input("Enter a string: ")

position = random.randint(0, len(test_list4))
test_list4.insert(position, text)

print(test_list4)
```

`random.randint(a, b)` inclut ses deux bornes : avec `len(test_list4)` comme borne supérieure, la chaîne peut être insérée au début (position 0), entre deux éléments, ou à la fin de la liste (position 5).

## Mission 5

> Create a list of integers. Then, display a list with the elements ordered from smallest to largest, using the right built-in function.

```python
test_list5 = [3, 4, 0, -1, 35, 7]

print(sorted(test_list5))   # [-1, 0, 3, 4, 7, 35]
```

La fonction native `sorted()` renvoie une **nouvelle** liste triée et ne modifie pas `test_list5`. La méthode `test_list5.sort()`, elle, trie la liste elle-même.

## Mission 6

> Ask the user for a string, convert it to a list of characters with the `list` function, then ask for a single character.
>
> Remove the first occurrence of the character from the list, then display how many occurrences of the character remain in the list. Uppercase and lowercase count as the same character (`E` and `e`).
>
> For instance if you enter `"Excellent work"` then the letter `"e"`, it will display:
>
> ```
> There are still 2 copies of e in the list
> ```

```python
text = input("Enter a string: ")
characters = list(text.lower())   # on passe tout en minuscules pour ne pas distinguer E et e

character = input("Enter a character: ").lower()

characters.remove(character)      # supprime la première occurrence
remaining = characters.count(character)

print("There are still", remaining, "copies of", character, "in the list")
```

`list("abc")` donne `['a', 'b', 'c']`. La méthode `.remove()` supprime la première occurrence d'une valeur et `.count()` compte ses occurrences. « Excellent work » contient 3 « e » si on ne distingue pas les majuscules : après en avoir supprimé un, il en reste 2. Sans le `.lower()`, le « E » majuscule ne serait pas compté et le programme afficherait 1.

## Mission 7

> Define three lists containing no duplicates. Then, indicate (however you like) the two that have the most elements in common (or all three if there's a tie, that is if several pairs share the highest number of common elements).

```python
list_a = [1, 2, 4, 8, 16, 32]
list_b = [1, 2, 3, 5, 8, 13]
list_c = [2, 3, 5, 7, 11, 13]

# On compte les éléments communs à chaque paire de listes
common_ab = 0
for element in list_a:
    if element in list_b:
        common_ab += 1

common_ac = 0
for element in list_a:
    if element in list_c:
        common_ac += 1

common_bc = 0
for element in list_b:
    if element in list_c:
        common_bc += 1

print("A and B:", common_ab, "- A and C:", common_ac, "- B and C:", common_bc)

if common_ab > common_ac and common_ab > common_bc:
    print("Lists A and B have the most common elements!")
elif common_ac > common_ab and common_ac > common_bc:
    print("Lists A and C have the most common elements!")
elif common_bc > common_ab and common_bc > common_ac:
    print("Lists B and C have the most common elements!")
else:
    print("It's a tie: lists A, B and C!")
```

L'opérateur `in` vérifie si un élément appartient à une liste. Comme les listes ne contiennent pas de doublons, chaque élément commun n'est compté qu'une fois. Avec l'exemple, A et B ont 3 éléments communs (1, 2, 8), A et C en ont 1 (2), B et C en ont 4 (2, 3, 5, 13) : le programme affiche `Lists B and C have the most common elements!`. Une paire ne l'emporte que si elle a **strictement** plus d'éléments communs que les deux autres ; sinon, c'est une égalité et on affiche les trois listes.
