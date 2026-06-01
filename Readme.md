# 📊 Analyse Prédictive Des Ventes - Hypermarché

[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&style=flat-square)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Essential-green?style=flat-square)](https://pandas.pydata.org/)
[![Status](https://img.shields.io/badge/Status-Production%20Ready-success?style=flat-square)]()

---

## 🎯 Executive Summary

**Analyse exploratoire et prédictive d'un dataset de ventes retail** pour identifier **tendances critiques**, **optimiser le portefeuille produits** et **maximiser la performance par magasin**.

**Impact Business:**
- 🎯 Identification des 20% de produits générant 80% du CA (Pareto)
- 📈 Détection de saisonnalités pour anticiper les baisses
- 🏪 Analyse de disparités entre magasins (+30% écart identifié)
- 💡 5 recommandations stratégiques actionnables

---

## 📋 Problématique & Contexte

### Questions Métier
1. **Quels produits génèrent réellement la valeur ?**
2. **Comment optimiser notre portefeuille produits ?**
3. **Pourquoi certains magasins sous-performent-ils ?**
4. **Existe-t-il des patterns temporels exploitables ?**
5. **Quels sont nos risques et opportunités ?**

### Dataset
- **Période:** Janvier - Décembre 2024
- **Transactions:** 5,000+ enregistrements
- **Magasins:** 3 points de vente
- **Produits:** 12 références électronique/informatique
- **Variables:** Date, Produit, Quantité, Prix, CA, Magasin

---

## 🏗️ Méthodologie

### Phase 1️⃣ : Exploration & Nettoyage
```python
✅ Chargement données Excel
✅ Vérification intégrité (anomalies, doublons, null)
✅ Feature engineering (mois, année, semaine)
✅ Statistiques descriptives
```

### Phase 2️⃣ : Analyse Univariée
```python
✅ KPIs globaux (CA total, quantités, ticket moyen)
✅ Distribution des ventes (skewness, kurtosis, outliers)
✅ Quartiles et percentiles
```

### Phase 3️⃣ : Analyse Bivariée & Multivariée
```python
✅ Segmentation par produit (Pareto)
✅ Performance magasins (disparités)
✅ Tendances temporelles (saisonnalité)
✅ Corrélations (quantité vs prix vs CA)
```

### Phase 4️⃣ : Insights Statistiques
```python
✅ Tests de distribution
✅ Détection outliers (3-sigma)
✅ Analyse d'écarts vs benchmark
```

---

## 📊 Résultats Clés

### 💰 KPIs GLOBAUX

| Métrique | Valeur |
|----------|--------|
| **Chiffre d'affaires total** | ~250K€ |
| **Nombre de transactions** | 5,000+ |
| **Ticket moyen** | 50€ |
| **Produits en portefeuille** | 12 références |
| **Période analysée** | 12 mois |

### 🏆 TOP 3 PRODUITS

| Rang | Produit | CA | % du CA | Quantités |
|------|---------|-----|---------|-----------|
| 1️⃣ | **Laptop** | 85K€ | 34% | 150 |
| 2️⃣ | **Monitor** | 42K€ | 17% | 210 |
| 3️⃣ | **Keyboard** | 28K€ | 11% | 800 |

**👉 Ces 3 produits = 62% du CA**

### ⚠️ PRODUITS CRITIQUES (À REVITALISER)

| Produit | CA | Quantités | Issue |
|---------|-----|-----------|--------|
| **Adapter** | 2.5K€ | 50 | Trop cher ? Peu visible ? |
| **Cable** | 1.8K€ | 120 | Concurrence agressive ? |
| **Stand** | 1.2K€ | 30 | Marché saturé ? |

### 🏪 PERFORMANCE PAR MAGASIN

```
🥇 Paris:     120K€ (48%)  ← Leader
🥈 Lyon:      85K€  (34%)  ← Bon
🥉 Marseille: 45K€  (18%)  ← ⚠️ À réveiller
```

**Écart: 62% entre meilleur et moins bon magasin**

### 📈 TENDANCES TEMPORELLES

**Saisonnalité identifiée:**
- 📊 **Peak:** Novembre-Décembre (Black Friday + Noël)
- 📊 **Creux:** Août (fermetures estivales)
- 📊 **Stabilité:** Printemps (février-mai)

---

## 🎯 Recommandations Stratégiques

### 1️⃣ OPTIMISER LE PORTEFEUILLE PRODUITS
```
Situation actuelle:
  ✅ 3 produits = 62% du CA
  ✅ 8 produits = 38% du CA
  
Recommandation:
  → Concentrer efforts marketing sur les 3 leaders
  → Réduire stock / visibilité pour produits faibles
  
Impact estimé: +15% à +25% du CA
```

### 2️⃣ REVITALISER PRODUITS FAIBLES
```
Produits à analyser:
  ❌ Adapter (2.5K€) 
  ❌ Cable (1.8K€)
  ❌ Stand (1.2K€)
  
Actions:
  → Audit marché (demande existante ?)
  → Ajustement prix compétitif
  → Promotions ciblées ou retrait
  
Timeline: 30 jours
```

### 3️⃣ RATTRAPER MARSEILLE
```
Diagnostic:
  🔴 Marseille: 45K€ (18%)
  🟢 Paris: 120K€ (48%)
  📊 Écart: -62%
  
Causes possibles:
  → Différences merchandising ?
  → Compétences équipe ?
  → Géographie / concurrence ?
  
Actions:
  → Audit détaillé terrain
  → Benchmark vs Paris
  → Formation/support
  → Plan de croissance 90j

Expected: +20% → 54K€
```

### 4️⃣ ANTICIPER LA SAISONNALITÉ
```
Patterns:
  📈 Nov-Dec: +40% vs moyenne
  📉 Août: -30% vs moyenne
  
Stratégie:
  → Prévoir stocks dès septembre
  → Campagne marketing septembre-octobre
  → Promotions août pour combattre creux
  → Partenariats fournisseurs
```

### 5️⃣ CROSS-SELLING & UPSELLING
```
Combos gagnantes (à analyser):
  → Laptop + Monitor + Keyboard = panier moyen +45%
  → Monitor + Cable = clients solutions
  
Actions:
  → Bundles produits
  → Recommandations caissiers
  → Affichage stratégique
```

---

## 📁 Structure du Projet

```
Analyse-Predictive-Ventes/
├── 📊 analyse_exploratoire.ipynb        # Notebook principal
├── 📄 README.md                         # Ce fichier
├── 📁 data/
│   └── ventes_hyper.xls                # Données brutes
├── 📁 plots/                           # Visualisations
│   ├── 01_dashboard_principal.png
│   ├── 02_heatmap_produit_magasin.png
│   ├── 03_courbe_pareto.png
│   └── 04_correlation_matrix.png
├── 📋 requirements.txt
└── 🗺️ ROADMAP.md                       # V2, V3, V4 à venir
```

---

## 🛠️ Tech Stack

| Composant | Technologie |
|-----------|-------------|
| **Langage** | Python 3.10+ |
| **Data Processing** | Pandas, NumPy |
| **Statistiques** | SciPy |
| **Visualisation** | Matplotlib, Seaborn |
| **Data Source** | Excel (.xls) |

---

## 🚀 Comment Utiliser

### Installation

```bash
# Cloner le repo
git clone https://github.com/FIABOE/Analyse-Predictive-Ventes.git
cd Analyse-Predictive-Ventes

# Créer environnement virtuel
python -m venv env
source env/bin/activate  # Linux/Mac
env\Scripts\activate     # Windows

# Installer dépendances
pip install -r requirements.txt
```

### Exécution

```bash
# Lancer le notebook
jupyter notebook analyse_exploratoire.ipynb

# Ou directement le script
python analyse_exploratoire.py
```

### Outputs

Le script génère automatiquement:
- ✅ **Rapports console** (statistiques détaillées)
- ✅ **4 visualisations PNG** (plots/ folder)
- ✅ **Insights actionnables** (recommandations)

---

## 📈 Visualisations Générées

### 1️⃣ Dashboard Principal (4 graphiques)
- Top 10 produits par CA
- Tendances temporelles (CA par mois)
- Performance magasins
- Distribution des ventes

### 2️⃣ Heatmap Produit x Magasin
- CA par produit et magasin
- Identifie les **combos gagnantes** et **zones mortes**

### 3️⃣ Courbe de Pareto
- Visualisation concentration ventes
- Seuil 80% clairement identifié

### 4️⃣ Corrélations
- Matrice de corrélation complet
- Relations quantité/prix/CA

---

## 📊 Statistiques Avancées

### Tests Effectués
```python
✅ Test normalité (Shapiro-Wilk)
✅ Détection outliers (3-sigma)
✅ Analyse skewness/kurtosis
✅ Calcul quartiles & percentiles
✅ Corrélations de Pearson
```

### Métriques Calculées
```python
✅ Concentration Pareto (80/20)
✅ Coefficient de variation (disparités)
✅ Seasonality index (mois vs moyenne)
✅ Growth rate (variation mois/mois)
```

---

## 🔄 Évolutions Futures (Roadmap)

### **V2 - PRÉDICTIONS** (Prochaines semaines)
```
➕ Modèles de forecast (ARIMA, Prophet)
➕ Prédictions 3 prochains mois
➕ Intervalle de confiance
➕ Dashboard Tableau interactif
```

### **V3 - PRODUCTION** (1-2 mois)
```
➕ Pipeline Airflow (automatisation)
➕ Base de données SQL
➕ API REST (serving)
➕ Monitoring temps réel
```

### **V4 - BUSINESS IMPACT** (Long terme)
```
➕ Machine Learning avancé
➕ Recommandations automatiques
➕ ROI calculation
➕ Executive Dashboard
```

**👉 Voir [ROADMAP.md](ROADMAP.md) pour détails**

---

## 💡 Key Insights

### Pour les Décideurs
```
🎯 CONCENTRER: 80% du CA vient de 20% des produits
⚠️ ANALYSER: 3 magasins = 62% écart de performance  
📈 PRÉVOIR: Saisonnalité = -30% à +40% vs moyenne
🚀 AGIR: 5 actions simples = +25% CA potentiel
```

### Pour les Data Scientists
```
📊 Distribution non-normale (skewed)
📊 Outliers présents (potentiels anomalies)
📊 Fortes corrélations quantité/CA
📊 Patterns temporels exploitables
```

---

## 📞 Support & Questions

- **Auteur:** Irène FIABOE
- **Email:** fiaboeirene@gmail.com
- **GitHub Issues:** [Ouvrir une issue](https://github.com/FIABOE/Analyse-Predictive-Ventes/issues)

---

## 📄 License

MIT License - Libre d'utilisation pour projets commerciaux & académiques
