# Vérifications, cohérence et revue

## Questions de découverte

1. **Identifiant et libellé.** `A` est l’identifiant interne du nœud : il sert à le désigner dans les flèches et ne s’affiche pas. `Lire la demande` est le texte affiché. On peut changer le texte sans toucher aux flèches.
2. **Source et capture.** La source se modifie, se relit et se compare ligne par ligne avec `git diff`. Une capture seule doit être refaite à chaque changement et n’indique pas précisément ce qui a changé.
3. **Erreur syntaxique et erreur métier.** Une faute de syntaxe empêche Mermaid de lire le diagramme, par exemple une accolade non fermée (extrait A). Une faute métier s’affiche normalement mais contredit une règle, par exemple une confirmation après un paiement refusé (extrait B). Seule une relecture des règles la détecte.

## Diagnostics et corrections

Les extraits fautifs sont conservés en blocs `text` pour ne pas être confondus avec les versions corrigées.

### A. Erreur de syntaxe

Code initial :

```text
flowchart TD
    A["Saisir les dates"] --> B{"Dates valides ?"
    B -->|Oui| C["Continuer"]
```

Diagnostic : à la ligne 2, l’accolade ouvrante du nœud de décision `B` n’est jamais refermée.

Correction :

```mermaid
flowchart TD
    A["Saisir les dates"] --> B{"Dates valides ?"}
    B -->|Oui| C["Continuer"]
```

Justification : seul le délimiteur `}` a été ajouté. La sortie « Non » manque dans ce fragment, mais l’ajouter serait un changement de contenu, pas une réparation de syntaxe. Elle figure dans le [parcours complet](01-parcours.md).

### B. Erreur métier malgré un rendu possible

Code initial :

```text
stateDiagram-v2
    [*] --> EN_ATTENTE
    EN_ATTENTE --> CONFIRMEE: paiement refuse
    CONFIRMEE --> TERMINEE: fin du sejour
    TERMINEE --> [*]
```

Diagnostic : le diagramme s’affiche, mais un paiement refusé y confirme la réservation. Cela contredit R04 (seul un paiement accepté confirme) et R05 (un refus mène à `REFUSEE`).

Correction :

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE
    EN_ATTENTE --> CONFIRMEE: paiement accepte
    CONFIRMEE --> TERMINEE: fin du sejour
    TERMINEE --> [*]
```

Justification : l’événement qui mène à `CONFIRMEE` est maintenant celui de R04. Ce fragment ne montre que le cas favorable ; refus, abandon et expiration sont dans le [diagramme d’états complet](03-etats.md).

### C. Multiplicité incorrecte

Code initial :

```text
classDiagram
    Client "0..*" --> "1" Reservation : effectue
```

Diagnostic : on lit « un client effectue exactement une réservation » et « une réservation appartient à zéro ou plusieurs clients ». Les deux phrases contredisent R09 : les multiplicités sont inversées.

Correction :

```mermaid
classDiagram
    Client "1" --> "0..*" Reservation : effectue
```

Justification : on lit maintenant « un client effectue zéro à plusieurs réservations » et « une réservation appartient à exactement un client », comme l’exige R09.

## Scénarios de vérification

Ces scénarios préparent des tests. Aucun site web n’a été exécuté : la colonne « résultat » décrit ce qui devrait être observé, pas un résultat obtenu.

| ID | Règle | Précondition et entrée ou événement | Résultat observable attendu | Diagramme |
| --- | --- | --- | --- | --- |
| T01 | R01 | Arrivée et départ le 10/03/2027 | Message demandant une correction ; aucune réservation ni paiement enregistré | Parcours, séquence |
| T02 | R01 | Arrivée le 15/03/2027, départ le 10/03/2027 | Même résultat que T01 | Parcours, séquence |
| T03 | R02 | Logement déjà réservé du 10 au 15/03/2027 ; demande du 12 au 14/03/2027 | Message d’indisponibilité ; nombre de réservations inchangé ; aucune demande envoyée au prestataire | Parcours, séquence |
| T04 | R03 | Logement libre ; demande du 10 au 15/03/2027, paiement pas encore traité | Une réservation `EN_ATTENTE` existe ; une seconde demande sur ces dates est refusée | Parcours, séquence, états |
| T05 | R04 | Réservation `EN_ATTENTE` ; paiement accepté | Statut `CONFIRMEE` enregistré, puis confirmation affichée ; dates toujours bloquées | Parcours, séquence, états |
| T06 | R05 | Réservation `EN_ATTENTE` ; paiement refusé | Statut `REFUSEE` ; message de refus ; une nouvelle demande sur ces dates est possible | Parcours, séquence, états |
| T07 | R04, R05 | Réservation `REFUSEE` ; le client réessaie, dates encore libres | Nouvelle réservation avec un autre identifiant ; l’ancienne reste `REFUSEE` avec une seule tentative | États, classes |
| T08 | R06 | Réservation `EN_ATTENTE` ; le client abandonne | Statut `ANNULEE` ; dates de nouveau disponibles | États |
| T09 | R07 | Réservation `EN_ATTENTE` ; délai de 15 minutes simulé, sans issue | Statut `EXPIREE` ; dates de nouveau disponibles | États |
| T10 | R08 | Réservation `CONFIRMEE` ; fin du séjour atteinte | Statut `TERMINEE` ; la réservation reste consultable dans les données | États |
| T11 | R08 | Transition interdite : `confirmer()` sur une réservation `REFUSEE` | Appel rejeté ; statut toujours `REFUSEE` ; dates toujours libres | États, classes |
| T12 | R06 | Transition interdite : `annuler()` sur une réservation `CONFIRMEE` | Appel rejeté ; statut toujours `CONFIRMEE` ; dates toujours bloquées | États, classes |
| T13 | R09 | Un client sans réservation en crée deux, sur des dates différentes | Il passe de zéro à deux réservations ; chacune désigne un seul client et un seul logement, avec au plus une tentative de paiement | Classes |
| T14 | R10 | Scénario T05, en observant les messages échangés | Le navigateur n’appelle que l’API ; seule l’API appelle le stockage et le prestataire | Séquence |

## Traçabilité

| Règle | Emplacement et couverture | Scénario |
| --- | --- | --- |
| R01 | Parcours : décision sur les dates et retour à la saisie. Séquence : branche « dates invalides ». Absente des états : aucune réservation n’existe encore. | T01, T02 |
| R02 | Parcours : issue « demande refusée ». Séquence : branche « logement indisponible ». Absente des états pour la même raison. | T03 |
| R03 | Parcours et séquence : `creerSiDisponible`. États : transition initiale vers `EN_ATTENTE`. L’atomicité est affirmée, pas démontrée. | T04 |
| R04 | Parcours, séquence et états : paiement accepté. Classes : multiplicité `0..1` pour la tentative unique. | T05, T07 |
| R05 | Parcours, séquence et états : paiement refusé et dates libérées. La nouvelle réservation est expliquée en texte. | T06, T07 |
| R06 | États : abandon. Classes : précondition de `annuler()`. Hors périmètre du parcours et de la séquence. | T08, T12 |
| R07 | États : expiration. Classes : `dateCreation` et précondition de `expirer()`. Hors périmètre du parcours et de la séquence. | T09 |
| R08 | États : fin du séjour et quatre états sans transition sortante. Classes : précondition de `terminer()`. | T10, T11 |
| R09 | Classes : trois associations et leurs multiplicités. | T13 |
| R10 | Séquence : cinq participants et sens des messages. Les autres vues ne montrent pas les composants. | T14 |

Cohérence entre les vues : les noms des états et de l’opération `creerSiDisponible` sont identiques partout. Les cinq méthodes de `Reservation` correspondent aux cinq transitions entre états du diagramme d’états.

## Revue

Auto-revue réalisée par Kingston PERRAN--MONTOUT le 16/12/2026, sans binôme disponible.

| Élément | Contenu |
| --- | --- |
| Emplacement | `docs/04-classes.md`, attribut `resultat` de la classe `Paiement` |
| Observation | `ResultatPaiement` vaut `ACCEPTE` ou `REFUSE`, mais rien n’indique ce que contient `resultat` entre la demande de paiement et la réponse. |
| Raison | Un développeur pourrait mettre `REFUSE` par défaut, ce qui ferait croire à un refus alors que la réservation est encore `EN_ATTENTE`. |
| Proposition | Préciser que `resultat` n’est pas renseigné avant la réponse, ou ajouter une troisième valeur `EN_COURS`. |
| Décision (retenue ou non) et justification | Précision retenue. La valeur `EN_COURS` n’est pas retenue : d’après R10, le prestataire accepte ou refuse, et l’attente est déjà portée par le statut `EN_ATTENTE`. |
| Nouvelle vérification | La phrase ajoutée reste cohérente avec R04, R05 et le diagramme d’états ; aucun diagramme n’a été modifié. |

## Aides utilisées

- Documentation : sujet du TP et son aide-mémoire Mermaid.
- IA : Claude (Anthropic) a rédigé une première version des diagrammes, des explications et des scénarios à partir du sujet, et contrôlé la syntaxe des diagrammes avec le moteur Mermaid. Elle a aussi proposé l’ambiguïté traitée dans la revue et sa correction.
- Corrections personnelles apportées : nom de l'auteur et environnement de rendu ; aucune correction de fond.
- Validations personnelles faites : affichage des quatre diagrammes principaux et des trois corrections contrôlé dans l’aperçu de VS Code 1.151.0, le 16/12/2026.
