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
sudo apt install python3 idle3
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
mkdir Graphicus
cd Graphicus
git clone https://github.com/S1m0n60/Graphicus-03
~~~

<p style='text-align: justify;'> Voila, la configuration est terminé. On peut maintenant commencer l'intégration.
</p>

### **2.Routine principale**

### **3.Routine de mouvement**

### **4.Routine de traitement d'image**