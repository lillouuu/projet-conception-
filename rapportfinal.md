<!--
LÉGENDE DES MARQUEURS
  📌 INSÉRER  = une image est à exporter depuis PlantUML et à placer ici
  🚧 À FAIRE  = contenu qui n'existe pas encore (3e instanciation, soutenance)
  ✏️ À COMPLÉTER = information à fournir par le groupe
Supprimer toutes les balises <!-- --> et les marqueurs avant le dépôt.
-->

# Plateforme générique de supervision et d'automatisation par capteurs

**Projet de conception GL3 — Sujet 3**

| | |
|---|---|
| **Groupe** | Loua Klai, Zeinab Mansour, Wala Selmi, Yahya Dhahouathi |
| **Enseignant** | ✏️ À COMPLÉTER |
| **Établissement / année** | INSAT — ✏️ année universitaire |
| **Date de dépôt** | ✏️ À COMPLÉTER |

---

## Tableau des rôles

L'énoncé exige un responsable de la cohérence du modèle pour chaque jalon.

| Jalon | Contenu | Responsable de la cohérence |
|---|---|---|
| J1 | Étude de besoins et cas d'utilisation | ✏️ À COMPLÉTER |
| J2 | Découpage et analyse | ✏️ À COMPLÉTER |
| J3 | Conception détaillée | ✏️ À COMPLÉTER |
| J4 | Architecture | ✏️ À COMPLÉTER |

---

## Sommaire

1. Introduction
2. Partie 1 — Étude de besoins (J1)
3. Partie 2 — Cas d'utilisation (J1)
4. Partie 3 — Découpage en sous-systèmes (J2)
5. Partie 4 — Analyse (J2)
6. Partie 5 — Conception détaillée (J3)
7. Partie 6 — Architecture (J4)
8. Partie 7 — Troisième instanciation
9. Conclusion
10. Annexes

<!-- Liste des figures et liste des tableaux : à générer à la fin (voir la numérotation en annexe C). -->

**Liste des figures** — ✏️ à générer une fois les figures insérées (voir annexe C).

**Liste des tableaux** — ✏️ à générer une fois le rapport figé.

---

## Introduction

Les outils de supervision et d'automatisation par capteurs existent dans chaque domaine, mais ils restent fermés. Un système d'irrigation agricole (CropX, Netafim, Rain Bird) ne sait rien faire d'autre qu'arroser. Une solution de domotique (tado°, Netatmo, Wiser, Shelly) est liée à la gamme de son fabricant et à ses règles prédéfinies. Quand un besoin change de domaine, il faut tout reconstruire : les capteurs, les règles, les alertes et la structure des lieux. Pourtant le schéma est le même partout : des capteurs mesurent, des règles décident, des actionneurs agissent.

L'objectif de ce projet est de concevoir une **plateforme générique** où les capteurs, les actionneurs, la hiérarchie des sites, les règles, les seuils d'alerte et les priorités sont décrits **par configuration**, sans toucher au noyau. Ce qui est propre à un domaine (types d'équipement, grandeurs, unités, niveaux de site) devient une donnée. Les protocoles, les sources externes, les types d'actions et les canaux d'alerte se branchent comme des modules d'extension.

Deux domaines servent à valider cette généricité. L'**irrigation d'une exploitation agricole** est le domaine de référence imposé par l'énoncé. Le **bâtiment domotique** (chauffage, climatisation, électricité, appliqué à un bâtiment universitaire) est le domaine que nous avons choisi. Ce choix est volontairement éloigné du premier : ni les capteurs, ni les protocoles, ni la structure des lieux, ni les objectifs ne sont les mêmes. Si le même noyau supporte les deux sans modification, c'est la preuve que la plateforme est générique.

Le rapport suit la démarche du projet. La partie 1 étudie l'existant et les besoins, la partie 2 présente les cas d'utilisation. Les parties 3 et 4 découpent le système en sous-systèmes puis l'analysent (modèle du domaine, métamodèle, diagrammes de séquence système). La partie 5 détaille la conception (classes, patterns, séquences, points d'extension). Les parties 6 et 7 traitent l'architecture et la troisième instanciation.

---

# Partie 1 — Étude de besoins (J1)

## 1.1 Étude de l'existant

Chaque solution est examinée selon six critères tirés de l'énoncé.

| Critère | Question posée |
|---|---|
| Périmètre | La solution couvre-t-elle un seul domaine ou plusieurs ? |
| Équipements | Accepte-t-elle des capteurs et actionneurs de tout fabricant, ou seulement les siens ? |
| Règles | L'utilisateur peut-il définir ses propres règles, avec conditions multiples, plages horaires et priorités ? |
| Structure des sites | La hiérarchie des lieux est-elle libre (profondeur variable) ? |
| Multi-organisations | Plusieurs organisations peuvent-elles utiliser la même plateforme avec leur propre configuration ? |
| Extensibilité | Peut-on brancher de nouveaux protocoles, sources externes, actions ou canaux d'alerte sans modifier la solution ? |

### Domaine de référence : l'irrigation d'une exploitation agricole

Un exploitant veut arroser au bon moment et en bonne quantité, selon l'humidité du sol, la météo et le type de culture. Exemple de règle : « si l'humidité du sol est sous 30 % et qu'aucune pluie n'est prévue, irriguer 20 minutes ». Le site a une structure naturelle : exploitation, parcelle, secteur.

**CropX** associe des sondes de sol et un logiciel en ligne. Les sondes mesurent l'humidité, la température et la conductivité électrique du sol. La plateforme croise ces données avec les prévisions météo, des modèles de culture et des images satellites pour recommander l'irrigation par parcelle, et peut piloter des contrôleurs de vannes. **Netafim** et **Rain Bird** sont des constructeurs de matériel d'irrigation qui proposent des programmateurs et un pilotage numérique associé à leurs équipements.

Limites constatées : solutions spécifiques à l'agriculture et liées à un fabricant ; coût d'entrée élevé (sondes, abonnements) ; règles personnalisées limitées, car les recommandations viennent de modèles agronomiques propriétaires ; priorités entre règles et sources externes non configurables par l'utilisateur.

### Second domaine : le bâtiment domotique

Un occupant ou un gestionnaire veut réduire sa consommation d'énergie tout en gardant le confort. Exemples de règles : « si la pièce est vide depuis 15 minutes, éteindre le chauffage » ; « si la température dépasse 26 °C et que quelqu'un est présent, lancer la climatisation » ; « pendant les heures où l'électricité est chère, différer les charges non essentielles ». La structure est hiérarchique : bâtiment, étage, pièce.

| Solution | Ce qu'elle fait | Limites principales |
|---|---|---|
| tado° | Thermostats et têtes thermostatiques connectés, pilotage du chauffage et de la climatisation, géolocalisation, détection de fenêtre ouverte | Centrée sur chauffage et climatisation, écosystème du fabricant, règles prédéfinies |
| Netatmo (groupe Legrand) | Thermostats, vannes connectées, programmation par pièce et par plage horaire | Écosystème propre à la marque, peu d'ouverture |
| Google Nest Thermostat | Thermostat qui apprend les habitudes | Très peu de règles définies par l'utilisateur, un seul type d'équipement |
| Schneider Electric Wiser | Chauffage, éclairage et énergie résidentiels dans un même écosystème | Lié à la gamme du fabricant, orienté particuliers |
| Shelly | Relais et compteurs d'énergie connectés | Matériel avant tout : décision limitée sans plateforme tierce |
| Home Assistant | Plateforme libre, nombreuses intégrations, automatisations configurables | Pensée pour un foyer, pas pour plusieurs organisations ; configuration technique ; pas de sites hiérarchiques formels ni de priorités |

Limites constatées : cloisonnement par fabricant ; chaque produit couvre un seul aspect ; règles simples « si… alors… » sans priorités formelles ni résolution de conflits ; hiérarchie des lieux limitée ; sources externes dépendantes de la marque ; ajout d'un équipement ou d'un canal suspendu au fabricant.

### Synthèse comparative

Évaluation qualitative établie par le groupe à partir de la documentation publique des solutions.

| Solution | Domaine | Équipements | Règles personnalisées | Hiérarchie libre | Multi-organisations | Extensibilité |
|---|---|---|---|---|---|---|
| CropX | Irrigation | Surtout les siens | Limitées | Partielle (champs, zones) | Oui (offre agricole) | Faible |
| Netafim / Rain Bird | Irrigation | Les leurs | Limitées | Faible | Limitée | Faible |
| tado° / Netatmo / Nest | Chauffage, climatisation | Les leurs | Limitées | Faible (pièces) | Non | Faible |
| Schneider Wiser | Habitat | Les siens | Moyennes | Faible | Non | Faible |
| Shelly | Électricité | Les siens | Faibles | Faible | Non | Moyenne |
| Home Assistant | Domotique | Très ouvert | Fortes | Faible | Non | Forte (technique) |

**Constat :** aucune solution ne réunit un noyau indépendant du domaine, des règles entièrement configurables avec priorités, une hiérarchie de sites libre, plusieurs organisations et des points d'extension documentés.

## 1.2 Ce que les domaines ont en commun

| Élément | Irrigation | Bâtiment domotique | Concept générique |
|---|---|---|---|
| Capteur | Humidité du sol, pluie | Présence, température, consommation | Capteur (grandeur, unité) |
| Actionneur | Pompe, vanne | Thermostat, climatiseur, prise commandée | Actionneur (commandes) |
| Structure du site | Exploitation → parcelle → secteur | Bâtiment → étage → pièce | Site de profondeur libre |
| Règle | « Humidité < 30 % et pas de pluie : irriguer 20 min » | « Pièce vide depuis 15 min : éteindre le chauffage » | Règle (condition → action) |
| Source externe | Prévisions météo, tarif de l'eau | Météo, tarif de l'électricité, calendrier | Source externe (module) |
| Saisie de l'utilisateur | Calendrier des récoltes, budget d'eau | Planning de présence, budget énergétique | Calendrier d'occupation, quota de consommation |
| Alerte | Seuil d'humidité, panne de pompe | Température anormale, surconsommation | Seuil d'alerte, canal de notification |
| Conflit | Deux règles d'arrosage | Chauffage contre économie d'électricité | Priorité entre règles |

**Ce qui est commun forme le noyau.** Tout ce qui est propre à un domaine (types de capteurs, seuils, structure des lieux) devient de la configuration.

## 1.3 Acteurs

Huit acteurs sont retenus : trois humains et cinq systèmes ou équipements. Ce sont des rôles : une même personne peut en cumuler plusieurs.

| Acteur | Type | Objectif | Irrigation | Bâtiment domotique |
|---|---|---|---|---|
| Administrateur | Principal (humain) | Gérer les organisations, les utilisateurs et les modules ; définir les types de capteurs et d'actionneurs | Responsable technique agricole | Gestionnaire de parc immobilier |
| Opérateur de site | Principal (humain) | Décrire le site, enregistrer les équipements, configurer règles, seuils et priorités, acquitter les alertes | Exploitant agricole | Responsable énergie |
| Utilisateur final | Principal (humain) | Consulter les mesures, saisir un calendrier et un quota, déroger manuellement, recevoir les alertes | Ouvrier agricole | Occupant |
| Capteur | Secondaire (matériel) | Mesurer et transmettre les mesures | Sonde d'humidité, pluviomètre | Présence, température, compteur d'énergie |
| Actionneur | Secondaire (matériel) | Exécuter les commandes reçues | Électrovanne, pompe | Thermostat, climatiseur, relais |
| Source de données externe | Secondaire (système) | Fournir des données de contexte | Service météo | Tarifs de l'électricité, météo, calendrier |
| Canal de notification | Secondaire (système) | Acheminer les alertes | SMS, notification mobile | E-mail, notification mobile, Telegram |
| Horloge | Secondaire (système) | Déclencher l'évaluation des règles au début d'une plage horaire | Début de la plage d'irrigation nocturne (22 h) | Début de la plage de chauffage (8 h) |

Trois choix de modélisation :

- **Capteur et Actionneur sont des spécialisations d'Équipement.**
- **L'Horloge est un acteur secondaire** : sans elle, « Évaluer les règles et déclencher les actions » n'aurait aucun déclencheur quand une règle démarre à heure fixe, sans mesure nouvelle. Dans le modèle du domaine (partie 4), ce n'est pas une classe : elle intervient par la plage horaire de la règle.
- **Le technicien de maintenance est fusionné** avec l'Opérateur de site.

## 1.4 Besoins

### Besoins fonctionnels

| N° | Besoin | Cas d'utilisation liés |
|---|---|---|
| BF1 | Décrire les types de capteurs et d'actionneurs (grandeurs, unités, commandes) par configuration, sans coder le domaine. | Définir un type de capteur ; Définir un type d'actionneur |
| BF2 | Décrire la structure d'un site avec un nombre de niveaux libre, et y enregistrer les équipements. | Définir la structure d'un site ; Enregistrer un équipement |
| BF3 | Collecter, valider et historiser les mesures des capteurs, et permettre leur consultation. | Collecter les mesures ; Consulter les mesures et l'historique |
| BF4 | Écrire des règles d'automatisation composées : conditions multiples (ET, OU, NON), durée de maintien, plages horaires. | Créer une règle d'automatisation ; Définir plages horaires et priorités |
| BF5 | Gérer les priorités entre règles en conflit, avec une politique d'arbitrage configurable en cas d'égalité. | Définir plages horaires et priorités ; Évaluer les règles et déclencher les actions |
| BF6 | Évaluer automatiquement les règles et envoyer les ordres aux actionneurs. | Évaluer les règles et déclencher les actions ; Envoyer un ordre à un actionneur |
| BF7 | Définir des seuils d'alerte, diffuser les alertes sur plusieurs canaux, permettre leur réception et leur acquittement. | Définir des seuils d'alerte ; Déclencher et diffuser une alerte ; Recevoir les alertes ; Acquitter une alerte |
| BF8 | Brancher de nouveaux protocoles et de nouvelles sources externes comme modules, et utiliser leurs données dans les règles. | Brancher un module de protocole ; Brancher une source externe ; Récupérer les données externes |
| BF9 | Ajouter de nouveaux types d'actions et de nouveaux canaux d'alerte par extension. | Ajouter un type d'action ou un canal d'alerte |
| BF10 | Servir plusieurs organisations, chacune avec sa propre configuration, ses utilisateurs et ses rôles. | Gérer les organisations et les utilisateurs |
| BF11 | Permettre à l'utilisateur de saisir un calendrier d'occupation et un quota de consommation que les règles peuvent utiliser. | Définir un calendrier d'occupation ; Définir un quota de consommation |
| BF12 | Permettre une dérogation manuelle et temporaire à une règle. | Déroger manuellement à une règle |

### Besoins non fonctionnels

| N° | Catégorie | Besoin | Critère de vérification |
|---|---|---|---|
| BNF1 | Généricité | Ajouter un domaine, un type d'équipement, un protocole ou un canal sans modifier le noyau. | Aucune classe du noyau ne change lors de l'ajout d'un domaine. |
| BNF2 | Isolation des organisations | Les données et la configuration d'une organisation sont invisibles pour les autres. | Toute donnée appartient à une seule organisation ; une seule configuration active par organisation. |
| BNF3 | Sécurité | Chaque action est autorisée selon le rôle (administrateur, opérateur, utilisateur final) et le périmètre de site. | Les dérogations et les acquittements enregistrent qui les a faits. |
| BNF4 | Fiabilité (mode dégradé) | Une règle ne s'exécute jamais sur une donnée externe périmée ; si un canal d'alerte échoue, le canal suivant est essayé. | La règle est suspendue et l'événement est journalisé. |
| BNF5 | Performance | Réagir rapidement à une mesure et à un seuil franchi. | Moins de 5 s entre la mesure et l'ordre ; alerte diffusée en moins d'une minute. |
| BNF6 | Traçabilité | Mesures, déclenchements de règles, ordres et alertes sont horodatés et conservés. | Durée de conservation configurable par organisation. |
| BNF7 | Disponibilité | La supervision fonctionne en continu ; la panne d'un module n'arrête pas la plateforme. | Fonctionnement 24 h/24 ; modules isolés. |
| BNF8 | Interopérabilité | Aucune dépendance à un fabricant. | Tout équipement est accessible dès qu'un module de son protocole est branché. |
| BNF9 | Utilisabilité | Créer une règle sans programmer. | Une configuration invalide est refusée avec la liste des erreurs. |
| BNF10 | Évolutivité | Faire évoluer la configuration sans casser l'existant. | La configuration est versionnée ; les équipements et mesures existants restent valides. |

---

# Partie 2 — Cas d'utilisation (J1)

## 2.1 Diagrammes

La démarche va du particulier au général : on décrit d'abord les cas d'utilisation propres à chaque domaine, avec leurs mots, puis on en déduit le diagramme générique qui fait le noyau.

### Domaine 1 : irrigation agricole

Les acteurs sont l'exploitant, le responsable technique et l'ouvrier agricole, avec les sondes d'humidité, le pluviomètre, les électrovannes, le service météo, le canal SMS ou push et l'horloge d'irrigation nocturne. Les cas d'utilisation parlent de parcelles, de secteurs, d'humidité du sol et de prévisions de pluie.

> 📌 **INSÉRER — Figure UC1 : Cas d'utilisation du domaine irrigation agricole** — source : `jalon1/uc_irrigation.puml`

### Domaine 2 : bâtiment domotique

Les acteurs sont le responsable énergie, le gestionnaire de parc immobilier et l'occupant, avec les capteurs de présence et de température, le compteur électrique, le thermostat, la climatisation, les API météo, calendrier et tarifs, le canal de notification et l'horloge de chauffage. Les cas d'utilisation parlent d'étages, de salles, de chauffage, de climatisation et de tarifs d'électricité.

> 📌 **INSÉRER — Figure UC2 : Cas d'utilisation du domaine bâtiment domotique** — source : `jalon1/uc_batiment.puml`

### Conclusion : le diagramme générique

Les deux diagrammes ont la même structure : mêmes rôles humains, mêmes relations «include» et «extend», mêmes 22 cas d'utilisation. Seuls les libellés changent : « parcelle » ou « étage », « électrovanne » ou « thermostat », « prévisions de pluie » ou « tarif de l'électricité ». En remplaçant chaque libellé de domaine par le concept qu'il instancie (capteur, actionneur, site, source externe, canal de notification), on obtient le diagramme générique, qui décrit le noyau. Le domaine n'est donc qu'une configuration de ce noyau.

> 📌 **INSÉRER — Figure UC3 : Cas d'utilisation de la plateforme générique (noyau)** — source : `jalon1/uc_generique.puml`

### Diagrammes par sous-système

Le diagramme générique est ensuite découpé selon les 8 sous-systèmes du noyau (partie 3), plus les points d'extension.

> 📌 **INSÉRER — Figures UC4 à UC12 : Cas d'utilisation par sous-système** (9 diagrammes dans le même fichier) — source : `jalon1/uc_par_sous_systeme.puml`

## 2.2 Relations entre cas d'utilisation

| Relation | Explication |
|---|---|
| « Évaluer les règles et déclencher les actions » **«include»** « Envoyer un ordre à un actionneur » | Une règle vraie produit toujours un ordre. |
| « Récupérer les données externes » **«extend»** « Évaluer les règles… » | Seulement si une règle utilise une donnée externe (météo, tarif). |
| « Déroger manuellement à une règle » **«include»** « Envoyer un ordre à un actionneur » | La dérogation est un cas autonome lancé par l'utilisateur ; tant qu'elle est active, les ordres des règles visant cet actionneur sont écartés. |
| « Définir plages horaires et priorités » **«extend»** « Créer une règle d'automatisation » | Une règle peut exister sans plage horaire ni priorité particulière. |
| « Déclencher et diffuser une alerte » **«extend»** « Collecter les mesures » | Seulement si une mesure franchit un seuil. |
| « Déclencher et diffuser une alerte » **«extend»** « Envoyer un ordre à un actionneur » | Seulement si l'actionneur ne répond pas. |

Chaque cas de base d'un «extend» déclare son point d'extension (« donnée externe requise », « plage horaire et priorité », « seuil d'alerte franchi », « actionneur sans réponse »).

« Évaluer les règles et déclencher les actions » n'inclut pas « Collecter les mesures » : l'arrivée d'une mesure *déclenche* l'évaluation, de même que l'Horloge au début d'une plage horaire. Une inclusion voudrait dire que chaque évaluation collecte une mesure, ce qui est faux pour une règle planifiée.

## 2.3 Les 22 cas d'utilisation et leurs instanciations

| Cas d'utilisation (noyau) | Acteur(s) | Instanciation : irrigation agricole | Instanciation : bâtiment domotique |
|---|---|---|---|
| Définir un type de capteur | Administrateur | Sonde d'humidité du sol, pluviomètre, tensiomètre | Capteur de présence, sonde de température, capteur de luminosité, compteur électrique (kWh) |
| Définir un type d'actionneur | Administrateur | Électrovanne, pompe de forage, fertirrigateur | Vanne thermostatique, climatiseur / PAC, contacteur de chauffage, variateur de lumière, relais de prise |
| Brancher un module de protocole | Administrateur | LoRaWAN, Modbus RTU | KNX, BACnet, Zigbee, Modbus TCP |
| Brancher une source externe | Administrateur | API météo (Météo-France, OpenWeather) pour les prévisions de pluie | API des tarifs de l'électricité (heures pleines / creuses), API météo, API calendrier (emploi du temps) |
| Ajouter un type d'action ou un canal d'alerte | Administrateur | Canal SMS (zone rurale) ou notification push | Canal Telegram, Slack, e-mail ou signal sonore de la GTC |
| Gérer les organisations et les utilisateurs | Administrateur | Organisation « Exploitation agricole bio » et comptes des agriculteurs | Organisation « Université / campus » et comptes des gestionnaires et occupants |
| Définir la structure d'un site | Opérateur de site | Exploitation → parcelle → secteur d'arrosage | Bâtiment → étage → bureau ou salle de cours |
| Enregistrer un équipement | Opérateur de site | Sonde n°42 sur la parcelle 3, électrovanne n°12 sur le secteur A | Thermostat n°102 et détecteur n°05 dans la salle 204 |
| Créer une règle d'automatisation | Opérateur de site | « Si humidité < 30 % et pluie prévue = 0, irriguer 20 min » | « Si présence = faux depuis 15 min : chauffage à 16 °C, climatisation et lumière éteintes » ; « si heure de pointe et consommation > budget du jour : relever la consigne de climatisation de 2 °C » |
| Définir plages horaires et priorités | Opérateur de site | Irriguer uniquement entre 22 h et 6 h (priorité : économie d'eau) | Chauffage actif de 8 h à 18 h en semaine (priorité : confort, puis énergie) |
| Définir des seuils d'alerte | Opérateur de site | Niveau de cuve < 10 %, humidité critique < 15 % | Consommation horaire > 10 kWh (fuite ou anomalie), température < 5 °C (hors-gel) |
| Acquitter une alerte | Opérateur de site | Valider l'alerte de manque d'eau ou de vanne défaillante sur le terrain | Valider l'alerte de gel sur une conduite ou de surconsommation |
| Consulter les mesures et l'historique | Opérateur de site, Utilisateur final | Courbes d'humidité du sol, historique des volumes d'irrigation | Courbe de température d'une salle, consommation électrique journalière |
| Recevoir les alertes | Opérateur de site, Utilisateur final | Notifications d'état des vannes ou de sécheresse | Dépassement du budget énergétique, fenêtre restée ouverte |
| Définir un calendrier d'occupation | Utilisateur final | Calendrier des récoltes, jours de passage de la main-d'œuvre | Planning de cours ou de présence au bureau |
| Définir un quota de consommation | Utilisateur final | Volume d'eau maximal par semaine (m³) | Plafond de consommation (kWh) ou budget mensuel |
| Déroger manuellement à une règle | Utilisateur final | Forcer l'ouverture d'une vanne pour rincer une conduite ou faire un test | Forcer le chauffage ou la climatisation 2 h pour une réunion imprévue |
| Collecter les mesures | Capteur | Humidité volumique du sol (32 %), tension matricielle | Température ambiante (18,5 °C), présence (0 ou 1) |
| Récupérer les données externes | Source de données externe | Probabilité et volume de pluie prévus sur 24 h | Grille tarifaire courante (heures pleines), planning du bâtiment |
| Évaluer les règles et déclencher les actions | Horloge (début d'une plage horaire) ; déclenché aussi par l'arrivée d'une mesure | Évaluer les conditions d'arrosage selon les mesures et la météo | Évaluer le chauffage selon l'occupation et la température |
| Envoyer un ordre à un actionneur | Actionneur | Ouverture de l'électrovanne pendant 20 minutes | Consigne de la vanne thermostatique à 21 °C |
| Déclencher et diffuser une alerte | Canal de notification | SMS au chef de culture : « risque de gel sur la parcelle 2 » | Notification ou e-mail au gestionnaire : « consommation anormale détectée » |

## 2.4 Fiches détaillées

### Fiche 1 — Évaluer les règles et déclencher les actions (cycle d'automatisation)

| Rubrique | Contenu |
|---|---|
| Acteurs | Capteur (déclencheur), Source de données externe, Actionneur |
| Objectif | Transformer une mesure en action selon les règles actives |
| Préconditions | Le capteur et l'actionneur sont enregistrés ; au moins une règle active vise le site concerné |
| Déclencheur | Réception d'une mesure, ou début d'une plage horaire |

**Scénario nominal**

1. Le capteur transmet une mesure.
2. La plateforme vérifie que la valeur respecte la grandeur définie par le type du capteur, puis l'enregistre.
3. La plateforme sélectionne les règles actives qui visent ce site ou un de ses parents, et qui sont dans leur plage horaire.
4. Si une règle utilise une donnée externe, la plateforme la récupère auprès de la source (extension « Récupérer les données externes »).
5. La plateforme évalue la condition de chaque règle.
6. Si plusieurs règles vraies visent le même actionneur, la plateforme garde celle de plus haute priorité.
7. La plateforme envoie l'ordre à l'actionneur.
8. L'actionneur confirme l'exécution ; la plateforme journalise le déclenchement.

**Scénarios alternatifs**

- 3a. Aucune règle applicable : la mesure est seulement enregistrée ; fin.
- 5a. La condition est fausse : la règle est journalisée « écartée » ; fin pour cette règle.
- 6a. Deux règles de même priorité : la politique d'arbitrage de la configuration tranche (la plus récente ou la plus restrictive).
- 6b. Une dérogation est active sur l'actionneur : les ordres des règles sont écartés.

**Exceptions**

- 2a. Valeur invalide (hors plage, mauvais type) : la mesure est rejetée et journalisée.
- 4a. Donnée externe indisponible ou périmée : la règle est suspendue et journalisée, aucun ordre n'est envoyé.
- 8a. L'actionneur ne répond pas : l'ordre passe en échec et une alerte est déclenchée.

**Postconditions :** la mesure est historisée ; chaque règle évaluée a un déclenchement journalisé ; l'ordre retenu est envoyé ou une alerte est levée.

### Fiche 2 — Créer une règle d'automatisation

| Rubrique | Contenu |
|---|---|
| Acteur | Opérateur de site |
| Objectif | Définir une règle condition → action pour un site |
| Préconditions | L'opérateur est connecté et a un périmètre qui couvre le site ; les types d'équipement existent |

**Scénario nominal**

1. L'opérateur ouvre l'éditeur de règles et choisit le site cible.
2. La plateforme affiche les variables disponibles (mesures, données externes, saisies de l'utilisateur).
3. L'opérateur compose la condition (comparaisons combinées par ET, OU, NON, avec une durée de maintien éventuelle).
4. L'opérateur choisit l'action : un actionneur, une commande et ses paramètres.
5. L'opérateur définit éventuellement une plage horaire et une priorité (extension « Définir plages horaires et priorités »).
6. L'opérateur valide.
7. La plateforme contrôle la règle et l'active.

**Scénarios alternatifs**

- 5a. Aucune plage définie : la règle s'applique en permanence.
- 7a. Conflit potentiel (même actionneur, même priorité qu'une autre règle) : la plateforme avertit et l'opérateur choisit une priorité.

**Exceptions**

- 7b. Règle invalide (unités incompatibles, commande inexistante pour l'actionneur, paramètre obligatoire manquant) : la plateforme renvoie la liste des erreurs et n'enregistre rien.
- 1a. Site hors du périmètre de l'opérateur : accès refusé.

**Postconditions :** la règle est enregistrée et active, ou rien n'est enregistré.

### Fiche 3 — Déroger manuellement à une règle

| Rubrique | Contenu |
|---|---|
| Acteurs | Utilisateur final, Actionneur |
| Objectif | Forcer temporairement un actionneur, quelles que soient les règles |
| Préconditions | L'utilisateur est connecté ; l'actionneur existe dans son périmètre |

**Scénario nominal**

1. L'utilisateur choisit un actionneur, une commande et une durée.
2. La plateforme vérifie ses droits sur ce site.
3. La plateforme enregistre la dérogation et envoie l'ordre à l'actionneur.
4. L'actionneur confirme.
5. Jusqu'à la fin de la durée, les ordres des règles visant cet actionneur sont écartés.
6. À l'expiration, les règles reprennent la main.

**Scénarios alternatifs**

- 6a. L'utilisateur annule la dérogation avant la fin : les règles reprennent immédiatement.

**Exceptions**

- 2a. Rôle ou périmètre insuffisant : demande refusée.
- 1a. Commande inconnue pour ce type d'actionneur : demande refusée.
- 4a. L'actionneur ne répond pas : échec signalé et alerte déclenchée.

**Postconditions :** la dérogation est journalisée avec l'utilisateur, l'heure de début et l'heure de fin.

### Fiche 4 — Déclencher, diffuser et acquitter une alerte

| Rubrique | Contenu |
|---|---|
| Acteurs | Capteur (déclencheur), Canal de notification, Opérateur de site, Utilisateur final |
| Objectif | Prévenir les bonnes personnes d'une situation anormale et suivre sa prise en charge |
| Préconditions | Un seuil d'alerte est défini, avec ses destinataires et ses canaux |

**Scénario nominal**

1. Une mesure franchit un seuil et le dépassement dure pendant la durée définie.
2. La plateforme crée l'alerte (état « active »).
3. Pour chaque destinataire, la plateforme envoie la notification par son premier canal.
4. L'alerte passe à l'état « notifiée ».
5. L'opérateur reçoit l'alerte, intervient, puis l'acquitte.
6. L'alerte passe à l'état « acquittée ».

**Scénarios alternatifs**

- 1a. Alerte d'origine système (ordre en échec, équipement hors ligne) : même déroulement à partir de l'étape 2.
- 1b. Le dépassement ne dure pas assez longtemps : aucune alerte.

**Exceptions**

- 3a. Échec d'envoi sur un canal : la plateforme essaie le canal suivant et journalise l'échec.
- 5a. Un utilisateur sans droit tente d'acquitter : refus.
- 5b. Alerte déjà acquittée : nouvel acquittement refusé.

**Postconditions :** l'alerte, ses notifications et son acquittement (utilisateur, heure) sont journalisés.

### Fiche 5 — Brancher un module d'extension (protocole, source externe, action ou canal)

| Rubrique | Contenu |
|---|---|
| Acteur | Administrateur |
| Objectif | Ajouter une capacité sans modifier le noyau |
| Préconditions | Le module implémente une des interfaces d'extension prévues par la plateforme |

**Scénario nominal**

1. L'administrateur dépose le module.
2. La plateforme vérifie que le module respecte le contrat de son point d'extension.
3. L'administrateur configure le module pour une organisation (adresse, clés d'accès…).
4. La plateforme teste la connexion.
5. L'administrateur active le module.
6. Le module apparaît dans le catalogue de l'organisation et devient utilisable (types d'équipement, sources, actions ou canaux).

**Exceptions**

- 2a. Contrat non respecté : module rejeté.
- 4a. Test de connexion en échec : activation refusée.

**Postconditions :** le module est activé pour cette organisation uniquement ; le noyau n'a pas été modifié.

---

# Partie 3 — Découpage en sous-systèmes (J2)

Le découpage obéit à trois critères : **responsabilité unique** (chaque sous-système a une raison de changer), **faible couplage** (les sous-systèmes ne communiquent que par de petites interfaces) et **aucun cycle** de dépendance. Le noyau est découpé en huit sous-systèmes. Les extensions ne font pas partie du noyau : ce sont des modules qui se branchent dessus. Les configurations ne sont pas du code : ce sont des données décrites avec le métamodèle.

## 3.1 Sous-systèmes du noyau

| Sous-système | Responsabilité | Cas d'utilisation couverts | Dépend de |
|---|---|---|---|
| Administration | Gère les organisations, les utilisateurs, les rôles et l'activation des modules pour chaque organisation | Gérer les organisations et les utilisateurs | Metamodele, Sites |
| Metamodele | Décrit les types de capteurs, d'actionneurs et de niveaux de site, avec leurs grandeurs, unités et commandes | Définir un type de capteur ; Définir un type d'actionneur | — (aucun) |
| Sites | Porte la hiérarchie des lieux, de profondeur libre, et y rattache les équipements | Définir la structure d'un site ; Enregistrer un équipement | Metamodele |
| Mesures | Reçoit, valide, stocke et restitue les mesures | Collecter les mesures ; Consulter les mesures et l'historique | Metamodele, Sites |
| Contexte | Rassemble ce que les règles lisent et qui ne vient pas d'un capteur : données externes, calendrier, quota | Récupérer les données externes ; Définir un calendrier d'occupation ; Définir un quota de consommation | Metamodele, Sites, Mesures, Administration |
| Regles | Contient les règles, leurs plages horaires, leurs priorités et les dérogations | Créer une règle d'automatisation ; Définir plages horaires et priorités ; Déroger manuellement à une règle | Metamodele, Sites, Contexte |
| Execution | Moteur central : évalue les règles, tranche les conflits, envoie les ordres | Évaluer les règles et déclencher les actions ; Envoyer un ordre à un actionneur | Regles, Contexte, Sites, Metamodele, Mesures, Administration |
| Alertes | Gère les seuils, le cycle de vie d'une alerte, sa diffusion et son acquittement | Définir des seuils d'alerte ; Déclencher et diffuser une alerte ; Acquitter une alerte ; Recevoir les alertes | Contexte, Metamodele, Mesures, Administration |

## 3.2 Paquetages d'extension (hors noyau)

| Paquetage d'extension | Rôle | Se branche sur | Cas d'utilisation | Exemples |
|---|---|---|---|---|
| Protocoles | Parler aux équipements dans leur langage | Mesures, Execution | Brancher un module de protocole | LoRaWAN, Modbus, Zigbee, KNX |
| SourcesExternes | Aller chercher des données à l'extérieur | Contexte | Brancher une source externe | Météo, tarifs, calendrier |
| ActionsEtCanaux | Ajouter de nouvelles actions et de nouveaux canaux d'alerte | Execution, Alertes | Ajouter un type d'action ou un canal d'alerte | SMS, e-mail, Telegram |

## 3.3 Configurations (données, hors noyau)

| Configuration | Contenu |
|---|---|
| Config_Irrigation | Types (sonde d'humidité, électrovanne, pompe), niveaux (exploitation → parcelle → secteur), règles et seuils d'irrigation |
| Config_Batiment | Types (capteur de présence, thermostat, compteur kWh), niveaux (bâtiment → étage → salle), règles et seuils énergétiques |

## 3.4 Diagramme de paquetages

> 📌 **INSÉRER — Figure P1 : Diagramme de paquetages**
> Source : `jalon3/paquetages.puml` (version J3, la plus à jour ; `jalon2/paquetages.puml` est la version J2, sans IBusEvenements ni IRegistreModules).

## 3.5 Règles de dépendance

1. **Le noyau ne dépend d'aucune extension.** Les extensions dépendent du noyau, jamais l'inverse.
2. **Pas de cycle entre sous-systèmes.** Mesures ne dépend ni d'Execution ni d'Alertes : l'événement MesureRecue (IBusEvenements) remplace l'appel direct.
3. **Metamodele ne dépend de rien.** Tous les autres sous-systèmes le lisent.
4. **Les configurations utilisent le métamodèle** sans le modifier : ajouter un domaine, c'est ajouter une configuration.
5. **Les dépendances passent par des interfaces** (IConfigurationReader, IMesureReader, IContexteReader, IBusEvenements, IAutorisation, IRegistreModules) plutôt que par des classes concrètes.

---

# Partie 4 — Analyse (J2)

Cette partie traduit les besoins et les cas d'utilisation en trois livrables d'analyse : le modèle du domaine générique, le métamodèle de configuration et les diagrammes de séquence système. Elle s'appuie sur 8 acteurs, 12 besoins fonctionnels et 22 cas d'utilisation.

Convention de couleur des diagrammes de classes : classe blanche = concept du noyau ; classe grise «config» = concept défini par configuration ; classe jaune «ext» = concept lié aux modules d'extension.

## 4.1 Modèle du domaine

### Choix d'analyse

- **Capteur et Actionneur spécialisent Équipement.** Le type de l'équipement (TypeEquipement) est une donnée de configuration.
- **Une seule abstraction, la Variable, est comparée par les conditions des règles.** Elle peut être une mesure agrégée sur un site (VariableMesure), une donnée externe (VariableExterne) ou une saisie de l'utilisateur (VariableUtilisateur). Les règles croisent ainsi librement les trois sources, ce que les solutions existantes ne permettent pas. L'Horloge, acteur secondaire du rapport J1, n'est pas une classe du modèle : elle intervient par la plage horaire de la règle.
- **Condition est composite** : une condition simple compare une variable à un seuil, éventuellement maintenu pendant une durée (« vide depuis 15 minutes ») ; une condition composée combine d'autres conditions par ET, OU (au moins deux sous-conditions) ou NON (une seule).
- **Multi-organisation** : toute donnée appartient à une organisation, directement ou par son site ou sa configuration. Les rôles sont portés par l'Affectation d'un utilisateur à une organisation, avec un périmètre optionnel (un site et ses descendants).
- **Conflits entre règles** : une règle a une priorité ; chaque évaluation est journalisée dans un Declenchement. Une Derogation manuelle l'emporte sur toute règle. Si une donnée externe est périmée, la règle est suspendue (RG8).

### Règles de gestion

| N° | Règle |
|---|---|
| RG1 | Un site appartient à une seule organisation. Les sites forment un arbre de profondeur libre (pas de cycle). |
| RG2 | Un équipement est installé dans un seul site ; son type appartient à la configuration de la même organisation. |
| RG3 | Une mesure est produite par un capteur et porte sur une grandeur définie par le type de ce capteur. |
| RG4 | Une règle s'applique à un site et à ses descendants. Elle n'est évaluée que dans ses plages horaires (toujours, si aucune plage n'est définie). |
| RG5 | Si plusieurs règles visent le même actionneur au même moment, la priorité la plus haute l'emporte. En cas d'égalité, la politique d'arbitrage de la configuration tranche. Une dérogation active l'emporte sur toute règle. |
| RG6 | Une alerte suit le cycle ACTIVE, puis NOTIFIÉE (après diffusion), puis ACQUITTÉE (par un utilisateur autorisé). Elle naît du franchissement d'un seuil maintenu pendant sa durée, ou d'un événement système (ordre en échec, équipement hors ligne). |
| RG7 | Un module d'extension n'est utilisable par une organisation que s'il est activé pour elle (ActivationModule). |
| RG8 | Une donnée externe dont la validité est dépassée n'est pas utilisée : la règle concernée est suspendue et l'événement est journalisé (résultat SUSPENDU). |

### Diagrammes de classes d'analyse

Le modèle est présenté en quatre vues complémentaires (source : `jalon2/analyse/model.puml`). Les classes qui apparaissent dans plusieurs vues sont les mêmes.

> 📌 **INSÉRER — Figure 1 : Vue « organisations, sites, équipements et mesures »** (`fig1_organisations_sites_equipements_mesures`)

> 📌 **INSÉRER — Figure 2 : Vue « règles, conditions et variables »** (`fig2_regles_conditions_variables`)

> 📌 **INSÉRER — Figure 3 : Vue « actions, déclenchements, ordres et dérogations »** (`fig3_actions_declenchements_ordres`)

> 📌 **INSÉRER — Figure 4 : Vue « alertes, extensions et saisies de l'utilisateur »** (`fig4_alertes_extensions_saisies`)

### Dictionnaire des classes

| Classe | Rôle |
|---|---|
| Organisation, Utilisateur, Affectation | Locataire de la plateforme ; personne ; lien utilisateur–organisation portant le rôle et le périmètre |
| Site | Nœud de l'arborescence d'une organisation ; son niveau est une donnée de configuration |
| Equipement, Capteur, Actionneur | Élément installé dans un site ; un capteur produit des mesures, un actionneur reçoit des ordres |
| Mesure | Valeur horodatée d'une grandeur, produite par un capteur |
| OrdreCommande | Commande envoyée à un actionneur, avec son origine (règle ou dérogation) et son statut |
| Regle, PlageHoraire | Règle d'automatisation (condition, actions, priorité) et ses plages d'activité |
| Condition, ConditionSimple, ConditionComposee | Arbre de conditions combinant des comparaisons par ET, OU, NON |
| Variable (Mesure, Externe, Utilisateur) | Grandeur observable utilisée dans une condition ou un seuil |
| Action | Effet d'une règle : un type d'action, une cible, une commande et ses paramètres |
| Declenchement | Journal d'une évaluation de règle et de son résultat (appliqué, écarté, bloqué, hors plage, suspendu) |
| Derogation | Forçage manuel et temporaire d'un actionneur par un utilisateur |
| SeuilAlerte, Alerte, Notification, Acquittement | Seuil configuré, alerte produite, diffusion par canal et acquittement |
| CanalNotification | Canal configuré, instance d'un module de canal d'alerte |
| ModuleExtension (4 spécialisations), ActivationModule | Module branché au noyau par un point d'extension, et son activation pour une organisation |
| SourceExterne, DonneeExterne | Source configurée à partir d'un module et ses données (météo, tarifs) |
| CalendrierOccupation, Creneau, QuotaConsommation | Saisies de l'utilisateur utilisables par les règles |

## 4.2 Diagrammes d'états

Quatre objets ont un cycle de vie qui contraint les opérations permises (source : `jalon2/analyse/diagetats.puml`).

- **Alerte** (RG6) : ACTIVE → NOTIFIÉE → ACQUITTÉE. Si tous les canaux échouent, l'alerte reste active et la diffusion est réessayée. Une alerte acquittée ne peut plus changer d'état.
- **OrdreCommande** : CRÉÉ → ENVOYÉ → ACQUITTÉ ou ÉCHEC ; un ordre créé peut être ANNULÉ. Un échec lève une alerte.
- **Configuration** (I6) : BROUILLON → ACTIVE → ARCHIVÉE. L'activation n'est possible que si la validation ne renvoie aucune erreur ; activer une version archive l'ancienne.
- **Équipement** : HORS_LIGNE ⇄ EN_LIGNE. Sans message pendant le délai prévu, l'équipement passe hors ligne et une alerte est levée.

> 📌 **INSÉRER — Diagramme d'états : Alerte** (`etat_alerte`)
> 📌 **INSÉRER — Diagramme d'états : OrdreCommande** (`etat_ordre_commande`)
> 📌 **INSÉRER — Diagramme d'états : Configuration** (`etat_configuration`)
> 📌 **INSÉRER — Diagramme d'états : Équipement** (`etat_equipement`)
>
> Ces 4 figures n'ont pas de numéro dans J2 : elles sont appelées Figures E1 à E4 dans ce rapport.

## 4.3 Vérification de la généricité

Le tableau montre où vit chaque notion des deux domaines : aucune n'est une classe du noyau.

| Notion du domaine | Irrigation | Bâtiment domotique | Où elle vit dans le modèle |
|---|---|---|---|
| Niveau de site | Exploitation, parcelle, secteur | Bâtiment, étage, salle | NiveauSite (configuration) |
| Grandeur mesurée | Humidité du sol, pluie | Température, présence, kWh | DefinitionGrandeur et Unite |
| Type d'équipement | Sonde, électrovanne, pompe | Thermostat, climatiseur, prise commandée | TypeEquipement (nature CAPTEUR ou ACTIONNEUR) |
| Commande | Ouvrir (durée) | Régler la consigne (température) | DefinitionCommande et DefinitionParametre |
| Donnée externe | Prévision de pluie, tarif de l'eau | Tarif de l'électricité, météo | VariableExterne via SourceExterne |
| Saisie de l'utilisateur | Calendrier des récoltes, volume d'eau maximal | Planning de cours, plafond en kWh | CalendrierOccupation, QuotaConsommation |
| Effet d'une règle | Irriguer 20 minutes | Chauffage à 16 °C, climatisation éteinte | Action = TypeAction + DefinitionCommande + paramètres |
| Seuil d'alerte | Niveau de cuve sous 10 % | Consommation horaire au-dessus de 10 kWh | SeuilAlerte sur une VariableMesure |

## 4.4 Métamodèle

Une organisation décrit son domaine en données : elle ne modifie jamais le noyau. Le métamodèle fixe les concepts disponibles ; le modèle d'une organisation les instancie ; l'exécution produit les objets réels.

| Niveau | Contenu | Irrigation | Bâtiment domotique |
|---|---|---|---|
| Métamodèle (noyau, écrit une fois) | TypeEquipement, DefinitionGrandeur, DefinitionCommande, NiveauSite, TypeAction, PointExtension, Regle, SeuilAlerte | — | — |
| Modèle (configuration d'une organisation) | Types, niveaux, règles et seuils propres au domaine, décrits comme des données | Type « Sonde d'humidité du sol » (grandeur humidité en %), niveaux exploitation, parcelle, secteur, règle d'irrigation | Type « Capteur de présence » (grandeur booléenne), niveaux bâtiment, étage, salle, règle « pièce vide, chauffage à 16 °C » |
| Instances (exécution) | Équipements, sites, mesures, alertes réels | Sonde n°42 sur la parcelle 3, mesure de 32 % | Détecteur n°05 dans la salle 204, présence = 0 |

Ajouter un nouveau type (un capteur de CO₂, un débitmètre) revient à ajouter des données au niveau du modèle : aucune classe n'est créée et le noyau n'est pas modifié. C'est le pattern Type Object, généralisé en architecture Adaptive Object Model.

> 📌 **INSÉRER — Figure 5 : Métamodèle de configuration** (une configuration par organisation, versionnée)
> Source : `jalon2/analyse/metamodele.puml`

### Invariants du métamodèle

| N° | Contrainte |
|---|---|
| I1 | Les noms de type (équipement, action) sont uniques dans une configuration. |
| I2 | Un type de nature CAPTEUR définit au moins une grandeur et aucune commande ; un type ACTIONNEUR définit au moins une commande. |
| I3 | Un niveau de site indique quel niveau peut être son parent ; ce graphe est sans cycle, et un niveau sans parent autorisé est une racine. Un site de niveau N n'a pour parent qu'un site d'un niveau autorisé. |
| I4 | Une condition simple compare une variable et un seuil de même type de valeur, avec des unités compatibles. |
| I5 | Une action référence une commande définie pour le type de l'actionneur visé et fournit tous les paramètres obligatoires. |
| I6 | Une organisation a une seule configuration ACTIVE ; les autres sont en BROUILLON ou ARCHIVÉES. On versionne ainsi une configuration sans toucher aux instances existantes. |
| I7 | Un type d'action ou un canal référence un point d'extension dont le module est activé pour l'organisation. |
| I8 | Une configuration a une seule politique d'arbitrage (ex. règle la plus récente, ou la plus restrictive). |

### Couverture des éléments configurables de l'énoncé

| Exigence de l'énoncé | Concept du métamodèle |
|---|---|
| Types de capteurs et d'actionneurs, grandeurs, unités et commandes | TypeEquipement, DefinitionGrandeur, Unite, DefinitionCommande, DefinitionParametre |
| Structure des sites de profondeur libre | NiveauSite (parent autorisé) et Site (arbre d'instances) |
| Règles d'automatisation | Regle, Condition (composite), Variable, Action |
| Seuils d'alerte, plages horaires, priorités entre règles en conflit | SeuilAlerte, PlageHoraire, Regle.priorite, PolitiqueArbitrage |
| Protocoles, sources externes, types d'actions, canaux d'alerte (extensions) | PointExtension, TypeAction, CanalNotification, ModuleExtension, ActivationModule |
| Plusieurs organisations, chacune avec sa configuration | Organisation, Configuration (une active par organisation) |

## 4.5 Diagrammes de séquence système (DSS)

La plateforme est traitée comme une boîte noire : les messages sont les opérations système que les acteurs déclenchent ou reçoivent, et les notes décrivent le comportement attendu, sans préjuger de la conception interne. Les huit DSS couvrent tous les cas d'utilisation qui ont un scénario à étapes ; les consultations et la gestion simple des organisations ou des seuils sont des saisies simples. Source : `jalon2/analyse/dss.puml`.

### DSS 1 — Définir un type de capteur ou d'actionneur
**Acteur :** Administrateur. **Cas d'utilisation :** Définir un type de capteur ; Définir un type d'actionneur.
L'administrateur demande la création, reçoit le catalogue, puis définit le type avec ses grandeurs ou ses commandes. La plateforme confirme la création. En cas d'erreur (nom déjà utilisé, unité inconnue, protocole non branché), rien n'est créé.

> 📌 **INSÉRER — Figure 6 : DSS 1** (`dss1_definir_type`)

### DSS 2 — Définir la structure d'un site et enregistrer un équipement
**Acteur :** Opérateur de site. **Cas d'utilisation :** Définir la structure d'un site ; Enregistrer un équipement.
L'opérateur crée les sites de haut en bas de l'arborescence, puis enregistre chaque équipement avec son type, son site et son adresse. L'équipement est enregistré hors ligne et passe en ligne à son premier message. Erreurs : niveau non autorisé, type inconnu, identifiant déjà utilisé, site hors périmètre.

> 📌 **INSÉRER — Figure 7 : DSS 2** (`dss2_site_equipement`)

### DSS 3 — Créer une règle d'automatisation
**Acteur :** Opérateur de site. **Cas d'utilisation :** Créer une règle d'automatisation ; Définir plages horaires et priorités.
L'opérateur ouvre l'éditeur, définit l'arbre de conditions, les actions, puis les plages horaires et la priorité (optionnelles) et valide. La plateforme contrôle la règle et l'active. Conflit potentiel : avertissement et choix d'une priorité ; règle invalide : liste d'erreurs.

> 📌 **INSÉRER — Figure 8 : DSS 3** (`dss3_creer_regle`)

### DSS 4 — Cycle d'automatisation : collecter, évaluer, commander
**Acteurs :** Capteur, Source de données externe, Actionneur, Canal de notification. **Cas d'utilisation :** Collecter les mesures ; Récupérer les données externes ; Évaluer les règles et déclencher les actions ; Envoyer un ordre à un actionneur.
Un capteur transmet une mesure. La plateforme la valide, interroge les sources externes si une règle en a besoin, évalue les règles actives, arbitre les conflits et envoie l'ordre retenu à l'actionneur, qui accuse réception. Cas limites : mesure invalide (rejet) ; donnée périmée (règle suspendue, RG8) ; ordre écarté par l'arbitrage ; échec de l'actionneur (alerte).

> 📌 **INSÉRER — Figure 9 : DSS 4** (`dss4_cycle_automatisation`)

### DSS 5 — Déclencher, diffuser et acquitter une alerte
**Acteurs :** Capteur, Canal de notification, Opérateur de site. **Cas d'utilisation :** Déclencher et diffuser une alerte ; Acquitter une alerte ; Recevoir les alertes.
Une mesure franchit un seuil pendant la durée définie : la plateforme crée l'alerte, la diffuse à chaque destinataire par ses canaux, puis l'opérateur l'acquitte. Échec sur un canal : essai du suivant ; acquittement refusé si l'opérateur n'est pas autorisé ou si l'alerte est déjà acquittée.

> 📌 **INSÉRER — Figure 10 : DSS 5** (`dss5_alerte`)

### DSS 6 — Déroger manuellement à une règle
**Acteurs :** Utilisateur final, Actionneur. **Cas d'utilisation :** Déroger manuellement à une règle.
L'utilisateur demande de forcer une commande pour une durée ; la plateforme vérifie ses droits, envoie l'ordre et écarte les règles visant cet actionneur jusqu'à l'expiration. Demande refusée (rôle, périmètre, commande inconnue) ou annulation anticipée (reprise par les règles).

> 📌 **INSÉRER — Figure 11 : DSS 6** (`dss6_derogation`)

### DSS 7 — Brancher un module d'extension
**Acteurs :** Administrateur, Système externe. **Cas d'utilisation :** Brancher un module de protocole ; Brancher une source externe ; Ajouter un type d'action ou un canal d'alerte.
L'administrateur dépose le module ; la plateforme vérifie son contrat, puis l'administrateur le configure pour une organisation. Après un test de connexion, le module est activé et apparaît dans le catalogue de l'organisation. Module non conforme : rejet ; test en échec : activation refusée.

> 📌 **INSÉRER — Figure 12 : DSS 7** (`dss7_module_extension`)

### DSS 8 — Définir un calendrier d'occupation et un quota de consommation
**Acteur :** Utilisateur final. **Cas d'utilisation :** Définir un calendrier d'occupation ; Définir un quota de consommation.
L'utilisateur saisit ses créneaux d'occupation et ses quotas. Ils deviennent des variables utilisables dans les règles. Erreurs : créneaux qui se chevauchent, site hors périmètre, grandeur inconnue, plafond invalide.

> 📌 **INSÉRER — Figure 13 : DSS 8** (`dss8_calendrier_quota`)

## 4.6 Traçabilité cas d'utilisation → modèle → séquence

| Cas d'utilisation | Classes principales | DSS |
|---|---|---|
| Gérer les organisations et les utilisateurs | Organisation, Utilisateur, Affectation | Saisie simple |
| Définir un type de capteur | TypeEquipement, DefinitionGrandeur, Unite | 1 |
| Définir un type d'actionneur | TypeEquipement, DefinitionCommande, DefinitionParametre | 1 |
| Définir la structure d'un site | Site, NiveauSite | 2 |
| Enregistrer un équipement | Equipement, Capteur, Actionneur | 2 |
| Collecter les mesures | Mesure, DefinitionGrandeur | 4, 5 |
| Consulter les mesures et l'historique | Mesure | Consultation |
| Récupérer les données externes | SourceExterne, DonneeExterne, VariableExterne | 4 |
| Définir un calendrier d'occupation | CalendrierOccupation, Creneau | 8 |
| Définir un quota de consommation | QuotaConsommation | 8 |
| Créer une règle d'automatisation | Regle, Condition, Variable, Action | 3 |
| Définir plages horaires et priorités | PlageHoraire, Regle.priorite, PolitiqueArbitrage | 3 |
| Évaluer les règles et déclencher les actions | Regle, Declenchement | 4 |
| Envoyer un ordre à un actionneur | OrdreCommande, Actionneur | 4, 6 |
| Déroger manuellement à une règle | Derogation, OrdreCommande | 6 |
| Définir des seuils d'alerte | SeuilAlerte, CanalNotification | Saisie simple (effet vu en 5) |
| Déclencher et diffuser une alerte | Alerte, Notification, CanalNotification | 5 |
| Acquitter une alerte | Acquittement, Alerte | 5 |
| Recevoir les alertes | Notification | 5 |
| Brancher un module de protocole | ModuleProtocole, ActivationModule | 7 |
| Brancher une source externe | ModuleSource, SourceExterne | 7 |
| Ajouter un type d'action ou un canal d'alerte | ModuleAction, ModuleCanal, TypeAction, CanalNotification | 7 |

## 4.7 Décisions d'analyse

- Capteur et Actionneur sont des spécialisations d'Équipement.
- Les conditions portent sur une abstraction unique, la Variable.
- Les conflits sont arbitrés par priorité, avec une politique configurable en cas d'égalité ; une dérogation prime sur toute règle.
- Une donnée externe périmée suspend la règle (RG8) : on n'agit jamais sur une donnée fausse.
- La configuration est versionnée et unique par organisation (une version active).
- Les modules sont activés par organisation, et le noyau ne dépend d'aucun module.
- **Agrégation des mesures d'un site** : quatre fonctions (dernière valeur, moyenne, minimum, maximum), choisies par configuration pour chaque variable.
- **Durée de conservation de l'historique** : donnée de la configuration de chaque organisation ; les mesures plus anciennes sont purgées.

---

# Partie 5 — Conception détaillée (J3)

Le jalon J2 a validé le découpage, le modèle du domaine et le métamodèle. Le jalon J3 passe de l'analyse (quoi) à la conception (comment), en gardant la traçabilité vers les 22 cas d'utilisation.

## 5.1 Règles de conception

1. **Le noyau ne nomme aucun domaine.** Les mots « humidité », « parcelle », « chauffage » n'apparaissent dans aucune classe, aucune interface, aucun paramètre.
2. **Le noyau ne dépend d'aucun module.** Il définit des interfaces ; les extensions les implémentent (inversion des dépendances).
3. **Pas de cycle entre sous-systèmes.** Quand deux sous-systèmes semblent avoir besoin l'un de l'autre, on les découple par une interface ou par un événement.

## 5.2 Application des principes SOLID

| Principe | Où il s'applique | Comment |
|---|---|---|
| **S** — responsabilité unique | Un sous-système = une responsabilité (J2). Dans Execution : MoteurRegles évalue, ArbitreConflits tranche, Dispatcher exécute les ordres. | Aucune classe ne fait deux de ces trois choses. Changer la politique d'arbitrage ne touche pas le moteur. |
| **O** — ouvert/fermé | Nouveau type d'équipement, nouvelle action, nouveau protocole, nouveau canal, nouvelle politique d'arbitrage, nouvelle fonction d'agrégation. | Tout ajout est une donnée de configuration (Type Object) ou une nouvelle implémentation d'une interface. Aucune classe du noyau n'est modifiée. |
| **L** — substitution de Liskov | NoeudSite (Site / Equipement), Condition (simple / composée), Variable (mesure / externe / utilisateur), EtatAlerte, IProtocole. | Toute implémentation respecte le contrat de son interface (section 5.6). Le moteur manipule l'interface sans `instanceof`. |
| **I** — ségrégation des interfaces | IConfigurationReader, IMesureReader, IContexteReader, IBusEvenements, IAutorisation, IRegistreModules et les 4 interfaces d'extension. | Chaque sous-système ne voit que la petite interface dont il a besoin. Une source météo n'a pas à connaître l'envoi d'ordres. |
| **D** — inversion des dépendances | Le noyau dépend de IProtocole, ISourceExterne, IAction, ICanalAlerte, jamais de LoRaWAN, Modbus ou SMS. | Les interfaces sont définies dans le noyau ; les modules dépendent du noyau. Le noyau obtient un module par IRegistreModules et n'écrit jamais `new ModuleLoRaWAN()`. |

## 5.3 Conception par sous-système

### Metamodele et Sites — Figure 14 (Type Object, Composite)

**Metamodele** décrit, par des données, ce qu'est un type d'équipement, une grandeur, une commande, une unité, un niveau de site, un type d'action. `Configuration` est versionnée (BROUILLON, ACTIVE, ARCHIVEE, invariant I6) et porte le critère d'arbitrage et la durée de conservation de l'historique. Il expose **IConfigurationReader** (lecture seule ; seule l'administration modifie la configuration). Il porte le pattern **Type Object** : ajouter un type est ajouter une donnée, pas une classe.

**Sites** porte l'arbre des lieux de profondeur libre. `NoeudSite` est l'interface commune ; `Site` est le composite ; `Equipement` est la feuille. `Site.ajouterEnfant()` vérifie par IConfigurationReader que le niveau de l'enfant est autorisé (RG1, I3). C'est le pattern **Composite** : une règle s'applique à un site et à ses descendants sans connaître la profondeur.

*Décision :* la configuration garde un **critère** d'arbitrage (une donnée), pas la stratégie elle-même. Sinon le Metamodele dépendrait d'Execution, alors qu'il ne doit dépendre de rien.

> 📌 **INSÉRER — Figure 14 : Metamodele et Sites** — source : `jalon3/meta_modele_sites.puml`

### Mesures et Contexte — Figure 15 (Observer, Strategy)

**Mesures** reçoit une `MesureBrute` du module de protocole, la valide par `DefinitionGrandeur.accepte()`, la stocke, puis **publie l'événement MesureRecue** sur `IBusEvenements`. Elle ne connaît ni le moteur de règles ni les alertes, ce qui est le pattern **Observer**. Elle détecte aussi les équipements silencieux et publie `EquipementHorsLigne`. Elle expose **IMesureReader** et **IBusEvenements**. `FonctionAgregation` (Derniere, Moyenne, Min, Max) est une **Strategy** : chaque variable choisit la sienne.

**Contexte** rassemble ce que les règles lisent et qui ne vient pas d'un capteur, plus l'abstraction commune `Variable`. `ContexteEvaluation` (instant, site) donne accès aux valeurs. `SourceExterne` rafraîchit ses données par l'`ISourceExterne` obtenue auprès d'IRegistreModules. Il expose **IContexteReader**.

*Choix :* une valeur périmée n'est pas remplacée silencieusement : `ValeurHorodatee.disponible = false`, que la condition traduit en INDETERMINE (RG8).

> 📌 **INSÉRER — Figure 15 : Mesures et Contexte** — source : `jalon3/mesures.puml`

### Regles — Figure 16 (Composite, Builder)

`Regle` (priorité, site cible, plages horaires, condition, actions), `PlageHoraire`, `Action`, `Derogation`. `Condition` est un **Composite** : `ConditionSimple` est la feuille, `ConditionComposee` (ET, OU, NON) le composite. Le résultat est à trois valeurs (VRAI, FAUX, INDETERMINE) selon la logique de Kleene : FAUX ET INDETERMINE = FAUX ; VRAI OU INDETERMINE = VRAI. `RegleBuilder` (pattern **Builder**) construit une règle valide : `construire()` contrôle les invariants I4 et I5 et renvoie la liste des erreurs, ce qui évite les règles invalides. `RepertoireRegles` donne les règles applicables à un site et à un instant, et la dérogation active d'un actionneur.

*Décision :* `Derogation` garde l'identifiant de l'utilisateur, pas un lien vers `Utilisateur`, pour que Regles ne dépende pas d'Administration.

> 📌 **INSÉRER — Figure 16 : Regles** — source : `jalon3/classes_regles.puml`

### Execution et points d'extension — Figure 17 (Strategy, Command, Observer, Adapter)

`MoteurRegles` est un **observateur** : il s'abonne à MESURE_RECUE, évalue les règles applicables et journalise chaque évaluation dans un `Declenchement`. `ArbitreConflits` écarte les ordres bloqués par une dérogation (RG5), garde la priorité la plus haute, et en cas d'égalité délègue à la `PolitiqueArbitrage` (PlusRecente, PlusRestrictive) : c'est une **Strategy**. `OrdreCommande` est la commande du pattern **Command** (statut CREE, ENVOYE, ACQUITTE, ECHEC, ANNULE ; origine REGLE ou DEROGATION), `Dispatcher` est l'invocateur et `IProtocole` le récepteur : on trace, on annule et on distingue règle et dérogation. `ServiceDerogation` vérifie les droits, enregistre la dérogation et crée un ordre d'origine DEROGATION. **Adapter :** `ModuleLoRaWAN` adapte la `BibliothequeLoRaWAN` du fabricant (trames d'octets) vers `IProtocole`. Les actions qui ne visent pas un actionneur passent par `IAction`.

> 📌 **INSÉRER — Figure 17 : Execution et points d'extension** — source : `jalon3/execution.puml`

### Alertes et Administration — Figure 18 (State, Factory Method)

`ServiceAlertes` est un **observateur** : il reçoit MesureRecue (et teste les `SeuilAlerte`), OrdreEchoue et EquipementHorsLigne (alertes système), et vérifie les droits par IAutorisation avant tout acquittement. `Alerte` délègue `notifier()` et `acquitter()` à son `EtatAlerte` (Active, Notifiee, Acquittee) : c'est le pattern **State**, qui concentre la règle RG6 au lieu de la disperser en `if`. `DiffuseurAlertes` essaie, pour chaque destinataire, ses canaux dans l'ordre et passe au suivant en cas d'échec.

**Administration** : `Organisation`, `Utilisateur`, `Affectation`, `ControleAcces` (implémente **IAutorisation**), `RegistreModules` (implémente **IRegistreModules**), `ActivationModule` (RG7). **Factory Method :** `FabriqueModule<T>` est le créateur abstrait ; sa méthode `creer()` est redéfinie par chaque fabrique concrète (FabriqueLoRaWAN, FabriqueMeteo, FabriqueSMS…) fournie avec le module. Le registre ne connaît que des fabriques abstraites, donc le noyau ne dépend d'aucun module.

> 📌 **INSÉRER — Figure 18 : Alertes et Administration** — source : `jalon3/alertes_administration.puml`

## 5.4 Dépendances finales entre sous-systèmes

Le sens des dépendances est strict et sans cycle.

- **Metamodele** ne dépend de rien. Tous les autres le lisent par IConfigurationReader.
- **Sites** dépend de Metamodele.
- **Mesures** dépend de Metamodele et de Sites (une mesure vient d'un capteur).
- **Contexte** dépend de Metamodele, Sites, Mesures (IMesureReader) et Administration (IRegistreModules).
- **Regles** dépend de Metamodele, Sites et Contexte.
- **Execution** dépend de Regles, Sites, Contexte, Metamodele, Mesures (IBusEvenements) et Administration (IAutorisation, IRegistreModules).
- **Alertes** dépend de Contexte, Metamodele, Mesures (IBusEvenements) et Administration (IAutorisation, IRegistreModules).
- **Administration** dépend de Metamodele et de Sites.
- **Mesures ne dépend ni d'Execution ni d'Alertes** : l'événement MesureRecue remplace l'appel direct. C'est ce qui supprime le cycle Mesures → Execution → Mesures.

## 5.5 Séquences de conception

Chaque séquence raffine un DSS de la partie 4 : mêmes acteurs, mais les messages passent entre les classes du noyau. Source : `jalon3/sequences.puml`.

| Figure | Séquence | Raffine | Messages clés | Patterns visibles |
|---|---|---|---|---|
| 19 | Cycle d'automatisation | DSS 4 | ModuleLoRaWAN → ServiceMesures.enregistrer → publier(MesureRecue) → MoteurRegles.surEvenement → Regle.evaluer → ArbitreConflits.arbitrer → Dispatcher.envoyer → OrdreCommande.executer → IProtocole.envoyer | Observer, Strategy, Command, Adapter |
| 20 | Alerte : déclencher, diffuser, acquitter | DSS 5 | ServiceAlertes.surEvenement → SeuilAlerte.franchi → Alerte (Active) → DiffuseurAlertes.diffuser → ICanalAlerte.envoyer (repli) → Alerte.notifier → IAutorisation.peut → Alerte.acquitter | Observer, State |
| 21 | Dérogation manuelle | DSS 6 | ServiceDerogation.deroger → IAutorisation.peut → Derogation → RepertoireRegles.enregistrerDerogation → OrdreCommande (DEROGATION) → Dispatcher.envoyer | Command |
| 22 | Brancher un module d'extension | DSS 7 | RegistreModules.deposer → FabriqueModule.verifierContrat → configurer → ActivationModule → instancier → creer → etat() → activer | Factory Method, Adapter |
| 23 | Créer une règle | DSS 3 | RegleBuilder (surSite, siCondition, alors, plage, priorite) → construire (contrôle I4, I5) → RepertoireRegles.sauver | Builder, Composite |

> 📌 **INSÉRER — Figure 19 : Cycle d'automatisation** (`seq19_cycle_automatisation`)
> 📌 **INSÉRER — Figure 20 : Alerte** (`seq20_alerte`)
> 📌 **INSÉRER — Figure 21 : Dérogation manuelle** (`seq21_derogation`)
> 📌 **INSÉRER — Figure 22 : Brancher un module d'extension** (`seq22_brancher_module`)
> 📌 **INSÉRER — Figure 23 : Créer une règle** (`seq23_creer_regle`)
> Source des 5 : `jalon3/sequences.puml`

## 5.6 Points d'extension et cycle de vie d'un module

Quatre points d'extension, un par interface définie par le noyau. Chacun a un contrat, un cycle de vie commun et des exemples dans les deux domaines.

| Point | Interface | Contrat (préconditions → postconditions) | Utilisé par | Irrigation | Bâtiment domotique |
|---|---|---|---|---|---|
| Protocoles | IProtocole : `envoyer(commande, parametres)`, `etat()` | La commande existe dans le type de l'équipement → l'ordre est acquitté ou une erreur typée est renvoyée ; jamais d'exception brute | Execution | LoRaWAN, Modbus RTU | KNX, Modbus TCP |
| Sources externes | ISourceExterne : `lire(cle) : DonneeExterne` | Retourne une valeur horodatée avec sa validité → ne bloque pas au-delà d'un délai ; erreur typée si indisponible | Contexte | Prévision de pluie, tarif de l'eau | Tarif de l'électricité, calendrier |
| Actions | IAction : `executer(ctx, parametres)` | Paramètres déjà contrôlés contre DefinitionCommande → renvoie un résultat (OK, ECHEC) | Execution | Appeler un webhook d'un système tiers | Publier un message sur une messagerie interne |
| Canaux d'alerte | ICanalAlerte : `envoyer(notification) : ResultatEnvoi` | Destinataire valide → résultat OK ou ECHEC, sans effet de bord | Alertes | SMS, push | E-mail, Telegram |

**Cycle de vie commun d'un module (figure 22) :** déposer la fabrique, vérifier le contrat, configurer pour une organisation, tester la connexion, activer, apparaître dans le catalogue de l'organisation. Un module non conforme est rejeté ; un test de connexion en échec refuse l'activation.

**Règle de découverte :** le noyau n'instancie jamais un module. Il demande à IRegistreModules le module d'une clé donnée, qui ne répond que si le module est activé pour l'organisation (RG7, I7).

## 5.7 Les patterns

L'énoncé exige au moins un pattern de création, un de structure et un de comportement. Nous en retenons neuf, chacun justifié par un besoin précis et visible sur les diagrammes.

| # | Famille | Pattern | Où (figure) | Problème | Alternative écartée | SOLID |
|---|---|---|---|---|---|---|
| 1 | Structure | Type Object / AOM | Metamodele (14) | Ajouter un type d'équipement, une grandeur ou une commande sans créer de classe | Une sous-classe par type (`SondeHumidite`, `Thermostat`…) : le noyau changerait à chaque domaine | O |
| 2 | Structure | Composite | Sites (14) ; conditions (16) | Appliquer une règle à un site et à tous ses descendants sans connaître la profondeur ; combiner des conditions imbriquées | Profondeur fixe de sites, liste plate de conditions : pas d'imbrication | O, L |
| 3 | Structure | Adapter | ModuleLoRaWAN (17) | Présenter au noyau des protocoles aux API très différentes (LoRaWAN, Modbus, KNX) sous une seule interface | `switch` sur le protocole dans le noyau : chaque nouveau protocole modifie le noyau | D, O |
| 4 | Comportement | Strategy | PolitiqueArbitrage (17) ; FonctionAgregation (15) | Plusieurs façons de départager un conflit ou d'agréger des mesures, choisies par configuration | Enum + `switch` dans ArbitreConflits : fermé à l'extension | O |
| 5 | Comportement | Command | OrdreCommande, Dispatcher (17) | Tracer, annuler et suivre le statut d'un ordre ; distinguer règle et dérogation | Appel direct `protocole.envoyer(...)` dans le moteur : pas de trace, pas d'annulation | S |
| 6 | Comportement | State | Alerte, EtatAlerte (18) | Cycle ACTIVE → NOTIFIEE → ACQUITTEE avec des opérations interdites selon l'état | Champ statut + `if` dans chaque méthode : règle RG6 dispersée | O, S |
| 7 | Comportement | Observer | IBusEvenements, IEcouteurEvenement (15, 17, 18) | Mesures doit prévenir Execution et Alertes sans les connaître | Appel direct depuis ServiceMesures : dépendance inverse et cycle | D |
| 8 | Création | Factory Method | FabriqueModule et fabriques concrètes (18) | Créer le bon module (protocole, source, action, canal) sans que le noyau connaisse sa classe concrète | `new ModuleLoRaWAN()` dans le noyau : le noyau dépendrait du module | D, O |
| 9 | Création | Builder | RegleBuilder (16) | Construire une règle valide (conditions, actions, plages, priorité) à partir de l'éditeur ou d'un fichier de configuration | Constructeur à huit paramètres ou setters successifs : objets invalides possibles | S |

**Rôles de chaque pattern sur les diagrammes**

| Pattern | Rôles |
|---|---|
| Composite (sites) | Composant : NoeudSite ; Composite : Site ; Feuille : Equipement |
| Composite (conditions) | Composant : Condition ; Composite : ConditionComposee ; Feuille : ConditionSimple |
| Adapter | Cible : IProtocole ; Adapté : BibliothequeLoRaWAN ; Adaptateur : ModuleLoRaWAN |
| Strategy | Contexte : ArbitreConflits / VariableMesure ; Stratégie : PolitiqueArbitrage / FonctionAgregation ; Concrètes : PlusRecente, PlusRestrictive / Derniere, Moyenne, Min, Max |
| Command | Commande : OrdreCommande ; Invocateur : Dispatcher ; Récepteur : IProtocole ; Client : MoteurRegles, ServiceDerogation |
| State | Contexte : Alerte ; État : EtatAlerte ; États concrets : Active, Notifiee, Acquittee |
| Observer | Sujet : IBusEvenements (BusEvenements) ; Observateur : IEcouteurEvenement ; Observateurs concrets : MoteurRegles, ServiceAlertes |
| Factory Method | Créateur : FabriqueModule ; Créateurs concrets : FabriqueLoRaWAN, FabriqueMeteo, FabriqueSMS ; Produits : IProtocole, ISourceExterne, ICanalAlerte |
| Builder | Builder : RegleBuilder ; Produit : Regle ; Client : l'éditeur de règles |

## 5.8 Décisions de conception

- **Agrégation des mesures** : `FonctionAgregation` est une Strategy avec quatre implémentations. Une agrégation plus riche s'ajouterait comme nouvelle implémentation, sans modifier le moteur.
- **Durée de conservation de l'historique** : attribut `dureeConservation` de `Configuration` ; une purge périodique la lit.
- **Données externes périmées** : résultat INDETERMINE (logique à trois valeurs) plutôt qu'une valeur par défaut ; la règle est journalisée SUSPENDU (RG8).
- **Dérogation** : traitée comme un `OrdreCommande` d'origine DEROGATION qui écarte les candidats des règles (RG5), pas comme une règle de priorité maximale. Elle reste visible et annulable.
- **Critère d'arbitrage** : la configuration garde un critère (donnée), Execution choisit la stratégie correspondante.
- **ContexteEvaluation dans Contexte** : placé dans Contexte (et non dans Execution) pour que Regles et Alertes puissent évaluer sans dépendre d'Execution, ce qui aurait créé un cycle Regles ↔ Execution.
- **Aucune modification du métamodèle** n'est nécessaire pour passer de J2 à J3 : la conception ajoute des classes d'exécution mais ne change aucun concept du modèle du domaine.

---

# Partie 6 — Architecture (J4)

Source : `jalon4/rapport.md`. Les figures 24 à 27 sont déjà générées (dossier `jalon4/`) ; les chemins d'image ci-dessous sont relatifs à la racine du projet.

## 6.1 Diagrammes d'objets : irrigation et bâtiment

Les deux diagrammes instancient les mêmes classes du métamodèle et du noyau. Chacun est découpé en quatre cadres : l'organisation et ses modules activés ; le modèle (types, unités, niveaux) ; les variables, la règle et le seuil ; les instances (sites, équipements, mesure). Les deux premiers cadres et le troisième sont des **données de configuration** ; le dernier est le niveau **instances** du tableau de l'énoncé.

Aucun objet ne porte une classe propre à un domaine : « Sonde d'humidité du sol », « Thermostat », « Parcelle » ou « Salle » sont des **valeurs d'attributs** (`TypeEquipement.nom`, `NiveauSite.nom`, `Site.nom`). C'est le pattern Type Object : changer de domaine, c'est changer de données.

![Figure 24 — Diagramme d'objets : configuration « Irrigation »](jalon4/fig24_objets_irrigation.png)

**Figure 24 — Diagramme d'objets : configuration « Irrigation »** — source : `objets_irrigation.puml`

![Figure 25 — Diagramme d'objets : configuration « Bâtiment domotique »](jalon4/fig25_objets_batiment.png)

**Figure 25 — Diagramme d'objets : configuration « Bâtiment domotique »** — source : `objets_batiment.puml`

**Mêmes classes du métamodèle, données différentes.** Les deux diagrammes instancient exactement les mêmes classes (Organisation, Configuration, NiveauSite, TypeEquipement, DefinitionGrandeur, DefinitionCommande, Site, Capteur, Actionneur, Mesure, Regle, ConditionSimple, Action, SeuilAlerte…). Seules les valeurs des attributs changent. C'est la preuve de la généricité : aucun objet ne porte une classe propre à un domaine.

### Comparaison irrigation / bâtiment

| Classe (identique) | Irrigation — valeurs | Bâtiment domotique — valeurs |
|---|---|---|
| Organisation | « Exploitation agricole bio » | « Université » |
| Configuration | v1, ACTIVE, critère PLUS_RESTRICTIVE, conservation 2 ans | v1, ACTIVE, critère PLUS_RECENTE, conservation 5 ans |
| NiveauSite (+ lien `parentsAutorises`) | Exploitation → Parcelle → Secteur | Bâtiment → Étage → Salle |
| Unite | %, min | °C, kWh |
| TypeEquipement (nature CAPTEUR) | Sonde d'humidité du sol ; Capteur de niveau de cuve | Capteur de présence ; Sonde de température ; Compteur d'énergie |
| DefinitionGrandeur | humidite (NOMBRE, 0–100 %) ; niveau (NOMBRE, 0–100 %) | presence (BOOLEEN) ; temperature (NOMBRE, −20–50 °C) ; consommation_horaire (NOMBRE, kWh) |
| TypeEquipement (nature ACTIONNEUR) | Électrovanne | Thermostat |
| DefinitionCommande + DefinitionParametre | Ouvrir(duree en min, obligatoire) | RéglerConsigne(consigne en °C, obligatoire) |
| TypeAction | « Commander un actionneur » | « Commander un actionneur » |
| Site (composite) | Exploitation 1 → Parcelle 3 → Secteur A | Bâtiment A → Étage 2 → Salle 204 |
| Capteur / Actionneur (feuilles) | sonde n°42 (Parcelle 3), cuve NC-01 ; électrovanne n°12 (Secteur A) | détecteur n°05, sonde TP-07, compteur CE-01 ; thermostat n°102 (Salle 204) |
| Mesure | sonde n°42 : 27 % | détecteur n°05 : false |
| VariableMesure + FonctionAgregation | humidite_parcelle (Moyenne, 30 min) ; niveau_cuve (Derniere) | temperature_salle (Moyenne, 15 min) ; presence_salle (Derniere) ; consommation_batiment (Derniere) |
| VariableExterne + SourceExterne | pluie_prevue_24h, source « meteo » | tarif_electricite, source « tarifs » |
| Regle | R-1 « Irriguer si sol sec et pas de pluie », priorité 1 | R-1 « Salle vide : consigne réduite », priorité 1 |
| PlageHoraire | tous les jours, 22:00–06:00 | LUN–VEN, 08:00–18:00 |
| ConditionSimple | humidité INF 30 ; pluie prévue EGAL 0 | présence EGAL false, maintenue 15 min |
| ConditionComposee | ET (2 enfants) | non utilisée : la règle n'a qu'une condition |
| Action | Ouvrir(duree = 20) sur l'électrovanne n°12 | RéglerConsigne(consigne = 16) sur le thermostat n°102 |
| SeuilAlerte | niveau_cuve INF 10 %, maintenu 5 min | consommation_batiment SUP 10 kWh |
| CanalNotification | « SMS exploitant » (module sms) | « E-mail gestionnaire » (module email) |
| ActivationModule | lorawan, meteo, sms | knx, tarifs, email |

**Lecture :** la colonne de gauche est la même pour les deux domaines ; seules les valeurs changent. La seule différence de structure est l'absence d'objet `ConditionComposee` côté bâtiment : la règle n'a qu'une condition, ce que le Composite permet (une `ConditionSimple` est directement une `Condition`). La classe reste disponible pour une règle plus riche, sans modification du noyau.

## 6.2 Diagramme de composants

![Figure 26 — Diagramme de composants : noyau et plugins](jalon4/fig26_composants.png)

**Figure 26 — Diagramme de composants : noyau et plugins** — source : `composants.puml`

Chaque sous-système du noyau devient un composant. Les interfaces fournies (lollipop) et requises (socket) sont exactement celles de `jalon3/paquetages.puml`. Les dépendances directes sans interface dédiée sont gardées en flèches pointillées «use», comme en J3.

### Rôle et interfaces de chaque composant

| Composant | Rôle | Fournit | Requiert | Dépendance directe |
|---|---|---|---|---|
| Metamodele | Décrit par des données les types, grandeurs, unités, commandes, niveaux et types d'action ; versionne la configuration | IConfigurationReader | — | — |
| Administration | Organisations, utilisateurs, rôles, contrôle d'accès, registre et activation des modules | IAutorisation, IRegistreModules | — | Metamodele, Sites |
| Sites | Arbre des lieux de profondeur libre et équipements (Composite) | — | IConfigurationReader | — |
| Mesures | Reçoit, valide, stocke et restitue les mesures ; publie les événements | IMesureReader, IBusEvenements | IConfigurationReader | Sites |
| Contexte | Variables, données externes, calendrier, quota ; contexte d'évaluation | IContexteReader | IConfigurationReader, IMesureReader, IRegistreModules, ISourceExterne | Sites |
| Regles | Règles, conditions (Composite), plages horaires, dérogations | — | IConfigurationReader, IContexteReader | Sites, Contexte |
| Execution | Évalue les règles, arbitre les conflits, exécute les ordres (Command) | — | IConfigurationReader, IContexteReader, IBusEvenements, IAutorisation, IRegistreModules, IProtocole, IAction | Regles, Sites |
| Alertes | Seuils, cycle de vie des alertes (State), diffusion et acquittement | — | IConfigurationReader, IContexteReader, IBusEvenements, IAutorisation, IRegistreModules, ICanalAlerte | — |

| Plugin | Paquetage d'extension | Réalise | Domaine |
|---|---|---|---|
| ModuleLoRaWAN | Protocoles | IProtocole | Irrigation |
| ModuleKNX | Protocoles | IProtocole | Bâtiment |
| ModuleModbus | Protocoles | IProtocole | Les deux (Modbus RTU / TCP) |
| ModuleMeteo | SourcesExternes | ISourceExterne | Les deux |
| ModuleTarifs | SourcesExternes | ISourceExterne | Bâtiment |
| ModuleSMS | ActionsEtCanaux | ICanalAlerte | Irrigation |
| ModuleEmail | ActionsEtCanaux | ICanalAlerte | Bâtiment |
| ModuleTelegram | ActionsEtCanaux | ICanalAlerte | Bâtiment |

Aucun module d'action concret n'est utilisé par les deux configurations : `IAction` reste un point d'extension disponible, requis par Execution.

### Vérifications

- **Le noyau ne dépend d'aucun plugin.** Toutes les flèches entre noyau et plugins partent des plugins : un plugin réalise un point d'extension, dépose sa fabrique auprès d'Administration, et un module de protocole transmet les mesures à Mesures.
- **Pas de cycle.** En remplaçant chaque interface requise par le composant qui la fournit, l'ordre Metamodele → Sites → Administration → Mesures → Contexte → Regles → Execution / Alertes est respecté : chaque composant ne dépend que de composants placés avant lui. La vérification a été faite automatiquement sur le source `composants.puml`.

### Comment un plugin se branche

Le branchement suit la figure 22 (J3), sans modifier le noyau :

1. Le plugin est livré avec sa **fabrique concrète** (par exemple `FabriqueLoRaWAN`), qui hérite de `FabriqueModule<T>` (Factory Method).
2. L'administrateur la dépose : `RegistreModules.deposer(fabrique)`. Le registre appelle `verifierContrat()` ; un module non conforme est rejeté.
3. L'administrateur configure le module pour une organisation : `RegistreModules.configurer(org, cle, parametres)` crée une `ActivationModule`, qui est testée (`tester()`) puis activée (`activer()`).
4. À l'exécution, le noyau ne fait jamais `new ModuleLoRaWAN()`. Il demande le module par sa clé : `IRegistreModules.protocole("lorawan")`, `source("meteo")`, `action(cle)` ou `canal("sms")`. Le registre ne répond que si le module est activé pour l'organisation (RG7, I7).
5. Les données de configuration désignent le module par cette même clé : `TypeEquipement.cleProtocole`, `SourceExterne.cleModule`, `TypeAction.cleModule`, `CanalNotification.cleModule` (voir les liens pointillés `cleModule` des figures 24 et 25).

Ajouter un protocole, une source, une action ou un canal revient donc à ajouter un composant plugin et sa fabrique : le noyau ne change pas (principe ouvert/fermé et inversion des dépendances).

## 6.3 Diagramme de déploiement

![Figure 27 — Diagramme de déploiement](jalon4/fig27_deploiement.png)

**Figure 27 — Diagramme de déploiement** — source : `deploiement.puml`

### Rôle de chaque nœud

| Nœud | Rôle | Liens et protocoles |
|---|---|---|
| Équipements de terrain (irrigation) | Sondes d'humidité, capteur de niveau de cuve, électrovannes | LoRaWAN (radio) vers la passerelle LoRaWAN |
| Équipements de terrain (bâtiment) | Capteurs de présence, sondes de température, compteur d'énergie, thermostats | KNX TP (bus filaire) vers la passerelle KNX/IP |
| Passerelle LoRaWAN / Passerelle KNX/IP | Relaient les trames entre le terrain et le serveur ; tampon local en cas de coupure | LoRaWAN sur IP (UDP, VPN) ; KNXnet/IP (VPN) |
| Serveur applicatif | Exécute l'artefact « noyau » (8 sous-systèmes) et les artefacts des modules (figure 26) | SQL vers les bases ; HTTPS vers les clients et les API ; SMTP vers le serveur e-mail |
| Base de configuration (relationnelle) | Organisations, configurations versionnées, sites, équipements, règles, seuils, activations de modules | SQL |
| Base de séries temporelles | Mesures et historique : déclenchements, ordres, alertes ; purge selon `Configuration.dureeConservation` | SQL |
| Poste client, smartphone | Tableau de bord, historique, acquittement des alertes, dérogations | HTTPS |
| Services externes | API météo, API tarifs, passerelle SMS, serveur e-mail | HTTPS (REST), HTTPS (API SMS), SMTP (TLS) |

Les deux bases sont séparées parce que leurs usages diffèrent : la configuration est peu volumineuse, lue souvent et modifiée rarement ; les mesures arrivent en flux continu et sont surtout lues par période.

### Mode dégradé

- **Coupure entre une passerelle et le serveur :** la passerelle garde les mesures dans son tampon local, avec leur horodatage d'origine, puis les renvoie à la reconnexion. Aucune mesure n'est perdue, et l'historique reste exact.
- **Équipement silencieux :** `ServiceMesures.verifierEquipementsSilencieux()` publie `EquipementHorsLigne` ; l'équipement passe HORS_LIGNE et une alerte est levée.
- **Service externe indisponible ou donnée périmée :** la variable est marquée indisponible (`ValeurHorodatee.disponible = false`), la condition vaut INDETERMINE et la règle est journalisée SUSPENDU (RG8). La plateforme n'agit jamais sur une donnée fausse.
- **Canal d'alerte en échec :** `DiffuseurAlertes` essaie le canal suivant du destinataire, et chaque échec est journalisé.

### Lien avec les besoins non fonctionnels (rapport J1, §8.2)

| Besoin | Exigence | Réponse de l'architecture |
|---|---|---|
| BNF4 — Fiabilité (mode dégradé) | Jamais de règle exécutée sur une donnée externe périmée ; repli sur le canal suivant | Validité des données externes (RG8, INDETERMINE → SUSPENDU) ; repli de canal dans DiffuseurAlertes ; tampon local des passerelles |
| BNF5 — Performance | Moins de 5 s entre la mesure et l'ordre ; alerte diffusée en moins d'une minute | Chemin direct terrain → passerelle → serveur ; évaluation déclenchée par événement (Observer), sans scrutation ; écriture des mesures dans une base dédiée qui ne ralentit pas la lecture de la configuration |
| BNF7 — Disponibilité | Fonctionnement 24 h/24 ; la panne d'un module n'arrête pas la plateforme | Chaque module est un artefact séparé, obtenu par IRegistreModules : un module en panne n'est pas utilisé, les autres continuent ; les passerelles tamponnent pendant une coupure du serveur |

---

# Partie 7 — Troisième instanciation (soutenance)

> 🚧 **À FAIRE.** Domaine choisi : ✏️ serre ou espaces verts.

**Domaine choisi :** ✏️ À COMPLÉTER, avec 3 lignes de justification.

> 🚧 **À CRÉER — Figure 28 : Diagramme d'objets du 3e domaine** (même présentation que les figures 24 et 25 ; partir de `jalon4/objets_irrigation.puml`).

**Ce qui a été ajouté** (uniquement des données, éventuellement un module) :

| Élément | Nature | Détail |
|---|---|---|
| ✏️ Types d'équipement | Configuration | |
| ✏️ Niveaux de site | Configuration | |
| ✏️ Règles et seuils | Configuration | |
| ✏️ Module (si besoin) | Extension | |

**Aucune classe du noyau modifiée.**

---

# Conclusion

**Ce qui est atteint.** Nous avons conçu un noyau générique de huit sous-systèmes, sans aucune notion propre à un domaine. Deux domaines très différents, l'irrigation et le bâtiment domotique, sont instanciés par de la seule configuration. Les protocoles, sources externes, actions et canaux se branchent par quatre points d'extension documentés. Neuf patterns justifiés structurent la conception, les dépendances sont sans cycle, et Les diagrammes d'objets, de composants et de déploiement montrent le noyau instancié, assemblé avec ses plugins et déployé. 🚧 *Compléter avec le résultat de la 3e instanciation.*

**Limites.**

- Pas d'escalade des alertes : une alerte non acquittée n'est pas remontée à un autre destinataire.
- Agrégation limitée à quatre fonctions (dernière valeur, moyenne, minimum, maximum).
- Les règles d'arbitrage en cas d'égalité se limitent à deux politiques (la plus récente, la plus restrictive).
- Un seul serveur applicatif (figure 27) : la disponibilité repose sur l'isolement des modules et le tampon des passerelles, pas sur une redondance du serveur.
- Évaluation des performances (BNF5 : 5 s, 1 min) non mesurée : c'est un objectif de conception, pas un résultat.

**Perspectives.**

- Escalade automatique des alertes, avec délais configurables.
- Nouvelles fonctions d'agrégation (médiane, percentile), ajoutées comme nouvelles implémentations de FonctionAgregation.
- Autres domaines (serre, espaces verts, industrie) par simple configuration.
- Éditeur graphique de règles et de configuration.

---

# Annexes

## Annexe A — Sources PlantUML

| Figure | Fichier |
|---|---|
| UC1 | `jalon1/uc_irrigation.puml` |
| UC2 | `jalon1/uc_batiment.puml` |
| UC3 | `jalon1/uc_generique.puml` |
| UC4 à UC12 | `jalon1/uc_par_sous_systeme.puml` |
| P1 | `jalon3/paquetages.puml` |
| 1 à 4 | `jalon2/analyse/model.puml` |
| E1 à E4 (états) | `jalon2/analyse/diagetats.puml` |
| 5 | `jalon2/analyse/metamodele.puml` |
| 6 à 13 | `jalon2/analyse/dss.puml` |
| 14 | `jalon3/meta_modele_sites.puml` |
| 15 | `jalon3/mesures.puml` |
| 16 | `jalon3/classes_regles.puml` |
| 17 | `jalon3/execution.puml` |
| 18 | `jalon3/alertes_administration.puml` |
| 19 à 23 | `jalon3/sequences.puml` |
| 24 | `jalon4/objets_irrigation.puml` |
| 25 | `jalon4/objets_batiment.puml` |
| 26 | `jalon4/composants.puml` |
| 27 | `jalon4/deploiement.puml` |
| 28 | 🚧 à créer (3e instanciation) |

✏️ Coller ici le code source de chaque fichier, ou joindre les fichiers avec le rapport.

## Annexe B — Fiches détaillées

Les cinq fiches sont dans le corps du rapport (section 2.4).

## Annexe C — Numérotation des figures

| Plage | Contenu |
|---|---|
| UC1 à UC12 | Cas d'utilisation (partie 2) |
| P1 | Paquetages (partie 3) |
| 1 à 5 | Modèle du domaine (4) et métamodèle (1) |
| E1 à E4 | 4 diagrammes d'états |
| 6 à 13 | DSS 1 à 8 |
| 14 à 18 | Classes de conception |
| 19 à 23 | Séquences de conception |
| 24 à 27 | Architecture : objets irrigation (24), objets bâtiment (25), composants (26), déploiement (27) |
| 28 | 3e instanciation |

## Annexe D — Contrôles de cohérence avant dépôt

Corrigés dans les fichiers du projet :

- [x] **Le domaine 2 porte le même nom partout** : « bâtiment domotique » (J1, J2, J3, J4, figure 25 régénérée). « Université » est le nom de l'organisation d'exemple.
- [x] **Numérotation des figures** : UC1 à UC12 et P1 pour J1 et J2, 1 à 13 pour l'analyse (états : E1 à E4), 14 à 23 pour J3, 24 à 27 pour J4 (annexe C).
- [x] **Nombre d'acteurs** : 8 (Horloge comprise), dans J1, J2 et les trois diagrammes `uc_generique`, `uc_irrigation`, `uc_batiment`.
- [x] **`jalon1/uc_generique.puml`** est le vrai diagramme générique (il contenait celui de l'irrigation).
- [x] **Relations «include» / «extend»** des diagrammes d'irrigation et de bâtiment alignées sur la section 2.2 (déroger : include ; alerte : extend de collecter et d'envoyer un ordre ; pas de include collecter).
- [x] **Tableau J2 des dépendances** aligné sur les dépendances finales (section 5.4).
- [x] **Noms de fichiers** cités par J2 et J3 corrigés ; `jalon3/rapport.puml` renommé `rapport.md` ; `classses.puml` renommé `classes_regles.puml`.
- [x] **Exemples d'IAction** : des actions sans actionneur (webhook, messagerie).

À faire par le groupe :

- [ ] **Fichiers en double dans `jalon1/`** : `us_irrigation.puml` (identique à `uc_irrigation.puml`) et `us_par_ss_syteme.puml` (ancienne version de `uc_par_sous_systeme.puml`) sont à supprimer. La suppression a été refusée dans cette session : `git rm` ou suppression manuelle. `jalon2/paquetages.puml` peut rester comme version J2.
- [ ] **Noms des cas d'utilisation** identiques dans les diagrammes et les DSS : les 22 noms génériques de la section 2.3 sont ceux des diagrammes génériques ; vérifier à l'export que les libellés des diagrammes de domaine (propres au domaine) restent associés au bon cas générique.
- [ ] **Décisions de conception ouvertes** (liste dans `jalon4/rapport.md` §9.2) : énumérations non définies, PolitiqueArbitrage et contenu de Configuration entre les figures 5 et 14, interface de réception des mesures, fabriques concrètes sur la figure 18.
- [ ] Responsables de cohérence par jalon, 3e instanciation.
- [ ] Exporter les PNG des diagrammes de J1 à J3 (marqueurs 📌).
