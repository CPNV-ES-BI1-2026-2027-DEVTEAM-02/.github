# Sprint Backlog

## Objectif de Sprint
On retrouve dans une base de donnée les données extraite du pdf dans des tables qui sont en cohérance avec le métier.
## Durée du sprint
Jusqu'au 17 Décembre

## DoD
L'orchestrator reçoit et attend bien le retour de chaque job avant d'effectuer le prochain et se termine en fin de processus

L'Extraction retourne bien une URL pointant sur le dossier S3 contenant le/les pdf extraits correspondant à la demande.

Le Transform renvoie un Json formé correctement par rapport aux données ciblées, celles-ci seront stockées dans le dossier relié au transform dans le S3

Le load sera capable en partant des données JSON extraites de retourner une Transaction SQL suivant les bonnes pratiques et syntaxe SQL

Les tests de chaque processus (Orchestrator, Extract, Transform, Load) réussissent

## Détails du sprint

### Orchestrator 

### Extract

### Transform
En partant des données extraites est capable de prendre les informations provenant de la section "VOS INFORMATIONS PERSONNELLES"

### Load
