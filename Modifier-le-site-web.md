# Résumé
Le site web du VAUL est déployé à l'adresse suivante : https://vaul.fsg.ulaval.ca/. Il s'agit d'un site web statique bâtit à l'aide de [Nuxt.js](https://nuxtjs.org/). Tout le code est disponible [ici](https://github.com/vaul-ulaval/site-vaul-2.0)

# Comment modifier

**TODO**

# Déploiement
1. Ouvrir un terminal à la racine du repo git du site et effectuer les commandes suivantes: 
```
npm install
npm run generate
```
2. Zipper tout le contenu du dossier ```dist``` dans une archive
3. Se connecter sur le CPanel https://vaul.webdevintegration.com:2083
4. Ouvrir le ```Gestionnaire de fichiers``` et se diriger dans le dossier ```public_html```
5. Charger l'archive zipper précédemment à cet endroit
6. Supprimer tout le contenu de ```public_html``` (Sauf l'archive zip)
7. Dézipper l'archive
8. Se diriger sur le [site](https://vaul.fsg.ulaval.ca/), faire Ctrl+F5 et constater les changements