# Agentic Personal Assistant — Guide de formation

Objectif : lancer en ~15 min un assistant IA qui lit des PDF et répond aux questions.
Le LLM utilisé est **Gemini** (`gemini-2.5-flash`).

## Ce que tu vas apprendre

- **RAG** (Retrieval-Augmented Generation) : chercher dans tes documents avant de répondre.
- **Agent** LangChain : l'IA décide seule quand chercher dans la base.
- **Base vectorielle** Pinecone : stocke et retrouve les passages utiles.

## Prérequis

- Node.js **18+** et npm
- Une clé **Gemini** : https://aistudio.google.com/apikey
- Un compte **Pinecone** : https://app.pinecone.io

## Étape 1 — Récupérer le projet

```bash
git clone https://github.com/Omar-khecharem/OmarLabs
cd OmarLabs
```

## Étape 2 — Installer les dépendances

```bash
npm run install:all
```

> Installe le serveur + le client. En cas d'erreur de peer deps, utilise `--legacy-peer-deps`.

## Étape 3 — Créer les clés

1. **Gemini** : génère une clé API sur Google AI Studio.
2. **Pinecone** : crée un index avec :
   - **Dimension : 1024**
   - **Modèle d'embedding : `llama-text-embed-v2`**

> La dimension doit correspondre au modèle d'embedding, sinon la recherche échoue.

## Étape 4 — Configurer `.env`

```bash
copy server\.env.example server\.env
```

Renseigne `server/.env` :

```env
GOOGLE_API_KEY=ta_cle_gemini

PINECONE_API_KEY=ta_cle_pinecone
PINECONE_INDEX=nom_de_ton_index
```

## Étape 5 — Lancer l'application

```bash
npm run dev
```

- Serveur : http://localhost:3001
- Interface : http://localhost:5173

## Étape 6 — Utiliser

1. Ouvre http://localhost:5173
2. **Upload** un PDF (il est découpé et stocké dans Pinecone)
3. Pose une question → l'agent cherche les bons passages et répond avec Gemini

## Comment ça marche (en 4 lignes)

1. PDF → texte → morceaux (chunks)
2. Chunks → embeddings → stockés dans Pinecone
3. Question → on retrouve les chunks les plus proches
4. Gemini lit ces chunks et génère la réponse

## Dépannage rapide

| Problème | Solution |
| --- | --- |
| `Connection refused` | Le serveur n'est pas lancé (port 3001) |
| Clé manquante | Vérifie `server/.env` |
| Erreur Pinecone | Vérifie l'index et sa dimension (1024) |
| Erreur d'installation | `npm install --legacy-peer-deps` |

## Stack

Node.js · Express · React/Vite · LangChain · **Gemini** · Pinecone · LangSmith
