#Règles de gestion sur les Arguments de la ligne de Commande.

## Pour les arguments optionnels
* Si on ne saisie aucun paramêtre optionnel
     > -> Ex: --g --ar --t etc ...
     La playlist sera généré avec des morceaux de musique de tout les genres, selectionnés aléatoirement.

* Si on saisie un paramêtre optionnel mais sans la quantité ou le genre de l'argument voulue
    > -> Ex: --g Rock --g 34
     La playlist ne sera pas généré et un message d'erreur sera affiché à l'utilisateur.

* Si on saisie un paramétre optionnel avec une quantité et un argument qui n'existe pas dans la base
   > -> Ex: --g Rack 34
    La playlist ne sera pas généré et un message d'erreur sera affiché à l'utilisateur.

## Pour la durée de la playlist
Si la durée de la playlist est supérieur à l'ensemble des quantités des arguments optionnels
    > -> Ex: Durée Playlist = 450 et --g Rock 80 --g Rap 80 (=160)
     On remet le tout en base 100 en gardant la proportion des arguments voulus.

Si la durée de la playlist estinférieur à l'ensemble des quantités des arguments optionnels
   > -> Ex: Durée Playlist = 100 et --g Rock 20 --g Rap 10 (=30)
    On remet le tout en base 100 en gardant la proportion des arguments voulus.

