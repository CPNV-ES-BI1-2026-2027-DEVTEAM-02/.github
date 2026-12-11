# Sprint Backlog

## Objectif de Sprint
On retrouve dans une base de donnée les données extraite du pdf dans des tables qui font sens au métier.
## Durée du sprint
Jusqu'au 18 Décembre

## DoD
L'orchestrator reçoit et attend bien le retour de chaque job avant d'effectuer le prochain et se termine en fin de processus

L'Extraction retourne bien une URL pointant sur le dossier S3 contenant le/les pdf extraits correspondant à la demande.

Le Transform renvoie un Json, ddl et ddm formé correctement par rapport aux données ciblées, celles-ci seront stockées dans le dossier relié au transform dans le S3

Le Load expose un endpoint REST POST /{provider} agnostique du fournisseur cloud (consommation par URLs uniquement), gère les codes HTTP et l'expiration des URLs, et est structuré de manière modulaire (ILoadModule) avec une configuration externalisée (.env multi-stages / settings.json).
Les tests automatisés de chaque microservice (Orchestrator, Extract, Transform, Load) passent et la documentation Swagger est générée et accessible."

Les tests de chaque processus (Orchestrator, Extract, Transform, Load) réussissent

## Détails du sprint

### Orchestrator
- **Contrat** : migration de `link` vers `urls` (`urls` pour une liste, `xxxUrl` pour une URL seule) ; l'orchestrator transmet la réponse de chaque service au suivant, en ajoutant le `provider` à chaque appel
- **API REST** : retour `201` à la création d'un processus, codes d'erreur existants conservés (`400`, `502`, `500`), Swagger à jour
- **Qualité** : tests automatisés du flux complet avec services mockés

### Déploiement
- **Périmètre** : déploiement des ETL des deux équipes sur une seule instance EC2 (Debian 13), chaque équipe avec ses propres conteneurs et son API Gateway
- **Infrastructure reproductible** : scripts `setup.sh` (disque de données monté sur `/var/lib/docker`, installation de Docker) et `deploy.sh`, pour reconstruire l'infra depuis zéro ; images de sauvegarde de l'instance
- **Reverse proxy** : Caddy en frontal, HTTPS automatique et redirection 80 → 443, chaque FQDN redirigé vers l'API Gateway de son équipe
- **docker-compose** : healthchecks, démarrage ordonné, redémarrage automatique, base de données unique partagée par les deux équipes, données persistées dans des volumes Docker
- **Configuration** : `.env` par environnement, sans secret commité ; durée d'expiration des URLs (`URL_EXPIRATION_SECONDS`) et contexte du bucket (`S3_CONTEXT`) définis une seule fois et transmis aux services
- **CI/CD** : build et push des images via GitHub Actions ; déploiement déclenché uniquement sur un tag de production
- **Documentation** : schéma d'architecture et procédure de déploiement

### Extract
- Ne plus générer de lien expirant, cette responsabilité est dédiée à l'Orchestrator
- Faire le changement d'un lien retourné en une liste de URLs des fichiers extraits (migration de link à URLs)
- Rendre le fournisseur de stockage configurable (actuellement visé sur S3 par défaut), donnant la possibilité de changer de fournisseur par la suite
- Rendre la source et la destination dynamiques (plus de point A / point B en dur)

### Transform
- Rendre la configuration plus global et paramètrable
- Renvoyer 3 fichier au lieux d'un par rapport a précédement (JSON, ddl, ddm)
- recevoir une liste d'URL plûtot qu'un seul

### Load
- **Refonte vers le socle v2 agnostique du cloud** : suppression du couplage AWS S3 (`S3Adapter`) et de la génération SQL (déplacée vers Transform), remplacement par un client HTTP générique (`HttpFileDownloader`) consommant uniquement des URLs (pré-signées ou publiques) avec gestion des timeouts et des URLs expirées (`403`/`410`).
- **API REST & Contrat** : exposition de la route orientée ressource `POST /{provider}`, remplacement du champ générique `link` par des champs explicites `*Url` (`sourcePdfUrl`, `extractUrl`, `transformUrl`, `ddlUrl`, `dmlUrl`), documentation Swagger à jour et gestion stricte des codes HTTP (`200`, `400`, `422`, `502`, `504`, `500`).
- **Architecture modulaire & Configuration** : mise en place du contrat commun `ILoadModule` + `LoadService` + container IoC (`tsyringe`), et séparation de la config statique (`settings.json`) et des variables d'environnement multi-stages (`env.ts`, `.env.example`) pour travailler en parallèle sans conflit sur les 4 modules (archivage technique + archivage métier Google Drive d'un côté ; exécution SQL DDL/DML + logs de l'autre).
- **Qualité & Validation** : suite de tests automatisés (`health`, `docs`, `load`, `loadService`, `httpFileDownloader`) et revue de PR validée à deux avant l'implémentation des modules.
