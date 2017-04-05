# Objectifs 
* Manipuler le matériel
* Compiler et téléverser du code
* Utiliser des leds

# Ateliers
1. [Traffic Lights](https://github.com/Mohsen3861/SmartObject/wiki/Traffic-Lights)
2. [Morse](https://github.com/Mohsen3861/SmartObject/wiki/Morse)
3. [PWM Led](https://github.com/Mohsen3861/SmartObject/wiki/PWM-Led)

# Pré-requis
Installation de l'[IDE Arduino](https://www.arduino.cc/en/Main/Software)
Environnement de test : 
* Arduino 1.8.2
* Carte STM32 Nucleo
* Mac OSX 10.12 (Sierra)

⚠️  Pour pouvoir utiliser l'IDE sur des cartes de type Nucleo L4xx, il est nécessaire de suivre [ce guide](https://github.com/stm32duino/wiki/wiki/Getting-Started).

## Etapes
1. Installer "STM32L4xx Cores by ST-Microelectronics (inclut les cartes NUCLEO-L476RG)"
2. Charger le croquis Blink sur l'IDE (Fichier --> Exemples --> 01.Basics --> Blink)
3. Téléverser le programme.
Si la LED de la carte clignote, l'installation est fonctionnelle.

⚠️ Utilisateur MacOS - le programme nucleoFlasherMacOsX peut causer un problème de permission. Pour résoudre ce problème on ajoute un droit d'execution sur l'éxécutable nucleoFlasherMacOsX. Pour ce faire ouvrez un terminal à l'emplacement du fichier, puis saisir la ligne de commande suivante : chmod +x nucleoFlasherMacOsX