# Challenge 03 · Comment le morpion reconnaît-il une victoire ?
**Travail à la maison** · Fichier `programmes/03-morpion.exe` · Durée indicative de 45 à 60 min

Le morpion est un jeu console pour deux personnes. X commence. Les joueurs choisissent à tour de rôle une case libre entre 1 et 9. Une case déjà prise est refusée. Vous pouvez étudier le programme sans le lancer.

## Votre enquête

1. Importez le fichier dans Ghidra. Partez de `Victoire de X`. Dans quelle fonction ce message est-il affiché ? Quel appel lui fournit le résultat de la partie ?
2. Ouvrez la fonction qui recherche une victoire. Donnez son adresse et proposez un nom plus clair. Expliquez comment une case de la grille est représentée en mémoire.
3. Réécrivez en pseudo-code les vérifications du programme. Indiquez ce que la fonction renvoie si personne n’a gagné. Comment évite-t-elle de compter trois cases vides comme une victoire ?
4. Appliquez votre pseudo-code aux grilles A et B. Pour chacune, indiquez les cases décisives ou le test qui échoue, la valeur renvoyée et ce que fait le programme ensuite.

```text
Numéros           Grille A          Grille B

1 | 2 | 3         X | O | ·         X | O | X
--+---+--         --+---+--         --+---+--
4 | 5 | 6         · | X | ·         · | X | ·
--+---+--         --+---+--         --+---+--
7 | 8 | 9         O | · | X         O | · | ·
```

Le point représente une case libre. Les coups successifs sont 1, 2, 5, 7, 9 pour A et 1, 2, 5, 7, 3 pour B.

## Rendu

Remettez un **PDF de deux pages maximum**. La première page doit comporter deux captures lisibles et annotées de Ghidra, l’une montrant l’appel et l’autre une vérification dans la fonction. Réservez la seconde au pseudo-code et aux deux grilles commentées. Inscrivez vos noms. Suivez les consignes de l’enseignant pour la remise.

| Critère proposé | Points |
|---|---:|
| Chemin suivi depuis le message et deux captures probantes | 3 |
| Représentation des cases et pseudo-code fidèle au programme | 4 |
| Prédictions justifiées pour A et B | 3 |

Une description générale des règles du morpion ne suffit pas. Citez des éléments observés dans le fichier fourni.
