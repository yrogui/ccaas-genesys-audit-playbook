# Runbook d'activation : modèle

**Scénario** : [ex. perte des deux Edges du site]
**Déclencheur** : [condition observable, ex. alerte de perte des appels entrants depuis 5 min]
**Acteur qui active** : [équipe, avec un contact hors heures]
**Décideur** : [nom] · **Suppléant** : [nom]

| Phase | # | Action | Responsable | Échéance · statut |
|---|---|---|---|---|
| **Avant** (préparation) | 1 | Vérifier les accès au point de renvoi (portail, tenant, ticket opérateur) | | Avant le JJ/MM |
| | 2 | Préconfigurer les destinations de renvoi (un numéro temporaire par numéro technique) | | |
| | 3 | Router chaque numéro temporaire vers sa file, puis tester | | |
| | 4 | Valider l'affichage du numéro sortant | | |
| **Pendant** (activation) | 5 | Ouvrir l'incident chez l'intégrateur ou l'éditeur | | T0 |
| | 6 | Obtenir la décision d'activation | Décideur | T0 + 10 min |
| | 7 | Activer les renvois | | T0 + 20 min |
| | 8 | Basculer les agents en WebRTC | | T0 + 20 min |
| | 9 | Appels de test : chaque numéro arrive dans la bonne file | | T0 + 30 min |
| **Après** (retour) | 10 | Retirer les renvois une fois le service rétabli | | |
| | 11 | Contrôler le retour au chemin nominal (appels de test) | | |
| | 12 | Retour d'expérience : délais mesurés, écarts, mises à jour du runbook | | J+5 |

**Critère de succès** : 100 % des numéros testés aboutissent dans la bonne file en moins de [X] minutes après la décision.
