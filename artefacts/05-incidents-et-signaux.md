# Artefact 05 - Incidents et signaux faibles

## Journal d'incidents fictif

| ID | Moment | Signal | Impact | Systèmes cités | Indice de cause |
| :--- | :--- | :--- | :--- | :--- | :--- |
| INC-001 | Pic promotionnel | 312 commandes prêtes trop tard | Retards client et surcharge support | OMS, ERP, WMS | Batch ERP -> WMS saturé |
| INC-002 | Lundi matin | Statut "expédié" affiché alors que colis encore en entrepôt | Réclamations client | WMS, TMS, CRM | Décalage entre statut métier et statut transport |
| INC-003 | International | Colis bloqués sans motif lisible | Support incapable de qualifier douane/retard/perte | TMS, transporteur B | Statuts partenaires peu normalisés |
| INC-004 | Entrepôt | Imprimante étiquette hors service | Saisie manuelle et retard préparation | WMS, Gateway OT | Équipement OT non supervisé |
| INC-005 | Clôture comptable | Écart stock ERP / stock terrain | Corrections manuelles | ERP, WMS, exports | Synchronisation différée et corrections hors outil |
| INC-006 | Service client | Commandes bloquées sans owner clair | Escalade lente | CRM, OMS, WMS, TMS | Responsabilité applicative floue |

## Signaux faibles

- Les équipes support tiennent un fichier séparé des commandes "à surveiller".
- Certains flux ne sont connus que par une personne de l'équipe intégration.
- Les statuts transporteurs sont parfois traduits manuellement pour le service client.
- Les tableaux de bord supply chain arrivent souvent trop tard pour corriger l'opération du jour.
- Les incidents terrain sont traités par téléphone avant d'être visibles dans un outil IT.
- Les décisions de priorité pendant les pics ne sont pas historisées.

## Premières hypothèses à tester

| Hypothèse | À vérifier dans le dossier |
| :--- | :--- |
| La latence ERP/WMS contribue aux retards | Matrice de flux, exigences stock, roadmap |
| La donnée statut livraison n'a pas de source de vérité claire | Référentiels, flux transporteurs, cible applicative |
| La supervision actuelle ne couvre pas les impacts métier | Vue technique, supervision, zoom système |
| Les systèmes OT sont critiques mais mal gouvernés | Registre, vue technique, risques |
| Les contournements manuels masquent la dette applicative | Diagnostic, registre, trajectoire |

