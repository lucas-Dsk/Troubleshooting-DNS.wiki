# Troubleshooting DNS 3

- **Auteur(s)** : Desbeek Lucas
- **Date** : 24/11/2025
- **Usage des IAGs** : mise en forme uniquement.

---

# 1. Bug Report

## Description du système
*(OS, version, services DNS, rôle des machines...)*
- 
- 

## Circonstances d’apparition du bug
*(Étapes, contexte, commandes menant au problème)*
- 
- 
<img width="628" height="441" alt="image" src="https://github.com/user-attachments/assets/2d5e9b51-3a0f-4544-acd0-75adea411692" />

## Bug observé
*(Résultat obtenu vs résultat attendu)*

<img width="807" height="396" alt="image" src="https://github.com/user-attachments/assets/e5581d7f-23c0-4e75-aa16-d019ef47d9ab" />

<img width="683" height="203" alt="image" src="https://github.com/user-attachments/assets/3f2bb47e-375b-4594-a707-f433f93c9ec0" />


---

# 2. Collecte des symptômes

<img width="807" height="396" alt="image" src="https://github.com/user-attachments/assets/e5581d7f-23c0-4e75-aa16-d019ef47d9ab" />

<img width="683" height="203" alt="image" src="https://github.com/user-attachments/assets/3f2bb47e-375b-4594-a707-f433f93c9ec0" />

<img width="563" height="577" alt="image" src="https://github.com/user-attachments/assets/b71b437e-2ec0-47f6-ac11-ca456b757f24" />

Pour chaque outil utilisé :

## Outil :
**Machine utilisée :**  
**Commande / paramètres :**

**Output attendu :**  
*(Ce qui devrait se produire normalement)*

**Output obtenu :**  
*(Copie de l’output ou capture)*

**Analyse / déduction :**  
*(Comparaison attendu / obtenu + interprétation)*

---

### Liste des outils utilisables
- Wireshark  
- netstat  
- logs du/des services concernés  
- ping  
- traceroute  
- ip a  
- dig / nslookup  
- nmap  
- affichage fichiers systèmes  
- etc.

---

# 3. Identification et description du problème

Sur base des indices récoltés dans la section précédente, vous devez pouvoir formuler **une hypothèse expliquant le bug observé**.

- Faites une **synthèse des symptômes**.
- Décrivez **l’hypothèse la plus probable**, en établissant un lien clair entre :
  - ce qui était attendu,
  - ce que vous avez obtenu,
  - les indices observés.

Votre hypothèse doit être logique et étayée.

### Exemple fictif fourni par le professeur (non technique)
> Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.  
> J'investigue et récolte un indice : mon fils a du chocolat sur le visage.  
> Hypothèse : mon fils a mangé le chocolat.  
> (Le lien entre l’indice et l’hypothèse est évident.)

Sur base de votre hypothèse, identifiez **la configuration probablement incorrecte** (fichiers, services, zones DNS, paramètres…).

---

# 4. Proposition de solution

Une fois le problème identifié, il faut **proposer et appliquer la correction**.

## Changements effectués
*(Modifications apportées au système pour corriger le bug)*  
-

## Validation de la résolution
Prouvez que le bug est résolu :
