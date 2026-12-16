# Modèle métier

## Question traitée et périmètre

Quels objets métier interviennent dans une réservation, que contiennent-ils et comment sont-ils liés ?

L’API, le navigateur et le stockage n’apparaissent pas : ce sont des composants techniques, décrits dans le [diagramme de séquence](02-sequence.md). Ce diagramme n’est pas non plus un schéma de base de données.

## Diagramme

```mermaid
classDiagram
    class Client {
        -String identifiant
        -String nom
        -String email
    }
    class Logement {
        -String identifiant
        -String nom
        -String commune
    }
    class Reservation {
        -String identifiant
        -Date dateArrivee
        -Date dateDepart
        -DateHeure dateCreation
        -StatutReservation statut
        -int montantCentimes
        +confirmer()
        +refuser()
        +annuler()
        +expirer()
        +terminer()
    }
    class Paiement {
        -String identifiant
        -int montantCentimes
        -ResultatPaiement resultat
    }

    Client "1" --> "0..*" Reservation : effectue
    Logement "1" --> "0..*" Reservation : est réservé par
    Reservation "1" --> "0..1" Paiement : donne lieu à
```

Choix de modélisation :

- `StatutReservation` vaut `EN_ATTENTE`, `CONFIRMEE`, `REFUSEE`, `ANNULEE`, `EXPIREE` ou `TERMINEE`.
- `ResultatPaiement` vaut `ACCEPTE` ou `REFUSE`. Tant que le prestataire n’a pas répondu, `resultat` n’est pas renseigné et la réservation reste `EN_ATTENTE`.
- Les attributs sont privés (`-`) et les méthodes publiques (`+`) : le statut ne change que par les cinq méthodes, qui peuvent ainsi vérifier leurs préconditions.
- `dateCreation` sert à savoir si les 15 minutes de R07 sont écoulées.
- Les montants sont des entiers en centimes d’euro, ce qui évite les erreurs d’arrondi.

## Lecture des multiplicités

| Association | De gauche à droite | De droite à gauche |
| --- | --- | --- |
| Client – Reservation | Un client effectue zéro à plusieurs réservations. | Une réservation appartient à exactement un client. |
| Logement – Reservation | Un logement a zéro à plusieurs réservations. | Une réservation concerne exactement un logement. |
| Reservation – Paiement | Une réservation a zéro ou une tentative de paiement. | Une tentative appartient à exactement une réservation. |

## Préconditions des méthodes

| Méthode | Statut requis | Autre condition | Effet |
| --- | --- | --- | --- |
| `confirmer()` | `EN_ATTENTE` | Paiement accepté | `CONFIRMEE`, dates toujours bloquées |
| `refuser()` | `EN_ATTENTE` | Paiement refusé | `REFUSEE`, dates libérées |
| `annuler()` | `EN_ATTENTE` | Abandon demandé par le client | `ANNULEE`, dates libérées |
| `expirer()` | `EN_ATTENTE` | 15 minutes écoulées sans issue | `EXPIREE`, dates libérées |
| `terminer()` | `CONFIRMEE` | Fin du séjour atteinte | `TERMINEE` |

Si une précondition n’est pas respectée, l’appel doit être rejeté et le statut rester inchangé. La présence d’une méthode dans la classe ne signifie donc pas qu’elle est toujours autorisée.

## Justifications et limites

**Statut de réservation et résultat de paiement.** Le résultat décrit l’issue d’une tentative chez le prestataire. Le statut décrit où en est la réservation dans tout son cycle de vie. Le résultat peut provoquer un changement de statut, mais les deux ne se confondent pas : une réservation `ANNULEE` ou `EXPIREE` peut n’avoir aucun paiement, et une réservation `TERMINEE` garde un paiement `ACCEPTE`.

**Association et composition.** Une association indique seulement que deux objets sont liés. Une composition ajoute une propriété exclusive et un cycle de vie dépendant : supprimer le tout supprime ses parties. Une multiplicité « exactement un » ne suffit pas à le prouver. Par exemple, une réservation est liée à un logement et à un client, sans être une partie de l’un ou de l’autre. Pour le paiement, le contrat ne dit pas ce qu’il devient si la réservation est supprimée : une simple association évite d’inventer cette règle.

**Limites.** Le diagramme ne montre ni l’ordre des événements ni les transitions autorisées : ces informations sont dans le [diagramme d’états](03-etats.md).

## Vérification

Règles couvertes : R09 (associations et multiplicités) ; R04 pour la tentative unique (`0..1`) ; R04 à R08 pour les préconditions, en complément du diagramme d’états.

Environnement de rendu : aperçu Markdown de VS Code, version 1.151.0, vérifié le 16/12/2026.
