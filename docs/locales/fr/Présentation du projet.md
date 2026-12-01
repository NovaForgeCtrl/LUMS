# LUMS

**Gestion des mises à jour Linux sans bruit.**

## Mise en route

LUMS gère les mises à jour Linux de manière centralisée. A server displays clients, installed
software, and available updates. An agent on each managed Linux system performs
approved package actions using that system's package manager. LUMS does not
replace APT on Debian/Ubuntu or pacman on Arch Linux.

**Only using an existing LUMS installation?** Open the address provided by
your administrator and sign in with your own account. If a feature is missing,
your account may not have permission to use it. Ask your administrator for
help; do not share accounts or use a client token as a web password.

**Installing or operating LUMS?** Start with the
[installation guide](install.md), then read the
[administration guide](administration.md). If something goes wrong, use the
[troubleshooting guide](troubleshooting.md). These detailed technical guides
are maintained in English; translated guides are listed in
[`docs/README.md`](docs/README.md). La couverture de la traduction peut varier, donc utilisez la
source anglaise lorsqu'une procédure localisée est incomplète ou diffère.
**Vous installez ou exploitez LUMS ?** Commencez par le [guide d'installation](<Installation et mises à niveau.md>), puis lisez le [guide d'administration](<Administration et sauvegardes.md>). Si quelque chose ne va pas, utilisez le [guide de dépannage](Dépannage.md). Des guides traduits sont également disponibles, mais leur couverture peut différer des références techniques en anglais. L'[index de la documentation](../../README.md) répertorie les versions linguistiques disponibles.

A test run or a successfully built Docker image is **not** a production
installation. Un déploiement en production nécessite également HTTPS, un secret d'application protégé,
des données persistantes, des sauvegardes vérifiées et un conteneur durci. Ne
copiez pas les commandes de production avant d'avoir vérifié leurs espaces réservés et leurs chemins de stockage
par rapport à votre propre installation.

### Langues de l'interface web

L'interface web offre l'allemand, l'anglais (américain et britannique), le français, l'espagnol,
le chinois simplifié, le japonais, le polonais, le suédois, le bokmal norvégien et le finnois.
Choisissez une langue depuis le coin supérieur droit de la page de connexion. Si vous ne
en choisissez pas une, LUMS essaie d'utiliser la langue du navigateur ; après la connexion, une langue
enregistrée dans votre compte prend la priorité. Certains textes techniques ou dynamiques peuvent
rester dans leur langue d'origine lorsqu'une traduction n'est pas disponible. Les guides Markdown
sont séparés de l'interface web et ne sont pas traduits automatiquement.

---

LUMS est un serveur de gestion des mises à jour Linux conçu pour fournir une gestion
contrôlée, vérifiable et sécurisée des logiciels et mises à jour pour les clients Linux.

Au lieu de compter sur une activité de mise à jour côté client incontrôlée, LUMS fournit une couche de gestion centralisée pour l'inventaire des logiciels, la détection des mises à jour, les opérations de paquets, les jobs de mise à jour, la surveillance de l'exécution et la génération de rapports.

LUMS est conçu pour les environnements où les mises à jour doivent être **visibles, contrôlées, traçables et récupérables**.

---

Qu'est-ce que LUMS?

LUMS (**Linux Update Management Server** - Serveur de gestion des mises à jour Linux) se compose d'un serveur central et de clients Linux légers.

Le serveur fournit l'interface de gestion, l'API, l'authentification, l'autorisation, la gestion des jobs, l'enregistrement d'audit et l'état persistant.

L'agent côté client effectue les opérations du gestionnaire de paquets local et rapporte les résultats au serveur.

L'architecture de base est :

```text
                    ┌──────────────────────┐
                    │      Web Browser      │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │     LUMS Server      │
                    │                      │
                    │ Web UI / API         │
                    │ Authentication       │
                    │ RBAC                 │
                    │ Job Management       │
                    │ Audit Logging        │
                    │ SQLite               │
                    └──────────┬───────────┘
                               │
                         HTTPS / API
                               │
              ┌────────────────┴────────────────┐
              │                                 │
              ▼                                 ▼
      ┌─────────────────┐             ┌─────────────────┐
      │   Linux Client  │             │   Linux Client  │
      │                 │             │                 │
      │ LUMS Agent      │             │ LUMS Agent      │
      │ Package Manager │             │ Package Manager │
      │ Watcher         │             │ Watcher         │
      └─────────────────┘             └─────────────────┘
```

---

Pourquoi LUMS?

Les systèmes Linux fournissent déjà d'excellents outils de gestion des paquets.

LUMS ne cherche pas à les remplacer.

À la place, LUMS fournit une couche de gestion autour de ces outils pour que les administrateurs puissent répondre de manière centralisée à des questions telles que :

* Quels clients existent ?
* Quel logiciel est installé ?
* Quelles mises à jour sont disponibles ?
* Quels paquets doivent être installés ou supprimés ?
* Quels jobs de mise à jour sont en cours d'exécution ?
* Que s'est-il passé lors d'une mise à jour ?
* Le client a-t-il rapporté le résultat avec succès ?
* Un redémarrage était-il requis ?
* Un job interrompu peut-il récupérer en toute sécurité ?
* Qui a lancé une action administrative ?

L'objectif n'est pas de masquer le gestionnaire de paquets Linux sous-jacent.

L'objectif est de rendre son fonctionnement **gérable et vérifiable**.

---

## Fonctionnalités principales

### Gestion des clients

LUMS maintains registered Linux clients and their authentication state.

Chaque client reçoit un jeton d'authentification individuel.

Les jetons client ne sont pas stockés en tant que credentials en texte brut. Le serveur stocke un digest SHA-256 et valide l'authentification client entrante par rapport à ce digest.

Les administrateurs peuvent :

* enregistrer des clients
* désactiver des clients
* effectuer la rotation des jetons client
* inspect client status
* monitor client reporting
* view client telemetry (CPU, memory, network when telemetry is enabled)

---

### Inventaire des logiciels

Les clients rapportent leurs logiciels installés au serveur LUMS.

Le serveur stocke l'inventaire et l'expose via l'interface de gestion.

La vue des logiciels installés est intentionnellement séparée de la recherche de gestion des paquets.

Cela permet aux administrateurs et aux utilisateurs en lecture seule d'inspecter les logiciels installés sans exposer automatiquement les opérations de gestion des paquets.

---

### Tableau de bord de télémétrie et d'état de la flotte

Le système de télémétrie optionnel surveille l'utilisation du CPU, l'utilisation de la mémoire et le trafic réseau sur l'ensemble de la flotte.

Le tableau de bord `/health` fournit :

* État client en temps réel (en ligne, inconnu, hors ligne)
* Graphiques d'utilisation du CPU et de la mémoire (ligne, zone ou jauges de valeur actuelle)
* Surveillance du trafic réseau (octets reçus/transmis par seconde)
* Vues historiques de 1 heure, 24 heures et 7 jours
* Filtrage des clients (par statut, télémétrie obsolète, charge élevée)
* Liste des clients consultable avec colonnes triables
* Actualisation automatique des données toutes les 5 secondes
* Dernier statut de sauvegarde

Les données de télémétrie sont conservées pendant 7 jours. La soumission de télémétrie se produit environ toutes les 5 secondes lorsque la minuterie systemd de l'agent est activée et que le client peut atteindre le serveur.

---

### Système de thèmes

LUMS inclut un système de thèmes optionnel fournissant six thèmes visuels :

* **standard** - interface LUMS par défaut
* **LUMSStadium** - thème corporatif alternatif
* **golf** - esthétique apaisante
* **nerd** - thème axé développeur
* **geek** - thème technique
* **admin** - thème spécifique aux administrateurs

Les thèmes ne concernent que la présentation visuelle et ne modifient pas l'authentification, l'autorisation, l'exécution des mises à jour ou les contrôles de sécurité. La préférence de thème est stockée dans le stockage local du navigateur et persiste d'une session à l'autre.

---

### Inventaire des mises à jour

Les clients déterminent périodiquement s'il y a des mises à jour de paquets disponibles.

Le serveur stocke les informations de mise à jour rapportées et les met à disposition des utilisateurs autorisés.

Les informations de mise à jour peuvent servir de base à des jobs de mise à jour contrôlés.

---

### Gestion des paquets

LUMS fournit les opérations de gestion des paquets via l'agent client.

Les opérations de paquets supportées incluent :

* `INSTALL_PACKAGE`
* `REMOVE_PACKAGE`
* `UPDATE_PACKAGE`
* `UPDATE_SYSTEM`

La couche de gestion des paquets abstrait le gestionnaire de paquets sous-jacent.

Les familles de gestionnaires de paquets actuellement supportées sont :

* **Debian / Ubuntu :** APT / dpkg
* **Arch Linux :** pacman

La recherche de paquets est également disponible via LUMS.

Les demandes de recherche sont envoyées au client cible, exécutées à l'aide du gestionnaire de paquets local et renvoyées au serveur pour affichage.

---

### Jobs de mise à jour

Les opérations de mise à jour sont représentées comme des jobs persistants.

Un job peut contenir une ou plusieurs opérations de paquets et maintient un état d'exécution côté serveur.

Le cycle de vie général est :

```text
PENDING
   │
   ▼
RUNNING
   │
   ├──────────────► SUCCESS
   │
   └──────────────► FAILED
```

Les résultats au niveau des paquets sont suivis indépendamment afin que les jobs interrompus puissent être récupérés sans répéter inutilement les opérations qui se sont déjà déroulées avec succès.

---

### Exécution contrôlée

LUMS n'exécute pas de commandes shell arbitraires fournies par l'interface web.

Le serveur crée des jobs structurés en utilisant des actions et des noms de paquets validés.

L'agent client mappe ces actions à l'opération du gestionnaire de paquets local appropriée.

Cela crée une limite délibérée entre :

```text
Interface web
   ↓
API
   ↓
Job validé
   ↓
Agent
   ↓
Gestionnaire de paquets
```

---

### Exécution consciente de l'inactivité

LUMS peut différer l'exécution des mises à jour alors qu'un client est considéré comme actif.

Le seuil d'inactivité actuel est **300 secondes**.

Le cas échéant, l'agent utilise les informations de session/inactivité du système local via `loginctl`.

Si la détection d'inactivité n'est pas disponible, LUMS ne prétend pas que le client est inactif.

Cette distinction est importante car **l'état d'inactivité inconnu n'est pas la même chose que l'état d'inactivité confirmé**.

---

### Récupération des jobs

Les jobs de mise à jour sont conçus pour survivre aux interruptions.

Le serveur maintient l'état persistant du job et du paquets.

Lors de la récupération, les paquets déjà réussis ne sont pas inutilement exécutés à nouveau.

Cela fournit un modèle d'exécution de type point de contrôle pour les opérations multi-paquets.

L'objectif est :

> **Récupérer le job, ne pas simplement redémarrer l'intégralité du job.**

---

### Détection du redémarrage

Certaines opérations de paquets peuvent nécessiter un redémarrage du système.

LUMS traite donc la détection du redémarrage comme faisant partie du traitement des résultats de mise à jour plutôt que de supposer qu'une sortie de gestionnaire de paquets réussie signifie toujours que le système est complètement opérationnel.

Le client rapporte l'exigence de redémarrage détectée au serveur.

---

### Authentification des clients

La communication du client est authentifiée à l'aide de jetons par client.

Les jetons sont :

* attribués individuellement
* pivotables
* stockés côté serveur uniquement comme digests SHA-256
* validés avant d'accepter les rapports du client

La rotation des jetons permet à un administrateur d'invalider une credential client précédemment émise sans recréer le client.

---

### Health dashboard

The authenticated health dashboard at `/health` summarizes the database status,
client reporting status, backup-storage visibility, and CPU/memory telemetry
when telemetry is configured. It is a quick operational view, not a substitute
for checking container, reverse-proxy, host, and backup logs or for performing
a restore test. See [LUMS_Health_Dashboard.md](LUMS_Health_Dashboard.md).

---

### Auditability
### Tableau de bord santé

Le tableau de bord santé authentifié, disponible sur `/health`, résume l'état de la base de données, l'état des rapports des clients, la visibilité du stockage des sauvegardes et, lorsque la télémétrie est configurée, la télémétrie CPU/mémoire. C'est une vue opérationnelle rapide, et non un substitut à l'examen des journaux du conteneur, du reverse proxy, de l'hôte et des sauvegardes, ni à un test de restauration. Voir [LUMS_Health_Dashboard.md](tableau-de-bord-sante.md).

---

### Alertes

LUMS inclut une API de gestion des alertes et un tableau de bord simple pour les enregistrements d'alertes stockés. Les administrateurs peuvent créer et gérer des règles, déclencher une alerte manuellement, et acquitter, résoudre ou escalader manuellement une alerte active. Les conditions et seuils des règles sont stockés comme configuration ; le serveur actuel ne les évalue pas automatiquement par rapport à la télémétrie. Les intégrations de notification (e-mail, Slack, PagerDuty et webhooks génériques) ne sont pas disponibles via l'API, et l'effacement en masse est désactivé afin de préserver l'historique des alertes. Voir [`docs/LUMS_REALTIME_ALERTING_IMPLEMENTATION.md`](../../LUMS_REALTIME_ALERTING_IMPLEMENTATION.md) pour les limites implémentées.

---

### Auditabilité

Les actions administratives et liées à la sécurité sont enregistrées dans le système de journal d'audit LUMS.

La piste d'audit est destinée à répondre à :

```text
Who?
What?
When?
Against which object?
With which result?
```

Cela comprend les opérations sensibles à la sécurité telles que les actions liées à l'authentification, la gestion des clients, la gestion des utilisateurs et la création de jobs de mise à jour.

---

## Principe de conception

LUMS suit un principe simple :

> **Rendre la gestion des mises à jour Linux visible, contrôlée, récupérable et vérifiable — sans masquer les outils Linux sous-jacents.**

## Architecture

LUMS sépare la gestion, l'exécution et la persistance en composants clairement définis.

Le serveur est responsable de l'orchestration et de la politique.

Le client est responsable de l'interaction avec le système local.

Le gestionnaire de paquets reste responsable de l'installation, de la suppression ou de la mise à jour réelle des logiciels.

Cette séparation est intentionnelle.

```text
Browser
   │
   │ HTTPS
   ▼
┌──────────────────────────────────────────┐
│                LUMS Server                │
│                                          │
│  Web UI                                  │
│  Authentication / Sessions               │
│  RBAC                                    │
│  API                                     │
│  Client Management                       │
│  Package Search                          │
│  Update Job Management                   │
│  Audit Logging                            │
│  SQLite Persistence                       │
└───────────────────┬──────────────────────┘
                    │
                    │ HTTPS / Client API
                    ▼
┌──────────────────────────────────────────┐
│               LUMS Agent                  │
│                                          │
│  Authentication                          │
│  Inventory Reporting                     │
│  Update Detection                        │
│  Package Search                          │
│  Job Execution                           │
│  Result Reporting                        │
│  Reboot Detection                        │
│  Idle Detection                          │
└───────────────────┬──────────────────────┘
                    │
                    ▼
          ┌────────────────────┐
          │ Package Manager    │
          │                    │
          │ APT / dpkg         │
          │ pacman             │
          └────────────────────┘
```

---

Le serveur LUMS fournit la couche de gestion centralisée.

### Application Web

L'application web fournit l'interface administrative pour :

* la gestion des clients
* l'inventaire des logiciels
* les informations de mise à jour
* les jobs de mise à jour
* la gestion des paquets
* l'historique des mises à jour
* la gestion des utilisateurs
* la maintenance du système

L'interface respecte le rôle RBAC de l'utilisateur actuel.

La visibilité du frontend est donc adaptée aux permissions de l'utilisateur, mais l'autorisation est toujours appliquée côté serveur également.

---

### API

L'API connecte l'interface web et les clients Linux à la logique d'application côté serveur.

Elle gère les opérations telles que :

* l'enregistrement et la gestion des clients
* les rapports des clients
* les recherches de paquets
* les résultats de recherche de paquets
* les jobs de mise à jour
* les résultats des jobs
* la gestion des utilisateurs
* les événements d'audit

Les endpoints API valident leur entrée avant d'effectuer des opérations qui modifient l'état.

---

### Authentification et sessions

Les utilisateurs administratifs s'authentifient via l'application web LUMS.

Les sessions sont contrôlées par le serveur et prennent en charge la révocation explicite des sessions.

La sécurité de l'authentification inclut :

* le hachage des mots de passe à l'aide d'Argon2
* la gestion des sessions
* la révocation des sessions
* la limitation du taux de connexion
* la protection CSRF
* l'autorisation basée sur les rôles

L'authentification des clients est séparée de l'authentification administrative.

---

### RBAC

LUMS combine les modèles de rôles avec des permissions par utilisateur. Les modèles Administrator,
Operator et Viewer fournissent des ensembles de permissions de départ qui peuvent être
personnalisés pour chaque compte.

L'autorisation est appliquée sur le serveur en utilisant les permissions stockées du compte.

Le frontend masque également les fonctionnalités que les permissions de l'utilisateur ne permettent pas.

Cela signifie que masquer un bouton n'est jamais traité comme une limite de sécurité.

---

### Persistance SQLite

LUMS utilise SQLite pour l'état persistant de l'application.

La base de données stocke des informations telles que :

* les utilisateurs
* les sessions
* les clients
* l'état d'authentification des clients
* l'inventaire des logiciels
* les mises à jour disponibles
* les jobs de mise à jour
* les résultats des jobs au niveau des paquets
* les demandes et résultats de recherche de paquets
* les informations d'audit

L'application active explicitement l'application de la clé étrangère SQLite pour les connexions à la base de données.

La base de configuration SQLite de production actuelle est :

```text
journal_mode = wal
busy_timeout = 5000
synchronous = 2
foreign_keys = ON
```

LUMS utilise le mode WAL de SQLite dans la configuration de production actuelle.

---

## Architecture des conteneurs

Le serveur LUMS est déployé en tant que conteneur Docker durci.

Le conteneur d'application est intentionnellement traité comme jetable.

L'état persistant de l'application est stocké dans le volume Docker dédié :

```text
lums-data
```

Le conteneur de production utilise un système de fichiers racine en lecture seule.

Les emplacements accessibles en écriture sont délibérément limités aux chemins de stockage persistent et de runtime requis.

La base de sécurité de production inclut :

```text
système de fichiers racine en lecture seule
toutes les capacités Linux supprimées
no-new-privileges
/tmp restreint
/run restreint
montage des secrets en lecture seule
volume de données persistent dédié
utilisateur d'application non-root
```

L'application est exposée en interne via :

```text
127.0.0.1:5050
```

L'accès externe HTTPS est fourni via le proxy inverse.

---

## Composants persistants et jetables

LUMS sépare l'état persistant des composants remplaçables.

```text
Persistant
├── Base de données SQLite
├── état des clients
├── état des utilisateurs
├── état des jobs
└── état d'audit

Jetable
├── Conteneur Docker
├── processus d'application
└── état généré au runtime
```

Remplacer le conteneur d'application n'enlève donc pas intrinsèquement la base de données LUMS.

Cette séparation est importante pour les mises à niveau et la récupération.

---

## Architecture du client

Le client Linux se compose de plusieurs composants coopérants.

### Agent LUMS

L'agent est responsable de l'interaction avec le serveur LUMS et le système Linux local.

Version actuelle de l'agent :

```text
1.7.0
```

L'agent gère :

* l'authentification
* la collecte d'inventaire
* la détection des mises à jour
* la recherche de paquets
* les opérations de paquets
* l'exécution des jobs de mise à jour
* la génération des rapports
* la détection du redémarrage
* la gestion de l'état d'inactivité

---

### Couche de gestion des paquets

La couche de gestion des paquets fournit une abstraction contrôlée autour du gestionnaire de paquets Linux natif.

L'agent ne nécessite pas que LUMS remplace le gestionnaire de paquets.

À la place :

```text
Action LUMS
     │
     ▼
Abstraction du gestionnaire de paquets
     │
     ├── Debian / Ubuntu → APT / dpkg
     │
     └── Arch Linux      → pacman
```

Cela maintient la gestion des paquets spécifique à la distribution à l'intérieur du client.

---

### Moniteur d'exécution

Le moniteur surveille l'exécution des jobs de mise à jour sur le client.

Version actuelle du moniteur :

```text
1.2.1
```

Le moniteur fonctionne ensemble avec l'agent et l'état du job côté serveur.

Son objectif est de s'assurer que les jobs qui sont censés s'exécuter ne restent pas indéfiniment non traités.

---

## Chemin de rapport

Le rapport normal des clients suit cette direction :

```text
Client Linux
    │
    │ inventaire / informations de mise à jour
    ▼
API LUMS
    │
    ▼
SQLite
    │
    ▼
Interface Web
```

Par exemple, une vérification de mise à jour effectuée par le client produit des informations qui sont rapportées au serveur et stockées comme l'état de mise à jour actuel du client.

Le navigateur ne consulte pas directement le gestionnaire de paquets du client.

---

## Chemin de recherche des paquets

La recherche de paquets suit un flux demande/réponse différent :

```text
Browser
   │
   │ search request
   ▼
LUMS Server
   │
   │ package-search request
   ▼
Linux Client
   │
   │ APT / pacman search
   ▼
Linux Client
   │
   │ search result
   ▼
LUMS Server
   │
   ▼
Browser
```

Le serveur n'a donc pas besoin de maintenir un index complet du référentiel des paquets distants pour chaque client.

La recherche est effectuée à l'aide de l'environnement de gestion des paquets propre au client.

---

## Chemin d'exécution des mises à jour

Un job de mise à jour suit l'architecture générale :

```text
Navigateur
   │
   │ créer un job
   ▼
API LUMS
   │
   │ valider la demande
   ▼
SQLite
   │
   │ job persistant
   ▼
Client Linux
   │
   │ exécuter l'action
   ▼
APT / dpkg / pacman
   │
   │ résultat
   ▼
Client Linux
   │
   │ résultat validé
   ▼
API LUMS
   │
   ▼
SQLite
   │
   ▼
Navigateur
```

Cela crée la chaîne d'exécution centrale LUMS :

> **Navigateur → API → SQLite → Agent → Gestionnaire de paquets → Résultat → SQLite → Interface utilisateur**

---

## Revendication atomique de job

Les jobs de mise à jour sont des objets serveur persistants.

Avant l'exécution, l'agent doit obtenir un job qui est éligible pour l'exécution.

La revendication de job est effectuée atomiquement afin que le même job en attente ne soit pas involontairement revendiqué par plusieurs chemins d'exécution.

C'est particulièrement important lorsque des minuteries, des tentatives, une récupération ou plusieurs processus côté client sont impliqués.

---

## Exécution des jobs

Le serveur crée des jobs structurés.

L'agent client interprète les actions de jobs supportées et exécute l'opération locale correspondante.

Les actions de paquets supportées sont :

```text
INSTALL_PACKAGE
REMOVE_PACKAGE
UPDATE_PACKAGE
UPDATE_SYSTEM
```

Les noms de paquets sont validés avant la création d'un job de paquets.

L'agent ne traite pas les noms de paquets comme des fragments shell arbitraires.

---

## Abstraction de la gestion des paquets

Les opérations de paquets sont délibérément implémentées derrière une abstraction du gestionnaire de paquets.

Cela maintient le modèle de job LUMS de haut niveau indépendant des commandes spécifiques à la distribution.

Par exemple :

```text
INSTALL_PACKAGE
       │
       ├── Debian / Ubuntu → APT
       │
       └── Arch Linux      → pacman
```

Le même principe s'applique à la suppression et aux mises à jour de paquets.

---

## Debian / Ubuntu

Sur les systèmes Debian, LUMS utilise l'outillage natif APT/dpkg.

Les responsabilités typiques incluent :

* recherche de paquets
* recherche de métadonnées de paquets
* installation de paquets
* suppression de paquets
* mises à jour de paquets
* mises à jour du système
* détection des mises à jour

L'agent LUMS ne remplace pas APT.

Il fournit une orchestration contrôlée autour de celui-ci.

---

## Arch Linux

Sur les systèmes Arch Linux, LUMS utilise le gestionnaire de paquets natif pacman.

Les responsabilités typiques incluent :

* recherche de paquets
* recherche de métadonnées de paquets
* installation de paquets
* suppression de paquets
* mises à jour de paquets
* mises à jour du système
* détection des mises à jour

Le comportement spécifique à la distribution reste à l'intérieur de la couche du gestionnaire de paquets.

---

## Recherche de paquets

La recherche de paquets est séparée de l'inventaire des logiciels installés.

Cette distinction est importante :

```text
Logiciel installé
        │
        └── Qu'est-ce qui est déjà installé ?

Recherche de gestion des paquets
        │
        └── Quel paquets le client peut-il actuellement trouver ?
```

Les résultats de recherche peuvent contenir des informations de paquets telles que :

* nom du paquets
* version
* description
* informations du dépôt le cas échéant

Les résultats de recherche sont renvoyés au serveur LUMS et affichés dans l'interface de gestion des paquets.

---

## Permissions de gestion des paquets

La gestion des paquets est une opération privilégiée.

Le modèle de permission actuel est :

```text
Administrateur → autorisé
Opérateur      → autorisé
Spectateur     → non autorisé
```

Un spectateur peut toujours inspecter les logiciels installés.

L'interface de gestion des paquets elle-même est masquée pour les spectateurs, et les points de terminaison de mutation côté serveur correspondants appliquent l'autorisation indépendamment.

---

## Gestion des résultats de mise à jour

LUMS traite le résultat d'une opération de mise à jour comme un état structuré plutôt que d'afficher simplement une sortie de commande brute.

Les informations pertinentes peuvent incluent :

* succès ou échec
* résultat au niveau des paquets
* état d'exécution
* informations d'erreur
* exigence de redémarrage
* horodatages de termine

Cela permet au serveur de maintenir un historique de mise à jour significatif.

---

## Détection du redémarrage

Après les opérations de paquets, le client vérifie si l'opération indique qu'un redémarrage est requis.

Le résultat est rapporté au serveur comme faisant partie du résultat du job.

Une exigence de redémarrage reste donc associée à l'opération de mise à jour au lieu d'être perdue dans une session de terminal côté client.

---

## Limite d'authentification du client

L'API client utilise un mécanisme d'authentification séparé des sessions web administratives.

```text
Utilisateur administratif
        │
        ▼
 Authentification web
        │
        ▼
    Serveur LUMS

Client Linux
        │
        ▼
 Jeton client
        │
        ▼
    Serveur LUMS
```

Cette séparation empêche les sessions de navigateur administratif et les credentials clients de devenir des mécanismes d'authentification interchangeables.

---

## Piste d'audit

Les actions liées à la sécurité et administratives sont enregistrées par le système d'audit côté serveur.

La piste d'audit complète l'enregistrement normal de l'application.

L'enregistrement répond à des questions sur le comportement de l'application.

L'enregistrement d'audit enregistre en outre les actions administratives importantes et leur contexte.

Cette distinction est utile lors de l'investigation de modifications apportées aux clients, utilisateurs, état d'authentification ou jobs de mise à jour.

---

## Principe opérationnel

LUMS sépare délibérément :

```text
Gestion
     │
     ▼
Politique / Autorisation
     │
     ▼
Job
     │
     ▼
Exécution du client
     │
     ▼
Gestionnaire de paquets natif
```

Chaque couche a une responsabilité définie.

Le serveur gère.

L'agent exécute.

Le gestionnaire de paquets effectue le changement système réel.

Le résultat voyage en arrière à travers la même chaîne contrôlée.

## Contrôle d'accès basé sur les rôles

LUMS utilise trois rôles administratifs :

```text
Administrateur
Opérateur
Spectateur
```

L'autorisation est appliquée côté serveur.

Le frontend adapte également l'interface visible aux permissions de l'utilisateur,
mais la visibilité du frontend n'est jamais considérée comme une limite de sécurité.

### Administrateur

Les administrateurs ont accès à :

* voir les clients
* voir les logiciels installés
* voir les mises à jour disponibles
* créer et exécuter des jobs de mise à jour
* voir l'historique des mises à jour
* utiliser la gestion des paquets
* effectuer la maintenance du système
* créer et désactiver les clients
* rotation des jetons clients
* créer et gérer les utilisateurs
* gérer les rôles et l'accès utilisateur

### Opérateur

Les opérateurs ont accès à :

* voir les clients
* voir les logiciels installés
* voir les mises à jour disponibles
* créer et exécuter des jobs de mise à jour
* voir l'historique des mises à jour
* utiliser la gestion des paquets
* effectuer la maintenance du système

Les opérateurs n'ont pas accès à :

* la gestion des utilisateurs
* l'administration des rôles
* la création ou la désactivation des clients
* la rotation des jetons clients

### Spectateur

Les spectateurs ont un accès en lecture seule à :

* les clients
* les logiciels installés

Les fonctionnalités suivantes ne sont pas disponibles pour les spectateurs :

* la gestion des mises à jour disponibles
* les jobs de mise à jour
* l'historique des mises à jour
* la gestion des paquets
* la maintenance du système
* autres opérations administratives qui modifient l'état

Le serveur applique indépendamment ces restrictions.

---

## Gestion des utilisateurs

LUMS fournit la gestion des utilisateurs aux comptes avec la permission `users.manage`.

Users with this permission can create accounts using a role template and
then assign permissions individually or explicitly apply that template. New
accounts start without permissions; the permission editor opens after creation.
User managers can also save private administrative notes that are not visible
to the account owner.

Administrators with `backups.manage` can create validated `.db` or `.db.gz`
database backups in a server-configured directory and choose a safe subfolder
within that mounted location. See [`administration.md`](administration.md) and
the in-app Markdown restore guide for Docker storage setup and recovery.
Les administrateurs disposant de `backups.manage` peuvent créer des sauvegardes de base de données `.db` ou `.db.gz` validées dans un répertoire configuré sur le serveur et choisir un sous-dossier sûr dans cet emplacement monté. Voir [`administration.md`](<Administration et sauvegardes.md>) et le guide de restauration Markdown intégré à l'application pour la configuration du stockage Docker et la récupération.

Les mots de passe des utilisateurs sont stockés à l'aide du hachage des mots de passe Argon2 plutôt que du texte brut ou du chiffrement réversible.

Les opérations de gestion des utilisateurs sont protégées par :

* authentification
* autorisation basée sur les permissions
* protection CSRF
* validation des entrées
* vérifications d'utilisateurs en doublon
* enregistrement d'audit

L'interface de gestion des utilisateurs n'est pas exposée sans `users.manage`.

---

## Sécurité des sessions

L'authentification administrative utilise la gestion des sessions côté serveur.

La sécurité des sessions comprend :

* état de session authentifié
* révocation de session
* protection CSRF pour les demandes qui modifient l'état
* limitation du taux de connexion
* application des comptes désactivés
* vérifications de rôles

La révocation d'une session invalide l'état authentifié correspondant plutôt que de simplement masquer l'interface utilisateur.

---

## Limitation du taux de connexion

Les tentatives de connexion échouées répétées sont soumises à une limitation du taux progressive.

Les seuils actuels sont :

```text
5 tentatives  → 30 secondes
6 tentatives  → 60 secondes
7 tentatives  → 120 secondes
8+ tentatives → 300 secondes
```

L'état pertinent est persistant dans SQLite.

L'authentification réussie efface l'état d'échec applicable.

Cela empêche qu'un simple redémarrage de l'application soit utilisé pour contourner la protection de connexion.

---

## Sécurité des jetons clients

Chaque client enregistré a son propre jeton d'authentification.

Le serveur stocke le jeton en tant que condensé SHA-256.

Le jeton original n'est pas requis pour la validation côté serveur normale.

La rotation des jetons permet aux administrateurs d'invalider une credential existante et d'en émettre une nouvelle.

Cela crée un cycle de vie clair :

```text
Créer
  │
  ▼
Utiliser
  │
  ▼
Rotation
  │
  ▼
Ancien jeton invalide
```

---

## Sécurité de l'API

LUMS valide l'entrée de l'API avant d'effectuer des opérations qui modifient l'état.

Les contrôles de sécurité incluent :

* l'authentification
* l'autorisation des permissions par utilisateur
* la protection CSRF le cas échéant
* la validation des entrées
* la validation des noms de paquets
* les actions de job structurées
* les requêtes de base de données paramétrées
* la gestion contrôlée des erreurs

L'application n'utilise pas les noms de paquets fournis par l'utilisateur en tant que commandes shell sans restriction.

---

## Protection contre l'injection SQL

Les opérations de base de données utilisent des instructions SQL paramétrées.

Les valeurs contrôlées par l'utilisateur ne sont pas directement concaténées dans les requêtes SQL.

Cela s'applique à des domaines tels que :

* l'authentification
* la gestion des clients
* la gestion des utilisateurs
* les recherches de paquets
* les jobs de mise à jour
* les données d'audit
* la génération de rapports

L'objectif est de maintenir les valeurs de données séparées des instructions SQL.

---

## Base de sécurité SQLite

La configuration SQLite actuelle de production est :

```text
journal_mode = wal
busy_timeout = 5000
synchronous = 2
foreign_keys = ON
```

L'application active explicitement l'application de la clé étrangère pour les connexions à la base de données.

La configuration actuelle utilise le mode WAL.

La base de données est stockée dans le volume Docker persistent plutôt que dans le système de fichiers du conteneur d'application jetable.

---

## Récupération des jobs et points de contrôle

LUMS traite les jobs de mise à jour comme des machines d'état persistantes.

Un job multi-paquets peut contenir plusieurs opérations de paquets individuelles.

Chaque élément de paquets peut atteindre son propre état de résultat.

Si l'exécution est interrompue, la récupération peut faire la distinction entre :

```text
déjà réussi
        │
        └── ne pas répéter inutilement

non complété
        │
        └── éligible pour la récupération
```

Cela réduit le risque de répéter aveuglément les opérations de paquets complétées après une interruption.

---

## Exécution contrôlée des mises à jour

LUMS délibérément limite les actions qui peuvent être demandées via l'API de job de mise à jour.

Les actions supportées sont :

```text
INSTALL_PACKAGE
REMOVE_PACKAGE
UPDATE_PACKAGE
UPDATE_SYSTEM
```

Le serveur valide l'action et les informations pertinentes des paquets avant de créer le job.

L'agent mappe ensuite l'action structurée à l'opération du gestionnaire de paquets appropriée.

Cela évite de transformer le système de mise à jour en un mécanisme d'exécution de commandes distantes génériques.

---

## Opérations des paquets

Les opérations de paquets sont exécutées via le gestionnaire de paquets natif du client.

### Installation

Un nom de paquets validé est passé à l'abstraction du gestionnaire de paquets pour installation.

### Suppression

Un nom de paquets validé est passé à l'abstraction du gestionnaire de paquets pour suppression.

### Mise à jour de paquets

Un paquets spécifique peut être mis à jour lorsque le client le rapporte comme étant une mise à jour disponible.

### Mise à jour du système

L'opération de mise à jour du système délègue le processus de mise à jour au gestionnaire de paquets natif.

Toutes les opérations renvoient des résultats structurés au serveur LUMS.

---

## Sécurité du gestionnaire de paquets

LUMS traite le gestionnaire de paquets comme un composant local privilégié.

L'agent ne tente donc pas d'émuler le comportement du gestionnaire de paquets lui-même.

À la place, il :

1. valide l'opération demandée
2. sélectionne l'implémentation du gestionnaire de paquets appropriée
3. exécute l'opération contrôlée
4. capture le résultat
5. rapporte le résultat au serveur

Le comportement spécifique à la distribution reste isolé à l'intérieur de la couche du gestionnaire de paquets.

---

## Gestion du redémarrage

Certaines opérations de paquets peuvent nécessiter un redémarrage.

LUMS enregistre les exigences de redémarrage dans les résultats des jobs de mise à jour.

Cela permet aux administrateurs de distinguer entre :

```text
Mise à jour complétée
```

et :

```text
Mise à jour complétée
Redémarrage requis
```

L'exigence de redémarrage fait donc partie de l'état opérationnel plutôt que d'être traitée comme une notification sans rapport.

---

## Enregistrement d'audit

LUMS maintient une piste d'audit d'application pour les actions administratives et liées à la sécurité importantes.

Les exemples incluent :

* les événements liés à l'authentification
* la gestion des clients
* les opérations de jetons
* la gestion des utilisateurs
* la création de jobs de mise à jour
* les changements d'état sensibles à la sécurité

L'enregistrement d'audit est séparé de l'enregistrement diagnostique ordinaire.

Les journaux de diagnostic aident au dépannage de l'application.

Les enregistrements d'audit fournissent un historique administratif des actions pertinentes.

---

## Durcissement de sécurité

Le déploiement actuel comprend plusieurs couches de durcissement.

### Durcissement du conteneur

Le conteneur de production utilise :

* exécution d'application non-root
* système de fichiers racine en lecture seule
* capacités Linux réduites
* `pas-de-nouveaux-privileges`
* systèmes de fichiers temporaires restreints
* montage des secrets en lecture seule
* volume de données persistantes dédié

### Durcissement réseau

Le conteneur d'application est lié à loopback sur l'hôte :

```text
127.0.0.1:5050
```

Le port d'application n'est donc pas directement exposé en tant que service LAN.

L'accès externe est géré par le proxy inverse HTTPS.

Le pare-feu n'expose pas le port d'application interne.

### Sécurité du transport

L'accès administratif est fourni via HTTPS.

Le proxy inverse gère l'arrêt TLS externe.

Les demandes HTTP sont redirigées vers HTTPS.

### Secrets et configuration

Les credentials de runtime sensibles sont conservés en dehors de l'arborescence source de l'application.

Le secret de production est monté dans le conteneur en tant que fichier de secret en lecture seule.

Les règles de contexte de dépôt et de construction Docker empêchent les artefacts courants de sauvegarde, de secrets, de base de données et de certificats d'entrer involontairement dans le contexte de construction de l'image.

### Sécurité des dépendances et de la construction

Les dépendances Python de production sont épinglées.

L'image de base Python de production est épinglée par condensé.

Le contexte de construction Docker est restreint via `.dockerignore`.

Ces contrôles améliorent la reproductibilité de la construction et réduisent l'inclusion accidentelle de fichiers sensibles.

---

## État d'audit de sécurité

L'examen de sécurité LUMS a couvert les domaines suivants :

* Application des clés étrangères SQLite
* Configuration d'exécution SQLite
* délai d'expiration de la mise à jour et gestion des processus
* limitation du taux de connexion
* validation des entrées API
* révocation de session
* rotation du jeton client
* gestion hors ligne / IP
* récupération et point de contrôle des jobs
* robustesse APT
* Détection du redémarrage Arch
* validation des tests unitaires et des résultats de l'API
* test de simulation
* intégration continue
* enregistrement d'application et d'audit
* versioning et gestion des versions
* RBAC
* session and CSRF security
* credential security
* dependency and build security
* Docker/container hardening
* secrets and build-context protection
* HTTP/transport security
* filesystem/runtime permissions
* network exposure
* repository artifact hygiene

L'examen restant de la documentation est géré séparément dans le cadre du processus final d'approbation de la version.
La documentation doit être mise en cohérence avec l'implémentation lorsque le code ou le comportement du déploiement change, afin qu'elle décrive le système réellement présent.

---

## Tests et IC

LUMS comprend des tests automatisés couvrant le comportement principal de l'application et les contrôles de sécurité.

Exécutez la suite de tests complète à partir de la racine du dépôt :

```bash
./.venv-test/bin/pytest -q
```

Le nombre de tests change au fil du temps. Le résultat requis est que la suite complète
se termine avec succès sans aucun échec. La suite de tests inclut une couverture
pour les domaines tels que :

* l'authentification
* RBAC
* la gestion des clients
* la gestion des utilisateurs
* la recherche de paquets
* les jobs de mise à jour
* la validation des résultats des jobs
* le comportement de sécurité
* le comportement de l'API

L'intégration continue exécute la suite de tests automatisée avant que les changements ne soient considérés comme prêts.

Une exécution de test réussie est requise, mais les tests ne sont qu'une partie du processus de sortie.

Le processus de sortie nécessite également :

```text
Implémentation
    ↓
Examen de sécurité
    ↓
Examen de la documentation
    ↓
Suite de tests complète
    ↓
IC
    ↓
Version
    ↓
Git Tag
    ↓
GitHub Release
```

---

## État de développement

LUMS est actuellement en développement actif.

L'architecture de gestion centrale, le modèle d'exécution du client, la gestion des paquets, RBAC, le renforcement de la sécurité et les mécanismes de récupération sont implémentés.

Le projet ne doit pas être considéré comme une sortie terminée simplement parce que l'application est fonctionnelle.

La préparation à la sortie nécessite également que la documentation environnante et les procédures opérationnelles décrivent le même système actuel.

C'est pourquoi la cohérence de la documentation est traitée comme faisant partie du processus d'ingénierie plutôt que comme une idée après coup.

## Systèmes supportés

LUMS est conçu pour gérer les systèmes Linux utilisant les gestionnaires de paquets natifs supportés.

### Debian / Ubuntu

Pile de gestion des paquets supportée :

```text
APT
dpkg
```

Le client utilise les outils de gestion des paquets Debian natifs pour :

* l'inventaire des paquets
* la détection des mises à jour
* la recherche de paquets
* l'installation de paquets
* la suppression de paquets
* les mises à jour de paquets
* les mises à jour du système

### Arch Linux

Pile de gestion des paquets supportée :

```text
pacman
```

Le client utilise les outils de gestion des paquets Arch natifs pour :

* l'inventaire des paquets
* la détection des mises à jour
* la recherche de paquets
* l'installation de paquets
* la suppression de paquets
* les mises à jour de paquets
* les mises à jour du système

---

## Exigences du client

Un client Linux géré nécessite :

* une distribution Linux supportée
* l'agent LUMS
* une connectivité réseau au serveur LUMS
* un jeton de client enregistré
* un gestionnaire de paquets natif fonctionnant
* systemd pour les composants d'exécution basés sur minuterie/service

Le client ne nécessite pas que le serveur LUMS accède directement à sa base de données de paquets.

Le client effectue les opérations de paquets locales et rapporte les résultats au serveur.

---

## Pile technologique

### Serveur

* Python
* Flask
* Gunicorn
* SQLite
* HTML
* CSS
* JavaScript
* Nginx
* Docker

### Authentification et sécurité

* Hachage des mots de passe Argon2
* sessions côté serveur
* protection CSRF
* modèles de rôles avec permissions par utilisateur
* condensés de jetons clients SHA-256
* HTTPS
* enregistrement d'audit

### Client

* Python
* systemd
* APT / dpkg
* pacman
* `loginctl` où les informations d'état d'inactivité sont disponibles

---

## Structure du projet

Le dépôt est organisé en composants serveur, client, frontend et test séparés.

Une structure simplifiée est :

```text id="1rq7v7"
LUMS/
├── agent/
│   ├── agent.py
│   └── package_manager.py
│
├── server/
│   ├── app.py
│   ├── migrations/
│   ├── static/
│   ├── templates/
│   └── ...
│
├── tests/
│   ├── test_rbac.py
│   ├── test_package_search.py
│   ├── test_job_result.py
│   └── ...
│
├── Dockerfile
├── docker-entrypoint.sh
├── .dockerignore
├── .gitignore
└── documentation
```

The exact repository layout may evolve as LUMS develops.

La séparation architecturale entre le serveur, l'agent, l'abstraction du gestionnaire de paquets, le frontend et les tests est intentionnelle.

---

## Application serveur

L'application Flask fournit l'API LUMS centrale et l'interface web.

Ses responsabilités incluent :

* authentification
* autorisation
* gestion des sessions
* gestion des clients
* gestion des utilisateurs
* inventaire logiciel
* inventaire des mises à jour
* recherche de paquets
* jobs de mise à jour
* gestion des résultats de jobs
* journalisation d'audit
* persistance de base de données

L'application est servie par Gunicorn à l'intérieur du conteneur.

Nginx fournit le point d'entrée HTTPS externe.

---

## Agent

L'agent LUMS est installé directement sur les clients Linux gérés.

Version actuelle de l'agent :

```text id="w8p4wz"
1.7.0
```

L'agent est responsable de la partie client de la chaîne d'exécution LUMS.

Ses responsabilités incluent :

* signalisation de l'état du client
* collecte des logiciels installés
* détection des mises à jour disponibles
* recherche de paquets
* exécution des opérations de paquets
* signalisation des résultats des jobs
* détection des exigences de redémarrage
* gestion des informations d'état d'inactivité
* participation à la récupération des jobs

L'agent ne fournit pas un shell distant sans restriction.

---

## Couche du gestionnaire de paquets

L'implémentation du gestionnaire de paquets isole le comportement spécifique à la distribution du reste de l'agent.

Conceptuellement :

```text id="zq8xq3"
Agent
  │
  ▼
Interface du gestionnaire de paquets
  │
  ├── Debian / Ubuntu
  │      └── APT / dpkg
  │
  └── Arch Linux
         └── pacman
```

Cela permet au système de jobs de mise à jour de niveau supérieur de fonctionner avec des opérations structurées sans avoir besoin de connaître chaque commande spécifique à la distribution.

---

## Moniteur

Le moniteur d'exécution LUMS surveille les jobs qui sont censés s'exécuter sur le client.

Version actuelle du moniteur :

```text id="7k6w3s"
1.2.1
```

Le moniteur fonctionne avec l'agent et l'état du job côté serveur.

Cette architecture permet à LUMS de détecter les situations d'exécution où un job reste en attente ou nécessite autrement une attention.

---

## Intégration systemd

Le client utilise systemd pour l'exécution planifiée et contrôlée.

Les composants pertinents incluent les unités de service et de minuterie pour :

* signalisation du client
* détection des mises à jour
* exécution/surveillance des jobs

Cela fournit une exécution prévisible sans nécessiter un processus de premier plan continuellement exécuté pour chaque opération périodique.

L'agent client peut également être exécuté manuellement pendant l'installation et le dépannage.

---

## Exécution consciente de l'inactivité

L'exécution consciente de l'inactivité est conçue pour réduire l'interférence avec les utilisateurs actifs.

Le seuil d'inactivité actuel est :

```text id="g8v0lq"
300 secondes
```

Le client détermine l'état d'inactivité en utilisant les informations de session locale disponibles.

Le cas échéant, `loginctl` est utilisé.

L'agent distingue entre :

```text id="6v3m4k"
inactivité confirmée
actif
état d'inactivité indisponible
```

Un état d'inactivité indisponible n'est pas silencieusement interprété comme inactif.

Cela rend la décision d'exécution explicite et diagnosticable.

---

## Cycle de vie du job de mise à jour

Le cycle de vie complet d'un job de mise à jour peut être représenté comme :

```text id="h4d9kv"
Créer
  │
  ▼
Valider
  │
  ▼
Persister
  │
  ▼
Revendiquer
  │
  ▼
Exécuter
  │
  ├──────────────► SUCCÈS
  │
  ├──────────────► ÉCHEC
  │
  └──────────────► RÉCUPÉRATION
                         │
                         ▼
                      Exécuter
```

Un job est persistant avant l'exécution.

Cela signifie que le serveur conserve la connaissance de l'opération prévue même si le client ou l'application est interrompu.

---

## Types de jobs

LUMS prend actuellement en charge les actions de mise à jour structurées incluant :

```text id="v7r1f8"
INSTALL_PACKAGE
REMOVE_PACKAGE
UPDATE_PACKAGE
UPDATE_SYSTEM
```

Ces actions sont intentionnellement limitées.

LUMS est un système de gestion des mises à jour, pas un framework de commande à distance à usage général.

---

## État du job au niveau des paquets

Les jobs contenant plusieurs paquets peuvent suivre la progression au niveau des paquets.

Par exemple :

```text id="v9w1sh"
Job #42

paquet-a → SUCCÈS
paquet-b → SUCCÈS
paquet-c → ÉCHEC
paquet-d → EN ATTENTE
```

La récupération peut donc fonctionner sur les portions incomplètes du job plutôt que de répéter aveuglément les opérations de paquets réussies.

---

## Récupération des jobs

La récupération est conçue autour de points de contrôle persistants.

Le serveur maintient l'état du job.

Le client rapporte les résultats au niveau des paquets.

Si l'exécution est interrompue, le serveur peut déterminer quel travail a déjà été complété et quel travail reste admissible pour la récupération.

Le principe de récupération prévu est :

> **Continuer à partir d'un état connu au lieu de supposer que rien ne s'est passé.**

---

## Validation des résultats

Les résultats des jobs clients sont validés avant d'être acceptés dans l'état persistant du serveur.

Cela protège l'état du job contre les soumissions de résultats mal formées ou incomplètes.

La validation est appliquée aux champs pertinents tels que :

* identité du job
* état d'exécution
* données de résultat du paquets
* informations d'erreur
* informations de redémarrage

La couche de traitement des résultats agit donc comme une autre limite entre un client authentifié et l'état persistant du serveur.

---

## Gestion des utilisateurs

La gestion des utilisateurs nécessite la permission `users.manage`.

Les utilisateurs autorisés peuvent créer des utilisateurs à partir d'un modèle de rôle et personnaliser les
permissions individuelles attribuées à chaque compte.

Les rôles actuels sont :

```text id="2xqv79"
Administrateur
Opérateur
Spectateur
```

Les actions de gestion des utilisateurs sont authentifiées, vérifiées par les permissions, validées,
protégées contre les attaques CSRF le cas échéant, et enregistrées dans la piste d'audit.

---

## Gestion des clients

Les administrateurs peuvent gérer les clients enregistrés.

Les fonctions de gestion des clients incluent :

* enregistrement
* désactivation
* rotation des jetons
* inspection de l'état du client

L'authentification du client est indépendante pour chaque client enregistré.

Désactiver un client empêche de continuer la communication authentifiée normale avec le serveur.

---

## Historique des mises à jour

LUMS maintient l'état persistant du job de mise à jour afin que les opérations complétées et échouées restent visibles après l'exécution.

Les utilisateurs autorisés peuvent inspecter l'historique des opérations de mise à jour selon leur rôle.

L'historique est destiné à fournir un contexte opérationnel plutôt que d'afficher simplement l'inventaire des paquets les plus récents.

---

## Vérifiabilité

LUMS maintient deux formes d'information opérationnelle liées mais distinctes :

### Journaux d'application

Utilisés principalement pour :

* les diagnostics
* les erreurs
* le comportement au runtime
* le dépannage

### Journaux d'audit

Utilisés principalement pour :

* les actions administratives
* les événements liés à la sécurité
* les changements d'état importants
* la responsabilité

Maintenir ces concepts séparés facilite le dépannage et l'examen administratif.

---

## Stratégie de test

La suite de tests LUMS couvre plusieurs couches de l'application.

### Authentification

Les tests couvrent le comportement d'authentification, la gestion des sessions et les contrôles de sécurité.

### RBAC

Les tests vérifient que :

* Les administrateurs peuvent effectuer les actions administratives
* Les opérateurs reçoivent leurs fonctions de gestion autorisées
* Les spectateurs restent en lecture seule

### Gestion des paquets

Les tests couvrent le comportement de recherche de paquets et la gestion de l'API liée à la gestion des paquets.

### Jobs de mise à jour

Les tests couvrent :

* la création de job
* la validation
* les transitions d'état
* la gestion des résultats
* le comportement de récupération

### Sécurité

Les tests couvrent le comportement sensible à la sécurité de l'application et les cas de régression.

### Suite complète

Exécutez la suite de tests complète à partir de la racine du dépôt :

```bash
./.venv-test/bin/pytest -q
```

Le nombre de tests change à mesure que le projet évolue ; fiez-vous au résultat de la commande,
pas à un nombre fixe imprimé dans ce document.

---

## Intégration continue

Le projet utilise l'intégration continue pour exécuter des vérifications automatisées sur les modifications.

Le pipeline CI aide à détecter les régressions avant que les modifications ne soient considérées comme prêtes à la sortie.

Le flux de travail de développement est donc :

```text id="v3n9k8"
Change
  ↓
Test
  ↓
Security Review
  ↓
Documentation Review
  ↓
CI
  ↓
Release Preparation
```

Une exécution réussie d'IC ne remplace pas l'examen manuel de la sécurité ou de la documentation.

---

## Documentation

LUMS maintains separate documentation for different operational concerns.

### `README.md`

Project overview, architecture, features, security baseline, development status, and project direction.

### `install.md`

Installation, deployment, client setup, validation, upgrade, and removal procedures.

### `administration.md`

Routine administration, maintenance, backups, upgrades, operational procedures, and emergency administration.

### `security.md`

Security architecture, security controls, audit findings, hardening, and release-readiness security information.

### `telemetry.md`

Optional CPU and memory telemetry, agent configuration, data retention, security, and troubleshooting.

### `LUMS_Health_Dashboard.md`

Ce que rapporte le tableau de bord de santé authentifié, comment le statut du client est classifié, les limites de télémétrie, l'interprétation du stockage des sauvegardes et les vérifications opérationnelles.

### `telemetry.md`

Télémétrie facultative CPU, mémoire, disque, réseau, hôte et opérationnelle, configuration de l'agent, conservation des données, sécurité et dépannage.

### `LUMS_Health_Dashboard.md`

Ce que rapporte le tableau de bord santé authentifié, comment l'état des clients est classé, limites de la télémétrie, interprétation du stockage des sauvegardes et vérifications opérationnelles.

### `LUMS_Infrastructure_Topology.md`

Comment LUMS importe les clients enregistrés, gère l'infrastructure et les dépendances, protège les modifications de topologie et identifie les points de défaillance partagés potentiels.

### `server/static/backup-restore.md`

Récupération prudente, basée sur Docker, d'une sauvegarde SQLite vérifiée, avec contrôles d'intégrité et copie de secours de la base active.

### `docs/update-tools-package.md`

Contenu de l'artefact téléchargeable d'outils de mise à jour, manière dont la CI le publie et vérifications requises avant l'usage en production.

### `troubleshooting.md`

Diagnostic procedures for server, client, jobs, package management, authentication, database, container, and network problems.

### `LUMS_Optional_Theme_System.md`

Architecture and maintenance guidance for optional LUMS frontend themes.

La documentation est intentionnellement séparée par responsabilité de sorte que les instructions opérationnelles ne se mélangent pas avec la conception de sécurité ou la personnalisation visuelle.

---

## Principe de documentation

La documentation est traitée comme faisant partie du système.

Une fonctionnalité ne doit pas être considérée comme complètement terminée lorsque le code fonctionne mais que la documentation décrit toujours une architecture plus ancienne.

La relation prévue est :

```text id="0m1m5u"
Implémentation
      │
      ├── Tests
      ├── Révision de sécurité
      └── Documentation
               │
               ▼
          Prêt pour la release
```

Ceci est particulièrement important pour les procédures de déploiement et d'administration sensibles à la sécurité.

## État actuel

LUMS est une plateforme active de gestion des mises à jour Linux en cours de développement.

L'implémentation actuelle inclut :

* gestion centralisée des clients
* inventaire logiciel
* détection des mises à jour
* recherche de paquets
* installation et suppression de paquets
* mises à jour spécifiques aux paquets
* mises à jour système
* jobs de mise à jour persistants
* état des jobs au niveau des paquets
* récupération des jobs
* détection de redémarrage
* exécution consciente de l'inactivité
* authentification par token client
* rotation des tokens
* authentification administrative
* contrôle d'accès basé sur les rôles
* gestion des utilisateurs
* journalisation d'audit
* durcissement du conteneur
* transport HTTPS
* tests automatisés
* intégration continue
* télémétrie facultative du processeur, de la mémoire, des disques, du réseau, de l'hôte et des événements
* topologie de l'infrastructure à partir des clients enregistrés et de l'inventaire géré manuellement
* enregistrements d'alerte persistants et points de terminaison de gestion des règles, avec les limites décrites dans `docs/LUMS_REALTIME_ALERTING_IMPLEMENTATION.md`

Cette liste est un inventaire de haut niveau, et non une affirmation d'exhaustivité fonctionnelle ou de préparation à une release. Les composants facultatifs peuvent nécessiter une installation et une configuration séparées, et certaines fonctions ont des limites documentées. Pour connaître le comportement d'une release précise, consultez la révision du code source et ses tests.

---

## État de sécurité

Les domaines majeurs de révision de sécurité ont été implémentés et examinés.

La ligne de base de sécurité actuelle comprend :

```text
Authentification
    ├── hachage de mot de passe Argon2
    ├── gestion de session
    ├── révocation de session
    └── limitation du taux de connexion

Autorisation
    ├── Administrateur
    ├── Opérateur
    └── Spectateur

Sécurité du client
    ├── tokens par client
    ├── digests de token SHA-256
    └── rotation des tokens

Sécurité de l'API
    ├── validation des entrées
    ├── protection CSRF
    ├── application RBAC
    └── SQL paramétrés

Sécurité du runtime
    ├── conteneur non-root
    ├── système de fichiers racine en lecture seule
    ├── capacités réduites
    ├── pas-de-nouveaux-privileges
    ├── systèmes de fichiers temporaires restreints
    └── montage des secrets protégé

Sécurité réseau
    ├── HTTPS
    ├── proxy inverse
    ├── liaison d'application en loopback
    └── restrictions du pare-feu
```

La sécurité est traitée comme une responsabilité d'ingénierie continue plutôt que comme une liste de contrôle ponctuelle.

---

## État de release

LUMS ne réclame pas actuellement une version de release stable en production.

Il y a actuellement :

* pas de version sémantique finale
* pas de tag de release stable
* pas de Release GitHub

Le projet suit délibérément la séquence de release :

## Processus de release

```text id="f3c4y9"
Implémentation
      ↓
Révision de sécurité
      ↓
Révision de documentation
      ↓
Suite de tests complète
      ↓
IC
      ↓
Attribution de version
      ↓
Tag Git
      ↓
Release GitHub
```

La première release officielle ne doit être créée qu'après que l'implémentation actuelle, la révision de sécurité, la documentation et les tests de régression soient considérés comme complets.

La disponibilité des releases et des tags peut évoluer indépendamment de cette documentation ; consultez la page Releases et les tags actuels du dépôt. Une release ne doit être publiée qu'une fois terminés l'implémentation, la revue de sécurité, la documentation et les tests de régression de la révision concernée.

---

## Feuille de route

La feuille de route est intentionnellement focalisée sur la stabilité et la maintenabilité plutôt que d'ajouter des fonctionnalités sans compléter la base existante.

### Phase actuelle

* complète révision de documentation
* éliminer les incohérences de documentation restantes
* fermer les travaux d'audit de documentation
* effectuer une exécution de test complète finale
* vérifier l'IC
* préparer la version de release
* créer le premier tag Git officiel
* publier la première Release GitHub

### Développement futur

Le travail futur potentiel peut inclure :

* distributions Linux supplémentaires
* backends de gestionnaire de paquets supplémentaires
* améliorations supplémentaires de l'interface utilisateur
* capacités de rapport supplémentaires
* automatisation opérationnelle étendue
* contrôles de sécurité supplémentaires
* couverture de test supplémentaire

Les futures fonctionnalités devraient préserver les limites architecturales existantes.

---

## Ce que LUMS n'est pas

LUMS n'est intentionnellement pas conçu en tant que :

* un shell distant à usage général
* un remplacement pour APT, dpkg ou pacman
* une plateforme de gestion de configuration complète
* une suite de gestion des endpoints pour chaque système d'exploitation
* un service cloud uniquement
* un cadre d'exécution de commandes sans contrôle

LUMS se concentre sur un problème plus étroit :

> **Gestion contrôlée des logiciels Linux et des mises à jour avec état persistant et vérifiabilité.**

---

## Philosophie de développement

LUMS suit un cycle de développement simple :

```text id="8a0mve"
Construire
  ↓
Tester
  ↓
Sécuriser
  ↓
Documenter
```

Une fonctionnalité ne doit pas être considérée comme complète simplement parce qu'elle fonctionne dans l'environnement du développeur.

Elle devrait également être :

* testée
* révisée pour la sécurité
* documentée
* reproductible
* compréhensible
* récupérable le cas échéant

---

## Philosophie des changements

Les changements doivent être apportés délibérément.

Un changement typique doit répondre à :

1. Quel problème cela résout-il ?
2. Quel composant doit être propriétaire du changement ?
3. Le changement affecte-t-il la sécurité ?
4. Affecte-t-il l'état persistant ?
5. Affecte-t-il les clients ?
6. Nécessite-t-il des modifications de documentation ?
7. Quels tests prouvent que les fonctionnalités existantes fonctionnent toujours ?

Cela réduit le risque de corriger une partie du système tout en cassant silencieusement une autre partie.

---

## Flux de travail de développement

Le flux de travail de développement préféré est :

```text id="r8u6o1"
Comprendre
   ↓
Implémenter
   ↓
Tester
   ↓
Inspecter
   ↓
Durcir
   ↓
Documenter
   ↓
Test de régression
```

Les changements sensibles à la sécurité reçoivent une vérification supplémentaire avant d'être considérés comme complets.

---

## Dépôt

Le dépôt du projet est hébergé sur GitHub :

**NovaForgeCtrl/LUMS**

Le dépôt contient le code source de l'application, les composants du client, les tests, la configuration du conteneur et la documentation du projet.

---

## Ensemble de documentation

L'ensemble de documentation actuel se compose de :

```text id="0xw7cy"
README.md
install.md
administration.md
security.md
troubleshooting.md
telemetry.md
LUMS_Optional_Theme_System.md
```

Chaque document a un objectif défini.

Le README fournit l'aperçu au niveau du projet.

Le guide d'installation explique le déploiement.

Le guide d'administration explique l'exploitation continue.

Le guide de sécurité documente l'architecture de sécurité et l'état d'audit.

Le guide de dépannage fournit des procédures de diagnostic.

Le document de thème optionnel couvre l'architecture du thème du frontend.

---

## Licence

LUMS est publié sous la licence MIT.

La licence est destinée à maintenir le projet ouvert et accessible tout en permettant l'utilisation, la modification et la redistribution conformément aux termes de la licence.

Consultez le fichier de licence du dépôt pour le texte juridique complet.

---

## Communauté et contributions

LUMS est un projet open-source et les contributions sont les bienvenues.

Les contributions utiles peuvent inclure :

* signalements de bogues
* signalements de sécurité
* améliorations de documentation
* tests
* support du gestionnaire de paquets
* améliorations du frontend
* améliorations du backend
* améliorations du déploiement

Les contributions doivent préserver les principes architecturaux et de sécurité du projet.

---

## Rapports de sécurité

Les problèmes de sécurité ne doivent pas être traités comme des demandes de fonctionnalités ordinaires.

Lors de la signalisation d'un problème de sécurité, fournissez suffisamment d'informations pour reproduire et comprendre le problème sans exposer inutilement les informations sensibles.

Les changements liés à la sécurité doivent être examinés attentivement avant d'être fusionnés.

---

## Identité du projet

LUMS est construit autour d'une idée simple :

> **Gestion des mises à jour Linux sans bruit.**

Le projet ne tente pas de cacher la complexité en prétendant que la gestion des paquets Linux est simple.

Au lieu de cela, il rend l'état pertinent visible :

```text id="q2j5r0"
Qu'est-ce qui est installé ?
        ↓
Qu'est-ce qui peut être mis à jour ?
        ↓
Qu'est-ce qui devrait changer ?
        ↓
Qui l'a demandé ?
        ↓
Qu'est-ce qui s'est réellement passé ?
        ↓
Quel état reste-t-il ?
```

Cette information est la base de la gestion contrôlée des mises à jour.

---

## Architecture finale

À son plus haut niveau, LUMS peut être compris comme cinq couches :

```text id="7b4p6n"
┌───────────────────────────────────────────────┐
│                    UI                         │
│       Interaction humaine et visibilité       │
└───────────────────────┬───────────────────────┘
                        │
┌───────────────────────▼───────────────────────┐
│                    API                        │
│    Authentification, autorisation, validation │
└───────────────────────┬───────────────────────┘
                        │
┌───────────────────────▼───────────────────────┐
│                  Persistance                  │
│       Jobs, clients, utilisateurs, résultats, audit   │
└───────────────────────┬───────────────────────┘
                        │
┌───────────────────────▼───────────────────────┐
│                    Agent                      │
│      Exécution locale et rapport système     │
└───────────────────────┬───────────────────────┘
                        │
┌───────────────────────▼───────────────────────┐
│              Outils Linux natifs              │
│              APT / dpkg / pacman             │
└───────────────────────────────────────────────┘
```

Chaque couche a une responsabilité spécifique.

L'UI fournit l'interaction.

L'API applique la politique.

SQLite fournit l'état persistant.

L'agent effectue l'exécution contrôlée côté client.

Le gestionnaire de paquets natif effectue le changement système réel.

---

## Principe final

LUMS est construit autour d'un principe central :

> **Observez le système. Contrôlez le changement. Enregistrez le résultat.**

Ce principe s'applique à l'architecture logicielle, à l'exécution des mises à jour, au modèle de sécurité, aux mécanismes de récupération et à la documentation.