# Objectifs 
* Définir le projet
* Appréhender le Wi-Fi
* Réaliser le montage électronique

## Projet
Effectuer des relevés de ping heure par heure sur une box appairé. Les données récupérées nous permettrons de monitorer l'état du réseau. Un sysadmin pourrait donc lancer ses mises à jours lorsque le réseau est le moins sollicité et vérifier que son serveur supporte la charge sur les heures de pointes.

## Matériel
* Arduino
* 1 ESP8266
* 2 fils courts
* 5 fils longs

## Description du système
Nous testons le réseau local et le réseau externe (www.google.fr) pour nos relevés.
Le ESP8266 est relié à l'arduino et agit comme la carte réseau.