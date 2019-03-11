# Cahier des charges - Träumerei

## But

Développer une application Xamarin pour synthétiser des images avec un algorithme s'inspirant de:

* https://jeremykun.com/2012/01/01/random-psychedelic-art/
* http://reedbeta.com/blog/generating-abstract-images-with-random-functions/

Le but serait de pouvoir influencer des hyperparamètres d'une fonction de synthèse d'image avec des données venant des capteurs du téléphone

## Objectifs primaires

* Générer une image aléatoire au clic de l'utilisateur sur le canevas
* Enregirstrer l'image dans la galerie
* Taille de l'image selon les dimensions de l'écran du téléphone
* Intégration de valeurs de capteurs du téléphone dans la génération de l'image

## Objectifs secondaires

* Animation de l'image en fonction du temps (variations des paramètres), l'utilisateur n'aurait plus besoin de cliquer pour générer une image mais le clique se transforme en fonction pause/play de l'animation
* Utilisations de plus de capteurs !

## Multiplateforme

L'application cible Android. Cependant, nous souhaitons tout de même implémenter une version iOS. Ne connaissant pas la technologie, nous essayerons, comme bonus du projet, de rendre l'application fonctionnelle sur cette plateforme aussi. Nous ne nous engageons pas à le réussir. Nous nous engageons uniquement à tester la technologie.
