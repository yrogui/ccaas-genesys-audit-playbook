# Fiche de constat

Une fiche par constat. Elle doit pouvoir être lue seule, en comité, sans le reste du livrable.

| Champ | Contenu |
|---|---|
| **ID** | `LNG-01` (référence à la [checklist](../checklists/genesys-cloud-audit-checklist.md)) |
| **Titre** | Une conclusion en une ligne : « La logique bilingue ne se déclenche jamais » |
| **Gravité** | Haute · Moyenne · Basse |
| **Échéance** | Date à laquelle le défaut produira un effet (jour férié, campagne, gel), ou « permanent » |
| **Ce qui est configuré** | L'objet, la valeur, la branche : vérifiable par n'importe qui |
| **Ce que vit le client** | L'effet concret, en une ou deux phrases |
| **Preuve** | Capture, extrait d'export, appel de test (date, heure, résultat) |
| **Correction** | L'action, l'objet modifié, le test qui la valide |
| **Responsable** | Une personne ou une équipe, pas « l'IT » |
| **Statut** | Ouvert · En cours · Corrigé · Accepté (risque assumé par écrit) |

## Exemple

| Champ | Contenu |
|---|---|
| ID | CAL-01 |
| Titre | Les deux jours fériés de fin d'année ne sont pas déclarés |
| Gravité | Haute |
| Échéance | Le premier jour férié tombe dans 12 jours |
| Ce qui est configuré | Le groupe d'horaires du pays ne contient qu'un planning férié, pour un autre jour |
| Ce que vit le client | Il appelle un jour férié, entre dans une file sans agents et attend jusqu'à la fin de la boucle |
| Preuve | Export du groupe d'horaires, liste des plannings fériés |
| Correction | Déclarer les jours fériés de l'année ; appel de test avec une date simulée |
| Responsable | Équipe d'administration de la plateforme |
| Statut | Ouvert |
