# Premier vol 🐉

## V5 — animation et proportions (7 décembre 2026)
- Le dragon jouable est plus grand et rendu plus haut pour être moins effilé.
- Animation : cycle de six positions ordonnées à partir des quatre poses dessinées, avec transitions en fondu entre poses (les illustrations individuelles sont encore les quatre poses originales).
- Falaises : le jeu conserve leur **rapport largeur/hauteur**, en faisant varier leur position et en laissant le canvas les recadrer, au lieu de les étirer.
- Le décor de fond est également cadré sans étirement.
- **Important :** cette mise à jour utilise encore la planche illustrée V4 déjà hébergée (`assets/v4-atlas.b64`). L'atlas V5 haute résolution préparé localement n'a pas encore été transféré dans le dépôt.
- Objectif test : 8 obstacles ; le cadeau et le skin chat-dragon sont provisoires.

## V4 — graphismes illustrés (7 décembre 2026)
- Décor maritime au coucher du soleil, arches rocheuses et falaises nordiques.
- Deux obstacles en pierre moussus, dessinés séparément du fond.
- Dragon noir animé avec quatre positions d'ailes, qui reste horizontal.
- Une petite planche d'images compressée dans `assets/v4-atlas.b64`, chargée en AVIF sur les navigateurs modernes. Si l'image ne peut pas être chargée, les dessins V3 restent disponibles.
- La mécanique de vol, l'objectif de **8 obstacles pour les tests**, le cadeau provisoire et le skin chat-dragon sont conservés.
- Les collisions restent volontairement plus indulgentes que la silhouette des falaises.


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
