# Limites connues

Ce que DocSense ne fait pas encore, ou ce qui n'est pas prouvé.

## Évaluation
- Le jeu de 50 questions porte sur un rapport d'exemple de 2 pages : les scores ne disent rien de la tenue sur de gros documents.
- L'ancienne évaluation (12 questions, rapports LVMH) utilisait Mistral à la fois comme générateur et comme juge, ce qui peut gonfler les scores.
- Les scripts historiques (`tests/llm_judge.py`, `python -m tests.evaluate_rag`) appellent encore l'API Mistral directement.

## Documents
- Testé sur des rapports financiers en français, de quelques pages à environ 70 pages.
- Pas de cas testé pour les PDF scannés sans texte (pas d'OCR), les documents multilingues ou les plans comptables très différents.

## Application
- Interface Streamlit : un seul utilisateur à la fois, pas de comptes, pas d'historique conservé entre deux connexions.
- Les PDF et index vivent sur le disque de l'instance : sur la démo en ligne, ils peuvent disparaître au redémarrage.
- Dépendance à une API externe (Gemini ou Mistral) pour la génération, avec des quotas gratuits qui peuvent renvoyer des erreurs 429.

## Déploiement
- Le build Docker est testé en CI (l'application démarre et répond), mais pas avec de vrais documents ni une vraie clé.

## Pistes (non faites)
- Évaluer sur plusieurs entreprises et plusieurs années, avec un juge différent du générateur.
- OCR pour les PDF scannés.
- Backend local (Ollama) pour fonctionner sans API.
- API FastAPI à côté de l'interface Streamlit.

Retour à l'[[accueil|Home]].
