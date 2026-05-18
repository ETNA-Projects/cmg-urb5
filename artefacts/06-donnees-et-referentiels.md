# Artefact 06 - Données et référentiels

## Données clés

| Donnée | Description | Sources candidates | Problème actuel |
| :--- | :--- | :--- | :--- |
| Produit | Article commercialisable avec attributs logistiques | ERP, e-commerce, WMS | Attributs poids/dimensions parfois divergents |
| Client | Acheteur ou destinataire | CRM, e-commerce, ERP | Doublons et adresses divergentes |
| Commande | Engagement client validé | OMS, ERP, e-commerce | Responsabilité exacte à clarifier |
| Ligne de commande | Produit, quantité, statut | OMS, ERP, WMS | Décalages de statut |
| Stock disponible | Quantité mobilisable pour expédition | WMS, ERP | ERP comptable vs WMS terrain |
| Colis | Unité physique remise au transporteur | WMS, TMS | Identifiants parfois mal rapprochés |
| Expédition | Opération logistique de sortie | WMS, TMS, transporteur | Statuts incomplets |
| Statut livraison | État compréhensible pour client/support | TMS, transporteurs, CRM | Normalisation insuffisante |

## Questions de gouvernance des données

- Quelle application est source de vérité pour le produit ?
- Le stock disponible doit-il être porté par l'ERP, le WMS ou une vue consolidée ?
- Qui possède le statut de livraison affichable au client ?
- Comment relier commande, colis, expédition et statut transporteur ?
- Quelles données peuvent rester en copie et selon quelle fréquence de synchronisation ?

## Risques de données

| Risque | Effet métier |
| :--- | :--- |
| Stock disponible incohérent | Promesse de livraison fausse |
| Statut transporteur non normalisé | Support incapable d'expliquer un retard |
| Identifiant colis mal rapproché | Perte de traçabilité |
| Données produit divergentes | Erreur de préparation, poids ou transport |
| Corrections manuelles non tracées | Indicateurs faux et responsabilité floue |

