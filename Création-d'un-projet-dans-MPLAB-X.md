# Création d'un projet dans *MPLAB X*

Lors de la création d'un projet, vous devez préciser une série de paramètres, dans plusieurs fenêtres de dialogue.

## Le type de projet

Nous allons créer des nouveaux projets pour des microcontrôleurs de *Microchip* :

![createProject1](https://github.com/BEAMS-EE/ELECH309/blob/main/img/newProj1.png)

* Dans le menu *File*, sélectionnez *New Project…*
* Sélectionnez *Microchip Embedded* et *Standalone Project*
 
## Le microcontrôleur et le programmateur

Un paramètre important du projet est évidemment le microcontrôleur sur lequel le programme sera exécuté.  Il définit les caractéristiques hardware de la cible : taille des mémoires, périphériques…

![createProject2](https://github.com/BEAMS-EE/ELECH309/blob/main/img/newProj2.png)

* Dans *Family*, sélectionnez *16-bit DSCs (dsPIC33)*
* Dans *Device*, sélectionnez *dsPIC33FJ128MC802*

Le 3ème paramètre définit l'outil qui fera le lien entre votre PC et le microcontrôleur.  Il permet de transférer votre programme dans sa mémoire.  Il permet également de le débugger.



* Cochez *Show All*
* Dans *Tool*, sélectionnez *Pickit 4*
 
Il y a aussi une famille *Recently used*, qui permet un accès rapide à vos microcontrôleurs favoris.

## Le compilateur

Le compilateur traduit votre code source (en C) en langage machine. Il dépend évidemment du type de microcontrôleur choisi.  *XC16* est le compilateur fourni par *Microchip*.  Il existe des firmes spécialisées dans le développement de compilateurs qui proposent des alternatives, généralement payantes.

![createProject3](https://github.com/BEAMS-EE/ELECH309/blob/main/img/newProj3.png)

* Sélectionnez *XC16*
 
## Derniers détails

![createProject4](https://github.com/BEAMS-EE/ELECH309/blob/main/img/newProj4.png)

Enfin, vous devez donner un nom à votre projet et décider où vous voulez le sauver.
Lors de son installation, *MPLAB X* a créé un dossier *MPLABXProjects* dans votre dossier utilisateur, qui est l'emplacement proposé par défaut.
*MPLAB X* sauve ses projets dans un dossier portant son nom avec une extension *".X"*.

Vous pouvez modifier cet emplacement, en respectant quelques restrictions : l'emplacement et le nom de votre projet ne peuvent contenir ni espace ni caractères accentués (é, à, ç…).
Par exemple : *c:\Users\mosee\enseignement\ELECH309\2021\MPLABX\gpio1.X* est valide.
 
