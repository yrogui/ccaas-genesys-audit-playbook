# Méthode : revue de l'existant d'un canal Genesys Cloud

**Objectif** : dire, preuves à l'appui, ce que vit réellement un client qui contacte le centre, et ce qui risque de casser dans les semaines qui viennent.
**Durée type** : 1 à 3 jours par canal. **Livrable** : un deck court (4 à 6 slides par canal), lisible en comité.

## Principe

On ne décrit pas la configuration, on décrit **le parcours du client tel que la configuration le produit**. Chaque constat relie une preuve (un objet, une valeur, une branche) à un effet sur le client, puis à une correction.

## Les quatre étapes

| Étape | Ce qu'on fait | Sources | Sortie |
|---|---|---|---|
| **1. Cadrer** | Périmètre (pays, canaux, numéros, comptes), interlocuteurs, échéances proches (jours fériés, gels, fins de support) | Demande métier, calendrier | Liste des objets à auditer |
| **2. Collecter** | Export des flux (Archy YAML), routes d'appel, groupes d'horaires, files et membres, tables de données, intégrations, data actions | Interface d'administration, Platform API, Archy | Inventaire versionné |
| **3. Cartographier** | Redessiner le parcours en carte de décision : un losange par décision, un bloc distinct par sortie du chemin nominal | Flux exportés | Carte des horaires et du routage, carte de décision |
| **4. Qualifier** | Passer la [checklist](../checklists/genesys-cloud-audit-checklist.md), rédiger une [fiche](../templates/fiche-constat.md) par constat, prioriser par gravité et échéance | Inventaire et cartes | Constats classés, plan de correction |

## Structure du livrable (par canal)

| # | Slide | Message attendu en une phrase |
|---|---|---|
| 1 | Couverture | Périmètre, version, statut « document de travail » |
| 2 | Routage et horaires | Comment un contact arrive, et quand le canal est ouvert |
| 3 | Carte de décision | Le parcours réel, branche par branche |
| 4 | Points d'attention | 6 à 8 constats classés par gravité, avec les échéances proches mises en avant |
| 5 | Plan de correction *(option)* | Qui corrige quoi, avant quelle date |

## Règles d'écriture

- **Le titre de chaque slide est une conclusion**, pas un sujet : « Deux jours fériés tombent un vendredi et ne sont pas déclarés », plutôt que « Calendrier ».
- **Chaque constat tient en quatre éléments** : ce qui est configuré, ce que le client vit, la gravité, la correction.
- **Les chiffres viennent de la configuration**, jamais d'une estimation (« répété 99 fois, soit 2 h 40 d'attente »).
- **Ce qui marche est signalé aussi** : une revue qui ne contient que des défauts n'est pas crédible.

## Pièges fréquents

| Piège | Parade |
|---|---|
| Auditer le flux sans les tables de données qu'il lit | Toujours exporter les lignes de production des tables |
| Oublier les objets partagés entre canaux | Suivi des dépendances sur chaque groupe d'horaires et chaque file |
| Confondre la version brouillon et la version publiée d'un flux | Ne lire que la version publiée, en notant son numéro |
| Conclure sans tester | Un appel ou un message de test pour chaque constat de gravité haute |
