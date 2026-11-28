# Carte de décision type : appel entrant

Parcours de référence d'un appel entrant sur Genesys Cloud. Les losanges sont des décisions ; les blocs bordés de bronze sont les sorties du chemin nominal. **C'est sur ces sorties que se trouvent la plupart des constats d'audit.**

```mermaid
flowchart TD
    IN([Appel entrant<br/>numéro composé enregistré]) --> RT{Numéro connu<br/>de la table ?}
    RT -- non --> ERR[File d'erreur<br/>supervisée ?]
    RT -- oui --> SCH{Groupe d'horaires}
    SCH -- urgence --> EMG[Message de fermeture<br/>exceptionnelle]
    SCH -- férié --> HOL[Flux férié]
    SCH -- fermé --> CLO[Flux fermé<br/>rappel des horaires]
    SCH -- ouvert --> LNG[Choix de la langue<br/>sans saisie : langue par défaut]
    LNG --> REC[Consentement<br/>à l'enregistrement]
    REC --> ID{Identification CRM<br/>délai court}
    ID -- 0 contact --> Q
    ID -- 1 contact --> Q
    ID -- plusieurs --> Q
    ID -- échec / délai dépassé --> Q
    Q[Transfert vers la file<br/>langue · priorité · compétences] --> W{Attente}
    W -- agent disponible --> AG([Conseiller])
    W -- attente trop longue --> OPT[Message vocal<br/>ou rappel]

    classDef nominal fill:#FAFAF7,stroke:#0F2A44,color:#0B0F14;
    classDef exit fill:#FAFAF7,stroke:#8B5A2B,stroke-width:2px,color:#0B0F14;
    classDef end1 fill:#0F2A44,stroke:#0F2A44,color:#FAFAF7;
    class LNG,REC,Q nominal; class ERR,EMG,HOL,CLO,OPT exit; class IN,AG end1;
```

## Ce qu'il faut vérifier à chaque nœud

| Nœud | Question d'audit | Constat type |
|---|---|---|
| Numéro connu de la table | La file d'erreur est-elle supervisée ? | ROU-02 |
| Groupe d'horaires | Jours fériés complets ? Plages exceptionnelles dans le bon sens ? Groupe partagé ? | CAL-01, CAL-02, CAL-03 |
| Langue | Les codes renvoyés correspondent-ils aux clés de la table ? | LNG-01 |
| Identification CRM | Délai court ? Branche d'échec câblée ? | INT-01, INT-02 |
| Transfert vers la file | La priorité calculée est-elle transmise ? Les compétences sont-elles portées par des agents ? | ROU-03, ROU-04 |
| Attente | Durée plafonnée ? Rappel proposé ? | ROU-05 |
