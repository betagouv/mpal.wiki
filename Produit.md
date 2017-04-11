Le service « Les aides de l’Anah » simplifie les demandes d'aides à la rénovation de logement.

Cette page récapitule les différents aspects du produit : fonctionnement, vocabulaire employé, etc.

## Sommaire

- [Vocabulaire employé](#Vocabulaire-métier-employé)
- [Vue d'ensemble du processus](#vue-densemble-du-processus)
- [Étapes du dépôt de demande de subventions](#Étapes-du-dépôt-de-demande-de-subventions)

## Vocabulaire métier employé

- **Agent** : une personne physique se connectant au service via [[Clavis]], en tant que représentante d'un intervenant.
- **Clavis** : le service d'authentification unique utilisé par les intervenants institutionnels sur la plateforme (opérateurs, instructeurs, PRIS). _[[Plus d’informations|Clavis]]_
- **Demandeur** : le particulier à l'origine d'une demande d'aide à la rénovation. Par exemple, « je voudrais remplacer ma chaudière par un modèle plus performant énergétiquement ».
- **Instructeur** : un service de l'administration territoriale, qui va vérifier l'état de validité du dossier et instruire la demande de subventions.
- **Intervenant** : une personne morale représentant un service intervenant sur le dossier : opérateur, service instructeur, ou PRIS.
- **Opérateur** : une entreprise de rénovation qui va aider un demandeur à construire son projet.
- **PRIS** : Point Rénovation Info-Service ; une structure qui conseille un demandeur sur les travaux à effectuer et les opérateurs à contacter. Il y a généralement un PRIS par département.

## Vue d'ensemble du processus

[[images/processus-dossier.png]]

## Étapes du dépôt de demande de subventions

### Renseignement avant demande

Le demandeur se rend sur « Les aides de l’Anah ». Il se connecte en renseignant son numéro fiscal et la référence de son dernier avis d'imposition.

Le demandeur doit ensuite renseigner les informations concernant son **projet**. C'est à dire successivement :

- Ses informations personnelles (pré-remplies à l'aide de l'[API Particuliers](https://particulier.api.gouv.fr/)),
- Les informations des occupants du lieu,
- L'objet de sa demande de travaux.

Le demandeur va ensuite être mis en contact avec un **PRIS** (Point Rénovation Info-Service), une structure qui existe dans chaque département.

### Mise en contact avec un opérateur

Il existe plusieurs opérateurs par département. Ils peuvent être choisis :

- soit par le demandeur, qui va contacter de lui-même un opérateur ;
- soit par le PRIS, qui va recommander un opérateur au demandeur.

Dans le cas d'un opérateur choisi directement par le demandeur, la discussion va pouvoir s'établir. Dans le cas d'un PRIS, le demandeur reçoit plus tard une notification avec la liste des opérateurs recommandés par le PRIS. Il peut alors choisir d'entrer en contact avec un de ces opérateurs recommandés.

### Montage du dossier avec l'opérateur avant la demande

Une fois invité sur le projet, l'opérateur est libre de contacter le demandeur par le moyen de son choix : messagerie intégrée au site, téléphone, etc.

Si l'opérateur n'est pas adéquat pour le projet, le demandeur peut choisir de contacter un autre opérateur, ou de demander des recommandations à un PRIS. 

Une fois que le demandeur est satisfait du contact avec l'opérateur, il choisit **s'engager** avec cet opérateur. À ce stade l'opérateur le suivra tout au long de son projet de rénovation, et il ne sera plus possible d'en changer simplement.

L'opérateur construit une proposition de projet. Une fois enregistrée, il propose cette proposition au demandeur.

Le demandeur peut accepter la proposition – ou contacter l'opérateur pour demander des changements. S'il accepte la proposition, son dossier est transmis aux service instructeur.

### Instruction

Une fois le dossier transmis aux service instructeur, le demandeur reçoit un email pour accuser réception.un **instructeur** employé par une collectivité territoriale va examiner le dossier, et vérifier qu'il est bien complet. À ce stade le dossier est figé : aucun des éléments du dossier ne peut plus être modifié sur le service.

### Transmission dans OPAL

Une fois que l'instructeur approuve le projet, il le transmet à **Opal**, la plateforme de l'Anah pour l'examen des dossiers. Cette transmission se fait via l'API d'Opal, qui reçoit en une seule fois toutes les informations du dossier.

### La suite

Le reste de l'instruction de la demande de subvention se fait en dehors de la plateforme. Le demandeur est contacté ultérieurement pour l'informer de l'acceptation ou du rejet de sa demande.
