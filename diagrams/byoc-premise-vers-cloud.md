# BYOC Premise ou BYOC Cloud : architecture de référence

## Avant : BYOC Premise

La voix entre par un opérateur, passe par un SBC et des Edges installés sur site, puis rejoint Genesys Cloud. Les Edges sont des équipements physiques, avec un cycle de vie matériel.

```mermaid
flowchart LR
    C[Clients] --> OP[Opérateur<br/>numéros publics]
    OP --> SBC[SBC<br/>sur site]
    SBC --> E1[Edge 1<br/>sur site]
    SBC --> E2[Edge 2<br/>sur site]
    E1 & E2 --> GC[Genesys Cloud<br/>routage · files]
    GC --> AG[Conseillers<br/>téléphones ou WebRTC]
    classDef onprem fill:#FAFAF7,stroke:#5C6470,color:#0B0F14;
    classDef cloud fill:#0F2A44,stroke:#0F2A44,color:#FAFAF7;
    class SBC,E1,E2 onprem; class GC cloud;
```

## Après : BYOC Cloud

L'opérateur raccorde un trunk SIP directement à Genesys Cloud. Il n'y a plus d'Edge sur site, et la redondance est portée par la plateforme et par l'opérateur.

```mermaid
flowchart LR
    C[Clients] --> OP[Opérateur compatible<br/>trunk SIP]
    OP -->|TLS / SRTP| GC[Genesys Cloud<br/>media cloud · routage · files]
    GC --> AG[Conseillers<br/>WebRTC]
    classDef cloud fill:#0F2A44,stroke:#0F2A44,color:#FAFAF7;
    class GC cloud;
```

## Questions de cadrage, pays par pays

| Domaine | Question | Pourquoi elle bloque |
|---|---|---|
| Opérateur | L'opérateur actuel sait-il livrer un trunk compatible BYOC Cloud ? | Sinon : changement d'opérateur, et portabilité des numéros |
| Réglementation | Le pays impose-t-il un ancrage local de la voix ou des numéros ? | Peut interdire ou retarder la bascule |
| Réseau | Débit, latence et QoS vers la région cloud, depuis les postes WebRTC ? | La qualité de la voix dépend du réseau des conseillers |
| Numéros | Portabilité, délais, numéros temporaires pour la transition ? | Chemin critique du planning |
| Sortant | Affichage du numéro et routage d'urgence ? | Obligations légales par pays |
| Continuité | Que se passe-t-il si un Edge tombe *avant* la bascule ? | Voir la [méthode PCA](../method/02-pca-telephonie.md) |

Règle de pilotage : **ne migrer un pays qu'une fois ses prérequis réseau et la compatibilité de son opérateur réellement validés.**
