# **Conception informatique**
>[!WARNING]
>Cette section est valide seulement si l'utilisateur utilise le code fourni dans le répertoire du projet. L'utilisation d'un code différent rend cette section inutile.
<p style='text-align: justify;'>Cette section explique brièvement le fonctionnement des différentes fonctions utilisées pour faire la gravure.

<p style='text-align: justify;'>Ici, le but n'est pas d'expliquer comment faire la programmation de A à Z, on préfère expliquer le fonctionnement global et l'ordre d'intégration des sections du programme. Le tout, pour rendre le déverminage lors de l'intégration. Donc, on prend en compte que le lecteur utilise le code fourni dans ce répertoire. 
</p>

## **Fonctionnement normal**
<p style='text-align: justify;'>La figure suivante montre la routine de gravure typique lorsque la programmation sera complétée.
</p>

<img src= "https://github.com/S1m0n60/Graphicus-03/blob/main/Informatique/diagrammeSequence.png" width="512"/>

## **Mise en service du système informatique**
<p style='text-align: justify;'>Cette section donne quelques précisions pour aider à l'intégration de la partie informatique. Pour rendre l'intégration de chaque partie simple, il est recommandé de suivre l'ordre proposé ici.
</p>

### **Schéma de communication inter-routine**
<p style='text-align: justify;'>Pour bien comprendre les étapes d'intégration, l'image ci-dessous montre les ressources utilisées par chaque sous-routine.</p>

<img src= "https://github.com/S1m0n60/Graphicus-03/blob/main/Informatique/diagrammeComm.png" width="512"/>

### **1. Configuration de l'environnement du Raspberry Pi**

#### **Système d'exploitation**
On recommande d'avoir au préalable un RaspberryPi qui utilise [Ubuntu 22.03](https://ubuntu.com/download/raspberry-pi/thank-you?version=22.04.4&architecture=desktop-arm64+raspi) comme système d'exploitation. En suivant la configuration rapide du mini ordinateur, la configuration est très facile.
#### **Environnement de développement intégré**
<p style='text-align: justify;'>L'environnement de développement recommandé est VS Code, plusieurs alternatives sont disponibles. Par contre, l'équipe l'a utilisé tout au long du développement à cause de sa facilité d'intégration avec Github.

L'environnement Ubuntu rend l'installation de VS Code très simple. Il suffit d'écrire les lignes de code ci-dessous pour l'installer.
</p>

~~~
sudo apt update
sudo apt install code
~~~

#### **Installation du language de programmation**
<p style='text-align: justify;'>On recommande d'utiliser Python, l'utilisation de C ou C++ aurait été tout aussi valide. De fait, la seule chose qui a fait pencher la balance vers Python a été sa rapidité de programmation et sa facilité d'intégration avec l'environnement du Raspberry Pi.

Comme pour VS Code, il suffit d'écrire quelques lignes dans l'invite de commande pour installer Python.

</p>

~~~
sudo apt update
sudo apt install python3-pip
~~~

#### **Connexion au répertoire**
<p style='text-align: justify;'>Courage! Il reste seulement une étape avant de commencer le développement! Il faut maintenant connecter votre Raspberry Pi au répertoire de Graphicus-03.

Il suffit d'écrire les lignes de code suivante pour accéder au répertoire. Noter qu'il n'est pas nécessaire de comprendre le fonctionnement de chaque commande utilisé.

On commmence par installer et configurer Git.
</p>

~~~
sudo apt update
sudo apt install git
~~~
~~~
git config --global user.name "Ton nom"
git config --global user.email "Toncourriel@tondomaine.com"
~~~
<p style='text-align: justify;'>Maintenant, il suffit de cloner sa propre version du répertoire dans un fichier.
</p>

~~~
mkdir (Chemin au choix)/Graphicus
cd Graphicus
git clone https://github.com/S1m0n60/Graphicus-03
~~~

<p style='text-align: justify;'> Voilà, la configuration est terminé. On peut maintenant commencer l'intégration.
</p>

### **2. Première compilation du programme**
<p style='text-align: justify;'>Ici, on explique les étapes à suivre pour importer le programme principal ainsi que les librairies requises pour la compilation du programme.
</p>

#### **Installation des librairies**
<p style='text-align: justify;'>Encore dans l'invité de commande, il suffit d'écrire chacune des commandes suivantes. Ces commandes servent à importer des librairies venant du web.
</p>

~~~
pip install PySide2
~~~

~~~
pip install tkinter
~~~

~~~
pip install xml.dom
~~~
~~~
pip install svgpath2mpl
~~~
~~~
pip install math
~~~
~~~
pip install queue
~~~
~~~
pip install time
~~~
~~~
pip install RPi.GPIO
~~~
~~~
pip install threading
~~~

#### **Première compilation du programme**
<p style='text-align: justify;'>Il est maintenant temps de vérifier que toutes les dépendances de chaque programme sont fonctionnels. Avant d'exécuter cette étape, on recommande de ne pas connecter le Raspberry Pi à ses actionneurs. On commence par écrire les commandes suivantes.
</p>

~~~
code (Chemin vers le clone du répertoire)\Graphicus\Informatique\graphicus03.py
~~~
<p style='text-align: justify;'>Maintenant, c'est l'heure d'avoir du plaisir. Utiliser la commande "Ctrl+alt+N" pour compiler le programme en entier. Ensuite, régler les problèmes de programmation s'il y en a.
</p>


### **3. Première mise en marche**
<p style='text-align: justify;'>Félicitations, c'est maintenant l'heure de faire le test final de votre propre version de Graphicus-03. Pour bien effectuer cette première mise en marche, tous les raccordements électriques de la machine doivent être faits et la graveuse doit être sous tension. 

Les commandes suivantes vont démarrer l'exécution de la machine.

</p>

~~~
cd (Chemin vers le clone du répertoire)\Graphicus\Informatique
~~~
~~~
python3 graphicus03.py
~~~

<p style='text-align: justify;'>Une fois démarrée, l'interface d'utilisateur s'ouvrira et la machine va attendre votre choix de gravure. Au choix d'une image, la machine exécutera sa séquence normale.

Félicitations, vous êtes maintenant propriétaire d'une graveuse à verres.

</p>

## **Navigation**

* [Section principale](https://github.com/S1m0n60/Graphicus-03/wiki)
* [Section mécanique](https://github.com/S1m0n60/Graphicus-03/wiki/M%C3%A9canique)
* [Section électrique](https://github.com/S1m0n60/Graphicus-03/wiki/%C3%89lectrique)
