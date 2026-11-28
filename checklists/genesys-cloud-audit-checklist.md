# Checklist d'audit Genesys Cloud : constats types

Les défauts de configuration les plus fréquents dans une revue de l'existant voix et digital. Pour chacun : comment le détecter (interface et API), ce qu'il change pour le client, comment le corriger et le tester.

**Gravité.** **Haute** : modifie ce que vit le client ou ouvre un risque d'indisponibilité. **Moyenne** : dégrade l'expérience ou la supervision. **Basse** : hygiène, dette de configuration.

> Chaque constat est générique : il ne décrit aucun client. Endpoints : Genesys Cloud Platform API v2.

---

## 1. Horaires et calendriers (CAL)

| ID | Constat | Gravité | Détection | Impact client | Correction · test |
|---|---|---|---|---|---|
| CAL-01 | **Calendrier des jours fériés incomplet** : seuls un ou deux jours sont déclarés pour l'année | Haute | Architect › Schedule Groups › *Holiday schedules* · `GET /api/v2/architect/schedulegroups` puis `GET /api/v2/architect/schedules/{id}` | Les jours fériés tombant en semaine sont traités comme ouvrés : appels en file sans agents, attente sans fin | Déclarer l'année complète par pays · appel test à la date simulée |
| CAL-02 | **Plage exceptionnelle inversée** : une fermeture anticipée codée comme une fermeture *pendant* la journée | Haute | Comparer l'intention métier (« fermer à 17 h ») aux bornes `start`/`end` du planning | Le canal est fermé en journée puis rouvert en fin de journée : l'inverse de l'effet voulu | Corriger les bornes · vérifier la séquence ouvert → fermé sur la journée |
| CAL-03 | **Groupe d'horaires partagé entre canaux** sans que ce soit documenté (voix et WhatsApp, par exemple) | Moyenne | `GET /api/v2/architect/schedulegroups` + dépendances · `GET /api/v2/architect/dependencytracking/consumingresources` | Une correction voix modifie aussi le digital ; un défaut de calendrier touche les deux canaux | Documenter le couplage ou séparer les groupes · tester chaque canal |
| CAL-04 | **Fuseau horaire du groupe différent du pays servi** | Moyenne | Champ `timeZone` du groupe d'horaires | Décalage d'une ou plusieurs heures, notamment aux changements d'heure | Aligner sur le fuseau IANA du pays · tester autour du changement d'heure |
| CAL-05 | **Groupe d'urgence jamais testé** ou absent | Moyenne | `GET /api/v2/architect/emergencygroups` (champ `enabled`, flux associés) | Impossible de fermer le canal en urgence en moins d'une minute | Créer la procédure d'activation · test d'activation chronométré |

## 2. Routage et files (ROU)

| ID | Constat | Gravité | Détection | Impact client | Correction · test |
|---|---|---|---|---|---|
| ROU-01 | **Objets de test en production** : file `TST_*`, ligne de test dans une table de données, flux brouillon branché | Haute | Recherche par préfixe : `GET /api/v2/routing/queues?name=*TST*` · lignes de `GET /api/v2/flows/datatables/{id}/rows` | Appels ou messages envoyés vers une file sans agents ; données de test lues en production | Retirer ou isoler (division de test) · vérifier les dépendances avant suppression |
| ROU-02 | **File d'erreur = file de test** : toute erreur de flux tombe dans une file non supervisée | Haute | Action *Transfer to ACD* des branches *failure* · réglage d'erreur par défaut du flux | Les clients en erreur attendent dans une file que personne ne regarde | File d'erreur supervisée, avec des agents · provoquer une erreur volontaire |
| ROU-03 | **Priorité calculée mais jamais appliquée** : la variable est calculée, puis *Transfer to ACD* reçoit une valeur fixe | Moyenne | Lecture du flux (export Archy YAML) : le paramètre `priority` est une valeur fixe | La logique de priorisation (clients prioritaires, rappels) n'a aucun effet | Passer la variable au transfert · vérifier la priorité dans la vue de la conversation |
| ROU-04 | **Compétence ou langue requise portée par aucun agent** | Haute | Exigences du transfert comparées à `GET /api/v2/routing/queues/{id}/members` et `GET /api/v2/users/{id}/routingskills` | Interactions bloquées jusqu'au délai d'expiration de la compétence | Attribuer la compétence ou assouplir l'exigence · indicateur *Interactions waiting* |
| ROU-05 | **Boucle d'attente sans issue** : le message d'attente est répété des dizaines de fois (plusieurs heures) | Moyenne | In-Queue Flow : nombre de boucles × durée de la musique | Attente sans limite, sans proposition de rappel ni de message vocal | Plafonner la durée, proposer rappel ou message vocal · test d'attente long |
| ROU-06 | **File hors horaires sans contexte** : pas d'identification, pas de fenêtre contextuelle (*screen pop*), pas de rappel des horaires | Moyenne | Branche fermée du flux : absence de recherche CRM et de données passées au transfert | L'agent reprend la demande à l'aveugle le lendemain | Identifier avant de mettre en file · vérifier les données affichées côté agent |

## 3. Langue et contenus (LNG)

| ID | Constat | Gravité | Détection | Impact client | Correction · test |
|---|---|---|---|---|---|
| LNG-01 | **Codes de langue incompatibles** : la détection renvoie un code ISO 639-1 (`es`, `en`) alors que la table attend une locale (`es-mx`, `en-us`) | Haute | Comparer la sortie de la détection de langue aux clés de la table de données | La branche multilingue ne se déclenche jamais : tous les clients reçoivent la langue par défaut | Normaliser les codes (ou indexer la table sur ISO 639-1) · test dans chaque langue |
| LNG-02 | **Branches fermées ou fériées monolingues**, alors que la branche ouverte est multilingue | Moyenne | Lecture des messages de chaque branche | Le client qui écrit en anglais reçoit la fermeture en espagnol | Même logique de langue sur toutes les branches |
| LNG-03 | **Textes croisés** : la variable est alimentée par la mauvaise colonne (le texte en langue A est envoyé au client en langue B) | Haute | Correspondance entre colonnes de la table et variables du flux | Le jour où la fermeture exceptionnelle est activée, tous les clients reçoivent le mauvais texte | Corriger la correspondance · tester l'activation de la fermeture exceptionnelle |
| LNG-04 | **Message d'attente unique** puis silence ou fin de conversation | Moyenne | In-Queue Flow digital | Le client ne sait pas si sa demande a été prise en compte | Séquence de messages d'attente, avec une estimation si disponible |

## 4. Intégrations (INT)

| ID | Constat | Gravité | Détection | Impact client | Correction · test |
|---|---|---|---|---|---|
| INT-01 | **Recherche CRM avec un délai d'expiration long** (60 s) dans le parcours appelant | Moyenne | Paramètre `timeout` de l'action *Call Data Action* | Silence d'une minute pour l'appelant si le CRM répond lentement | Délai de 3 à 5 s, puis parcours dégradé · simuler un CRM lent |
| INT-02 | **Branche *failure* d'une data action non câblée** | Moyenne | Export Archy : sorties `failure` / `timeout` vers *Disconnect* ou absentes | Coupure de l'appel au premier incident d'intégration | Câbler un parcours dégradé (mise en file sans contexte) |
| INT-03 | **Compte ou intégration introuvable** : le flux envoie des textes techniques vides puis déconnecte | Moyenne | Branche *not found* du flux d'entrée digital | Le client reçoit un message vide, ou rien | Texte de repli lisible et mise en file par défaut |

## 5. Conformité (CNF)

| ID | Constat | Gravité | Détection | Impact client | Correction · test |
|---|---|---|---|---|---|
| CNF-01 | **Logique de consentement à l'enregistrement** ambiguë : choix par défaut, échantillonnage, opposition | Moyenne | Menus de consentement et réglages d'enregistrement (*Policies*) | Risque de non-conformité selon le pays | Valider avec le DPO local · test de chaque choix du menu |
| CNF-02 | **Données personnelles dans les noms d'objets ou les tables** (numéros, noms) | Moyenne | Revue des tables de données et des journaux d'exécution | Exposition hors du périmètre prévu | Minimiser, purger, restreindre les divisions |

## 6. Hygiène de configuration (HYG)

| ID | Constat | Gravité | Détection | Impact client | Correction · test |
|---|---|---|---|---|---|
| HYG-01 | **Configuration orpheline** : flux non publiés, versions brouillon, objets sans dépendance | Basse | `GET /api/v2/flows` (comparer `publishedVersion` et `checkedInVersion`) · suivi des dépendances | Dette, risque d'erreur au prochain changement | Archiver après vérification des dépendances |
| HYG-02 | **Nommage et divisions incohérents** | Basse | Liste des objets par division : `GET /api/v2/authorization/divisions` | Droits trop larges, recherche difficile | Convention de nommage `[PAYS]-[CANAL]-[OBJET]` · réattribution des divisions |
| HYG-03 | **Colonnes de tables jamais lues** | Basse | Colonnes de la table comparées aux références dans les flux | Maintenance de données inutiles | Supprimer ou documenter |

## 7. Téléphonie et continuité (TEL)

| ID | Constat | Gravité | Détection | Impact client | Correction · test |
|---|---|---|---|---|---|
| TEL-01 | **Point unique de défaillance** : un seul opérateur, un seul Edge, un seul SBC | Haute | `GET /api/v2/telephony/providers/edges` · trunks : `GET /api/v2/telephony/providers/edges/trunks` | Une panne rend le centre de contact injoignable | Redondance, ou PCA documenté (voir [méthode PCA](../method/02-pca-telephonie.md)) |
| TEL-02 | **Matériel en fin de support sans plan de continuité** | Haute | Inventaire des Edges et calendrier éditeur | Aucun remplacement possible en cas de panne | Accélérer la bascule cloud ou mettre en place un PCA testé |
| TEL-03 | **Affichage du numéro sortant non vérifié** après un changement de trunk | Moyenne | Paramètres *Caller ID* du trunk et du site · appel sortant de test | Appels sortants refusés ou affichés comme inconnus | Test d'appel sortant vers mobile et fixe dans chaque pays |

---

## Utiliser cette checklist

1. **Collecter** : exporter les flux (Archy), les groupes d'horaires, les files, les tables de données et les intégrations.
2. **Passer chaque ligne** : noter conforme, constat ou non applicable.
3. **Qualifier** chaque constat avec la [fiche de constat](../templates/fiche-constat.md) : gravité, preuve, impact, correction, responsable.
4. **Prioriser** : constats de gravité haute à échéance proche en premier (un jour férié dans les deux semaines passe devant tout le reste).
