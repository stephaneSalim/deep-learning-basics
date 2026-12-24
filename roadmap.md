# Roadmap — deep learning, statistiques, Hugging Face (déc. 2026 → déc. 2027)

Une seule feuille de route pour trois pistes :

- **Livre DL** : *Deep Learning from Scratch* (ce dépôt, détail dans [`plan-etudes.md`](plan-etudes.md)).
- **Stats** : *Practical Statistics for Data Scientists*, dépôt `stephaneSalim/practical-statistics`
  (détail dans son `plan-etudes.md`, niveaux A/B/C par section).
- **Hugging Face** : découvrir, publier, puis le cours officiel et un modèle de prévision.

Les semaines vont du lundi au dimanche. Une deadline est la fin de la journée du
dimanche indiqué.

## Où j'en suis (vérifié le 24 déc. 2026)

| Piste | État réel | Source |
|---|---|---|
| Livre DL | Ch. 4 et 5 : révisions 1 et 2 faites (10 000 itérations + courbe). Reste : révision 3 des ch. 4 et 5, auto-tests des ch. 3 et 5. | `journal/journal.md`, commit du 19 déc. |
| Stats | Ch. 1 : sections 1.1 à 1.5 en révisions 1 et 2. Reste : sections 1.6 à 1.14, l'étape « casse-le » de la Table 1-3, la révision 3. **Pas de session depuis le 6 nov.** | `journal/journal.md` et `questions/questions.md` du dépôt stats |
| `digit-app` | Cadrage avec Copilot pas encore fini (spec et tickets). | plan du 21 déc. |
| Hugging Face | Pas commencé. | — |

Le plan stats prévoyait 8 semaines à partir du 3 nov. : il a environ 7 semaines de
retard, parce que le livre DL a pris toute la place.

## Hypothèses

1. **Deux pistes en parallèle, pas trois.** Jusqu'à fin mars : livre DL + stats.
   Hugging Face n'entre vraiment qu'après le livre DL (sauf l'étape 1, 1 h).
2. **Partage du temps** : environ **3 sessions par semaine pour le livre DL, 2 pour
   les stats**. Le plan stats passe donc de 8 à **12 semaines**.
3. **Rythme DL** tiré du journal : 2 à 6 semaines par chapitre selon la difficulté.
4. Aucun calendrier d'examens dans les dépôts. S'il y en a, on décale tout.
5. Si une phase déborde de plus d'une semaine, on décale la suite. On ne compresse
   pas les sections A des stats ni les révisions du livre DL.

## Phase 0 — Clore et relancer (24 déc. 2026 → 3 janv. 2027)

| Piste | À faire | Deadline |
|---|---|---|
| Livre DL | Ch. 4 et 5 : révision 3 + auto-test du ch. 5 (et du ch. 3) | 3 janv. |
| Vidéos | [3Blue1Brown, Neural Networks](https://www.3blue1brown.com/topics/neural-networks) (≈ 1 h), puis [micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) (2 h 25) | 3 janv. |
| `digit-app` | Finir le cadrage avec Copilot jusqu'à la spec et aux tickets | 3 janv. |
| Stats | Relancer avec une seule session : l'étape « casse-le » de la Table 1-3 (question ouverte depuis le 6 nov.) | 3 janv. |
| Hugging Face, étape 1 | **Découvrir (≈ 1 h)** dans Colab : `pip install transformers torch`, puis `pipeline("sentiment-analysis")` sur une phrase. Ouvrir la fiche du modèle chargé et noter ses données d'entraînement, ses limites et sa licence. | 3 janv. |

Pour l'étape 1 : `"sentiment-analysis"` est un alias de la tâche `"text-classification"`
et, sans modèle donné, la bibliothèque charge le modèle par défaut de la tâche
([doc des pipelines](https://huggingface.co/docs/transformers/main_classes/pipelines)).
Le nom du modèle s'affiche à l'exécution : c'est celui-là qu'il faut ouvrir.

## Phases 1 à 4 — Livre DL + stats en parallèle (4 janv. → 28 mars 2027)

| Semaine | Livre DL (3 sessions) | `digit-app` | Stats (2 sessions) |
|---|---|---|---|
| 4 → 10 janv. | Ch. 6, révision 1 + CS231n Lecture 5 | Ticket 1 : première prédiction MNIST (réseau des ch. 3 à 5) | Ch. 1 : fin (1.6 à 1.14) + révision 3 |
| 11 → 17 janv. | Ch. 6, révision 1 + CS231n Lecture 6 | **Ticket 1 : deadline 17 janv.** | Ch. 2 : sampling, bias, sampling distribution, standard error |
| 18 → 24 janv. | Ch. 6, révision 2 | — | Ch. 2 : bootstrap, confidence intervals |
| 25 → 31 janv. | Ch. 6, révision 3 + auto-test. **Ch. 6 : deadline 31 janv.** | — | Ch. 2 : normal, long tails, binomial + révision 3 |
| 1er → 7 févr. | Ch. 7, révision 1 + CS231n Lecture 7 | **Ticket ch. 6 (optimiseurs, init, Batch Norm, dropout) : 7 févr.** | Ch. 3 : A/B testing, hypothesis tests, permutation test |
| 8 → 14 févr. | Ch. 7, révision 1 | — | Ch. 3 : p-values, multiple testing, power + révision 3 |
| 15 → 21 févr. | Ch. 7, révision 2 (convolution, im2col) | — | Ch. 4 : régression, cross-validation, model selection |
| 22 → 28 févr. | Ch. 7, révision 2 (pooling, SimpleConvNet) | — | Ch. 4 : prediction intervals, dummy variables, heteroskedasticity + révision 3 |
| 1er → 7 mars | Ch. 7, révision 3 + CS231n Lecture 9 | — | Ch. 5 : confusion matrix, precision/recall, ROC + révision 3 |
| 8 → 14 mars | Ch. 7 : auto-test. **Ch. 7 : deadline 14 mars** | — | Ch. 6 : tree models, bagging, random forest |
| 15 → 21 mars | Ch. 8, révisions 1 et 2 + CS231n Lectures 1 et 11 | **Ticket ch. 7 (couche CNN) : 21 mars** | Ch. 6 : variable importance, boosting, regularization + révision 3 |
| 22 → 28 mars | Ch. 8 : fin. **Ch. 8 : deadline 28 mars** | — | Bilan : point de contrôle du §7 du plan stats. **Stats : deadline 28 mars** |

Fin de phase : ticket ch. 8 de `digit-app` (réseau plus profond) avant le 4 avril.
La suite des stats (Wasserman, *All of Statistics*, prévue par le plan stats) se planifie
à ce moment-là.

## Phase 5 — PyTorch et première publication (5 avril → 9 mai 2027)

- [Dive into Deep Learning](https://d2l.ai) ([version coréenne](https://ko.d2l.ai)) :
  chapitres de base en PyTorch.
- Réécrire `digit-app` en PyTorch (mêmes tickets).
- **Hugging Face, étape 2 : publier** `digit-app` dans un Space avec une démo Gradio.
  Deadline : 9 mai.
  - Un compte gratuit peut héberger **jusqu'à 2 Spaces Gradio sur ZeroGPU**. Sinon, un
    Space Gradio demande un plan payant (PRO). Les Spaces statiques sont gratuits
    ([doc Spaces](https://huggingface.co/docs/hub/spaces-overview), lue le 24 déc. 2026).

## Phase 6 — Pratique avec fast.ai (10 mai → 11 juill. 2027)

[Practical Deep Learning for Coders](https://course.fast.ai/) : 9 leçons d'environ 90 min,
une par semaine. La **leçon 4** porte sur le NLP avec la bibliothèque Transformers de
Hugging Face : c'est la transition vers la phase 7.

## Phase 7 — Hugging Face, étape 3 : le cours officiel (12 juill. → 8 août 2027)

[LLM Course](https://huggingface.co/learn/llm-course/chapter1/1), **chapitres 1 à 4** :
modèles Transformer, utiliser 🤗 Transformers, fine-tuning d'un modèle pré-entraîné,
partager modèles et tokenizers. Le cours prévoit 1 semaine et 6 à 8 h par chapitre.
Il demande un bon niveau en Python et conseille de suivre d'abord un cours d'introduction
comme fast.ai : d'où sa place ici.

## Phase 8 — Hugging Face, étape 4 : prévision de demande (9 août → 5 sept. 2027)

Premier projet supply chain : prévoir une série de demande avec
[Chronos-2](https://huggingface.co/amazon/chronos-2) (Amazon, Apache-2.0, quantile
forecasts, fonctionne sur CPU, `pip install "chronos-forecasting>=2.0"`). Le comparer
à une méthode simple (« même valeur que la semaine précédente »).

Chronos-3 est sorti depuis ([chronos-3-base](https://huggingface.co/amazon/chronos-3-base)),
mais la taille `base` demande un GPU. Sa fiche recommande les tailles `tiny` et `mini`
pour le CPU, et son fine-tuning est encore annoncé « coming soon ». Choisir entre les
deux au début de la phase.

Les quantiles de Chronos rejoignent les stats (ch. 2 : intervals, coverage).

## Phase 9 — Modèles de langage (6 sept. → 31 oct. 2027)

Reste de [Zero to Hero](https://karpathy.ai/zero-to-hero.html) : makemore 1 à 5,
Let's build GPT, GPT Tokenizer. Une vidéo par semaine.

## Phase 10 — IA en production (1er nov. → 31 déc. 2027)

*Designing Machine Learning Systems*, Chip Huyen
([O'Reilly](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/)) :
environ un chapitre par semaine.

## Sans deadline

- **CS231n 2025** ([playlist Stanford Online](https://www.youtube.com/playlist?list=PLoROMvodv4rOmsNzYBMe0gJY2XS8AQg16)) :
  vision moderne. À prendre si un projet en vision arrive, sinon après la phase 10.
- **Saito, tome 3** (DeZero) : un mini PyTorch en 60 étapes, après le ch. 8 si tu veux
  voir PyTorch de l'intérieur ([site de l'auteur](https://koki0702.github.io/dezero-book/en/index.html),
  traduction anglaise non officielle).
- **Prince, *Understanding Deep Learning*** : référence quand un concept bloque
  ([site du livre](https://udlbook.github.io/udlbook/)).
- **Pistes à côté** (notées dans le projet) : gardées pour après le livre DL, à revoir
  au début de la phase 8.

## Points de contrôle

| Date | Question |
|---|---|
| dim. 3 janv. | Phase 0 finie ? Les stats sont-elles relancées ? |
| dim. 31 janv. | Ch. 6 et ch. 2 des stats finis ? Sinon, réduire les sessions stats ou décaler. |
| dim. 28 mars | Livre DL et stats finis ? Planifier Wasserman et recaler les phases 5 à 10. |
| dim. 5 sept. | Bilan de l'année : garder Zero to Hero et Huyen, ou un 2e projet supply chain ? |
