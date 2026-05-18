# Artefact 07 - Contraintes IT, OT, sécurité et exploitation

## Contraintes IT

- L'ERP est historique et difficile à modifier rapidement.
- Le WMS est critique pour l'activité entrepôt.
- Le TMS est partiellement dépendant de connecteurs transporteurs.
- Certains flux sont batch ou fichier pour des raisons historiques.
- La BI supply chain est utile pour le pilotage, mais pas suffisante pour l'action temps réel.

## Contraintes OT

- L'entrepôt utilise des scanners, balances, imprimantes d'étiquettes et possiblement convoyeurs ou systèmes de tri.
- Ces équipements sont reliés au WMS via une gateway ou des composants locaux.
- La documentation des flux OT est partielle.
- Les interruptions terrain ont un impact opérationnel immédiat.
- Les mises à jour doivent être planifiées hors pics d'activité.

## Contraintes sécurité

- Les flux transporteurs exposent des données client et des informations de livraison.
- Les comptes techniques historiques doivent être identifiés.
- Les flux fichier doivent être justifiés, chiffrés et supervisés.
- Les accès support au suivi de livraison doivent respecter le besoin métier.
- Les échanges IT/OT doivent être segmentés et documentés.

## Contraintes d'exploitation

- Les alertes actuelles sont surtout techniques.
- Les équipes manquent d'alertes métier sur commandes bloquées, colis sans statut ou flux en retard.
- Les responsabilités de run ne sont pas claires sur certains flux historiques.
- Les procédures de reprise sont inégales selon les applications.
- Les indicateurs doivent distinguer incident technique, incident transporteur et problème de donnée.

## Exigences non fonctionnelles candidates

| Domaine | Exigence candidate |
| :--- | :--- |
| Disponibilité | Les fonctions critiques de préparation et expédition doivent rester disponibles pendant les horaires entrepôt. |
| Traçabilité | Toute modification manuelle d'un statut ou d'un stock doit être tracée. |
| Supervision | Les flux critiques doivent produire une alerte exploitable en cas de retard ou d'échec. |
| Sécurité | Les échanges partenaires doivent être authentifiés et chiffrés. |
| Exploitabilité | Chaque flux critique doit avoir un owner de run identifié. |
| Résilience | Une panne d'équipement OT ne doit pas rendre invisible l'état des commandes impactées. |

