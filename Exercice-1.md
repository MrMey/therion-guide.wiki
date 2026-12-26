# Exercice 1 : Découverte de l'architecture et compilation de base

**Objectifs d'apprentissage :**
* [ ] Identifier le rôle de chaque type de fichier dans un projet Therion.
* [ ] Comprendre la structure d'un fichier de données et identifier les différents blocs.
* [ ] Comprendre comment le fichier `thconfig` orchestre la compilation.
* [ ] Lancer une compilation et localiser les documents finaux générés.

## Contexte
Contrairement aux logiciels de dessin classiques, Therion ne travaille pas sur un fichier unique : un projet est un assemblage de fichiers texte interconnectés. Avant de modifier des données ou de dessiner, il est essentiel de comprendre cette mécanique ainsi que l'organisation interne des fichiers. Dans cet exercice, vous allez explorer une structure existante, repérer les différents blocs de code, lancer le moteur de compilation et observer le résultat sans rien modifier.

## Instructions

### 1. Exploration de l'arborescence
Ouvrez le dossier du projet fourni et repérez les éléments suivants :
* **Le fichier maître (`thconfig`) :** instructions pour le compilateur (données à compiler, formats de sortie, paramètres graphiques).
* **Le fichier de référence (`.th`) :** squelette reliant l'ensemble des fichiers du projet.
* **Le fichier de données (`-topo.th`) :** mesures brutes (stations, distances, orientations).
* **Les fichiers de dessin (`-plan.th2` et `-coupe.th2`) :** informations vectorielles (parois, symboles).
* **Le dossier de sortie (`topo/`) :** emplacement où Therion écrit les documents finaux.

### 2. Analyse de la structure et des blocs
Ouvrez le fichier `.th` et le fichier `thconfig` dans un éditeur de texte (ou dans XTherion) et repérez les blocs principaux :
* **Dans `.th` :** `survey` / `endsurvey`, commandes `input`, et `centerline` / `endcenterline`.
* **Dans `thconfig` :** commande `source`, blocs `layout` / `endlayout`, et commandes `export`.

### 3. Lancement de la compilation
* Ouvrez `thconfig` dans XTherion.
* Lancez la compilation (icône d'engrenage ou `F9`).
* Surveillez la console de log en bas de la fenêtre pour vérifier l'absence d'erreur critique.

### 4. Vérification des résultats
* Ouvrez le dossier `topo/`.
* Consultez les fichiers `.pdf` générés pour vérifier le rendu.

## Résultat attendu
Vous savez distinguer les fichiers d'un projet Therion, reconnaître les blocs fondamentaux (`survey`, `centerline`, `layout`) et produire un PDF fonctionnel depuis `thconfig`.
