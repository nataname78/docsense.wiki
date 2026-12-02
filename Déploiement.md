# Déploiement

Trois façons de lancer DocSense.

## 1. Démo en ligne (rien à installer)
https://nathan-docsense.streamlit.app/ : hébergée sur Streamlit Community Cloud, avec un rapport d'exemple prêt à interroger. Une application gratuite peut se mettre en veille après une période d'inactivité : le premier chargement est alors plus long.

## 2. En local
```bash
git clone https://github.com/nataname78/docsense.git
cd docsense
python -m venv venv
source venv/bin/activate        # Windows : .\venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env            # puis renseigner la clé
streamlit run app.py            # http://localhost:8501
```
Python 3.11 est la version testée.

## 3. Avec Docker
```bash
cp .env.example .env            # renseigner la clé
docker compose up
```
Le dossier `data/` est monté en volume : les PDF et les index survivent à un redémarrage. Le Dockerfile et le docker-compose.yml sont dans le dépôt ; le build est testé par GitHub Actions à chaque modification du Dockerfile (image construite, conteneur lancé, application qui répond ; testé le 2 déc. 2026).

## Choisir son fournisseur d'API
Tout se règle dans `.env` (le fichier `.env.example` contient les configurations prêtes à décommenter) :

| Situation | Configuration |
|---|---|
| Clé Gemini (gratuite) | `LLM_API_KEY` suffit (défaut) |
| Clé Mistral (gratuite) | `LLM_PROVIDER=mistral` et `MISTRAL_API_KEY` |
| Autre fournisseur compatible OpenAI (Groq, OpenAI...) | `LLM_API_KEY` avec `LLM_BASE_URL` et `LLM_MODEL` |
| Pas de clé pour les embeddings | `EMBEDDING_PROVIDER=local` (modèle sur la machine, téléchargement au premier lancement) |

Si l'on change de fournisseur d'embeddings, supprimer `data/indexes/` et réindexer les PDF.
Une erreur 429 signifie que le quota gratuit est atteint : le code réessaie seul, sinon attendre une minute.

## Intégration continue
GitHub Actions lance les tests à chaque push, sans appel d'API.

Retour à l'[[accueil|Home]].
