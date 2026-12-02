# Agentic Personal Assistant — Setup Guide

Application RAG agentique permettant d'importer des fichiers PDF et de poser des questions à leur sujet grâce à un agent IA, LangChain et Pinecone.

Ce guide explique comment configurer les services, installer le projet, lancer l'application et vérifier son fonctionnement.

> **Comprendre le fonctionnement de l'agent :** voir la fiche technique [`FICHE_AGENTIC_AI.md`](./FICHE_AGENTIC_AI.md) — architecture, boucle agentique et pourquoi ce n'est pas un simple RAG.

---

## 1. Prérequis

Installer les outils suivants :

- [Node.js](https://nodejs.org/) — version 18 ou supérieure.
- npm — installé avec Node.js.
- [Git](https://git-scm.com/).
- Un compte Google AI Studio.
- Un compte Pinecone.
- Un compte LangSmith (facultatif, mais recommandé pour suivre les exécutions de l'agent).

## 2. Créer les comptes et récupérer les clés API

### 2.1 Google AI Studio — LLM

Site : https://aistudio.google.com/

Étapes :

1. Ouvrir Google AI Studio.
2. Se connecter avec son compte Google.
3. Accéder à la section API Keys.
4. Cliquer sur Create API Key.
5. Sélectionner ou créer un projet Google.
6. Copier la clé API générée.

Variable utilisée par le projet :

`GOOGLE_API_KEY`

Attention : cette clé permet d'utiliser le modèle Gemini. Le nom de la variable doit correspondre à celui utilisé dans le code.

### 2.2 Pinecone — Vector Database

Site : https://app.pinecone.io/

Étapes :

1. Créer un compte ou se connecter.
2. Ouvrir Database.
3. Accéder à Indexes.
4. Cliquer sur Create Index.
5. Configurer l'index comme indiqué ci-dessous.

#### Configuration de l'index

| Paramètre | Valeur |
|---|---|
| Index name | `agentic-rag-vector` |
| Capacity | On-demand |
| Cloud provider | AWS |
| Region | us-east-1 |
| Field type | Dense vector |
| Field name | `_values` |
| Dimension | `1024` |
| Metric | `cosine` |

**Règles importantes :**

- Utiliser uniquement le champ vectoriel réservé `_values`.
- Ne pas ajouter de champs String personnalisés.
- Ne pas sélectionner Parse vector files.
- Ne pas mélanger des champs de documents personnalisés avec `_values`.
- Attendre que le statut de l'index soit Ready.

La dimension 1024 correspond à la dimension par défaut de `llama-text-embed-v2`. Si la configuration du modèle change, la dimension de l'index doit être adaptée.

Documentation :
https://docs.pinecone.io/guides/index-data/create-an-index

#### Récupérer la clé API

1. Ouvrir Pinecone.
2. Accéder à API Keys.
3. Créer une clé API.
4. Copier la clé et la conserver en sécurité.

Variables utilisées :

- `PINECONE_API_KEY`
- `PINECONE_INDEX`

### 2.3 LangSmith — Observability (facultatif)

Site : https://smith.langchain.com/

Étapes :

1. Créer un compte.
2. Se connecter à LangSmith.
3. Ouvrir Settings.
4. Accéder à API Keys.
5. Créer une nouvelle clé.
6. Copier la clé API.
7. Utiliser le nom du projet `Agentic RAG` dans la configuration.

LangSmith permet d'observer les appels du modèle, les étapes de l'agent et les erreurs pendant l'exécution.

Documentation :
https://docs.langchain.com/langsmith/observability

---

## 3. Configurer les variables d'environnement

Créer un fichier `.env` à l'emplacement où le backend charge ses variables d'environnement.

Exemple :

```env
# Google Gemini
GOOGLE_API_KEY=your_google_api_key

# Pinecone
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX=agentic-rag-vector

# LangSmith
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=Agentic RAG
```

**Important :**

- Remplacer les valeurs d'exemple par ses propres clés.
- Ne jamais publier le fichier `.env` sur GitHub.
- Vérifier que `.env` est présent dans `.gitignore`.
- Ne jamais placer les clés API dans le code frontend React.
- Si LangSmith n'est pas configuré, utiliser `LANGSMITH_TRACING=false`.

---

## 4. Installer le projet

### Étape 1 — Cloner le dépôt

```bash
git clone <repository-url>
cd agentic-personal-assistant
```

### Étape 2 — Installer les dépendances

Depuis le dossier racine :

```bash
npm run install:all
```

Cette commande doit installer les dépendances du backend et du frontend si le script existe dans le `package.json` racine.

Si elle n'existe pas, installer les dépendances dans chaque dossier :

```bash
cd server
npm install

cd ../client
npm install
```

### Étape 3 — Vérifier les dépendances

Depuis le dossier concerné :

```bash
npm list
```

Vérifier notamment que les packages importés par le code sont installés.

---

## 5. Lancer l'application

Depuis le dossier racine :

```bash
npm run dev
```

L'application utilise les ports suivants :

| Service | URL |
|---|---|
| Frontend React | http://localhost:5173 |
| Backend Express | http://localhost:3001 |

Si le script global ne fonctionne pas, vérifier les scripts disponibles :

```bash
npm run
```

Il est également possible de démarrer les services séparément si ces scripts existent :

```bash
npm run dev:server
```

```bash
npm run dev:client
```

---

## 6. Tester l'application RAG

### Test 1 — Importer un document

1. Ouvrir http://localhost:5173.
2. Sélectionner un fichier PDF.
3. Envoyer le document.
4. Attendre la fin du traitement.
5. Vérifier que le backend a terminé l'ingestion sans erreur.

### Test 2 — Vérifier l'ingestion

Le pipeline doit effectuer les opérations suivantes :

1. Charger le PDF avec `PDFLoader`.
2. Extraire le contenu textuel.
3. Diviser le texte en chunks avec `RecursiveCharacterTextSplitter`.
4. Générer les embeddings avec `llama-text-embed-v2`.
5. Stocker les vecteurs dans Pinecone avec `PineconeStore`.

Configuration actuelle du découpage :

- Chunk size : 1000 caractères.
- Chunk overlap : 200 caractères.
- Batch size : 96 chunks.

### Test 3 — Tester le RAG

1. Poser une question dont la réponse figure dans le PDF.
2. Vérifier que l'agent décide d'utiliser l'outil de recherche lorsque c'est nécessaire.
3. Vérifier que Pinecone retourne des passages pertinents.
4. Vérifier que le LLM génère une réponse à partir du contexte récupéré.
5. Poser une deuxième question liée à la première pour tester la mémoire conversationnelle.

---

## 7. Vérifier les résultats dans Pinecone et LangSmith

### Pinecone

Site : https://app.pinecone.io/

Vérifier :

- Le bon index est sélectionné.
- Son statut est Ready.
- Des vecteurs ont été ajoutés après l'ingestion.
- Les opérations de recherche fonctionnent.

### LangSmith

Site : https://smith.langchain.com/

Ouvrir le projet `Agentic RAG` et vérifier :

- Les appels du LLM.
- Les étapes d'exécution de l'agent.
- Les appels aux outils.
- Les résultats de recherche.
- Les erreurs éventuelles.

---

## 8. Erreurs fréquentes

| Erreur | Vérification |
|---|---|
| `Connection refused` | Vérifier que le backend fonctionne sur le port 3001. |
| `API key missing` | Vérifier le fichier `.env` et le chargement des variables. |
| `Index not found` | Vérifier `PINECONE_INDEX` et le projet Pinecone associé à la clé. |
| `Document schema` / `Vectors API` | Vérifier que l'index utilise le champ réservé `_values` et non des champs de documents personnalisés. |
| Dimension mismatch | Vérifier que la dimension des embeddings correspond à celle de l'index. |
| Aucun résultat RAG | Vérifier l'ingestion, le namespace utilisé et la recherche dans Pinecone. |
| Dépendances manquantes | Vérifier les `package.json` et exécuter `npm install` dans le bon dossier. |
| Aucune trace LangSmith | Vérifier `LANGSMITH_TRACING`, `LANGSMITH_API_KEY` et `LANGSMITH_PROJECT`. |

**Attention :** si tu changes de modèle d'embedding ou de dimension, il faut recréer un index compatible et réingérer les documents. Les anciens vecteurs ne doivent pas être mélangés avec des embeddings d'un autre modèle.

---

## 9. Structure du projet

```text
agentic-personal-assistant/
│
├── server/
│   ├── index.js       # API Express et routes
│   ├── agent.js       # Agent IA et mémoire
│   ├── tools.js       # Outil de recherche documentaire
│   ├── ingest.js      # Pipeline d'ingestion PDF
│   └── package.json
│
├── client/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   └── package.json
│
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

---

## 10. Ressources officielles pour approfondir

- Google AI Studio : https://aistudio.google.com/
- Gemini API : https://ai.google.dev/gemini-api/docs
- Pinecone Console : https://app.pinecone.io/
- Pinecone Documentation : https://docs.pinecone.io/
- LangChain Documentation : https://docs.langchain.com/
- LangSmith Documentation : https://docs.langchain.com/langsmith
- React Documentation : https://react.dev/
- Vite Documentation : https://vite.dev/

**Ordre de travail recommandé :**

1. Obtenir les trois clés API.
2. Créer et vérifier l'index Pinecone.
3. Configurer `.env`.
4. Installer les dépendances.
5. Lancer le backend et le frontend.
6. Importer un PDF.
7. Vérifier les vecteurs dans Pinecone.
8. Tester les questions et la mémoire de l'agent.
9. Analyser les traces dans LangSmith.
