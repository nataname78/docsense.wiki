# DocSense : documentation

DocSense est un agent d'analyse documentaire : on pose une question en langage naturel sur un PDF, il répond avec la page source, ou dit qu'il ne sait pas quand l'information n'est pas dans le document.

- Code : https://github.com/nataname78/docsense
- Démo en ligne : https://nathan-docsense.streamlit.app/

## Pages du wiki
- [[Architecture]] : comment une question devient une réponse sourcée
- [[Évaluation et résultats]] : ce qui est mesuré, comment, et avec quels chiffres
- [[Déploiement]] : lancer DocSense en local, avec Docker ou en ligne
- [[Limites connues]] : ce que DocSense ne fait pas (encore)

## En une phrase
Recherche hybride (BM25 + FAISS), reranking par cross-encoder, réponse par un LLM (Gemini ou Mistral) qui cite ses sources et refuse plutôt que d'inventer.
