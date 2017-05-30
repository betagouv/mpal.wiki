Un particulier qui dépose une demande peut être mis en contact avec un PRIS, et plusieurs opérateurs.

Le PRIS et les opérateurs dépendent de l'adresse du logement à rénover : une série de règles métiers complexes assignent des intervenants à chaque adresse, en fonction du département, de l'existence d'une zone d'intervention spécifique de l'Anah dans un quartier particulier, etc.

Pour déterminer ces intervenants pour une demande donnée, le service utilise l'**API ROD (Référentiel d'Orientation du Demandeur)**. Cet API a été développé par l'Anah en interne.

## Utilisation

- **Méthode** : GET
- **URL** : https://rod-dev.anah.fr/api/v1/intervenants
- **Headers** : `Authorization: Bearer <clef-d'API>`
- **Paramètres** :
    - `adresse` (string) : l'adresse du demandeur.<br>
      _Exemple : "6 place Carnot 69002 Lyon"_
    - `thematiques` (string) : une liste des thématiques des travaux pour le dossier, séparés par des virgule.<br>
      _Exemple : "energie,autonomie"_

## Exemple

**Requête**
```sh
curl -H "Authorization: Bearer <clef-d'API>" "https://rod-dev.anah.fr/api/v1/intervenants?adresse=6%20place%20carnot%20lyon&thematiques=energie"
```

**Réponse**

```json
{
  "code_commune": "69382",
  "operation_programmee": [
    {
      "libelle": "PIG LOYERS MAITRISES CU GRAND LYON",
      "code_opal": "069PIG019",
      "operateurs": [
        {
          "raison_sociale": "SOLIHA Rhône et Grand Lyon",
          "email": "redacted@soliha.fr",
          "siret": "30247604900036",
          "adresse_postal": {
            "adresse": "51 avenue Jean Jaurès BP 7114",
            "code_postal": "69301",
            "ville": "LYON CEDEX 7"
          },
          "tel": "04 37 28 70 20",
          "web": "www.rhonegrandlyon.soliha.fr"
        },
        {
          "raison_sociale": "ASLIM",
          "email": "redacted@aslim.fr",
          "siret": "39403257700030",
          "adresse_postal": {
            "adresse": "51 avenue Jean Jaurès",
            "code_postal": "69007",
            "ville": "LYON"
          },
          "tel": "04 72 00 33 73",
          "web": ""
        },
        {
          "raison_sociale": "HESPUL",
          "email": "redacted@hespul.org",
          "siret": "40217870100031",
          "adresse_postal": {
            "adresse": "14 place Jules Ferry",
            "code_postal": "69006",
            "ville": "LYON"
          },
          "tel": "04 37 47 80 90",
          "web": "www.infoenergie69-grandlyon.org"
        },
        {
          "raison_sociale": "AILOJ",
          "email": "redacted@ailoj.fr",
          "siret": "41143717100043",
          "adresse_postal": {
            "adresse": "23 rue Gabriel Péri",
            "code_postal": "69100",
            "ville": "VILLEURBANNE"
          },
          "tel": "04 72 69 02 03",
          "web": "www.ailoj.fr"
        }
      ]
    },
    {
      "libelle": "PIG AUTO REHABILITATION ACCOMPAGNEE PARC PRIVE GRAND LYON",
      "code_opal": "069PIG029",
      "operateurs": [
        {
          "raison_sociale": "LES COMPAGNONS BATISSEURS",
          "email": "redacted@compagnonsbatisseurs.eu",
          "siret": "53181408500027",
          "adresse_postal": {
            "adresse": "16 rue de la Barre",
            "code_postal": "69002",
            "ville": "LYON"
          },
          "tel": "04 72 26 64 39",
          "web": ""
        }
      ]
    }
  ],
  "service_instructeur": [
    {
      "raison_sociale": "Direction Départementale des Territoires du Rhône",
      "email": "redacted@rhone.gouv.fr",
      "siret": "",
      "adresse_postale": {
        "adresse1": "165 rue Garibaldi",
        "adresse2": "",
        "adresse3": "",
        "code_postal": "69401",
        "ville": "LYON CEDEX 03"
      },
      "tel": "04 78 62 50 50",
      "web": ""
    }
  ],
  "pris": [
    {
      "raison_sociale": "Espace INFO->ENERGIE du Rhône - Métropole de Lyon",
      "siret": "",
      "adresse_postale": {
        "adresse1": "14 place Jules Ferry",
        "adresse2": "",
        "adresse3": "",
        "code_postal": "69006",
        "ville": "Lyon"
      },
      "tel": "04 37 48 25 90",
      "email": "redacted@infoenergie69-grandlyon.org",
      "web": "http://www.infoenergie69-grandlyon.org"
    }
  ]
}
```

## Gestion des comptes de test Clavis (SSO)

Un bouchon d’API ROD est disponible en `ruby` :

https://github.com/sgmap/mpal-rod/

Une version est en ligne à l’adresse :

https://mpal-rod.scalingo.io/api/v1/intervenants?adresse=6%20place%20carnot%20lyon&thematiques=energie
