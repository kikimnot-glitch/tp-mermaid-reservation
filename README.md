# Bibi Séjours — Documentation de réservation

Auteur : Kingston PERRAN--MONTOUT.

## Objectif

Ce dépôt documente la réservation d’un logement sur le site fictif **Bibi Séjours** (locations saisonnières en Martinique). Il doit permettre :

- à un développeur de savoir quand une réservation est réellement confirmée ;
- à un testeur de savoir quels cas vérifier.

Les règles métier de référence sont les règles R01 à R10 du sujet de TP (BUT informatique 2, R3.04).

## Navigation

| Fichier | Question à laquelle il répond |
| --- | --- |
| [Parcours](docs/01-parcours.md) | Par quelles étapes et décisions passe une demande ? |
| [Séquence](docs/02-sequence.md) | Quel composant fait quoi, et dans quel ordre ? |
| [États](docs/03-etats.md) | Quels statuts une réservation peut-elle prendre ? |
| [Classes](docs/04-classes.md) | Quels objets métier existent et comment sont-ils liés ? |
| [Vérifications et revue](docs/05-verification.md) | Comment vérifier que les modèles respectent les règles ? |

## Limites du modèle

- Les données sont fictives ; aucun site ni paiement réel n’est développé.
- Le montant total, en centimes d’euro, est fourni par le système : le calcul du tarif est hors périmètre.
- Les événements sont traités l’un après l’autre : ni réponse de paiement tardive, ni panne, ni remboursement.
- L’annulation d’une réservation déjà confirmée est hors périmètre.
- Le délai de 15 minutes est simulé ; aucun minuteur n’est programmé.
- Les diagrammes ne prouvent pas l’absence de doubles réservations dans une vraie base de données.

## Environnement de rendu

Outil et version : aperçu Markdown de VS Code, version 1.151.0, vérifié le 16/12/2026.

Plateforme cible et date de vérification : à compléter après vérification réelle.

## État du travail

Les quatre diagrammes principaux sont construits. Les scénarios de `docs/05-verification.md` sont des spécifications de tests, non des résultats de tests exécutés.
