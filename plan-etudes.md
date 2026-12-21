# Plan d'études — Deep Learning from Scratch (밑바닥부터 시작하는 딥러닝 1)

Reprise au chapitre 4. Chaque chapitre : révision 1 (théorie), révision 2 (code),
révision 3 (extension), puis auto-test de 5 questions.

**Rythme réel** (d'après `journal/journal.md`) : le chapitre 3 a pris 2 semaines,
le chapitre 4 environ 7 semaines (avec des pauses), le chapitre 5 (révisions 1 et 2)
quelques jours intensifs. Le calendrier ci-dessous prévoit donc **2 à 6 semaines
par chapitre** selon la difficulté, au lieu d'un chapitre par semaine. Les semaines
commencent le lundi.

Les sections ci-dessous suivent la table des matières habituelle de l'édition
coréenne : **à confirmer avec ton livre physique** (numéros et titres).

## Terminés

| Ch. | Sujet | État |
|---|---|---|
| 1 | Python, NumPy, matplotlib | fait (notes à compléter) |
| 2 | Perceptron | révision 1 faite, blocages ouverts (voir `questions.md`) |
| 3 | Réseau de neurones | clos le 2026-10-28, auto-test à faire |

**Avant le chapitre 4** : répondre à l'auto-test du chapitre 3 (5 questions,
journal du 2026-10-28).

## À faire

| Ch. | Sujet | Sections | Révisions | Deadline |
|---|---|---|---|---|
| 4 | Apprentissage d'un réseau (신경망 학습) | 4.1 apprendre à partir des données · 4.2 loss function · 4.3 dérivée numérique · 4.4 gradient · 4.5 implémentation de l'apprentissage | 1 ✓ · 2 ✓ (TwoLayerNet, 2026-12-18) · 3 à faire | 3 : dim. 4 janv. 2027 |
| 5 | Backpropagation (오차역전파법) | 5.1 computational graph · 5.2 chain rule · 5.3 backpropagation · 5.4 couches simples · 5.5 couches d'activation · 5.6 couches Affine / Softmax · 5.7 implémentation | 1 ✓ · 2 ✓ (couches, gradient check, 10 000 itérations + courbe) · 3 à faire · auto-test à faire | dim. 4 janv. 2027 |
| 6 | Techniques d'apprentissage | 6.1 mise à jour des paramètres (SGD, Momentum, AdaGrad, Adam) · 6.2 initialisation des poids · 6.3 batch normalization · 6.4 régularisation (overfitting, weight decay, dropout) · 6.5 hyperparamètres | 1 · 2 · 3 | dim. 1er févr. 2027 (4 semaines) |
| 7 | Réseau convolutif (CNN) | 7.1 structure · 7.2 couche de convolution · 7.3 couche de pooling · 7.4 implémentation · 7.5 visualisation · 7.6 CNN célèbres | 1 · 2 · 3 | dim. 14 mars 2027 (6 semaines : im2col est long) |
| 8 | Deep learning | 8.1 aller plus profond · 8.2 histoire · 8.3 accélérer · 8.4 applications | 1 · 2 (3 si le temps le permet) | dim. 28 mars 2027 (2 semaines) |

## Calendrier

Chaque phase a une deadline. Si une phase déborde de plus d'une semaine, on décale
toute la suite plutôt que de sauter une révision. Les phases 5 à 9 sont indicatives :
on les recale à la fin du livre.

| Phase | Période | Livre | Vidéos et lectures | Projet `digit-app` |
|---|---|---|---|---|
| 1. Intuition backprop | 21 déc. 2026 → 4 janv. 2027 | Ch. 4 et 5 : révision 3 + auto-test du ch. 5 (et du ch. 3) | [3Blue1Brown, série Neural Networks](https://www.3blue1brown.com/topics/neural-networks) (≈ 1 h) puis [micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) (2 h 25) | Cadrage avec Copilot jusqu'à la spec et aux tickets |
| 2. Livre ch. 6 | 5 janv. → 1er févr. 2027 | Ch. 6 | CS231n Lectures 5 et 6 (voir tableau plus bas) | Ticket 1 : première prédiction MNIST avec le réseau des ch. 3 à 5 (avant le 18 janv.) · ticket ch. 6 (optimiseurs, init, Batch Norm, dropout) avant le 8 févr. |
| 3. Livre ch. 7 | 2 févr. → 14 mars 2027 | Ch. 7 | CS231n Lectures 7 et 9 | Ticket ch. 7 : couche CNN, avant le 21 mars |
| 4. Livre ch. 8 | 15 → 28 mars 2027 | Ch. 8 | CS231n Lectures 1 et 11 | Ticket ch. 8 : réseau plus profond, avant le 4 avril |
| 5. Passage à PyTorch | 5 avril → 2 mai 2027 | — | [Dive into Deep Learning](https://d2l.ai) ([version coréenne](https://ko.d2l.ai)) : chapitres de base en PyTorch | Version PyTorch de `digit-app` (même tickets, réécrits en PyTorch) |
| 6. Pratique | 3 mai → 4 juill. 2027 | — | [fast.ai, Practical Deep Learning for Coders](https://course.fast.ai/) : 9 leçons de ≈ 90 min, une par semaine | — |
| 7. Vision moderne | 5 juill. → 5 sept. 2027 | — | [CS231n 2025](https://www.youtube.com/playlist?list=PLoROMvodv4rOmsNzYBMe0gJY2XS8AQg16) (Stanford Online), deux leçons par semaine | — |
| 8. Modèles de langage | 6 sept. → 31 oct. 2027 | — | Reste de [Zero to Hero](https://karpathy.ai/zero-to-hero.html) : makemore 1 à 5, Let's build GPT, GPT Tokenizer (une vidéo par semaine) | — |
| 9. IA en production | 1er nov. → 31 déc. 2027 | — | *Designing Machine Learning Systems*, Chip Huyen ([O'Reilly](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/)) : environ un chapitre par semaine | — |

**Sans deadline :**
- **Saito, tome 3** (밑바닥부터 시작하는 딥러닝 3, framework 편) : le même auteur y
  construit un mini PyTorch (DeZero) en 60 étapes. Suite directe du livre, optionnelle,
  à commencer après le ch. 8 si tu veux comprendre PyTorch de l'intérieur.
  [Site de l'auteur](https://koki0702.github.io/dezero-book/en/index.html) (traduction
  anglaise non officielle).
- **Prince, *Understanding Deep Learning*** : référence quand un concept bloque, pas à
  lire en entier. [Site du livre](https://udlbook.github.io/udlbook/).

### Projet `digit-app`

Dépôt séparé. Mode hybride avec Copilot : Copilot écrit les tests, toi le code.
Un ticket par chapitre du livre, ouvert quand le chapitre est fini, avec la vidéo
CS231n qui correspond. Après le ch. 8, on refait l'app en PyTorch (phase 5).

## Vidéos complémentaires

Le livre fait coder, les vidéos expliquent le pourquoi. On regarde **seulement**
la vidéo du chapitre en cours, en général après la révision 1 (théorie) et avant
la révision 2 (code). Pas tout CS231n d'un coup.

Sources pendant le livre :
- **CS231n (Stanford, hiver 2016)** : le cours donné par Andrej Karpathy, celui
  qu'il cite dans son article [Yes you should understand backprop](https://karpathy.medium.com/yes-you-should-understand-backprop-e2f06eab496b).
  Les vidéos sont sur la chaîne YouTube de Karpathy. Il suit le livre presque
  chapitre par chapitre.
- **3Blue1Brown** : intuition visuelle, 4 vidéos courtes.
- **micrograd** (1re vidéo de [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html)) :
  la backprop codée à la main en Python. Le reste de la série porte sur les modèles
  de langage : on le garde pour après le livre (phase 8).

| Ch. | CS231n (2016) | Autres vidéos | Pourquoi |
|---|---|---|---|
| 1 | [Tutoriel Python / NumPy de CS231n](https://cs231n.github.io/python-numpy-tutorial/) (texte, pas une vidéo) | — | Mêmes bases que le ch. 1 : tableaux, broadcasting, matplotlib |
| 2 | [Lecture 2 : kNN, classification linéaire 1](https://www.youtube.com/watch?v=8inugqHkfvE) (partie classification linéaire) | — | Un perceptron = un classifieur linéaire (score = Wx + b) |
| 3 | [Lecture 4 : Backprop, Neural Networks 1](https://www.youtube.com/watch?v=i94OvYb6noo) (seulement la 2e moitié, sur les réseaux) | [3Blue1Brown ch. 1 : But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk) | Couches, fonctions d'**활성화 함수** (activation function), passage avant |
| 4 | [Lecture 3 : Linear Classification 2, Optimization](https://www.youtube.com/watch?v=qlLChbHhbg4) | [3Blue1Brown ch. 2 : Gradient descent](https://www.youtube.com/watch?v=IHZwWFHWa-w) | **손실 함수** (loss function), softmax, gradient numérique, descente de gradient |
| 5 | [Lecture 4 : Backpropagation, Neural Networks 1](https://www.youtube.com/watch?v=i94OvYb6noo) (1re moitié) | [3Blue1Brown ch. 3 : Backpropagation, intuitively](https://www.youtube.com/watch?v=Ilg3gGewQ5U) · [ch. 4 : Backpropagation calculus](https://www.youtube.com/watch?v=tIeHLnjs5U8) · [micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) ⭐ | **계산 그래프** (computational graph) et **연쇄법칙** (chain rule) au tableau ; micrograd = la backprop codée à la main, comme 5.4–5.7 |
| 6 | [Lecture 5 : Neural Networks Part 2](https://www.youtube.com/watch?v=gYpoJMlgyXA) · [Lecture 6 : Neural Networks Part 3](https://www.youtube.com/watch?v=hd_KFJ5ktUc) (1re partie) | — | Lecture 5 : initialisation, batch normalization. Lecture 6 : SGD, Momentum, Adam, dropout |
| 7 | [Lecture 7 : Convolutional Neural Networks](https://www.youtube.com/watch?v=LxfUGhug-iQ) ⭐ · [Lecture 9 : Visualization](https://www.youtube.com/watch?v=ta5fdaqDT3M) (pour 7.5) | — | Convolution, pooling, architectures célèbres (7.6) ; Lecture 9 = visualiser ce que le CNN apprend |
| 8 | [Lecture 1 : Introduction and Historical Context](https://www.youtube.com/watch?v=NfnWJUyUJYU) (pour 8.2) · [Lecture 11 : ConvNets in practice](https://www.youtube.com/watch?v=pA4BsUK3oP4) (pour 8.3) | — | Histoire, augmentation de données, accélération GPU |

⭐ = la vidéo à ne pas manquer pour ce chapitre.

## Règles

- Le doctorant écrit le code. Claude relit, guide, pose des questions.
- Une section qu'on ne comprend pas ne se saute pas : on revient dessus avant de continuer.
- Si tu veux alléger (par exemple survoler 8.2 et 8.4), dis-le : on change le plan.
