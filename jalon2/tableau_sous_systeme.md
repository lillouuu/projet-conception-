## 3. Les sous-systèmes

Le noyau est découpé en huit sous-systèmes, chacun avec une seule responsabilité. Les extensions ne font pas partie du noyau : ce sont des modules qui se branchent dessus. Les configurations ne sont pas du code : ce sont des données décrites avec le métamodèle.

### 3.1 Sous-systèmes du noyau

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

### 3.2 Paquetages d'extension (hors noyau)

| Paquetage d'extension | Rôle | Se branche sur | Cas d'utilisation | Exemples |
|---|---|---|---|---|
| Protocoles | Parler aux équipements dans leur langage | Mesures, Execution | Brancher un module de protocole | LoRaWAN, Modbus, Zigbee, KNX |
| SourcesExternes | Aller chercher des données à l'extérieur | Contexte | Brancher une source externe | Météo, tarifs, calendrier |
| ActionsEtCanaux | Ajouter de nouvelles actions et de nouveaux canaux d'alerte | Execution, Alertes | Ajouter un type d'action ou un canal d'alerte | SMS, e-mail, Telegram |

### 3.3 Configurations (données, hors noyau)

| Configuration | Contenu |
|---|---|
| Config_Irrigation | Types (sonde d'humidité, électrovanne, pompe), niveaux (exploitation → parcelle → secteur), règles et seuils d'irrigation |
| Config_Batiment | Types (capteur de présence, thermostat, compteur kWh), niveaux (bâtiment → étage → salle), règles et seuils énergétiques |

### 3.4 Règles de dépendance

1. **Le noyau ne dépend d'aucune extension.** Les extensions dépendent du noyau, jamais l'inverse.
2. **Pas de cycle entre sous-systèmes.** Mesures ne dépend ni d'Execution ni d'Alertes : l'événement MesureRecue (IBusEvenements) remplace l'appel direct.
3. **Metamodele ne dépend de rien.** Tous les autres sous-systèmes le lisent.
4. **Les configurations utilisent le métamodèle** sans le modifier : ajouter un domaine, c'est ajouter une configuration.
5. **Les dépendances passent par des interfaces** (IConfigurationReader, IMesureReader, IContexteReader, IBusEvenements, IAutorisation, IRegistreModules) plutôt que par des classes concrètes.
