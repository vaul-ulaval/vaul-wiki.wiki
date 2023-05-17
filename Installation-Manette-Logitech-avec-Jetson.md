Lorsqu'on veut utiliser une manette Logitech F710 sur un ordinateur Jetson, il faut modifier un paramètre du kernel et le recompiler pour que celle-ci fonctionne normalement. Heureusement, quelqu'un a déjà fait le travail pour nous ici : [https://github.com/jetsonhacks/logitech-f710-module](https://github.com/jetsonhacks/logitech-f710-module).

Malheureusement, ce n'est pas compatible avec toutes les versions de Linux (ou JetPack). Commençons par vérifier notre version de kernel avec les commandes suivantes : 

```
cd ~
git clone git@github.com:jetsonhacks/jetsonUtilities.git
cd jetsonUtilities
python jetsonInfo.py
```

La sortie devrait donner la version de kernel sous la forme "L4T XX.X.X". Sur le repo GIT proposé plus haut, vérifiez si votre version de kernel est disponible dans le dossier "build". Si c'est le cas, vous avez de la chance, il ne vous reste qu'à exécuter les commandes suivantes : 

```
cd ~
git clone git@github.com:jetsonhacks/logitech-f710-module.git
cd ogitech-f710-module
./install-module.sh
sudo reboot
```

Et le tour est joué !

Toutefois, si votre kernel n'est pas disponible dans la liste, il faudra télécharger les sources, récupérer la config Linux et compiler le kernel à nouveau. 
