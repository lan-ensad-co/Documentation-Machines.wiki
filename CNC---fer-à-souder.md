### Projet : Airigami ###
### Cours associé : Animatum Materiae Flexibile, initiation à la recherche 3e année ###
Lien vers le site web du projet : `https://materiae-flexibile.ensad.fr/2020/11/09/tissus-mouvants/`

## Intro ##

Pour souder des textiles avec un revêtement plastique, nous avons installé sur le porte outils de la CNC un fer à souder. Nous avons réalisé plusieurs tests de hauteur du fer par rapport au tissu et de température en fonction des textiles testés (références à préciser, partenariat avec le laboratoire de l'espci x Jussieu de mécanique du solide).

## Action directe sur la machine ##

La CNC dispose d'un logiciel libre permettant de transmettre du gcode. L’interface permet de se déplacer selon les axes x,y,z. Il faut toujours contrôler pendant le mouvement l’éventuel fin de course et en cas de choc, stopper le courant par le bouton d’arrêt d’urgence. On relance d’abord la machine avant de défaire le bouton rouge puis faire un home machine.

Quelques commandes basiques de gcode : G1 pour activer un moteur, X10 pour X l’axe et 10 la distance (en mm), F100 pour la vitesse.

Remarque: On peut forcer l’arrêt du logiciel en cas de bug via la fenêtre de commande :
ps -cf | grep NomDuProcess #Trouver le numéro du process en cours
sudo kill -9 NuméroDuProcess #forcer l’arrêt de la tâche

On peut ensuite rouvrir le logiciel de contrôle de la CNC par les commandes suivantes :

cd Documents/ugs-platform-linux/
cd bin
sudo ./ugs platform
# cliquer sur ok (p)

Il existe une macro pour régler la hauteur de l’outil, en utilisant le bloc imprimer en 3D et en fixant la pince croco conductrice sur l’objet conducteur servant à faire la mise à niveau. Fixer l’origine de la machine manuellement puis cliquer sur le bouton « reset 0 ».

## Avec un tracé vectoriel ##

Le logiciel libre inkscape possède un plugin permettant de convertir un tracé vectoriel en gcode de commande de machine. Le format de sauvegarde d'inkscape est le .svg, si vous dessinez sur illustrator, il faut exporter le fichier .ai en .svg avant de l'utiliser dans inkscape.

-> voir fiche sur le logiciel inkscape (lien à mettre)

Une fois le gcode ouvert, le tracé apparaît à l'écran et il suffit de le lancer, en vérifiant au préalable qu'il est dans la zone accessible par la machine. 