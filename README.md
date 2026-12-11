# 📊 Pilotage Supply Chain & Coordination Chantier — Dashboards KPI

Projet de **Business Intelligence et d'automatisation de reporting** dédié au suivi des approvisionnements, de la logistique chantier et de la gestion des incidents.

Ce dépôt présente un pipeline complet de données reliant des exports mensuels (Excel), des transformations **Power Query (langage M)** et une génération automatisée de tableaux de bord interactifs en **Python / HTML**.

---

## 🎯 Objectifs du projet

* **Centraliser et fiabiliser** les flux de données multi-sources (commandes, réceptions, relances, transports, stocks, ruptures, litiges et incidents chantier).
* **Automatiser le calcul des indicateurs clés (KPI)** de performance logistique et de coordination terrain.
* **Offrir une visualisation claire et actionnable** aux équipes opérationnelles et décisionnelles sans dépendre d'outils lourds.

---

## 🖼️ Aperçu des tableaux de bord

### 1. Coordination Chantier — Livraisons

Suivi de la ponctualité des livraisons (*On-Time Delivery*), respect des créneaux horaires, temps d'attente au déchargement par transporteur et alertes sur les livraisons à coordonner.

![Dashboard Livraisons Chantier](Captures/5_Chantier_Livraisons.png)

### 2. Coordination Chantier — Incidents & Sécurité

Analyse des incidents par type et intervenant, suivi de l'impact cumulé sur le planning des travaux, délais de clôture par gravité et pilotage des actions correctives en cours.

![Dashboard Incidents Chantier](Captures/6_Chantier_Incidents.png)

---

## 🏗️ Architecture & Pipeline de données

```text
[ Fichiers Sources Excel (.xlsx) ]  ──►  01_Commandes à 09_Chantier_Incidents
               │
               ▼
[ Transformation ETL (Power Query) ] ──►  Requetes_M/ (*.m)
               │
               ▼
[ Données Consolidées (.xlsx / .csv) ] ──►  Export/KPI_Export.xlsx & CSVs
               │
               ▼
[ Génération Automatisée (Python) ]  ──►  Python/generer_dashboard.py + Template HTML
               │
               ▼
[ Tableaux de Bord Interactifs ]     ──►  Export/dashboard*.html
```

---

## 📂 Structure du dépôt

```text
Appro_Data/
├── 01_Commandes/              # Historique mensuel des commandes (2024–2026)
├── 02_Receptions/             # Suivi des réceptions et conformité
├── 03_Relances/               # Historique des relances fournisseurs
├── 04_Transport/              # Données de transport et délais
├── 05_Stock/                  # États des stocks
├── 06_Ruptures/               # Suivi des ruptures d'approvisionnement
├── 07_Litiges/                # Gestion des litiges fournisseurs / transporteurs
├── 08_Chantier_Livraisons/    # Suivi opérationnel des livraisons sur site
├── 09_Chantier_Incidents/     # Déclarations et suivi des incidents chantier
├── Requetes_M/                # Scripts Power Query (.m) de nettoyage et consolidation
├── Python/                    # Scripts Python de génération et lanceurs (.command)
│   ├── generer_dashboard.py   # Script principal de compilation des données vers HTML
│   ├── dashboard_template.html# Modèle graphique des tableaux de bord
│   └── requirements.txt       # Dépendances Python
├── Export/                    # Exports consolidés (Excel, CSV) et dashboards HTML générés
├── Captures/                  # Aperçus visuels des tableaux de bord
└── LISEZMOI.txt               # Documentation technique détaillée du pipeline
```

---

## 📈 Indicateurs clés suivis (KPI)

* **Livraisons & Logistique :** OTD (*On-Time Delivery*) chantier, respect des créneaux ($\pm 30\text{ min}$), taux de réceptions sans réserve, délai de mise à disposition ($\le 24\text{ h}$), attente moyenne avant déchargement.
* **Qualité & Sécurité :** Nombre d'incidents ouverts/clos, impact cumulé en jours sur le planning travaux, taux d'actions correctives dans les délais, conformité de l'accueil sécurité.
* **Approvisionnements & Stocks :** Suivi des ruptures, litiges en cours, taux de couverture et relances fournisseurs.

---

## 🚀 Installation & Utilisation

### Prérequis

* **Python 3.8+**
* **Microsoft Excel / Power Query** (pour l'actualisation des requêtes `.m` depuis les sources brutes)

### Exécution du générateur de dashboards

1. Cloner le dépôt :

   ```bash
   git clone https://github.com/votre-utilisateur/votre-depot.git
   cd votre-depot/Python
   ```
2. Installer les dépendances :

   ```bash
   pip install -r requirements.txt
   ```
3. Générer les tableaux de bord HTML à partir des exports :

   ```bash
   python generer_dashboard.py
   ```

   *(Sur macOS, il est également possible d'utiliser directement les raccourcis `lancer_dashboard.command` ou `lancer_chantier.command`.)*

---

## 🔒 Avertissement sur les données

> **Note :** L'ensemble des données présentes dans ce dépôt (noms d'entreprises, transporteurs, références de commandes, dates et volumes) est **strictement fictif** et a été généré à des fins de démonstration et de portfolio.

---

## 🛠️ Technologies utilisées

* **ETL & Préparation de données :** Power Query (Langage M), Excel
* **Automatisation & Scripting :** Python (`pandas`, `openpyxl`)
* **Visualisation & Interface :** HTML5, CSS3, JavaScript (Chart.js / rendu autonome sans serveur)
