Règles de gestion sur les Arguments de la ligne de Commande.

Si on ne saisie aucun paramêtre optionnel
     -> Ex: --g --ar --t etc ...
     La playlist sera généré avec des morceaux de musique de tout les genres, selectionnés aléatoirement.

Si on saisie un paramêtre optionnel mais sans la quantité ou le genre de l'argument voulue
    -> Ex: --g Rock --g 34
     La playlist ne sera pas généré et un message d'erreur sera affiché à l'utilisateur.

Si on saisie un paramétre optionnel avec une quantité et un argument qui n'existe pas dans la base
   -> Ex: --g Rack 34
    La playlist ne sera pas généré et un message d'erreur sera affiché à l'utilisateur.

