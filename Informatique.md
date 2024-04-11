# **Conception informatique**
>[!WARNING]
>Cette section est valide seulement si l'utilisateur utilise le code fourni dans le répertoire du projet. L'utilisation d'un code différent rend cette section inutile.
<p style='text-align: justify;'>Cette section explique grossièrement le fonctionnement des différentes fonction utilisé pour faire la gravure.


<p style='text-align: justify;'>Ici, le but n'est pas d'expliquer comment faire la programmation de A à Z, on préfère expliquer le fonctionnement global et l'ordre d'intégration des sections du programme. Le tout, pour srendre le déverminage lors de l'intégration. Donc, on prend en compte que le lecteur utilise le code fourni dans ce répertoire. 
</p>

## **Fonctionnement normal**
<p style='text-align: justify;'>La figure suivante montre la routine de gravure typique lorsque la programmation sera complétée.
</p>

<img src= "https://github.com/S1m0n60/Graphicus-03/blob/main/Informatique/diagrammeSequence.png" width="512"/>

## **Mise en service du système informatique**
<p style='text-align: justify;'>Cette section donne quelque précision pour aider à l'intégration de la partie informatique. Pour rendre l'intégration de chaque partie simple, on recommande de suivre l'ordre recommandé ici.
</p>

### **Schéma de communication inter-routine**
<p style='text-align: justify;'>Pour bien comprendre les étapes d'intégration, l'image ci-dessous montre les ressources utilisées par chaque sous-routine.</p>

<img src= "https://github.com/S1m0n60/Graphicus-03/blob/main/Informatique/diagrammeComm.png" width="512"/>

### **1.Configuration de l'environnement du raspberryPi**

#### **Système d'exploitation**
On recommande d'avoir au préalable un raspberryPI qui utilise [Ubuntu 22.03](https://ubuntu.com/download/raspberry-pi/thank-you?version=22.04.4&architecture=desktop-arm64+raspi) comme système d'exploitation. En suivant la configuration rapide du mini ordinateur, la configuration est très facile.
#### **Environnement de développement intégré**
<p style='text-align: justify;'>L'environnement de développement recommandé est Vscode, plusieurs alternatives sont disponible. Par contre, l'équipe l'a utilisé tout au long du développement à cause de sa facilité d'intégration avec Github.

L'environnement Ubuntu rend l'installation de Vscode très simple. Il suffit d'écrire les lignes de code ci-dessous pour l'installer.
</p>

~~~
sudo apt update
sudo apt install code
~~~

#### **Installation du language de programmation**
<p style='text-align: justify;'>On recommande d'utiliser Python, l'utilisation de C ou C++ aurait été tout aussi valide. De fait, la seul chose qui a fait pencher la balance vers Python a été sa rapidité de programmation et sa facilité d'intégration avec l'environnement du RaspberryPi.

Comme pour Vscode, il suffit d'écrire quelque ligne dans l'invite de commande pour installer Python.

</p>

~~~
sudo apt update
sudo apt install python3-pip
~~~

#### **Connection au repertoire**
<p style='text-align: justify;'>Courage! Il reste seulement une étape avant de commencer le développement! Il faut maintenant connecter votre RaspberryPI au répertoire de Graphicus-03.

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
<p style='text-align: justify;'>Maintenant, ils suffit de cloner sa propre version du répertoire dans un fichier.
</p>

~~~
mkdir (Chemin au choix)/Graphicus
cd Graphicus
git clone https://github.com/S1m0n60/Graphicus-03
~~~

<p style='text-align: justify;'> Voila, la configuration est terminé. On peut maintenant commencer l'intégration.
</p>

### **2.Première compilation du programme**
<p style='text-align: justify;'>Ici, on explique les étapes à suivre pour importer le programme principal ainsi que les librairies requise pour la compilation du programme.
</p>

#### **Installation des librairies**
<p style='text-align: justify;'>Encore dans l'invité de commande, il suffit d'écrire chacune des commandes suivante. Ces commandes servent à importer des qui viennent du web.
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
<p style='text-align: justify;'>Il est maintenant temps de vérifier que tout les dépendances de chaque programme sont fonctionnel. Avant d'exécuter cette étape, on recommande de ne pas connecter le RaspberryPi à ses actionneur. On commence par écrire les commandes suivante.
</p>

~~~
code (Chemin vers le clone du répertoire)\Graphicus\Informatique\graphicus03.py
~~~
<p style='text-align: justify;'>Maintenant, c'est l'heure d'avoir du plaisir. Utiliser la commande "Ctrl+Alt+N" pour compiler le programme en entier. Ensuite,régler les problèmes de programmation s'il y en a.
</p>


### **3.Première mise en marche**
<p style='text-align: justify;'>Félicitation, c'est maintenant l'heure de faire le test final de votre propre version de Graphicus-03. Pour bien effectuer cette première mise en marche, tout les raccordements électrique de la machine doivent être fait et la graveuse doit être sous tension. 

Les commandes suivante vont démarrer l'execution de la machine.

</p>

~~~
cd (Chemin vers le clone du répertoire)\Graphicus\Informatique
~~~
~~~
python3 graphicus03.py
~~~

<p style='text-align: justify;'>Une fois démarré, l'interface d'utilisateur s'ouvrira et la machine va attendre votre choix de gravure. Au choix d'une image, la machine executera sa séquence normale.

Félicitation, vous êtes maintenant propriétaire d'une graveuse à verres.

</p>

## **Navigation**

* [Section principale](https://github.com/S1m0n60/Graphicus-03/wiki)
* [Section mécanique](https://github.com/S1m0n60/Graphicus-03/wiki/M%C3%A9canique)
* [Section électrique](https://github.com/S1m0n60/Graphicus-03/wiki/%C3%89lectrique)
