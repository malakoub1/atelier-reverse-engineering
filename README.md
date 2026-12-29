# Reverse Engineering avec Ghidra
**Malak OUBAHA** et **Ali ELKHAYATTE** · Atelier d’initiation en binômes

Vous allez expliquer une décision à partir d’un exécutable, puis montrer l’indice qui vous a permis de la comprendre. Les quatre programmes ont été écrits en C pour cet atelier. L’analyse peut se faire entièrement **sans les exécuter**.

## Avant de venir

1. Consultez les [prérequis officiels de Ghidra](https://github.com/NationalSecurityAgency/ghidra#install). Installez le JDK 64 bits demandé par votre version de Ghidra. Vérifiez la version de Java dans un terminal avec `java -version`.
2. Depuis les [versions officielles](https://github.com/NationalSecurityAgency/ghidra/releases), téléchargez l’archive dont le nom contient `PUBLIC` et se termine par `.zip`. Extrayez-la dans un nouveau dossier. Sous Windows, ouvrez `ghidraRun.bat`. Sous Linux ou macOS, utilisez `./ghidraRun`. Si nécessaire, indiquez le dossier du JDK.
3. Téléchargez ce kit. Sur GitHub, choisissez **Code → Download ZIP**. Extrayez le ZIP. Gardez les fichiers du dossier `programmes` ensemble. Les fichiers .exe ciblent Windows x64 et s’étudient dans Ghidra sur les autres systèmes également.
4. Créez un projet local via **File → New Project → Non-Shared Project**. Choisissez un dossier où vous pouvez écrire, puis le nom `Atelier`.
5. **Test de préparation** — Dans Ghidra, faites **File → Import File** et choisissez `00-demo.exe`. Conservez le format PE détecté. Double-cliquez sur le programme dans le projet, acceptez l’analyse automatique et attendez sa fin. Dans **Window → Defined Strings**, vérifiez que vous trouvez `Tarif reduit`, sans accent.

Si le poste bloque un fichier, laissez la protection active et prévenez les intervenants. Un support de secours est prévu. Les empreintes des fichiers se trouvent dans [SHA256SUMS.txt](SHA256SUMS.txt).

## Pendant la séance

Dans **Defined Strings**, double-cliquez sur le texte recherché pour le situer dans le **Listing**. Suivez l’adresse indiquée à côté de **XREF** pour atteindre le code qui utilise ce texte. Regardez le **Decompiler** et repérez la décision qui conduit à ce message. Si le panneau manque, ouvrez **Window → Decompiler**. Les noms générés peuvent varier.

### Challenge 01 · Le secret caché — 10 min

Importez `01-secret.exe`. Un observatoire cherche à identifier une sonde. Quel nom exact déclenche le message `Signal recu` ?

- Trouvez le nom et le passage qui le compare à la saisie.
- Notez une adresse utile et expliquez le résultat qui valide la comparaison.
- Proposez une saisie très proche qui échouerait. Justifiez votre prédiction.

<details><summary>Indice si vous êtes bloqués</summary>

Partez du message de succès, puis remontez à l’appel qui compare deux textes. Suivez les deux arguments de cet appel. Le texte affiché et le texte attendu jouent des rôles différents.

</details>

### Challenge 02 · La logique mystérieuse — 15 min

Inversez les rôles. Importez `02-logique.exe`. Quel canal entre 10 et 99 provoque le message `Canal confirme` ?

- Distinguez la vérification du format et le calcul qui sélectionne le canal.
- Retrouvez l’équation puis résolvez-la. Indiquez l’adresse de la comparaison.
- Vérifiez le résultat à la main, puis faites le même calcul pour un canal voisin.

<details><summary>Indice si vous êtes bloqués</summary>

Cherchez la référence au message de succès et ouvrez la fonction appelée avant la décision. Pour les constantes précédées de 0x, pensez à la base 16. Un décalage à gauche de deux bits multiplie ici une valeur par quatre.

</details>

Copiez la [fiche de réponses](Fiche-reponses.md) dans votre éditeur ou répondez sur papier. Une réponse doit toujours être accompagnée d’une preuve.

### Challenge 03 · Le morpion — à la maison

Le [sujet du devoir](Devoir-Morpion.md) précise les deux positions à étudier et les éléments attendus. Utilisez `03-morpion.exe`.

[Guide de prise en main de Ghidra](https://github.com/NationalSecurityAgency/ghidra/blob/master/GhidraDocs/GhidraClass/Beginner/Introduction_to_Ghidra_Student_Guide.html)
