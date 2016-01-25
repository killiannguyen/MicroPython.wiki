![micropython_logo_unofficial-2](https://cloud.githubusercontent.com/assets/16875999/12557635/1af68546-c38c-11e5-8853-28e902286803.png)
## C'est quoi ?
![image1](https://cloud.githubusercontent.com/assets/16875999/12557652/3201ef64-c38c-11e5-9569-16a6fa8f92fb.png)


## Introduction
Créée par Damien George en 2013, MicroPython est une version rapide, optimisée et allégée du langage de programmation Python3 pour système embarquée. L'idée est venu en construisant un Robot, il lui fallait donc quelque chose de petit et puissant. 
Damien George a pris environs 700 heure et 6 mois pour effectuer MicroPython, la carte et le langage compris. 

Le projet MicroPython à été lancer sur Kickstarter et dispose donc d’une grande communauté. L'objectif était d'atteindre les 15 000 £, ils ont atteint 100 000 £.  
Le projet à pris une telle ampleur que la version européenne de la NASA s’intéresserait particulièrement à MicroPython. 

## MicroPython et les autres
### Pourquoi le langage Python
![image4](https://cloud.githubusercontent.com/assets/16875999/12557671/429b47da-c38c-11e5-9e62-bfae8a3fd428.png)
Le langage python est idéal pour les microcontrôleurs, c’est un langage de haut niveau qui est facile à apprendre et dispose également d’une grande communauté. 

### Différence entre MicroPython et Python
MicroPython est du python pour système embarqué. MicroPython ce n’est donc pas 100% de python, il a la même grammaire mais les librairies n’y sont pas toutes. Fournir les bibliothèque complète de python n'a pas de sens, de nombreux module ne sont pas utilisable ou utile pour les micrôcontroleur. De plus, il n'y a pas assez de mémoire pour déployer toute la librairie de python sur les systèmes embarqués.

MicroPython peut être 10 fois plus rapide que python sur les opérations arithmétique que CPython.
Contrairement aux langages CPython, le MicroPython inclut l’assembleur en ligne ce qui est un avantage pour tous systèmes embarqués.  

Il utilise également le garbage collector contrairement aux langages CPython qui utilise le reference-counting, ce qui améliore l’utilisation de la RAM et libère l’espace alloué aux objets innutilisé. 
Pour fonctionner sur MicroControleur, l’utilisation de la RAM est un des points les plus importants de MicroPython. MicroPython minimise fortement l’usage de la RAM. 

Sa facilité de programmation est du à ses classes et méthodes qui sont un réel point fort de MicroPython.

### Avantage de MicroPython
MicroPython est un langage interpréter contrairement au langage C. Ce qui fait de lui un langage simple d’utilisation. Pour l'utiliser il suffit de brancher le câble USB et pour programmer il suffit de copier le programme dans le fichier texte. On peut également ouvrir un terminal et taper ses commandes directement sur la carte. 

Le programmeur accède simplement à des classes et des méthodes ceci permet pour les programmeurs amateur un faible temps d'investissement. Le MicroPython ouvre des possibilités pour le prototypage rapide et les possibilités d'améliorer la maintenance du code et la portabilité. Micro Python permet de faire clignoter des LEDS sans aucun effort, lire des tensions, faire bouger des moteurs et servo moteurs, jouer du son, écrire/lire des données sur la carte micro SD, établir des communications sans fils (avec un module complémentaire). 
##### Fonctionnement de l'interruption
![switch](https://cloud.githubusercontent.com/assets/16875999/12568285/fa2d3754-c3c4-11e5-96f7-c84c3ff0370a.png)

##### Fonctionnement de l'accéléromètre
![accel](https://cloud.githubusercontent.com/assets/16875999/12568340/63bdd336-c3c5-11e5-81de-67cddee54d50.png)

Toutes les taches de compilations sont effectuées sur le microcontrôleur
Le langage C n'inclue pas l'exception des erreurs, les programmeurs doivent donc écrire eux mêmes leurs propres gestions des erreurs. MicroPython comprend l'exception et la gestion d'erreur de python (try exept). Ce qui permet aux programmeurs d'identifier l'erreur assez facilement et de faire son programme plus facilement.

La consommation de MicroPython est bien inférieur a raspberry pi du à l'absence de processeurs graphiques et la fuite au niveau des ports USB. Et enfin, là encore comme Arduino, il n'est pas nécessaire de connaitre à la perfection le langage Python étant de donné que tout est géré par des classes. 

MicroPython est sous la licence MIT et est disponible librement sous github. 

## MicroPython sur carte
### STM32F4
![stm32-f4-discovery-stm32f4-conseil-de-developpement-w-st-link-v2-vert](https://cloud.githubusercontent.com/assets/16875999/12562028/44d0ee26-c3a3-11e5-83ea-a0b3258b334f.jpg)
A l'heure actuelle MicroPython est destiné aux processeurs ARM, 32 bit. Micro Python est une réécriture complète d'un interpréteur Python conduite pour fonctionner sur des systèmes Microcontrôleur ayant une mémoire RAM et Flash limitée. 
* STM32F4 - DISCO
 * 168 Mhz
 * 1 Mb Flash
 * 198 kB RAM

Par exemple nous avons MicroPython sur la pyboard. La pyboard utilise un microcontrôleur assez sophistiqués et couteux. Mais nous pouvons utiliser MicroPython sur un microcontrôleur beaucoup moins chers et possédant des fonctionnalités réduites (vitesse d'horloge ou autre) pour des applications limités tout en conservant l'intégrité du système MicroPython. 

### Minimum pour un Microcontrôleur
* 70 Mhz
* 64 kB Flash
* 4 kB RAM

Cependant Micropython pourrait évoluer dans le temps et les exigences minimales pourrait augmenter. Alors lorsqu'on choisit son Microcontrôleur il est préférable de se laisser une certaine marge, il serait dommage de ne pas exploiter MicroPython correctement dû au microcontrôleur. 

## Installation de MicroPython
###Le matériel nécessaire:
* Simplement une carte STM32F4 
* Un PC sous linux
* Un cable Micro-USB 
* Un cable Mini-USB. 

L’installation de MicroPython sur une carte disposant d’un Microcontrôleur STM32F4 se fait en quelque ligne et ne devrait pas prendre plus de 2 heures.

Commence par installer la compilation croisée 

![image1](https://cloud.githubusercontent.com/assets/16875999/12557757/9de10a08-c38c-11e5-90e5-48fbb2f19de0.png)

Ensuite on installe le GDB (Gnu Project Debugger), le débugger standard du projet GNU.
 
![image2](https://cloud.githubusercontent.com/assets/16875999/12557966/95bae96a-c38d-11e5-8b0e-18419e8cb6c6.png)

Ensuite on récupérer et compiler le firmware.

![image3](https://cloud.githubusercontent.com/assets/16875999/12557993/b8f91726-c38d-11e5-997a-8d29c47ac952.png)


Puis on créer un répertoire dedans et on créer le firmware

![image4](https://cloud.githubusercontent.com/assets/16875999/12558005/c21d8080-c38d-11e5-87fe-7b8e0d436b60.png)

![image5](https://cloud.githubusercontent.com/assets/16875999/12558007/c4144946-c38d-11e5-9dad-32580af5f7fa.png)


On charge le firmware

![image6](https://cloud.githubusercontent.com/assets/16875999/12558011/c6afe39a-c38d-11e5-8ba1-8f4dc0fb517e.png)

![image7](https://cloud.githubusercontent.com/assets/16875999/12558012/c85df57e-c38d-11e5-93b7-d5aa8f857e72.png)

![image8](https://cloud.githubusercontent.com/assets/16875999/12558015/c9f3ea6a-c38d-11e5-8c41-8b7b509df37f.png)

### FreeRtos
MicroPython fonctionne en bare métal, il est possible d’installer facilement MicroPython sur freeRtos.

Par exemple FreeRTOS est utilisé avec le cc3200 https://github.com/micropython/micropython/tree/master/cc3200/FreeRTOS

C'est un bon début pour regarder comment le faire fonctionner sur un autre système

### Portage de MicroPython
Il faut se rendre sur https://github.com/micropython/micropython il y a déjà des portages effectué.
Si l'on veut commencer un portage sur un autre microcontrôleur il faut utiliser minimal/

## Architecture interne
MicroPython est facile à utiliser par ses librairies. Elle dispose de nombreuse classe et méthode qui font que l’utilisateur amateur peut programmer facilement. L’utilisateur avancé peut utilisé MicroPython avec l'assembleur en ligne. 

La librairie de MicroPython s’améliore de plus en plus et nous pouvons nous même rajouter notre librairie. 

Par exemple sur la pyboard on utilise principalement la librairie spécifique à la pyboard avec comme module pyb. Cette fonction génère plusieurs classe et méthode telle qu’un convertisseur analogique numérique, un accéléromètre, le bus I2C, les led etc…

![help](https://cloud.githubusercontent.com/assets/16875999/12567716/049addc6-c3c1-11e5-9304-9d2a26e61208.png)

## Conclusion

Ce langage est intéressant par ses nombreuses librairies possédant ses classes et méthodes et sa possibilité de programmer en assembleur ce qui fais de lui un langage de programmation qui peut être utilisé par les amateurs ou les programmeurs avancés. 

MicroPython est souvent associées à la pyboard mais on peut l’utiliser également sur d’autre carte et sa prend que très peu de temps. 

Avant MicroPython, les personnes utilisaient LUA pour un manque de meilleur choix, MicroPython est maintenant une bonne alternative. 



