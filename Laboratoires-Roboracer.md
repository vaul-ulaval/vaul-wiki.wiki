## Pré-requis

Avant d'embarquer sur les laboratoires, assurez d'avoir lu [[Utilisation du serveur de simulation (Serge)]]

## Séminaire 2

Lors du séminaire 2, nous avons fait un survol de l'algorithme Wall Follow et avons fait un petit environnement pour que vous puissiez coder sans toucher à ROS2.

Pour référence, voici les [slides présentés](https://ulavaldti.sharepoint.com/:p:/r/sites/VAUL/Documents%20partages/General/VAUL%20Documents/Formations/2025-2026/07%20-%20Algos%20de%20course%20autonome.pptx?d=w4deb5798444a4ccf882d9dbea5ae3b77&csf=1&web=1&e=2rJ6Hp)

Ainsi que le guide pour faire un Wall Follow simplifié: [[Séminaire sur le Wall Follow]]

## Intro à ROS

Pour effectuer les laboratoires vous allez avoir besoin de connaissances de bases sur [ROS2 humble](https://docs.ros.org/en/humble/index.html). Robot Operating System (ROS) est un middleware s'installant sur Ubuntu permettant de distribuer un système robotique en plusieurs parties. Celui-ci fourni également plusieurs outils indispensable pour le déboguage comme Rviz ou l'enregistrement de rosbags. Pour s'introduire, vous pouvez consulter le [séminaire d'introduction](https://www.youtube.com/watch?v=vAb5SnaJbF0&list=PL125ARjD2GAQM5pfGsJEozWxafsucLw1G&index=4).

Sinon voici quelques liens de notions importantes à connaître avant de commencer les labs. Vous pouvez suivre les tutoriels suivants tout en étant connecter au devcontainer afin d'expérimenter avec ROS
- [Nodes](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html)
- [Topics](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html)
- [Workspace](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html)
- [Package](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html)
- [Pub/Sub Nodes with Python](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html)

### Laboratoires Roboracer

Pour les laboratoires, chaque lab vient avec une vidéo explicative (En anglais) et avec des instructions et du code template sur Github. Vous pouvez cloner les répertoires dans votre `dev_ws` et essayer de faire les labs

> [!IMPORTANT]
> Prenez note que vous devez effectuer vos développement dans le dossier `dev_ws`. Tout travail en dehors de ce répertoire sera perdu

#### Lab 1 - Wall Follow

Apprentissages importants:
- Contrôle PID
- Objectif de contrôle (Suivre le mur à une distance de `d` mètres)

[Vidéo explicative](https://www.youtube.com/watch?v=qIpiqhO3ITY&list=PL7rtKJAz_mPdFDJtufKmqfWRNu55s_LMc&index=6)

[Instructions](https://github.com/f1tenth/f1tenth_lab3_template)

[Solution](https://github.com/vaul-ulaval/wall_following_node/blob/main/src/wall_follow_node.cpp)

Dans votre `dev_ws`:
```bash
git clone https://github.com/f1tenth/f1tenth_lab3_template
colcon build --symlink-install
```

#### Lab 2 - Gap Follow

Apprentissages importants:
- Algorithme réactif
- Évitement d'obstacle de base

[Vidéo explicative](https://www.youtube.com/watch?v=5asfD-_Z9x8&list=PL7rtKJAz_mPdFDJtufKmqfWRNu55s_LMc&index=7)

[Instructions](https://github.com/f1tenth/f1tenth_lab4_template)

[Solution](https://github.com/vaul-ulaval/gap_following/blob/dev/scripts/gap_following_node.py)

Dans votre `dev_ws`:
```bash
git clone https://github.com/f1tenth/f1tenth_lab4_template
colcon build --symlink-install
```