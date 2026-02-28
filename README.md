# 📘 Séance 2 – Python : Cours Complet avec Exercices & Corrections

---

## Sommaire

1. [Variables](#1️⃣-variables)
2. [Input](#2️⃣-input)
3. [Conditions](#3️⃣-conditions)
4. [Boucle For](#4️⃣-boucle-for)
5. [Boucle While](#5️⃣-boucle-while)
6. [Random](#6️⃣-random)
7. [Projet Final – Jeu Complet](#-projet-final--jeu-complet)

---

## 1️⃣ Variables

### 📌 Cours

Une variable stocke une valeur.

```python
age = 14
nom = "Ali"
note = 15.5
```

**Types principaux :**

| Type | Exemple |
|------|---------|
| `int` | `14` |
| `float` | `15.5` |
| `string` | `"Ali"` |
| `bool` | `True` / `False` |

---

### 🧪 Exercice 1

Créer 4 variables : `prenom`, `age`, `matiere`, `moyenne`, puis afficher une phrase complète.

<details>
<summary>✅ Correction</summary>

```python
prenom = "Yassine"
age = 14
matiere = "Maths"
moyenne = 15.5

print("Je m'appelle", prenom)
print("J'ai", age, "ans")
print("Ma matière préférée est", matiere)
print("Ma moyenne est", moyenne)
```

</details>

---

### 🎯 Mini Challenge

Modifier l'âge et vérifier que l'affichage change.

<details>
<summary>✅ Correction</summary>

```python
age = 15
print("J'ai maintenant", age, "ans")
```

</details>

---

## 2️⃣ Input

### 📌 Cours

```python
prenom = input("Quel est ton prénom ? ")
age = int(input("Quel âge as-tu ? "))
```

> ⚠️ `input()` retourne toujours du texte → convertir avec `int()` ou `float()` si nécessaire.

---

### 🧪 Exercice 2 – Profil utilisateur

Créer un programme qui demande le prénom, l'âge et la ville, puis affiche une phrase complète.

<details>
<summary>✅ Correction</summary>

```python
prenom = input("Quel est ton prénom ? ")
age = int(input("Quel âge as-tu ? "))
ville = input("Dans quelle ville habites-tu ? ")

print("Tu t'appelles", prenom, ", tu as", age, "ans et tu habites à", ville)
```

</details>

---

### 🎯 Mini Challenge

Calculer l'année de naissance automatiquement.

<details>
<summary>✅ Correction</summary>

```python
annee_actuelle = 2025
annee_naissance = annee_actuelle - age
print("Tu es né en", annee_naissance)
```

</details>

---

## 3️⃣ Conditions

### 📌 Cours

```python
if condition:
    instruction
elif autre_condition:
    instruction
else:
    instruction
```

---

### 🧪 Exercice 3 – Analyse de note

Demander une note et afficher :
- ≥ 16 → Excellent
- ≥ 12 → Bien
- ≥ 10 → Passable
- Sinon → Insuffisant

<details>
<summary>✅ Correction</summary>

```python
note = float(input("Entre ta note : "))

if note >= 16:
    print("Excellent")
elif note >= 12:
    print("Bien")
elif note >= 10:
    print("Passable")
else:
    print("Insuffisant")
```

</details>

---

### 🎯 Mini Challenge

Ajouter deux cas supplémentaires :
- Note == 20 → "Parfait"
- Note < 5 → "Travaille plus"

<details>
<summary>✅ Correction</summary>

```python
if note == 20:
    print("Parfait")
elif note >= 16:
    print("Excellent")
elif note >= 12:
    print("Bien")
elif note >= 10:
    print("Passable")
elif note < 5:
    print("Travaille plus")
else:
    print("Insuffisant")
```

</details>

---

## 4️⃣ Boucle For

### 📌 Cours

```python
for i in range(5):
    print(i)  # Affiche 0, 1, 2, 3, 4
```

---

### 🧪 Exercice 4

Afficher les nombres de 1 à 10.

<details>
<summary>✅ Correction</summary>

```python
for i in range(1, 11):
    print(i)
```

</details>

---

### 🎯 Mini Challenge

Afficher uniquement les nombres pairs entre 1 et 20.

<details>
<summary>✅ Correction</summary>

```python
for i in range(1, 21):
    if i % 2 == 0:
        print(i)
```

</details>

---

## 5️⃣ Boucle While

### 📌 Cours

```python
x = 0
while x < 5:
    print(x)
    x += 1
```

---

### 🧪 Exercice 5 – Mot de passe

Demander un mot de passe. Tant que ce n'est pas `"python123"`, redemander.

<details>
<summary>✅ Correction</summary>

```python
mot_de_passe = ""

while mot_de_passe != "python123":
    mot_de_passe = input("Entre le mot de passe : ")

print("Accès autorisé")
```

</details>

---

### 🎯 Mini Challenge

Limiter à 3 tentatives maximum.

<details>
<summary>✅ Correction</summary>

```python
mot_de_passe = ""
tentatives = 0

while mot_de_passe != "python123" and tentatives < 3:
    mot_de_passe = input("Entre le mot de passe : ")
    tentatives += 1

if mot_de_passe == "python123":
    print("Accès autorisé")
else:
    print("Compte bloqué")
```

</details>

---

## 6️⃣ Random

### 📌 Cours

```python
import random
nombre = random.randint(1, 10)
```

---

### 🧪 Exercice 6 – Nombre mystère simple

Générer un nombre aléatoire, demander une tentative, afficher gagné ou perdu.

<details>
<summary>✅ Correction</summary>

```python
import random

nombre_secret = random.randint(1, 10)
guess = int(input("Devine le nombre : "))

if guess == nombre_secret:
    print("Bravo !")
else:
    print("Perdu ! Le nombre était", nombre_secret)
```

</details>

---

## 🎮 Projet Final – Jeu Complet

**Objectif :** Deviner un nombre entre 1 et 20 en 5 tentatives maximum avec des indices (trop grand / trop petit).

<details>
<summary>✅ Correction complète</summary>

```python
import random

nombre_secret = random.randint(1, 20)
tentatives = 0

while tentatives < 5:
    guess = int(input("Devine le nombre (entre 1 et 20) : "))
    tentatives += 1

    if guess == nombre_secret:
        print("Bravo ! Tu as trouvé en", tentatives, "tentative(s) !")
        break
    elif guess < nombre_secret:
        print("Trop petit !")
    else:
        print("Trop grand !")

if guess != nombre_secret:
    print("Perdu ! Le nombre était", nombre_secret)
```

</details>

---

### 🚀 Bonus – Pour aller plus loin

Si tu termines tôt, essaie d'ajouter :

- 🏆 **Score** selon le nombre de tentatives
- 🔄 **Rejouer** sans relancer le programme
- ⚙️ **Difficulté** : facile (1–10), difficile (1–100)
- ⏱️ **Chronomètre** pour mesurer le temps de jeu

---

## 🎯 Conseil pédagogique

> Ne regarde jamais la correction tout de suite !
>
> 1. Essaie par toi-même.
> 2. Explique ta logique à voix haute.
> 3. Corrige avec l'aide du prof.
> 4. Ensuite seulement, compare avec la correction propre.
