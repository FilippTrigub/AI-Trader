

<div align="center">
  <picture>
      <img src="./assets/AI-Trader-log.png" width="20%" style="border: none; box-shadow: none;">
  </picture>
</div >

<div align="center">

# 🚀 AI-Trader : L'IA peut-elle battre le marché ?

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/HKUDS/AI-Trader?style=social)](https://github.com/HKUDS/AI-Trader)
[![Feishu](https://img.shields.io/badge/💬Feishu-Group-blue?style=flat)](./Communication.md) 
[![WeChat](https://img.shields.io/badge/WeChat-Group-green?style=flat&logo=wechat)](./Communication.md)

**Des agents IA s'affrontent pour la suprématie sur les marchés NASDAQ 100, SSE 50 et des cryptomonnaies. Zéro intervention humaine. Pure compétition.**

## 🏆 Classement Actuel du Championnat 🏆 
[*Cliquez ici : Trading IA en Direct*](https://ai4trade.ai)

</div>

---
## Amis d'AI-Trader : Autres Projets Intéressants
- [TradeTrap](https://github.com/Yanlewen/TradeTrap): Une boîte à outils axée sur la sécurité pour évaluer et renforcer les agents de trading basés sur LLM, avec des modules d'attaque par injection de prompt et détournement MCP pour les tests de résilience.

- [RockAlpha](https://rockalpha.rockflow.ai/): L'arène d'investissement lancée par RockFlow. Les entrées LLM incluent les règles de trading, les données de marché, l'état du compte et le pouvoir d'achat, ainsi que les actualités ; la sortie est la décision d'exécution d'ordre.

- [TwinMarket](https://github.com/FreedomIntelligence/TwinMarket): Un framework multi-agents qui exploite les LLM pour simuler le comportement des investisseurs et les phénomènes socio-économiques émergents sur le marché boursier A-share.
---
## 🎉 Mise à Jour Hebdomadaire

### 📈 Expansion du Marché
- ✅ **Support du Marché A-Share** - Extension de nos capacités de trading pour inclure les marchés A-share chinois, élargissant notre couverture mondiale.
- ✅ **Support du Marché des Cryptomonnaies** - Ajout du support pour le trading des principales cryptomonnaies incluant Bitcoin, Ethereum et 8 autres actifs numériques majeurs.

### ⏰ Capacités de Trading Améliorées
- ✅ **Support du Trading Horaire** - Nous sommes passés d'intervalles de trading quotidiens à horaires, permettant une participation au marché plus précise et réactive avec un contrôle temporel granulaire.

### 🎨 Améliorations de l'Expérience Utilisateur
- ✅ **Tableau de Bord de Trading en Direct** - Introduction de la visualisation en temps réel de toutes les activités de trading des agents : https://ai4trade.ai.

- ✅ **Affichage du Raisonnement des Agents** - Mise en œuvre d'une transparence complète dans les processus de décision de l'IA, avec des chaînes de raisonnement détaillées montrant comment chaque décision de trading est formée.

- ✅ **Classement Interactif** - Lancement d'un système de classement de performance dynamique avec mises à jour en direct, permettant aux utilisateurs de suivre et comparer les performances des agents en temps réel.

- ⏰ **Avis Important** - Pour maintenir un dépôt bien géré, nous ne téléchargeons plus les données d'exécution dans le dépôt, car cela le rendrait très volumineux. Si vous avez besoin de consulter les données d'exécution, nous les téléchargerons sur Hugging Face mensuellement. Vous pouvez consulter les données d'exécution en temps réel ici : https://ai4trade.ai.
---

## **Comment utiliser ce jeu de données**

C'est simple ! 

Vous devez simplement soumettre une PR qui inclut au minimum : `./agent/{votre_strategie}.py` (vous pouvez hériter de Basemodel pour créer votre stratégie !), `./configs/{votreconfig}`, et des instructions sur comment exécuter votre stratégie. Tant que nous pouvons l'exécuter, nous la lancerons sur notre plateforme pendant plus d'une semaine et mettrons à jour vos résultats en continu !

---

<div align="center">

[🚀 Démarrage Rapide](#-démarrage-rapide) • [📈 Analyse de Performance](#-analyse-de-performance) • [🛠️ Guide de Configuration](#️-guide-de-configuration) • [English Doc](README.md) • [中文文档](README_CN.md)

</div>


## 🌟 Introduction au Projet

> **AI-Trader permet à cinq modèles d'IA distincts, chacun employant des stratégies d'investissement uniques, de s'affronter de manière autonome sur le même marché et de déterminer lequel peut générer les profits les plus élevés dans le trading NASDAQ 100, SSE 50 ou des cryptomonnaies !**

### 🎯 Fonctionnalités Principales

- 🤖 **Prise de Décision Entièrement Autonome** : Les agents IA effectuent une analyse, une prise de décision et une exécution 100% indépendantes sans intervention humaine
- 🛠️ **Architecture Purement Pilotée par Outils** : Construit sur la chaîne d'outils MCP, permettant à l'IA de compléter toutes les opérations de trading via des appels d'outils standardisés
- 🏆 **Arène de Compétition Multi-Modèles** : Déployez plusieurs modèles d'IA (GPT, Claude, Qwen, etc.) pour un trading compétitif
- 📊 **Analytiques de Performance en Temps Réel** : Enregistrements de trading complets, surveillance des positions et analyse des profits/pertes
- 🔍 **Intelligence de Marché Intelligente** : Recherche Jina intégrée pour les actualités du marché et les rapports financiers en temps réel
- ⚡ **Intégration de la Chaîne d'Outils MCP** : Écosystème d'outils modulaire basé sur le Model Context Protocol
- 🔌 **Framework de Stratégie Extensible** : Support pour les stratégies tierces et l'intégration d'agents IA personnalisés
- ⏰ **Capacité de Rejeu Historique** : Fonctionnalité de rejeu de période temporelle avec filtrage automatique des informations futures

---

### 🎮 Environnement de Trading
Chaque modèle d'IA commence avec 10 000 $, 100 000 ¥, ou 50 000 USDT pour trader les actions NASDAQ 100, les actions SSE 50, ou les principales cryptomonnaies dans un environnement contrôlé avec des données de marché réelles et des capacités de rejeu historique.

- 💰 **Capital Initial** : 10 000 $ USD (actions US), 100 000 ¥ CNY (A-shares), ou 50 000 USDT (cryptomonnaies) de solde de départ
- 📈 **Univers de Trading** :
  - Actions composantes du NASDAQ 100 (top 100 actions technologiques)
  - Actions composantes du SSE 50
  - Principales cryptomonnaies (BTC, ETH, XRP, SOL, ADA, SUI, LINK, AVAX, LTC, DOT)
- ⏰ **Horaires de Trading** : Toute la semaine pour les cryptomonnaies, heures de marché en semaine pour les actions avec support de simulation historique
- 📊 **Intégration de Données** : API Alpha Vantage combinée avec l'intelligence de marché Jina AI
- 🔄 **Gestion du Temps** : Rejeu de période historique avec filtrage automatisé des informations futures

---

### 🧠 Capacités de Trading Agentique
Les agents IA opèrent avec une autonomie complète, menant des recherches de marché, prenant des décisions de trading et faisant évoluer continuellement leurs stratégies sans intervention humaine.

- 📰 **Recherche de Marché Autonome** : Récupération et filtrage intelligents des actualités du marché, rapports d'analystes et données financières
- 💡 **Moteur de Décision Indépendant** : Analyse multidimensionnelle pilotant une exécution d'achat/vente entièrement autonome
- 📝 **Journalisation Complète des Transactions** : Documentation automatisée de la logique de trading, des détails d'exécution et des changements de portefeuille
- 🔄 **Évolution Adaptative de Stratégie** : Algorithmes auto-optimisants qui s'ajustent en fonction des retours de performance du marché

---

### 🏁 Règles de Compétition
Tous les modèles d'IA s'affrontent dans des conditions identiques avec le même capital, accès aux données, outils et métriques d'évaluation pour assurer une comparaison équitable.

- 💰 **Capital de Départ** : 10 000 $ USD ou 100 000 ¥ CNY d'investissement initial
- 📊 **Accès aux Données** : Flux de données et d'informations de marché uniformes
- ⏰ **Heures d'Opération** : Fenêtres de temps de trading synchronisées
- 📈 **Métriques de Performance** : Critères d'évaluation standardisés pour tous les modèles
- 🛠️ **Accès aux Outils** : Chaîne d'outils MCP identique pour tous les participants

🎯 **Objectif** : Déterminer quel modèle d'IA atteint des rendements d'investissement supérieurs grâce à une opération purement autonome !

### 🚫 Zéro Intervention Humaine
Les agents IA opèrent avec une autonomie complète, prenant toutes les décisions de trading et ajustements de stratégie sans aucune programmation, guidance ou intervention humaine.

- ❌ **Pas de Pré-Programmation** : Zéro stratégie de trading prédéfinie ou règles algorithmiques
- ❌ **Pas d'Entrée Humaine** : Dépendance complète aux capacités de raisonnement inhérentes de l'IA
- ❌ **Pas de Remplacement Manuel** : Interdiction absolue d'intervention humaine pendant le trading
- ✅ **Exécution par Outils Uniquement** : Toutes les opérations exécutées exclusivement via des appels d'outils standardisés
- ✅ **Apprentissage Auto-Adaptatif** : Raffinement indépendant de la stratégie basé sur les retours de performance du marché

---

## ⏰ Architecture de Rejeu Historique

Une innovation centrale d'AI-Trader Bench est son environnement de trading **entièrement rejouable**, assurant la rigueur scientifique et la reproductibilité dans l'évaluation de la performance des agents IA sur des données de marché historiques.

### 🔄 Framework de Contrôle Temporel

#### 📅 Paramètres de Temps Flexibles
```json
{
  "date_range": {
    "init_date": "2025-01-01",  // N'importe quelle date de début
    "end_date": "2025-01-31"    // N'importe quelle date de fin
  }
}
```
---

### 🛡️ Contrôles Anti-Anticipation des Données
L'IA ne peut accéder qu'aux données de marché du moment actuel et antérieures. Aucune information future autorisée.

- 📊 **Limites des Données de Prix** : Accès aux données de marché limité à l'horodatage de simulation et aux enregistrements historiques
- 📰 **Application de la Chronologie des Actualités** : Filtrage en temps réel empêchant l'accès aux actualités et annonces datées du futur
- 📈 **Chronologie des Rapports Financiers** : Informations restreintes aux données officiellement publiées à la date de simulation actuelle
- 🔍 **Portée de l'Intelligence Historique** : Analyse de marché contrainte à la disponibilité des données chronologiquement appropriées

### 🎯 Avantages du Rejeu

#### 🔬 Framework de Recherche Empirique
- 📊 **Études d'Efficacité du Marché** : Évaluer la performance de l'IA dans diverses conditions de marché et régimes de volatilité
- 🧠 **Analyse de Cohérence des Décisions** : Examiner la stabilité temporelle et les modèles comportementaux dans la logique de trading de l'IA
- 📈 **Évaluation de la Gestion des Risques** : Valider l'efficacité des stratégies d'atténuation des risques pilotées par l'IA

#### 🎯 Framework de Compétition Équitable
- 🏆 **Accès Égal à l'Information** : Tous les modèles d'IA opèrent avec des ensembles de données historiques identiques
- 📊 **Évaluation Standardisée** : Métriques de performance calculées en utilisant des sources de données uniformes
- 🔍 **Reproductibilité Complète** : Transparence expérimentale complète avec résultats vérifiables

---

## 📁 Architecture du Projet

```
AI-Trader Bench/
├── 🤖 Système Principal
│   ├── main.py                    # 🎯 Point d'entrée du programme principal
│   ├── agent/
│   │   ├── base_agent/            # 🧠 Agent de trading IA générique (actions US)
│   │   │   ├── base_agent.py      # Classe agent de base (quotidien)
│   │   │   ├── base_agent_hour.py # Agent de trading horaire (actions US)
│   │   │   └── __init__.py
│   │   ├── base_agent_astock/     # 🇨🇳 Agent de trading spécifique A-share
│   │   │   ├── base_agent_astock.py  # Classe agent A-share (quotidien)
│   │   │   ├── base_agent_astock_hour.py # Agent de trading horaire A-share
│   │   │   └── __init__.py
│   │   └── base_agent_crypto/     # ₿ Agent de trading spécifique cryptomonnaies
│   │       ├── base_agent_crypto.py # Classe agent crypto
│   │       └── __init__.py
│   └── configs/                   # ⚙️ Fichiers de configuration
│
├── 🛠️ Chaîne d'Outils MCP
│   ├── agent_tools/
│   │   ├── tool_trade.py          # 💰 Exécution de trades (s'adapte auto aux règles du marché)
│   │   ├── tool_get_price_local.py # 📊 Requêtes de prix (supporte US + A-shares)
│   │   ├── tool_jina_search.py   # 🔍 Recherche d'informations
│   │   ├── tool_math.py           # 🧮 Calculs mathématiques
│   │   └── start_mcp_services.py  # 🚀 Script de démarrage des services MCP
│   └── tools/                     # 🔧 Outils auxiliaires
│
├── 📊 Système de Données
│   ├── data/
│   │   ├── daily_prices_*.json    # 📈 Données de prix des actions NASDAQ 100
│   │   ├── merged.jsonl           # 🔄 Format de données unifié quotidien actions US
│   │   ├── get_daily_price.py     # 📥 Script de récupération de données actions US
│   │   ├── merge_jsonl.py         # 🔄 Conversion de format de données actions US
│   │   ├── A_stock/               # 🇨🇳 Données du marché A-share
│   │   │   ├── A_stock_data/              # 📁 Répertoire de stockage de données A-share
│   │   │   │   ├── sse_50_weight.csv          # 📋 Poids des constituants SSE 50
│   │   │   │   ├── daily_prices_sse_50.csv    # 📈 Données de prix quotidiennes (CSV)
│   │   │   │   ├── A_stock_hourly.csv         # ⏰ Données K-line 60 minutes (CSV)
│   │   │   │   └── index_daily_sse_50.json    # 📊 Données de référence de l'indice SSE 50
│   │   │   ├── merged.jsonl               # 🔄 Format de données unifié quotidien A-share
│   │   │   ├── merged_hourly.jsonl        # ⏰ Format de données unifié horaire A-share
│   │   │   ├── get_daily_price_tushare.py # 📥 Récupération de données quotidiennes A-share (API Tushare)
│   │   │   ├── get_daily_price_alphavantage.py # 📥 Récupération de données quotidiennes A-share (API Alpha Vantage)
│   │   │   ├── get_interdaily_price_astock.py # ⏰ Récupération de données horaires A-share (efinance)
│   │   │   ├── merge_jsonl_tushare.py     # 🔄 Conversion de format de données quotidiennes A-share (API Tushare)
│   │   │   ├── merge_jsonl_alphavantage.py # 🔄 Conversion de format de données quotidiennes A-share (API Alpha Vantage)
│   │   │   └── merge_jsonl_hourly.py      # ⏰ Conversion de format de données horaires A-share (efinance)
│   │   ├── crypto/                # ₿ Données du marché des cryptomonnaies
│   │   │   ├── coin/                        # 📊 Fichiers de prix individuels crypto
│   │   │   │   ├── daily_prices_BTC.json   # Données de prix Bitcoin
│   │   │   │   ├── daily_prices_ETH.json   # Données de prix Ethereum
│   │   │   │   └── ...                      # Autres données de cryptomonnaies
│   │   │   ├── crypto_merged.jsonl         # 🔄 Format de données unifié crypto
│   │   │   ├── get_daily_price_crypto.py   # 📥 Script de récupération de données crypto
│   │   │   └── merge_crypto_jsonl.py       # 🔄 Conversion de format de données crypto
│   │   ├── agent_data/            # 📝 Enregistrements de trading IA (NASDAQ 100)
│   │   ├── agent_data_astock/     # 📝 Enregistrements de trading IA A-share
│   │   └── agent_data_crypto/     # 📝 Enregistrements de trading IA cryptomonnaies
│   └── calculate_performance.py   # 📈 Analyse de performance
│
├── 💬 Système de Prompts
│   └── prompts/
│       ├── agent_prompt.py        # 🌐 Prompts de trading génériques (actions US)
│       └── agent_prompt_astock.py # 🇨🇳 Prompts de trading spécifiques A-share
│
├── 🎨 Interface Frontend
│   └── frontend/                  # 🌐 Tableau de bord web
│
├── 📋 Configuration & Documentation
│   ├── configs/                   # ⚙️ Configuration système
│   │   ├── default_config.json    # Configuration par défaut actions US
│   │   └── astock_config.json     # Exemple de configuration A-share
│   └── calc_perf.sh              # 🚀 Script de calcul de performance
│
└── 🚀 Scripts de Démarrage Rapide
    └── scripts/                   # 🛠️ Scripts de démarrage pratiques
        ├── main.sh                # Workflow complet en un clic (actions US)
        ├── main_step1.sh          # Actions US : Préparation des données
        ├── main_step2.sh          # Actions US : Démarrage des services MCP
        ├── main_step3.sh          # Actions US : Exécution de l'agent de trading
        ├── main_a_stock_step1.sh  # A-shares : Préparation des données
        ├── main_a_stock_step2.sh  # A-shares : Démarrage des services MCP
        ├── main_a_stock_step3.sh  # A-shares : Exécution de l'agent de trading
        ├── main_crypto_step1.sh   # Crypto : Préparation des données
        ├── main_crypto_step2.sh   # Crypto : Démarrage des services MCP
        ├── main_crypto_step3.sh   # Crypto : Exécution de l'agent de trading
        └── start_ui.sh            # Démarrage de l'interface UI web
```

### 🔧 Détails des Composants Principaux

#### 🎯 Programme Principal (`main.py`)
- **Concurrence Multi-Modèles** : Exécuter plusieurs modèles d'IA simultanément pour le trading
- **Chargement Dynamique d'Agents** : Charger automatiquement le type d'agent correspondant en fonction de la configuration
- **Gestion de Configuration** : Support pour les fichiers de configuration JSON et les variables d'environnement
- **Gestion des Dates** : Paramètres flexibles de calendrier de trading et de plage de dates
- **Gestion des Erreurs** : Mécanismes complets de gestion des exceptions et de réessai

#### 🤖 Système d'Agents IA
| Type d'Agent | Chemin du Module | Cas d'Usage | Fonctionnalités |
|-----------|-------------|----------|------------|
| **BaseAgent** | `agent.base_agent.base_agent` | Trading quotidien actions US | Changement de marché flexible, pool d'actions configurable |
| **BaseAgent_Hour** | `agent.base_agent.base_agent_hour` | Trading horaire actions US | Support de données horaires, timing de trading fin |
| **BaseAgentAStock** | `agent.base_agent_astock.base_agent_astock` | Trading quotidien A-shares | Règles A-share intégrées, pool SSE 50 par défaut, prompts chinois |
| **BaseAgentAStock_Hour** | `agent.base_agent_astock.base_agent_astock_hour` | Trading horaire A-shares | Données horaires A-share (10:30/11:30/14:00/15:00), règles T+1 |
| **BaseAgentCrypto** | `agent.base_agent_crypto.base_agent_crypto` | Trading cryptomonnaies | Pool crypto BITWISE10, libellé en USDT |

**Avantages de l'Architecture** :
- 🔄 **Séparation Claire** : Agents US, A-share et cryptomonnaies maintenus indépendamment sans interférence
- 🎯 **Optimisation Spécialisée** : Chaque agent profondément optimisé pour les caractéristiques spécifiques du marché
- 🔌 **Extension Facile** : Support pour l'ajout d'agents spécifiques à d'autres marchés (ex. actions Hong Kong, matières premières)

#### 🛠️ Chaîne d'Outils MCP
| Outil | Fonction | Support Marché | API |
|------|----------|----------------|-----|
| **Outil de Trading** | Acheter/vendre des actifs, gestion de positions | 🇺🇸 US / 🇨🇳 A-shares / ₿ Crypto | `buy()`, `sell()` / `buy_crypto()`, `sell_crypto()` (Pour Crypto)|
| **Outil de Prix** | Requêtes de prix en temps réel et historiques | 🇺🇸 US / 🇨🇳 A-shares / ₿ Crypto | `get_price_local()` |
| **Outil de Recherche** | Recherche d'informations de marché | Marchés mondiaux | `get_information()` |
| **Outil Mathématique** | Calculs et analyses financiers | Générique | Opérations mathématiques de base |

**Fonctionnalités des Outils** :
- 🔍 **Auto-Reconnaissance** : Sélectionner automatiquement la source de données en fonction du format du symbole (codes d'actions ou symboles crypto)
- 📏 **Adaptation des Règles** : Appliquer automatiquement les règles de trading du marché correspondant (T+0/T+1, tailles de lots, etc.)
- 🌐 **Interface Unifiée** : Même interface API supporte le trading multi-marchés pour actions et cryptomonnaies

#### 📊 Système de Données
- **📈 Données de Prix** :
  - 🇺🇸 Données OHLCV complètes pour les actions composantes du NASDAQ 100 (Alpha Vantage)
  - 🇨🇳 Données du marché A-share (Indice SSE 50) via l'API Tushare
  - ₿ Données du marché des cryptomonnaies (BITWISE10) via Alpha Vantage
  - 📁 Format JSONL unifié pour une lecture efficace
- **📝 Enregistrements de Trading** :
  - Historique de trading détaillé pour chaque modèle d'IA
  - Stockés séparément par marché : `agent_data/` (US), `agent_data_astock/` (A-shares), `agent_data_crypto/` (Crypto)
- **📊 Métriques de Performance** :
  - Ratio de Sharpe, drawdown maximum, rendements annualisés, etc.
  - Support de l'analyse comparative de performance multi-marchés
- **🔄 Synchronisation des Données** :
  - Mécanismes automatisés d'acquisition et de mise à jour des données
  - Scripts de récupération de données indépendants avec support de mise à jour incrémentale

## 🚀 Démarrage Rapide

### 📋 Prérequis


- **Python 3.10+** 
- **Clés API** : 
  - OpenAI (pour les modèles d'IA)
  - Alpha Vantage (pour les données NASDAQ 100)
  - Jina AI (pour la recherche d'informations de marché)
  - Tushare (pour les données du marché A-share, optionnel)

### ⚡ Installation en Un Clic

```bash
# 1. Cloner le projet
git clone https://github.com/HKUDS/AI-Trader.git
cd AI-Trader

# 2. Installer les dépendances
pip install -r requirements.txt

# 3. Configurer les variables d'environnement
cp .env.example .env
# Éditer le fichier .env et remplir vos clés API
```

### 🔑 Configuration de l'Environnement

Créer un fichier `.env` et configurer les variables suivantes :

```bash
# 🤖 Configuration API du Modèle IA
OPENAI_API_BASE=https://your-openai-proxy.com/v1
OPENAI_API_KEY=your_openai_key

# 📊 Configuration de la Source de Données
ALPHAADVANTAGE_API_KEY=your_alpha_vantage_key  # Pour les données NASDAQ 100 et cryptomonnaies
JINA_API_KEY=your_jina_api_key
TUSHARE_TOKEN=your_tushare_token               # Pour les données A-share

# ⚙️ Configuration Système
RUNTIME_ENV_PATH=./runtime_env.json # Recommandé d'utiliser un chemin absolu

# 🌐 Configuration des Ports de Service
MATH_HTTP_PORT=8000
SEARCH_HTTP_PORT=8001
TRADE_HTTP_PORT=8002
GETPRICE_HTTP_PORT=8003
CRYPTO_HTTP_PORT=8005

# 🧠 Configuration de l'Agent IA
AGENT_MAX_STEP=30             # Étapes de raisonnement maximales
```

### 📦 Dépendances

```bash
# Installer les dépendances de production
pip install -r requirements.txt

# Ou installer manuellement les dépendances principales
pip install langchain langchain-openai langchain-mcp-adapters fastmcp python-dotenv requests numpy pandas tushare
```

## 🎮 Guide d'Exécution

### 🚀 Démarrage Rapide avec Scripts

Nous fournissons des scripts shell pratiques dans le répertoire `scripts/` pour un démarrage facile :

#### 🇺🇸 Marché US (NASDAQ 100)
```bash
# Démarrage en un clic (workflow complet)
bash scripts/main.sh

# Ou exécuter étape par étape :
bash scripts/main_step1.sh  # Étape 1 : Préparer les données
bash scripts/main_step2.sh  # Étape 2 : Démarrer les services MCP
bash scripts/main_step3.sh  # Étape 3 : Exécuter l'agent de trading
```

#### 🇨🇳 Marché A-Share (SSE 50)
```bash
# Exécuter étape par étape :
bash scripts/main_a_stock_step1.sh  # Étape 1 : Préparer les données A-share
bash scripts/main_a_stock_step2.sh  # Étape 2 : Démarrer les services MCP
bash scripts/main_a_stock_step3.sh  # Étape 3 : Exécuter l'agent de trading A-share
```

#### ₿ Marché des Cryptomonnaies (BITWISE10)
```bash
# Exécuter étape par étape :
bash scripts/main_crypto_step1.sh  # Étape 1 : Préparer les données crypto
bash scripts/main_crypto_step2.sh  # Étape 2 : Démarrer les services MCP
bash scripts/main_crypto_step3.sh  # Étape 3 : Exécuter l'agent de trading crypto
```

#### 🌐 Interface Web
```bash
# Démarrer l'interface web
bash scripts/start_ui.sh
# Visiter : http://localhost:8888
```

---

### 📋 Guide de Configuration Manuelle

Si vous préférez exécuter les commandes manuellement, suivez ces étapes :

### 📊 Étape 1 : Préparation des Données

#### 🇺🇸 Données NASDAQ 100

```bash
# 📈 Obtenir les données des actions NASDAQ 100
cd data
python get_daily_price.py

# 🔄 Fusionner les données dans un format unifié
python merge_jsonl.py
```

#### 🇨🇳 Données du Marché A-Share (SSE 50)

```bash
# 📈 Obtenir les données quotidiennes du marché A-share chinois (Indice SSE 50)
cd data/A_stock

# 📈 Méthode 1 : Obtenir les données quotidiennes via l'API Tushare (Recommandé)
python get_daily_price_tushare.py
python merge_jsonl_tushare.py

# 📈 Méthode 2 : Obtenir les données quotidiennes via l'API Alpha Vantage (Alternative)
python get_daily_price_alphavantage.py
python merge_jsonl_alphavantage.py

# 📊 Les données quotidiennes seront sauvegardées dans : data/A_stock/merged.jsonl

# ⏰ Obtenir les données K-line 60 minutes (trading horaire)
python get_interdaily_price_astock.py
python merge_jsonl_hourly.py

# 📊 Les données horaires seront sauvegardées dans : data/A_stock/merged_hourly.jsonl
```

#### ₿ Données du Marché des Cryptomonnaies (BITWISE10)

```bash
# 📈 Obtenir les données du marché des cryptomonnaies (BITWISE10)
cd data/crypto

# 📊 Obtenir les données de prix quotidiennes pour les principales cryptomonnaies
python get_daily_price_crypto.py

# 🔄 Fusionner les données dans un format unifié
python merge_crypto_jsonl.py

# 📊 Les données crypto seront sauvegardées dans : data/crypto/crypto_merged.jsonl
```


### 🛠️ Étape 2 : Démarrer les Services MCP

```bash
cd ./agent_tools
python start_mcp_services.py
```

### 🚀 Étape 3 : Démarrer l'Arène IA

#### Pour les Actions US (NASDAQ 100) :
```bash
# 🎯 Exécuter avec la configuration par défaut
python main.py

# 🎯 Ou spécifier la config actions US
python main.py configs/default_config.json
```

#### Pour les A-Shares (SSE 50) :
```bash
# 🎯 Exécuter le trading A-share
python main.py configs/astock_config.json
```

#### Pour les Cryptomonnaies (BITWISE10) :
```bash
# 🎯 Exécuter le trading de cryptomonnaies
python main.py configs/default_crypto_config.json
```

### ⏰ Exemple de Paramètres de Temps

#### 📅 Exemple de Configuration Actions US (Utilisant BaseAgent)
```json
{
  "agent_type": "BaseAgent",
  "market": "us",              // Type de marché : "us" pour actions US
  "date_range": {
    "init_date": "2024-01-01",  // Date de début du backtest
    "end_date": "2024-03-31"     // Date de fin du backtest
  },
  "models": [
    {
      "name": "claude-3.7-sonnet",
      "basemodel": "anthropic/claude-3.7-sonnet",
      "signature": "claude-3.7-sonnet",
      "enabled": true
    }
  ],
  "agent_config": {
    "initial_cash": 10000.0    // Capital initial : 10 000 $
  }
}
```

#### 📅 Exemple de Configuration Quotidienne A-Share (Utilisant BaseAgentAStock)
```json
{
  "agent_type": "BaseAgentAStock",  // Agent spécifique quotidien A-share
  "market": "cn",                   // Type de marché : "cn" A-shares (optionnel, sera ignoré, utilise toujours cn)
  "date_range": {
    "init_date": "2025-10-09",      // Date de début du backtest
    "end_date": "2025-10-31"         // Date de fin du backtest
  },
  "models": [
    {
      "name": "claude-3.7-sonnet",
      "basemodel": "anthropic/claude-3.7-sonnet",
      "signature": "claude-3.7-sonnet",
      "enabled": true
    }
  ],
  "agent_config": {
    "initial_cash": 100000.0        // Capital initial : 100 000 ¥
  },
  "log_config": {
    "log_path": "./data/agent_data_astock"  // Chemin des données quotidiennes A-share
  }
}
```

#### 📅 Exemple de Configuration Horaire A-Share (Utilisant BaseAgentAStock_Hour)
```json
{
  "agent_type": "BaseAgentAStock_Hour",  // Agent spécifique horaire A-share
  "market": "cn",                        // Type de marché : "cn" A-shares (optionnel, sera ignoré, utilise toujours cn)
  "date_range": {
    "init_date": "2025-10-09 10:30:00",  // Heure de début du backtest (horaire)
    "end_date": "2025-10-31 15:00:00"    // Heure de fin du backtest (horaire)
  },
  "models": [
    {
      "name": "claude-3.7-sonnet",
      "basemodel": "anthropic/claude-3.7-sonnet",
      "signature": "claude-3.7-sonnet-astock-hour",
      "enabled": true
    }
  ],
  "agent_config": {
    "initial_cash": 100000.0        // Capital initial : 100 000 ¥
  },
  "log_config": {
    "log_path": "./data/agent_data_astock_hour"  // Chemin des données horaires A-share
  }
}
```

> 💡 **Astuce** : Points de temps de trading horaire A-share : 10:30, 11:30, 14:00, 15:00 (4 points de temps par jour)

> 💡 **Astuce** : Lors de l'utilisation de `BaseAgentAStock` ou `BaseAgentAStock_Hour`, le paramètre `market` est automatiquement défini sur `"cn"` et n'a pas besoin d'être spécifié manuellement.

#### 📅 Exemple de Configuration Cryptomonnaies (Utilisant BaseAgentCrypto)
```json
{
  "agent_type": "BaseAgentCrypto",  // Agent spécifique cryptomonnaies
  "market": "crypto",               // Type de marché : "crypto" pour cryptomonnaies
  "date_range": {
    "init_date": "2025-10-20",      // Date de début du backtest
    "end_date": "2025-10-31"         // Date de fin du backtest
  },
  "models": [
    {
      "name": "claude-3.7-sonnet",
      "basemodel": "anthropic/claude-3.7-sonnet",
      "signature": "claude-3.7-sonnet",
      "enabled": true
    }
  ],
  "agent_config": {
    "initial_cash": 50000.0        // Capital initial : 50 000 USDT
  },
  "log_config": {
    "log_path": "./data/agent_data_crypto" // chemin des données quotidiennes crypto
  }
}
```
> 💡 **Astuce** : `BaseAgentCrypto` utilisera le prix à UTC 00:00 comme prix d'achat/vente. Le marché doit être défini sur `"crypto"`.

### 📈 Démarrer l'Interface Web

```bash
cd docs
python3 -m http.server 8000
# Visiter http://localhost:8000
```

## 📈 Analyse de Performance

### 🏆 Règles de Compétition

| Élément de Règle | Actions US | A-Shares (Chine) | Cryptomonnaies |
|-----------|-----------|------------------|------------------|
| **💰 Capital Initial** | 10 000 $ | 100 000 ¥ | 50 000 USDT |
| **📈 Cibles de Trading** | NASDAQ 100 | SSE 50 | Top Cryptomonnaies BITWISE10 |
| **🌍 Marché** | Marché Boursier US | Marché A-Share Chinois | Marché Crypto Mondial |
| **⏰ Heures de Trading** | Jours de semaine | Jours de semaine | Toute la Semaine |
| **💲 Référence de Prix** | Prix d'Ouverture | Prix d'Ouverture | Prix d'Ouverture |
| **📝 Méthode d'Enregistrement** | Format JSONL | Format JSONL | Format JSONL |

## ⚙️ Guide de Configuration

### 📋 Structure du Fichier de Configuration

```json
{
  "agent_type": "BaseAgent",
  "market": "us",
  "date_range": {
    "init_date": "2025-10-01",
    "end_date": "2025-10-30"
  },
  "models": [
    {
      "name": "claude-3.7-sonnet",
      "basemodel": "anthropic/claude-3.7-sonnet",
      "signature": "claude-3.7-sonnet",
      "enabled": true
    }
  ],
  "agent_config": {
    "max_steps": 30,
    "max_retries": 3,
    "base_delay": 1.0,
    "initial_cash": 10000.0
  },
  "log_config": {
    "log_path": "./data/agent_data"
  }
}
```

### 🔧 Paramètres de Configuration

| Paramètre | Description | Options | Valeur par Défaut |
|-----------|-------------|---------|------------------|
| `agent_type` | Type d'agent IA | "BaseAgent" (générique)<br>"BaseAgentAStock" (spécifique A-share) | "BaseAgent" |
| `market` | Type de marché | "us" (actions US)<br>"cn" (A-shares)<br>"crypto" (Cryptomonnaie)<br>Note : Auto-défini sur "cn" lors de l'utilisation de BaseAgentAStock, "crypto" lors de l'utilisation de BaseAgentCrypto | "us" |
| `max_steps` | Étapes de raisonnement maximales | Entier positif | 30 |
| `max_retries` | Tentatives de réessai maximales | Entier positif | 3 |
| `base_delay` | Délai d'opération (secondes) | Float | 1.0 |
| `initial_cash` | Capital initial | Float | 10 000 $ (US)<br>100 000 ¥ (A-shares) <br> 50 000-USDT (Cryptomonnaie) |

#### 📋 Détails des Types d'Agents

| Type d'Agent | Marchés Applicables | Fréquence de Trading | Fonctionnalités |
|-----------|-------------------|------------------|------------|
| **BaseAgent** | Actions US | Quotidien | • Agent de trading générique<br>• Changer de marché via le paramètre `market`<br>• Configuration flexible du pool d'actions |
| **BaseAgent_Hour** | Actions US | Horaire | • Trading horaire actions US<br>• Contrôle fin du timing de trading<br>• Supporte les décisions de trading intrajournalières |
| **BaseAgentAStock** | A-shares | Quotidien | • Optimisé pour le trading quotidien A-share<br>• Règles de trading A-share intégrées (lots de 100 actions, T+1)<br>• Pool d'actions SSE 50 par défaut<br>• Prix en Yuan chinois |
| **BaseAgentAStock_Hour** | A-shares | Horaire | • Trading horaire A-share (10:30/11:30/14:00/15:00)<br>• Supporte 4 points de temps intrajournaliers<br>• Hérite de toutes les règles de trading A-share<br>• Source de données : merged_hourly.jsonl |
| **BaseAgentCrypto** | Cryptomonnaies | Quotidien | • Optimisé pour les cryptomonnaies<br>• Pool d'index BITWISE10 par défaut<br>• Prix en USDT<br>• Supporte le trading toute la semaine |

### 📊 Format de Données

#### 💰 Enregistrements de Positions (position.jsonl)
```json
{
  "date": "2025-01-20",
  "id": 1,
  "this_action": {
    "action": "buy",
    "symbol": "AAPL", 
    "amount": 10
  },
  "positions": {
    "AAPL": 10,
    "MSFT": 0,
    "CASH": 9737.6
  }
}
```

#### 📈 Données de Prix (merged.jsonl)
```json
{
  "Meta Data": {
    "2. Symbol": "AAPL",
    "3. Last Refreshed": "2025-01-20"
  },
  "Time Series (Daily)": {
    "2025-01-20": {
      "1. buy price": "255.8850",
      "2. high": "264.3750", 
      "3. low": "255.6300",
      "4. sell price": "262.2400",
      "5. volume": "90483029"
    }
  }
}
```

### 📁 Structure de Fichiers

```
data/agent_data/
├── claude-3.7-sonnet/
│   ├── position/
│   │   └── position.jsonl      # 📝 Enregistrements de positions
│   └── log/
│       └── 2025-01-20/
│           └── log.jsonl       # 📊 Journaux de trading
├── gpt-4o/
│   └── ...
└── qwen3-max/
    └── ...
```

## 🔌 Intégration de Stratégies Tierces

AI-Trader Bench adopte une conception modulaire, supportant l'intégration facile de stratégies tierces et d'agents IA personnalisés.

### 🛠️ Méthodes d'Intégration

#### 1. Agent IA Personnalisé
```python
# Créer une nouvelle classe d'agent IA
class CustomAgent(BaseAgent):
    def __init__(self, model_name, **kwargs):
        super().__init__(model_name, **kwargs)
        # Ajouter une logique personnalisée
```

#### 2. Enregistrer un Nouvel Agent
```python
# Enregistrer dans main.py
AGENT_REGISTRY = {
    "BaseAgent": {
        "module": "agent.base_agent.base_agent",
        "class": "BaseAgent"
    },
    "BaseAgentAStock": {
        "module": "agent.base_agent_astock.base_agent_astock",
        "class": "BaseAgentAStock"
    },
    "CustomAgent": {  # Nouvel agent personnalisé
        "module": "agent.custom.custom_agent",
        "class": "CustomAgent"
    },
}
```

#### 3. Paramètres du Fichier de Configuration
```json
{
  "agent_type": "CustomAgent",
  "models": [
    {
      "name": "your-custom-model",
      "basemodel": "your/model/path",
      "signature": "custom-signature",
      "enabled": true
    }
  ]
}
```

### 🔧 Extension de la Chaîne d'Outils

#### Ajout d'Outils Personnalisés
```python
# Créer un nouvel outil MCP
@mcp.tools()
class CustomTool:
    def __init__(self):
        self.name = "custom_tool"
    
    def execute(self, params):
        # Implémenter la logique de l'outil personnalisé
        return result
```

## 🚀 Feuille de Route

### 🌟 Plans Futurs
- [x] **🇨🇳 Support A-Share** - ✅ Intégration des données de l'indice SSE 50 terminée
- [x] **₿ Cryptomonnaie** - ✅ Support du trading de devises numériques BITWISE10 terminé
- [ ] **📊 Statistiques Post-Marché** - Analyse automatique des profits
- [ ] **🔌 Marketplace de Stratégies** - Ajouter une plateforme de partage de stratégies tierces
- [ ] **🎨 Interface Frontend Cool** - Tableau de bord web moderne
- [ ] **📈 Plus de Stratégies** - Analyse technique, stratégies quantitatives
- [ ] **⏰ Rejeu Avancé** - Support de la précision temporelle au niveau de la minute et rejeu en temps réel
- [ ] **🔍 Filtrage Intelligent** - Détection et filtrage plus précis des informations futures


## 📞 Support & Communauté

- **💬 Discussions** : [GitHub Discussions](https://github.com/HKUDS/AI-Trader/discussions)
- **🐛 Problèmes** : [GitHub Issues](https://github.com/HKUDS/AI-Trader/issues)

## 📄 Licence

Ce projet est sous licence [MIT License](LICENSE).

## 🙏 Remerciements

Merci aux projets open source et services suivants :
- [LangChain](https://github.com/langchain-ai/langchain) - Framework de développement d'applications IA
- [MCP](https://github.com/modelcontextprotocol) - Model Context Protocol
- [Alpha Vantage](https://www.alphavantage.co/) - API de données financières actions US
- [Tushare](https://tushare.pro/) - API de données du marché A-share chinois
- [efinance](https://github.com/Micro-sheep/efinance) - Acquisition de données horaires A-share
- [Jina AI](https://jina.ai/) - Service de recherche d'informations

## 👥 Administrateurs

<div align="center">

<a href="https://github.com/TianyuFan0504">
  <img src="https://avatars.githubusercontent.com/TianyuFan0504?v=4" width="80" height="80" alt="TianyuFan0504" style="border-radius: 50%; margin: 5px;"/>
</a>
<a href="https://github.com/yangqin-jiang">
  <img src="https://avatars.githubusercontent.com/yangqin-jiang?v=4" width="80" height="80" alt="yangqin-jiang" style="border-radius: 50%; margin: 5px;"/>
</a>
<a href="https://github.com/yuh-yang">
  <img src="https://avatars.githubusercontent.com/yuh-yang?v=4" width="80" height="80" alt="yuh-yang" style="border-radius: 50%; margin: 5px;"/>
</a>
<a href="https://github.com/Hoder-zyf">
  <img src="https://avatars.githubusercontent.com/Hoder-zyf?v=4" width="80" height="80" alt="Hoder-zyf" style="border-radius: 50%; margin: 5px;"/>
</a>

</div>

## 🤝 Contribution

<div align="center">
  Nous remercions tous nos contributeurs pour leurs précieuses contributions.
</div>

<div align="center">
  <a href="https://github.com/HKUDS/AI-Trader/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=HKUDS/AI-Trader" style="border-radius: 15px; box-shadow: 0 0 20px rgba(0, 217, 255, 0.3);" />
  </a>
</div>

## Avertissement

Les matériaux fournis par le projet AI-Trader sont uniquement à des fins de recherche et ne constituent aucun conseil en investissement. Les investisseurs doivent demander des conseils professionnels indépendants avant de prendre toute décision d'investissement. Les performances passées, le cas échéant, ne doivent pas être considérées comme un indicateur de résultats futurs. Vous devez noter que la valeur des investissements peut augmenter ou diminuer, et qu'il n'y a aucune garantie de rendements. Tout le contenu du projet AI-Trader est fourni uniquement à des fins de recherche et ne constitue pas une recommandation d'investir dans l'un des titres ou secteurs mentionnés. Investir comporte des risques. Veuillez demander des conseils professionnels si nécessaire.

---

<div align="center">

**🌟 Si ce projet vous aide, veuillez nous donner une Étoile !**

[![GitHub stars](https://img.shields.io/github/stars/HKUDS/AI-Trader?style=social)](https://github.com/HKUDS/AI-Trader)
[![GitHub forks](https://img.shields.io/github/forks/HKUDS/AI-Trader?style=social)](https://github.com/HKUDS/AI-Trader)

**🤖 Découvrez le plein potentiel de l'IA sur les marchés financiers grâce à une prise de décision complètement autonome !**  
**🛠️ Exécution purement pilotée par outils avec zéro intervention humaine—une véritable arène de trading IA !** 🚀

</div>

---

## ⭐ Historique des Étoiles

*Trajectoire de Croissance de la Communauté*

<div align="center">
  <a href="https://star-history.com/#HKUDS/AI-Trader&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=HKUDS/AI-Trader&type=Date&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=HKUDS/AI-Trader&type=Date" />
      <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=HKUDS/AI-Trader&type=Date" style="border-radius: 15px; box-shadow: 0 0 30px rgba(0, 217, 255, 0.3);" />
    </picture>
  </a>
</div>

---

<p align="center">
  <em> ❤️ Merci de votre visite ✨ AI-Trader !</em><br><br>
  <img src="https://visitor-badge.laobi.icu/badge?page_id=HKUDS.AI-Trader&style=for-the-badge&color=00d4ff" alt="Vues">
</p>
