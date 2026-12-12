<p align="center">
  <img src="./cartati-logo.png" width="96" alt="Logo CARTATI">
</p>

<h1 align="center">CARTATI</h1>

<p align="center">
  Écosystème de paiement par carte bancaire en microservices.<br>
  Projet Web Services &amp; SOA, GI5, ENSA Marrakech (2026-2027).
</p>

---

## Le projet

CARTATI reproduit, à petite échelle, ce qui se passe quand on paie avec une carte : un client achète dans une boutique en ligne, la demande traverse un switch interbancaire, puis la banque qui a émis la carte accepte ou refuse le paiement, parfois après une confirmation par code OTP.

Chaque acteur est un ensemble de services indépendants, avec sa propre base de données, qui communiquent par API REST et par événements.

## Architecture

```mermaid
flowchart TB
    F["Frontends<br/>boutique, appli porteur, consoles"] --> G
    subgraph S["cartati-socle (plateforme partagée)"]
        G["Gateway"]
        E["Eureka"]
        U["user-service"]
    end
    G --> A["cartati-acquereur<br/>Équipe A"]
    G --> B["cartati-switch<br/>Équipe B"]
    G --> C["cartati-emetteur<br/>Équipe C"]
    A --> B --> C
    A -.-> K[("Kafka")]
    B -.-> K
    C -.-> K
```

Le parcours d'un paiement : **boutique → acquéreur → switch → banque émettrice → réponse**.

## Les dépôts

| Dépôt | Équipe | Contenu |
|---|---|---|
| [`cartati-socle`](https://github.com/cartati/cartati-socle) | Partagé | Gateway, annuaire Eureka, gestion des utilisateurs et environnement commun |
| `cartati-acquereur` | Équipe A | Boutique en ligne, terminal de paiement, service acquéreur, espace commerçant |
| `cartati-switch` | Équipe B | Routage par BIN, tokenisation, anti-fraude, compensation, simulation de pannes |
| `cartati-emetteur` | Équipe C | Cartes et porteurs, autorisation, OTP, réconciliation, application porteur |

## Ce que le système sait faire

- Paiement par carte de bout en bout, avec confirmation OTP
- Cartes classiques, prépayées et virtuelles
- Idempotence, annulation (reversal) et reprise sur incident
- Résistance aux pannes : délais, nouvelles tentatives, disjoncteur
- Compensation et réconciliation entre banques
- Interfaces en français, anglais et arabe, en mode clair et sombre

## Technologies

**Backend :** Java 21, Spring Boot 3, Spring Cloud (Gateway, Eureka), PostgreSQL, Kafka, Resilience4j, OpenAPI
**Frontend :** Angular, PrimeNG, Ionic et Capacitor (application Android)
**DevOps :** Docker, Docker Compose, GitHub Actions, Prometheus, Grafana

## Identité visuelle

Le logo est une double arche : une porte marocaine qui en ouvre une autre, comme un paiement qui passe d'un acteur à l'autre. Les couleurs viennent de l'artisanat marocain : bleu Majorelle, terre cuite, sable et zellige.
