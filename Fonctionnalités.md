# Ecran principal : saisie des temps par jour

## Saisie des heures

Ticket lié : #1.

L'écran principal permet:

* de choisir une date
* de choisir pour chacun des 4 jalons Arrivée, Début de la pause de midi, Fin de la pause de midi, Départ d'enregistrer l'heure à la minute près
* d'enregistrer les jalons pour la date choisie dans le stockage local.

Lorsque des données ont déjà été enregistrées pour la date choisie, elles sont rechargées et affichées. Il est alors possible de les modifier.

Une notification éphémère permet à l'utilisateur de savoir lorsque ses données ont été enregistrées avec succès.

La date est affichée au format dd/MM/yyyy, et les heures au format hh:mm.

Lors des différentes étapes de saisie et d'enregistrement, si certaines des heures saisies ne sont pas cohérentes (par exemple si la date de retour de la pause de midi est ultérieure à la date de Début de cette même pause), un message d'erreur est affiché et les dates posant problème sont mises en évidence.

Lors de la saisie des différents jalons, des heures par défaut sont proposées pour initialiser les composants de choix de l'heure : 

* Arrivée : 9h00
* Début de la pause de midi : 12h00
* Fin de la pause de midi : 13h00
* Départ : 18h00

## Calcul du temps de travail

Tickets liés : #2 et #5.

On trouve également sur cet écran le total d'heures de travail de la journée. 

Le calcul ne s'effectue pas si les jalons saisis ne sont pas cohérents, ou s'il n'y a pas suffisamment d'informations saisies (jalons manquants).

Les règles de calcul du total sont les suivantes (appliquées dans cet ordre) :

1. si les 4 jalons sont saisis : `Total = (heure de Début de pause de midi - heure d'Arrivée) + (heure de Départ - heure de Fin de pause de midi)`

2. ou si seules les heures d'Arrivée et Départ sont saisies : `Total = heure de Départ - heure d'Arrivée - 1 heure`

3. ou si seules les heures d'Arrivée et de Début de pause de midi sont saisies : `Total = heure de Début de pause de midi - heure d'Arrivée`

4. ou si les heures d'Arrivée, de Début de pause de midi, un jalon de l'après-midi sont saisies et qu'on ne manipule *pas* le jour courant : `Total = heure de Début de pause de midi - heure d'Arrivée` (le jalon de l'après-midi est ignoré)

5. ou si on est en train de manipuler le jour courant, que l'heure d'Arrivée est saisie et que l'heure courante est inférieure à 13h : `Total = heure courante - heure d'Arrivée`

6. ou si on est en train de manipuler le jour courant, que l'heure d'Arrivée est saisie et que l'heure courante est supérieure ou égale à 13h : `Total = heure courant - heure d'Arrivée - 1 heure`

7. ou si on est en train de manipuler le jour courant, que seule l'heure de départ est manquante et que l'heure courante est supérieure à l'heure de Fin de pause de midi : `Total = (heure de Début de pause de midi - heure d'Arrivée) + (heure courante - heure de Fin de pause de midi)`

Le temps de 1 heure retranché dans les règles 2 et 4 correspond à la durée standard de la pause repas.

Dans tous les autres cas, le calcul sera impossible, on affichera alors un total de 0h et 0 minutes.

Le total est affiché au même format que les autres heures de l'écran : hh:mm.

## Calcul du temps de travail de la semaine en cours

L'écran principal affiche également le temps travaillé depuis le lundi précédent, incluant le temps de travail du jour courant si celui-ci peut être calculé. 

Si le jour courant est un lundi, le temps travaillé depuis le début de la semaine est égal du temps de travail du jour courant.

Si le temps de travail d'un ou plusieurs jours précédents n'a pas pu être calculé à cause de valeurs de jalons incohérentes, alors le temps de travail de la semaine affiché correspond au temps du jour courant.