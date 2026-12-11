# Sujet_Greentech, la performance énergétique des logements neufs et anciens


Projet Power BI du BUT Science des Données (2e année, IUT Lumière Lyon 2), rendu le 11/12/2026.

Dans le scénario du sujet, nous sommes GreenTech Solutions, une entreprise fictive, et Enedis nous demande un tableau de bord sur les DPE (diagnostics de performance énergétique). Nous avons choisi cette question : **est-ce que les logements neufs tiennent la promesse de la transition énergétique, et combien ça coûte à l'habitant et au réseau ?**

Nous avons pris deux villes : **Amiens** (Hauts-de-France) et **Strasbourg** (Grand Est). Elles sont dans deux régions différentes, ce qui permet de tester les rôles de sécurité par région. Leurs climats sont proches, donc les écarts entre elles ne viennent pas de la météo.

## Liens

L'application Power BI est publiée ici (connexion avec un compte univ-lyon2.fr) : https://app.powerbi.com/Redirect?action=OpenApp&appId=bd9926d6-9962-4b92-bd2f-ec1bb3d76fa7&ctid=a51a6642-5911-4306-a13c-f4731ab9c63f&experience=power-bi

La maquette est sur Canva : https://www.canva.com/design/DAHddMWCtTo/view

La vidéo de présentation est sur YouTube : https://youtu.be/-BozUwF1arc

## Ce qu'on a trouvé

Tous les chiffres sont des médianes. On a évité les moyennes parce que certains DPE portent sur un immeuble entier et faussent le calcul.

Pour les 9 680 logements neufs chauffés à l'électricité, au gaz ou au réseau de chaleur :

| Chauffage | Consommation (kWh/m²/an) | CO2 (kg/m²/an) | Facture (€/an) |
|---|---|---|---|
| Électricité | **67** | **4,8** | 424 |
| Gaz | 70 | 14,5 | 532 |
| Réseau de chaleur | 78 | 6,2 | **392** |

Aucune énergie n'est la meilleure partout. L'électricité consomme le moins et émet le moins de CO2. Pourtant, c'est le réseau de chaleur qui coûte le moins cher à l'habitant.

Un logement ancien consomme 2,4 fois plus qu'un neuf : 179 kWh/m² contre 73, sur les 161 750 logements existants étudiés.

Amiens et Strasbourg ont presque la même consommation dans le neuf (71 et 74 kWh/m²), alors que leurs logements ne se chauffent pas de la même façon. À Amiens, 40 % sont au gaz et 32 % au réseau de chaleur. À Strasbourg, 24 % sont au gaz et 44 % au réseau de chaleur. C'est donc le mode de chauffage qui fait la différence, pas la ville.

Enfin, dans les logements anciens, la chaleur part surtout par le renouvellement d'air, puis par les murs.

## Le rapport

Le rapport s'ouvre sur une page d'accueil qui mène aux cinq pages d'analyse. La première compare les modes de chauffage (électricité, gaz ou réseau de chaleur), la deuxième le neuf et l'ancien, la troisième Amiens et Strasbourg, et la quatrième les déperditions dans l'existant. La cinquième porte sur la fiabilité des données et n'est visible que par l'administrateur. Une page d'aide explique comment se servir du rapport.

Côté sécurité, il y a trois rôles : Admin, Responsable Hauts-de-France et Responsable Grand Est. Un responsable ne voit que sa région.

## Ce qu'il y a dans le dépôt

| Fichier ou dossier | Contenu |
|---|---|
| `GreenTech_DPE.pbix` | Le rapport, avec les données dedans. C'est le fichier à ouvrir. |
| `donnees/` | Les extractions ADEME compressées (`archives_gz/`) et nos tables de dimensions (`dimensions/`) |
| `docs/` | La documentation technique et la documentation fonctionnelle (en Markdown et en PDF) |

## Mettre à jour les données

Il faut d'abord décompresser les fichiers de `donnees/archives_gz/` dans `donnees/brut/`. On peut aussi y mettre de nouvelles extractions de l'API ADEME, en gardant les noms `neuf_<code insee>.csv` et `existant_<code insee>.csv`. Ensuite, dans Power BI, on met à jour le paramètre `DossierDonnees` avec le chemin du dossier `donnees`, puis on clique sur **Actualiser**.

Pour ajouter une ville, on extrait ses deux fichiers, on ajoute une ligne dans `D_Ville.csv`, puis on ajoute son code INSEE dans l'étape `Perimetre` de la requête `F_DPE`.

## Sources

Les données viennent de l'open data de l'ADEME : les DPE des logements neufs (https://data.ademe.fr/datasets/dpe02neuf) et ceux des logements existants (https://data.ademe.fr/datasets/dpe03existant). Nous les avons extraites le 10/12/2026, pour les DPE réalisés entre le 01/07/2021 et le 07/12/2026.

## Équipe

Chaque membre a tenu tour à tour les trois rôles du projet : chef de projet, UX/UI et data analyst. Le tableau indique les tâches dont chacun s'est principalement chargé.

| Membre | Tâches principales |
|---|---|
| Youssef Makhtouri | Chef de projet, modélisation, DAX et publication |
| Lilia Larbi | Maquette, charte graphique, sécurité (RLS) et vidéo |
| Urisen Hacid | Power Query, documentation, sécurité (RLS) e
