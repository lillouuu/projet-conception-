# Étapes 5 et 6 — Conception détaillée (jalon J3)

**Projet de conception GL3 — Sujet 3 : plateforme générique de supervision et d'automatisation par capteurs**

**Groupe :** Loua Klai, Zeinab Mansour, Wala Selmi, Yahya Dhahouathi
**Responsable de la cohérence du modèle pour ce jalon :** _à compléter_

---

## 1. Objet et démarche

Le jalon J2 a validé le découpage en 8 sous-systèmes, le modèle du domaine et le métamodèle. Ce jalon J3 passe de l'analyse (quoi) à la conception (comment), en gardant la traçabilité vers les 22 cas d'utilisation. Il produit ce que l'énoncé demande pour les semaines 5 et 6 :

- les diagrammes de classes de conception par sous-système, avec les patterns repérés (figures 14 à 18) ;
- les diagrammes de séquence de conception des cas détaillés, qui raffinent les DSS 3 à 7 de l'étape 4 (figures 19 à 23) ;
- l'application de SOLID au noyau ;
- les points d'extension documentés (contrats, cycle de vie) ;
- pour chaque pattern : le problème, le pattern choisi, l'alternative écartée, le principe SOLID respecté ;
- l'intégration de la demande de changement 1 (section 9).

Trois règles de conception, héritées de J2, guident tout le document :

1. **Le noyau ne nomme aucun domaine.** Les mots « humidité », « parcelle », « chauffage » n'apparaissent dans aucune classe, aucune interface, aucun paramètre.
2. **Le noyau ne dépend d'aucun module.** Il définit des interfaces ; les extensions les implémentent (inversion des dépendances).
3. **Pas de cycle entre sous-systèmes.** Quand deux sous-systèmes semblent avoir besoin l'un de l'autre, on les découple par une interface ou par un événement.

---

## 2. Application des principes SOLID au noyau

| Principe | Où il s'applique | Comment |
|---|---|---|
| **S** — responsabilité unique | Un sous-système = une responsabilité (J2). Dans Execution : MoteurRegles évalue, ArbitreConflits tranche, Dispatcher exécute les ordres. | Aucune classe ne fait deux de ces trois choses. Changer la politique d'arbitrage ne touche pas le moteur. |
| **O** — ouvert/fermé | Nouveau type d'équipement, nouvelle action, nouveau protocole, nouveau canal, nouvelle politique d'arbitrage, nouvelle fonction d'agrégation. | Tout ajout est une donnée de configuration (Type Object) ou une nouvelle implémentation d'une interface. Aucune classe du noyau n'est modifiée. |
| **L** — substitution de Liskov | NoeudSite (Site / Equipement), Condition (simple / composée), Variable (mesure / externe / utilisateur), EtatAlerte, IProtocole. | Toute implémentation respecte le contrat de son interface (section 5). Le moteur manipule l'interface sans `instanceof`. |
| **I** — ségrégation des interfaces | IConfigurationReader, IMesureReader, IContexteReader, IBusEvenements, IAutorisation, IRegistreModules et les 4 interfaces d'extension. | Chaque sous-système ne voit que la petite interface dont il a besoin. Une source météo n'a pas à connaître l'envoi d'ordres. |
| **D** — inversion des dépendances | Le noyau dépend de IProtocole, ISourceExterne, IAction, ICanalAlerte, jamais de LoRaWAN, Modbus ou SMS. | Les interfaces sont définies dans le noyau ; les modules dépendent du noyau, pas l'inverse. Le noyau obtient un module par IRegistreModules et n'écrit jamais `new ModuleLoRaWAN()`. |

---

## 3. Conception du noyau par sous-système

Les diagrammes sont en section 10. Chaque sous-système est encadré dans un paquetage ; les patterns sont annotés par une note sur le diagramme.

### 3.1 Metamodele et Sites — figure 14 (Type Object, Composite)

- **Metamodele** décrit, par des données, ce qu'est un type d'équipement, une grandeur, une commande, une unité, un niveau de site, un type d'action. `Configuration` est versionnée (BROUILLON, ACTIVE, ARCHIVEE, invariant I6) et porte le critère d'arbitrage et la durée de conservation de l'historique. Interface exposée : **IConfigurationReader** (lecture seule ; seule l'administration modifie la configuration).
- **Sites** porte l'arbre des lieux de profondeur libre. `NoeudSite` est l'interface commune ; `Site` est le composite (il contient des `NoeudSite`) ; `Equipement` est la feuille. `Site.ajouterEnfant()` vérifie par IConfigurationReader que le niveau de l'enfant est autorisé (RG1, I3). Un équipement a un statut EN_LIGNE / HORS_LIGNE.
- **Décision :** la configuration garde un **critère** d'arbitrage (une donnée), pas la stratégie elle-même. Sinon le Metamodele dépendrait d'Execution, alors qu'il ne doit dépendre de rien.

### 3.2 Mesures et Contexte — figure 15 (Observer, Strategy)

- **Mesures** reçoit une `MesureBrute` du module de protocole, la valide par `DefinitionGrandeur.accepte()`, la stocke, puis **publie l'événement MesureRecue** sur `IBusEvenements`. Elle ne connaît ni le moteur de règles ni les alertes. Elle détecte aussi les équipements silencieux et publie `EquipementHorsLigne`. Interfaces exposées : **IMesureReader** et **IBusEvenements**.
- `FonctionAgregation` (Derniere, Moyenne, Min, Max) est une Strategy : chaque variable choisit la sienne.
- **Contexte** rassemble ce que les règles lisent et qui ne vient pas d'un capteur, plus l'abstraction commune `Variable` (VariableMesure, VariableExterne, VariableUtilisateur). `ContexteEvaluation` (instant, site) donne accès aux valeurs. `SourceExterne` rafraîchit ses données par l'`ISourceExterne` obtenue auprès d'IRegistreModules. `CalendrierOccupation` et `QuotaConsommation` sont les saisies de l'utilisateur. Interface exposée : **IContexteReader**.
- **Choix :** une valeur périmée n'est pas remplacée silencieusement : `ValeurHorodatee.disponible = false`, que la condition traduit en INDETERMINE (RG8).

### 3.3 Regles — figure 16 (Composite, Builder)

- `Regle` (priorité, site cible, plages horaires, condition, actions), `PlageHoraire`, `Action` (type d'action, actionneur cible, commande, paramètres), `Derogation`.
- `Condition` est un Composite : `ConditionSimple` (variable, opérateur, seuil, durée de maintien) est la feuille, `ConditionComposee` (ET, OU, NON) le composite. Le résultat est à trois valeurs (VRAI, FAUX, INDETERMINE) selon la logique de Kleene : FAUX ET INDETERMINE = FAUX ; VRAI OU INDETERMINE = VRAI.
- `RegleBuilder` construit une règle valide : `construire()` contrôle les invariants I4 et I5 et renvoie la liste des erreurs.
- `RepertoireRegles` donne les règles applicables à un site et à un instant, et la dérogation active d'un actionneur.
- **Décision :** `Derogation` garde l'identifiant de l'utilisateur, pas un lien vers `Utilisateur`, pour que Regles ne dépende pas d'Administration.

### 3.4 Execution et points d'extension — figure 17 (Strategy, Command, Observer, Adapter)

- `MoteurRegles` est un **observateur** : il s'abonne à MESURE_RECUE, évalue les règles applicables et journalise chaque évaluation dans un `Declenchement` (APPLIQUE, ECARTE_PAR_ARBITRAGE, BLOQUE_PAR_DEROGATION, HORS_PLAGE, SUSPENDU).
- `ArbitreConflits` écarte les ordres bloqués par une dérogation (RG5), garde la priorité la plus haute, et en cas d'égalité délègue à la `PolitiqueArbitrage` (PlusRecente, PlusRestrictive) qui correspond au critère de la configuration.
- **Command :** `OrdreCommande` est la commande (`executer`, `annuler`, statut CREE, ENVOYE, ACQUITTE, ECHEC, ANNULE, origine REGLE ou DEROGATION) ; `Dispatcher` est l'invocateur (il obtient le protocole par IRegistreModules, exécute l'ordre, met à jour le statut, publie `OrdreEchoue` en cas d'échec) ; `IProtocole` est le récepteur.
- `ServiceDerogation` vérifie les droits (IAutorisation), enregistre la dérogation et crée un ordre d'origine DEROGATION.
- **Adapter :** `ModuleLoRaWAN` adapte la `BibliothequeLoRaWAN` du fabricant (trames d'octets) vers `IProtocole`.
- Les actions qui ne visent pas un actionneur (par exemple appeler un service externe) passent par `IAction`.

### 3.5 Alertes et Administration — figure 18 (State, Factory Method)

- `ServiceAlertes` est un **observateur** : il reçoit MesureRecue (et teste les `SeuilAlerte`), OrdreEchoue et EquipementHorsLigne (alertes système). Il vérifie les droits par IAutorisation avant tout acquittement.
- `Alerte` délègue `notifier()` et `acquitter()` à son `EtatAlerte` (Active, Notifiee, Acquittee) : c'est le pattern State (RG6). L'état Acquittee refuse les deux opérations.
- `DiffuseurAlertes` essaie, pour chaque destinataire, ses canaux dans l'ordre (`ICanalAlerte` obtenu par IRegistreModules) et passe au suivant en cas d'échec ; chaque échec est journalisé.
- **Administration** : `Organisation`, `Utilisateur`, `Affectation` (rôle, périmètre), `ControleAcces` (implémente **IAutorisation**), `RegistreModules` (implémente **IRegistreModules**), `ActivationModule` (RG7).
- **Factory Method :** `FabriqueModule<T>` est le créateur abstrait ; sa méthode de fabrique `creer()` est redéfinie par chaque fabrique concrète (FabriqueLoRaWAN, FabriqueMeteo, FabriqueSMS…) fournie avec le module. `instancier()` vérifie le contrat puis appelle `creer()`. Le registre ne connaît que des fabriques abstraites.

### 3.6 Dépendances entre sous-systèmes

Le sens des dépendances est strict et sans cycle (voir le diagramme de paquetages) :

- **Metamodele** ne dépend de rien. Tous les autres le lisent par IConfigurationReader.
- **Sites** dépend de Metamodele.
- **Mesures** dépend de Metamodele et de Sites (une mesure vient d'un capteur).
- **Contexte** dépend de Metamodele, Sites, Mesures (IMesureReader) et Administration (IRegistreModules).
- **Regles** dépend de Metamodele, Sites et Contexte.
- **Execution** dépend de Regles, Sites, Contexte, Metamodele, Mesures (IBusEvenements) et Administration (IAutorisation, IRegistreModules).
- **Alertes** dépend de Contexte, Metamodele, Mesures (IBusEvenements) et Administration (IAutorisation, IRegistreModules).
- **Administration** dépend de Metamodele et de Sites.
- **Mesures ne dépend ni d'Execution ni d'Alertes** : l'événement MesureRecue remplace l'appel direct. C'est ce qui supprime le cycle Mesures → Execution → Mesures.

---

## 4. Séquences de conception

Chaque séquence raffine un DSS de l'étape 4 : mêmes acteurs, mais les messages passent entre les classes du noyau.

| Figure | Séquence | Raffine | Messages clés | Patterns visibles |
|---|---|---|---|---|
| 19 | Cycle d'automatisation | DSS 4 | ModuleLoRaWAN → ServiceMesures.enregistrer → publier(MesureRecue) → MoteurRegles.surEvenement → Regle.evaluer → ArbitreConflits.arbitrer → Dispatcher.envoyer → OrdreCommande.executer → IProtocole.envoyer | Observer, Strategy, Command, Adapter |
| 20 | Alerte : déclencher, diffuser, acquitter | DSS 5 | ServiceAlertes.surEvenement → SeuilAlerte.franchi → Alerte (Active) → DiffuseurAlertes.diffuser → ICanalAlerte.envoyer (repli) → Alerte.notifier → IAutorisation.peut → Alerte.acquitter | Observer, State |
| 21 | Dérogation manuelle | DSS 6 | ServiceDerogation.deroger → IAutorisation.peut → Derogation → RepertoireRegles.enregistrerDerogation → OrdreCommande (DEROGATION) → Dispatcher.envoyer | Command |
| 22 | Brancher un module d'extension | DSS 7 | RegistreModules.deposer → FabriqueModule.verifierContrat → configurer → ActivationModule → instancier → creer → etat() → activer | Factory Method, Adapter |
| 23 | Créer une règle | DSS 3 | RegleBuilder (surSite, siCondition, alors, plage, priorite) → construire (contrôle I4, I5) → RepertoireRegles.sauver | Builder, Composite |

---

## 5. Points d'extension documentés

Il y a quatre points d'extension, un par interface définie par le noyau. Chacun a un contrat, un cycle de vie commun et des exemples dans les deux domaines.

| Point | Interface | Contrat (préconditions → postconditions) | Utilisé par | Irrigation | Bâtiment domotique |
|---|---|---|---|---|---|
| Protocoles | IProtocole : `envoyer(commande, parametres)`, `etat()` | La commande existe dans le type de l'équipement → l'ordre est acquitté ou une erreur typée est renvoyée ; jamais d'exception brute | Execution | LoRaWAN, Modbus RTU | KNX, Modbus TCP |
| Sources externes | ISourceExterne : `lire(cle) : DonneeExterne` | Retourne une valeur horodatée avec sa validité → ne bloque pas au-delà d'un délai ; erreur typée si indisponible | Contexte | Prévision de pluie, tarif de l'eau | Tarif de l'électricité, calendrier |
| Actions | IAction : `executer(ctx, parametres)` | Paramètres déjà contrôlés contre DefinitionCommande → renvoie un résultat (OK, ECHEC) | Execution | Appeler un webhook d'un système tiers | Publier un message sur une messagerie interne |
| Canaux d'alerte | ICanalAlerte : `envoyer(notification) : ResultatEnvoi` | Destinataire valide → résultat OK ou ECHEC, sans effet de bord | Alertes | SMS, push | E-mail, Telegram |

**Cycle de vie commun d'un module (figure 22) :** déposer la fabrique, vérifier le contrat, configurer pour une organisation, tester la connexion, activer, apparaître dans le catalogue de l'organisation. Un module non conforme est rejeté ; un test de connexion en échec refuse l'activation.

**Règle de découverte :** le noyau n'instancie jamais un module. Il demande à IRegistreModules le module d'une clé donnée, qui ne répond que si le module est activé pour l'organisation (RG7, I7).

---

## 6. Justification des patterns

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

---

## 7. Traçabilité cas d'utilisation → conception → séquence → pattern

| Cas d'utilisation | Classes de conception | Séquence | Pattern |
|---|---|---|---|
| Définir un type de capteur / d'actionneur | TypeEquipement, DefinitionGrandeur, DefinitionCommande, Configuration.valider | DSS 1 | Type Object |
| Définir la structure d'un site ; Enregistrer un équipement | Site, NoeudSite, Equipement, NiveauSite | DSS 2 | Composite |
| Collecter les mesures | ServiceMesures, Mesure, MesureBrute, IBusEvenements | Fig. 19 | Observer, Adapter |
| Consulter les mesures et l'historique | IMesureReader, FonctionAgregation | Consultation | Strategy |
| Récupérer les données externes | SourceExterne, VariableExterne, ISourceExterne | Fig. 19 | Factory Method |
| Définir un calendrier d'occupation ; Définir un quota de consommation | CalendrierOccupation, QuotaConsommation, VariableUtilisateur | DSS 8 | — |
| Créer une règle ; Définir plages horaires et priorités | RegleBuilder, Regle, Condition, PlageHoraire | Fig. 23 | Builder, Composite |
| Évaluer les règles et déclencher les actions ; Envoyer un ordre à un actionneur | MoteurRegles, ArbitreConflits, OrdreCommande, Dispatcher | Fig. 19 | Observer, Strategy, Command |
| Déroger manuellement à une règle | ServiceDerogation, Derogation, OrdreCommande, ControleAcces | Fig. 21 | Command |
| Définir des seuils ; Déclencher et diffuser, Acquitter, Recevoir les alertes | SeuilAlerte, Alerte, EtatAlerte, DiffuseurAlertes, ServiceAlertes, ICanalAlerte | Fig. 20 | State, Observer |
| Brancher un module de protocole ; une source externe ; Ajouter un type d'action ou un canal | FabriqueModule, ActivationModule, RegistreModules | Fig. 22 | Factory Method, Adapter |
| Gérer les organisations et les utilisateurs | Organisation, Affectation, ControleAcces | Saisie simple | — |

---

## 8. Décisions de conception

- **Agrégation des mesures** : `FonctionAgregation` est une Strategy avec quatre implémentations (dernière valeur, moyenne, minimum, maximum). Une agrégation plus riche s'ajouterait comme nouvelle implémentation, sans modifier le moteur.
- **Durée de conservation de l'historique** : attribut `dureeConservation` de `Configuration` (donnée de configuration) ; une purge périodique la lit.
- **Données externes périmées** : résultat INDETERMINE (logique à trois valeurs) plutôt qu'une valeur par défaut ; la règle est journalisée SUSPENDU (RG8).
- **Dérogation** : traitée comme un `OrdreCommande` d'origine DEROGATION qui écarte les candidats des règles (RG5), pas comme une règle de priorité maximale. Elle reste donc visible et annulable.
- **Critère d'arbitrage** : la configuration garde un critère (donnée), Execution choisit la stratégie correspondante ; le Metamodele ne dépend ainsi de rien.
- **ContexteEvaluation dans Contexte** : placé dans Contexte (et non dans Execution) pour que Regles et Alertes puissent évaluer sans dépendre d'Execution, ce qui aurait créé un cycle Regles ↔ Execution.
- **Aucune modification du métamodèle** n'est nécessaire pour passer de J2 à J3 : la conception ajoute des classes d'exécution (ServiceMesures, MoteurRegles, ArbitreConflits, Dispatcher, ServiceAlertes…) mais ne change aucun concept du modèle du domaine.

---

## 9. Demande de changement 1

_Énoncé du changement (semaine 5) : à compléter._

| Élément | Ajouté / Modifié | Niveau (Configuration / Extension / Noyau) | Diagrammes touchés | Justification |
|---|---|---|---|---|
| _à compléter_ | | | | |

---

## 10. Diagrammes de conception

Les figures sont numérotées à la suite de l'étape 4 (figures 1 à 13).

### 10.1 Diagrammes de classes de conception
- **Figure 14** — Metamodele et Sites (Type Object, Composite) : `meta_modele_sites.puml`
- **Figure 15** — Mesures et Contexte (Observer, Strategy) : `mesures.puml`
- **Figure 16** — Regles (Composite, Builder) : `classes_regles.puml`
- **Figure 17** — Execution et points d'extension (Strategy, Command, Observer, Adapter) : `execution.puml`
- **Figure 18** — Alertes et Administration (State, Factory Method) : `alertes_administration.puml`

![Figure 14](j3_classes_1_metamodele_sites.png)
![Figure 15](j3_classes_2_mesures_contexte.png)
![Figure 16](j3_classes_3_regles.png)
![Figure 17](j3_classes_4_execution.png)
![Figure 18](j3_classes_5_alertes_administration.png)

### 10.2 Diagrammes de séquence de conception
Source : `sequences.puml`

- **Figure 19** — Cycle d'automatisation (Observer, Strategy, Command, Adapter)
- **Figure 20** — Alerte : déclencher, diffuser, acquitter (Observer, State)
- **Figure 21** — Dérogation manuelle (Command)
- **Figure 22** — Brancher un module d'extension (Factory Method, Adapter)
- **Figure 23** — Créer une règle (Builder, Composite)

![Figure 19](seq19_cycle_automatisation.png)
![Figure 20](seq20_alerte.png)
![Figure 21](seq21_derogation.png)
![Figure 22](seq22_brancher_module.png)
![Figure 23](seq23_creer_regle.png)