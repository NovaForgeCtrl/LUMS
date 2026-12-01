# Documentation de Sécurité LUMS

**LUMS — Serveur de Gestion des Mises à Jour Linux**

Ce document décrit l'architecture de sécurité actuelle, les contrôles de sécurité implémentés, les résultats de l'audit de sécurité, les limitations opérationnelles et les décisions de conception liées à la sécurité de LUMS.

Le document reflète **l'état actuel du système implémenté**. Les améliorations planifiées ou futures sont explicitement identifiées comme telles.

---

# Principes de Sécurité

LUMS suit une approche de défense en profondeur pour la gestion des mises à jour Linux.

Le modèle de sécurité sépare l'authentification administrative, l'authentification du client, l'autorisation, l'exécution contrôlée des mises à jour et la journalisation d'audit.

Les objectifs de sécurité primaires sont :

* accès administratif authentifié
* autorisation basée sur les rôles
* communication client authentifiée
* exécution de mise à jour contrôlée
* protection contre l'exécution de tâches simultanées
* tâches de mise à jour récupérables
* secrets protégés
* exécution de conteneur contrôlée
* opérations sensibles à la sécurité vérifiables
* gestion prévisible des défaillances
* tests de régression de sécurité

LUMS est destiné principalement aux environnements d'infrastructure contrôlée, de laboratoire et de réseau interne.

Il ne doit pas être exposé directement à l'Internet public sans un examen de sécurité supplémentaire et des contrôles réseau appropriés.

---

# Architecture de Sécurité

LUMS est composé des composants pertinents pour la sécurité suivants:

* Interface d'administration Web
* API REST
* Base de données SQLite
* Agent LUMS sur les clients gérés
* Backends de gestion des paquets APT et pacman
* Mécanismes de récupération et de travaux de mise à jour
* Proxy inverse HTTPS Nginx
* Conteneur Docker renforcé

Le flux de gestion de base est:

Browser → HTTPS/Nginx → LUMS API → SQLite → LUMS Agent → Package Manager → Result → SQLite → Web UI

L'authentification et l'autorisation sont délibérément séparées.

Une session authentifiée valide n'accorde pas automatiquement l'accès à toutes les opérations administratives.

L'autorisation est appliquée côté serveur. L'interface Web masque également les fonctions qui ne sont pas disponibles pour le rôle actuel, mais la visibilité de l'interface utilisateur n'est jamais traitée comme une limite de sécurité.

---

## Authentification Administrative

Les utilisateurs administratifs s'authentifient via l'interface Web LUMS.

Les mots de passe ne sont jamais stockés en texte clair. LUMS utilise un hachage de mot de passe basé sur Argon2 pour le stockage des mots de passe.

Les sessions administratives utilisent:

* gestion de session authentifiée côté serveur
* expiration de session
* régénération de session
* protection CSRF pour les requêtes de navigateur modifiant l'état
* limitation du débit de connexion
* invalidation de session lors de la déconnexion
* validation de rôle côté serveur

L'authentification et l'autorisation restent des contrôles de sécurité séparés.

Un utilisateur authentifié avec succès doit toujours posséder la permission requise
pour les opérations protégées.

---

# Contrôle d'Accès Basé sur les Rôles

LUMS currently supports three web-user roles:

* `administrateur`
* `opérateur`
* `visionneuse`

Role templates are stored in `users.role`; individual permissions are stored
server-side in `user_permissions`.

Le serveur charge les permissions effectives pour chaque compte authentifié.
Les informations de permissions côté client ne contrôlent que la présentation et ne
remplacent jamais l'autorisation côté serveur.

## Administrateur

Les administrateurs ont un accès administratif et opérationnel complet.

Ils peuvent :

* afficher les clients
* créer des clients
* désactiver les clients
* effectuer la rotation des jetons client
* afficher les paquets installés et les mises à jour disponibles
* create update jobs
* execute supported update operations
* view update-job history
* use package management
* utiliser les fonctions de maintenance du système
* gérer les utilisateurs
* gérer les rôles des utilisateurs
* accéder aux fonctions administratives

## Opérateur

Les opérateurs peuvent effectuer des tâches de gestion des mises à jour opérationnelles.

Ils peuvent :

* afficher les clients
* afficher les paquets installés et les mises à jour disponibles
* créer des jobs de mise à jour
* exécuter les opérations de mise à jour supportées
* afficher l'historique des jobs de mise à jour
* utiliser la gestion des paquets
* utiliser les fonctions de maintenance du système

Les opérateurs ne peuvent pas :

* gérer les utilisateurs
* modifier les rôles des utilisateurs
* créer des clients
* désactiver des clients
* faire pivoter les jetons des clients

## Spectateur

Les spectateurs ont un accès restreint en lecture seule.

Ils peuvent :

* afficher les clients
* afficher les logiciels installés

Les domaines de gestion suivants sont cachés pour les comptes de spectateurs :

* Mises à jour
* Jobs de mise à jour
* Historique des mises à jour
* Gestion des paquets
* Maintenance du système

Les comptes de spectateurs ne peuvent pas effectuer les opérations de gestion des mises à jour qui modifient l'état.

Le serveur applique indépendamment ces restrictions via l'authentification
et les vérifications des permissions par utilisateur.

---

# Authentification du client

Chaque client LUMS géré utilise un jeton Bearer individuel.

Le mécanisme d'authentification suit le modèle :

`Authorization: Bearer <CLIENT_TOKEN>`

Le serveur ne stocke pas les jetons des clients en tant que valeurs en clair.

Au lieu de cela, LUMS stocke un digest hexadécimal SHA-256 du jeton client.

Le flux d'authentification est :

Jeton client → SHA-256 → Digest du jeton → SQLite

L'authentification du client vérifie le jeton authentifié par rapport au client enregistré et vérifie également l'état du client approprié.

Le modèle de sécurité n'utilise pas une adresse IP source comme seule preuve d'identité du client.

Cela permet à LUMS de fonctionner dans :

* des réseaux de laboratoires privés
* une infrastructure isolée
* des réseaux basés sur NAT
* des environnements hors ligne
* des réseaux où les adresses des clients peuvent changer

Les jetons des clients peuvent être renouvelés par les administrateurs autorisés.

Une rotation de jeton génère un jeton de remplacement, ne stocke que son digest, invalide le jeton précédent, enregistre l'action administrative dans le journal d'audit et présente le jeton de remplacement une seule fois.

Les valeurs de jeton client en clair ne sont pas écrites dans les enregistrements d'audit.

---

# Sécurité de la Télémétrie

Les données de télémétrie (CPU, mémoire, métriques réseau) sont soumises au même modèle d'authentification et d'autorisation que d'autres composants côté client.

## Soumission de télémétrie

Les échantillons de télémétrie sont soumis via `POST /api/telemetry` et nécessitent :

* Authentification du client en utilisant le même jeton client que les rapports de mise à jour
* HTTPS pour les connexions distantes (HTTP simple uniquement pour `127.0.0.1`, `localhost`, `::1`)
* Vérification optionnelle du certificat CA pour les autorités de certificats personnalisées

Le point de terminaison de télémétrie valide :

* Authentification du jeton client par rapport au condensé SHA-256 stocké
* Structure de la charge utile et types de champs
* Plages numériques (CPU et mémoire 0-100%, octets non négatifs)
* Fraîcheur des échantillons (rejette les échantillons avec des horodatages excessivement anciens ou futurs)

Les charges utiles invalides sont rejetées avec les codes de statut HTTP appropriés.

Le jeton client n'est pas inclus dans la charge utile JSON et n'est pas enregistré dans la sortie de l'agent.

## Contrôle d'accès à la télémétrie

Les requêtes d'historique de télémétrie et d'aperçu de flotte nécessitent la permission `clients.view`.

Les points de terminaison suivants nécessitent une authentification :

* `GET /api/telemetry/history/<client_id>?hours=1-168` - historique du client
* `GET /api/telemetry/overview` - résumé de la flotte

Les demandes non authentifiées ou non autorisées sont rejetées.

## Classification des données de télémétrie

La télémétrie contient uniquement les métriques de ressources système :

* Pourcentage d'utilisation du CPU
* Pourcentage d'utilisation de la mémoire et octets
* Compteurs d'octets réseau (cumulatif, pas de données de charge utile)

La télémétrie ne contient **pas** :

* Opérations de gestion des paquets
* Résultat de commande ou journaux
* Activité utilisateur
* Contenu des fichiers
* Données de paquets réseau
* Valeurs de configuration privées

Cette classification des données limite la télémétrie aux métriques d'utilisation des ressources appropriées pour la surveillance opérationnelle.

## Stockage et conservation des données

Les échantillons de télémétrie sont stockés dans la table `telemetry_samples` avec le schéma suivant :

```sql
CREATE TABLE telemetry_samples (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    client_id INTEGER NOT NULL,
    timestamp TEXT NOT NULL,
    cpu_percent REAL NOT NULL,
    memory_percent REAL NOT NULL,
    memory_total_bytes INTEGER NOT NULL,
    memory_available_bytes INTEGER NOT NULL,
    network_rx_bytes INTEGER,
    network_tx_bytes INTEGER,
    FOREIGN KEY (client_id) REFERENCES clients(id)
)
```

Les données antérieures à 7 jours sont automatiquement supprimées lors du traitement des nouvelles soumissions de télémétrie.

Les données de télémétrie sont soumises aux mêmes considérations de sauvegarde et de chiffrement que le reste de la base de données LUMS.

Les sauvegardes ne sont pas chiffrées par LUMS ; utilisez le chiffrement au niveau de l'hôte ou le chiffrement de sauvegarde séparé le cas échéant.

---

# Audit de Sécurité

L'audit de sécurité est effectué de manière progressive.

Chaque domaine d'audit est examiné par rapport à l'implémentation réelle, suivi de tests automatisés, de vérification isolée ou de vérification en production le cas échéant.

Domaines d'audit actuels :

| Audit | Domaine                                   | Statut                    |
| ----- | -------------------------------------- | ------------------------- |
| #01   | Clés étrangères SQLite                    | RÉUSSI                      |
| #02   | Configuration d'exécution SQLite           | RÉUSSI                      |
| #03   | Gestion des délais de mise à jour                | RÉUSSI                      |
| #04   | Limitation du taux de connexion                    | RÉUSSI                      |
| #05   | Validation des entrées de l'API                   | RÉUSSI                      |
| #06   | Révocation de session                     | RÉUSSI                      |
| #07   | Rotation des jetons clients                  | RÉUSSI                      |
| #08   | Gestion des adresses IP / Réseaux hors ligne | RÉUSSI                      |
| #09   | Récupération de job / Checkpointing           | RÉUSSI                      |
| #10   | Robustesse APT                         | RÉUSSI                      |
| #11   | Détection de redémarrage Arch                  | RÉUSSI                      |
| #12   | Tests unitaires / Validation des résultats de l'API     | RÉUSSI                    |
| #13   | Tests de simulation                       | RÉUSSI                      |
| #14   | Intégration continue                 | RÉUSSI                      |
| #15   | Journalisation applicative / d'audit            | RÉUSSI                      |
| #16   | Versioning / Releases                  | EXAMINÉ — OUVERT PAR CONCEPTION |
| #17   | Contrôle d'accès basé sur les rôles              | RÉUSSI                      |
| #18   | Révision de la documentation                   | EN COURS               |

L'audit #16 est intentionnellement différent des contrôles de sécurité techniques ci-dessus.

LUMS n'a actuellement pas de version stable officielle, pas d'étiquette de version et pas de version GitHub. C'est intentionnel car le projet reste en développement actif.

L'audit #18 reste ouvert jusqu'à ce que l'ensemble complet de la documentation ait été examiné et synchronisé avec l'implémentation actuelle.

# Audit de Sécurité #01

## Clés étrangères SQLite

L'application des clés étrangères SQLite est activée pour les connexions de base de données d'application.

L'application active explicitement :

`PRAGMA foreign_keys = ON`

Cela garantit que l'intégrité référentielle est appliquée pour les relations entre les enregistrements de base de données connexes.

L'audit a vérifié :
* intégrité des clés étrangères
* comportement du cycle de vie du client
* comportement de désactivation du client
* préservation des informations historiques des jobs
* préservation des informations d'audit

L'état du client est géré de manière conservatrice.

Le cas échéant, les clients sont désactivés plutôt que supprimés d'une manière qui détruirait les informations opérationnelles historiques.

**Statut : RÉUSSI**

---

# Audit de Sécurité #02

## Configuration d'exécution SQLite

La base de données SQLite de production a été examinée pour sa configuration d'exécution.

La configuration de production vérifiée est :

* `journal_mode` : `wal`
* `busy_timeout` : `5000`
* `synchronous` : `2`

L'application active explicitement :

`PRAGMA foreign_keys = ON`

La base de données de production utilise actuellement le mode WAL.

La configuration de la base de données a été documentée en fonction de l'état de production réellement vérifié plutôt que de la configuration de développement historique.

Le délai d'attente configuré réduit les défaillances immédiates de la base de données lorsqu'une autre transaction détient temporairement la base de données.

Le paramètre de clé étrangère au niveau de l'application garantit l'intégrité référentielle pour chaque connexion à la base de données.

L'audit comprenait la vérification en production de la configuration SQLite active.

**Statut : RÉUSSI**

---

# Audit de Sécurité #03

## Délai d'expiration de la mise à jour et gestion des processus

L'exécution de la mise à jour est protégée contre les processus du gestionnaire de paquets qui se bloqueraient indéfiniment.

Le flux d'exécution est :

Démarrer le processus
↓
Lire la sortie du processus
↓
Surveiller le délai d'expiration
↓
Délai atteint ?
↓
Terminer le processus
↓
Période de grâce
↓
Processus toujours en cours d'exécution ?
↓
Tuer le processus si nécessaire
↓
Terminer le job

L'implémentation utilise la gestion contrôlée des sous-processus afin que les processus silencieux ne puissent pas se bloquer indéfiniment en attente de sortie.

La gestion des délais d'expiration a été testée contre :

* les processus silencieux
* la terminaison normale du processus
* les conditions d'expiration du délai
* les processus résistants à la terminaison normale
* repli sur la suppression
* le comportement du délai d'expiration au niveau de l'intégration

Le mécanisme de délai d'expiration empêche une opération de gestion des paquets de rester indéfiniment dans un état actif.

Les erreurs et les conditions d'expiration du délai sont renvoyées en tant que résultats de job contrôlés et enregistrées dans l'état du job.

La version actuelle documentée de l'agent LUMS est :

`1.7.0`

**Statut : RÉUSSI**

---

# Audit de Sécurité #04

## Login Rate Limiting

Les tentatives de connexion administrative sont limitées en taux.

La politique d'escalade actuelle est :

* 5 failed attempts → 30 seconds
* 6 failed attempts → 60 seconds
* 7 failed attempts → 120 seconds
* 8 tentatives ou plus échouées → 300 secondes

L'état de limitation du taux est persisté dans SQLite.

Les défaillances de connexion simultanées utilisent le verrouillage transactionnel de la base de données avec :

`BEGIN IMMEDIATE`

Cela empêche les défaillances d'authentification simultanées de contourner l'état de limitation du taux prévu par des conditions de course.

Une authentification réussie efface l'état de défaillance applicable.

L'audit a couvert :

* comportement de limitation du taux isolé
* défaillances d'authentification simultanées
* annulation de la transaction
* gestion du verrouillage de la base de données
* comportement de réinitialisation de connexion réussie
* événements d'audit de limitation du taux
* comportement de connexion en production

Le limitateur de taux fournit donc un contrôle côté serveur contre les tentatives d'authentification répétées plutôt que de dépendre du comportement côté client.

**Statut : RÉUSSI**

---

# État d'audit après la partie 2

Les quatre premiers domaines d'audit de sécurité sont complets :

| Audit | Domaine                            | Statut |
| ----- | --------------------------------- | ------ |
| #01   | Clés étrangères SQLite             | PASS   |
| #02   | Configuration d'exécution SQLite   | PASS   |
| #03   | Délai d'expiration / Gestion des processus | PASS   |
| #04   | Limitation du taux de connexion    | PASS   |

Les domaines d'audit suivants sont documentés dans les sections suivantes :

* #05 Validation des entrées API
* #06 Révocation de session
* #07 Rotation du jeton client
* #08 Gestion des adresses IP / Réseaux hors ligne
* #09 Récupération des jobs / Points de contrôle
* #10 Robustesse APT
* #11 Détection du redémarrage Arch
* #12 Tests unitaires / Validation des résultats de l'API
* #13 Tests de simulation
* #14 Intégration continue
* #15 Journalisation applicative / d'audit
* #16 Versioning / Releases
* #17 Contrôle d'accès basé sur les rôles

L'audit #18 — Révision de la documentation — reste ouvert jusqu'à ce que l'ensemble complet de la documentation ait été examiné et synchronisé avec l'implémentation actuelle.

Examinez la documentation au regard de l'implémentation lorsque le code ou le comportement du déploiement change. Elle doit décrire le système réel, et non un état de développement antérieur. Traitez cette revue comme une tâche de maintenance continue, et non comme un état d'audit ponctuel.

# Audit de Sécurité #05

## Validation des entrées API

LUMS valide les entrées API sensibles à la sécurité du côté serveur.

Les valeurs fournies par le client ne sont pas automatiquement dignes de confiance simplement parce qu'elles proviennent de l'interface web authentifiée ou d'un client enregistré.

La validation est appliquée aux paramètres API pertinents, notamment :

* les identifiants des clients
* les noms de paquets
* les actions de jobs de mise à jour
* les listes de paquets
* les paramètres de recherche
* les paramètres de gestion des utilisateurs
* les opérations de jeton client
* les données de résultat de jobs

Les noms de paquets sont validés avant d'être transmis aux opérations de gestion des paquets.

L'API de job de mise à jour n'accepte que des actions explicitement prises en charge.

Les actions actuellement supportées liées aux paquets sont :

* `INSTALL_PACKAGE`
* `REMOVE_PACKAGE`
* `UPDATE_PACKAGE`
* `UPDATE_SYSTEM`

Les actions inattendues sont rejetées.

Les listes de paquets sont validées avant la création du job.

Pour `UPDATE_PACKAGE`, le paquet demandé doit également être présent dans les informations de mise à jour disponibles du client.

Les requêtes de base de données utilisent du SQL paramétré plutôt que de construire des déclarations SQL à partir d'entrées non fiables.

Cela empêche les valeurs contrôlées par l'utilisateur d'être interprétées comme de la syntaxe SQL.

L'audit incluait des tests d'entrée négative et des cas de test orientés vers l'injection SQL.

Les contrôles de validation ont également été vérifiés via la suite de tests automatisés.

**Statut : RÉUSSI**

---

# Audit de Sécurité #06

## Révocation de session

LUMS protège les sessions administratives authentifiées contre une utilisation continue après la déconnexion.

La gestion des sessions inclut :

* les sessions côté serveur authentifiées
* l'expiration de la session
* la régénération de la session
* l'invalidation de la déconnexion
* les vérifications d'authentification côté serveur
* la validation des rôles côté serveur

La déconnexion invalide la session authentifiée active.

Les points de terminaison d'API protégés nécessitent une session authentifiée et ne reposent pas sur l'état côté client pour déterminer si l'utilisateur reste authentifié.

L'état de la session est donc évalué par le serveur pour les opérations protégées.

Les requêtes de navigateur changeant d'état nécessitent également une protection CSRF.

L'audit a vérifié que :

* l'accès authentifié fonctionne normalement
* les points de terminaison protégés rejettent les requêtes non authentifiées
* la déconnexion invalide la session active
* une session précédemment authentifiée ne peut pas continuer à utiliser les fonctionnalités protégées après la révocation
* les informations de rôle sont évaluées côté serveur

**Statut : RÉUSSI**

---

# Audit de Sécurité #07

## Rotation du jeton client

Chaque client LUMS géré utilise un jeton d'authentification individuel.

Les jetons des clients ne sont pas stockés en tant que valeurs en clair.

Au lieu de cela, LUMS stocke le digest hexadécimal SHA-256 du jeton client.

Le modèle d'authentification est :

`Authorization: Bearer <CLIENT_TOKEN>`

Le serveur hache le jeton fourni et compare le digest résultant avec le digest du jeton client enregistré.

Les administrateurs autorisés peuvent faire tourner le jeton d'un client.

La rotation du jeton effectue les opérations suivantes :

1. Générer un jeton de remplacement.
2. Calculer son digest SHA-256.
3. Remplacer le digest du jeton client stocké.
4. Invalider le jeton précédent.
5. Enregistrer l'action administrative dans le journal d'audit.
6. Présenter le jeton de remplacement à l'administrateur.

Le jeton précédent ne peut pas s'authentifier après la rotation.

Les valeurs de jeton en clair ne sont pas écrites dans les journaux d'audit.

L'audit a vérifié :

* l'authentification réussie du jeton
* token digest storage
* token rotation
* invalidation of the previous token
* authentication with the replacement token
* authorization requirements for token rotation
* audit logging
* protection against unauthorized rotation

La rotation du jeton client est réservée aux administrateurs.

Les opérateurs et visionneuses ne peuvent pas effectuer la rotation des jetons client.

**Status: PASS**

---

# Audit de Sécurité #08

## Gestion des adresses IP et réseaux hors ligne

LUMS n'utilise pas l'adresse IP source d'un client comme seule preuve d'identité du client.

L'authentification du client est basée sur le jeton client enregistré.

Cette conception est intentionnelle car les clients gérés peuvent fonctionner dans des environnements où leur adresse réseau change.

Les scénarios de déploiement supportés incluent :

* réseaux de laboratoires privés
* réseaux basés sur NAT
* infrastructure isolée
* clients adressés dynamiquement
* environnements hors ligne
* réseaux internes contrôlés

Le serveur sépare donc :

**Localisation réseau**

de :

**Identité du client**

Un jeton client valide identifie le client enregistré.

L'adresse réseau du client peut toujours être enregistrée à des fins opérationnelles et d'audit, mais elle n'est pas traitée comme une credential d'authentification.

L'implémentation évite également les hypothèses selon lesquelles un client doit être accessible à partir d'une adresse fixe.

Ceci est particulièrement important pour les environnements de laboratoires et l'infrastructure où la topologie réseau peut changer sans changer l'identité logique du système géré.

L'audit a vérifié l'authentification du client sans s'appuyer sur une adresse IP source fixe.

**Statut : PASS**

---

# État d'audit après la partie 3

Les domaines d'audit de sécurité suivants sont complets :

| Audit | Domaine                            | Statut |
| ----- | -------------------------------------- | ------ |
| #01   | Clés étrangères SQLite             | PASS   |
| #02   | Configuration d'exécution SQLite   | PASS   |
| #03   | Délai d'expiration / Gestion des processus | PASS   |
| #04   | Limitation du taux de connexion    | PASS   |
| #05   | Validation des entrées API         | PASS   |
| #06   | Révocation de session              | PASS   |
| #07   | Rotation du jeton client           | PASS   |
| #08   | Gestion des adresses IP / Réseaux hors ligne | PASS   |

La section suivante couvre :

* #09 Récupération des jobs / Points de contrôle
* #10 Robustesse APT
* #11 Détection du redémarrage Arch
* #12 Tests unitaires / Validation des résultats de l'API

# Audit de Sécurité #09

## Récupération des jobs et points de contrôle

Les jobs de mise à jour LUMS sont conçus pour se rétablir en toute sécurité après une exécution interrompue.

Les jobs de mise à jour conservent l'état persistant dans la base de données SQLite.

Les opérations de paquets individuels sont suivies séparément de l'état du job global.

Cela permet à l'agent de déterminer quelles opérations de paquets ont déjà été complétées avec succès avant qu'un job interrompu ne soit repris.

Lors de la récupération, les opérations de paquets complétées avec succès ne sont pas exécutées à nouveau.

La logique de récupération suit donc le principe :

`État persistant du job → Déterminer le travail complété → Ignorer les éléments complétés → Continuer le travail restant`

Cela réduit le risque d'opérations de paquets répétées inutilement après :

* interruption de l'agent
* arrêt du processus
* redémarrage du système
* défaillance temporaire de la communication
* redémarrage du conteneur
* autres interruptions d'exécution

L'audit a vérifié le comportement de récupération et de point de contrôle des jobs interrompus.

La récupération a été testée avec des jobs contenant plusieurs opérations de paquets et avec des articles de paquets précédemment réussis.

L'audit a confirmé que le travail complété est préservé et que le travail restant peut continuer sans répéter inutilement les opérations réussies.

**Statut : PASS**

---

# Audit de Sécurité #10

## Robustesse APT

Les opérations de paquets basées sur Debian sont exécutées via la couche de gestion de paquets LUMS.

Les opérations de mise à jour liées à APT ont été examinées pour détecter de manière fiable l'état du gestionnaire de paquets et les résultats des mises à jour.

L'implémentation tient compte des cas où les commandes de gestion de paquets peuvent revenir avec succès tout en nécessitant une interprétation supplémentaire de leur sortie ou de l'état du système résultant.

La détection des mises à jour APT a été durcie pour éviter de dépendre d'une condition de sortie simpliste unique.

L'audit incluait des tests de :

* les opérations normales d'APT
* les mises à jour de paquets disponibles
* l'installation de paquets
* la suppression de paquets
* l'exécution du job de mise à jour
* la gestion des résultats d'APT
* le comportement de détection des mises à jour

Le durcissement correspondant a été committé en tant que :

`c76f331 security: harden apt update detection`

L'objectif est de s'assurer que LUMS ne signale pas incorrectement l'état de la gestion des paquets en se basant uniquement sur une sortie de commande incomplète ou ambiguë.

**Statut : RÉUSSI**

---

# Audit de Sécurité #11

## Détection du redémarrage Arch Linux

Les opérations de paquets Arch Linux peuvent entraîner un état système où un redémarrage est requis ou recommandé.

LUMS évalue donc l'état système résultant après les opérations de gestion de paquets pertinentes.

L'agent distingue la terminaison normale de l'opération de paquets des situations où un redémarrage est requis.

L'état de redémarrage est rapporté au serveur LUMS dans les résultats du job.

Cela permet à l'interface de gestion de distinguer entre :

* opération de paquets réussie
* opération réussie avec exigence de redémarrage
* opération échouée

L'audit a vérifié la détection du redémarrage Arch Linux en utilisant le chemin d'exécution réel de la gestion des paquets.

L'implémentation a été testée contre les conditions de redémarrage requis et les conditions de terminaison normale.

**Statut : RÉUSSI**

---

# Audit de Sécurité #12

## Tests unitaires et validation des résultats de l'API

Le comportement sensible à la sécurité est couvert par des tests automatisés.

La suite de tests couvre l'authentification, l'autorisation, la validation de l'API, les jobs de mise à jour, la gestion des paquets, l'authentification des clients et la gestion des résultats.

Le chemin des résultats agent-à-serveur a été spécifiquement examiné pour s'assurer que les résultats des jobs ne peuvent pas modifier arbitrairement l'état non lié côté serveur.

Le traitement des résultats valide les informations soumises avant d'appliquer les changements d'état au job de mise à jour correspondant.

La validation couvre les champs de résultats pertinents et les relations de jobs attendues.

Cela empêche un client authentifié de sélectionner librement des jobs non liés ou d'injecter un état arbitraire dans la base de données des jobs de mise à jour.

La suite de tests de sécurité couvre également les cas négatifs et non autorisés.

Exécutez la suite de tests automatisée complète à partir de la racine du dépôt avec
`./.venv-test/bin/pytest -q`. Le nombre de tests change au fil du temps ; utilisez le
résultat de l'exécution actuelle plutôt qu'un nombre fixe dans ce document.

Les contrôles de sécurité pertinents ont été en outre vérifiés via des exécutions de tests ciblées lors de l'audit.

**Statut : RÉUSSI**

---

# Statut d'audit après la partie 4

Les domaines d'audit de sécurité suivants sont terminés :

| Audit | Area                                   | Status |
| ----- | -------------------------------------- | ------ |
| #01   | SQLite Foreign Keys                    | PASS   |
| #02   | SQLite Runtime Configuration           | PASS   |
| #03   | Update Timeout / Process Handling      | PASS   |
| #04   | Login Rate Limiting                    | PASS   |
| #05   | API Input Validation                   | PASS   |
| #06   | Session Revocation                     | PASS   |
| #07   | Client Token Rotation                  | PASS   |
| #08   | IP Address Handling / Offline Networks | PASS   |
| #09   | Job Recovery / Checkpointing           | PASS   |
| #10   | APT Robustness                         | PASS   |
| #11   | Arch Reboot Detection                  | PASS   |
| #12   | Tests unitaires / Validation des résultats de l'API     | RÉUSSI   |

La section suivante couvre :

* #13 Tests de simulation
* #14 Intégration continue
* #15 Enregistrement applicatif / d'audit
* #16 Versioning / Releases

# Audit de Sécurité #13

## Simulation Tests

LUMS fournit un mécanisme de simulation pour tester les flux de gestion des mises à jour sans effectuer l'opération de gestion des paquets correspondante sur le système géré.

La simulation est implémentée au niveau de la couche Agent.

Lorsque la simulation est activée, les opérations de gestion des paquets sont représentées et traitées sans appliquer le changement de paquets demandé au système d'exploitation.

Cela permet de tester le comportement des jobs de mise à jour sans modifier intentionnellement le système géré.

Les tests de simulation couvrent les chemins de gestion des mises à jour pertinents, notamment :

* installation de paquets
* suppression de paquets
* mises à jour de paquets
* mises à jour système
* exécution de jobs
* signalisation des résultats
* réussite complète
* gestion des défaillances

Le mécanisme de simulation a été utilisé lors de l'audit de sécurité pour vérifier la création de jobs, l'exécution de l'agent, le traitement des résultats et les transitions d'état côté serveur indépendamment des modifications réelles de paquets.

Le mode simulation est un mécanisme de test et ne remplace pas les contrôles d'autorisation des opérations de mise à jour normales.

**Statut : RÉUSSI**

---

# Audit de Sécurité #14

## Intégration continue

LUMS utilise des tests automatisés pour détecter les régressions de sécurité et fonctionnelles avant que les changements ne soient considérés comme complets.

Le processus IC exécute la suite de tests automatisés sur le projet.

L'environnement de test vérifie l'application et les fonctionnalités sensibles à la sécurité indépendamment du conteneur de production.

Le processus IC inclut la validation de :

* l'authentification
* l'autorisation
* le RBAC
* le comportement de l'API
* la gestion des jobs de mise à jour
* le comportement de la gestion des paquets
* l'authentification du client
* la validation des résultats des jobs
* la gestion des erreurs sensibles à la sécurité

L'audit IC a été examiné après les changements de durcissement de sécurité.

La suite de tests finale vérifiée s'est déroulée avec succès.

Le nombre de tests change à mesure que le projet évolue. L'IC fournit une barrière de régression automatisée pour les changements d'application sensibles à la sécurité.

**Statut : RÉUSSI**

---

# Audit de Sécurité #15

## Enregistrement d'application et d'audit

LUMS enregistre les événements administratifs et opérationnels sensibles à la sécurité via l'enregistrement d'audit au niveau de l'application.

L'enregistrement d'audit est conçu pour fournir un historique opérationnel sans stocker les credentials sensibles.

Les actions sensibles à la sécurité pertinentes incluent des événements tels que :

* les événements de sécurité liés à l'authentification
* les actions administratives
* la gestion des clients
* les opérations de jetons clients
* la création de jobs de mise à jour
* l'exécution de jobs de mise à jour
* les défaillances liées à la sécurité

Le matériel credential sensible est exclu des enregistrements d'audit.

En particulier :

* les mots de passe ne sont pas enregistrés
* les jetons clients en texte brut ne sont pas enregistrés
* les valeurs secrètes ne sont pas intentionnellement écrites dans les enregistrements d'audit

Les enregistrements d'audit sont associés au contexte administratif ou opérationnel pertinent le cas échéant.

L'implémentation de l'enregistrement d'audit a été examinée pour :

* la couverture des événements sensibles à la sécurité
* l'exclusion des credentials
* la traçabilité administrative
* la gestion des défaillances
* la persistance des informations d'audit pertinentes

Le système d'enregistrement est destiné à soutenir à la fois le dépannage opérationnel et l'investigation de sécurité.

**Statut : RÉUSSI**

---

# Audit de Sécurité #16

## Versioning et gestion des versions

Le versioning et la gestion des versions ont été examinés dans le cadre de l'audit de sécurité.

LUMS est actuellement en développement actif et n'a pas encore de version stable officielle.

L'état du dépôt actuel a donc intentionnellement :

* pas de version stable officielle
* pas d'étiquette de version
* pas de Release GitHub

Le versionnement et la gestion des releases font partie de la revue de sécurité, car les opérateurs doivent pouvoir identifier précisément le code et les artefacts qu'ils déploient. La disponibilité des releases et les versions des composants évoluent indépendamment de ce guide. Consultez les tags actuels et la [page Releases](https://github.com/NovaForgeCtrl/LUMS/releases) du dépôt, ainsi que les métadonnées de version de la révision exacte du code source à déployer. Ce document n'est pas un catalogue des releases en temps réel.

Les versions actuelles des composants incluent :

* Agent LUMS : `1.7.0`
* Moniteur LUMS : `1.2.1`

Il n'y a actuellement pas de numéro de version formelle unique représentant l'application LUMS complète.

Ceci est une décision d'état du projet intentionnelle plutôt qu'une omission accidentelle.

Le processus de release prévu est :

1. Terminer le travail d'implémentation.
2. Terminer l'examen de sécurité.
3. Examiner et synchroniser la documentation.
4. Terminer la suite de tests automatisés complète.
5. Vérifier l'IC.
6. Définir la version de release.
7. Créer l'étiquette Git correspondante.
8. Publier la Release GitHub.
9. Préserver la release comme ligne de base documentée.

Aucune release officielle n'est créée simplement parce que l'audit de sécurité atteint un numéro d'audit particulier.

La création de la release n'aura lieu qu'après l'achèvement de tous les travaux d'implémentation et de documentation restants.

**Statut : EXAMINÉ — OUVERT PAR CONCEPTION**

---

# État d'audit après la partie 5

Les domaines d'audit de sécurité suivants sont complets :

| Audit | Domaine                            | Statut                        |
| ----- | -------------------------------------- | ------------------------- |
| #01   | Clés étrangères SQLite             | RÉUSSI                    |
| #02   | Configuration d'exécution SQLite   | RÉUSSI                    |
| #03   | Délai d'expiration / Gestion des processus | RÉUSSI              |
| #04   | Limitation du taux de connexion    | RÉUSSI                    |
| #05   | Validation des entrées API         | RÉUSSI                    |
| #06   | Révocation de session              | RÉUSSI                    |
| #07   | Rotation du jeton client           | RÉUSSI                    |
| #08   | Gestion des adresses IP / Réseaux hors ligne | RÉUSSI              |
| #09   | Récupération des jobs / Points de contrôle | RÉUSSI                    |
| #10   | Robustesse APT                     | RÉUSSI                    |
| #11   | Détection du redémarrage Arch      | RÉUSSI                    |
| #12   | Tests unitaires / Validation des résultats de l'API | RÉUSSI    |
| #13   | Tests de simulation                | RÉUSSI                    |
| #14   | Intégration continue               | RÉUSSI                    |
| #15   | Journalisation applicative / d'audit | RÉUSSI                    |
| #16   | Versioning / Releases              | EXAMINÉ — OUVERT PAR CONCEPTION |

Le domaine technique numéroté d'audit restant est :

* #17 Contrôle d'accès basé sur les rôles

La revue de la documentation est suivie séparément en tant que :

* #18 Révision de la documentation — EN COURS

La revue de la documentation est un processus continu, mené indépendamment de tout état d'audit numéroté.

# Audit de Sécurité #17

## Contrôle d'accès basé sur les rôles

LUMS combine des modèles de rôles avec les permissions attribuées individuellement. Les modèles supportés sont `administrateur`, `opérateur`, et `spectateur`; choisir un modèle sélectionne ses permissions par défaut, qu'un administrateur peut personnaliser pour chaque compte.

Le rôle reste métadonnées du compte. Les routes protégées autorisent contre l'ensemble des permissions stockées côté serveur du compte, et non l'étiquette de rôle. L'interface masque les fonctions indisponibles pour l'utilisabilité, tandis que le serveur reste la limite de sécurité.

---

## Modèle de permission RBAC

| Permission        | Accès accordé |
| ----------------- | -------------- |
| `clients.view`    | Voir les clients et les informations système |
| `software.view`   | Voir les logiciels installés |
| `updates.view`    | Voir les mises à jour disponibles, les jobs et l'historique |
| `packages.search` | Rechercher dans les dépôts de paquets |
| `jobs.manage`     | Créer des opérations de paquets et des jobs de mise à jour |
| `clients.manage`  | Enregistrer/supprimer les clients et rotation des jetons clients |
| `users.manage`    | Créer des utilisateurs et gérer les rôles et les permissions |

Les modèles de rôles par défaut sont :

| Modèle        | Permissions par défaut |
| --------------- | ------------------- |
| `administrateur` | Toutes les permissions |
| `opérateur`      | Visibilité du client/logiciel/mise à jour, recherche de paquets et gestion des jobs |
| `visionneuse`    | Visibilité du client et visibilité des logiciels installés |

Les permissions liées aux clients nécessitent `clients.view`. `jobs.manage` nécessite également
`updates.view`. L'interface utilisateur charge les permissions du compte authentifié et
omet les contrôles que l'utilisateur ne peut pas utiliser ; les vérifications côté serveur appliquent indépendamment
les mêmes allocations.

---

## Application de l'autorisation

Les opérations protégées utilisent l'authentification côté serveur et les vérifications des permissions.

Le modèle d'autorisation suit le principe :

`Authentifier → Charger les permissions de l'utilisateur → Autoriser l'opération → Exécuter`

L'authentification seule ne suffit pas pour accéder aux opérations privilégiées.

Les opérations qui modifient l'état nécessitent en outre la protection CSRF le cas échéant.

Les exemples d'opérations administratives protégées incluent :

* création de job de mise à jour
* installation de paquets
* suppression de paquets
* mises à jour de paquets
* mises à jour du système
* opérations de gestion des paquets
* création de clients
* désactivation de clients
* rotation des jetons clients
* création d'utilisateurs
* fonctions de gestion des utilisateurs

Les points de terminaison protégés définissent explicitement la permission requise pour
l'opération correspondante.

Une permission manquante est rejetée par le serveur même si l'utilisateur construit manuellement
la demande HTTP correspondante.

Cela empêche de contourner le modèle RBAC en appelant directement un point de terminaison API qui est masqué dans l'interface web.

---

## Restrictions du spectateur

Le modèle Spectateur est intentionnellement restreint par son ensemble de permissions par défaut.

Pour les comptes sans les allocations correspondantes, l'interface client n'expose pas :

* Mises à jour
* Jobs de mise à jour
* Historique des mises à jour
* Gestion des paquets
* Maintenance du système

Le serveur empêche en outre les comptes sans les allocations correspondantes
d'effectuer des opérations protégées.

L'interface JavaScript ne charge pas les données de gestion des mises à jour sans
`updates.view`.

Cela réduit l'exposition inutile des informations opérationnelles tout en maintenant l'autorisation côté serveur comme contrôle de sécurité réel.

Les logiciels installés restent disponibles pour les comptes de spectateur en tant que fonction d'information en lecture seule.

---

## Gestion des utilisateurs administratifs

La gestion des utilisateurs nécessite la permission `users.manage`.

Les utilisateurs avec cette permission peuvent créer des comptes sans permissions, puis
attribuer des allocations individuelles ou appliquer un modèle de rôle dans l'éditeur de permissions.
Les modèles de rôles ont des descriptions expliquant leurs allocations par défaut.

Les gestionnaires d'utilisateurs autorisés peuvent enregistrer une note interne par compte. Les notes sont
limitées à 2 000 caractères, ne sont pas incluses dans les détails du journal d'audit et
ne sont pas visibles au propriétaire du compte.

La création d'utilisateur inclut :

* validation du nom d'utilisateur
* validation du rôle
* validation du mot de passe
* Hachage du mot de passe Argon2
* détection d'utilisateur en doublon
* enregistrement d'audit
* protection CSRF
* autorisation côté serveur

Les points de terminaison de gestion des utilisateurs ne sont pas accessibles sans `users.manage`.

Le serveur rejette les permissions inconnues et les combinaisons de dépendances invalides.

Au moins un compte actif doit conserver `users.manage` ; les changements qui supprimeraient le dernier gestionnaire d'utilisateurs sont rejetés.

Les mots de passe ne sont jamais stockés en texte clair.

---

## Migration de base de données RBAC

Les informations du modèle de rôle restent dans l'enregistrement de la base de données utilisateur. Les
allocations individuelles sont stockées dans la table `user_permissions` avec une clé étrangère vers le
compte utilisateur. La migration `003-user-permissions` crée cette table et remplit
les comptes existants à partir de leur modèle de rôle actuel, préservant leur accès
lors de la transition. La migration `004-user-admin-notes` ajoute le champ privé
`users.admin_note` ; les comptes existants reçoivent une note vide. La migration
`005-backup-permission` accorde `backups.manage` aux comptes Administrator existants.

La création de sauvegarde de base de données nécessite `backups.manage` ; le modèle
Administrator inclut cette permission par défaut. Le serveur écrit les sauvegardes
SQLite en ligne uniquement dans le `LUMS_BACKUP_DIR` configuré par le serveur ;
il n'accepte pas les chemins du système de fichiers du navigateur. Les fichiers de
sauvegarde sont créés avec des permissions réservées au propriétaire et sont
vérifiés pour l'intégrité avant publication.

---

## Test de sécurité RBAC

Le comportement RBAC est couvert par des tests automatisés.

Les tests incluent :

* autorisation de l'administrateur
* autorisation de l'opérateur
* restrictions du spectateur
* accès API protégé
* opérations non autorisées
* restrictions de gestion des clients
* restrictions des jobs de mise à jour
* restrictions de gestion des utilisateurs
* visibilité de la page client
* comportement de l'interface spécifique aux permissions

Les tests RBAC couvrent les paramètres par défaut des modèles de rôles, les permissions personnalisées, les
dépendances des permissions et l'autorisation côté serveur. La vérification en production devrait
inclure les comptes avec des permissions personnalisées ainsi que les modèles par défaut
Administrateur, Opérateur et Spectateur.

---

## Résultat de sécurité RBAC

L'implémentation RBAC fournit une autorisation en couches :

1. L'authentification établit l'identité de l'utilisateur.
2. Le serveur charge les permissions de l'utilisateur.
3. Les routes protégées appliquent la permission requise.
4. La protection CSRF s'applique aux changements d'état du navigateur pertinents.
5. L'interface web masque les fonctionnalités non disponibles.
6. Les tests automatisés vérifient les limites d'autorisation.

L'interface ne fournit donc pas elle-même le mécanisme d'autorisation.

Le serveur reste la limite de sécurité faisant autorité.

**Statut : RÉUSSI**

# Audit de Sécurité #18

## Révision de la documentation

La documentation de sécurité est examinée par rapport au système LUMS actuellement implémenté.

L'objectif de cet examen est de s'assurer que la documentation de sécurité décrit l'implémentation réelle plutôt qu'un état de développement antérieur.

L'examen couvre :

* l'authentification
* l'autorisation
* le RBAC
* l'authentification des clients
* la gestion des jetons
* la gestion des sessions
* la protection CSRF
* la limitation du taux
* la configuration SQLite
* l'exécution des mises à jour
* la récupération des jobs
* la gestion des paquets
* le durcissement du conteneur
* l'exposition réseau
* la gestion des secrets
* la sécurité des dépendances et de la construction
* les permissions du système de fichiers
* la journalisation applicative et d'audit
* le versioning et la gestion des versions
* les tests de sécurité automatisés

La documentation doit distinguer entre :

* les contrôles implémentés
* le comportement de production vérifié
* les améliorations prévues
* les décisions de projet intentionnellement ouvertes

Les détails d'implémentation historiques ne doivent pas être présentés comme la configuration de production actuelle.

En particulier, la documentation reflète la configuration de production SQLite actuelle plutôt que la configuration WAL actuelle.

Le runtime de production actuel est documenté comme :
* authentification des clients
* gestion des jetons
* gestion des sessions
* protection CSRF
* limitation du taux
* configuration SQLite
* exécution des mises à jour
* récupération de job
* gestion des paquets
* durcissement du conteneur
* exposition réseau
* gestion des secrets
* sécurité des dépendances et de la construction
* permissions du système de fichiers
* journalisation applicative et d'audit
* versionnement et gestion des releases
* tests de sécurité automatisés

La documentation doit distinguer entre :

* contrôles implémentés
* comportement de production vérifié
* améliorations prévues
* décisions de projet intentionnellement ouvertes

Les détails d'implémentation historiques ne doivent pas être présentés comme une configuration de production actuelle.

En particulier, la documentation reflète la configuration SQLite de production actuellement implémentée.

L'exécution de production actuelle est documentée comme :

* `journal_mode = wal`
* `busy_timeout = 5000`
* `synchronous = 2`
* `PRAGMA foreign_keys = ON` au niveau de l'application

Le comportement actuel de Viewer RBAC est également documenté selon l'interface de production implémentée.

Les utilisateurs Viewer ont accès à :

* informations sur les clients
* logiciels installés

Les utilisateurs Viewer n'ont pas accès à :

* Mises à jour
* Jobs de mise à jour
* Historique des mises à jour
* Gestion des paquets
* Maintenance du système

La révision de la documentation supprime également ou remplace les références obsolètes aux nombres de tests antérieurs, aux états de migration, aux configurations de déploiement et au comportement réservé au développement.

**Statut : EN COURS**

Réexaminez la documentation lorsque le code ou le comportement du déploiement change. Supprimez ou remplacez alors les références obsolètes aux nombres de tests antérieurs, aux états de migration, aux configurations de déploiement et au comportement réservé au développement.

---

# Durcissement de sécurité supplémentaire

L'audit de sécurité numéroté couvre les contrôles de sécurité applicatifs principaux.

Un durcissement supplémentaire a été effectué après la séquence d'audit originale et fait partie de la ligne de base de sécurité actuelle.

Ces contrôles sont documentés ici car ils représentent des propriétés de sécurité importantes du déploiement actuel.

---

## Durcissement du conteneur

Le conteneur LUMS de production s'exécute avec une configuration Docker durcie.

Le conteneur de production utilise :

* utilisateur d'application non-root
* système de fichiers racine en lecture seule
* capacités Linux réduites
* `pas-de-nouveaux-privileges`
* systèmes de fichiers temporaires restreints
* montage des secrets en lecture seule
* volume de données d'application persistantes dédié
* politique de redémarrage
* publication du port d'application en loopback uniquement

Le système de fichiers racine de l'application n'est donc pas accessible en écriture pendant l'exploitation normale.

Les emplacements accessibles en écriture sont explicitement limités aux emplacements requis par l'application.

Le conteneur de production a été inspecté indépendamment pour vérifier la configuration d'exécution effective.

Le runtime durci a également été testé en vérifiant que :

* les écritures du système de fichiers d'application échouent
* `/tmp` reste disponible où nécessaire
* `/var/lib/lums` reste accessible en écriture
* le fichier de secret reste en lecture seule
* l'application reste opérationnelle

---

## Exposition réseau

Le port d'application LUMS n'est pas directement exposé au LAN.

Le port d'application Docker est lié à l'interface loopback :

`127.0.0.1:5050`

L'accès externe est fourni via Nginx.

L'hôte de production expose les services réseau prévus via le pare-feu et le proxy inverse.

Le déploiement a été vérifié pour empêcher l'accès à distance direct au port d'application Docker interne.

Le pare-feu utilise un modèle par défaut-refuser pour le trafic entrant et routé.

Les services externes prévus et accessibles sont :

* SSH
* HTTP
* HTTPS

Les demandes HTTP sont redirigées vers HTTPS par le serveur web.

Le site Nginx par défaut a été supprimé afin que le contenu par défaut non lié ne soit pas exposé.

---

## Sécurité du transport

L'accès web administratif est fourni via HTTPS.

HTTP est redirigé vers HTTPS.

Le point de terminaison TLS est géré par Nginx plutôt que directement par l'application Flask/Gunicorn.

Cela sépare la sécurité du transport et la prestation d'application.

Le port d'application Gunicorn interne n'est donc pas destiné à être un point de terminaison HTTP public.

Le déploiement actuel est destiné à une infrastructure interne contrôlée.

Un déploiement futur avec exposition directe à l'Internet public nécessiterait un examen de sécurité supplémentaire.

---

## Secrets et configuration

Les secrets de production ne sont pas stockés dans l'arborescence source de l'application.

La clé secrète LUMS est fournie via un fichier secret protégé.

Le conteneur de production reçoit le secret via :

`/run/secrets/lums_secret`

Le fichier secret est monté en lecture seule.

L'application lit le secret via le mécanisme du fichier secret configuré.

La gestion du dépôt et du contexte de construction Docker a été examinée pour prévenir l'inclusion accidentelle de :

* fichiers de base de données
* fichiers de sauvegarde
* fichiers secrets
* clés privées
* certificats
* journaux de runtime
* artefacts de sauvegarde locaux

Le dépôt ignore également les modèles de sauvegarde temporaire courants utilisés pendant le développement.

---

## Sécurité des dépendances et de la construction

L'image Docker de production utilise un condensé de l'image de base Python épinglé.

Les dépendances de runtime de production sont explicitement épinglées en version.

L'ensemble de dépendances actuel de production incluant :

* Flask `3.1.3`
* argon2-cffi `25.1.0`
* Gunicorn `23.0.0`

Le contexte de construction Docker est restreint via `.dockerignore`.

Les constructions de production répétées ont été comparées lors de l'audit.

Les métadonnées de dépendance et de paquets pertinentes sont restées cohérentes entre les constructions répétées, à l'exception des différences de bytecode Python générées attendues.

Cela fournit une base reproductible pour l'image de production tout en gardant le contexte de construction limité.

---

## Permissions du système de fichiers et du runtime

L'application de production s'exécute en tant qu'utilisateur dédié `lums` plutôt que root.

Les données persistantes de l'application sont stockées dans le volume de données LUMS dédié.

Le système de fichiers racine de l'application est en lecture seule.

L'accès en écriture au runtime est restreint aux emplacements explicitement requis.

Le runtime de production a été vérifié pour rejeter les écritures non autorisées au système de fichiers de l'application.

Cela réduit l'impact de la modification de fichier accidentelle ou malveillante à l'intérieur du conteneur d'application.

---

# Conclusion de l'audit de sécurité

L'implémentation actuelle de LUMS a fait l'objet d'un examen de sécurité approfondie couvrant :

* l'authentification
* l'autorisation
* le RBAC
* la sécurité des sessions
* la protection CSRF
* la limitation du taux de connexion
* la sécurité des jetons clients
* la validation des API
* la résistance à l'injection SQL
* l'intégrité de SQLite
* l'exécution des mises à jour
* la gestion des timeouts
* la récupération des jobs
* la robustesse de la gestion des paquets
* la validation des résultats
* la simulation
* l'intégration continue
* la journalisation d'audit
* le durcissement des conteneurs
* l'exposition réseau
* la sécurité du transport
* la gestion des secrets
* les permissions du système de fichiers
* la sécurité des dépendances et de la construction

Les résultats d'audit numérotés sont :

| Audit | Domaine                                   | Statut                    |
| ----- | -------------------------------------- | ------------------------- |
| #01   | Clés étrangères SQLite                    | RÉUSSI                      |
| #02   | Configuration d'exécution SQLite           | RÉUSSI                      |
| #03   | Délai de mise à jour / Gestion des processus      | RÉUSSI                      |
| #04   | Limitation du taux de connexion                    | RÉUSSI                      |
| #05   | Validation des entrées de l'API                   | RÉUSSI                      |
| #06   | Révocation de session                     | RÉUSSI                      |
| #07   | Rotation des jetons clients                  | RÉUSSI                      |
| #08   | Gestion des adresses IP / Réseaux hors ligne | RÉUSSI                      |
| #09   | Récupération de job / Checkpointing           | RÉUSSI                      |
| #10   | Robustesse APT                         | RÉUSSI                      |
| #11   | Détection de redémarrage Arch                  | RÉUSSI                      |
| #12   | Tests unitaires / Validation des résultats de l'API     | RÉUSSI                    |
| #13   | Tests de simulation                       | RÉUSSI                      |
| #14   | Intégration continue                 | RÉUSSI                      |
| #15   | Journalisation applicative / d'audit            | RÉUSSI                      |
| #16   | Versioning / Releases                  | EXAMINÉ — OUVERT PAR CONCEPTION |
| #17   | Contrôle d'accès basé sur les rôles              | RÉUSSI                      |
| #18   | Révision de la documentation                   | EN COURS               |

Les contrôles de sécurité technique examinés dans les audits #01–#15 et #17 ont réussi.

L'audit #16 reste intentionnellement ouvert car LUMS n'a pas encore atteint sa première release officielle stable.

L'audit #18 reste ouvert jusqu'à ce que l'ensemble complet de la documentation du projet ait été examiné et synchronisé avec l'état final d'implémentation.
La disponibilité des releases et des tags peut évoluer ; consultez les [releases](https://github.com/NovaForgeCtrl/LUMS/releases) et les [tags](https://github.com/NovaForgeCtrl/LUMS/tags) actuels du dépôt.

Aucun résultat d'audit de sécurité ne doit être interprété comme une garantie que LUMS est exempt de vulnérabilités.

La sécurité est un processus continu.

Les modifications apportées à l'application, à l'agent, aux dépendances, à la configuration du conteneur, à l'exposition réseau, au modèle d'authentification ou à l'architecture de déploiement doivent déclencher un autre examen de sécurité des contrôles affectés.

---

# Ligne de base de sécurité

La ligne de base de sécurité actuelle est basée sur l'implémentation vérifiée et l'état de déploiement de production.

La ligne de base comprend :

* authentification côté serveur
* RBAC côté serveur
* hachage de mot de passe Argon2
* condensés SHA-256 des jetons clients
* protection CSRF
* limitation du taux de connexion
* SQL paramétré
* entrée API validée
* exécution contrôlée du gestionnaire de paquets
* récupération des jobs de mise à jour
* journalisation d'audit
* exécution Docker durcie
* HTTPS via Nginx
* exposition du port applicatif limitée au loopback
* restrictions du pare-feu
* secrets de production protégés
* dépendances de production épinglées
* permissions du système de fichiers restreintes
* tests de sécurité automatisés

Les modifications futures devraient préserver ces propriétés, sauf si un changement architectural délibéré les remplace par un contrôle équivalent ou plus fort.

---

# Maintenance de sécurité

Les contrôles de sécurité doivent être revalidés lorsque des changements importants sont introduits.

Les exemples incluent :

* changements d'authentification
* nouveaux rôles utilisateur
* nouveaux points de terminaison API
* changements de gestion des paquets
* changements d'exécution de l'agent
* migrations de base de données
* mises à jour des dépendances
* changements de Dockerfile
* changements du runtime du conteneur
* changements du proxy inverse
* changements du pare-feu
* changements de gestion des secrets
* préparation de la release

Les tests de sécurité doivent être effectués avant de publier une release officielle.

La documentation de sécurité doit être mise à jour chaque fois que la ligne de base de sécurité vérifiée change.

---

# Préparation de la mise en œuvre

La première release officielle LUMS ne sera créée qu'après :

1. la fin du travail d'implémentation
2. la fin de l'examen de sécurité
3. la fin de l'examen de la documentation
4. la réussite complète de la suite de tests automatisés
5. la réussite de l'IC
6. la définition de la version finale
7. la création de l'étiquette Git
8. la publication de la Release GitHub

Jusqu'à présent, LUMS reste un projet en développement actif.

---

# Déclaration finale

LUMS est conçu comme une plateforme de gestion des mises à jour Linux contrôlée avec la sécurité comme préoccupation architecturale fondamentale.

Le modèle de sécurité ne repose pas sur un seul mécanisme de protection.

Au lieu de cela, l'authentification, l'autorisation, la validation, l'exécution contrôlée, la persistance, la récupération, la journalisation, l'isolation des conteneurs, les restrictions réseau et les tests automatisés fonctionnent ensemble en tant que contrôles en couches.

Le projet favorise délibérément l'application explicite côté serveur plutôt que la sécurité par interface.

La ligne de base de sécurité actuelle est documentée selon l'état d'implémentation vérifiée plutôt que le comportement de développement historique.

---

**LUMS — Linux Update Management without the noise.**

`segfault // override`