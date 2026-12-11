.. _install_docker:

#########################################
Prérequis : installer et tester Docker
#########################################

.. index::
   docker; installation
   docker; test de présence

Plusieurs projets de ce cours s'exécutent dans un **conteneur Docker** : un environnement
complet, livré avec ROS 2 et ses dépendances déjà installés, identique sur toutes les
machines. C'est ce qui permet d'avoir le même comportement sur un poste de la salle, sur
un portable personnel et sur le serveur d'intégration continue.

Cette page est le **seul** endroit du cours où l'installation de Docker est décrite. Les
chapitres qui en ont besoin y renvoient.

.. _docker_deja_installe:

D'abord : avez-vous déjà Docker ?
=================================

**Si Docker est déjà installé sur votre machine, ne réinstallez rien** : passez directement
à la suite de votre chapitre. Pour le savoir, une seule commande :

.. code-block:: bash

   docker run --rm hello-world

Trois réponses possibles.

.. list-table::
   :header-rows: 1
   :widths: 42 58

   * - Ce que vous voyez
     - Ce que cela signifie
   * - ``Hello from Docker!`` suivi d'un paragraphe d'explications
     - **Tout est en place.** Rien à installer, rien à configurer : retournez à votre chapitre.
   * - ``docker: command not found``
     - Docker n'est pas installé : suivez la section ci-dessous correspondant à votre système.
   * - ``permission denied while trying to connect to the Docker daemon socket``
     - Docker est installé, mais votre compte n'a pas le droit de lui parler. Il ne manque
       que l'étape « groupe ``docker`` » décrite dans l'onglet Linux.

.. tip::

   Deux commandes utiles pour compléter le diagnostic :

   .. code-block:: bash

      docker --version     # la version du client, s'il est installé
      docker info          # l'état du démon ; échoue si le service n'est pas démarré

   Si ``docker info`` se plaint que le démon ne tourne pas, sous Linux :
   ``sudo systemctl start docker`` (et ``sudo systemctl enable docker`` pour qu'il démarre
   au prochain allumage). Sous Windows et macOS, il suffit de lancer Docker Desktop.

Installer Docker
================

Choisissez l'onglet correspondant à votre système.

.. tab-set::

   .. tab-item:: Linux

      Suivez les instructions officielles : `installer Docker Engine <https://docs.docker.com/engine/install/>`_
      (pour Ubuntu : `installer Docker Engine sur Ubuntu <https://docs.docker.com/engine/install/ubuntu/>`_).

      Ajoutez ensuite votre compte au groupe ``docker``, sans quoi il faudra préfixer chaque
      commande par ``sudo`` :

      .. code-block:: bash

         sudo usermod -aG docker $USER

      Fermez puis rouvrez votre session — un changement de groupe n'est pris en compte qu'à
      la connexion — puis vérifiez :

      .. code-block:: bash

         docker run --rm hello-world

      Voir aussi les `étapes post-installation <https://docs.docker.com/engine/install/linux-postinstall/>`_
      de la documentation Docker.

   .. tab-item:: Windows

      Installez `Docker Desktop pour Windows <https://docs.docker.com/desktop/setup/install/windows-install/>`_,
      en choisissant le moteur **WSL 2** (c'est le choix par défaut).

      Puis, dans ``Settings`` → ``Resources`` → ``WSL integration``, activez l'intégration pour
      votre distribution ``Ubuntu-24.04``. La commande ``docker`` devient alors utilisable
      **depuis le terminal Ubuntu de WSL**, ce qui est ce dont nous avons besoin.

      Vérifiez depuis le terminal Ubuntu :

      .. code-block:: bash

         docker run --rm hello-world

   .. tab-item:: macOS

      Installez `Docker Desktop pour Mac <https://docs.docker.com/desktop/setup/install/mac-install/>`_,
      en prenant la version correspondant à votre processeur (Apple Silicon ou Intel).

      Vérifiez dans un terminal :

      .. code-block:: bash

         docker run --rm hello-world

Ce qu'il faut savoir pour s'en servir
=====================================

Vous n'aurez pas à écrire de commandes ``docker`` à la main dans ce cours : chaque projet
fournit un script qui s'en charge. Trois notions suffisent néanmoins à comprendre ce qui
se passe.

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Terme
     - Ce que c'est
   * - **image**
     - un système de fichiers figé, contenant ROS 2 et les dépendances du projet. Elle se
       construit une fois, puis se réutilise. ``docker images`` les liste.
   * - **conteneur**
     - une exécution de cette image, isolée du reste de votre machine. Il démarre en
       quelques secondes et disparaît à la sortie. ``docker ps`` montre ceux qui tournent.
   * - **montage** (*volume*)
     - un dossier de **votre** machine rendu visible dans le conteneur. C'est ainsi que
       vous éditez le code avec votre éditeur habituel pendant qu'il se compile dans le
       conteneur.

.. warning::

   Ce qui est écrit **dans** un conteneur, hors des dossiers montés, disparaît quand il
   s'arrête. Votre code, lui, est en sécurité : il vit sur votre machine et n'est que
   monté dans le conteneur. Mais n'installez rien d'important à l'intérieur sans le
   reporter dans le ``Dockerfile`` du projet, sinon le travail sera perdu au conteneur
   suivant.

.. _docker_demarrer_projet:

Mettre en route un projet du cours
==================================

Les projets du cours vivent dans le dépôt du cours, et chacun fournit dans son dossier
``docker/`` un script ``start.sh`` qui fait tout : construire l'image si besoin, lancer le
conteneur, monter vos sources et vous donner une ligne de commande dedans.

**Un.** Récupérer le dépôt du cours, une fois pour toutes :

.. code-block:: bash

   mkdir -p ~/info_indus && cd ~/info_indus
   git clone https://github.com/yguel/informatique_industrielle_avec_ROS2.git

**Deux.** Aller dans le dossier ``docker`` du projet qui vous intéresse. Pour la simulation
du système 5 barres, utilisée au :doc:`chapitre 3 <../c03_test_your_code/p03s00_index>` :

.. code-block:: bash

   cd ~/info_indus/informatique_industrielle_avec_ROS2/mujoco/five_bars_ws/docker

**Trois.** Lancer le script :

.. code-block:: bash

   ./start.sh

Vous obtenez une invite de commande **à l'intérieur du conteneur**, dans un environnement
où ROS 2 est déjà chargé et le projet déjà compilé. Les commandes ``ros2`` s'y tapent
normalement. ``exit`` referme le conteneur.

.. note::

   ``start.sh`` se moque du dossier depuis lequel on l'appelle : il retrouve ses chemins
   tout seul. Les deux formes ci-dessous sont équivalentes, choisissez celle que vous
   préférez :

   .. code-block:: bash

      cd .../five_bars_ws/docker && ./start.sh     # on se place dans docker/
      cd .../five_bars_ws       && docker/start.sh # on reste à la racine du projet

   Le reste de la documentation utilise la seconde, plus courte à écrire.

.. note::

   La première construction d'une image prend une dizaine de minutes et télécharge
   plusieurs gigaoctets. Les fois suivantes sont immédiates : Docker garde l'image
   construite. Prévoyez donc de la lancer une première fois **avant** la séance, sur une
   connexion correcte.
