# 🧮 Point de Contrôle Algorithmique

Ce projet contient deux algorithmes écrits en pseudo-code :  
1. **Somme des éléments distincts de deux ensembles**  
2. **Produit en points (dot product) et test d’orthogonalité**

Les deux programmes utilisent :
- Des **tableaux**
- Des **boucles imbriquées**
- Des **procédures** (et fonctions)
- Une **structure claire et commentée**

---

## 📘 Problème 1 : Somme des éléments distincts

### 🎯 Objectif
Trouver la somme de tous les éléments qui apparaissent **dans un seul des deux ensembles**.

### 🧠 Description
- L’utilisateur saisit deux tableaux de nombres.  
- Le programme compare les deux pour trouver les **éléments distincts**.  
- Il calcule ensuite la **somme** de ces éléments.  

### 🧩 Concepts utilisés
- Tableaux (`ARRAY`)
- Boucles imbriquées (`FOR ... DO`)
- Booléens (`est_dans`)
- Conditions (`IF ... THEN`)

### 🧮 Exemple d’exécution
Premier tableau : [3, 1, 7, 9]
Deuxième tableau : [2, 4, 1, 9, 3]
→ Éléments distincts : 4, 7, 2
→ Résultat : 13


### 🧱 Structure du code
- Lecture des deux tableaux (`Read`)
- Double boucle pour comparer les valeurs
- Ajout à la somme des éléments non communs
- Affichage du résultat (`Write`)

---

## ⚙️ Problème 2 : Produit en points (dot product)

### 🎯 Objectif
Calculer le **produit scalaire** de deux vecteurs `v1` et `v2`  
et déterminer s’ils sont **orthogonaux** (produit scalaire = 0).

### 🧠 Description
- L’utilisateur saisit deux vecteurs de même taille.  
- Une **procédure** ou une **fonction** calcule le produit scalaire.  
- Si le résultat est nul, les vecteurs sont **orthogonaux**.  

### 🧩 Concepts utilisés
- Tableaux (`ARRAY`)
- Boucles (`FOR`)
- Passage de paramètres par valeur et par référence (`VAR`)
- Conditions (`IF ... THEN`)

### 💡 Exemple d’exécution
v1 = [2, -1, 0]
v2 = [1, 2, 0]
→ Produit scalaire = 0
→ Les vecteurs sont orthogonaux.

## 👩‍💻 Auteur
Projet réalisé par Bouzidi Sabrine 

