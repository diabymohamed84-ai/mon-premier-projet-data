# 📊 Projet Data Analytics & Visualisation

Bienvenue sur mon premier projet de manipulation et de visualisation de données.

## 🎯 Objectif du projet
Analyser des données (ex: données météorologiques) à l'aide de scripts Python et concevoir un tableau de bord interactif pour faciliter la prise de décision.

## 🛠️ Outils utilisés
* **Google Colab (Python) :** Nettoyage et préparation des données (Pandas).
* **Google Looker Studio :** Création du tableau de bord interactif.
* **GitHub :** Gestion de version et documentation.

## 📈 Tableau de bord Looker Studio
> *[Voir le rapport météo sur Looker Studio](https://datastudio.google.com/s/oEpPwB_30sM)*

## Tableau de bord interactif
# 🌤️ Pipeline & Dashboard Météo (France)

Un projet complet de Data Analysis et Data Engineering démontrant le nettoyage de données météo brutes via Python/Pandas et leur restitution sous forme de tableau de bord interactif dans Looker Studio.

👉 **[Consulter le tableau de bord Looker Studio](COLLEZ_VOTRE_LIEN_LOOKER_STUDIO_ICI)**

---

## 📌 Sommaire
- [Architecture du projet](#-architecture-du-projet)
- [Technologies utilisées](#-technologies-utilisées)
- [Fonctionnalités et pipeline](#-fonctionnalités-et-pipeline)
- [Structure du dépôt](#-structure-du-dépôt)
- [Comment reproduire le projet](#-comment-reproduire-le-projet)

---

## 🏗️ Architecture du projet
---[Données brutes (CSV)]
│
▼
[Google Colab / Python (Pandas)] ── (Nettoyage & Filtrage)
│
▼
[Données nettoyées (meteo_propre.csv)]
│
▼
[Google Looker Studio] ── (Visualisation & KPI)

## 🛠️ Technologies utilisées 

* **Langage & Traitement :** Python 3, Pandas
* **Environnement de calcul :** Google Colab
* **Visualisation :** Google Looker Studio
* **Gestion de version :** Git, GitHub

---

## ⚙️ Fonctionnalités et pipeline

1. **Ingestion & Nettoyage des données (`nettoyage_donnees_meteo.ipynb`) :**
   * Suppression des doublons stricts.
   * Standardisation des noms de villes (suppression des espaces superflus et gestion de la casse).
   * Traitement des valeurs manquantes (`NaN`) sur les températures et taux d'humidité par imputation médiane.
   * Conversion des types de données (dates au format ISO `YYYY-MM-DD`, métriques numériques).

2. **Visualisation (`Looker Studio`) :**
   * **KPIs principaux :** Température moyenne (°C) et Humidité moyenne (%).
   * **Série chronologique :** Évolution temporelle comparée des températures entre Montpellier, Lyon et Nice.
   * **Contrôles interactifs :** Filtres dynamiques par ville et plage de dates.

---

## 📂 Structure du dépôt

```text
├── README.md                     # Documentation du projet
├── meteo_brut.csv                # Jeu de données d'entrée (brut)
├── meteo_propre.csv              # Jeu de données nettoyé et exporté
└── nettoyage_donnees_meteo.ipynb # Notebook Python (Pandas)

*Projet réalisé dans le cadre de mon auto-formation aux métiers de la Data.*
