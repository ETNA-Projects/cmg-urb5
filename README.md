# CMG-URB5 — Urbanisation d'une supply chain

> Dossier d'urbanisation du SI d'expédition pour l'entreprise fictive **Généric**, dans le cadre du module CMG-URB5.

## Contexte

Généric est une entreprise française qui conçoit, fabrique et commercialise des produits physiques. Depuis trois ans, sa vente directe e-commerce et son activité internationale progressent fortement, mais son SI supply chain — construit par ajouts successifs — ne tient plus la promesse client en régime perturbé : flux ERP↔WMS en batch, statuts transporteurs non normalisés, Gateway OT opaque, contournements manuels en pic.

Ce dossier propose une **trajectoire d'urbanisation** sur le périmètre **expédition**, couvrant le métier, le fonctionnel, l'applicatif, le technique, un zoom système et un schéma directeur.

## Mode de lecture

Le dossier se lit dans l'ordre des sections de `dossier-urbanisation.md`, qui suit la logique d'une démarche d'urbanisation : du cadrage vers la cible, puis vers la trajectoire. Chaque section répond à une question précise et alimente la suivante.

Selon le profil du lecteur, plusieurs chemins de lecture sont possibles. Un membre du **comité métier/IT** peut se concentrer sur les sections 0 (cadrage), 1 (besoin), 3 (cible applicative) et 6 (roadmap). Un lecteur **IT/architecture** trouvera l'essentiel dans les sections 2 à 5. Un lecteur **sécurité/exploitation** trouvera ses sujets en section 4 et dans le zoom de la section 5. Les `registre-applications.csv` et `matrice-flux.csv` sont des annexes opérationnelles destinées aux équipes intégration et run.

Toutes les hypothèses sont explicites dans la section 0.5, et tous les arbitrages applicatifs sont justifiés en section 3.

## Livrables

| Fichier | Contenu | Statut |
| :--- | :--- | :--- |
| [`dossier-urbanisation.md`](./dossier-urbanisation.md) | Dossier principal (sections 0 à 6) | Sections 0 et 1 livrées |
| [`registre-applications.csv`](./registre-applications.csv) | Inventaire applicatif cible | À produire (étape 3) |
| [`matrice-flux.csv`](./matrice-flux.csv) | Flux et interconnexions cibles | À produire (étape 3) |
| [`roadmap.md`](./roadmap.md) | Trajectoire de transformation par lots et paliers | À produire (étape 6) |
| [`diagrams/`](./diagrams/) | Vues exportées (PNG, SVG, PDF) | À produire au fil des étapes |

## Arborescence

```
cmg-urb5/
├── README.md                    ← ce fichier
├── dossier-urbanisation.md      ← dossier principal
├── registre-applications.csv    ← inventaire applicatif
├── matrice-flux.csv             ← matrice des flux
├── roadmap.md                   ← trajectoire de transformation
└── diagrams/                    ← vues exportées
```

## État d'avancement

| Étape | Livrable correspondant | Statut |
| :--- | :--- | :--- |
| 0 — Cadrage | `dossier-urbanisation.md` §0 | ✅ Livré (v0.2) |
| 1 — Besoin et architecture métier | `dossier-urbanisation.md` §1 | ✅ Livré (v0.2) |
| 2 — Urbanisme fonctionnel | `dossier-urbanisation.md` §2 | 🔜 Prochaine étape |
| 3 — Urbanisme applicatif et flux | `dossier-urbanisation.md` §3 + CSV | À venir |
| 4 — Urbanisme technique | `dossier-urbanisation.md` §4 | À venir |
| 5 — Zoom architecture système | `dossier-urbanisation.md` §5 | À venir |
| 6 — Schéma directeur | `dossier-urbanisation.md` §6 + `roadmap.md` | À venir |

## Conventions

Les identifiants utilisés dans le dossier suivent une nomenclature stable : `Hn` pour les hypothèses, `En` pour les enjeux, `On` pour les objectifs, `Rn` pour les risques, `FM-nn` pour les flux métier, `EX-nn` et `EXNF-nn` pour les exigences fonctionnelles et non fonctionnelles, `APP-nnn` pour les applications et `FLUX-nnn` pour les flux applicatifs (issus des artefacts fournis). Ces identifiants sont croisés entre sections pour assurer la traçabilité de bout en bout.

---

**Version** : 0.2 — sections 0 et 1

**Équipe** :

| Login | Nom complet |
| :--- | :--- |
| doudea_l | Luis DOUDEAU |
| fauche_t | Thomas FAUCHER |
| charpe_m | Maxym CHARPENTIER |
| jory_j | Jonathan JORY |
