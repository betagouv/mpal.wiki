Le projet utilise CircleCI pour l'intégration et le déploiement continu.

_Voir aussi : [[Hébergement]]_

## Staging
https://aideanah-staging.herokuapp.com

Les commits poussés sur la branche `staging` sont automatiquement buildés par CircleCI, et déployés sur l'environnement de _staging_ sur Heroku.

## Démo
https://anah-demo.beta.gouv.fr

Les commits poussés sur la branche `master` sont automatiquement buildés par CircleCI, et déployés sur l'environnement de _demo_ sur Scalingo.

Il est possible d'utiliser le script `scripts/demo-deploy.sh`, qui effectue quelques vérifications avant de merger la branche `staging` dans `master`.

## Production
https://anah.beta.gouv.fr

Les commits taggés avec un tag `production-*` sont automatiquement buildés par CircleCI, et déployés sur l'environnement de _production_ sur Scalingo.

Il est possible d'utiliser le script `scripts/production-deploy.sh`, qui effectue quelques vérifications avant de créer un tag `production-SHORTSHA1`.