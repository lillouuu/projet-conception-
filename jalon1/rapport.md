# Rapport du jalon J1 — Étude de besoins et cas d'utilisation
 
**Projet de conception GL3 — Sujet 3 : plateforme générique de supervision et d'automatisation par capteurs**
 
**Groupe :** Loua Klai, Zeinab Mansour, Wala Selmi, Yahya Dhahouathi
**Domaine de référence :** irrigation d'une exploitation agricole
**Second domaine :** bâtiment domotique (chauffage, climatisation, électricité), appliqué à un bâtiment universitaire
 
---
 
## Sommaire
 
1. Objectif de l'étude
2. Critères de comparaison
3. Domaine de référence : l'irrigation d'une exploitation agricole
4. Second domaine : le bâtiment domotique
5. Synthèse comparative
6. Ce que les deux domaines ont en commun
7. Acteurs
8. Besoins fonctionnels et non fonctionnels
9. Cas d'utilisation
10. Fiches détaillées des cas principaux
 
---
 
## 1. Objectif de l'étude
Cette étude analyse les solutions qui existent déjà pour deux domaines : le domaine de référence imposé (l'irrigation d'une exploitation agricole) et le second domaine choisi (le bâtiment domotique : chauffage, climatisation et électricité). Elle sert trois buts :
 
- comprendre ce que les solutions actuelles savent faire et ce qu'elles ne font pas ;
- en déduire les acteurs, les besoins et les cas d'utilisation de chaque domaine ;
- isoler ce qui est commun aux deux domaines, c'est-à-dire le futur noyau générique de la plateforme.
 
Dans les deux domaines, le schéma est le même : **des capteurs mesurent, des règles décident, des actionneurs agissent.**
 
## 2. Critères de comparaison
 
Chaque solution est examinée selon les mêmes critères, tirés des exigences du sujet.
 
| Critère | Question posée |
|---|---|
| Périmètre | La solution couvre-t-elle un seul domaine ou plusieurs ? |
| Équipements | Accepte-t-elle des capteurs et actionneurs de tout fabricant, ou seulement les siens ? |
| Règles | L'utilisateur peut-il définir ses propres règles, avec conditions multiples, plages horaires et priorités ? |
| Structure des sites | La hiérarchie des lieux est-elle libre (profondeur variable) ? |
| Multi-organisations | Plusieurs organisations peuvent-elles utiliser la même plateforme avec leur propre configuration ? |
| Extensibilité | Peut-on brancher de nouveaux protocoles, sources externes, actions ou canaux d'alerte sans modifier la solution ? |
 
## 3. Domaine de référence : l'irrigation d'une exploitation agricole
 
### 3.1 Le besoin
 
Un exploitant veut arroser au bon moment et en bonne quantité, selon l'humidité du sol, la météo et le type de culture. Exemple de règle : « si l'humidité du sol est sous 30 % et qu'aucune pluie n'est prévue, irriguer 20 minutes ». Le site a une structure naturelle : exploitation, parcelle, secteur.
 
### 3.2 Solutions existantes
 
**CropX** associe des sondes de sol et un logiciel en ligne. Ses sondes mesurent l'humidité, la température et la conductivité électrique du sol. La plateforme croise ces données avec les prévisions météo, des modèles de culture et des images satellites pour produire des recommandations d'irrigation par parcelle. Elle peut se connecter à des contrôleurs de vannes pour une commande à distance lorsque l'installation le permet. Son modèle économique repose sur l'achat des sondes et un abonnement annuel par sonde.
 
**Netafim** et **Rain Bird** sont des constructeurs de matériel d'irrigation. Ils proposent des programmateurs et des solutions de pilotage numérique associées à leurs équipements : programmation des cycles, commande de vannes, supervision à distance.
 
### 3.3 Limites constatées
 
- Les solutions sont spécifiques à l'agriculture : on ne peut pas les réutiliser pour un autre domaine.
- Elles sont souvent liées à un fabricant : la solution fonctionne au mieux avec ses propres sondes et son propre matériel.
- Le coût d'entrée est élevé : achat et installation des capteurs, abonnements.
- Les règles personnalisées sont limitées : les recommandations viennent de modèles agronomiques propriétaires plutôt que de règles que l'exploitant écrit lui-même.
- Les priorités entre règles en conflit et l'intégration de nouvelles sources (tarif de l'eau, par exemple) ne sont pas configurables librement par l'utilisateur.
 
## 4. Second domaine : le bâtiment domotique
 
### 4.1 Le besoin
 
Un occupant ou un gestionnaire veut réduire sa consommation d'énergie tout en gardant le confort selon sa présence dans le local contrôlé. Il pilote automatiquement le chauffage, la climatisation et les appareils électriques selon la présence, la température, l'heure et le prix de l'électricité. Exemples de règles :
 
- « si la pièce est vide depuis 15 minutes, éteindre le chauffage » ;
- « si la température dépasse 26 °C et que quelqu'un est présent, lancer la climatisation » ;
- « pendant les heures où l'électricité est chère, différer les charges non essentielles ».
 
La structure du site est hiérarchique : bâtiment, étage, pièce. Elle s'applique à une habitation comme à un bâtiment plus grand, par exemple un bâtiment universitaire.
 
### 4.2 Solutions existantes
 
| Solution | Ce qu'elle fait | Limites principales |
|---|---|---|
| tado° | Thermostats et têtes thermostatiques connectés, pilotage du chauffage et de la climatisation, géolocalisation des occupants, détection de fenêtre ouverte | Centrée sur le chauffage et la climatisation, écosystème du fabricant, règles prédéfinies plutôt que librement composées |
| Netatmo (groupe Legrand) | Thermostats, vannes connectées, programmation par pièce et par plage horaire | Écosystème propre à la marque, peu d'ouverture à d'autres équipements |
| Google Nest Thermostat | Thermostat qui apprend les habitudes et ajuste la température | Très peu de règles définies par l'utilisateur, un seul type d'équipement |
| Schneider Electric Wiser | Gestion résidentielle du chauffage, de l'éclairage et de l'énergie dans un même écosystème | Lié à la gamme du fabricant, usage orienté particuliers |
| Shelly | Relais et compteurs d'énergie connectés pour commander des charges électriques et mesurer la consommation | Matériel avant tout : l'intelligence de décision reste limitée sans plateforme tierce |
| Home Assistant | Plateforme domotique libre, très ouverte, avec de nombreuses intégrations et des automatisations configurables | Pensée pour un foyer, pas pour plusieurs organisations ; configuration technique ; pas de modèle formel de sites hiérarchiques ni de gestion des priorités |
 
### 4.3 Limites constatées
 
- Les solutions sont cloisonnées par fabricant : l'interopérabilité entre marques est limitée.
- Chaque produit couvre un aspect (chauffage, climatisation ou électricité) ; les règles qui croisent les trois sont rares.
- Les règles sont souvent de simples « si… alors… », sans priorités formelles ni résolution de conflits (par exemple chauffage et économie d'électricité en même temps).
- La hiérarchie des lieux est limitée (maison, pièces) et il n'y a pas de notion de plusieurs organisations partageant la même plateforme.
- L'intégration de sources externes (tarif de l'électricité, météo) dépend de ce que chaque marque a prévu.
- Ajouter un nouveau type d'équipement ou de canal d'alerte suppose en général d'attendre le fabricant.
 
## 5. Synthèse comparative
 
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
 
## 6. Ce que les deux domaines ont en commun
 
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
 
Ce tableau donne le contenu du noyau générique : capteurs et actionneurs décrits par un métamodèle, sites hiérarchiques, règles, alertes, priorités, sources externes, saisies de l'utilisateur. Tout ce qui est propre à un domaine (types de capteurs, seuils, structure des lieux) devient de la configuration.
 
## 7. Acteurs
 
Huit acteurs sont retenus : trois humains et cinq systèmes ou équipements. Ce sont des rôles : une même personne peut en cumuler plusieurs.
 
| Acteur | Type | Objectif | Irrigation | Bâtiment domotique |
|---|---|---|---|---|
| Administrateur | Principal (humain) | Gérer les organisations, les utilisateurs et les modules d'extension ; définir les types de capteurs et d'actionneurs | Responsable technique agricole | Gestionnaire de parc immobilier |
| Opérateur de site | Principal (humain) | Décrire la structure du site, enregistrer les équipements, configurer règles, seuils et priorités, acquitter les alertes | Exploitant agricole | Responsable énergie |
| Utilisateur final | Principal (humain) | Consulter les mesures, saisir un calendrier et un quota, déroger manuellement, recevoir les alertes | Ouvrier agricole | Occupant |
| Capteur | Secondaire (matériel) | Mesurer et transmettre les mesures | Sonde d'humidité, pluviomètre | Présence, température, compteur d'énergie |
| Actionneur | Secondaire (matériel) | Exécuter les commandes reçues | Électrovanne, pompe | Thermostat, climatiseur, relais |
| Source de données externe | Secondaire (système) | Fournir des données de contexte | Service météo | Tarifs de l'électricité, météo, calendrier |
| Canal de notification | Secondaire (système) | Acheminer les alertes vers les destinataires | SMS, notification mobile | E-mail, notification mobile, Telegram |
| Horloge | Secondaire (système) | Déclencher l'évaluation des règles au début d'une plage horaire | Début de la plage d'irrigation nocturne (22 h) | Début de la plage de chauffage (8 h) |
 
Choix de modélisation :
 
- Capteur et Actionneur sont des spécialisations d'Équipement.
- L'Horloge est un acteur secondaire : sans elle, « Évaluer les règles et déclencher les actions » n'aurait aucun déclencheur quand une règle démarre à heure fixe, sans mesure nouvelle.
- Le technicien de maintenance est fusionné avec l'Opérateur de site.
 
## 8. Besoins
 
### 8.1 Besoins fonctionnels
 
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
 
### 8.2 Besoins non fonctionnels
 
| N° | Catégorie | Besoin | Critère de vérification |
|---|---|---|---|
| BNF1 | Généricité | Ajouter un domaine, un type d'équipement, un protocole ou un canal sans modifier le noyau. | Aucune classe du noyau ne change lors de l'ajout d'un domaine. |
| BNF2 | Isolation des organisations | Les données et la configuration d'une organisation sont invisibles pour les autres. | Toute donnée appartient à une seule organisation ; une seule configuration active par organisation. |
| BNF3 | Sécurité | Chaque action est autorisée selon le rôle (administrateur, opérateur, utilisateur final) et le périmètre de site. | Les dérogations et les acquittements enregistrent qui les a faits. |
| BNF4 | Fiabilité (mode dégradé) | Une règle ne s'exécute jamais sur une donnée externe périmée ; si un canal d'alerte échoue, le canal suivant est essayé. | La règle est suspendue et l'événement est journalisé. |
| BNF5 | Performance | Réagir rapidement à une mesure et à un seuil franchi. | Objectif : moins de 5 s entre la mesure et l'ordre ; alerte diffusée en moins d'une minute. |
| BNF6 | Traçabilité | Mesures, déclenchements de règles, ordres et alertes sont horodatés et conservés. | Durée de conservation configurable par organisation. |
| BNF7 | Disponibilité | La supervision fonctionne en continu ; la panne d'un module n'arrête pas la plateforme. | Fonctionnement 24 h/24 ; modules isolés. |
| BNF8 | Interopérabilité | Aucune dépendance à un fabricant. | Tout équipement est accessible dès qu'un module de son protocole est branché. |
| BNF9 | Utilisabilité | Créer une règle sans programmer. | Une configuration invalide est refusée avec la liste des erreurs. |
| BNF10 | Évolutivité | Faire évoluer la configuration sans casser l'existant. | La configuration est versionnée ; les équipements et mesures existants restent valides. |
 
## 9. Cas d'utilisation
 
### 9.1 Diagrammes
 
Quatre fichiers de diagrammes sont fournis (sources PlantUML jointes) :
 
- **Figure 1 — Cas d'utilisation de la plateforme générique (noyau)** : `uc_generique.puml`
- **Figure 2 — Instanciation 1 : irrigation agricole** : `uc_irrigation.puml`
- **Figure 3 — Instanciation 2 : bâtiment domotique** : `uc_batiment.puml`
- **Figures 4 à 12 — Cas d'utilisation par sous-système** (8 sous-systèmes du noyau + points d'extension) : `uc_par_sous_systeme.puml`
 
<!-- Insérer ici les images exportées depuis PlantUML -->
![Figure 1 — Cas d'utilisation génériques](uc_generique.png)
![Figure 2 — Irrigation agricole](uc_irrigation.png)
![Figure 3 — Bâtiment domotique](uc_batiment.png)
 
Les deux diagrammes de domaine reprennent les cas génériques avec les libellés du domaine : mêmes acteurs (rôle générique et rôle du domaine) et mêmes relations «include» / «extend». Le domaine n'est donc qu'une configuration du noyau.
 
### 9.2 Relations entre cas d'utilisation
 
| Relation | Signification |
|---|---|
| « Évaluer les règles et déclencher les actions » **«include»** « Envoyer un ordre à un actionneur » | Une règle vraie produit un ordre. |
| « Récupérer les données externes » **«extend»** « Évaluer les règles… » | Seulement si une règle utilise une donnée externe (météo, tarif). |
| « Déroger manuellement à une règle » **«include»** « Envoyer un ordre à un actionneur » | La dérogation est un cas autonome lancé par l'utilisateur ; tant qu'elle est active, les ordres des règles visant cet actionneur sont écartés. |
| « Définir plages horaires et priorités » **«extend»** « Créer une règle d'automatisation » | Une règle peut exister sans plage horaire ni priorité particulière. |
| « Déclencher et diffuser une alerte » **«extend»** « Collecter les mesures » | Seulement si une mesure franchit un seuil. |
| « Déclencher et diffuser une alerte » **«extend»** « Envoyer un ordre à un actionneur » | Seulement si l'actionneur ne répond pas. |

Chaque cas de base d'un «extend» déclare son point d'extension (« donnée externe requise », « plage horaire et priorité », « seuil d'alerte franchi », « actionneur sans réponse »).

« Évaluer les règles et déclencher les actions » n'inclut pas « Collecter les mesures » : l'arrivée d'une mesure **déclenche** l'évaluation, de même que l'Horloge au début d'une plage horaire. Une inclusion voudrait dire que chaque évaluation collecte une mesure, ce qui est faux pour une règle planifiée.
 
### 9.3 Cas d'utilisation et instanciations
 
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
 
## 10. Fiches détaillées des cas principaux
 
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
 
---
 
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
 
---
 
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
 
---
 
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
 
---
 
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
 