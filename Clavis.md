Clavis est le service de Single-Sign-On (SSO) qu'utilisent les différents intervenants (opérateurs et instructeurs) pour se connecter.

Une demande de connexion via Clavis ouvre une nouvelle page. Au final l'application reçoit de Clavis en réponse :

- le nom de l’agent
- le nom du service dans lequel il travaille (sans lettres accentuées)
- un `service_id`

Pour récupérer le nom du service avec les lettres accentuées, on fait correspondre le `service_id` renvoyé par Clavis avec un intervenant préalablement créé en base de notre côté.

## Notes

- Les comptes Clavis ne sont pas les mêmes en préprod et en production.