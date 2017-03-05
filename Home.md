## Liste du matériel nécessaire : 

- Une carte Arduino Uno : [http://snootlab.com/arduino-genuino-fr/956-genuino-uno-fr.html](http://snootlab.com/arduino-genuino-fr/956-genuino-uno-fr.html)
- Une plaque de prototypage : [http://snootlab.com/breadboard/28-white-breadboard-170.html](http://snootlab.com/breadboard/28-white-breadboard-170.html)
- Un bouton poussoir : [http://snootlab.com/composants/102-bouton-poussoir-12mm.html](http://snootlab.com/composants/102-bouton-poussoir-12mm.html)
- Une résistance de 10k : [http://snootlab.com/composants/197-resistances-10-kohms-5-1-4w.html](http://snootlab.com/composants/197-resistances-10-kohms-5-1-4w.html)
- Une imprimante Thermique : [https://snootlab.com/adafruit/935-starter-kit-mini-imprimante-thermique-fr.html](https://snootlab.com/adafruit/935-starter-kit-mini-imprimante-thermique-fr.html)
- Cordons M/M : [http://snootlab.com/cables/20-kit-10-cordons-6-m-m.html](http://snootlab.com/cables/20-kit-10-cordons-6-m-m.html)

## Plan de montage : 


![](http://blog.animtic.fr/content/circuit-boite-histoire.jpg)

## Modifier les histoires

Le texte est à inclure dans la section void textes (ligne 32) du programme, voici une liste non exhaustive des codes à ajouter pour formater votre texte : 

- \n : indique un retour à la ligne
- \x27 : '
- \x22 : "
- \x85 : à
- \x82 : é
- \x8A : è
- \x88 : ê
- \x89 : ë
- \x87 : ç
- \x93 : ô
- \x94 : ö
- \x96 : û

La liste complète des codes est à retrouver sur le fichier d'exemple de la bibliothèque de l'imprimante :

Fichier -> Exemples--> Adafruit Thermal Printer Library --> B_charsets

Vous pouvez utilisez la fonction rechercher et remplacer de votre éditeur de texte pour formater le texte avant de l'ajouter dans votre programme

## Cadavre exquis 

Pour utiliser le mode cadavre exquis, retirez les `/* `et `*/` du code des lignes 75 et 107. 
Commentez la fonction histoire en ajoutant `/* `et `*/` aux lignes 34 et 68
