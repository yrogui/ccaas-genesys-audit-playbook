# Méthode : plan de continuité téléphonique (PCA) d'un centre de contact

**Cas d'usage** : un composant de la chaîne téléphonique situé sur site (SBC, Edge, autocommutateur) devient un point unique de défaillance. Il est en fin de support, sans redondance, ou une période de gel interdit toute intervention lourde. Il faut garantir que les clients puissent encore joindre le centre.

## Principe commun

> En cas de panne, les numéros publics sont **renvoyés en amont de la panne** vers des **numéros temporaires hébergés dans le cloud**, routés vers les mêmes files. Les agents basculent sur un poste logiciel (WebRTC). Le client compose toujours le même numéro.

```mermaid
flowchart LR
    C[Client] --> OP[Opérateur<br/>numéros publics]
    OP --> SBC[SBC / téléphonie<br/>sur site]
    SBC --> EDGE[Edge<br/>sur site]
    EDGE --> GC[Genesys Cloud<br/>files]
    OP -. renvoi activé en cas de panne .-> TMP[Numéros temporaires<br/>hébergés cloud]
    TMP --> GC
    classDef risk fill:#FAFAF7,stroke:#A43B2E,stroke-dasharray:4 3,color:#0B0F14;
    classDef cloud fill:#0F2A44,stroke:#0F2A44,color:#FAFAF7;
    classDef alt fill:#FAFAF7,stroke:#8B5A2B,color:#0B0F14;
    class SBC,EDGE risk; class GC cloud; class TMP alt;
```

## Les six étapes

| Étape | Question | Livrable |
|---|---|---|
| **1. Qualifier le risque** | Quel composant, quelle échéance, quelle probabilité, quel impact ? | Une slide « Pourquoi un PCA » |
| **2. Cartographier par site** | Pour chaque pays : qui peut renvoyer les numéros, et comment ? | Synthèse par site (tableau ci-dessous) |
| **3. Concevoir le contournement** | Point de renvoi, numéros temporaires, routage vers les files, bascule des agents | Un schéma par scénario, avec ses prérequis |
| **4. Écrire les runbooks** | Qui fait quoi, avant, pendant et après | Un [runbook](../templates/runbook.md) par scénario |
| **5. Gouverner** | Qui décide d'activer, et sous quelle autorité pendant un gel ? | Procédure en 5 temps, décideur nommé et suppléant |
| **6. Tester** | Le renvoi fonctionne-t-il, et en combien de temps ? | Test chronométré, appels reçus dans la bonne file |

## Typologie des contournements

| Capacité de renvoi constatée | Acteur qui active | Délai typique | Remarque |
|---|---|---|---|
| Portail opérateur en libre-service | Équipe support interne | Minutes | Le plus robuste : à privilégier |
| Téléphonie locale (tenant de collaboration, IPBX) | IT local | Dizaines de minutes | Dépend de la disponibilité de l'IT local hors heures |
| Renvoi par l'opérateur, sur demande | Opérateur, sur ticket | Heures | Faire valider la procédure et le délai **avant** la crise |
| Aucun renvoi possible (opérateur unique, pas de numéros cloud locaux) | — | — | Décision de direction : accepter le risque, ou accélérer la bascule vers un trunk cloud |

## Gouvernance d'activation

```mermaid
flowchart LR
    D1[1. Détecter<br/>alertes · supervision<br/>remontée terrain] --> D2[2. Décider<br/>décideur nommé]
    D2 --> D3[3. Activer<br/>renvoi + WebRTC]
    D3 --> D4[4. Contrôler<br/>appels test]
    D4 --> D5[5. Revenir<br/>retrait du renvoi]
    classDef s fill:#FAFAF7,stroke:#0F2A44,color:#0B0F14;
    class D1,D2,D3,D4,D5 s;
```

- **Un décideur nommé et un suppléant joignable hors heures.** Sans eux, le PCA ne s'active pas la nuit.
- **Faire reconnaître l'activation comme une intervention d'urgence autorisée** pendant une période de gel, avant que le gel commence.
- **Le retour arrière fait partie du plan** : retrait du renvoi, contrôle, et communication de fin d'incident.

## Décisions à faire prendre

1. Valider le principe et le budget (numéros temporaires, abonnements).
2. Nommer le décideur et valider l'exception au gel.
3. Pour chaque site sans contournement : accepter le risque par écrit, ou financer l'alternative.
