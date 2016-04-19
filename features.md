#Fonctionnalités
Cette page décrit les fonctionnalités principales de l'application CBSDPlatform.

##Saisie d'une fiche patient
Accessible à tous les utilisateurs authentifiés.

###1. Recherche patient
Formulaire de recherche de patient. Tous les champs doivent être obligatoirement renseignés.

[[images/recherchepatient.png|alt=recherchepatient]]

Après la saisie du prénom, noms de naissance, date de naissance du patient, il y a le processus de vérification du patient côté serveur identité patient. Si le patient existe, rapatriement des informations côté application du patient. Vérification des droits de l'utilisateur sur ce patient. Si le patient existe mais l'utilisateur n'a aucun droit, alors l'utilisateur ne doit pas pouvoir lire les fiches existantes du patient.

###2. Ajouter un nouveau patient
Formulaire d'ajout de patient si le résultat de la recherche de patient ne retourne pas de patient.
Les champs supplémentaires "Nom d'usage", "Genre", "Source" doivent être renseignés.

[[images/createpatient.png|alt=createpatient]]

###3. Affichage des fiches du patient
Affiche les informations du patient et les fiches associées à ce patient en fonction du profil de l'utilisateur connecté. On pourra alors soit saisir une nouvelle fiche, soit modifier une fiche existante, soit supprimer une fiche existante (toute suppression de fiche est précédée d'une demande de confirmation):

[[images/affichepatient.png|alt=affichepatient]]

- Pour le profil Clinicien:
[[images/clinicien.png|alt=clinicien]]

- Pour le profil Généticien:
[[images/geneticien.png|alt=geneticien]]

- Pour le profil Neuropathologique:
[[images/neuropath.png|alt=neuropathologique]]

- Pour le profil Chercheur:
[[images/chercheur.png|alt=chercheur]]

###4. Créer une nouvelle fiche

Cette option n'apparaît pas avec le profil administrateur et chercheur.

Pour créer une fiche, sélectionnez dans la liste déroulante le formulaire désiré et cliquez sur le bouton "Saisir".

[[images/createFiche.png|alt=createFiche]]

Remplissez le formulaire puis cliquez sur "Enregistrer".
[[images/form.png|alt=form]]

##Liste des fiches disponibles
Accessible à tous les profils utilisateurs sauf aux profils cliniciens.

Liste les fiches disponibles. La recherche avancée permet d'appliquer un filtre sur les données (N° anonymat, Nom de l'utilisateur, Type de formulaire, Nom du formulaire, Date d'examen, Date de saisie, Ajouter une ou plusieurs questions).

Possibilité d'exporter le résultat de la recherche en format CSV ou XLS.

[[images/listefiches.png|alt=listefiches]]

##Administration
Accessible uniquement à l'administrateur.
- Gestion des utilisateurs: *Affiche la liste des utilisateurs, avec un bouton de mise à jour et de suppression. Un lien est cliquable pour créer un nouvel utilisateur et un autre lien pour faire une recherche avancée.*
- Gestion des formulaires: *Affiche la liste des formulaires, avec un bouton de mise à jour et de suppression. Un lien est cliquable pour créer un nouveau formulaire et un autre lien pour faire une recherche avancée.*
- Gestion des fiches: *Affiche la liste des fiches, avec un bouton de mise à jour et de suppression. Un lien est cliquable pour créer une nouvelle fiche et un autre lien pour faire une recherche avancée.*
- Gestion des blocs: *Affiche la liste des blocs, avec un bouton de mise à jour et de suppression. Chaque bloc contient une ou plusieurs questions. Un lien est cliquable pour créer un nouveau bloc et un autre lien pour faire une recherche avancée.*
- Gestion des droits: *Affiche la liste des profils disponibles pour chaque type de fiche, avec un bouton de mise à jour des droits d'accès. Un lien est cliquable pour faire une recherche avancée.*
- Log système: *Affiche la liste des traces des actions utilisateurs.*