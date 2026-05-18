# Artefact 08 - Hypothèses et zones floues

Cet artefact liste les points volontairement incomplets du scénario.

Les étudiants doivent arbitrer ces points dans leur dossier, soit en choisissant une hypothèse, soit en les gardant comme risques ou questions ouvertes.

## Zones floues à arbitrer

| Sujet | Ce qui est connu | Ce qui reste à décider |
| :--- | :--- | :--- |
| OMS | Un module ou outil de commande existe probablement entre e-commerce et ERP | Est-ce une application autonome, un module e-commerce ou une capacité de l'ERP ? |
| Source de vérité produit | ERP et WMS manipulent les données produit | Faut-il créer/formaliser un référentiel produit cible ? |
| Stock disponible | ERP et WMS ont chacun une vision du stock | Quelle donnée sert la promesse de livraison ? |
| TMS | Un outil de transport existe mais son périmètre est flou | Est-il cible, à intégrer, à remplacer ou à compléter ? |
| Supervision | Une supervision technique existe partiellement | Faut-il ajouter supervision métier, observabilité flux, alertes run ? |
| Gateway OT | Un composant relie le terrain au WMS | Faut-il le zoomer comme système critique ? |
| Transporteurs | Les partenaires sont hétérogènes | Faut-il normaliser via TMS, API management, référentiel statuts ? |
| Fichiers manuels | Des exports sont utilisés en crise | Faut-il les supprimer, encadrer ou conserver temporairement ? |

## Hypothèses acceptables

- Définir un OMS autonome si cela aide à clarifier les responsabilités.
- Créer un référentiel produit cible si les données produit sont au coeur du diagnostic.
- Proposer une couche d'intégration ou d'événements si elle est justifiée par les flux critiques.
- Choisir le WMS, le TMS, la gateway OT ou la supervision comme système critique pour le zoom.
- Maintenir temporairement certains flux fichier dans la roadmap si leur remplacement immédiat est irréaliste.

## Hypothèses à éviter

- Supposer que tout peut être remplacé en une seule bascule.
- Supposer que tous les transporteurs fourniront une API homogène.
- Ignorer l'OT parce que le module s'appelle urbanisation SI.
- Inventer une cible cloud complète sans traiter entrepôt, réseau, sécurité et run.
- Omettre les flux manuels parce qu'ils sont "sales" ou non techniques.

