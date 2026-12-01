# Projet 08 — Bibliothèque de requêtes SQL analytiques

[![CI](https://github.com/valentinratigniet-byte/projet-08-sql-analytique/actions/workflows/ci.yml/badge.svg)](https://github.com/valentinratigniet-byte/projet-08-sql-analytique/actions/workflows/ci.yml)

> **Quelle requête pour quelle question métier ?** 16 requêtes analytiques
> commentées, chacune répondant à une vraie question business, **exécutées et
> vérifiées** sur la base e-commerce du [Projet 07](https://github.com/valentinratigniet-byte/projet-07-base-ecommerce).
>
> Objectif : prouver la maîtrise du SQL avancé (fonctions fenêtres, CTE
> récursives, cohortes, RFM) au-delà du simple `SELECT ... WHERE`.

🗺️ **[Schéma du dépôt (GitDiagram)](https://gitdiagram.com/valentinratigniet-byte/projet-08-sql-analytique)** : vue d'ensemble générée automatiquement à partir du code.

## 🔎 Index « question → requête »

```mermaid
flowchart TD
    BASE[("Base Projet 07")] --> F1["01 · Ventes & revenus<br/>Q1-Q4"]
    BASE --> F2["02 · Fonctions fenêtres<br/>Q5-Q8"]
    BASE --> F3["03 · Cohortes & rétention<br/>Q9-Q10"]
    BASE --> F4["04 · RFM / LTV<br/>Q11-Q13"]
    BASE --> F5["05 · SQL avancé<br/>Q14-Q16"]

    style BASE fill:#E4A93C,color:#1a1a1a
```

| # | Question métier | Technique SQL | Fichier |
|---|---|---|---|
| Q1 | CA encaissé et commandes payées par mois ? | `date_trunc` + agrégats | [01](queries/01_ventes_revenus.sql) |
| Q2 | Top 10 produits par chiffre d'affaires ? | jointure + `ORDER BY … LIMIT` | [01](queries/01_ventes_revenus.sql) |
| Q3 | Répartition du CA par catégorie (part %) ? | `SUM() OVER ()` | [01](queries/01_ventes_revenus.sql) |
| Q4 | Panier moyen (AOV) par mois ? | CTE + `AVG` | [01](queries/01_ventes_revenus.sql) |
| Q5 | CA cumulé mois après mois (running total) ? | `SUM() OVER (ORDER BY)` | [02](queries/02_fonctions_fenetres.sql) |
| Q6 | Top 3 produits **par catégorie** ? | `ROW_NUMBER() OVER (PARTITION BY)` | [02](queries/02_fonctions_fenetres.sql) |
| Q7 | Croissance du CA d'un mois sur l'autre (MoM %) ? | `LAG()` | [02](queries/02_fonctions_fenetres.sql) |
| Q8 | Moyenne glissante 3 mois du CA ? | `AVG() OVER (ROWS BETWEEN …)` | [02](queries/02_fonctions_fenetres.sql) |
| Q9 | Matrice de rétention par cohorte d'acquisition ? | `MIN`, `age()`, `FILTER` | [03](queries/03_cohortes_retention.sql) |
| Q10 | Clients nouveaux vs récurrents par mois ? | agrégat conditionnel `FILTER` | [03](queries/03_cohortes_retention.sql) |
| Q11 | Segmentation RFM (Récence/Fréquence/Montant) ? | `NTILE(5)` | [04](queries/04_clients_rfm.sql) |
| Q12 | Top 15 clients par valeur vie (LTV) ? | agrégat + tri | [04](queries/04_clients_rfm.sql) |
| Q13 | Part de clients « one-shot » (1 seule commande) ? | CTE + `FILTER` | [04](queries/04_clients_rfm.sql) |
| Q14 | Arborescence des catégories (parent → enfant) ? | **CTE récursive** | [05](queries/05_sql_avance.sql) |
| Q15 | Produits actifs jamais commandés (stock dormant) ? | sous-requête corrélée `NOT EXISTS` | [05](queries/05_sql_avance.sql) |
| Q16 | Part de chaque ligne dans le total d'une commande ? | `SUM() OVER (PARTITION BY)` | [05](queries/05_sql_avance.sql) |

## 🧭 Méthodologie : la démarche, étape par étape

**1. Partir de la question métier, pas de la technique.** Chaque requête commence par la question qu'un
responsable poserait (« quels clients ne reviennent pas ? »), puis la technique SQL qui y répond le plus simplement.
L'index ci-dessus se lit dans ce sens : question → technique → fichier.

**2. Fixer la définition avant le calcul.** « Chiffre d'affaires » a deux sens ici. Les requêtes de revenus dans le
temps (Q1, Q5, Q7, Q8) partent de la table `payment` : le CA **encaissé**, qui exclut les commandes annulées ou en
attente. Les répartitions par produit et par catégorie (Q2, Q3, Q6) partent des lignes de commande : le CA
**commandé**. Les deux sont légitimes, à condition de dire laquelle on lit : la règle est écrite en tête du fichier 01.

**3. Monter en difficulté par thème.** Fondamentaux (agrégats, jointures), puis fonctions fenêtres (cumul,
classement par groupe, `LAG`, moyenne glissante), puis cohortes, segmentation RFM, et enfin les cas particuliers
(CTE récursive pour l'arborescence des catégories, `NOT EXISTS` pour le stock dormant).

**4. Relire le résultat, pas seulement l'exécution.** Une requête qui tourne peut répondre à côté : les chiffres
sont relus pour leur vraisemblance. Exemple : 0,3 % de clients « one-shot », un taux anormalement bas qui vient du
générateur de données, et qui est signalé comme tel.

**5. Mesurer avant d'optimiser.** `EXPLAIN (ANALYZE)` sur trois cas ([docs/optimisation.md](docs/optimisation.md)) :
un index divise le temps par 10 sur un filtre sélectif, ne sert à rien sur une agrégation de toute la table (on
pré-calculerait plutôt), et la matrice de cohortes reste acceptable à cette échelle.

**6. Rejouer à chaque push.** La CI recrée la base du Projet 07 et exécute les 16 requêtes avec `ON_ERROR_STOP` :
une requête cassée fait échouer le build.

**Ce que j'ai écarté et pourquoi :** une requête unique « tout-en-un » par thème (illisible et impossible à
vérifier), et des index sur les colonnes agrégées (ils ralentissent les écritures sans accélérer la lecture).

## 📊 Quelques résultats (vérifiés sur données réelles)

**CA par catégorie** (Q3) — top 3 sur 10 :

| Catégorie | CA | Part |
|---|---:|---:|
| Jouets | 8 736 526 € | 12,0 % |
| Alimentation | 8 209 461 € | 11,2 % |
| Mode | 7 785 946 € | 10,7 % |

**Croissance MoM** (Q7) — premiers mois : +43,8 %, +8,4 %, −2,1 %, +2,9 %…
(variations réalistes, pas un CA plat).

**Clients one-shot** (Q13) : 0,3 % — la base seed génère des clients très
récurrents ; sur données réelles, ce KPI est un signal d'alerte fidélisation clé.

## ⚡ Optimisation

Note dédiée : **[docs/optimisation.md](docs/optimisation.md)** — où un index
divise le temps par 10 (filtre sélectif) et où il ne sert à rien (agrégation
globale → `Seq Scan` inévitable, on pré-calcule à la place).

## 🚀 Rejouer les requêtes

Prérequis : la base du Projet 07 lancée (Docker, port 5433).

```bash
# depuis le repo du projet 07 : docker compose up -d && python seed/seed.py
docker exec -i p07_ecommerce_db psql -U portfolio -d ecommerce < queries/01_ventes_revenus.sql
# … idem pour 02 à 05
```

Ou connecte un client (DBeaver) sur `localhost:5433`, base `ecommerce`,
`portfolio` / `portfolio`, et ouvre les fichiers `queries/*.sql`.

## 🗂️ Structure

```
projet-08-sql-analytique/
├── README.md                       ← index question → requête
├── queries/
│   ├── 01_ventes_revenus.sql       ← Q1–Q4  fondamentaux
│   ├── 02_fonctions_fenetres.sql   ← Q5–Q8  window functions
│   ├── 03_cohortes_retention.sql   ← Q9–Q10 cohortes
│   ├── 04_clients_rfm.sql          ← Q11–Q13 RFM / LTV
│   └── 05_sql_avance.sql           ← Q14–Q16 CTE récursive, NOT EXISTS
└── docs/
    └── optimisation.md
```

---

*Projet 08 du [Portfolio Data](https://github.com/valentinratigniet-byte). S'appuie sur le Projet 07. Prochaine brique :
Projet 09 — dashboard exécutif Power BI sur cette même base.*
