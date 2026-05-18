# Artefact 02 - Scénario métier : expédition

## Scénario nominal simplifié

1. Un client passe commande via le site e-commerce ou via un canal commercial.
2. La commande est validée dans l'OMS ou le module commande.
3. L'ERP confirme la facturation, les conditions commerciales et le stock comptable.
4. Le WMS reçoit une demande de préparation.
5. L'entrepôt prépare les articles.
6. Des équipements terrain peuvent scanner, peser, trier ou étiqueter les colis.
7. Le TMS ou un portail transporteur reçoit la demande de prise en charge.
8. Le transporteur récupère le colis.
9. Les statuts de livraison remontent vers le SI.
10. Le client et le service client consultent le statut.

## Variantes fréquentes

### Commande partielle

Une commande contient plusieurs articles. Certains sont disponibles, d'autres non. Les équipes doivent décider si la commande est expédiée partiellement ou attendue.

### Pic de charge

Pendant les opérations promotionnelles, le volume de commandes dépasse la capacité nominale de préparation. Certains traitements basculent vers des exports tableur et des priorisations manuelles.

### Transporteur international

Un transporteur international remonte moins de statuts que les transporteurs nationaux. Le service client a du mal à distinguer retard, douane, perte et absence de scan.

### Incident entrepôt

Un scanner ou une imprimante d'étiquettes tombe en panne. Les colis continuent parfois à sortir, mais les statuts sont saisis ou corrigés plus tard.

## Objets métier à considérer

| Objet métier | Description |
| :--- | :--- |
| Client | Acheteur ou destinataire final |
| Commande client | Demande d'achat validée ou en cours |
| Ligne de commande | Article, quantité, prix, statut |
| Produit | Article commercialisable et manipulable en logistique |
| Stock disponible | Quantité réellement mobilisable pour une commande |
| Ordre de préparation | Travail demandé à l'entrepôt |
| Colis | Unité physique expédiée |
| Expédition | Opération de remise au transporteur |
| Transporteur | Partenaire de livraison |
| Statut de livraison | État métier exploitable par client, support et supply chain |

## Flux métier à représenter

| Source | Cible | Flux métier | Données clés |
| :--- | :--- | :--- | :--- |
| Client | E-commerce | Passe commande | panier, adresse, créneau |
| E-commerce / OMS | ERP | Valide commande | commande, client, montant |
| OMS / ERP | WMS | Demande préparation | commande, lignes, priorité |
| WMS | Terrain OT | Ordonne préparation | colis, emplacement, tâche |
| Terrain OT | WMS | Confirme opération | scan, poids, anomalie |
| WMS | TMS / transporteur | Demande expédition | colis, adresse, service |
| Transporteur | TMS / portail | Remonte statut | statut, horodatage, preuve |
| TMS / portail | Service client | Publie suivi | statut, retard, motif |

## Irritants métier associés

- Le statut client ne reflète pas toujours l'état réel entrepôt.
- Le service client ne connaît pas toujours le système source du statut affiché.
- Les commandes bloquées ne sont pas toujours catégorisées.
- Les flux terrain ne sont pas tous supervisés.
- Les corrections manuelles ne sont pas visibles dans les indicateurs.

