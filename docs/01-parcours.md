# Parcours de réservation

## Question traitée et périmètre

Par quelles étapes et quelles décisions passe une demande, de la saisie des dates jusqu’à la confirmation ou au refus ?

Cette vue décrit seulement le parcours interactif, avec un résultat de paiement immédiat. L’abandon (R06) et l’expiration (R07) n’y figurent pas : ils sont traités dans le [diagramme d’états](03-etats.md).

## Diagramme

```mermaid
flowchart TD
    debut(["Début"]) --> saisie["Choisir un logement et des dates"]
    saisie --> dates{"Départ strictement après l'arrivée ?"}

    %% R01 : dates invalides, rien n'est créé
    dates -->|Non| corriger["Afficher un message demandant de corriger les dates"]
    corriger --> saisie

    %% R02 et R03 : contrôle final et création en une seule opération
    dates -->|Oui| dispo{"creerSiDisponible : logement disponible ?"}
    dispo -->|Non| indispo["Refuser la demande : aucune réservation, aucun paiement"]
    indispo --> finIndispo(["Fin : demande refusée"])
    dispo -->|Oui| attente["Réservation créée EN_ATTENTE, dates bloquées provisoirement"]

    %% R04 et R05 : une seule tentative de paiement
    attente --> demande["Demander le paiement : tentative unique"]
    demande --> resultat{"Paiement accepté ?"}
    resultat -->|Oui| confirmee["Passer la réservation à CONFIRMEE"]
    confirmee --> afficher["Afficher la confirmation"]
    afficher --> finOk(["Fin : réservation confirmée"])
    resultat -->|Non| refusee["Passer la réservation à REFUSEE"]
    refusee --> liberer["Libérer les dates"]
    liberer --> informer["Informer le client du refus"]
    informer --> finRefus(["Fin : paiement refusé"])
```

## Lecture et justification

La création et la confirmation sont deux étapes distinctes : une réservation créée est seulement `EN_ATTENTE`.
Un seul chemin mène à `CONFIRMEE` : dates valides, logement disponible, réservation créée, puis paiement accepté.
C’est ce passage obligé par la décision « Paiement accepté ? » qui bloque une confirmation prématurée.
Des dates invalides ramènent à la saisie, sans réservation ni paiement (R01).
Un logement indisponible termine la demande avant l’étape de paiement (R02).
Le contrôle final de disponibilité et la création forment une seule opération, `creerSiDisponible` (R03).
Un paiement refusé passe la réservation à `REFUSEE` et libère les dates ; réessayer impose de repartir du début avec une nouvelle réservation (R04, R05).

## Vérification

Règles couvertes : R01, R02, R03, R04 et R05.

| Client suivi | Chemin dans le diagramme | Confirmation atteinte ? |
| --- | --- | --- |
| Dates invalides | Saisie → dates : Non → message → retour à la saisie | Non |
| Dates indisponibles | Dates : Oui → disponible : Non → demande refusée | Non |
| Paiement accepté | Disponible : Oui → `EN_ATTENTE` → paiement : Oui → `CONFIRMEE` | Oui |
| Paiement refusé | Disponible : Oui → `EN_ATTENTE` → paiement : Non → `REFUSEE` → dates libérées | Non |

Aucune flèche ne relie une issue de refus à la confirmation.

Environnement de rendu : aperçu Markdown de VS Code, version 1.151.0, vérifié le 16/12/2026.
