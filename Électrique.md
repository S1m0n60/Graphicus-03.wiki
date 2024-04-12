# **Conception électrique**
<p style='text-align: justify;'>
Cette section montre les étapes à suivre pour réaliser la partie électrique de la graveuse. Soit l'assemblage de la boite électrique, la fabrication du circuit du laser et le raccordement final des capteurs et des actionneurs.
</p>

## **Schéma du système électrique global**
<img src= "https://github.com/S1m0n60/Graphicus-03/blob/main/Electrique/elecGlobal.png" width="512"/>


## **Plan électrique**
<p style='text-align: justify;'>
La figure ci-dessous affiche les branchements électriques sur la carte du RaspberryPi.
</p>
<img src= "https://github.com/S1m0n60/Graphicus-03/blob/main/Electrique/planPI4.PNG" width="100%"/>

Noter que ce plan est une toute petite partie du plan complet du projet. Le plan complet est disponible [ici](https://github.com/S1m0n60/Graphicus-03/blob/main/Electrique/Team%20L%C3%A9vis%20et%20co.pdf).

>[!NOTE]
> Pour effectuer des modifications du plan électrique sur votre propre itération de Graphicus-03, le [projet](https://github.com/S1m0n60/Graphicus-03/tree/main/Electrique/Team%20L%C3%A9vis%20et%20co) AutoCAD est disponible dans le répertoire.

## **Chronologie de l'assemblage**

### **1. Boite électrique**
<p style='text-align: justify;'>
Avant de brancher les équipements, il est recommandé d'assembler le boitier électrique. Cette étape sauve beaucoup de temps lorsqu'il est temps de faire le raccordement final.

La figure ci-dessous montre le positionnement des différentes cartes.
</p>
<img src= "https://github.com/S1m0n60/Graphicus-03/blob/main/Electrique/boiteElectrique.png" width="512"/>


### **2. Laser**
<p style='text-align: justify;'>Après l'assemblage de la boite électrique, il est recommandé de fabriquer le circuit du laser. Le circuit est fabriqué dans le but de rendre le laser plus modulaire. Ce circuit permet d'utiliser n'importe quelle diode laser car le circuit s'occupe de l'alimentation et de la modulation.

La figure ci-dessous montre le circuit à réaliser.
</p>

<img src= "https://github.com/S1m0n60/Graphicus-03/blob/main/Electrique/laser.PNG" width="100%"/>

<p style='text-align: justify;'>Le circuit peut être réalisé de plusieurs manières différentes. Cependant, il est conseillé de concevoir le circuit sur une plaquette de développement de type "ProtoBoard" en raison de ses connexions soudées, ce qui améliore la fiabilité des contacts.
</p>
<img src= "https://github.com/S1m0n60/Graphicus-03/blob/main/Electrique/protoboard.jpg" width="512"/>

### **3. Raccordement final**
<p style='text-align: justify;'>Une fois la boite électrique assemblée et le circuit du laser fabriqué, la machine est prête à être raccordée.

Les [plans](https://github.com/S1m0n60/Graphicus-03/blob/main/Electrique/Team%20L%C3%A9vis%20et%20co.pdf) de raccordement sont une source d'orientation tout au long des branchements.

De plus, il est recommandé d'utiliser des câbles du types multibrins, des attaches autobloquantes et des attaches câbles collant lors du raccordement des actionneurs et des capteurs pour rendre les raccordements plus esthétiques. 

Voici un exemple d'utilisation de ces accessoires, illustré par les figures ci-dessous.
</p>
<img src= "https://github.com/S1m0n60/Graphicus-03/blob/main/Electrique/ZipTieCollant.png" width="512"/>

<img src= "https://github.com/S1m0n60/Graphicus-03/blob/main/Electrique/multibrin.jpg" width="512"/>


## **Navigation**

* [Section principale](https://github.com/S1m0n60/Graphicus-03/wiki)
* [Section mécanique](https://github.com/S1m0n60/Graphicus-03/wiki/M%C3%A9canique)
* [Section informatique](https://github.com/S1m0n60/Graphicus-03/wiki/Informatique)

