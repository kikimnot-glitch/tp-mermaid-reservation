# Cycle de vie d’une réservation

## Objet suivi et périmètre

Le diagramme suit **une seule réservation**, depuis sa création. La saisie et le contrôle des dates ont lieu avant : à ce moment, la réservation n’existe pas encore.

Les six états sont `EN_ATTENTE`, `CONFIRMEE`, `REFUSEE`, `ANNULEE`, `EXPIREE` et `TERMINEE`.

## Diagramme

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE: création par creerSiDisponible
    EN_ATTENTE --> CONFIRMEE: paiement accepté
    EN_ATTENTE --> REFUSEE: paiement refusé
    EN_ATTENTE --> ANNULEE: abandon du client
    EN_ATTENTE --> EXPIREE: 15 minutes sans issue
    CONFIRMEE --> TERMINEE: fin du séjour
    REFUSEE --> [*]
    ANNULEE --> [*]
    EXPIREE --> [*]
    TERMINEE --> [*]
```

## Blocage et libération des dates

| État | Dates du logement | Règle |
| --- | --- | --- |
| `EN_ATTENTE` | Bloquées provisoirement | R03 |
| `CONFIRMEE` | Toujours bloquées : aucune règle ne les libère à la confirmation | R03, R04 |
| `REFUSEE` | Libérées au passage dans cet état | R05 |
| `ANNULEE` | Libérées au passage dans cet état | R06 |
| `EXPIREE` | Libérées au passage dans cet état | R07 |
| `TERMINEE` | Séjour passé : le blocage n’a plus d’utilité. Le contrat ne décrit pas de libération explicite | R08 |

Un état final signifie qu’aucune transition n’est plus possible. Il ne signifie pas que les données de la réservation sont effacées.

## Réponses aux questions

**Pourquoi « Vérifier les dates » n’est-il pas un état de réservation ?** C’est une activité réalisée par l’API, pas une situation durable d’une réservation. De plus, elle a lieu avant la création : aucune réservation ne peut encore avoir un état.

**Peut-on représenter une demande invalide par une réservation `REFUSEE` ?** Non. D’après R01, une demande aux dates invalides ne crée aucune réservation. `REFUSEE` a un sens précis : la réservation existait, `EN_ATTENTE`, et son paiement a été refusé (R05).

**Que se passe-t-il si le client veut réessayer après un refus ?** `REFUSEE` n’a pas de transition sortante. Le client fait une nouvelle demande, qui crée une nouvelle réservation si les dates sont encore disponibles. Comme elles ont été libérées, un autre client a pu les réserver entre-temps.

## Vérification

Règles couvertes : R03 (création), R04, R05, R06, R07 et R08.

- Une seule transition mène à `CONFIRMEE` : « paiement accepté », depuis `EN_ATTENTE`.
- Aucune transition ne mène de `CONFIRMEE` à `ANNULEE` : ce cas est hors périmètre (R06).
- Les quatre états terminaux ne mènent qu’à la fin du cycle.

Environnement de rendu : aperçu Markdown de VS Code, version 1.151.0, vérifié le 16/12/2026.
