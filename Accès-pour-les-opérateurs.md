Vous êtes opérateur et vous participez à la phase d'essais "à blanc" de la plateforme numérique ANAH: cette page recense les informations principales, n'hésitez pas à nous contacter pour toute information complémentaire.

## Accès à la plateforme

- http://anah-demo.beta.gouv.fr/

* les identifiants suivants sont disponibles pour simuler des demandeurs (couples numéro fiscal/référence d'avis):
  * 88/1588 département 88
  * 95/1595 département 95
  * 25/1525 département 25


* le bouton "Reset" réinitialise la base: tous les projets des demandeurs sont supprimés; les liens que vous avez reçus par mail ne sont plus valides et occasionneront des erreurs "Vous n'avez pas accès à cette page"
* vous serez plusieurs à avoir accès à cette instance de démo: potentiellement les données que vous saisissez peuvent disparaître à tout moment, ne prolongez pas vos sessions de test :)

## Interfaces (API)

### Interface "Plan de travaux"

- http://anah-demo.beta.gouv.fr/api/v1/projets/{id}/plan_travaux
- Un jeton d'autorisation doit être fourni via le header "Authorization"
  - en démo sa valeur doit être: "Token token=test"
- Le plan de travaux doit être fourni au format JSON dans le corps de la requête
- Le Content-Type doit être "application/json"
- La structure à fournir est un tableau contenant des entrées de type "prestation"
- Les champs suivants sont pris en compte pour la structure "prestation":
 - libelle
 - montant
 - entreprise
 - scenario (un parmi "souhaite", "preconise", "retenu")

Exemple de requête curl : 

```
curl -H "Authorization: Token token=test" -X POST --data @docs-api/plan_travaux.json "http://anah-demo.beta.gouv.fr/api/v1/projets/3/plan_travaux" -i
```

[Fichier JSON exemple](https://raw.githubusercontent.com/sgmap/mpal/dev/docs-api/plan_travaux.json)  


### Interface "Plan de financement"

- http://anah-demo.beta.gouv.fr/api/v1/projets/{id}/plan_financements
- Un jeton d'autorisation doit être fourni via le header "Authorization"
  - en démo sa valeur doit être: "Token token=test"
- Le plan de travaux doit être fourni au format JSON dans le corps de la requête
- Le Content-Type doit être "application/json"
- La structure à fournir est un tableau contenant des entrées de type "subvention"
- Les champs suivants sont pris en compte pour la structure "subvention":
 - libelle
 - montant

```
curl -H "Authorization: Token token=test" -X POST --data @docs-api/plan_financements.json "http://anah-demo.beta.gouv.fr/api/v1/projets/3/plan_financements" -i
```

[Fichier JSON exemple](https://raw.githubusercontent.com/sgmap/mpal/dev/docs-api/plan_financement.json)  

## Interfaces (CSV)

La page permettant à l'opérateur de transmettre la demande de financement à l'ANAH ("fiche de synthèse") fournit également une section "déposer un plan de travaux", permettant de transmettre un fichier: ce ficher devra être au format CSV (exportable depuis Excel, Google Docs etc.) et contenir les mêmes champs que les structures ci-dessus: cette opération est reroutée sur l'appel de l'API plan de travaux décrite ci-dessus.

[Exemple de fichier CSV de plan de travaux](https://raw.githubusercontent.com/sgmap/mpal/dev/docs-api/travaux.csv)

## Transmission à l'ANAH

La page permettant à l'opérateur de transmettre la demande de financement à l'ANAH (qu'on appelle parfois "fiche de synthèse") reconstitue une description du projet de travaux à partir du plan de travaux, dans la mesure où cela est possible, et permet de la corriger manuellement.

Elle est accessible à cette adresse : http://anah-demo.beta.gouv.fr/projets/{id}/demande

## Vos retours

Nous sommes à l'écoute de tous les retours de votre part concernant le fonctionnement de cette interface, nous nous intéressons en particulier aux questions suivantes:
  - rencontrez-vous des difficultés pour établir la correspondance entre votre processus de gestion actuel et la modélisation de vos données, et les interfaces que nous fournissons ?
  - quelles opportunités voyez-vous pour raccourcir les délais de traitement des demandes en vous appuyant sur ces interfaces ?