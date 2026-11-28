# Playbook d'audit Genesys Cloud

> La méthode de Design Authority que j'applique pour auditer un centre de contact Genesys Cloud et sécuriser sa continuité : checklist de constats types, méthode de revue de l'existant, méthode PCA téléphonie, modèles et cartes de décision.

**Segment portfolio :** CCaaS · **Auteur :** Yassine Rogui, Design Authority CX / CCaaS · [expertiax.com](https://expertiax.com)
Certifications : Genesys Cloud Implementation & Administration · AWS Cloud Practitioner · PMP

---

## Pourquoi ce dépôt

Une configuration de centre de contact peut avoir l'air saine dans l'interface et produire un mauvais parcours client : jours fériés non déclarés, langue jamais détectée, priorité calculée puis ignorée, file d'erreur que personne ne supervise. Ces défauts se répètent d'un projet à l'autre. Ce playbook les rend **détectables, chiffrables et corrigeables** en quelques jours.

## Contenu

| Dossier | Document | Usage |
|---|---|---|
| [`checklists/`](checklists) | [Checklist d'audit Genesys Cloud](checklists/genesys-cloud-audit-checklist.md) | 26 constats types, en 7 familles : détection (interface et API), impact client, correction, test |
| [`method/`](method) | [Revue de l'existant](method/01-revue-existant.md) | Auditer un canal voix ou digital en 1 à 3 jours |
| | [PCA téléphonie](method/02-pca-telephonie.md) | Garder un centre joignable quand un composant sur site devient un point unique de défaillance |
| [`templates/`](templates) | [Fiche de constat](templates/fiche-constat.md) · [Runbook](templates/runbook.md) · [ADR](templates/adr.md) | Livrables prêts à remplir |
| [`diagrams/`](diagrams) | [Carte de décision voix](diagrams/carte-decision-voix.md) · [BYOC Premise → Cloud](diagrams/byoc-premise-vers-cloud.md) | Architectures de référence, en Mermaid |

## La méthode

```mermaid
flowchart LR
    A[Cadrer<br/>périmètre · échéances] --> B[Architecturer<br/>cartographier le parcours réel]
    B --> C[Sécuriser<br/>constats · continuité]
    C --> D[Optimiser<br/>corriger · mesurer]
    classDef s fill:#FAFAF7,stroke:#0F2A44,color:#0B0F14;
    classDef k fill:#0F2A44,stroke:#0F2A44,color:#FAFAF7;
    class A,B,D s; class C k;
```

| Principe | En pratique |
|---|---|
| Décrire le parcours client, pas la configuration | Chaque constat relie un objet configuré à ce que vit le client |
| Prouver | Valeur exportée, appel de test, capture : jamais « il semble que » |
| Prioriser par échéance | Un défaut qui frappe dans deux semaines passe avant un défaut plus grave mais lointain |
| Faire décider | Chaque livrable se termine par les décisions attendues et leurs responsables |

## Exemples de livrables

Deux livrables types construits avec cette méthode, sur un client fictif (revue de l'existant voix, PCA téléphonie), sont disponibles sur demande via [expertiax.com](https://expertiax.com).

## Feuille de route

- [ ] `genesys-cloud-config-auditor` : automatiser la détection des constats de la checklist via la Platform API (développé et testé sur une organisation sandbox).

## Confidentialité

Ce dépôt ne contient **aucune donnée client**. Les constats sont des schémas génériques, observés sur la plateforme et reformulés ; les exemples sont fictifs.
