- [Camille, checklist checker](#camille)
- [Alex, checklist template maker](#alex)
- [Charlie, user & group manager](#charlie)
- [Sasha, admin](#sasha)

## Camille, checklist checker <a id="camille"></a>

Camille souhaite remplir une checklist et la partager avec ses collègues, pour contrôles et discussions.

1. [Création de compte & accès au Dashboard](#camille-1)
2. [Authentification & accès au Dashboard](#camille-2)
3. [Création d'une nouvelle Checklist à partir d'un Gabarit](#camille-3)
4. [Remplissage de la Checklist](#camille-4)
5. [Partage de la Checklist](#camille-5)
6. [Archivage de la Checklist](#camille-6)
7. [Désarchivage de la Checklist](#camille-7)
8. [Suppression de la Checklist](#camille-8)
9. [Groupe : travail dans un groupe](#camille-9)
10. [Groupe : copie d'une Checklist de son profil vers un groupe](#camille-10)
11. [Groupe : copie d'une Checklist d'un groupe vers son profil](#camille-11)
12. [Utilisation de la Checklist dans un contexte d'intégration continue](#camille-12)
13. [Création de tickets (JIRA, etc.) depuis la Checklist](#camille-13)

### <a id="camille-1">1.</a> Création de compte & accès au Dashboard

#### Réception de l'email

##### A. Via le bouton "s'inscrire"

Le Serveur est public, tout le monde peut s'inscrire.

Camille voit un champ "email" et un bouton "envoyer un lien d'inscription", remplit son email, clique sur le bouton.

Camille reçoit un email qui contient un lien, Camille clique le lien.

##### B. Via une invitation simple

Le Serveur est public ou privé

Camille reçoit un email qui contient un lien, Camille clique le lien.

##### C. Via une invitation à un groupe

Le Server est public ou privé

Camille reçoit un email qui contient un lien, Camille clique le lien.

#### Inscription

La page liée dans l'email contient :

- un champ email rempli et inactif
- un champ "Nom affiché"
- un champ "Mot de passe" qui permet d'afficher ou cacher le mot de passe
- un bouton "Valider"

Camille remplit les champs et clique "Valider". Si les champs ne sont pas correctement remplis, le même formulaire s'affiche avec les messages d'erreur adaptés.

#### Dashboard

##### A. et B. inscriptions simples

Le Dashboard s'affiche, avec un message type "Bienvenue dans votre Dashboard"

##### C. Via une invitation à un groupe

Le Dashboard du groupe s'affiche, avec un message type "Bienvenue dans le Dashboard du groupe _nom du groupe_"


### <a id="camille-2">2.</a> Authentification & accès au Dashboard

Camille clique sur le bouton "Authentification"

Une page s'affiche, avec :

- un champ "Email"
- un champ "Mot de passe"
- un bouton "Valider"

Au clic, si tout est correct, Camille atteint son Dashboard personnel ou celui d'un groupe, selon le dernier Dashboard qu'elle a utilisé, ou selon ses préférences personnelles.

### <a id="camille-3">3.</a> Création d'une nouvelle Checklist à partir d'un Gabarit

Le Dashboard affiche une liste de Gabarits disponibles. Si la liste est trop grande, elle est tronquée et disponible dans une page annexe.

Camille peut cliquer sur le bouton "Informations" d'un Gabarit. Une page s'affiche avec les informations du Gabarit (nom, description longue, liste complète des critères)

Camille clique sur le bouton "Nouvelle Checklist à partir de ce Gabarit".

Une page s'affiche avec

- le nom du gabarit
- le nom de la Checklist, il s'agit d'un champ éditable. Par défaut la valeur du jour, heure et minutes, ainsi que le nom du gabarit.
- un champ Contexte, un commentaire non-obligatoire sur la Checklist
- un bouton "Partager la Checklist"
- un bouton "Archiver la Checklist"
- la Checklist, prête à être remplie

### <a id="camille-4">4.</a> Remplissage de la Checklist

La Checklist se présente sous la forme d'un tableau. Chaque ligne présente :

- le numéro du critère dans le référentiel global (si existant)
- l'intitulé du critère
- un lien "Plus d'information sur ce critère"
- un nombre de boutons correspondant à la notation du critère. Dans le cas d'une notation binaire (par ex. "OK", "NOK"), les boutons sont remplacés par une case à cocher, ou un indicateur binaire (façon interrupteur on/off)
- un bouton "Commentaire & Activité"

Au clic du bouton "Plus d'information sur ce critère", une fenêtre modale apparait, avec les informations spécifique au critère (intitulé, description, tags, protocole de test…).

Au clic des boutons (ou checkbox) de notation, ce bouton prend un style "actif" pour le différentier des autres, cette interaction est enregistrée directement sur le système. Il n'y a pas besoin d'un bouton "sauvegarder" ou autre.

Au clic du bouton "Commentaire & Activité", une fenêtre modale apparait, avec un champ "Commentaire", qui peut être modifié, ainsi qu'une liste de toutes les interactions de validation qui ont eu lieu sur ce critère, et le Nom de l'utilisateur·ice qui en est l'origine.

### <a id="camille-5">5.</a> Partage de la Checklist

Une Checklist peut être publique ou privée.

### <a id="camille-6">6.</a> Archivage de la Checklist
### <a id="camille-7">7.</a> Désarchivage de la Checklist
### <a id="camille-8">8.</a> Suppression de la Checklist
### <a id="camille-9">9.</a> Groupe : travail dans un groupe
### <a id="camille-10">10.</a> Groupe : copie d'une Checklist de son profil vers un groupe
### <a id="camille-11">11.</a> Groupe : copie d'une Checklist d'un groupe vers son profil
### <a id="camille-12">12.</a> Utilisation de la Checklist dans un contexte d'intégration continue

(cf. intégration à Github via https://developer.github.com/webhooks/)

### <a id="camille-13">13.</a> Création de tickets (JIRA, etc.) depuis la Checklist

## Alex, checklist template maker <a id="alex"></a>

Alex souhaite créer des gabarits de checklists

1. [Création d'un gabarit "à la main"](#alex-1)
2. [Création d'un gabarit à partir d'un document existant](#alex-2)
3. [Modification d'un gabarit](#alex-3)
4. [Suppression d'un gabarit](#alex-4)
5. [Duplication d'un gabarit de son profil vers un groupe](#alex-5)
6. [Duplication d'un gabarit d'un groupe vers son profil](#alex-6)
7. [Partage d'un gabarit](#alex-7)

### <a id="alex-1">1.</a> Création d'un gabarit "à la main"

### <a id="alex-2">2.</a> Création d'un gabarit à partir d'un document existant

### <a id="alex-3">3.</a> Modification d'un gabarit

### <a id="alex-4">4.</a> Suppression d'un gabarit

### <a id="alex-5">5.</a> Duplication d'un gabarit de son profil vers un groupe

### <a id="alex-6">6.</a> Duplication d'un gabarit d'un groupe vers son profil

### <a id="alex-7">7.</a> Partage d'un gabarit



## Charlie, user & group manager <a id="charlie"></a>

Charlie souhaite ajouter et retirer des utilisateur·ices de son équipe, et leur donner des droits

1. [Création d'un groupe](#charlie-1)
2. [Ajout d'une personne utilisant déjà l'outil](#charlie-2)
3. [Ajout d'une personne non inscrite](#charlie-3)
4. [Retrait d'une personne d'un groupe](#charlie-4)
5. [Gestion des droits des personnes dans un groupe](#charlie-5)

### <a id="charlie-1">1.</a> Création d'un groupe

### <a id="charlie-2">2.</a> Ajout d'une personne utilisant déjà l'outil

### <a id="charlie-3">3.</a> Ajout d'une personne non inscrite

### <a id="charlie-4">4.</a> Retrait d'une personne d'un groupe

### <a id="charlie-5">5.</a> Gestion des droits des personnes dans un groupe

## Sasha, admin <a id="sasha"></a>

1. Paramétrage de l'intégration continue
2. Paramétrage de l'intégration à des systèmes de tickets (JIRA, etc.)