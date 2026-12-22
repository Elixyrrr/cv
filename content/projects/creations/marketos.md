{
  "title": "MarketOS : plateforme data e-commerce temps réel",
  "date": "2026-12-18",
  "range": "Octobre – Décembre 2026",
  "image": "/img/skills/marketos.webp",
  "description": "Plateforme data de bout en bout pour un e-commerçant fictif : microservices, Data Lake Spark / Delta Lake, streaming Kafka avec CDC et supervision Grafana.",
  "tags": ["Kafka", "Debezium", "Spark", "Delta Lake", "PostgreSQL", "MongoDB", "Docker", "Kong", "Grafana", "Data Engineering"],
  "featured": true
}

## Contexte et objectifs

Projet final de Mastère, réalisé à trois : concevoir une plateforme data complète pour **Market**, un e-commerçant fictif. Elle suit les commandes, le catalogue, le stock et la logistique, du stockage opérationnel jusqu'au tableau de bord.

![Architecture de MarketOS](/img/skills/marketos.webp)

## Stack technique

- **Stockage** : PostgreSQL (commandes, stock, paiements, comptes) et MongoDB (catalogue)
- **Data Lake** : Spark et Delta Lake sur stockage objet (RustFS), en zones raw, staging, curated et consumption
- **Temps réel** : Debezium (CDC), Kafka et Spark Structured Streaming
- **API** : 5 microservices Node.js (REST et GraphQL) derrière Kong, avec JWT et gestion des rôles
- **Observabilité** : Prometheus, Grafana et traces OpenTelemetry (Jaeger)
- **Frontend et CI** : React, Docker Compose et GitHub Actions

## Mes contributions

- **Data Lake** : ingestion raw, puis zones staging, curated et consumption avec Spark et Delta Lake
- **Streaming** : alertes de stock bas et mouvements par fenêtre de 30 s avec Spark Structured Streaming, suivi des livraisons via Debezium et Kafka
- **Microservices** : services catalogue (GraphQL), stock et paiement (REST), avec contrôle des rôles
- **Observabilité** : métriques Spark et commandes, dashboard temps réel et alertes Grafana
- **Fiabilité** : tests de bout en bout de la Saga de commande (7 scénarios dans la CI)
- **Prévision** : estimation des ruptures de stock (jours restants, date et quantité à commander)

## Points forts

- **Réactivité** : une alerte de stock s'affiche en général moins de 5 s après le changement
- **Fiabilité des données** : traitement exactly-once, contrôle qualité avec rejets et time-travel Delta
- **Confidentialité** : emails des clients pseudonymisés dès la zone staging
- **Résilience** : pattern Saga avec compensation, retry et circuit breaker

## Code source

Le projet est disponible sur **[GitHub](https://github.com/Flyrik/MarketOS)**.

Auteur : Ilyes Khedhiri, [Florian Poscente](https://github.com/Flyrik), Tristan Mendes
