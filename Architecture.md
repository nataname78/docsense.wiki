# Architecture

Comment une question posée sur un PDF devient une réponse sourcée.

## 1. Indexation (à l'import d'un PDF)
1. **Extraction du texte** page par page (PyMuPDF).
2. **Extraction des tableaux** (pdfplumber) convertis en Markdown, pour garder le lien ligne / colonne.
3. **Découpage** en passages (chunks) de 3200 caractères avec 400 de recouvrement.
4. **Embeddings** de chaque passage (Gemini par défaut, Mistral ou modèle local au choix), avec un cache : un PDF déjà vu est réindexé sans nouvel appel d'API.
5. Stockage dans un **index FAISS** (sémantique) et un corpus **BM25** (mots-clés).

## 2. Réponse à une question
1. **Query expansion** : les termes financiers courants reçoivent leurs synonymes (par exemple « chiffre d'affaires » et « ventes »).
2. **Recherche hybride** : BM25 et FAISS, fusionnés par Reciprocal Rank Fusion.
3. **Reranking** des meilleurs candidats par un cross-encoder (BAAI/bge-reranker-base).
4. **Génération** par le LLM, avec un prompt qui impose de citer la page source et de refuser si l'information n'est pas dans le contexte.
5. Option **double vérification** : un second appel au LLM relit la réponse contre les passages et remplace une affirmation inventée par un refus.

## Deux modes
- **RAG classique** : une recherche, une réponse, affichée au fil de l'eau.
- **Agent ReAct** : l'agent décompose une question complexe et dispose de 6 outils (search, calculate, compare_values, list_documents, extract_table_value, final_answer). Sa trace de raisonnement est visible dans l'interface.

## Pourquoi la recherche hybride
Les mots-clés (BM25) retrouvent les noms propres et les chiffres exacts ; les embeddings (FAISS) retrouvent les reformulations. Le reranker trie ensuite les candidats avec la question complète.

## Où est le code
| Étape | Fichier |
|---|---|
| Extraction, tableaux | src/ingestion.py, src/table_extractor.py |
| Découpage | src/chunking.py |
| Embeddings, index | src/embeddings.py, src/vectorstore.py |
| Recherche, reranking | src/retrieval.py, src/reranker.py, src/query_expansion.py |
| Génération, vérification | src/generation.py, src/anti_hallucination.py |
| Agent et outils | src/agent.py, src/tools.py |
| Orchestration | src/pipeline.py |

Retour à l'[[accueil|Home]].
