# Zell Rush — publication v1.0.0

**Zell Rush: Neon Breach** est un jeu d'action/survie 3D WebGL. Le site et le jeu sont des fichiers statiques: aucune base de données ni serveur de jeu n'est nécessaire. Le build fonctionne dans les navigateurs modernes avec WebGL.

## Tester

Ouvre `index.html` dans un navigateur. Pour une configuration identique à la publication, sers le dossier avec un hébergeur statique ou un serveur local, car les navigateurs traitent certains fichiers locaux différemment.

## Publier pour que tout le monde y joue

Le contenu de ce dossier est le site complet. Dépose les fichiers du dossier `outputs` sur un hébergeur de sites statiques (par exemple GitHub Pages, Cloudflare Pages, Netlify ou un hébergement web classique), puis relie ton domaine. La publication publique nécessite un compte d'hébergement et un domaine/URL que tu contrôles; aucun compte ni réseau n'est disponible dans cette session, donc rien n'a été publié ici.

Avant la publication, remplace le nom de studio/année si besoin, ajoute une adresse de contact et définis ton domaine. `index.html`, `style.css` et `game.js` constituent le build 1.0.0. Pour conserver des versions téléchargeables, archive chaque version dans un dossier comme `releases/1.0.0/`, puis adapte le catalogue `versions.json` et les liens de la page. Pour ajouter une version, conserve les anciens builds et ajoute un nouvel objet au catalogue.

## Zell Rush Launcher

La page d'accueil est la première interface du launcher Zell Rush: choix de version, état du build et lancement en un clic. Le build 1.0.0 se lance dans l'onglet du navigateur, ce qui le rend immédiatement accessible sur ordinateur sans installateur. Le launcher web peut être installé depuis le menu du navigateur quand le site est servi en HTTPS. Les versions sont publiées comme chemins web versionnés; ce projet n'inclut pas encore un installateur Windows natif ni un système de mise à jour automatique hors ligne.

## Contrôles

- `W A S D`: déplacer
- Souris: viser
- Clic gauche: tirer
- `Espace`: dash (les éliminations rechargent l'énergie)
- `Échap` ou bouton pause: pause

## Structure

- `index.html`: accueil/launcher et conteneur de jeu
- `style.css`: identité visuelle responsive
- `game.js`: moteur WebGL et logique du jeu
- `versions.json`: catalogue public des builds
- `manifest.webmanifest`, `sw.js`: installation PWA et cache du build courant

## Licence des éléments

Le code et les formes graphiques procédurales de cette première version sont créés pour Zell Rush. La police d'affichage utilise des polices système; les polices web Google sont optionnelles et ne chargent que si le navigateur a accès au réseau.
