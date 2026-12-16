# Échanges entre composants

## Question traitée et périmètre

Quel composant envoie quel message, à qui et dans quel ordre, pendant une demande de réservation ?

La réponse du prestataire de paiement est supposée immédiate. L’abandon et l’expiration sont traités dans le [diagramme d’états](03-etats.md).

## Diagramme

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Navigateur
    participant API
    participant Stockage
    participant Paiement

    Client->>Navigateur: choisit un logement et des dates
    Navigateur->>API: demande de réservation (logement, dates)
    API->>API: contrôle que le départ suit strictement l'arrivée

    alt dates invalides
        API-->>Navigateur: erreur, dates à corriger
        Navigateur-->>Client: message demandant une correction
    else dates valides
        API->>Stockage: creerSiDisponible(logement, dates)
        Note over Stockage: contrôle, création et blocage en une seule opération
        alt logement indisponible
            Stockage-->>API: indisponible, rien n'est créé
            API-->>Navigateur: demande refusée
            Navigateur-->>Client: message d'indisponibilité
        else logement disponible
            Stockage-->>API: réservation EN_ATTENTE créée, dates bloquées
            API->>Paiement: demande de paiement (montant en centimes)
            alt paiement accepté
                Paiement-->>API: accepté
                API->>Stockage: enregistrer le statut CONFIRMEE
                Stockage-->>API: statut enregistré
                API-->>Navigateur: réservation confirmée
                Navigateur-->>Client: affiche la confirmation
            else paiement refusé
                Paiement-->>API: refusé
                API->>Stockage: enregistrer le statut REFUSEE et libérer les dates
                Stockage-->>API: statut enregistré, dates libérées
                API-->>Navigateur: paiement refusé
                Navigateur-->>Client: message de refus
            end
        end
    end
```

## Responsabilités et justification

Le **Client** choisit et lit les résultats. Le **Navigateur** transmet les demandes et affiche les réponses : il ne parle qu’au client et à l’API. L’**API** orchestre : elle contrôle les dates, appelle le stockage puis le prestataire, et décide du nouveau statut. Le **Stockage** conserve les données et exécute `creerSiDisponible` de façon atomique. Le **Paiement** (prestataire) accepte ou refuse, sans connaître les règles de réservation.

**Les alternatives.** Trois `alt` sont imbriqués : validité des dates, disponibilité, résultat du paiement. La demande de paiement se trouve uniquement dans la branche « logement disponible », après la création : aucun paiement n’est donc demandé pour des dates invalides ou un logement indisponible.

**L’ordre de persistance.** Le statut est enregistré avant d’être annoncé. Dans l’ordre inverse, le client pourrait voir une confirmation que le stockage n’a pas conservée.

**Différence avec le flowchart.** Le [parcours](01-parcours.md) montre les étapes et les décisions, sans dire qui les réalise. La séquence montre les composants, leurs messages et leur ordre dans le temps. Les deux vues décrivent les mêmes quatre issues.

**Limite.** Le stockage est un service abstrait. Le diagramme suppose que l’opération est atomique ; c’est l’implémentation réelle qui devrait le garantir.

## Vérification

Règles couvertes : R01, R02, R03, R04, R05 et R10.

- Aucune flèche ne va du navigateur vers le stockage ou le paiement.
- Aucun message n’est envoyé au paiement dans les branches « dates invalides » et « logement indisponible ».
- Les trois `alt` sont fermés par trois `end`.
- Dans les deux branches de paiement, l’enregistrement précède la réponse au navigateur.

Environnement de rendu : aperçu Markdown de VS Code, version 1.151.0, vérifié le 16/12/2026.
