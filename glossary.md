# Glossary — termes clés (한국어 → English)

Seulement les mots vraiment clés. Terme coréen en **gras**, équivalent anglais, sens
en français. Les termes viennent de ma connaissance de l'édition coréenne :
**à vérifier avec ton livre physique** avant de t'y fier. Ajouter une ligne à chaque
terme nouveau (voir `CLAUDE.md`, section Langue).

| 한국어 | English | Sens (FR) | Ch. |
|---|---|---|---|
| **퍼셉트론** | perceptron | neurone artificiel : somme pondérée des entrées, sortie 0 ou 1 | 2 |
| **가중치** | weight | importance et signe de chaque entrée | 2 |
| **편향** | bias | décalage ajouté à la somme pondérée (b = −θ) | 2 |
| **임계값** | threshold | seuil de décision du perceptron (θ) | 2 |
| **활성화 함수** | activation function | fonction non linéaire appliquée à la somme pondérée | 3 |
| **계단 함수** | step function | sortie 0 ou 1 selon que x > 0 | 3 |
| **시그모이드 함수** | sigmoid function | activation lisse, sortie entre 0 et 1 | 3 |
| **ReLU** | ReLU | renvoie 0 si x ≤ 0, sinon x | 3 |
| **신경망** | neural network | couches de neurones enchaînées | 3 |
| **은닉층** | hidden layer | couche entre l'entrée et la sortie | 3 |
| **순전파** | forward propagation | calcul de la sortie à partir de l'entrée | 3 |
| **소프트맥스 함수** | softmax function | transforme des scores en probabilités de somme 1 | 3 |
| **배치** | batch | groupe d'entrées traitées d'un coup | 3 |
| **손실 함수** | loss function | mesure l'écart entre prédiction et vraie valeur | 4 |
| **평균 제곱 오차** | mean squared error | moyenne des écarts au carré | 4 |
| **교차 엔트로피 오차** | cross-entropy error | perte pour la classification | 4 |
| **미니배치 학습** | mini-batch learning | apprendre sur de petits lots tirés au hasard | 4 |
| **수치 미분** | numerical differentiation | dérivée approchée par un petit pas h | 4 |
| **편미분** | partial derivative | pente selon une seule entrée, les autres figées (à vérifier page) | 4 |
| **기울기** | gradient | vecteur des dérivées partielles | 4 |
| **경사 하강법** | gradient descent | descendre dans le sens opposé au gradient | 4 |
| **학습률** | learning rate | taille du pas de la descente | 4 |
| **하이퍼파라미터** | hyperparameter | paramètre fixé à la main, non appris | 4 |
| **에폭** | epoch | un passage complet sur les données d'entraînement | 4 |
| **확률적 경사 하강법** | stochastic gradient descent (SGD) | descente de gradient sur des mini-batchs tirés au hasard (à vérifier page) | 4 |
| **오버피팅** | overfitting | bon sur les données d'entraînement, moins bon sur des données jamais vues (à vérifier page) | 4 |
