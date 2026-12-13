# Étape 7 — Architecture (jalon J4)

**Projet de conception GL3 — Sujet 3 : plateforme générique de supervision et d'automatisation par capteurs**

**Groupe :** Loua Klai, Zeinab Mansour, Wala Selmi, Yahya Dhahouathi
**Responsable de la cohérence du modèle pour ce jalon :** _à compléter_

---

## 1. Objet du jalon

Le jalon J3 a fixé la conception détaillée du noyau : classes par sous-système, séquences de conception et patterns (figures 14 à 23). Ce jalon J4 montre comment ce noyau est **instancié**, **assemblé** et **déployé** :

- deux diagrammes d'objets, un par domaine, construits avec les mêmes classes du métamodèle (figures 24 et 25) : c'est la preuve de la généricité ;
- le diagramme de composants : les 8 sous-systèmes du noyau, leurs interfaces fournies et requises, et les plugins branchés sur les points d'extension (figure 26) ;
- le diagramme de déploiement : terrain, passerelles, serveur, bases de données, clients et services externes (figure 27) ;
- les gabarits d'analyse d'impact des trois demandes de changement ;
- la matrice de traçabilité finale, du besoin au composant ;
- le gabarit de la revue croisée.

Les noms de classes, d'interfaces et de sous-systèmes sont ceux de J3 (`jalon3/*.puml`, `jalon3/paquetages.puml`). Aucun élément nouveau n'est introduit, sauf les modules concrets (ModuleKNX, ModuleMeteo, ModuleEmail…) qui réalisent les points d'extension.

---

## 2. Diagrammes d'objets

Les deux diagrammes instancient les mêmes classes du métamodèle et du noyau. Chacun est découpé en quatre cadres : l'organisation et ses modules activés ; le modèle (types, unités, niveaux) ; les variables, la règle et le seuil ; les instances (sites, équipements, mesure). Les deux premiers cadres et le troisième sont des **données de configuration** ; le dernier est le niveau **instances** du tableau de l'énoncé.

Aucun objet ne porte une classe propre à un domaine : « Sonde d'humidité du sol », « Thermostat », « Parcelle » ou « Salle » sont des **valeurs d'attributs** (`TypeEquipement.nom`, `NiveauSite.nom`, `Site.nom`). C'est le pattern Type Object : changer de domaine, c'est changer de données.

![Figure 24 — Diagramme d'objets : configuration « Irrigation »](fig24_objets_irrigation.png)

**Figure 24 — Diagramme d'objets : configuration « Irrigation »** — source : `objets_irrigation.puml`

![Figure 25 — Diagramme d'objets : configuration « Bâtiment domotique »](fig25_objets_batiment.png)

**Figure 25 — Diagramme d'objets : configuration « Bâtiment domotique »** — source : `objets_batiment.puml`

### 2.1 Comparaison irrigation / bâtiment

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

---

## 3. Diagramme de composants

![Figure 26 — Diagramme de composants : noyau et plugins](fig26_composants.png)

**Figure 26 — Diagramme de composants : noyau et plugins** — source : `composants.puml`

Chaque sous-système du noyau devient un composant. Les interfaces fournies (lollipop) et requises (socket) sont exactement celles de `jalon3/paquetages.puml`. Les dépendances directes sans interface dédiée sont gardées en flèches pointillées «use», comme en J3.

### 3.1 Rôle et interfaces de chaque composant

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

### 3.2 Vérifications

- **Le noyau ne dépend d'aucun plugin.** Toutes les flèches entre noyau et plugins partent des plugins : un plugin réalise un point d'extension, dépose sa fabrique auprès d'Administration, et un module de protocole transmet les mesures à Mesures.
- **Pas de cycle.** En remplaçant chaque interface requise par le composant qui la fournit, l'ordre Metamodele → Sites → Administration → Mesures → Contexte → Regles → Execution / Alertes est respecté : chaque composant ne dépend que de composants placés avant lui. La vérification a été faite automatiquement sur le source `composants.puml`.

### 3.3 Comment un plugin se branche

Le branchement suit la figure 22 (J3), sans modifier le noyau :

1. Le plugin est livré avec sa **fabrique concrète** (par exemple `FabriqueLoRaWAN`), qui hérite de `FabriqueModule<T>` (Factory Method).
2. L'administrateur la dépose : `RegistreModules.deposer(fabrique)`. Le registre appelle `verifierContrat()` ; un module non conforme est rejeté.
3. L'administrateur configure le module pour une organisation : `RegistreModules.configurer(org, cle, parametres)` crée une `ActivationModule`, qui est testée (`tester()`) puis activée (`activer()`).
4. À l'exécution, le noyau ne fait jamais `new ModuleLoRaWAN()`. Il demande le module par sa clé : `IRegistreModules.protocole("lorawan")`, `source("meteo")`, `action(cle)` ou `canal("sms")`. Le registre ne répond que si le module est activé pour l'organisation (RG7, I7).
5. Les données de configuration désignent le module par cette même clé : `TypeEquipement.cleProtocole`, `SourceExterne.cleModule`, `TypeAction.cleModule`, `CanalNotification.cleModule` (voir les liens pointillés `cleModule` des figures 24 et 25).

Ajouter un protocole, une source, une action ou un canal revient donc à ajouter un composant plugin et sa fabrique : le noyau ne change pas (principe ouvert/fermé et inversion des dépendances).

---

## 4. Diagramme de déploiement

![Figure 27 — Diagramme de déploiement](fig27_deploiement.png)

**Figure 27 — Diagramme de déploiement** — source : `deploiement.puml`

### 4.1 Rôle de chaque nœud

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

### 4.2 Mode dégradé

- **Coupure entre une passerelle et le serveur :** la passerelle garde les mesures dans son tampon local, avec leur horodatage d'origine, puis les renvoie à la reconnexion. Aucune mesure n'est perdue, et l'historique reste exact.
- **Équipement silencieux :** `ServiceMesures.verifierEquipementsSilencieux()` publie `EquipementHorsLigne` ; l'équipement passe HORS_LIGNE et une alerte est levée.
- **Service externe indisponible ou donnée périmée :** la variable est marquée indisponible (`ValeurHorodatee.disponible = false`), la condition vaut INDETERMINE et la règle est journalisée SUSPENDU (RG8). La plateforme n'agit jamais sur une donnée fausse.
- **Canal d'alerte en échec :** `DiffuseurAlertes` essaie le canal suivant du destinataire, et chaque échec est journalisé.

### 4.3 Lien avec les besoins non fonctionnels (rapport J1, §8.2)

| Besoin | Exigence | Réponse de l'architecture |
|---|---|---|
| BNF4 — Fiabilité (mode dégradé) | Jamais de règle exécutée sur une donnée externe périmée ; repli sur le canal suivant | Validité des données externes (RG8, INDETERMINE → SUSPENDU) ; repli de canal dans DiffuseurAlertes ; tampon local des passerelles |
| BNF5 — Performance | Moins de 5 s entre la mesure et l'ordre ; alerte diffusée en moins d'une minute | Chemin direct terrain → passerelle → serveur ; évaluation déclenchée par événement (Observer), sans scrutation ; écriture des mesures dans une base dédiée qui ne ralentit pas la lecture de la configuration |
| BNF7 — Disponibilité | Fonctionnement 24 h/24 ; la panne d'un module n'arrête pas la plateforme | Chaque module est un artefact séparé, obtenu par IRegistreModules : un module en panne n'est pas utilisé, les autres continuent ; les passerelles tamponnent pendant une coupure du serveur |

---

## 5. Demandes de changement

Les énoncés exacts des trois changements (semaines 5, 7 et 8) sont à recopier ci-dessous. Pour chacun, l'analyse d'impact indique si le changement est absorbé par **configuration**, par **extension** ou s'il touche le **noyau** ; dans ce dernier cas, la modification doit être justifiée explicitement.

### 5.1 Demande de changement 1 (semaine 5)

**Énoncé :** _à compléter._

| Élément | Ajouté / Modifié | Niveau (Configuration / Extension / Noyau) | Diagrammes touchés | Justification |
|---|---|---|---|---|
| _à compléter_ | | | | |

**Le noyau est-il modifié ?** _à compléter (si non, l'écrire explicitement)._

### 5.2 Demande de changement 2 (semaine 7)

**Énoncé :** _à compléter._

| Élément | Ajouté / Modifié | Niveau (Configuration / Extension / Noyau) | Diagrammes touchés | Justification |
|---|---|---|---|---|
| _à compléter_ | | | | |

**Le noyau est-il modifié ?** _à compléter (si non, l'écrire explicitement)._

### 5.3 Demande de changement 3 (semaine 8)

**Énoncé :** _à compléter._

| Élément | Ajouté / Modifié | Niveau (Configuration / Extension / Noyau) | Diagrammes touchés | Justification |
|---|---|---|---|---|
| _à compléter_ | | | | |

**Le noyau est-il modifié ?** _à compléter (si non, l'écrire explicitement)._

---

## 6. Matrice de traçabilité finale

Cette matrice fusionne celle de l'étape 4 (cas d'utilisation → classes → DSS) et celle de J3 (classes de conception → séquence → pattern), et ajoute le besoin d'origine (rapport J1, §8.1) et le composant (figure 26). Les 12 besoins fonctionnels et les 22 cas d'utilisation y figurent.

| Besoin | Cas d'utilisation | DSS | Classes de conception | Séquence de conception | Pattern | Composant |
|---|---|---|---|---|---|---|
| BF1 — Types de capteurs et d'actionneurs par configuration | Définir un type de capteur ; Définir un type d'actionneur | DSS 1 | TypeEquipement, DefinitionGrandeur, Unite, DefinitionCommande, DefinitionParametre, Configuration | — (saisie de configuration) | Type Object | Metamodele |
| BF2 — Structure de site de profondeur libre et équipements | Définir la structure d'un site ; Enregistrer un équipement | DSS 2 | Site, NoeudSite, Equipement, Capteur, Actionneur, NiveauSite | — (saisie de configuration) | Composite | Sites |
| BF3 — Collecter, valider, historiser et consulter les mesures | Collecter les mesures ; Consulter les mesures et l'historique | DSS 4, DSS 5 ; consultation | ServiceMesures, MesureBrute, Mesure, BusEvenements, IMesureReader, FonctionAgregation | Fig. 19 | Observer, Adapter, Strategy | Mesures ; plugins Protocoles |
| BF4 — Règles composées, durée de maintien, plages horaires | Créer une règle d'automatisation ; Définir plages horaires et priorités | DSS 3 | RegleBuilder, Regle, Condition, ConditionSimple, ConditionComposee, PlageHoraire, Action | Fig. 23 | Builder, Composite | Regles |
| BF5 — Priorités et arbitrage configurable des conflits | Définir plages horaires et priorités ; Évaluer les règles et déclencher les actions | DSS 3, DSS 4 | Regle (priorite), ArbitreConflits, PolitiqueArbitrage, PlusRecente, PlusRestrictive, Configuration (critereArbitrage) | Fig. 19 | Strategy | Execution ; Metamodele |
| BF6 — Évaluer les règles et envoyer les ordres | Évaluer les règles et déclencher les actions ; Envoyer un ordre à un actionneur | DSS 4 | MoteurRegles, ContexteEvaluation, ArbitreConflits, Dispatcher, OrdreCommande, Declenchement, IProtocole | Fig. 19 | Observer, Command, Adapter | Execution ; Contexte ; plugins Protocoles |
| BF7 — Seuils, diffusion multicanal, réception et acquittement des alertes | Définir des seuils d'alerte ; Déclencher et diffuser une alerte ; Recevoir les alertes ; Acquitter une alerte | DSS 5 | SeuilAlerte, ServiceAlertes, Alerte, EtatAlerte, DiffuseurAlertes, Notification, Acquittement, CanalNotification, ICanalAlerte | Fig. 20 | State, Observer | Alertes ; plugins ActionsEtCanaux |
| BF8 — Brancher protocoles et sources externes ; utiliser leurs données | Brancher un module de protocole ; Brancher une source externe ; Récupérer les données externes | DSS 7, DSS 4 | FabriqueModule, RegistreModules, ActivationModule, SourceExterne, DonneeExterne, VariableExterne, ISourceExterne, IProtocole | Fig. 22, Fig. 19 | Factory Method, Adapter | Administration ; Contexte ; plugins Protocoles et SourcesExternes |
| BF9 — Nouveaux types d'actions et canaux d'alerte | Ajouter un type d'action ou un canal d'alerte | DSS 7 | TypeAction, CanalNotification, FabriqueModule, ActivationModule, IAction, ICanalAlerte | Fig. 22 | Factory Method | Administration ; Execution ; Alertes ; plugins ActionsEtCanaux |
| BF10 — Plusieurs organisations, configurations, utilisateurs et rôles | Gérer les organisations et les utilisateurs | Saisie simple | Organisation, Utilisateur, Affectation, ControleAcces, IAutorisation | — | — | Administration |
| BF11 — Calendrier d'occupation et quota utilisables par les règles | Définir un calendrier d'occupation ; Définir un quota de consommation | DSS 8 | CalendrierOccupation, Creneau, QuotaConsommation, VariableUtilisateur | — | — | Contexte |
| BF12 — Dérogation manuelle et temporaire | Déroger manuellement à une règle | DSS 6 | ServiceDerogation, Derogation, RepertoireRegles, OrdreCommande, ControleAcces | Fig. 21 | Command | Execution ; Regles ; Administration |

**Contrôle de couverture :** chacun des 22 cas d'utilisation apparaît au moins une fois dans la deuxième colonne, et chaque besoin aboutit à au moins un composant. Les besoins BF1, BF2, BF10 et BF11 n'ont pas de séquence de conception : ce sont des saisies de configuration sans collaboration particulière entre objets, déjà décrites par leur DSS.

---

## 7. Revue croisée

**Groupe relecteur :** _à compléter_ — **Date de la revue :** _à compléter_

| Remarque reçue | Correction apportée |
|---|---|
| _à compléter_ | _à compléter_ |

---

## 8. Diagrammes du jalon

Les figures sont numérotées à la suite de J3 (figures 14 à 23).

- **Figure 24** — Diagramme d'objets : configuration « Irrigation » : `objets_irrigation.puml`
- **Figure 25** — Diagramme d'objets : configuration « Bâtiment domotique » : `objets_batiment.puml`
- **Figure 26** — Diagramme de composants : noyau et plugins : `composants.puml`
- **Figure 27** — Diagramme de déploiement : `deploiement.puml`

Les images PNG ont été générées avec PlantUML 1.2024.3 (moteur de placement Smetana).

---

## 9. Points d'incohérence : état

### 9.1 Corrigés

1. **Dépendances du tableau des sous-systèmes** : `jalon2/tableau_sous_systeme.md` §3.1 est aligné sur `jalon3/paquetages.puml`.
2. **Nombre d'acteurs** : l'Horloge est un acteur secondaire (8 acteurs). J1 (§7) dit « huit », le rapport J2 précise que l'Horloge n'est pas une classe du modèle, et elle figure dans les diagrammes `uc_generique`, `uc_irrigation` et `uc_batiment`.
3. **Exemples d'IAction** : le tableau des points d'extension de J3 (§5) donne maintenant des actions sans actionneur (webhook d'un système tiers, message sur une messagerie interne).
4. **Noms de fichiers cités** : J3 §10 et le rapport J2 citent les vrais fichiers ; `jalon3/rapport.puml` est devenu `rapport.md` ; `classses.puml` est devenu `classes_regles.puml`.
5. **Nom du domaine 2** : « bâtiment domotique » partout (la figure 25 a été régénérée). « Université » reste le nom de l'organisation d'exemple.
6. **Fichiers en double dans `jalon1/`** : `uc_generique.puml` est maintenant le vrai diagramme générique. Les relations «include» et «extend» des diagrammes d'irrigation et de bâtiment sont alignées sur J1 §9.2 et sur `uc_par_sous_systeme.puml`.

### 9.2 Restent ouverts (décisions de conception)

- **TypeAction d'un ordre direct** : les figures 24 et 25 utilisent « Commander un actionneur » avec `cleModule = "—"` ; à confirmer dans J3.
- **Énumérations non définies** : `Gravite`, `EtatActivation`, `Qualite`, `StatutEnvoi`.
- **PolitiqueArbitrage** : classe de configuration dans la figure 5 (J2), interface Strategy dans J3.
- **Contenu de Configuration** : la figure 5 (J2) compose Regle, SeuilAlerte et CanalNotification ; la figure 14 (J3) non.
- **Réception des mesures** : les plugins de protocole dépendent de ServiceMesures sans interface dédiée.
- **Contexte → Mesures** : VariableMesure référence FonctionAgregation, classe de Mesures, alors que le paquetage ne passe que par IMesureReader.
- **Fabriques concrètes** : la figure 18 ne montre que 3 fabriques sur 8 modules ; ajouter une note « une fabrique par module ».
- **Disponibilité** : un seul serveur applicatif (figure 27) ; BNF7 repose sur l'isolement des modules et le tampon des passerelles.
- **Champs à compléter** : responsables de cohérence (J2, J3, J4), énoncés et analyses des 3 changements, revue croisée.
- **Deux paquetages** : `jalon2/paquetages.puml` est la version J2 ; le rapport final utilise `jalon3/paquetages.puml`.
