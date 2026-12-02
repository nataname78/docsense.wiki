# Évaluation et résultats

## Ce qui est mesuré
Un jeu de **50 questions** sur un rapport d'exemple fictif (Lumeria) :
- **37 questions avec réponse** dans le document ;
- **13 questions sans réponse** dans le document, où DocSense doit refuser.

Le jeu est dans `tests/evaluation_dataset_lumeria.py`, le script dans `tests/evaluate_lumeria.py`.

## Comment c'est noté
Pas de LLM-juge : des règles simples et reproductibles.
- **Recherche** : une des pages attendues se trouve-t-elle dans les passages retrouvés ?
- **Réponse** : tous les nombres de la réponse attendue figurent-ils dans la réponse générée ?
- **Refus** : sur les questions sans réponse, DocSense dit-il qu'il ne sait pas, sans inventer de chiffre ?

## Résultats
| Mesure | Résultat |
|---|---|
| Réponses justes (questions avec réponse) | 37 / 37 |
| Bonne page retrouvée | 100 % |
| Refus corrects (questions sans réponse) | 13 / 13 |

## À lire avec ces chiffres
- Le rapport d'exemple ne fait que **2 pages** : retrouver la bonne page y est facile, donc ces scores prouvent surtout que la chaîne complète fonctionne, pas que la recherche tient sur de gros documents.
- Le test de cohérence du jeu de questions tourne en CI ; l'évaluation complète appelle l'API du LLM et se lance à la main.
- Une évaluation précédente (12 questions sur des rapports LVMH, métriques inspirées de RAGAS, jugées par Mistral) est décrite dans le README. Le générateur y servait aussi de juge, ce qui peut gonfler les scores.

## Relancer l'évaluation
```bash
python -m tests.evaluate_lumeria            # les 50 questions
python -m tests.evaluate_lumeria --limit 10 # essai rapide
```
Les résultats sont écrits dans `data/eval_results/` (fichiers .json et .md). Le coût reste dans les quotas gratuits de Gemini.

Retour à l'[[accueil|Home]].
