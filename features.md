#Fonctionnalités
Cette page décrit les fonctionnalités principales de l'application CBSDPlatform.

##Saisie d'une fiche patient
Accessible à tous les utilisateurs authentifiés.

###1. Recherche patient
Formulaire de recherche de patient. Tous les champs doivent être obligatoirement renseignés.


###2. Ajouter un nouveau patient
Formulaire d'ajout de patient si le résultat de la recherche de patient ne retourne pas de patient.
Les champs supplémentaires "Nom d'usage", "Genre", "Source" doivent être renseignés.

###3. Affichage des fiches du patient
Après la saisie du prénom, noms de naissance, date de naissance du patient, il y a le processus de vérification du patient côté serveur identité patient. Si le patient existe, rapatriement des informations côté application du patient. Vérification des droits de l'utilisateur sur ce patient. Si le patient existe mais l'utilisateur n'a aucun droit, alors l'utilisateur ne doit pas pouvoir lire les fiches existantes du patient.

##Liste des fiches disponibles
Accessible à tous les profils utilisateurs sauf aux profils cliniciens.

Liste les fiches disponibles. La recherche avancée permet d'appliquer un filtre sur les données (N° anonymat, Nom de l'utilisateur, Type de formulaire, Nom du formulaire, Date d'examen, Date de saisie, Ajouter une ou plusieurs questions).

Possibilité d'exporter le résultat de la recherche en format CSV ou XLS.

##Administration
Accessible uniquement à l'administrateur.