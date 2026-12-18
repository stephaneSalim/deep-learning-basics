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

## Règles

- Le doctorant écrit le code. Claude relit, guide, pose des questions.
- Une section qu'on ne comprend pas ne se saute pas : on revient dessus avant de continuer.
- Si tu veux alléger (par exemple survoler 8.2 et 8.4), dis-le : on change le plan.
