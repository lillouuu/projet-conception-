# Étape 4 — Analyse

**Projet de conception GL3 — Sujet 3 : plateforme générique de supervision et d'automatisation par capteurs**

**Groupe :** Loua Klai, Zeinab Mansour, Wala Selmi, Yahya Dhahouathi
**Responsable de la cohérence du modèle pour ce jalon :** _à compléter_

---

Cette étape traduit les besoins et les cas d'utilisation des semaines 1 et 2 en trois livrables d'analyse demandés par l'énoncé : le modèle du domaine générique, le métamodèle de configuration et les diagrammes de séquence système. Elle s'appuie sur le rapport d'étude de besoins (8 acteurs, 12 besoins) et sur le diagramme de cas d'utilisation (22 cas d'utilisation).

Deux règles guident toute l'analyse :

- **Le noyau ne contient aucune notion propre à un domaine.** Les mots « humidité », « parcelle », « chauffage » ou « thermostat » n'apparaissent dans aucune classe : ce sont des données de configuration (section 2). Le tableau de la section 1.6 le vérifie sur les deux domaines.
- **Chaque élément est tracé.** Chaque classe et chaque diagramme de séquence renvoie à un cas d'utilisation (matrice de la section 4).

Convention de couleur des diagrammes de classes : classe blanche = concept du noyau ; classe grise «config» = concept défini par configuration (détaillé au métamodèle) ; classe jaune «ext» = concept lié aux modules d'extension.

---

## 1. Modèle du domaine générique

### 1.1 Choix d'analyse

- **Capteur et Actionneur spécialisent Équipement**, comme établi dans le rapport. Le type de l'équipement (TypeEquipement) est une donnée de configuration.
- **Une seule abstraction, la Variable, est comparée par les conditions des règles.** Elle peut être une mesure agrégée sur un site (VariableMesure), une donnée externe comme la pluie prévue ou le tarif (VariableExterne), ou une saisie de l'utilisateur comme le calendrier d'occupation ou le quota de consommation (VariableUtilisateur). Les règles croisent ainsi librement les trois sources, ce que les solutions existantes ne permettent pas. L'Horloge, acteur secondaire du rapport J1, n'est pas une classe du modèle : elle intervient par la plage horaire de la règle.
- **Condition est composite** : une condition simple compare une variable à un seuil, éventuellement maintenu pendant une durée (« vide depuis 15 minutes ») ; une condition composée combine d'autres conditions par ET, OU (au moins deux sous-conditions) ou NON (une seule).
- **Multi-organisation** : toute donnée appartient à une organisation, directement ou par son site ou sa configuration. Les rôles sont portés par l'Affectation d'un utilisateur à une organisation, avec un périmètre optionnel (un site et ses descendants).
- **Conflits entre règles** : une règle a une priorité ; le résultat de chaque évaluation est journalisé dans un Declenchement. Une Derogation manuelle l'emporte sur toute règle. Si une donnée externe est périmée, la règle est suspendue : le déclenchement est journalisé avec le résultat SUSPENDU (RG8).

### 1.2 Règles de gestion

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

### 1.3 Diagrammes de classes d'analyse

Le modèle est présenté en quatre vues complémentaires (sources : `model.puml`). Les classes qui apparaissent dans plusieurs vues sont les mêmes.

![Figure 1 — Vue « organisations, sites, équipements et mesures »](fig1_organisations_sites_equipements_mesures.png)

**Figure 1 — Vue « organisations, sites, équipements et mesures »**

![Figure 2 — Vue « règles, conditions et variables »](fig2_regles_conditions_variables.png)

**Figure 2 — Vue « règles, conditions et variables »**

![Figure 3 — Vue « actions, déclenchements, ordres et dérogations »](fig3_actions_declenchements_ordres.png)

**Figure 3 — Vue « actions, déclenchements, ordres et dérogations »**

![Figure 4 — Vue « alertes, extensions et saisies de l'utilisateur »](fig4_alertes_extensions_saisies.png)

**Figure 4 — Vue « alertes, extensions et saisies de l'utilisateur »**

### 1.4 Dictionnaire des classes principales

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

### 1.5 Diagrammes d'états des objets métier principaux

Quatre objets ont un cycle de vie qui contraint les opérations permises (sources : `diagetats.puml`).

- **Alerte** (RG6) : ACTIVE → NOTIFIÉE → ACQUITTÉE. Si tous les canaux échouent, l'alerte reste active et la diffusion est réessayée. Une alerte acquittée ne peut plus changer d'état.
- **OrdreCommande** : CRÉÉ → ENVOYÉ → ACQUITTÉ ou ÉCHEC ; un ordre créé peut être ANNULÉ. Un échec lève une alerte.
- **Configuration** (I6) : BROUILLON → ACTIVE → ARCHIVÉE. L'activation n'est possible que si la validation ne renvoie aucune erreur ; activer une version archive l'ancienne.
- **Équipement** : HORS_LIGNE ⇄ EN_LIGNE. Sans message pendant le délai prévu, l'équipement passe hors ligne et une alerte est levée.

![Diagramme d'états — Alerte](etat_alerte.png)
![Diagramme d'états — OrdreCommande](etat_ordre_commande.png)
![Diagramme d'états — Configuration](etat_configuration.png)
![Diagramme d'états — Équipement](etat_equipement.png)

### 1.6 Vérification de la généricité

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

---

## 2. Métamodèle de configuration

Une organisation décrit son domaine en données : elle ne modifie jamais le noyau. Le métamodèle fixe les concepts disponibles ; le modèle d'une organisation les instancie ; l'exécution produit les objets réels.

| Niveau | Contenu | Irrigation | Bâtiment domotique |
|---|---|---|---|
| Métamodèle (noyau, écrit une fois) | TypeEquipement, DefinitionGrandeur, DefinitionCommande, NiveauSite, TypeAction, PointExtension, Regle, SeuilAlerte | — | — |
| Modèle (configuration d'une organisation) | Types, niveaux, règles et seuils propres au domaine, décrits comme des données | Type « Sonde d'humidité du sol » (grandeur humidité en %), niveaux exploitation, parcelle, secteur, règle d'irrigation | Type « Capteur de présence » (grandeur booléenne), niveaux bâtiment, étage, salle, règle « pièce vide, chauffage à 16 °C » |
| Instances (exécution) | Équipements, sites, mesures, alertes réels | Sonde n°42 sur la parcelle 3, mesure de 32 % | Détecteur n°05 dans la salle 204, présence = 0 |

Ajouter un nouveau type (par exemple un capteur de CO₂ ou un débitmètre) revient à ajouter des données au niveau du modèle : aucune classe n'est créée et le noyau n'est pas modifié. C'est le pattern Type Object, généralisé en architecture Adaptive Object Model.

![Figure 5 — Métamodèle de configuration](fig5_metamodele.png)

**Figure 5 — Métamodèle de configuration (une configuration par organisation, versionnée)** — source : `metamodele.puml`

### 2.1 Invariants du métamodèle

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

### 2.2 Couverture des éléments configurables de l'énoncé

| Exigence de l'énoncé | Concept du métamodèle |
|---|---|
| Types de capteurs et d'actionneurs, grandeurs, unités et commandes | TypeEquipement, DefinitionGrandeur, Unite, DefinitionCommande, DefinitionParametre |
| Structure des sites de profondeur libre | NiveauSite (parent autorisé) et Site (arbre d'instances) |
| Règles d'automatisation | Regle, Condition (composite), Variable, Action |
| Seuils d'alerte, plages horaires, priorités entre règles en conflit | SeuilAlerte, PlageHoraire, Regle.priorite, PolitiqueArbitrage |
| Protocoles, sources externes, types d'actions, canaux d'alerte (extensions) | PointExtension, TypeAction, CanalNotification, ModuleExtension, ActivationModule |
| Plusieurs organisations, chacune avec sa configuration | Organisation, Configuration (une active par organisation) |

---

## 3. Diagrammes de séquence système

La plateforme est traitée comme une boîte noire : les messages sont les opérations système que les acteurs déclenchent ou reçoivent, et les notes décrivent le comportement attendu, sans préjuger de la conception interne (étape 5). Les huit diagrammes couvrent tous les cas d'utilisation qui ont un scénario à étapes ; les consultations et la gestion simple des organisations ou des seuils sont des saisies simples. Sources : `dss.puml`.

### DSS 1 — Définir un type de capteur ou d'actionneur
**Acteur :** Administrateur. **Cas d'utilisation :** Définir un type de capteur ; Définir un type d'actionneur.
**Scénario nominal :** l'administrateur demande la création, reçoit le catalogue, puis définit le type avec ses grandeurs ou ses commandes. La plateforme confirme la création.
**Alternatifs et exceptions :** nom déjà utilisé, unité inconnue, protocole non branché : la plateforme renvoie une erreur et ne crée rien.

![Figure 6 — DSS 1](dss1_definir_type.png)

### DSS 2 — Définir la structure d'un site et enregistrer un équipement
**Acteur :** Opérateur de site. **Cas d'utilisation :** Définir la structure d'un site ; Enregistrer un équipement.
**Scénario nominal :** l'opérateur crée les sites de haut en bas de l'arborescence, puis enregistre chaque équipement avec son type, son site et son adresse. L'équipement est enregistré hors ligne et passe en ligne à son premier message.
**Alternatifs et exceptions :** niveau non autorisé sous le parent, type inconnu, identifiant déjà utilisé, site hors du périmètre de l'opérateur.

![Figure 7 — DSS 2](dss2_site_equipement.png)

### DSS 3 — Créer une règle d'automatisation
**Acteur :** Opérateur de site. **Cas d'utilisation :** Créer une règle d'automatisation ; Définir plages horaires et priorités.
**Scénario nominal :** l'opérateur ouvre l'éditeur, définit l'arbre de conditions, les actions, puis les plages horaires et la priorité (optionnelles) et valide. La plateforme contrôle la règle et l'active.
**Alternatifs et exceptions :** conflit potentiel (même cible, même priorité) : avertissement et choix d'une priorité ; règle invalide : liste d'erreurs.

![Figure 8 — DSS 3](dss3_creer_regle.png)

### DSS 4 — Cycle d'automatisation : collecter, évaluer, commander
**Acteurs :** Capteur, Source de données externe, Actionneur, Canal de notification. **Cas d'utilisation :** Collecter les mesures ; Récupérer les données externes ; Évaluer les règles et déclencher les actions ; Envoyer un ordre à un actionneur.
**Scénario nominal :** un capteur transmet une mesure. La plateforme la valide, interroge les sources externes si une règle en a besoin, évalue les règles actives, arbitre les conflits et envoie l'ordre retenu à l'actionneur, qui accuse réception.
**Alternatifs et exceptions :** mesure invalide (rejet) ; source indisponible ou donnée périmée (règle suspendue et journalisée, RG8) ; ordre écarté par l'arbitrage ; échec de l'actionneur (alerte diffusée).

![Figure 9 — DSS 4](dss4_cycle_automatisation.png)

### DSS 5 — Déclencher, diffuser et acquitter une alerte
**Acteurs :** Capteur, Canal de notification, Opérateur de site. **Cas d'utilisation :** Déclencher et diffuser une alerte ; Acquitter une alerte ; Recevoir les alertes.
**Scénario nominal :** une mesure franchit un seuil pendant la durée définie : la plateforme crée l'alerte, la diffuse à chaque destinataire par ses canaux, puis l'opérateur l'acquitte.
**Alternatifs et exceptions :** échec d'envoi sur un canal (essai sur le canal suivant, échec journalisé) ; seuil non franchi (aucune action) ; acquittement refusé si l'opérateur n'est pas autorisé ou si l'alerte est déjà acquittée.

![Figure 10 — DSS 5](dss5_alerte.png)

### DSS 6 — Déroger manuellement à une règle
**Acteurs :** Utilisateur final, Actionneur. **Cas d'utilisation :** Déroger manuellement à une règle.
**Scénario nominal :** l'utilisateur demande de forcer une commande pour une durée ; la plateforme vérifie ses droits, envoie l'ordre et écarte les règles visant cet actionneur jusqu'à l'expiration.
**Alternatifs et exceptions :** demande refusée (rôle, périmètre ou commande inconnue) ; annulation anticipée (reprise par les règles).

![Figure 11 — DSS 6](dss6_derogation.png)

### DSS 7 — Brancher un module d'extension
**Acteurs :** Administrateur, Système externe. **Cas d'utilisation :** Brancher un module de protocole ; Brancher une source externe ; Ajouter un type d'action ou un canal d'alerte.
**Scénario nominal :** l'administrateur dépose le module ; la plateforme vérifie son contrat, puis l'administrateur le configure pour une organisation. Après un test de connexion, le module est activé et apparaît dans le catalogue de l'organisation.
**Alternatifs et exceptions :** module non conforme (rejet) ; échec du test de connexion (activation refusée).

![Figure 12 — DSS 7](dss7_module_extension.png)

### DSS 8 — Définir un calendrier d'occupation et un quota de consommation
**Acteur :** Utilisateur final. **Cas d'utilisation :** Définir un calendrier d'occupation ; Définir un quota de consommation.
**Scénario nominal :** l'utilisateur saisit ses créneaux d'occupation et ses quotas. Ils deviennent des variables utilisables dans les règles.
**Alternatifs et exceptions :** créneaux qui se chevauchent, site hors périmètre, grandeur inconnue, plafond invalide.

![Figure 13 — DSS 8](dss8_calendrier_quota.png)

---

## 4. Matrice de traçabilité cas d'utilisation → modèle → séquence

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

---

## 5. Décisions d'analyse

- Capteur et Actionneur sont des spécialisations d'Équipement (cohérent avec le rapport).
- Les conditions portent sur une abstraction unique, la Variable, ce qui permet de croiser mesures, données externes et saisies de l'utilisateur dans une même règle.
- Les conflits sont arbitrés par priorité, avec une politique configurable en cas d'égalité ; une dérogation prime sur toute règle.
- Une donnée externe périmée suspend la règle (RG8) : on n'agit jamais sur une donnée fausse.
- La configuration est versionnée et unique par organisation (une version active) : on peut la faire évoluer sans toucher aux données déjà collectées.
- Les modules sont activés par organisation, et le noyau ne dépend d'aucun module.
- **Agrégation des mesures d'un site** : quatre fonctions sont prévues (dernière valeur, moyenne, minimum, maximum), choisies pour chaque variable par configuration. Une nouvelle fonction s'ajouterait sans modifier le moteur de règles.
- **Durée de conservation de l'historique** : c'est une donnée de la configuration de chaque organisation ; les mesures plus anciennes sont purgées.