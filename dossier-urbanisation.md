# Dossier d'urbanisation — Généric / Périmètre Expédition

> **Projet CMG-URB5** — Urbanisation d'une supply chain
> **Périmètre** : Expédition de marchandises et de produits finis depuis les entrepôts vers les clients (France + International)
> **Version** : 0.2 — Sections 0 & 1 (rééquilibrage prose/tableaux)
> **Statut** : En construction

---

## Table des matières

- [0. Cadrage](#0-cadrage)
- [1. Besoin d'entreprise et architecture métier](#1-besoin-dentreprise-et-architecture-métier)

---

# 0. Cadrage

## 0.1 Reformulation du problème

Généric est une entreprise française qui conçoit, fabrique et commercialise des produits physiques et des services associés. Depuis trois ans, l'entreprise vit une transition de modèle : la part de la vente directe e-commerce augmente, les ventes à l'international se développent, et les volumes d'expédition croissent dans des proportions que le SI historique n'a pas été dimensionné pour absorber. Le système d'information actuel tient encore l'activité en régime nominal, mais il révèle, à chaque pic et à chaque incident, qu'il n'a pas été pensé comme un ensemble : il a été construit par ajouts successifs, application par application, flux par flux, sans cadre d'urbanisme.

Le problème de Généric n'est donc pas un problème d'outil isolé qu'on remplacerait pour aller mieux. C'est un problème d'**urbanisation**, c'est-à-dire un problème d'organisation des responsabilités fonctionnelles, des sources de vérité, des flux d'information, des couches techniques et de la gouvernance du run. Ce qui ne tient plus aujourd'hui, c'est la **chaîne d'information** qui relie la prise de commande (e-commerce ou canal commercial), la disponibilité physique réelle (entrepôt), l'exécution logistique (transporteurs) et l'information consolidée du statut côté client et côté support. Cette chaîne est fragmentée, parfois latente, rarement supervisée à hauteur métier, et complétée en bout de course par des contournements manuels qui masquent la dette.

Les symptômes documentés dans les artefacts de scénario en sont la traduction concrète. La promesse de livraison affichée sur le site n'est pas garantie par la disponibilité réelle de l'entrepôt parce que les flux ERP↔WMS sont batch toutes les 30 minutes, ce qui suffit à fausser une promesse en pic (INC-001). Le statut affiché au client peut indiquer "expédié" alors que le colis n'a pas quitté l'entrepôt parce qu'aucun système ne fait office de source de vérité pour ce statut (INC-002). Les statuts des transporteurs internationaux ne sont pas normalisés, ce qui rend le support client incapable de distinguer un retard de douane d'une perte (INC-003). Une imprimante d'étiquettes qui tombe en panne ralentit la préparation sans qu'aucune alerte n'arrive à temps en dehors de l'entrepôt parce que la Gateway OT n'est pas supervisée (INC-004). Les écarts entre stock ERP et stock terrain sont corrigés via des exports tableur sans owner clair (INC-005, APP-012). Les commandes bloquées passent d'équipe en équipe sans responsable applicatif identifié (INC-006). Toutes ces situations ont la même nature : elles révèlent un défaut de structure, pas un défaut d'application individuelle.

Cette nature du problème conditionne le projet. Il ne s'agit pas de proposer un nouvel outil mais de proposer une **trajectoire d'urbanisation** : une cible métier claire, une vue fonctionnelle et applicative qui répartit les responsabilités, un socle technique qui rend la cible exploitable, des décisions d'architecture défendables et un schéma directeur qui découpe la transformation en lots gouvernables. L'enjeu est de produire un dossier qui ne soit ni un inventaire descriptif de l'existant, ni une vision idéale décorrélée du terrain, mais un raisonnement d'urbaniste : un état des lieux argumenté, une cible justifiée, et un chemin tenable entre les deux.

## 0.2 Question-guide

Pour orienter la totalité du dossier, nous formulons la question directrice suivante. Elle est volontairement large pour englober les quatre dimensions du problème (fiabilité, sécurité IT/OT, gouvernance, continuité), mais suffisamment précise pour rejeter toute analyse hors-sujet.

> **Comment urbaniser le SI d'expédition de Généric pour fiabiliser la promesse client, sécuriser les flux IT/OT et industrialiser une trajectoire par paliers, sans interrompre l'activité entrepôt ni imposer une refonte big-bang ?**

Cette question fixe quatre points cardinaux que chaque section du dossier devra honorer. La **fiabilité de la promesse** est l'angle métier : c'est ce qui justifie l'effort aux yeux du business. La **sécurité IT/OT** est l'angle technique sous-estimé : c'est ce qui distingue un dossier d'urbanisation sérieux d'une cartographie applicative cosmétique. La **trajectoire par paliers** est l'angle gouvernance : c'est la condition pour que le comité finance. Et la **continuité d'activité** est la contrainte transversale : c'est ce qui interdit certaines options qui paraîtraient pourtant élégantes sur le papier.

## 0.3 Périmètre

Le périmètre inclus correspond au sous-processus métier d'expédition tel que cadré par le brief direction, étendu à tout ce qui le rend possible ou défaillant. Concrètement, sont inclus le déclenchement de l'expédition (canaux de commande), son exécution (orchestration, préparation entrepôt, équipements OT, transport) et son aval informationnel (statuts, supervision, pilotage). Sont également incluses toutes les applications du registre initial, tous les flux applicatifs et IT/OT documentés, les données critiques associées et les partenaires transporteurs.

| Élément | Précision |
| :--- | :--- |
| Sous-processus métier | Expédition : préparation → remise transporteur → livraison → information du statut |
| Canaux de commande | E-commerce et canal commercial classique en tant que déclencheurs de l'expédition |
| Applications | ERP, OMS, CRM, e-commerce, WMS, TMS, portails transporteurs, Gateway OT, supervision, BI, exports manuels (APP-001 à APP-012) |
| Flux | Tous les flux applicatifs et IT/OT documentés (FLUX-001 à FLUX-015) |
| Données | Produit, client, commande, stock disponible, colis, expédition, statut de livraison |
| Partenaires | Transporteurs nationaux et internationaux (APP-007, APP-008) |
| Géographie | France et International |
| Couches traitées | Métier, fonctionnel, applicatif, technique, sécurité, exploitation, OT, trajectoire |

Sont en revanche écartés tous les sujets qui, même s'ils interagissent avec l'expédition, dépasseraient l'effort raisonnable d'un cadrage et diluerait le diagnostic.

| Élément | Justification de l'exclusion |
| :--- | :--- |
| Conception produit, R&D, industrialisation | Hors supply chain d'expédition |
| Production et fabrication | Amont de l'entrepôt |
| Réception fournisseur | Évoquée uniquement si elle explique un problème d'expédition |
| Stockage long terme et inventaire | Évoqué uniquement sur l'aspect stock disponible pour expédition |
| Retours clients (reverse logistics) | Mérite un projet dédié, hors lot 1 |
| Comptabilité analytique, paie, RH | Hors SI logistique |
| Marketing et acquisition e-commerce | Amont fonctionnel de la commande |
| Refonte ERP en tant que telle | Trop coûteuse en une fois ; l'ERP est traité par mutualisation et découplage, pas par remplacement |

Le **niveau de détail** que nous visons est celui d'un dossier de cadrage d'urbanisation, ni plus ni moins. Cela signifie que les vues métier et fonctionnelle sont lisibles par un comité mixte métier/IT non technicien. La vue applicative est traitée à la maille de la carte d'urbanisme — zones fonctionnelles, blocs applicatifs et flux structurants — sans descendre dans la cartographie d'intégration ligne à ligne. La vue technique est synthétique et privilégie les principes (réseau, sécurité, hébergement, supervision) sur l'inventaire d'infrastructure. Le zoom système, traité en section 5, descendra au niveau "conteneur" du modèle C4 sur un seul système critique. Enfin, la roadmap se présente sous forme de lots et de paliers sur un horizon de 18 à 24 mois ; nous ne produisons pas de planning Gantt opérationnel, qui sortirait de la mission d'urbanisme.

## 0.4 Parties prenantes

La cartographie des parties prenantes est centrale pour deux raisons. Elle permet d'abord de calibrer le langage et le niveau de détail des livrables aux préoccupations réelles de chaque acteur, parce qu'un dossier d'urbanisation ne sert qu'aux décisions qu'il prépare. Elle permet ensuite d'anticiper les objections qui surgiront en comité, parce qu'un projet d'urbanisation se défend autant par la qualité de ses choix que par la solidité de ses réponses aux contradictions probables.

Nous distinguons les acteurs sponsors, qui décident ; les acteurs métier, qui définissent la valeur ; les acteurs opérationnels, qui exécutent et qui jugeront la faisabilité ; les acteurs IT, qui construisent et qui font tourner le SI ; et les acteurs externes, dont la dépendance est forte mais le pouvoir d'action limité.

| Catégorie | Partie prenante | Rôle dans la décision | Influence | Préoccupation principale | Risque si non adressée |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Sponsor | Direction générale | Décide budget et trajectoire | Très fort | Valeur business, retour sur investissement, risque global | Refus de financer la trajectoire |
| Métier | Direction supply chain | Sponsor métier, valide la cible | Très fort | Réduction des retards, ruptures, ressaisies | Objectifs trop théoriques, non actionnables |
| Opérations | Responsable entrepôt | Valide la faisabilité terrain | Fort | Continuité d'activité, stabilité des outils | Outils imposés sans concertation, panne pendant pic |
| Vente | Direction e-commerce | Garante de l'expérience client | Fort | Promesse de livraison fiable | Promesse cassée, attrition client |
| Support | Service client | Utilisateur clé des statuts | Moyen | Visibilité statut et motif de blocage | Subit les réclamations sans information fiable |
| IT | DSI | Garante de la cible SI | Très fort | Cohérence, dette, run | Refonte big-bang impossible à financer |
| IT | Équipe intégration | Construit et fait évoluer les flux | Fort | Réduire les flux fragiles, fichiers et traitements manuels | Hérite de flux historiques non maîtrisés |
| IT | Équipe sécurité | Valide les flux exposés et IT/OT | Fort | Cartographie des échanges, droits d'accès, OT | Arrive trop tard, blocage en fin de projet |
| IT | Exploitation / run | Supervise et gère les incidents | Moyen | Alertes actionnables, ownership des flux | Incidents non détectés, run sans owner |
| Externe | Transporteurs A et B | Fournissent les statuts de livraison | Moyen | Stabilité de l'intégration | Formats hétérogènes, statuts incomplets |
| Externe | Client final | Bénéficiaire | Indirect mais déterminant | Recevoir son colis à l'heure avec information fiable | Perte de confiance, désengagement |

En lecture de comité, quatre acteurs sont à convaincre en priorité, et le reste de l'écosystème suivra. La **Direction générale** parce qu'elle finance ; nous lui devons un dossier qui montre la valeur et le risque maîtrisé. La **Direction supply chain** parce qu'elle sponsorise le métier ; nous lui devons des objectifs mesurables et une cible alignée. Le **Responsable entrepôt** parce qu'il juge la faisabilité terrain ; nous lui devons une trajectoire qui ne menace pas l'activité quotidienne. La **DSI** parce qu'elle porte la cible SI ; nous lui devons des arbitrages applicatifs défendables et une trajectoire compatible avec sa capacité d'exécution. Les autres acteurs sont soit contributeurs (équipes intégration, sécurité, exploitation), soit utilisateurs finaux (service client, transporteurs, client final), et leur intérêt est pris en compte sans qu'ils constituent le filtre de décision en première instance.

## 0.5 Hypothèses

L'artefact 08 du scénario liste explicitement plusieurs **zones floues** qu'il revient aux étudiants d'arbitrer : la nature de l'OMS, la source de vérité du produit et du stock, le périmètre du TMS, la supervision, la Gateway OT, l'intégration transporteurs, le sort des fichiers manuels. Ces zones ne sont pas des trous dans le scénario ; ce sont des points où le sujet attend une **décision argumentée de cadrage** qui orientera tout le reste du dossier. Nous prenons ces décisions ici, en pleine conscience qu'elles sont des choix et pas des certitudes : chacune sera réexaminée en section 3 (urbanisme applicatif) si la cible le rend nécessaire, et chacune devient un risque d'hypothèse traçable dans la roadmap si elle s'avère fausse.

| # | Hypothèse retenue | Justification | Statut |
| :--- | :--- | :--- | :--- |
| H1 | L'OMS (APP-004) est traité comme une application autonome dans la cible, distincte de l'ERP et de l'e-commerce | Permet de clarifier la responsabilité d'orchestration commande, citée comme floue dans INC-006 | Décidée |
| H2 | Un référentiel produit cible sera formalisé (golden record), avec l'ERP comme source de vérité par défaut | Les écarts d'attributs poids et dimensions impactent directement la préparation et le transport | Décidée |
| H3 | Le stock disponible au sens "promesse de livraison" sera porté par une vue consolidée alimentée par WMS (terrain) et ERP (comptable), ni l'un ni l'autre seuls | Aucune des deux sources n'est suffisante isolément (INC-005) | Décidée |
| H4 | Le TMS (APP-006) est conservé comme outil cible, mais renforcé par une normalisation des statuts transporteurs en amont ou dans le TMS lui-même | Remplacement non justifié, mais qualité de service insuffisante (INC-003) | Décidée |
| H5 | La Gateway OT (APP-011) reste un composant cible, mais sera cartographiée, supervisée et durcie ; elle est candidate au zoom système de l'étape 5 | Composant critique mais opaque (INC-004) | Décidée |
| H6 | Les exports manuels (APP-012) sont reconnus comme dette à encadrer puis résorber par lots, sans suppression immédiate | Suppression brutale dégraderait la continuité (objection responsable entrepôt) | Décidée |
| H7 | Une couche d'intégration ou d'événements sera introduite pour les flux critiques (ERP↔WMS, WMS↔TMS, statuts transporteurs) | Justifié par les latences batch et l'absence d'observabilité (INC-001, INC-002) | À valider en étape 3 |
| H8 | Le périmètre mobilise les transporteurs existants (A nationaux, B internationaux) sans changement de partenaire | Hypothèse de stabilité commerciale, à confirmer avec la direction | Décidée |
| H9 | L'environnement réglementaire applicable couvre le RGPD et les bonnes pratiques ANSSI pour les flux exposés, sans qualification OIV/OSE | Hypothèse simplificatrice raisonnable pour une PME/ETI | Décidée |
| H10 | Le niveau de maturité actuel de Généric est celui d'un SI hérité avec dette visible (équivalent CMMI 2-3 sur la gouvernance applicative) | Cohérent avec les verbatims et incidents fournis | Décidée |

Ces dix hypothèses constituent la **colonne vertébrale de cohérence du dossier**. Elles structurent les choix qui suivront : H1 et H7 préfigurent la vue applicative ; H2, H3 et H4 préfigurent la stratégie de données ; H5 oriente le zoom de la section 5 ; H6 conditionne le séquencement de la roadmap ; H8, H9 et H10 cadrent l'ambition réaliste de la trajectoire. Nous les présentons d'emblée pour deux raisons. La première est que l'évaluation exige que les hypothèses soient explicites — c'est une qualité essentielle d'un dossier d'urbanisme honnête : ne pas faire passer un choix pour une évidence. La seconde est que ces hypothèses peuvent et doivent être contestées par le comité ; les exposer dès le cadrage, c'est précisément offrir le débat.

## 0.6 Démarche et standards mobilisés

Le sujet précise que les standards d'urbanisation, d'architecture et de notation sont des **outils**, pas une finalité. Notre démarche les mobilise de façon ciblée : chaque standard couvre une couche ou une préoccupation précise, et leur juxtaposition compose le langage commun du dossier sans en faire un exercice de conformité méthodologique.

| Champ | Référence | Usage dans le dossier |
| :--- | :--- | :--- |
| Cadre d'urbanisation | CIGREF, Club URBA-EA, TOGAF | Vocabulaire (zones, quartiers, blocs) et structuration en couches |
| Vues d'architecture | ISO/IEC/IEEE 42010 | Articulation parties prenantes → préoccupations → vues |
| Processus métier | BPMN 2.0 | Diagramme du processus d'expédition (section 1) |
| Architecture multi-couches | ArchiMate (vocabulaire) | Lien métier ↔ applicatif ↔ technologie |
| Zoom système | C4 Model (Contexte, Conteneur, Composant) | Section 5 |
| Données | DAMA-DMBOK | Source de vérité, ownership, données maîtres |
| Intégration | Enterprise Integration Patterns (Hohpe) | Qualification des flux (API / événement / batch / fichier) |
| Sécurité | ANSSI, NIST CSF, OWASP API Security | Section 4 et zoom |
| Décisions | ADR (Architecture Decision Records) | Section 5 |
| Documentation | arc42 (esprit) | Structure du dossier |

Nous ne cherchons pas la conformité TOGAF complète ni l'application stricte d'ArchiMate. Ces référentiels servent à donner du **vocabulaire partagé** et des **points de repère méthodologiques** ; le dossier reste un dossier d'urbanisation appliqué au cas Généric, dont la valeur tient à l'analyse du contexte et à la défense des arbitrages, pas à la formalité de la notation.

---

# 1. Besoin d'entreprise et architecture métier

> Cette section pose le socle métier dont toutes les vues SI suivantes découleront. Elle est rédigée pour être lue par un comité mixte métier/IT, et chaque choix de section 2 à 6 devra y trouver sa justification.

## 1.1 Enjeux business

Généric vit une **transformation de modèle économique** qui n'est pas encore complètement digérée par son SI. Historiquement, l'entreprise vendait des produits physiques sur un circuit relativement stable, à des volumes prévisibles, avec une logistique calibrée pour cette stabilité. Depuis trois ans, deux mouvements simultanés ont changé la donne : la **vente directe e-commerce** a pris une part croissante des volumes, et le **développement international** a multiplié les destinations, les transporteurs et la complexité réglementaire des livraisons. Le SI n'a pas été redessiné en conséquence : il a accompagné cette croissance par ajouts, en collant des canaux et des outils les uns aux autres, sans repenser la chaîne d'information de bout en bout.

Le premier enjeu qui en découle est donc de **tenir la promesse client**. Sur un canal B2B classique, une promesse imprécise se rattrape par la relation commerciale ; sur un canal B2C e-commerce, la promesse affichée au moment de la commande est la promesse — il n'y a pas de filet. Or, aujourd'hui, cette promesse repose sur une vision du stock qui n'est pas synchronisée temps réel avec l'entrepôt, et sur une capacité de préparation qui n'est pas connectée à la capacité de transport. La fiabilité affichée n'est donc pas la fiabilité réelle, et le client le découvre après coup, par un retard ou par un statut incompréhensible.

Le deuxième enjeu est d'**absorber les pics de charge**. Les opérations promotionnelles, la saisonnalité internationale et certains événements commerciaux génèrent des volumes que la chaîne nominale ne sait pas digérer. Les contournements actuels — exports tableur, priorisations manuelles, traductions de statuts à la main — prouvent que le système est resté vivant grâce à l'effort des équipes, mais ces contournements créent de la dette invisible, faussent les indicateurs et rendent les responsabilités floues. Le pic révèle le vrai SI, et le vrai SI de Généric n'est pas industriel en pic.

Le troisième enjeu est l'**industrialisation de la traçabilité**. Suivre un colis sur un transporteur national en France est plus simple que de suivre un colis à l'international, où les statuts sont pauvres, où la douane intervient et où les preuves de livraison ne sont pas toujours disponibles dans des formats exploitables. Le service client subit cette hétérogénéité ; les indicateurs supply chain en sont brouillés ; et chaque réclamation devient une enquête au lieu d'être une consultation.

Le quatrième enjeu, **sécuriser le couple IT/OT**, est sous-estimé mais structurant. L'entrepôt fait tourner des équipements physiques — scanners, balances, imprimantes, possibles convoyeurs — reliés au SI par une Gateway. Cette Gateway est critique au sens opérationnel : sans elle, l'entrepôt ralentit ou s'arrête. Mais elle n'est pas véritablement gouvernée : peu documentée, faiblement supervisée, sans cartographie claire des flux. Dans un contexte où les exigences réglementaires se renforcent et où les flux partenaires multiplient les surfaces d'exposition, ce point devient un risque cyber-opérationnel.

Le cinquième enjeu est de **reprendre le contrôle de la donnée**. Les objets fondamentaux — produit, client, commande, stock, statut — sont aujourd'hui dupliqués entre plusieurs systèmes, sans source de vérité reconnue par l'organisation. Cette duplication ne pose pas seulement un problème technique d'intégration ; elle pose un problème de gouvernance : qui répond de la donnée, qui décide en cas de divergence, qui consomme quelle vue. Sans réponse à ces questions, aucune amélioration durable des indicateurs ni de la promesse n'est possible.

Le sixième enjeu, transversal, est de **gouverner la transformation elle-même**. La direction a explicitement écarté la refonte big-bang : pas de remplacement simultané des outils, pas d'arrêt d'activité. Mais elle ne veut pas non plus que la transformation se résume à coller un nouveau patch sur les patchs existants. Le projet doit donc produire une trajectoire **par paliers**, où chaque palier livre de la valeur visible, traite un risque prioritaire et prépare le palier suivant. Cette contrainte de gouvernance est aussi exigeante que les contraintes techniques, et elle conditionne en grande partie la défendabilité du dossier devant le comité.

Ces six enjeux ne sont pas indépendants. On ne tient pas la promesse client sans absorber les pics ni sans reprendre la main sur la donnée. On ne sécurise pas l'IT/OT sans gouverner la transformation. On n'industrialise pas la traçabilité sans normaliser les statuts et superviser les flux. Cette interdépendance est précisément ce qui justifie une démarche d'**urbanisation** plutôt qu'une succession d'améliorations locales : agir sur un seul enjeu sans toucher aux autres, c'est s'épuiser dans des correctifs qui se neutralisent les uns les autres.

## 1.2 Objectifs métier mesurables

Les objectifs ci-dessous traduisent les enjeux de la section précédente en cibles **testables**. Chaque objectif est porté par un indicateur, associé à une cible chiffrée, ancré dans un horizon temporel et rattaché à une source de mesure existante ou à créer. Cette discipline distingue un objectif d'un slogan : si un objectif ne peut pas être mesuré, alors il ne peut pas être tenu, et il ne peut pas être prouvé au comité.

| ID | Objectif | Indicateur | Cible | Horizon | Source de mesure | Enjeu lié |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| O1 | Réduire les retards d'expédition | % commandes livrées dans la promesse | -20% retards vs baseline | 18 mois | BI supply chain + statuts TMS | E1, E2 |
| O2 | Améliorer la traçabilité colis | % colis avec statut exploitable de bout en bout | ≥ 95% | 12 mois | TMS + référentiel statuts | E3 |
| O3 | Réduire les corrections manuelles | Nombre de corrections stock/livraison via APP-012 | -50% vs baseline | 12 mois | Journal export manuel + audit ERP/WMS | E2, E5 |
| O4 | Donner de la visibilité au support client | % commandes bloquées identifiables avec motif structuré | 100% des cas bloqués > 24h | 9 mois | CRM + TMS | E3 |
| O5 | Sécuriser les échanges IT/OT | % flux critiques identifiés et supervisés | 100% sur la liste flux critiques | 12 mois | Inventaire flux + supervision | E4 |
| O6 | Fiabiliser la promesse e-commerce | % promesses tenues à J+0 d'affichage | ≥ 90% | 12 mois | E-commerce + WMS (stock disponible) | E1 |
| O7 | Construire une trajectoire gouvernable | Roadmap validée avec lots, dépendances, risques | Validation comité | 3 mois (cadrage) | Comité métier/IT | E6 |

Deux choix de méthode méritent d'être explicités. Le premier concerne la distinction systématique entre **cible quantitative** (par exemple "-20% de retards") et **baseline** (la mesure actuelle), parce qu'un objectif sans baseline n'est pas vérifiable. Les baselines précises devront être consolidées par Généric à l'amorçage des lots, à partir de la BI supply chain et des statuts TMS ; nous citons ici les indicateurs et les sources, charge aux équipes opérationnelles d'établir le niveau de départ avant le lancement des chantiers. Le second concerne l'**étagement des horizons** (9, 12 et 18 mois), qui reflète la dépendance réelle entre objectifs : la visibilité support (O4) est rapide parce qu'elle s'appuie sur une normalisation de statut côté TMS et CRM ; la réduction des retards (O1) est plus lente parce qu'elle dépend du remplacement progressif de flux batch par des flux temps réel et de la reprise en main du stock disponible.

## 1.3 Matrice des risques business

Les risques que nous identifions sont des **risques de non-traitement**. Ils décrivent ce qui peut arriver si la trajectoire d'urbanisation n'est pas conduite, ou si elle est conduite de manière incomplète. Cette posture diffère de l'analyse des risques projet, qui sera traitée en section 6 : ici, nous regardons ce que le métier perd à ne rien faire. Chaque risque est noté en probabilité (P) et impact (I) sur une échelle de 1 à 4, et rattaché aux incidents documentés qui en sont la trace observable.

| ID | Risque business | P | I | Score | Lien incidents | Stratégie |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| R1 | Promesse de livraison non tenue lors d'un pic | 4 | 4 | **16** | INC-001 | Atténuer : refonte flux ERP↔WMS, observabilité métier |
| R2 | Support client incapable de qualifier un colis bloqué | 4 | 3 | **12** | INC-002, INC-003, INC-006 | Atténuer : référentiel statut livraison + normalisation transporteurs |
| R3 | Panne OT non visible côté IT pendant un pic | 3 | 4 | **12** | INC-004 | Atténuer : supervision Gateway OT + alertes métier |
| R4 | Écarts stock chroniques et décisions sur données fausses | 4 | 3 | **12** | INC-005 | Atténuer : vue consolidée stock + réduction batch |
| R5 | Dépendance critique à des flux manuels non documentés | 3 | 4 | **12** | INC-001, INC-005 | Atténuer : encadrer APP-012 puis résorber par lots |
| R6 | Fuite ou corruption de données client via flux transporteur faiblement sécurisé | 2 | 4 | **8** | Signal faible | Atténuer : chiffrement, authentification, audit |
| R7 | Erreur de préparation due à attributs produit divergents | 3 | 3 | **9** | Verbatims WMS/ERP | Atténuer : référentiel produit + golden record |
| R8 | Indisponibilité WMS bloquant l'entrepôt | 2 | 4 | **8** | INC-004 (signal proche) | Atténuer : plan de reprise, mode dégradé, supervision |
| R9 | Dérive du projet (refonte big-bang impossible) | 3 | 4 | **12** | Objection DSI/DG | Éviter : trajectoire par paliers, ROI par lot |
| R10 | Résistance terrain à un changement d'outils | 3 | 3 | **9** | Verbatim responsable entrepôt | Atténuer : co-construction, pilotes, formation |
| R11 | Insatisfaction client e-commerce mesurable (avis, NPS) | 3 | 4 | **12** | INC-001, INC-002 | Atténuer : O1, O2, O6 |
| R12 | Non-conformité RGPD sur flux partenaires | 2 | 3 | **6** | Signal faible | Atténuer : revue accès, minimisation, contrats |

La lecture de cette matrice révèle **deux clusters de risques** qui orientent à eux seuls la stratégie de la trajectoire. Le premier cluster, autour de la **promesse client et de la chaîne d'information** (R1, R2, R4, R5, R11), regroupe les risques qui touchent directement la valeur perçue par le client final et la capacité opérationnelle de Généric à honorer ses ventes. Ces risques sont tous scorés à 12 ou 16 et représentent le cœur du périmètre. Le second cluster, autour de l'**IT/OT et de la gouvernance** (R3, R8, R9), traite des conditions de soutenabilité du SI dans la durée : sans lui, même un effort sur le premier cluster s'épuiserait en quelques mois. Les risques R6, R7, R10 et R12 sont secondaires en intensité mais importants en accompagnement : ils seront traités dans les lots, pas écartés.

Cette répartition justifie le séquencement de la roadmap qui sera détaillée en section 6. Les premiers paliers cibleront en priorité les risques à score 12-16 du premier cluster (R1, R2, R4, R5, R11). Les paliers suivants traiteront les conditions de soutenabilité (R3, R8, R9). Les risques d'accompagnement (R6, R7, R10, R12) seront adressés en continu par les pratiques transverses — sécurité, conduite du changement, qualité de données — sans constituer de lots à part entière.

## 1.4 Carte des acteurs et rôles métier

Identifier les acteurs métier répond à une question simple : qui fait quoi dans le processus d'expédition, et qui en répond ? Cette cartographie est différente de celle des parties prenantes du dossier (section 0.4) : ici, nous ne parlons pas des acteurs qui décident du projet, mais des acteurs qui interviennent dans le processus métier que le projet doit améliorer. Nous distinguons les acteurs internes à Généric, qui se répartissent sur la chaîne commerciale, opérationnelle et support, et les acteurs externes, dont la collaboration est nécessaire à la livraison effective.

### 1.4.1 Acteurs internes

| Rôle métier | Mission dans le processus d'expédition |
| :--- | :--- |
| Client final | Passe commande et attend la livraison |
| Conseiller commercial | Saisit ou accompagne la commande sur le canal classique |
| Préparateur entrepôt | Prépare physiquement les colis |
| Cariste / opérateur tri | Manipule, trie, charge |
| Responsable entrepôt | Pilote l'activité du jour, arbitre les priorités opérationnelles |
| Pilote supply chain | Pilote la chaîne bout en bout, arbitre les pics |
| Conseiller service client | Traite les réclamations, suit les statuts |
| Approvisionneur | Garantit le stock amont |
| Acheteur transport | Pilote la relation transporteurs, niveaux de service |
| Direction supply chain | Sponsor métier, arbitre stratégique |
| Direction e-commerce | Sponsor du canal, garante de la promesse en ligne |

### 1.4.2 Acteurs externes

| Acteur | Rôle | Lien avec Généric |
| :--- | :--- | :--- |
| Transporteur national (A) | Livraison France | Statuts via portail APP-007, fréquence 15 minutes |
| Transporteur international (B) | Livraison international | Statuts via fichier APP-008, fréquence quotidienne |
| Client final B2C | Bénéficiaire e-commerce | Consulte le statut sur le site ou par mail |
| Client final B2B | Bénéficiaire canal classique | Suivi via conseiller commercial |
| Douane et autorités | Cas international | Impactent les statuts (motifs de blocage) |

Cette cartographie révèle **deux constats qui orientent directement la cible**. D'abord, le pilote supply chain n'a aujourd'hui pas d'outil de pilotage temps réel : il arbitre en pic à partir d'indicateurs J+1 (issus de la BI) et d'informations remontées par téléphone. La cible devra lui donner une vue opérationnelle exploitable, faute de quoi son arbitrage continuera de se faire sur des informations en retard sur les événements. Ensuite, le service client est en bout de chaîne d'information alors qu'il est en première ligne face au client : il doit pouvoir consulter le statut normalisé d'une commande, son motif de blocage éventuel, et l'application responsable de ce statut. Sans cela, il joue les détectives à chaque appel et ne peut tenir ni les délais de réponse ni la qualité de l'information donnée. Ces deux constats préfigurent des services métier transverses qui seront identifiés en section 2 — un **service de pilotage opérationnel** et un **service de statut de livraison normalisé** — et constituent une partie significative de la valeur métier attendue de la trajectoire.

## 1.5 Processus métier d'expédition

### 1.5.1 Récit du processus nominal

Le processus d'expédition de Généric commence lorsqu'un **client passe commande**, soit directement via le site e-commerce, soit via un **conseiller commercial** sur le canal classique. La commande, une fois validée, doit faire l'objet d'une **promesse de livraison** affichée au client : c'est ici que se joue la première promesse, celle qui engage l'entreprise. Cette promesse est ensuite **orchestrée** vers les systèmes en aval : l'ERP confirme la commande sur le plan commercial et comptable, vérifie le stock comptable et déclenche la facturation ; en parallèle, une demande de préparation est transmise à l'**entrepôt**.

L'entrepôt reçoit cet ordre de préparation, qu'il **priorise** en fonction de la charge du jour, des engagements transporteurs et des éventuels arbitrages du pilote supply chain. Les **préparateurs** vont chercher les articles en rayon, les contrôlent et les conditionnent. À chaque étape — prélèvement, contrôle qualité, pesée, étiquetage — les **équipements terrain** (scanners, balances, imprimantes d'étiquettes) interviennent : ils confirment l'opération physique au WMS via la Gateway OT, et matérialisent l'unité finale de l'expédition, le **colis**.

Le colis ainsi constitué est remis au **transport**. Le TMS choisit le transporteur en fonction du service à rendre, de la destination et des accords commerciaux, puis adresse une demande de prise en charge au transporteur retenu : transporteur A pour la France, transporteur B pour l'international. Le transporteur **récupère physiquement le colis**, l'achemine, tente la livraison, et **remonte des statuts** au fil du parcours : pris en charge, en transit, en livraison, livré, anomalie. Ces statuts sont reçus par le TMS, puis diffusés vers les applications consommatrices : le **service client** pour qualifier les réclamations, le **CRM** pour informer le client, la **BI supply chain** pour piloter la performance.

Le client, enfin, **consulte son statut** par le canal de son choix — site web, e-mail, contact service client. C'est sur cette dernière étape que se joue la perception finale de l'expédition, et c'est très souvent là que se révèlent les fractures du processus en amont.

### 1.5.2 Ce que le processus révèle en l'état actuel

Décrit ainsi, le processus paraît linéaire. Il l'est dans le cas nominal. Mais les artefacts du scénario montrent qu'il devient **non linéaire dès la première anomalie**, et que ses fragilités tiennent moins aux étapes elles-mêmes qu'aux **interfaces** entre étapes. La promesse de livraison s'appuie sur un stock comptable qui n'est pas le stock terrain. L'orchestration ERP↔WMS passe par un batch de 30 minutes qui suffit, en pic, à inverser une promesse. La Gateway OT est un point de passage critique mais opaque. Les statuts remontés par les transporteurs ne parlent pas la même langue. Le service client redécouvre ces décalages à chaque appel. Toute la valeur métier de l'urbanisation se loge dans ces interfaces, pas dans le redessin des étapes elles-mêmes.

### 1.5.3 Représentation BPMN (notation textuelle pré-diagramme)

Avant production du diagramme BPMN définitif, voici la structure en pools et lanes qui sera matérialisée dans `diagrams/02-bpmn-expedition-nominal.svg`.

```
POOL CLIENT
  └─ [Passer commande] ──────────────────────────────────────► [Consulter statut]

POOL GÉNÉRIC
 ┌──────────────────────────────────────────────────────────────────────────────┐
 │ LANE Commerce (e-commerce / commercial)                                       │
 │   [Recevoir commande] → [Valider promesse] → (commande validée)               │
 ├──────────────────────────────────────────────────────────────────────────────┤
 │ LANE Orchestration commande (OMS)                                             │
 │   (commande validée) → [Orchestrer] → [Demander facturation] → [Demander prép]│
 ├──────────────────────────────────────────────────────────────────────────────┤
 │ LANE Finance (ERP)                                                            │
 │   [Confirmer commande] → [Vérifier stock comptable] → [Facturer]              │
 ├──────────────────────────────────────────────────────────────────────────────┤
 │ LANE Entrepôt (WMS + équipes)                                                 │
 │   [Recevoir ordre prép] → [Prioriser] → [Préparer] → [Contrôler] → [Étiqueter]│
 │                                                          ↑                    │
 │                                                  équipements OT               │
 ├──────────────────────────────────────────────────────────────────────────────┤
 │ LANE Transport (TMS + acheteur transport)                                     │
 │   [Choisir transporteur] → [Demander prise en charge] → [Tracer expédition]   │
 ├──────────────────────────────────────────────────────────────────────────────┤
 │ LANE Service client                                                           │
 │   [Recevoir réclamation] → [Qualifier statut] → [Répondre / Escalader]        │
 └──────────────────────────────────────────────────────────────────────────────┘

POOL TRANSPORTEUR (A national / B international)
  └─ [Récupérer colis] → [Acheminer] → [Livrer] → [Remonter statuts]
```

### 1.5.4 Variantes critiques

Le processus nominal ne couvre pas la totalité de la vie réelle de l'expédition. Cinq variantes principales émergent des artefacts et méritent d'être traitées explicitement, parce qu'elles concentrent une grande partie des incidents documentés et qu'elles révèlent les manques de la chaîne actuelle.

| Variante | Déclencheur | Impact métier | Réponse SI attendue |
| :--- | :--- | :--- | :--- |
| V1 — Commande partielle | Disponibilité partielle constatée au prélèvement | Décision : expédier partiellement ou attendre | Règle métier explicite + visibilité support |
| V2 — Pic de charge promotionnel | Volume supérieur à la capacité nominale de préparation | Recours à exports manuels (APP-012) | Plan de capacité + observabilité + dégradation contrôlée |
| V3 — Transporteur international | Colis en livraison hors France via transporteur B | Statuts pauvres, motifs flous | Normalisation des statuts + référentiel motifs |
| V4 — Incident OT | Panne scanner ou imprimante | Saisie manuelle, statuts retardés | Supervision OT + mode dégradé + traçabilité différée |
| V5 — Réclamation client | Écart entre statut perçu et réalité | Charge support, insatisfaction | Source unique du statut livraison côté client |

Ces cinq variantes ne sont pas des cas marginaux. Elles correspondent précisément aux situations dans lesquelles le SI actuel échoue, et donc aux situations que la cible doit savoir traiter mieux. C'est sur ces variantes — et pas sur le cas nominal, qui marche déjà — que se mesurera la valeur réelle du projet.

## 1.6 Objets métier

Les objets métier sont la matière première sur laquelle opère le processus d'expédition. Les nommer, les définir et identifier leur source de vérité cible est une étape qui peut paraître théorique, mais qui conditionne toutes les vues SI ultérieures : un référentiel mal défini se traduit par des intégrations multiples, des doublons et des indicateurs incohérents. À ce stade, nous ne décrivons pas un modèle de données applicatif (qui dépendrait de choix techniques) mais un **modèle métier** : les objets tels que les acteurs métier les manipulent et en parlent au quotidien.

| Objet métier | Définition (sens métier) | Attributs clés | Cycle de vie | Source de vérité cible |
| :--- | :--- | :--- | :--- | :--- |
| Client | Personne ou organisation passant commande ou destinataire | Identifiant, identité, adresses, contact | Actif / inactif | CRM (à confirmer en section 3) |
| Produit | Article commercialisable et logistiquement manipulable | Référence, poids, dimensions, dangerosité, conditions de transport | Actif / fin de vie | Référentiel produit cible — golden record alimenté par ERP (H2) |
| Commande client | Engagement client validé | Numéro, lignes, total, adresses, promesse de livraison | Brouillon → validée → préparée → expédiée → livrée / annulée | OMS (H1) |
| Ligne de commande | Produit + quantité + statut dans une commande | Produit, quantité, statut ligne, prix | En cours → prête → expédiée | OMS / WMS pour le statut opérationnel |
| Stock disponible | Quantité réellement mobilisable pour une commande à un instant donné | Quantité, emplacement, réservations | Disponible / réservé / consommé | Vue consolidée WMS+ERP (H3) |
| Ordre de préparation | Tâche entrepôt pour préparer une commande ou un lot | Numéro, priorité, lignes, opérateur | Créé → en cours → terminé | WMS |
| Colis | Unité physique générée à la préparation | Numéro, poids réel, dimensions, contenu | Créé → étiqueté → expédié → en transit → livré | WMS puis TMS |
| Expédition | Opération logistique de remise au transporteur | Colis liés, transporteur, service, date | Planifiée → remise → en transit → livrée | TMS |
| Statut de livraison | État compréhensible par le client et le support | Code statut normalisé, motif, horodatage, preuve | Selon cycle transporteur normalisé | TMS, vue normalisée (H4) |
| Transporteur | Partenaire de livraison | Identifiant, service, zones, niveaux de service | Actif / inactif | Référentiel partenaires à formaliser |
| Incident métier | Événement perturbant l'expédition (rupture, panne OT, blocage) | Type, périmètre, criticité, horodatage | Détecté → qualifié → traité → clos | Supervision métier (à créer) |

Trois objets concentrent l'essentiel des décisions de gouvernance qui suivront, et il est utile de les souligner dès maintenant parce qu'ils orientent à eux seuls une grande partie de la cible applicative. Le **produit** d'abord, parce que ses attributs logistiques — poids, dimensions, dangerosité — impactent simultanément la préparation, le transport et la promesse au client : il appelle un golden record. Le **stock disponible** ensuite, parce qu'il est aujourd'hui porté en parallèle par l'ERP (vision comptable) et le WMS (vision terrain) sans qu'aucune des deux ne soit la bonne réponse pour la promesse client : il appelle une vue consolidée. Le **statut de livraison** enfin, parce qu'il est hétérogène selon les transporteurs et discordant entre les applications : il appelle une normalisation et une source unique pour l'exposition au client comme au support. Ces trois objets seront repris en section 3 (urbanisme applicatif) au titre des décisions de référentiels, et constituent à eux trois la matière première de la stratégie de données.

## 1.7 Flux métier

Les flux métier décrivent les échanges d'information entre les acteurs métier — qui transmet quoi à qui et pour quel besoin. À ce stade, nous ne qualifions pas encore ces flux techniquement (API, événement, batch, fichier) : cette qualification interviendra en section 3 lorsque nous associerons les flux aux applications qui les portent. L'objet de la vue métier des flux est de **rendre visible la chaîne d'information** dont les fragilités sont au cœur du diagnostic.

| ID | Émetteur métier | Récepteur métier | Information transmise | Déclencheur | Sensibilité métier |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FM-01 | Client | Commerce (e-commerce / commercial) | Intention de commande (panier, adresses, créneau) | Action client | Forte — porte la promesse |
| FM-02 | Commerce | Orchestration commande | Commande validée et promesse | Validation panier | Forte |
| FM-03 | Orchestration commande | Finance | Demande de facturation et contrôle conditions | Commande validée | Forte |
| FM-04 | Orchestration commande | Entrepôt | Demande de préparation priorisée | Commande validée + disponibilité | Critique |
| FM-05 | Entrepôt | Équipements terrain | Tâche de préparation, prélèvement, contrôle | Ordre de préparation | Critique (continuité activité) |
| FM-06 | Équipements terrain | Entrepôt | Confirmation scan, poids, anomalie | Action terrain | Critique |
| FM-07 | Entrepôt | Transport | Colis prêt à expédier (poids, adresse, service) | Préparation terminée | Critique |
| FM-08 | Transport | Transporteur externe | Demande de prise en charge et étiquette | Expédition planifiée | Forte |
| FM-09 | Transporteur | Transport | Statuts colis (pris en charge, en transit, livré, anomalie) | Événement transporteur | Forte |
| FM-10 | Transport | Service client | Statut livraison normalisé et motif retard | Mise à jour statut | Forte |
| FM-11 | Service client | Client | Information statut, motif, action corrective | Réclamation ou consultation | Forte |
| FM-12 | Équipes opérationnelles | Pilotage supply chain | Indicateurs retards, volumes, anomalies | Périodique + temps réel sur alertes | Moyenne en J+1, Forte en temps réel |
| FM-13 | Entrepôt | Finance | Confirmation sortie stock | Expédition effective | Forte |

Le croisement avec la matrice des risques (section 1.3) fait ressortir **six flux prioritaires à fiabiliser** dans la trajectoire. Le flux FM-04 (orchestration vers entrepôt) parce qu'il porte les risques R1 et R5 ; les flux FM-05 et FM-06 (échanges entre entrepôt et équipements OT) parce qu'ils portent R3 et R8 ; les flux FM-09 et FM-10 (statuts transporteurs et diffusion vers le support) parce qu'ils portent R2 et R11 ; le flux FM-13 (confirmation sortie de stock) parce qu'il porte R4. Ces six flux seront ceux dont la qualification technique sera la plus rigoureuse en section 3, et dont la supervision sera la plus exigeante en section 4. Les autres flux ne sont pas négligés mais ne portent pas le même niveau de risque ; ils seront traités en accompagnement plutôt qu'en cœur de chantier.

## 1.8 Exigences métier

Les exigences métier sont la traduction opérationnelle des objectifs et des risques en propriétés que le SI cible devra démontrer. Nous distinguons les **exigences fonctionnelles**, qui décrivent ce que le SI doit faire, et les **exigences non fonctionnelles**, qui décrivent comment il doit le faire — disponibilité, traçabilité, sécurité, exploitabilité. Le sujet exige que les exigences soient **testables** : chacune est donc formulée avec un acteur, une action mesurable, un critère, et un test d'acceptation associé. Cette discipline n'est pas formelle ; elle est ce qui transforme une exigence en critère de recette des lots qui seront définis en section 6.

### 1.8.1 Exigences fonctionnelles

| ID | Exigence | Objectif | Risque couvert | Critère d'acceptation |
| :--- | :--- | :--- | :--- | :--- |
| EX-01 | Le canal e-commerce affiche une promesse de livraison appuyée sur le stock disponible cible (vue consolidée), pas sur le seul stock comptable | O6 | R1, R11 | Sur 100 commandes échantillon en pic simulé, ≥ 90% de promesses tenues |
| EX-02 | L'orchestration commande transmet une demande de préparation à l'entrepôt en moins de 5 minutes après validation | O1 | R1 | Mesure de latence FM-04 sur 7 jours, P95 < 5 min |
| EX-03 | Toute commande partielle est tracée avec la règle de décision appliquée (expédier ou attendre) et visible au support | O4 | R2 | 100% des cas partiels sur un mois affichent la règle dans le CRM |
| EX-04 | Le statut de livraison affichable au client est issu d'une source unique normalisée, quel que soit le transporteur | O2, O4 | R2 | Aucun écart de statut entre vue client et vue support |
| EX-05 | Toute commande bloquée plus de 24h a un motif structuré identifiable et un responsable applicatif identifié | O4 | R2 | 100% des cas bloqués > 24h sur un mois ont motif + owner renseignés |
| EX-06 | Tout colis remis au transporteur a un statut "remis" tracé dans le SI dans les 30 minutes suivant la remise physique | O2 | R2, R3 | P95 délai remise physique → statut SI < 30 min |
| EX-07 | Toute panne d'équipement OT (scanner, balance, imprimante) déclenche une alerte métier vers le pilote supply chain dans les 10 minutes | O5 | R3, R8 | Injection de panne simulée → alerte reçue < 10 min |
| EX-08 | Toute correction manuelle de stock ou de statut via export tableur est tracée (auteur, horodatage, raison) jusqu'à la sortie de la dette APP-012 | O3 | R5 | 100% des corrections d'une semaine présentent les 3 champs |
| EX-09 | Le pilote supply chain consulte en temps réel (fraîcheur < 5 min) les commandes en retard, les colis sans statut > 1h, les pannes OT actives | O1, O4, O5 | R1, R3 | Dashboard opérationnel avec mesure de fraîcheur |
| EX-10 | Les attributs logistiques produit (poids, dimensions, dangerosité) sont cohérents entre tous les systèmes utilisateurs | O3 | R7 | Audit sur échantillon 200 produits : 0 écart au-delà de la tolérance |
| EX-11 | Tout transporteur intégré fournit des statuts conformes à un référentiel cible (mapping documenté) | O2 | R2 | Couverture 100% des statuts transporteurs par mapping |
| EX-12 | Toute action manuelle de priorisation en pic est historisée (qui, quand, quoi, pourquoi) | O3 | R5 | Audit pic simulé |

### 1.8.2 Exigences non fonctionnelles

| ID | Exigence | Domaine | Critère |
| :--- | :--- | :--- | :--- |
| EXNF-01 | Les fonctions critiques de préparation et expédition restent disponibles pendant les horaires entrepôt (de h-1 à h+1) | Disponibilité | Indisponibilité planifiée hors horaires entrepôt |
| EXNF-02 | Toute modification manuelle d'un statut ou d'un stock est tracée et auditable 12 mois | Traçabilité / conformité | Journal central |
| EXNF-03 | Les flux partenaires transportant des données client sont authentifiés et chiffrés en transit | Sécurité | TLS + authentification forte |
| EXNF-04 | Chaque flux critique a un owner de run identifié et documenté | Exploitabilité | Registre des owners |
| EXNF-05 | Une panne d'équipement OT ne rend pas invisible l'état des commandes impactées | Résilience | Mode dégradé documenté |
| EXNF-06 | Les indicateurs métier critiques (retards, blocages, pannes) sont actualisés à fréquence < 5 minutes | Observabilité | Mesure de fraîcheur |

Ces exigences ne sont pas des vœux ; elles sont conçues pour devenir des **critères de recette** des lots qui seront définis en section 6. Une exigence sans test n'est pas une exigence, c'est une intention. En les formulant ainsi dès la section métier, nous donnons au comité un instrument de contrôle de la trajectoire et nous engageons le projet à les démontrer.

## 1.9 Synthèse de la section et passage de relais

Cette section a établi un diagnostic métier qui ne se limite pas à une description de l'existant. Elle a posé que le problème de Généric est un problème d'**urbanisation** — de structure, d'interfaces et de gouvernance — plus qu'un problème d'outil isolé. Elle a identifié six enjeux interdépendants, qui rendent illusoire toute amélioration locale conduite indépendamment des autres. Elle a traduit ces enjeux en sept objectifs mesurables, ancrés dans des indicateurs et des horizons concrets, et a établi une matrice de douze risques business dont sept atteignent le seuil de priorité immédiate. Elle a décrit le processus métier nominal et ses cinq variantes critiques, qui révèlent que la valeur du projet se loge dans la robustesse des interfaces, pas dans le redessin des étapes. Elle a identifié onze objets métier en pointant les trois qui appellent une refonte de la gouvernance des données. Elle a tracé treize flux métier dont six prioritaires à fiabiliser. Et elle a formulé douze exigences fonctionnelles et six exigences non fonctionnelles, toutes testables, qui constituent le contrat de la trajectoire.

Ce socle métier a maintenant des conséquences directes sur les sections suivantes du dossier. L'**urbanisme fonctionnel** (section 2) devra organiser les fonctions du SI en zones cohérentes capables de porter les treize flux métier identifiés, et ériger en services métier réutilisables au moins trois fonctions transverses qui émergent de l'analyse — la promesse de livraison, le statut de livraison normalisé, la supervision métier. L'**urbanisme applicatif** (section 3) devra arbitrer le sort des douze applications existantes au regard des hypothèses formulées en section 0, en justifiant chaque décision : conserver, remplacer, mutualiser, intégrer, décommissionner. L'**urbanisme technique** (section 4) devra traiter explicitement le couple IT/OT, la sécurité des flux partenaires et la supervision métier. Le **zoom système** (section 5) aura deux candidats forts à départager — la Gateway OT et le service de statut de livraison normalisé — chacun directement issu des risques prioritaires identifiés ici. Et le **schéma directeur** (section 6) devra ordonner les lots de la transformation selon les risques prioritaires R1, R2, R3, R5, R9 et R11, en respectant la contrainte structurante de continuité de l'activité entrepôt.

À ce stade, le diagnostic est posé, les objectifs sont tenables, les risques sont cartographiés. La suite du dossier consiste à montrer comment Généric peut s'organiser pour les tenir.

---

> **Fin des sections 0 et 1.**
> **Prochaine étape** : Section 2 — Urbanisme fonctionnel (traduction des besoins métier en fonctions SI, sans choix prématuré d'application).
