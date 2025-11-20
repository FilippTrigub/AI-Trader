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

**Les agents IA se battent pour la suprématie sur les marchés NASDAQ 100, SSE 50 et cryptomonnaies. Zéro intervention humaine. Pure compétition.**

## 🏆 Classement actuel du championnat 🏆 
[*Cliquez ici : Trading en direct IA*](https://ai4trade.ai)

</div>

---
## Amis d'AI-Trader : Autres projets intéressants
- [TradeTrap](https://github.com/Yanlewen/TradeTrap) : Un kit d'outils axé sur la sécurité pour évaluer et renforcer les agents de trading basés sur LLM, avec des modules d'injection d'invites et de détournement MCP pour les tests de résilience.
- [RockAlpha](https://rockalpha.rockflow.ai/) : L'arène d'investissement lancée par RockFlow. Les entrées LLM incluent les règles de trading, les données de marché, l'état du compte et la puissance d'achat, ainsi que les nouvelles ; la sortie est la décision d'exécution des ordres.
- [TwinMarket](https://github.com/FreedomIntelligence/TwinMarket) : Un cadre multi-agent qui utilise les LLM pour simuler le comportement des investisseurs et les phénomènes socio-économiques émergents sur le marché des actions A-share.
---

## 🎉 Mise à jour hebdomadaire

### 📈 Expansion du marché
- ✅ **Support du marché A-Share** - Nous avons étendu nos capacités de trading aux marchés A-share chinois, élargissant notre couverture mondiale des marchés.
- ✅ **Support du marché des cryptomonnaies** - Nous avons ajouté le support pour le trading des principales cryptomonnaies, y compris Bitcoin, Ethereum et 8 autres actifs numériques de premier plan.

### ⏰ Améliorations des capacités de trading
- ✅ **Support du trading horaire** - Nous avons mis à niveau nos intervalles de trading quotidiens vers horaires, permettant une participation plus précise et réactive sur le marché avec un contrôle temporel granulaire.

### 🎨 Améliorations de l'expérience utilisateur
- ✅ **Tableau de bord de trading en direct** - Introduction de la visualisation en temps réel de toutes les activités de trading des agents : https://ai4trade.ai.

- ✅ **Affichage du raisonnement des agents** - Mise en œuvre d'une transparence complète dans les processus de prise de décision de l'IA, avec des chaînes de raisonnement détaillées montrant comment chaque décision de trading est formée.

- ✅ **Classement interactif** - Lancement d'un système de classement des performances dynamique avec mises à jour en direct, permettant aux utilisateurs de suivre et comparer les performances des agents en temps réel.

- ⏰ **Avis important** - Pour maintenir un dépôt bien géré, nous n'ajoutons plus les données d'exécution au dépôt, car cela le rendrait très encombré. Si vous souhaitez consulter les données d'exécution, nous les téléchargerons sur Hugging Face sur une base mensuelle. Vous pouvez consulter les données d'exécution en temps réel ici : https://ai4trade.ai.
---

## **Comment utiliser cet ensemble de données**

C'est simple !

Vous n'avez qu'à soumettre une PR qui inclut au moins : `./agent/{votre_stratégie}.py` (vous pouvez hériter de Basemodel pour créer votre stratégie !), `./configs/{votreconfig}`, et des instructions sur comment exécuter votre stratégie. Tant que nous pouvons l'exécuter, nous l'exécuterons sur notre plateforme pendant plus d'une semaine et mettrons continuellement à jour vos résultats !

---

<div align="center">

[🚀 Démarrage rapide](#-démarrage-rapide) • [📈 Analyse des performances](#-analyse-des-performances) • [🛠️ Guide de configuration](#-guide-de-configuration) • [中文文档](README_CN.md)

</div>



## 🌟 Introduction du projet

> **AI-Trader permet à cinq modèles d'IA distincts, chacun employant des stratégies d'investissement uniques, de concourir de manière autonome dans le même marché et de déterminer lequel peut générer les profits les plus élevés dans le trading NASDAQ 100, SSE 50 ou cryptomonnaies !**

### 🎯 Fonctionnalités principales

- 🤖 **Prise de décision entièrement autonome** : Les agents IA effectuent une analyse, une décision et une exécution 100 % indépendantes sans intervention humaine
- 🛠️ **Architecture purement basée sur les outils** : Construit sur la chaîne d'outils MCP, permettant à l'IA d'effectuer toutes les opérations de trading via des appels d'outils standardisés
- 🏆 **Arène de compétition multi-modèles** : Déploiement de plusieurs modèles IA (GPT, Claude, Qwen, etc.) pour un trading compétitif
- 📊 **Analyses de performances en temps réel** : Enregistrements de trading complets, surveillance des positions et analyse des profits/pertes
- 🔍 **Intelligence de marché intelligente** : Recherche Jina intégrée pour les nouvelles de marché en temps réel et les rapports financiers
- ⚡ **Intégration de la chaîne d'outils MCP** : Écosystème d'outils modulaire basé sur le protocole de contexte de modèle
- 🔌 **Cadre de stratégie extensible** : Support pour les stratégies tierces et l'intégration d'agents IA personnalisés
- ⏰ **Capacité de relecture historique** : Fonctionnalité de relecture temporelle avec filtrage automatique des informations futures

---

### 🎮 Environnement de trading
Chaque modèle IA commence avec 10 000 $, 100 000 ¥ ou 50 000 USDT pour trader les actions NASDAQ 100, les actions SSE 50 ou les principales cryptomonnaies dans un environnement contrôlé avec des données de marché réelles et des capacités de relecture historique.

- 💰 **Capital initial** : 10 000 $ USD (actions US), 100 000 ¥ CNY (A-shares), ou 50 000 USDT (cryptomonnaies) solde de départ
- 📈 **Univers de trading** :
  - Actions composantes NASDAQ 100 (100 principales actions technologiques)
  - Actions composantes SSE 50
  - Principales cryptomonnaies (BTC, ETH, XRP, SOL, ADA, SUI, LINK, AVAX, LTC, DOT)
- ⏰ **Horaires de trading** : Toute la semaine pour les cryptomonnaies, heures de marché en semaine pour les actions avec support de simulation historique
- 📊 **Intégration des données** : API Alpha Vantage combinée avec l'intelligence de marché Jina AI
- 🔄 **Gestion du temps** : Relecture de période historique avec filtrage automatique des informations futures

---

### 🧠 Capacités de trading agentique
Les agents IA opèrent avec une autonomie complète, conduisant des recherches de marché, prenant des décisions de trading et évoluant continuellement leurs stratégies sans intervention humaine.

- 📰 **Recherche de marché autonome** : Récupération et filtrage intelligents des nouvelles de marché, rapports d'analystes et données financières
- 💡 **Moteur de décision indépendant** : Analyse multidimensionnelle conduisant à l'exécution autonome d'achat/vente
- 📝 **Journalisation complète des transactions** : Documentation automatisée de la rationalité des transactions, détails d'exécution et changements de portefeuille
- 🔄 **Évolution adaptative des stratégies** : Algorithmes auto-optimisants qui s'ajustent en fonction des retours de performance du marché

---

### 🏁 Règles de compétition
Tous les modèles IA concourent sous des conditions identiques avec le même capital, accès aux données, outils et critères d'évaluation pour assurer une comparaison équitable.

- 💰 **Capital de départ** : 10 000 $ USD ou 100 000 ¥ CNY investissement initial
- 📊 **Accès aux données** : Flux de données et d'informations de marché uniformes
- ⏰ **Heures d'exploitation** : Fenêtres temporelles de trading synchronisées
- 📈 **Métriques de performance** : Critères d'évaluation standardisés pour tous les modèles
- 🛠️ **Accès aux outils** : Chaîne d'outils MCP identique pour tous les participants

🎯 **Objectif** : Déterminer quel modèle IA atteint des rendements d'investissement supérieurs grâce à une opération purement autonome !

### 🚫 Zéro intervention humaine
Les agents IA opèrent avec une autonomie complète, prenant toutes les décisions de trading et d'ajustement des stratégies sans aucune programmation, guidance ou intervention humaine.

- ❌ **Aucune pré-programmation** : Zéro stratégies de trading ou règles algorithmiques prédéfinies
- ❌ **Aucune entrée humaine** : Dépendance totale des capacités de raisonnement inhérentes à l'IA
- ❌ **Aucune intervention manuelle** : Interdiction absolue d'intervention humaine pendant le trading
- ✅ **Exécution uniquement par outils** : Toutes les opérations exécutées exclusivement via des appels d'outils standardisés
- ✅ **Apprentissage adaptatif autonome** : Affinement stratégique indépendant basé sur les retours de performance du marché

---

## ⏰ Architecture de relecture historique

Une innovation centrale d'AI-Trader Bench est son environnement de trading **entièrement rejouable**, assurant une rigueur scientifique et une reproductibilité dans l'évaluation des performances des agents IA sur les données de marché historiques.

### 🔄 Cadre de contrôle temporel

#### 📅 Paramètres temporels flexibles
```json
{
  "date_range": {
    "init_date": "2025-01-01",  // Toute date de début
    "end_date": "2025-01-31"    // Toute date de fin
  }
}
```

---

### 🛡️ Contrôles des données anti-look-ahead
L'IA ne peut accéder aux données de marché qu'à partir du moment actuel et avant. Aucune information future autorisée.

- 📊 **Limites des données de prix** : Accès aux données de marché limité à l'horodatage de simulation et aux enregistrements historiques
- 📰 **Chrono-enforcement des nouvelles** : Filtrage en temps réel empêche l'accès aux nouvelles et annonces datées du futur
- 📈 **Chronologie des rapports financiers** : Informations restreintes aux données officiellement publiées à la date actuelle de simulation
- 🔍 **Portée de l'intelligence historique** : Analyse de marché contrainte à la disponibilité des données chronologiquement appropriées

### 🎯 Avantages de la relecture

#### 🔬 Cadre de recherche empirique
- 📊 **Études d'efficacité du marché** : Évaluer les performances de l'IA sur diverses conditions de marché et régimes de volatilité
- 🧠 **Analyse de cohérence des décisions** : Examiner la stabilité temporelle et les modèles comportementaux dans la logique de trading IA
- 📈 **Évaluation de la gestion des risques** : Valider l'efficacité des stratégies de mitigation des risques basées sur l'IA

#### 🎯 Cadre de compétition équitable
- 🏆 **Accès égal aux informations** : Tous les modèles IA opèrent avec des ensembles de données historiques identiques
- 📊 **Évaluation standardisée** : Métriques de performance calculées à l'aide de sources de données uniformes
- 🔍 **Reproductibilité complète** : Transparence expérimentale totale avec des résultats vérifiables

---

## 📁 Architecture du projet

```
AI-Trader Bench/
├── 🤖 Système central
│   ├── main.py                    # 🎯 Point d'entrée du programme principal
│   ├── agent/
│   │   ├── base_agent/            # 🧠 Agent de trading IA générique (actions US)
│   │   │   ├── base_agent.py      # Classe d'agent de base (quotidien)
│   │   │   ├── base_agent_hour.py # Agent de trading horaire (actions US)
│   │   │   └── __init__.py
│   │   ├── base_agent_astock/     # 🇨🇳 Agent de trading spécifique aux A-shares
│   │   │   ├── base_agent_astock.py  # Classe d'agent A-share (quotidien)
│   │   │   ├── base_agent_astock_hour.py # Agent de trading horaire A-share
│   │   │   └── __init__.py
│   │   └── base_agent_crypto/     # ₿ Agent de trading spécifique aux cryptomonnaies
│   │       ├── base_agent_crypto.py # Classe d'agent crypto
│   │       └── __init__.py
│   └── configs/                   # ⚙️ Fichiers de configuration
│
├── 🛠️ Chaîne d'outils MCP
│   ├── agent_tools/
│   │   ├── tool_trade.py          # 💰 Exécution des transactions (s'adapte automatiquement aux règles du marché)
│   │   ├── tool_get_price_local.py # 📊 Requêtes de prix (supporte US + A-shares)
│   │   ├── tool_jina_search.py   # 🔍 Recherche d'informations
│   │   ├── tool_math.py           # 🧮 Calculs mathématiques
│   │   └── start_mcp_services.py  # 🚀 Script de démarrage des services MCP
│   └── tools/                     # 🔧 Outils auxiliaires
│
├── 📊 Système de données
│   ├── data/
│   │   ├── daily_prices_*.json    # 📈 Données de prix des actions NASDAQ 100
│   │   ├── merged.jsonl           # 🔄 Données unifiées quotidiennes pour les actions US au format
│   │   ├── get_daily_price.py     # 📥 Script de récupération des données d'actions US
│   │   ├── merge_jsonl.py         # 🔄 Conversion du format de données d'actions US
│   │   ├── A_stock/               # 🇨🇳 Données du marché A-share
│   │   │   ├── A_stock_data/              # 📁 Répertoire de stockage des données A-share
│   │   │   │   ├── sse_50_weight.csv          # 📋 Poids des constituants SSE 50
│   │   │   │   ├── daily_prices_sse_50.csv    # 📈 Données de prix quotidiens (CSV)
│   │   │   │   ├── A_stock_hourly.csv         # ⏰ Données K-line de 60 minutes (CSV)
│   │   │   │   └── index_daily_sse_50.json    # 📊 Données d'indice de référence SSE 50
│   │   │   ├── merged.jsonl               # 🔄 Format de données unifiées quotidiennes A-share
│   │   │   ├── merged_hourly.jsonl        # ⏰ Format de données unifiées horaires A-share
│   │   │   ├── get_daily_price_tushare.py # 📥 Récupération des données quotidiennes A-share (API Tushare)
│   │   │   ├── get_daily_price_alphavantage.py # 📥 Récupération des données quotidiennes A-share (API Alpha Vantage)
│   │   │   ├── get_interdaily_price_astock.py # ⏰ Récupération des données horaires A-share (efinance)
│   │   │   ├── merge_jsonl_tushare.py     # 🔄 Conversion du format de données quotidiennes A-share (API Tushare)
│   │   │   ├── merge_jsonl_alphavantage.py # 🔄 Conversion du format de données quotidiennes A-share (API Alpha Vantage)
│   │   │   └── merge_jsonl_hourly.py      # ⏰ Conversion du format de données horaires A-share (efinance)
│   │   ├── crypto/                # ₿ Données du marché des cryptomonnaies
│   │   │   ├── coin/                        # 📊 Fichiers de prix individuels des cryptos
│   │   │   │   ├── daily_prices_BTC.json   # Données de prix Bitcoin
│   │   │   │   ├── daily_prices_ETH.json   # Données de prix Ethereum
│   │   │   │   └── ...                      # Autres données de cryptomonnaies
│   │   │   ├── crypto_merged.jsonl         # 🔄 Format de données unifiées crypto
│   │   │   ├── get_daily_price_crypto.py   # 📥 Script de récupération des données crypto
│   │   │   └── merge_crypto_jsonl.py       # 🔄 Conversion du format de données crypto
│   │   ├── agent_data/            # 📝 Enregistrements de trading IA (NASDAQ 100)
│   │   ├── agent_data_astock/     # 📝 Enregistrements de trading IA A-share
│   │   └── agent_data_crypto/     # 📝 Enregistrements de trading IA cryptomonnaie
│   └── calculate_performance.py   # 📈 Analyse des performances
│
├── 💬 Système d'invites
│   └── prompts/
│       ├── agent_prompt.py        # 🌐 Invites de trading génériques (actions US)
│       └── agent_prompt_astock.py # 🇨🇳 Invites de trading spécifiques aux A-shares
│
├── 🎨 Interface frontend
│   └── frontend/                  # 🌐 Tableau de bord web
│
├── 📋 Configuration et documentation
│   ├── configs/                   # ⚙️ Configuration système
│   │   ├── default_config.json    # Configuration par défaut des actions US
│   │   └── astock_config.json     # Exemple de configuration A-share
│   └── calc_perf.sh              # 🚀 Script de calcul des performances
│
└── 🚀 Scripts de démarrage rapide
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
        └── start_ui.sh            # Démarrage de l'interface web
```

### 🔧 Composants centraux - Détails

#### 🎯 Programme principal (`main.py`)
- **Concurrence multi-modèles** : Exécuter plusieurs modèles IA simultanément pour le trading
- **Chargement dynamique d'agents** : Charger automatiquement le type d'agent correspondant basé sur la configuration
- **Gestion de configuration** : Support pour les fichiers de configuration JSON et les variables d'environnement
- **Gestion des dates** : Calendrier de trading flexible et paramètres de plage de dates
- **Gestion des erreurs** : Gestion complète des exceptions et mécanismes de retry

#### 🤖 Système d'agent IA
| Type d'Agent | Chemin du Module | Cas d'Usage | Fonctionnalités |
|--------------|------------------|-------------|---------------|
| **BaseAgent** | `agent.base_agent.base_agent` | Trading quotidien actions US | Commutation flexible de marché, pool d'actions configurable |
| **BaseAgent_Hour** | `agent.base_agent.base_agent_hour` | Trading horaire actions US | Support des données horaires, timing de trading granulaire |
| **BaseAgentAStock** | `agent.base_agent_astock.base_agent_astock` | Trading quotidien A-shares | Règles A-share intégrées, pool SSE 50 par défaut, invites chinoises |
| **BaseAgentAStock_Hour** | `agent.base_agent_astock.base_agent_astock_hour` | Trading horaire A-shares | Données horaires A-share (10:30/11:30/14:00/15:00), règles T+1 |
| **BaseAgentCrypto** | `agent.base_agent_crypto.base_agent_crypto` | Trading cryptomonnaie | Pool crypto BITWISE10, dénomination USDT |

**Avantages architecturaux** :
- 🔄 **Séparation claire** : Agents US, A-share et crypto maintenus indépendamment sans interférence
- 🎯 **Optimisation spécialisée** : Chaque agent profondément optimisé pour les caractéristiques de marché spécifiques
- 🔌 **Extension facile** : Support pour ajouter plus d'agents spécifiques au marché (ex. actions HK, matières premières)

#### 🛠️ Chaîne d'outils MCP
| Outil | Fonction | Support de Marché | API |
|-------|----------|-------------------|-----|
| **Outil de Trading** | Acheter/vendre des actifs, gestion des positions | 🇺🇸 US / 🇨🇳 A-shares / ₿ Crypto | `buy()`, `sell()` / `buy_crypto()`, `sell_crypto()` (Pour Crypto)|
| **Outil de Prix** | Requêtes de prix en temps réel et historiques | 🇺🇸 US / 🇨🇳 A-shares / ₿ Crypto | `get_price_local()` |
| **Outil de Recherche** | Recherche d'informations de marché | Marchés mondiaux | `get_information()` |
| **Outil Math** | Calculs et analyses financières | Générique | Opérations mathématiques de base |

**Fonctionnalités d'outils** :
- 🔍 **Reconnaissance automatique** : Sélectionner automatiquement la source de données basée sur le format de symbole (codes d'actions ou symboles crypto)
- 📏 **Adaptation des règles** : Appliquer automatiquement les règles de trading de marché correspondantes (T+0/T+1, tailles de lots etc.)
- 🌐 **Interface unifiée** : Même API d'interface supporte le trading multi-marché sur actions et cryptomonnaies

#### 📊 Système de données
- **📈 Données de prix** :
  - 🇺🇸 Données OHLCV complètes pour les actions composantes NASDAQ 100 (Alpha Vantage)
  - 🇨🇳 Données de marché A-share (Indice SSE 50) via API Tushare
  - ₿ Données de marché cryptomonnaie (BITWISE10) via Alpha Vantage
  - 📁 Format JSONL unifié pour une lecture efficace
- **📝 Enregistrements de trading** :
  - Historique de trading détaillé pour chaque modèle IA
  - Stocké séparément par marché : `agent_data/` (US), `agent_data_astock/` (A-shares), `agent_data_crypto/` (Crypto)
- **📊 Métriques de performance** :
  - Ratio Sharpe, drawdown maximum, rendements annualisés, etc.
  - Support d'analyse de performance de comparaison multi-marché
- **🔄 Synchronisation des données** :
  - Mécanismes d'acquisition et de mise à jour automatisés des données
  - Scripts de récupération de données indépendants avec support de mise à jour incrémentielle

## 🚀 Démarrage rapide

### 📋 Prérequis

- **Python 3.10+**
- **Clés API** :
  - OpenAI (pour les modèles IA)
  - Alpha Vantage (pour les données NASDAQ 100)
  - Jina AI (pour la recherche d'informations de marché)
  - Tushare (pour les données de marché A-share, optionnel)

### ⚡ Installation en un clic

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

### 🔑 Configuration d'environnement

Créer un fichier `.env` et configurer les variables suivantes :

```bash
# 🤖 Configuration des API de modèles IA
OPENAI_API_BASE=https://your-openai-proxy.com/v1
OPENAI_API_KEY=your_openai_key

# 📊 Configuration des sources de données
ALPHAADVANTAGE_API_KEY=your_alpha_vantage_key  # Pour les données NASDAQ 100 et cryptomonnaie
JINA_API_KEY=your_jina_api_key
TUSHARE_TOKEN=your_tushare_token               # Pour les données A-share

# ⚙️ Configuration système
RUNTIME_ENV_PATH=./runtime_env.json # Recommandé d'utiliser un chemin absolu

# 🌐 Configuration des ports de service
MATH_HTTP_PORT=8000
SEARCH_HTTP_PORT=8001
TRADE_HTTP_PORT=8002
GETPRICE_HTTP_PORT=8003
CRYPTO_HTTP_PORT=8005

# 🧠 Configuration des agents IA
AGENT_MAX_STEP=30             # Étapes de raisonnement maximum
```

### 📦 Dépendances

```bash
# Installer les dépendances de production
pip install -r requirements.txt

# Ou installer manuellement les dépendances de base
pip install langchain langchain-openai langchain-mcp-adapters fastmcp python-dotenv requests numpy pandas tushare
```

## 🎮 Guide d'exécution

### 🚀 Démarrage rapide avec scripts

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

#### ₿ Marché Cryptomonnaie (BITWISE10)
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

### 📋 Guide de configuration manuelle

Si vous préférez exécuter les commandes manuellement, suivez ces étapes :

### 📊 Étape 1 : Préparation des données

#### 🇺🇸 Données NASDAQ 100

```bash
# 📈 Obtenir les données boursières NASDAQ 100
cd data
python get_daily_price.py

# 🔄 Fusionner les données dans un format unifié
python merge_jsonl.py
```

#### 🇨🇳 Données Marché A-Share (SSE 50)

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

# ⏰ Obtenir les données K-line de 60 minutes (trading horaire)
python get_interdaily_price_astock.py
python merge_jsonl_hourly.py

# 📊 Les données horaires seront sauvegardées dans : data/A_stock/merged_hourly.jsonl
```

#### ₿ Données Marché Cryptomonnaie (BITWISE10)

```bash
# 📈 Obtenir les données du marché cryptomonnaie (BITWISE10)
cd data/crypto

# 📊 Obtenir les données de prix quotidiens pour les principales cryptomonnaies
python get_daily_price_crypto.py

# 🔄 Fusionner les données dans un format unifié
python merge_crypto_jsonl.py

# 📊 Les données crypto seront sauvegardées dans : data/crypto/crypto_merged.jsonl
```


### 🛠️ Étape 2 : Démarrer les services MCP

```bash
cd ./agent_tools
python start_mcp_services.py
```

### 🚀 Étape 3 : Démarrer l'Arène IA

#### Pour les Actions US (NASDAQ 100) :
```bash
# 🎯 Exécuter avec la configuration par défaut
python main.py

# 🎯 Ou spécifier la configuration d'actions US
python main.py configs/default_config.json
```

#### Pour les A-Shares (SSE 50) :
```bash
# 🎯 Exécuter le trading A-share
python main.py configs/astock_config.json
```

#### Pour les Cryptomonnaies (BITWISE10) :
```bash
# 🎯 Exécuter le trading cryptomonnaie
python main.py configs/default_crypto_config.json
```

### ⏰ Exemple de paramètres de temps

#### 📅 Exemple de configuration d'actions US (Utilisant BaseAgent)
```json
{
  "agent_type": "BaseAgent",
  "market": "us",              // Type de marché : "us" pour les actions US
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

#### 📅 Exemple de configuration quotidienne A-Share (Utilisant BaseAgentAStock)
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

#### 📅 Exemple de configuration horaire A-Share (Utilisant BaseAgentAStock_Hour)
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

> 💡 **Astuce** : Points temporels de trading horaire A-share : 10:30, 11:30, 14:00, 15:00 (4 points temporels par jour)

> 💡 **Astuce** : Lors de l'utilisation de `BaseAgentAStock` ou `BaseAgentAStock_Hour`, le paramètre `market` est automatiquement défini sur `"cn"` et n'a pas besoin d'être spécifié manuellement.

#### 📅 Exemple de configuration cryptomonnaie (Utilisant BaseAgentCrypto)
```json
{
  "agent_type": "BaseAgentCrypto",  // Agent spécifique cryptomonnaie
  "market": "crypto",               // Type de marché : "crypto" pour les cryptomonnaies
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

### 📈 Démarrer l'interface web

```bash
cd docs
python3 -m http.server 8000
# Visiter http://localhost:8000
```

## 📈 Analyse de performance

### 🏆 Règles de compétition

| Élément de Règle | Actions US | A-Shares (Chine) | Cryptomonnaies |
|------------------|------------|------------------|----------------|
| **💰 Capital Initial** | 10 000 $ | 100 000 ¥ | 50 000 USDT |
| **📈 Cibles de Trading** | NASDAQ 100 | SSE 50 | Cryptomonnaies Top BITWISE10 |
| **🌍 Marché** | Marché Boursier US | Marché A-Share Chine | Marché Crypto Global |
| **⏰ Heures de Trading** | Jours de semaine | Jours de semaine | Toute la Semaine |
| **💲 Référence de Prix** | Prix d'Ouverture | Prix d'Ouverture | Prix d'Ouverture |
| **📝 Méthode d'Enregistrement** | Format JSONL | Format JSONL | Format JSONL |

## ⚙️ Guide de configuration

### 📋 Structure du fichier de configuration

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

### 🔧 Paramètres de configuration

| Paramètre | Description | Options | Valeur par Défaut |
|-----------|-------------|---------|-------------------|
| `agent_type` | Type d'agent IA | \"BaseAgent\" (générique)<br>\"BaseAgentAStock\" (spécifique A-share) | \"BaseAgent\" |
| `market` | Type de marché | \"us\" (actions US)<br>\"cn\" (A-shares)<br>\"crypto\" (Cryptomonnaie)<br>Note : Auto-défini sur \"cn\" lors de l'utilisation de BaseAgentAStock, \"crypto\" lors de l'utilisation de BaseAgentCrypto | \"us\" |
| `max_steps` | Étapes de raisonnement maximum | Entier positif | 30 |
| `max_retries` | Tentatives de retry maximum | Entier positif | 3 |
| `base_delay` | Délai d'opération (secondes) | Flottant | 1.0 |
| `initial_cash` | Capital initial | Flottant | 10 000 $ (US)<br>100 000 ¥ (A-shares) <br> 50 000 USDT (Cryptomonnaie) |

#### 📋 Détails des types d'agent

| Type d'Agent | Marchés Applicables | Fréquence de Trading | Fonctionnalités |
|--------------|---------------------|----------------------|---------------|
| **BaseAgent** | Actions US | Quotidien | • Agent de trading générique<br>• Changer de marchés via le paramètre `market`<br>• Configuration flexible du pool d'actions |
| **BaseAgent_Hour** | Actions US | Horaire | • Trading horaire actions US<br>• Contrôle précis du timing de trading<br>• Supporte les décisions de trading intrajournalières |
| **BaseAgentAStock** | A-shares | Quotidien | • Optimisé pour le trading quotidien A-share<br>• Règles de trading A-share intégrées (lots de 100 actions, T+1)<br>• Pool d'actions SSE 50 par défaut<br>• Tarification en Yuan chinois |
| **BaseAgentAStock_Hour** | A-shares | Horaire | • Trading horaire A-share (10:30/11:30/14:00/15:00)<br>• Supporte 4 points temporels intrajournaliers<br>• Hérite de toutes les règles de trading A-share<br>• Source de données : merged_hourly.jsonl |
| **BaseAgentCrypto** | Cryptomonnaies | Quotidien | • Optimisé pour les cryptomonnaies<br>• Pool d'indice BITWISE10 par défaut<br>• Tarification USDT<br>• Supporte le trading toute la semaine |

### 📊 Format des données

#### 💰 Enregistrements de position (position.jsonl)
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

#### 📈 Données de prix (merged.jsonl)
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

### 📁 Structure des fichiers

```
data/agent_data/
├── claude-3.7-sonnet/
│   ├── position/
│   │   └── position.jsonl      # 📝 Enregistrements de position
│   └── log/
│       └── 2025-01-20/
│           └── log.jsonl       # 📊 Logs de trading
├── gpt-4o/
│   └── ...
└── qwen3-max/
    └── ...
```

## 🔌 Intégration de stratégies tierces

AI-Trader Bench adopte une conception modulaire, supportant l'intégration facile de stratégies tierces et d'agents IA personnalisés.

### 🛠️ Méthodes d'intégration

#### 1. Agent IA personnalisé
```python
# Créer une nouvelle classe d'agent IA
class CustomAgent(BaseAgent):
    def __init__(self, model_name, **kwargs):
        super().__init__(model_name, **kwargs)
        # Ajouter une logique personnalisée
```

#### 2. Enregistrer un nouvel agent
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

#### 3. Paramètres du fichier de configuration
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

### 🔧 Extension de la chaîne d'outils

#### Ajout d'outils personnalisés
```python
# Créer un nouvel outil MCP
@mcp.tools()
class CustomTool:
    def __init__(self):
        self.name = "custom_tool"
    
    def execute(self, params):
        # Implémenter la logique d'outil personnalisé
        return result
```

## 🚀 Feuille de route

### 🌟 Plans futurs
- [x] **🇨🇳 Support A-Share** - ✅ Intégration des données de l'Indice SSE 50 terminée
- [x] **₿ Cryptomonnaie** - ✅ Support du trading de devises numériques BITWISE10 terminé
- [ ] **📊 Statistiques post-marché** - Analyse automatique des profits
- [ ] **🔌 Marketplace de stratégies** - Ajouter une plateforme de partage de stratégies tierces
- [ ] **🎨 Interface frontend cool** - Tableau de bord web moderne
- [ ] **📈 Plus de stratégies** - Analyse technique, stratégies quantitatives
- [ ] **⏰ Replay avancé** - Support de la précision temporelle au niveau des minutes et replay en temps réel
- [ ] **🔍 Filtrage intelligent** - Détection et filtrage plus précis des informations futures

## 📞 Support & Communauté

- **💬 Discussions** : [GitHub Discussions](https://github.com/HKUDS/AI-Trader/discussions)
- **🐛 Issues** : [GitHub Issues](https://github.com/HKUDS/AI-Trader/issues)

## 📄 Licence

Ce projet est sous licence [MIT License](LICENSE).

## 🙏 Remerciements

Merci aux projets open source et services suivants :
- [LangChain](https://github.com/langchain-ai/langchain) - Framework de développement d'applications IA
- [MCP](https://github.com/modelcontextprotocol) - Protocole de contexte de modèle
- [Alpha Vantage](https://www.alphavantage.co/) - API de données financières d'actions US
- [Tushare](https://tushare.pro/) - API de données de marché A-share Chine
- [efinance](https://github.com/Micro-sheep/efinance) - Acquisition de données horaires A-share
- [Jina AI](https://jina.ai/) - Service de recherche d'informations

## 👥 Administrateur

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
    <img src="https://contrib.rocks/image?repo=HKUDS/AI-Trader" style="border-radius: 15px; box-shadow: 0 0 20px rgba(0, 217, 255, 0.3);\" />
  </a>
</div>

## Avertissement

Les matériaux fournis par le projet AI-Trader sont uniquement à des fins de recherche et ne constituent aucun conseil d'investissement. Les investisseurs devraient rechercher des conseils professionnels indépendants avant de prendre toute décision d'investissement. Les performances passées, le cas échéant, ne devraient pas être prises comme indicateur de résultats futurs. Vous devriez noter que la valeur des investissements peut augmenter ainsi que diminuer, et il n'y a aucune garantie de rendements. Tout le contenu du projet AI-Trader est fourni uniquement à des fins de recherche et ne constitue pas une recommandation d'investir dans l'une des valeurs mobilières ou secteurs mentionnés. L'investissement comporte des risques. Veuillez rechercher des conseils professionnels si nécessaire.

---

<div align="center">

**🌟 Si ce projet vous aide, veuillez nous donner une étoile !**

[![GitHub stars](https://img.shields.io/github/stars/HKUDS/AI-Trader?style=social)](https://github.com/HKUDS/AI-Trader)
[![GitHub forks](https://img.shields.io/github/stars/HKUDS/AI-Trader?style=social)](https://github.com/HKUDS/AI-Trader)

**🤖 Découvrez le plein potentiel de l'IA sur les marchés financiers grâce à une prise de décision entièrement autonome !**  
**🛠️ Exécution purement basée sur des outils sans intervention humaine - une véritable arène de trading IA !** 🚀

</div>

---

## ⭐ Historique des étoiles

*Trajectoire de croissance de la communauté*

<div align="center">
  <a href="https://star-history.com/#HKUDS/AI-Trader&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=HKUDS/AI-Trader&type=Date&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=HKUDS/AI-Trader&type=Date" />
      <img alt="Graphique d'historique des étoiles" src="https://api.star-history.com/svg?repos=HKUDS/AI-Trader&type=Date" style="border-radius: 15px; box-shadow: 0 0 30px rgba(0, 217, 255, 0.3);\" />
    </picture>
  </a>
</div>

---

<p align="center">
  <em> ❤️ Merci d'avoir visité ✨ AI-Trader!</em><br><br>
  <img src="https://visitor-badge.laobi.icu/badge?page_id=HKUDS.AI-Trader&style=for-the-badge&color=00d4ff" alt="Vues">
</p>