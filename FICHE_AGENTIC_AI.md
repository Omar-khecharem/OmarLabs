# Fiche technique — Agentic Personal Assistant

> **En une phrase :** ce projet n'est pas un simple « RAG » (recherche → réponse), c'est un **agent** : un LLM qui *décide lui-même* quand chercher, quoi chercher, combien de fois, et qui garde le fil de la conversation. La recherche documentaire (Pinecone) n'est qu'**un outil parmi ses capacités**, pas le cœur du système.

---

## 1. Vue d'ensemble de l'architecture

Le projet est une application full-stack en trois couches :

```text
┌─────────────────────────────────────────────────────────────────┐
│  FRONTEND (React + Vite)  —  client/src/App.jsx                 │
│  • upload d'un PDF                                              │
│  • chat avec l'assistant                                        │
└───────────────┬──────────────────────────────┬──────────────────┘
                │ POST /api/ingest             │ POST /api/chat
                ▼                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  BACKEND (Express, port 3001)  —  server/index.js                │
│  • route d'ingestion  → ingest.js                              │
│  • route de chat      → agent.js                                │
└───────────────┬──────────────────────────────┬──────────────────┘
                │                              │
                ▼                              ▼
┌───────────────────────────┐   ┌─────────────────────────────────┐
│ INGESTION (hors-ligne)    │   │ AGENT (en ligne)                │
│ ingest.js                 │   │ agent.js + tools.js             │
│ PDF → chunks → vecteurs   │   │ LLM Gemini + boucle + mémoire   │
└─────────────┬─────────────┘   └───────────────┬─────────────────┘
              │                                 │
              └──────────────┬──────────────────┘
                             ▼
                ┌───────────────────────────┐
                │  PINECONE (vector DB)     │
                │  index: agentic-rag-vector│
                │  1024 dims · cosine       │
                └───────────────────────────┘
```

Deux pipelines distincts :

| Pipeline | Quand | Rôle |
|---|---|---|
| **Ingestion** (`ingest.js`) | À l'upload du PDF | Transforme le document en vecteurs stockés dans Pinecone |
| **Conversation / Agent** (`agent.js` + `tools.js`) | À chaque question | Le LLM raisonne et décide d'appeler ou non l'outil de recherche |

---

## 2. Le pipeline d'ingestion (préparation de la connaissance)

Fichier : `server/ingest.js`

```text
PDF  →  PDFLoader  →  texte brut
     →  RecursiveCharacterTextSplitter (chunk 1000 / overlap 200)
     →  PineconeEmbeddings (llama-text-embed-v2 → vecteurs 1024 dims)
     →  PineconeStore.addDocuments (par lots de 96)
     →  Pinecone
```

Étapes détaillées :

1. **Chargement** — `PDFLoader` extrait le texte de chaque page du PDF (`ingest.js:8-9`).
2. **Découpage** — `RecursiveCharacterTextSplitter` coupe le texte en morceaux de **1000 caractères** avec **200 de chevauchement** (`ingest.js:11`). Le chevauchement évite de perdre une idée coupée entre deux chunks.
3. **Vectorisation** — chaque chunk est transformé en vecteur numérique de **1024 dimensions** via le modèle d'embedding `llama-text-embed-v2` (`ingest.js:17`). Un vecteur encode le *sens* du texte.
4. **Stockage** — les vecteurs sont ajoutés dans l'index Pinecone `agentic-rag-vector`, par lots de 96 pour éviter les timeouts (`ingest.js:22-26`).

> **Point clé :** le modèle d'embedding utilisé à l'ingestion **doit être identique** à celui utilisé à la recherche (`tools.js:26-28`), sinon les vecteurs ne sont plus comparables.

---

## 3. Le pipeline de conversation (le cœur agentique)

Fichier : `server/agent.js`

```js
const agent = createAgent({
  model,                      // Gemini 2.5 Flash, temperature 0
  tools: [searchKnowledgeBase], // l'agent PEUT utiliser cet outil
  checkpointer,               // mémoire persistante par session
  systemPrompt,               // comportement / personnalité
});
```

Ce que fait l'agent à chaque message (`agent.js:28-37`) :

```text
message utilisateur
        │
        ▼
┌───────────────────────────────────────────────┐
│  LLM (Gemini) reçoit :                        │
│   • le message                                │
│   • l'historique de la session (mémoire)      │
│   • la liste des outils + leurs descriptions  │
└───────────────────┬───────────────────────────┘
                    ▼
        ┌───────────────────────┐
        │  DÉCISION DU LLM      │
        └───────────┬───────────┘
        ┌───────────┴────────────┐
        ▼                        ▼
  « Je sais répondre »     « Il me faut la base »
  → réponse directe        → appelle search_knowledge_base(query)
                                   │
                                   ▼
                          Pinecone : top 10 chunks similaires
                                   │
                                   ▼
                          résultat renvoyé au LLM
                                   │
                                   ▼
                     ┌──────────────────────────┐
                     │  Le LLM relit le résultat│
                     │  Suffisant ?             │
                     └───────┬──────────┬───────┘
                          non │          │ oui
                             ▼          ▼
                    (recherche à       réponse finale
                     nouveau, autre
                     requête…)
```

C'est cette **boucle décision → action → observation → nouvelle décision** qui rend le système « agentique ». Le LLM n'exécute pas une séquence figée : il choisit son chemin.

---

## 4. L'outil mis à disposition de l'agent

Fichier : `server/tools.js`

L'outil est déclaré avec un **nom**, une **description** (en langage naturel) et un **schéma** de paramètres (`tools.js:58-65`) :

```js
{
  name: "search_knowledge_base",
  description: "Searches the internal knowledge base... Use this when you need to find information from uploaded PDF documents.",
  schema: z.object({ query: z.string() })
}
```

Pourquoi c'est important : le LLM ne voit pas le code de la fonction, il voit **la description**. C'est elle qui l'aide à décider *si* et *quand* appeler l'outil. La `description` est donc un vrai levier de conception.

Quand l'outil est appelé (`tools.js:37-57`) :

1. il transforme la requête en vecteur avec le **même modèle** que l'ingestion ;
2. il demande à Pinecone les **10 chunks les plus proches** sémantiquement (`similaritySearch(query, 10)`) ;
3. il concatène ces chunks en **un seul bloc de contexte** ;
4. il renvoie ce bloc au LLM, qui rédige la réponse.

---

## 5. La mémoire conversationnelle

```js
const checkpointer = new MemorySaver();          // agent.js:7
// ...
configurable: { thread_id: sessionId }            // agent.js:33-35
```

- `MemorySaver` stocke l'historique des messages.
- `thread_id` identifie une conversation : toutes les invocations avec le même `thread_id` partagent le même historique.
- Résultat : l'agent peut comprendre « et le deuxième point ? » sans qu'on répète le contexte.

C'est un point **agentique supplémentaire** : un simple RAG est *sans état* (chaque question est isolée), alors qu'ici l'agent **s'appuie sur le passé**.

---

## 6. Pourquoi c'est un Agent IA et PAS un simple RAG

### 6.1 Définitions

- **RAG « simple » (retrieval-augmented generation)** : un pipeline *fixe*. À chaque question, on fait **toujours** une recherche, on injecte **toujours** les documents trouvés dans le prompt, puis on génère **une** réponse. La séquence est codée en dur : `recherche → prompt → réponse`.
- **Agent** : un LLM doté d'**outils** et d'une **boucle**. Il décide **lui-même** de l'action à mener, peut enchaîner plusieurs étapes, observer les résultats, se corriger, et répondre sans outil s'il le juge utile.

### 6.2 Tableau comparatif appliqué à ce projet

| Critère | RAG simple | **Ce projet (Agent)** |
|---|---|---|
| Qui déclenche la recherche ? | Le code (toujours) | **Le LLM** (seulement si nécessaire) |
| Nombre de recherches par question | 1, imposé | **0, 1 ou plusieurs** (décidé par l'agent) |
| Requête envoyée à la base | La question brute | **Une requête reformulée** par le LLM |
| Peut répondre sans la base ? | Non (toujours forcé) | **Oui** (salutation, question générale…) |
| Enchaînement d'étapes | Figé | **Dynamique** (boucle raisonnement/action) |
| Mémoire de la conversation | Aucune | **Oui** (`MemorySaver` + `thread_id`) |
| Auto-correction | Non | **Oui** (peut relancer une recherche) |
| Comportement | Déterministe (pipeline) | **Autonome et adaptatif** |

### 6.3 Les 4 preuves concrètes dans le code

1. **Choix d'utiliser l'outil** — `agent.js:27` : *« Invoke here has an agentic behavior and it will decide to use the tool or not. »* Le LLM peut répondre sans toucher à Pinecone.
2. **Décision de la requête** — `tools.js:62-64` : l'agent fournit lui-même le `query` ; il peut reformuler la question pour mieux coller au vocabulaire du document.
3. **Boucle d'action** — `createAgent` (`agent.js:16`) instancie un graphe d'exécution : le LLM peut appeler l'outil, lire le résultat, puis décider de rappeler l'outil ou de répondre.
4. **Mémoire par session** — `agent.js:7, 33-35` : le comportement s'adapte au contexte accumulé, pas à un message isolé.

### 6.4 Exemples de comportement qui prouvent l'agentivité

- **« Bonjour ! »** → l'agent répond directement, **sans** interroger Pinecone. Un RAG simple ferait une recherche inutile.
- **« Quels sont les prérequis du projet ? »** → l'agent décide d'appeler `search_knowledge_base("prérequis installation projet")`, lit les 10 chunks, puis synthétise.
- **« Et le deuxième ? »** → grâce à la mémoire, l'agent comprend le contexte et reformule sa recherche en conséquence.
- **Question hors sujet** (« quelle météo à Paris ? ») → l'agent peut juger la base non pertinente et le dire, au lieu d'halluciner à partir de chunks hors-sujet.

---

## 7. Traçabilité et observabilité

- **LangSmith** (optionnel, via `.env`) trace chaque exécution : appels au LLM, décisions, appels d'outils, résultats de recherche, erreurs.
- **Logs serveur** : `🤖 Running agent…`, `🔍 Agent is searching Pinecone…`, `✅ Agent response…` (`agent.js`, `tools.js`) permettent de suivre la boucle en direct.

C'est un avantage propre aux systèmes agentiques : on peut **auditer le raisonnement** étape par étape.

---

## 8. Points forts, limites et pistes d'amélioration

### Points forts
- Séparation nette ingestion / raisonnement.
- Recherche **pilotée par le LLM**, donc plus pertinente qu'une recherche brute.
- Mémoire conversationnelle intégrée.
- Observabilité LangSmith.
- Code compact et lisible (un fichier par responsabilité).

### Limites actuelles
- Le frontend n'envoie **pas** de `sessionId` (`App.jsx:31`) : toutes les conversations retombent sur la session `"default"`. → Ajouter un identifiant de session par onglet/utilisateur.
- `MemorySaver` est **en mémoire RAM** : l'historique est perdu au redémarrage. → Utiliser un checkpointer persistant (SQLite/Postgres).
- Un seul outil. → Ajouter des outils (calculatrice, web, résumé, dates) pour renforcer l'agentivité.
- Pas de citation des sources dans la réponse. → Renvoyer les métadonnées des chunks (page, fichier).

### Pistes d'amélioration
- Ajouter un outil « list_documents » pour savoir quels PDF sont ingérés.
- Implémenter un *reranker* sur les 10 chunks récupérés.
- Ajouter une étape de critique/réflexion (self-check) avant la réponse finale.
- Exposer les étapes de l'agent dans l'UI (« recherche en cours… », sources utilisées).

---

## 9. Carte du code

| Fichier | Responsabilité |
|---|---|
| `server/index.js` | API Express : `/api/chat`, `/api/ingest`, upload PDF (multer) |
| `server/ingest.js` | Pipeline PDF → chunks → embeddings → Pinecone |
| `server/agent.js` | Création de l'agent, modèle, outils, mémoire, invocation |
| `server/tools.js` | Outil `search_knowledge_base` (recherche Pinecone) |
| `client/src/App.jsx` | Interface React : upload + chat |

---

## 10. Conclusion

Un RAG classique **récupère puis répond**, toujours de la même façon.
Ce projet **raisonne, choisit, agit, observe et se souvient** : le LLM est au centre de la décision, la base vectorielle est un **outil** qu'il mobilise à bon escient. C'est précisément cette autonomie de décision, cette boucle d'actions et cette mémoire qui en font un **Agent IA** — et non un simple RAG.
