# Premier vol 🐉

Prototype de mini-jeu pour le calendrier de l'Avent, inspiré d'un premier vol de dragon et du fonctionnement de Flappy Bird.

## Jouer
- Sur téléphone : toucher l'écran pour battre des ailes.
- Sur ordinateur : utiliser la barre d'espace ou la flèche haut.
- Éviter les falaises et passer entre les obstacles pour augmenter le score.
- Pour cette version de test, **8 obstacles** suffisent pour ouvrir un cadeau interactif, puis débloquer un skin de chat-dragon.
- Après le déblocage, on peut continuer à voler ou recommencer.

La photo personnalisée du chat **n'est pas encore intégrée** : elle sera ajoutée plus tard, avec une fiche de statistiques humoristique.

## Tester sur iPhone avec GitHub Pages
1. Sur GitHub, ouvrir **Settings → Pages** dans ce dépôt.
2. Dans **Build and deployment**, sélectionner **Deploy from a branch**.
3. Choisir **main** et **/ (root)**, puis **Save**.
4. Ouvrir : https://tellorion.github.io/test-drive/

> GitHub Pages peut prendre un court moment à publier les modifications. Le lien ne fonctionnera pas avant l'activation et la publication du site.

## Technique
Tout est dans [index.html](index.html), sans dépendance externe.
Le score record et le skin débloqué sont conservés localement dans le navigateur.
Les réglages de la difficulté sont au début du script (variable `cfg`), notamment `goal:8` actuellement pour tester la récompense.

À améliorer : réglage du gameplay sur iPhone, illustrations et animations, intégration de la photo du chat, fiche du bestiaire, ajustement de l'objectif final (30 à 50 obstacles selon la difficulté).
