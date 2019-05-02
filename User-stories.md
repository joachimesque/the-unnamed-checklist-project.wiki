Pour bien identifier et décomposer les besoins, j’ai identifié trois personnes différentes qui chacunes porteront un nom, et un profil type. Ces profils pourront être cumulés par une personne, et ne doivent pas être cloisonnés—la personne qui crée les templates de checklist pourra être amenée à remplir celles-ci, et/ou administrer les groupes, etc.

- [Noor, checklist checker](#noor)
- [Alex, template maker](#alex)
- [Charlie, user & group manager](#charlie)

## Noor, checklist checker <a id="noor"></a>

Noor souhaite remplir une checklist et la partager avec ses collègues, pour contrôles et discussions.

1. [Création de compte & accès au Dashboard](#noor-1)
2. [Authentification & accès au Dashboard](#noor-2)
3. [Création d’une nouvelle Checklist à partir d’un Gabarit](#noor-3)
4. [Remplissage de la Checklist](#noor-4)
5. [Partage de la Checklist](#noor-5)
6. [Archivage de la Checklist](#noor-6)
7. [Désarchivage de la Checklist](#noor-7)
8. [Suppression de la Checklist](#noor-8)
9. [Groupe : travail dans un groupe](#noor-9)
10. [Groupe : copie d’une Checklist d’un espace vers un autre, ou duplication de Checklist](#noor-10)
11. [Utilisation de la Checklist dans un contexte d’intégration continue](#noor-11)
12. [Création de tickets (JIRA, etc.) depuis la Checklist](#noor-12)

### <a id="noor-1">1.</a> Création de compte & accès au Dashboard

#### Réception de l’email

##### A. Via le bouton "s’inscrire"

Le Serveur est public, tout le monde peut s’inscrire.

Noor voit un champ "email" et un bouton "envoyer un lien d’inscription", remplit son email, clique sur le bouton.

Noor reçoit un email qui contient un lien, Noor clique le lien.

##### B. Via une invitation simple

Le Serveur est public ou privé

Noor reçoit un email qui contient un lien, Noor clique le lien.

##### C. Via une invitation à un groupe

Le Server est public ou privé

Noor reçoit un email qui contient un lien, Noor clique le lien.

#### Inscription

La page liée dans l’email contient :

- un champ email rempli et inactif
- un champ "Nom affiché"
- un champ "Mot de passe" qui permet d’afficher ou cacher le mot de passe
- un bouton "Valider"

Noor remplit les champs et clique "Valider". Si les champs ne sont pas correctement remplis, le même formulaire s’affiche avec les messages d’erreur adaptés.

#### Dashboard

##### A. et B. inscriptions simples

Le Dashboard s’affiche, avec un message type "Bienvenue dans votre Dashboard"

##### C. Via une invitation à un groupe

Le Dashboard du groupe s’affiche, avec un message type "Bienvenue dans le Dashboard du groupe _nom du groupe_"


### <a id="noor-2">2.</a> Authentification & accès au Dashboard

Noor clique sur le bouton "Authentification"

Une page s’affiche, avec :

- un champ "Email"
- un champ "Mot de passe"
- un bouton "Valider"

Au clic, si tout est correct, Noor atteint son Dashboard personnel ou celui d’un groupe, selon le dernier Dashboard qu’elle a utilisé, ou selon ses préférences personnelles.

### <a id="noor-3">3.</a> Création d’une nouvelle Checklist à partir d’un Gabarit

Le Dashboard affiche une liste de Gabarits disponibles. Si la liste est trop grande, elle est tronquée et disponible dans une page annexe.

Noor peut cliquer sur le bouton "Informations" d’un Gabarit. Une page s’affiche avec les informations du Gabarit (nom, description longue, liste complète des critères)

Noor clique sur le bouton "Nouvelle Checklist à partir de ce Gabarit".

Une page s’affiche avec

- le nom du gabarit
- le nom de la Checklist, il s’agit d’un champ éditable. Par défaut la valeur du jour, heure et minutes, ainsi que le nom du gabarit.
- un champ Contexte, un commentaire non-obligatoire sur la Checklist
- un bouton "Partager la Checklist"
- un bouton "Archiver la Checklist"
- un bouton "Copier la checklist"
- la Checklist, prête à être remplie

### <a id="noor-4">4.</a> Remplissage de la Checklist

La Checklist se présente sous la forme d’un tableau. Chaque ligne présente :

- le numéro du critère dans le référentiel global (si existant)
- l’intitulé du critère
- un lien "Plus d’information sur ce critère"
- un nombre de boutons correspondant à la notation du critère. Dans le cas d’une notation binaire (par ex. "OK", "NOK"), les boutons sont remplacés par une case à cocher, ou un indicateur binaire (façon interrupteur on/off)
- un bouton "Commentaire & Activité"

Au clic du bouton "Plus d’information sur ce critère", une fenêtre modale apparait, avec les informations spécifique au critère (intitulé, description, tags, protocole de test…).

Au clic des boutons (ou checkbox) de notation, ce bouton prend un style "actif" pour le différentier des autres, cette interaction est enregistrée directement sur le système. Il n’y a pas besoin d’un bouton "sauvegarder" ou autre.

Au clic du bouton "Commentaire & Activité", une fenêtre modale apparait, avec un champ "Commentaire", qui peut être modifié, ainsi qu’une liste de toutes les interactions de validation qui ont eu lieu sur ce critère, et le Nom de l’utilisateur·ice qui en est l’origine.

### <a id="noor-5">5.</a> Partage de la Checklist

Le bouton "Partager la checklist" ouvre une zone qui affiche :

- l’URL de partage pour consultation seule
- l’URL de partage pour consultation + édition

La Checklist n’est accessible aux destinataires du partage que :
- si c’est une Checklist dans un groupe et la personne est authentifiée et appartient au groupe
- si c’est un lien consultation seule pour une Checklist  personnelle (la personne est authentifiée ou n’est pas authentifiée)
- si c’est un lien consultation + édition pour une Checklist personnelle et la personne est authentifiée

### <a id="noor-6">6.</a> Archivage de la Checklist

Au clic du bouton "Archiver la Checklist", le statut de la Checklist passe à "archivé", celle-ci n’est plus présente dans la liste de toutes les Checklists dans le Dashboard, mais elle n’est accessible que depuis une liste "Checklists archivées".

Dans la liste "Checklists archivées", les boutons d’action pour les Checklists archivées sont "Réactiver la Checklist" et "Supprimer la Checklist".

Une checklist archivée peut être consultée, mais pas modifiée.

À l’affichage d’une Checklist archivée, un bouton "Réactiver la Checklist" est présent, ainsi qu’un bouton "Supprimer la checklist".

### <a id="noor-7">7.</a> Désarchivage de la Checklist

Au clic du bouton "Réactiver la Checklist", la Checklist reprend son statut "actif", est à nouveau modifiable, est à nouveau listée dans le Dashboard mais n’est plus disponible dans la liste "Checklists archivées".

### <a id="noor-8">8.</a> Suppression de la Checklist

Seule une Checklist archivée peut être supprimée.  
  
Lors du clic sur le bouton "Supprimer la Checklist" (dans la liste "Checklists archivées" ou sur la page de la Checklist), un message apparait pour confirmer la suppression. Après validation, la liste de Checklists archivées s’affiche avec un message pour confirmer que la suppression s’est bien faite. 

(voir si il est pertinent d’ajouter un bouton "annuler" pour remplacer le dialogue de confirmation de suppression)

### <a id="noor-9">9.</a> Groupe : travail dans un groupe

Un groupe est un ensemble d’utilisateurs et d’utilisatrices.

Noor doit recevoir l’invitation à un groupe pour le rejoindre. L’admin du groupe peut lui en retirer l’accès. Noor peut se retirer du groupe.



Les Checklists et Gabarits contenus dans un groupe sont accessibles par tou·tes les membres du groupe.


### <a id="noor-10">10.</a> Groupe : copie d’une Checklist d’un espace à un autre, ou duplication de Checklist

Au clic du bouton "Copier la checklist", un dialogue s’affiche pour demander vers où la copier. Ce choix comprend tous les groupes auxquels appartient Noor, ainsi que son espace personnel, l’espace d’origine de la checklist est indiqué comme tel. Si l’emplacement sélectionné est l’espace d’origine de la checklist, le bouton de confirmation n’est plus "Copier" mais "Dupliquer".

Après confirmation du dialogue, la nouvelle Checklist est affichée, accompagnée d’un message de confirmation de la copie/duplication. En cas de copie dans un nouvel espace (groupe ou espace personnel), la Checklist garde le même nom. En cas de duplication dans le même espace, la Checklist a pour nom "*nom original* copie *numéro de la copie*".


### <a id="noor-11">11.</a> Utilisation de la Checklist dans un contexte d’intégration continue

L’intégration d’une Checklist à une PR est un aspect paramétrable par l’Admin. Après configuration, Noor peut s’en servir.

*Ce scénario est amené à évoluer en fonction de ce qui est possible.*

À l’ouverture d’une PR, Noor inclut dans la description de celle-ci un lien vers sa Checklist (via l’URL du navigateur ou le lien de partage).

Au sein des tests automatisés, Noor va voir apparaître un nouveau test de sa Checklist, qui va avoir trois états :

- Test concluant : tous les critères de sa Checklist ont une note de Conformité suffisante<sup>voir [Alex:7](#alex-7)</sup>. Permet de merger la PR.
- Test négatif : au moins un critère de sa Checklist a une note de Conformité nulle (NOK, Non Conforme, 0/10…)<sup>voir [Alex:7](#alex-7)</sup>. Empêche tout merge de la PR.
- Test inconcluant : le lien dans la description n’a pas de Checklist correspondante, ou une autre PR utilise cette Checklist, ou la Checklist n’a pas tous ses critères notés, ou au moins un critère a eu une note de Conformité insuffisante (Indéterminé, 5/10…)<sup>voir [Alex:7](#alex-7)</sup>.

(cf. intégration à Github via https://developer.github.com/webhooks/)

### <a id="noor-12">12.</a> Création de tickets (JIRA, etc.) depuis la Checklist

La création de tickets depuis la Checklist est un aspect paramétrable par l’Admin. Après configuration, Noor peut s’en servir.

Cette fonctionnalité se présente sous la forme d’un bouton d’action, placé en face de chaque critère dans une Checklist. Ce bouton est intitulé "Ouvrir un ticket" (paramétrable dans le Gabarit ?), et inactif par défaut tant qu’aucune note n’est donnée.

Lors de la notation d’une Checklist, lorsqu’un critère n’a pas une note de Conformité totale ("OK" ou "Conforme" ou "10/10"…)<sup>voir [Alex:7](#alex-7)</sup>, le bouton d’action est rendu actif. Au clic, une nouvelle fenêtre s’ouvre, avec l’interface de l’outil de tickets (JIRA, etc.), et un ticket prérempli dans la mesure du possible (numéro du critère, intitulé de ce qui est attendu, résultats observés, etc.)

---

## Alex, template maker <a id="alex"></a>

Alex souhaite créer des Gabarits de Checklists.

Le Dashboard affiche une liste des Gabarits disponibles. En plus du bouton "Créer une Checklist" sur chaque Gabarit, Alex voit un bouton "Modifier le Gabarit", "Copier le Gabarit" et "Supprimer le Gabarit". Alex voit aussi deux boutons : "Ajouter un Gabarit" et "Ajouter un Référentiel".

1. [Création d’un gabarit "à la main"](#alex-1)
2. [Création d’un gabarit à partir d’un document existant](#alex-2)
3. [Modification d’un gabarit](#alex-3)
4. [Suppression d’un gabarit](#alex-4)
5. [Copie / Duplication d’un gabarit](#alex-5)
6. [Partage d’un gabarit](#alex-6)
7. [Gestion des Notations](#alex-7)
8. [Gestion des Schémas](#alex-8)

### <a id="alex-1">1.</a> Création d’un gabarit "à la main"

La page de création d’un gabarit "à la main" est accédée en cliquant sur le bouton "Ajouter un Gabarit", et elle présente :

- un champ "Nom du Gabarit"
- un champ "Description"
- un bouton "Éditer le Schéma"<sup>voir [Alex:8](#alex-8)</sup>
- un bouton "Éditer les Notations"<sup>voir [Alex:7](#alex-7)</sup>

Une liste de critères qui présente
- le numéro/ID du critère
- le nom du critère
- un bouton "Modifier le Critère"
- un bouton "Dupliquer le Critère"
- un bouton "Supprimer le Critère"
En l’absence de critères, cette liste est vide.

Sous la liste il y a un bouton "Nouveau critère". Au clic de ce bouton, on voit apparaitre un dialogue qui liste :

- un champ numéro/ID du critère
- un champ nom du critère
- un champ description du critère
- tous les autres champs décrits dans le Schéma<sup>voir [Alex:8](#alex-8)</sup>
- un bouton Annuler (fermeture du dialogue sans ajout de nouveau critère)
- un bouton Valider (enregistrement et ajout du nouvel critère, et fermeture du dialogue)

Le même dialogue apparait au clic du bouton "Modifier le critère" (avec les champs remplis par les valeurs existantes).

Au clic du bouton "Dupliquer le critère", le même dialogue apparait. Le titre du nouveau critère est "Copie de *nom du critère d’origine*". Si l’ID est numérique, il est augmenté d’1 (ou plus proche valeur possible). Le reste est identique aux valeurs du Critère d’origine.

Au clic du bouton "Supprimer le critère", un dialogue de confirmation apparait.

### <a id="alex-2">2.</a> Création d’un gabarit à partir d’un document existant

Alex souhaite utiliser un Référentiel (ensemble de critères) au format CSV (Voir compatibilité XLSX/ODS en évolution), pour pouvoir générer ses gabarits.

La page de "Ajout d’un Référentiel" est accédée en cliquant sur le bouton "Ajouter un Référentiel", et elle affiche :

- un champ "Nom du Référentiel"
- un champ "Uploader le Référentiel"

(Story potentiellement compliquée, avec gestion de référentiel qui pourra être à l’origine de plusieurs Gabarits, selon une tri par colonne Catégorie ou par tag dans colonne Tags spécifique)

### <a id="alex-3">3.</a> Modification d’un gabarit

Au clic du bouton "Modifier le Gabarit", Alex peut ajouter/modifier/dupliquer/supprimer des critères<sup>voir [Alex:2](#alex-2)</sup>, modifier les champs annexes (Nom, Description, Schéma<sup>voir [Alex:8](#alex-8)</sup>, Notation<sup>voir [Alex:7](#alex-7)</sup>).

### <a id="alex-4">4.</a> Suppression d’un gabarit

Lors du clic sur le bouton "Supprimer le Gabarit" (dans la liste des Gabarits ou sur la page du Gabarit), un message apparait pour confirmer la suppression. Après validation, la liste de Gabarits s’affiche avec un message pour confirmer que la suppression s’est bien faite. 

(voir si il est pertinent d’ajouter un bouton "annuler" pour remplacer le dialogue de confirmation de suppression)

### <a id="alex-5">5.</a> Copie / Duplication d’un gabarit

Au clic du bouton "Copier le Gabarit", un dialogue s’affiche pour demander vers où le copier. Ce choix comprend tous les groupes auxquels appartient Alex, ainsi que son espace personnel, l’espace d’origine du Gabarit est indiqué comme tel. Si l’emplacement sélectionné est l’espace d’origine du Gabarit, le bouton de confirmation n’est plus "Copier" mais "Dupliquer".

Après confirmation du dialogue, le nouveau Gabarit est affiché, accompagné d’un message de confirmation de la copie/duplication. En cas de copie dans un nouvel espace (groupe ou espace personnel), le Gabarit garde le même nom. En cas de duplication dans le même espace, le Gabarit a pour nom "*nom original* copie *numéro de la copie*".

### <a id="alex-6">6.</a> Partage d’un gabarit

Idem [Noor:5](#noor-5)

### <a id="alex-7">7.</a> Gestion des Notations

Chaque Gabarit peut avoir une notation spécifique. Selon le besoin (du Référentiel originel ou des Checklists finales), Alex peut paramétrer la notation.

Le service propose plusieurs Notations par défaut. Les notations  peuvent être Créées /t Dupliquées / Supprimées (si pas par défaut) / Modifiées (si pas par défaut).

#### Exemples de Notations :

- binaire : **OK** / **NOK** (*pass* / *fail*)
- **C** / **NC** / **NA** / **NT** / **I** (Conforme / Non Conforme / Non Applicable / Non Testé / Indéterminé)
- notation numérique sur 5…

#### Chaque "Note" (OK, NA, 0/5…) doit avoir :

- une dénomination abrégée (ou symbole / emoji)
- une dénomination longue
- une couleur
- un indice de seuil (conformité nulle / totale / non renseignée / suffisante)

#### Indice de seuil

L’indice de seuil permet d’indiquer le statut de la Note par rapport au reste de la Notation, une seule Note peut avoir l’indice *conformité nulle* ou *conformité totale*, le reste des Notes peuvent ne pas avoir d’indice. L’indice de seuil *conformité suffisante* donne la possibilité de permettre qu’un Critère qui n’a pas une note *conformité totale* ne rende pas une Checklist *non conforme*.

Un Critère qui reçoit une Note ayant un indice *conformité nulle* va rendre le statut de la Checklist *non conforme*.

Un Critère qui reçoit une Note ayant un indice *conformité suffisante* ne rendra pas le statut de la Checklist *non conforme*. C’est à appliquer par exemple à la Note "Non Applicable" — la vérification n’indique pas de réussite, mais pas de non-conformité.

### <a id="alex-8">8.</a> Gestion des Schémas

Pour la notation d’une Checklist, la personne qui note (Noor) peut avoir besoin de champs spécifiques qui vont l’aider. Par exemple, un champ *Test* pour décrire le processus de test, un champ *Screenshot* pour avoir un aperçu graphique…

Alex peut ajouter ou supprimer ces champs en fonction du besoin. Cet ensemble de champs est un Schéma. Un Schéma s’applique à un Gabarit, plusieurs Gabarits peuvent se baser sur le même Schéma.

Le service propose plusieurs Schémas par défaut, les Schémas peuvent être Créés / Dupliqués / Supprimés (si pas par défaut) / Modifiés (si pas par défaut).

#### Création ou Modification d’un Schéma

La liste des Champs se présente sous forme de colonne, chaque ligne affiche

- le nom du Champ
- le type de Champ
- un bouton "Modifier ce Champ"
- un bouton "Supprimer ce Champ"
- une poignée de réorganisation du Champ

Sous cette liste est affiché un bouton "Ajouter un champ". Au clic de ce bouton, un dialogue apparait, avec un choix de type de champ et un choix de nom de champ.

Les types de champs disponibles sont :

- texte long
- texte court
- fichier joint

(voir si on ajoute des champs plus précis)

---

## Charlie, user & group manager <a id="charlie"></a>

Charlie souhaite ajouter et retirer des utilisateur·ices de son équipe, et leur donner des droits

1. [Création d’un groupe](#charlie-1)
2. [Ajout d’une personne utilisant déjà l’outil](#charlie-2)
3. [Ajout d’une personne non inscrite](#charlie-3)
4. [Retrait d’une personne d’un groupe](#charlie-4)
5. [Gestion des droits des personnes dans un groupe](#charlie-5)
6. [Paramétrage de l’intégration continue](#charlie-6)
7. [Paramétrage de l’intégration à des systèmes de tickets (JIRA, etc.)](#charlie-7)

### <a id="charlie-1">1.</a> Création d’un groupe

Charlie clique sur "Créer un groupe" dans sa liste d’espaces.

Un écran apparait avec les champs :

- Nom du groupe
- Description
- Public / Privé

Après validation, la page suivante affiche la possibilité d’inviter des membres.

Suite à ça, le Dashboard du groupe s’affiche, avec l’option de créer des nouveaux gabarits, etc.

### <a id="charlie-2">2.</a> Ajout d’une personne utilisant déjà l’outil

### <a id="charlie-3">3.</a> Ajout d’une personne non inscrite

### <a id="charlie-4">4.</a> Retrait d’une personne d’un groupe

### <a id="charlie-5">5.</a> Gestion des droits des personnes dans un groupe

Dans un groupe, chaque membre peut être :

- admin (tous les droits)
- gabarit maker (peut créer / éditer / supprimer des Gabarits et ses propres Checklists et contribuer aux checklists du groupe)
- checklist checker (peut créer / éditer / supprimer ses propres Checklists et contribuer aux checklists du groupe)

### <a id="charlie-6">6.</a> Paramétrage de l’intégration continue

(à voir)

### <a id="charlie-7">7.</a> Paramétrage de l’intégration à des systèmes de tickets

(à voir)