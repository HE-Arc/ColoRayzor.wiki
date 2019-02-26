# Cahier des charges - ColoRayzor

## But
- Créer un modèle Keras qui colorie des images de visages/selfies noir-blanc d'une taille fixe.
- soit on resize beaucoup les images soit on joue sur le stride/taille kernel pour la couche de convolution, le but serait de ne pas avoir un entraînement qui prendrait trop de temps

## Produit final
- Modèle(s) entraîné(s) + script d'utilisation
- Idée: prendre photo avec webcam et montrer le résultat avant/après


## Tâches
- [x] Trouver un dataset de selfies
- [ ] Étudier méthodes de coloration existantes
- [ ] Eliminer les images qui sont déjà en noir et blanc (if r=g=b)
- [ ] Transformer les images en noir et blanc
- [ ] Séparer en train, valid et test set
- [ ] Créer un model Keras
- [ ] Entrainer le modelè, à voir si différentes données donnent des résultats intéréssants
    - [ ] All
    - [ ] Blancs
    - [ ] Noirs
    - [ ] Hommes
    - [ ] Femmes
    - [ ] Chats
- [ ] Implémenter le modèle dans une application


