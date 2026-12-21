# Plan d'études — Deep Learning from Scratch (밑바닥부터 시작하는 딥러닝 1)

Reprise au chapitre 4. Chaque chapitre : révision 1 (théorie), révision 2 (code),
révision 3 (extension), puis auto-test de 5 questions. Un chapitre par semaine.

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

| Ch. | Sujet | Sections | Révisions |
|---|---|---|---|
| 4 | Apprentissage d'un réseau (신경망 학습) | 4.1 apprendre à partir des données · 4.2 loss function · 4.3 dérivée numérique · 4.4 gradient · 4.5 implémentation de l'apprentissage | 1 ✓ · 2 ✓ (TwoLayerNet, 2026-12-18) · 3 à faire |
| 5 | Backpropagation (오차역전파법) | 5.1 computational graph · 5.2 chain rule · 5.3 backpropagation · 5.4 couches simples · 5.5 couches d'activation · 5.6 couches Affine / Softmax · 5.7 implémentation | 1 ✓ · 2 ✓ (couches, gradient check, 1 000 itérations ; reste 10 000 + courbe) · 3 à faire · auto-test à faire |
| 6 | Techniques d'apprentissage | 6.1 mise à jour des paramètres (SGD, Momentum, AdaGrad, Adam) · 6.2 initialisation des poids · 6.3 batch normalization · 6.4 régularisation (overfitting, weight decay, dropout) · 6.5 hyperparamètres | 1 · 2 · 3 |
| 7 | Réseau convolutif (CNN) | 7.1 structure · 7.2 couche de convolution · 7.3 couche de pooling · 7.4 implémentation · 7.5 visualisation · 7.6 CNN célèbres | 1 · 2 · 3 |
| 8 | Deep learning | 8.1 aller plus profond · 8.2 histoire · 8.3 accélérer · 8.4 applications | 1 · 2 (3 si le temps le permet) |

## Vidéos complémentaires

Le livre fait coder, les vidéos expliquent le pourquoi. On regarde **seulement**
la vidéo du chapitre en cours, en général après la révision 1 (théorie) et avant
la révision 2 (code). Pas tout CS231n d'un coup.

Deux sources :
- **CS231n (Stanford, hiver 2016)** : le cours donné par Andrej Karpathy, celui
  qu'il cite dans son article [Yes you should understand backprop](https://karpathy.medium.com/yes-you-should-understand-backprop-e2f06eab496b).
  Les vidéos sont sur la chaîne YouTube de Karpathy.
- **[Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html)**
  (Karpathy) : il code tout en direct en Python. Plus récent, utilise PyTorch à
  partir de la 2e vidéo.

| Ch. | CS231n (2016) | Zero to Hero | Pourquoi |
|---|---|---|---|
| 1 | [Tutoriel Python / NumPy de CS231n](https://cs231n.github.io/python-numpy-tutorial/) (texte, pas une vidéo) | — | Mêmes bases que le ch. 1 : tableaux, **broadcasting** (브로드캐스트), matplotlib |
| 2 | [Lecture 2 : kNN, classification linéaire 1](https://www.youtube.com/watch?v=8inugqHkfvE) (partie classification linéaire) | — | Un perceptron = un classifieur linéaire (score = Wx + b) |
| 3 | [Lecture 4 : Backprop, Neural Networks 1](https://www.youtube.com/watch?v=i94OvYb6noo) (seulement la 2e moitié, sur les réseaux) | [makemore Part 2 : MLP](https://www.youtube.com/watch?v=TCH_1BHY58I) (optionnel) | Couches, fonctions d'**activation** (활성화 함수), passage avant |
| 4 | [Lecture 3 : Linear Classification 2, Optimization](https://www.youtube.com/watch?v=qlLChbHhbg4) | — | **Loss function** (손실 함수), softmax, gradient numérique, descente de gradient |
| 5 | [Lecture 4 : Backpropagation, Neural Networks 1](https://www.youtube.com/watch?v=i94OvYb6noo) (1re moitié) | [micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0) ⭐ | **Computational graph** (계산 그래프) et **chain rule** (연쇄법칙) au tableau ; micrograd = la backprop codée à la main, comme 5.4–5.7 |
| 6 | [Lecture 5 : Neural Networks Part 2](https://www.youtube.com/watch?v=gYpoJMlgyXA) · [Lecture 6 : Neural Networks Part 3](https://www.youtube.com/watch?v=hd_KFJ5ktUc) (1re partie) | [makemore Part 3 : Activations & Gradients, BatchNorm](https://www.youtube.com/watch?v=P6sfmUTpUmc) · [Part 4 : Backprop Ninja](https://www.youtube.com/watch?v=q8SA3rM6ckI) (optionnel) | Lecture 5 : initialisation, **batch normalization** (배치 정규화). Lecture 6 : SGD, Momentum, Adam, **dropout** (드롭아웃) |
| 7 | [Lecture 7 : Convolutional Neural Networks](https://www.youtube.com/watch?v=LxfUGhug-iQ) ⭐ · [Lecture 9 : Visualization](https://www.youtube.com/watch?v=ta5fdaqDT3M) (pour 7.5) | — | **Convolution** (합성곱), **pooling** (풀링), architectures célèbres (7.6) ; Lecture 9 = visualiser ce que le CNN apprend |
| 8 | [Lecture 1 : Introduction and Historical Context](https://www.youtube.com/watch?v=NfnWJUyUJYU) (pour 8.2) · [Lecture 11 : ConvNets in practice](https://www.youtube.com/watch?v=pA4BsUK3oP4) (pour 8.3) | [Let's build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY) (après le livre) | Histoire, augmentation de données, accélération GPU ; GPT = la suite naturelle une fois le livre fini |

⭐ = la vidéo à ne pas manquer pour ce chapitre.

## Règles

- Le doctorant écrit le code. Claude relit, guide, pose des questions.
- Une section qu'on ne comprend pas ne se saute pas : on revient dessus avant de continuer.
- Si tu veux alléger (par exemple survoler 8.2 et 8.4), dis-le : on change le plan.
