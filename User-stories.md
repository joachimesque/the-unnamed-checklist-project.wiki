- [Noor, checklist checker](#noor)
- [Alex, checklist template maker](#alex)
- [Charlie, user & group manager](#charlie)
- [Hikari, admin](#hikari)

## Noor, checklist checker <a id="noor"></a>

Noor souhaite remplir une checklist et la partager avec ses collègues, pour contrôles et discussions.

1. [Création de compte & accès au Dashboard](#noor-1)
2. [Authentification & accès au Dashboard](#noor-2)
3. [Création d'une nouvelle Checklist à partir d'un Gabarit](#noor-3)
4. [Remplissage de la Checklist](#noor-4)
5. [Partage de la Checklist](#noor-5)
6. [Archivage de la Checklist](#noor-6)
7. [Désarchivage de la Checklist](#noor-7)
8. [Suppression de la Checklist](#noor-8)
9. [Groupe : travail dans un groupe](#noor-9)
10. [Groupe : copie d'une Checklist d'un espace vers un autre, ou duplication de Checklist](#noor-10)
11. [Utilisation de la Checklist dans un contexte d'intégration continue](#noor-11)
12. [Création de tickets (JIRA, etc.) depuis la Checklist](#noor-12)

### <a id="noor-1">1.</a> Création de compte & accès au Dashboard

#### Réception de l'email

##### A. Via le bouton "s'inscrire"

Le Serveur est public, tout le monde peut s'inscrire.

Noor voit un champ "email" et un bouton "envoyer un lien d'inscription", remplit son email, clique sur le bouton.

Noor reçoit un email qui contient un lien, Noor clique le lien.

##### B. Via une invitation simple

Le Serveur est public ou privé

Noor reçoit un email qui contient un lien, Noor clique le lien.

##### C. Via une invitation à un groupe

Le Server est public ou privé

Noor reçoit un email qui contient un lien, Noor clique le lien.

#### Inscription

La page liée dans l'email contient :

- un champ email rempli et inactif
- un champ "Nom affiché"
- un champ "Mot de passe" qui permet d'afficher ou cacher le mot de passe
- un bouton "Valider"

Noor remplit les champs et clique "Valider". Si les champs ne sont pas correctement remplis, le même formulaire s'affiche avec les messages d'erreur adaptés.

#### Dashboard

##### A. et B. inscriptions simples

Le Dashboard s'affiche, avec un message type "Bienvenue dans votre Dashboard"

##### C. Via une invitation à un groupe

Le Dashboard du groupe s'affiche, avec un message type "Bienvenue dans le Dashboard du groupe _nom du groupe_"


### <a id="noor-2">2.</a> Authentification & accès au Dashboard

Noor clique sur le bouton "Authentification"

Une page s'affiche, avec :

- un champ "Email"
- un champ "Mot de passe"
- un bouton "Valider"

Au clic, si tout est correct, Noor atteint son Dashboard personnel ou celui d'un groupe, selon le dernier Dashboard qu'elle a utilisé, ou selon ses préférences personnelles.

### <a id="noor-3">3.</a> Création d'une nouvelle Checklist à partir d'un Gabarit

Le Dashboard affiche une liste de Gabarits disponibles. Si la liste est trop grande, elle est tronquée et disponible dans une page annexe.

Noor peut cliquer sur le bouton "Informations" d'un Gabarit. Une page s'affiche avec les informations du Gabarit (nom, description longue, liste complète des critères)

Noor clique sur le bouton "Nouvelle Checklist à partir de ce Gabarit".

Une page s'affiche avec

- le nom du gabarit
- le nom de la Checklist, il s'agit d'un champ éditable. Par défaut la valeur du jour, heure et minutes, ainsi que le nom du gabarit.
- un champ Contexte, un commentaire non-obligatoire sur la Checklist
- un bouton "Partager la Checklist"
- un bouton "Archiver la Checklist"
- un bouton "Copier la checklist"
- la Checklist, prête à être remplie

### <a id="noor-4">4.</a> Remplissage de la Checklist

La Checklist se présente sous la forme d'un tableau. Chaque ligne présente :

- le numéro du critère dans le référentiel global (si existant)
- l'intitulé du critère
- un lien "Plus d'information sur ce critère"
- un nombre de boutons correspondant à la notation du critère. Dans le cas d'une notation binaire (par ex. "OK", "NOK"), les boutons sont remplacés par une case à cocher, ou un indicateur binaire (façon interrupteur on/off)
- un bouton "Commentaire & Activité"

Au clic du bouton "Plus d'information sur ce critère", une fenêtre modale apparait, avec les informations spécifique au critère (intitulé, description, tags, protocole de test…).

Au clic des boutons (ou checkbox) de notation, ce bouton prend un style "actif" pour le différentier des autres, cette interaction est enregistrée directement sur le système. Il n'y a pas besoin d'un bouton "sauvegarder" ou autre.

Au clic du bouton "Commentaire & Activité", une fenêtre modale apparait, avec un champ "Commentaire", qui peut être modifié, ainsi qu'une liste de toutes les interactions de validation qui ont eu lieu sur ce critère, et le Nom de l'utilisateur·ice qui en est l'origine.

### <a id="noor-5">5.</a> Partage de la Checklist

Le bouton "Partager la checklist" ouvre une zone qui affiche :

- l'URL de partage pour consultation seule
- l'URL de partage pour consultation + édition

La Checklist n'est accessible aux destinataires du partage que :
- si c'est une Checklist dans un groupe et la personne est authentifiée et appartient au groupe
- si c'est un lien consultation seule pour une Checklist  personnelle (la personne est authentifiée ou n'est pas authentifiée)
- si c'est un lien consultation + édition pour une Checklist personnelle et la personne est authentifiée

### <a id="noor-6">6.</a> Archivage de la Checklist

Au clic du bouton "Archiver la Checklist", le statut de la Checklist passe à "archivé", celle-ci n'est plus présente dans la liste de toutes les Checklists dans le Dashboard, mais elle n'est accessible que depuis une liste "Checklists archivées".

Dans la liste "Checklists archivées", les boutons d'action pour les Checklists archivées sont "Réactiver la Checklist" et "Supprimer la Checklist".

Une checklist archivée peut être consultée, mais pas modifiée.

À l'affichage d'une Checklist archivée, un bouton "Réactiver la Checklist" est présent, ainsi qu'un bouton "Supprimer la checklist".

### <a id="noor-7">7.</a> Désarchivage de la Checklist

Au clic du bouton "Réactiver la Checklist", la Checklist reprend son statut "actif", est à nouveau modifiable, est à nouveau listée dans le Dashboard mais n'est plus disponible dans la liste "Checklists archivées".

### <a id="noor-8">8.</a> Suppression de la Checklist

Seule une Checklist archivée peut être supprimée.  
  
Lors du clic sur le bouton "Supprimer la Checklist" (dans la liste "Checklists archivées" ou sur la page de la Checklist), un message apparait pour confirmer la suppression. Après validation, la liste de Checklists archivées s'affiche avec un message pour confirmer que la suppression s'est bien faite. 

(voir si il est pertinent d'ajouter un bouton "annuler" pour remplacer le dialogue de confirmation de suppression)

### <a id="noor-9">9.</a> Groupe : travail dans un groupe

Un groupe est un ensemble d'utilisateurs et d'utilisatrices.

Camille doit recevoir l'invitation à un groupe pour le rejoindre. L'admin du groupe peut lui en retirer l'accès. Camille peut se retirer du groupe.



Les Checklists et Gabarits contenus dans un groupe sont accessibles par tou·tes les membres du groupe.


### <a id="noor-10">10.</a> Groupe : copie d'une Checklist d'un espace à un autre, ou duplication de Checklist

Au clic du bouton "Copier la checklist", un dialogue s'affiche pour demander vers où la copier. Ce choix comprend tous les groupes auxquels appartient Noor, ainsi que son espace personnel, l'espace d'origine de la checklist est indiqué comme tel. Si l'emplacement sélectionné est l'espace d'origine de la checklist, le bouton de confirmation n'est plus "Copier" mais "Dupliquer".

Après confirmation du dialogue, la nouvelle Checklist est affichée, accompagnée d'un message de confirmation de la copie/duplication. En cas de copie dans un nouvel espace (groupe ou espace personnel), la Checklist garde le même nom. En cas de duplication dans le même espace, la Checklist a pour nom "*nom original* copie *numéro de la copie*".


### <a id="noor-11">11.</a> Utilisation de la Checklist dans un contexte d'intégration continue

L'intégration d'une Checklist à une PR est un aspect paramétrable par l'Admin. Après configuration, Noor peut s'en servir.

*Ce scénario est amené à évoluer en fonction de ce qui est possible.*

À l'ouverture d'une PR, Noor inclut dans la description de celle-ci un lien vers sa Checklist (via l'URL du navigateur ou le lien de partage).

Au sein des tests automatisés, Noor va voir apparaître un nouveau test de sa Checklist, qui va avoir trois états :

- Test concluant : tous les critères de sa Checklist ont une note de Conformité suffisante<sup>voir [Alex:7](#alex-7)</sup>. Permet de merger la PR.
- Test négatif : au moins un critère de sa Checklist a une note de Conformité négative (NOK, Non Conforme, 0/10…)<sup>voir [Alex:7](#alex-7)</sup>. Empêche tout merge de la PR.
- Test inconcluant : le lien dans la description n'a pas de Checklist correspondante, ou une autre PR utilise cette Checklist, ou la Checklist n'a pas tous ses critères notés, ou au moins un critère a eu une note de Conformité insuffisante (Indéterminé, 5/10…)<sup>voir [Alex:7](#alex-7)</sup>.

(cf. intégration à Github via https://developer.github.com/webhooks/)

### <a id="noor-12">12.</a> Création de tickets (JIRA, etc.) depuis la Checklist

La création de tickets depuis la Checklist est un aspect paramétrable par l'Admin. Après configuration, Noor peut s'en servir.

Cette fonctionnalité se présente sous la forme d'un bouton d'action, placé en face de chaque critère dans une Checklist. Ce bouton est intitulé "Ouvrir un ticket" (paramétrable dans le Gabarit ?), et inactif par défaut tant qu'aucune note n'est donnée.

Lors de la notation d'une Checklist, lorsqu'un critère n'a pas une note de Conformité totale ("OK" ou "Conforme" ou "10/10"…)<sup>voir [Alex:7](#alex-7)</sup>, le bouton d'action est rendu actif. Au clic, une nouvelle fenêtre s'ouvre, avec l'interface de l'outil de tickets (JIRA, etc.), et un ticket prérempli dans la mesure du possible (numéro du critère, intitulé de ce qui est attendu, résultats observés, etc.)

---

## Alex, checklist template maker <a id="alex"></a>

Alex souhaite créer des gabarits de checklists

1. [Création d'un gabarit "à la main"](#alex-1)
2. [Création d'un gabarit à partir d'un document existant](#alex-2)
3. [Modification d'un gabarit](#alex-3)
4. [Suppression d'un gabarit](#alex-4)
5. [Duplication d'un gabarit de son profil vers un groupe](#alex-5)
6. [Partage d'un gabarit](#alex-6)
7. [Gestion des Notations](#alex-7)

### <a id="alex-1">1.</a> Création d'un gabarit "à la main"

### <a id="alex-2">2.</a> Création d'un gabarit à partir d'un document existant

### <a id="alex-3">3.</a> Modification d'un gabarit

### <a id="alex-4">4.</a> Suppression d'un gabarit

### <a id="alex-5">5.</a> Duplication d'un gabarit de son profil vers un groupe

### <a id="alex-6">6.</a> Partage d'un gabarit

### <a id="alex-7">7.</a> Gestion des Notations

- Conformité totale
- Conformité suffisante
- Conformité insuffisante
- Conformité négative

---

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

## Hikari, admin <a id="hikari"></a>

1. Paramétrage de l'intégration continue
2. Paramétrage de l'intégration à des systèmes de tickets (JIRA, etc.)