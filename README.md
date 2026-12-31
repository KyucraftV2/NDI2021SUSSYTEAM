# NDI2021SUSSYTEAM — Les Sauveteurs du Dunkerquois

![PHP](https://img.shields.io/badge/langage-PHP-777BB4?logo=php&logoColor=white)
![Contexte](https://img.shields.io/badge/contexte-Nuit%20de%20l'Info%202021-0b3d91)
![Base de données](https://img.shields.io/badge/BDD-MySQL%20(PDO)-4479A1?logo=mysql&logoColor=white)
![Statut](https://img.shields.io/badge/statut-projet%20archivé-lightgrey)

Site web réalisé par l'équipe « SUSSYTEAM » lors de la **Nuit de l'Info 2021**. Il rend hommage aux sauveteurs en mer du Dunkerquois (de Bray-Dunes à Grand-Fort-Philippe) et permet de consulter les sauveteurs, les bateaux et les naufragés enregistrés dans une base de données.

> **Projet archivé** : ce dépôt est conservé à titre de trace de l'événement et n'est plus maintenu.

## Fonctionnalités

- Page d'accueil de présentation (texte d'hommage, citations, informations sur la SNSM de Dunkerque, images).
- Listes triées des **sauveteurs** (`list-sauveteurs.php`), des **bateaux** (`list-bateaux.php`) et des sauvetages/victimes (`list-naufrages.php`), lues dans la base via PDO.
- Barres de recherche avec pages de résultats (`result-sauveteur.php`, `result-bateau.php`, `result-naufrage.php`) ; la recherche de sauveteur filtre par nom ou prénom exact.
- Formulaire de signalement d'un naufragé (`form_add_naufrage.html` → `add_naufrage.php`), qui insère une entrée dans la table `NAUFRAGES` (le formulaire indique que les informations seront vérifiées par un administrateur).
- Bouton « Mode sombre » (`script.js`).

Le code est un prototype réalisé en une nuit : certaines pages sont incomplètes ou incohérentes (par exemple des liens de navigation pointant vers des pages `.html` absentes du dépôt, et des requêtes de recherche qui ne correspondent pas toujours au schéma).

## Technologies

- PHP (accès base de données via `PDO` / MySQL)
- HTML5, CSS (`css/style.css`), JavaScript (bascule du thème sombre)
- SQL : schéma dans `BDD/script-create.sql` (tables `SAUVETEURS`, `SAUVETAGES`, `BATEAUX`, `NAUFRAGES`, `Participer`, `Concerner`)

## Structure du dépôt

```
.
├── page_accueil.html          # Page d'accueil
├── list-sauveteurs.php        # Liste des sauveteurs
├── list-bateaux.php           # Liste des bateaux
├── list-naufrages.php         # Liste des sauvetages / victimes
├── result-sauveteur.php       # Résultats de recherche (sauveteurs)
├── result-bateau.php          # Résultats de recherche (bateaux)
├── result-naufrage.php        # Résultats de recherche (naufragés)
├── form_add_naufrage.html     # Formulaire de signalement
├── add_naufrage.php           # Traitement du formulaire
├── footer.html                # Pied de page
├── script.js                  # Mode sombre
├── css/style.css              # Styles
├── images/                    # Illustrations
└── BDD/script-create.sql      # Création des tables
```

## Installation et lancement

Le dépôt ne contient pas de documentation d'installation ; voici ce qui se déduit des fichiers :

1. Disposer d'un serveur web avec PHP et l'extension PDO MySQL.
2. Créer une base MySQL et y exécuter `BDD/script-create.sql`.
3. Les pages PHP contiennent actuellement les paramètres de connexion d'un serveur d'établissement (dans l'appel `new PDO(...)`). Il faut les remplacer par ceux de votre propre base, idéalement en les sortant du code.
4. Servir le dossier et ouvrir `page_accueil.html`.

## Auteurs

D'après l'historique Git, ont contribué (noms ou pseudos GitHub) : **DrKureha_Heir**, **Skydowz**, **Skyflooze**, **JoraxTV**, **Kyucraft** et **Imanassy**.

## Statut

Projet archivé, réalisé dans le cadre de la Nuit de l'Info 2021. Aucune maintenance n'est prévue.
