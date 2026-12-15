# Guide de versioning — pipeline DVF Nièvre

## Ce qui est versionné, et où
- Code : Git (notebooks, scripts Python et définition du pipeline).
- Données : versionnées dans un stockage externe avec leur date, leur source et leur empreinte (hash).
- Paramètres : suivis dans MLflow et versionnés dans des fichiers de configuration.
- Modèles : enregistrés dans le Model Registry de MLflow avec leur version, leurs métriques et leurs artefacts.
- Environnement : versionné dans Git via requirements.txt ou un fichier Dockerfile, avec les versions des dépendances.

## Retrouver ce qui a produit le champion actuel
1. Consulter MLflow pour identifier la version du champion dans le Model Registry.
2. Retrouver le run associé et vérifier ses tags, ses métriques et ses empreintes de données.
3. Identifier le commit Git correspondant au code utilisé.
4. Vérifier les paramètres et l'environnement utilisés pendant l'entraînement.

## Rejouer le pipeline à l'identique
1. Récupérer le commit Git correspondant au run MLflow.
2. Récupérer exactement les mêmes données à partir de leur version ou empreinte.
3. Restaurer les paramètres et les dépendances utilisés.
4. Relancer le pipeline Kubeflow avec la même configuration.
5. Comparer les métriques obtenues avec celles du run original.

## Règles de l'équipe
- Nommage des versions (tags Git) : utiliser une convention claire de type v1.0.0, v1.1.0 et v2.0.0.
- Qui peut promouvoir un modèle, et comment : seul un membre autorisé de l'équipe peut promouvoir un modèle après validation des métriques et comparaison avec le champion actuel.
- Ce qui ne va jamais dans Git : données DVF brutes, modèles entraînés volumineux, secrets, mots de passe, clés API et fichiers contenant des données sensibles.
